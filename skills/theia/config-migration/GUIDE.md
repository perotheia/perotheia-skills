# Configuration, and migration of stored settings

**Use this when** you add or change a setting of a node, or change the shape of settings that are already stored
somewhere.
**Not for** the syntax of `.art` files (`model`), how a rig overrides settings per machine (`rig`), how a new release
reaches a board (`ota`).

## Two kinds of settings

| | **params** | **config** |
|---|---|---|
| What | fixed knobs of a deployment | a structured value that may change while the node runs |
| In the `.art` | `params { ... }` in the node | `config <Message>` in the node |
| Stored in | a file, `install/<machine>/config/<process>.json` | etcd, key `/theia/config/<node>`, by way of the service `per` |
| Read | once at the start, `theia::runtime::get_config()` | at the start and on each change (`ConfigUpdated`) |
| Changed by | `deploy/config/<machine>/<process>.json`, then install and restart | `per`'s call `PutConfig` |
| Needs migration | no | yes, when the message's shape changes |

**etcd** is a small key-value database. **per** is the only process that talks to it. Each stored value carries a
**digest**: a short name of the message's shape. If the digest of a stored value is not the one a node asks for, the value
must be **migrated**.

## What you need first

- An activated workspace with the services (`app`), and etcd on this host at `127.0.0.1:2379`. Without etcd at its
  start, `per` keeps values in memory and they are lost at the next start.
- To write or restore stored settings of a real machine: who may do this, and with which proof, see the guide `security`.

## Steps: a new setting

1. Choose the kind with the table. A size, a path or a port is a param. What an operator changes on a running system is
   config.
2. Add it to the node in the `.art`, with a default:

   ```
   message CounterConfig {
       uint32 step      = 1
       uint32 max_value = 100
   }
   ```

   In a `config` message, `= 1` is the **default**, not a field number. Field numbers follow the order in the text.
3. New config fields go **at the end**. Never sort them. Replace a deleted field by `reserved <name>` in its place.
4. Generate, install, start (see `app`). `theia start` writes the defaults of every node that has no stored value yet.
   It leaves stored values alone.
5. Check, from the workspace. `mod_rev` above 0 means that a value is stored:

   ```sh
   theia call PerClient GetConfig --data '{"target_node": "<node>"}'
   ```

## Steps: change the shape of stored settings

All from the workspace root. `<app>` is your package under `system/`, `<node>` the node's prototype name.

1. **Before** the change, record the old shape. Keep this file with the release:

   ```sh
   mkdir -p apps/<app>/migrations
   artheia gen-schema system/<app>/component.art --out schema_old.json
   ```

2. Change the message in the `.art`. Record the new shape:

   ```sh
   artheia gen-schema system/<app>/component.art --out schema_new.json
   ```

   Same digest in both files: no migration is needed. A changed default does not change the digest.

3. Make the first draft of the rules:

   ```sh
   artheia gen-migration --from schema_old.json --to schema_new.json --out apps/<app>/migrations
   ```

   It writes one `<node>_v1_to_v2.json` for each changed config, and a `BUILD.bazel`.

4. **Read the draft.** The tool guesses: a new name at the same place is a rename, a new type is a job for your own
   code. Each guess stands in a `_review` note. Correct the rules, then delete the notes. Rules:
   `references/transform.md`.

5. Try it on real values, without touching the store:

   ```sh
   tdb --proto proto get-snapshot before --schema schema_old.json --dir <snapshot_dir> > before.json
   python "$THEIA_ROOT/tools/migrate/migrate.py" --snapshot before.json \
       --transform apps/<app>/migrations/<node>_v1_to_v2.json --out after.json
   ```

   `<snapshot_dir>` is `per`'s param; see Traps. `--proto proto` names the workspace's message definitions.

6. Make the plugin that `per` loads, and build it:

   ```sh
   artheia gen-transform apps/<app>/migrations/<node>_v1_to_v2.json \
       --schema schema_new.json --out apps/<app>/migrations/<node>_v1_to_v2.cc
   bazel build //apps/<app>/migrations:libper_migrate_<node>.so
   ```

7. Apply it to the running stack, first on your own machine: `references/apply.md`. It shows the direct call, the tool
   `theia-migrate` that a board uses, and the release.

## How you know it worked

- `after.json` and the store after step 7 hold the same values. Take a second snapshot with `--schema schema_new.json` and
  compare. The two engines, the preview and the plugin, must agree.
- The digest in the snapshot is the new one.
- The node reads the value after a restart of the stack: the migration is in the store, not only in memory.
- Going back restores the old digest.

## Traps

- **Snapshot folders do not match by default.** `per` writes to its param `snapshot_dir`, `/opt/theia/dbbackup`. `tdb
  get-snapshot` looks in `/tmp/theia/dbbackup`. On a developer's machine `per` usually may not write to `/opt`. Set the
  param in `deploy/config/<machine>/per.json`, install, restart, and give the same folder with `--dir`:

  ```json
  {"nodes": {"per_manager": {"snapshot_dir": "/tmp/theia/dbbackup"}}}
  ```

  A board needs a folder that survives a restart: leave the default there.
- `migrate.py` does not know the rule `custom` and stops. Test such a migration on a running stack.
- `gen-migration` does not overwrite a draft that exists. Delete it when the shape changed again; its digests are old.
- A text field in config needs a fixed size, `[max_size:N]`. Without it neither the plugin nor the snapshot can handle it.
- A migration changes **one** node's value. It cannot move a value to another node or join two.
- `reserved` is for the end of a field's life. A field removed from the middle without it shifts all later ones, and the
  stored values are read wrongly.
- `per` loads the plugin file that a caller of `MigrateBulk` names, and it does not know who calls. On a machine that
  serves people, that call belongs to the update program alone. Do not build on it from outside.
- etcd has no login and must be reached from its own host only. Do not open port 2379 to try something from elsewhere.

## Where it is defined

- `system/services/per/package.art` (the calls and params of `per`), `services/per/impl/`
- `artheia/artheia/generators/`: `config_schema.py`, `migration_diff.py`, `transform_codegen.py`, `config_defaults.py`
- `tools/migrate/migrate.py`, `tools/migrate/seed.py`, `tools/theia_migrate/theia_migrate.cc`
- `rules/migration.bzl`, `services/per/impl/migration_plugin_api.h`
- `testing/scenarios/services/config_migration/`
