# Apply a migration

Three ways, from the desk to the board. Each needs the plugin built in step 6 of the guide and etcd behind `per`.

A migration runs in two manners. In **bulk**: `per` rewrites every stored value with the old digest. **On read**: once
a plugin is loaded, `per` also converts a value when a node asks for it with the new digest. Steps chain: `v1` to `v2`
and `v2` to `v3` together serve `v1` to `v3`.

## 1. Directly, on your own stack

From the workspace. The plugin's path must be absolute: `per` opens it.

```sh
theia call PerManager Snapshot --data '{"label": "pre-change"}'
theia call PerManager MigrateBulk --timeout 15 --data "{
  \"config_type\": \"CounterConfig\",
  \"from_digest\": \"cfg_aaa\",
  \"to_digest\": \"cfg_bbb\",
  \"plugin_so\": \"$PWD/bazel-bin/apps/<app>/migrations/libper_migrate_<node>.so\"}"
```

The answer counts: `migrated N, skipped N, conflicts N`. A conflict means that somebody stored a value meanwhile; call
again.

Back: `theia call PerManager RestoreSnapshot --data '{"label": "pre-change"}'`.

`status` in the answers of `per`:

| Status | Means |
|---|---|
| 0 | done |
| 1 | somebody else wrote first |
| 2 | wrong request: no plugin, no such path between the digests |
| 3 | not ready yet |
| 4 | the store does not answer |

A snapshot holds the settings only, not the whole database. To restore it writes them again.

## 2. With the program that a board uses

Build it, from the theia root:

```sh
bazel build //tools/theia_migrate:theia-migrate
```

Make a folder with the plugin and a file `migration.json`:

```json
{"artifact": "counter-1.1.0",
 "steps": [{"config_type": "CounterConfig",
            "from_digest": "cfg_aaa", "to_digest": "cfg_bbb",
            "plugin": "libper_migrate_counter.so",
            "transform": "counter_v1_to_v2.json"}]}
```

```sh
"$THEIA_ROOT"/bazel-bin/tools/theia_migrate/theia-migrate forward  "$PWD/<folder>"
"$THEIA_ROOT"/bazel-bin/tools/theia_migrate/theia-migrate rollback "$PWD/<folder>"
```

`forward` takes a snapshot `pre-<artifact>` first. Exit 0: done. Exit 3: no snapshot was possible, nothing was changed.
Any other: it failed on the way; run `rollback`.

## 3. In a release

From the workspace. The release tool compares the shapes of the old and the new version itself:

```sh
theia release-swp <app> --migrate --patch --from 1.0.0 \
    --requires-runtime <runtime version> --from-schema schema_old.json
```

- With `--migrate`, `--patch` raises the **middle** number: 1.0.0 becomes 1.1.0. A change of the first number is
  refused: such a release is laid fresh, with default settings.
- `--requires-runtime` is mandatory.
- The files of `apps/<app>/migrations/` are checked: a transform for each changed config, digests that fit, no
  `_review` note left. Then the plugins are built for the board and packed, with `migration.json`.
- Without `--from-schema` the old shape is fetched from the package store (`--s3`), where each release puts its
  `schema.json`.
- The tool may also write an empty script `apps/<app>/migrations/v<N>-to-v<N>.py`. No Python runs on a board; the
  migration is done by the plugin.

On the board `theia-update` calls `theia-migrate forward` before it switches, and `rollback` when the new release does
not hold (`platform/runtime/ota/update/theia_update.cc`). Of several boards with one shared store, one migrates. See
the guide `ota`.

## The live test

`testing/scenarios/services/config_migration/config_migration.robot` runs way 2 and reads the digest in etcd before
and after. It needs a running stack, etcd in a container with `etcdctl`, a stored old value, and:

| Variable | Meaning | Default |
|---|---|---|
| `CM_MIGRATION_DIR` | the folder of way 2 | `migration/run` |
| `CM_V1_DIGEST`, `CM_V2_DIGEST` | the two digests | none: required |
| `CM_CONFIG_KEY` | the key to look at | `/theia/config/counter` |
| `CM_ETCD_CONTAINER` | the container's name | `theia-etcd` |
| `THEIA_MIGRATE` | the program | `theia-migrate` on the path |

From the theia root: `python -m robot testing/scenarios/services/config_migration/`.

## When it fails

| Message | Cause |
|---|---|
| `plugin load failed` | the path is not absolute, or the plugin needs a library that `per` does not have. Build it with `migration_plugin` of `rules/migration.bzl`, which puts everything inside |
| `no transform path` | the digests in the call are not those in the plugin: old draft |
| `migrated 0` | no stored value has the old digest |
| `store unavailable` | etcd does not answer |
| `snapshot write failed` | `per` may not write to `snapshot_dir` |
