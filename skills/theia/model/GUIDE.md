# Model a system in `.art` and generate from it

**Use this when** you write or change `.art` files, generate C++, protos or manifests from them, make a reusable package
or a plugin, or change a service of Theia itself.

**Not for** handler code (`app` for C++, `go` for Go), the sources and the environment (`source-tree`), compiling
(`build`), machines and roles in `rig.py` (`rig`), changing a stored config type (`config-migration`), or importing DBC
and FIBEX files (`autosar`). For the overview read `orient`.

## What you need first

- An activated environment (`source env.sh`, guide `source-tree`).
- A workspace made by `theia init`, or the framework tree when you change a service.
- The three primitives: node = thread, composition = process, cluster = unit of packaging.

## Steps

### 1. Write the two files

A package is one directory below `system/`, named after its package: `system.pilot` is `system/pilot/`.

| File | Holds |
| --- | --- |
| `package.art` | messages, enums, interfaces, nodes |
| `component.art` | compositions and the cluster |

Both begin with the same `package` line and are read as one model. Imports come before every declaration.

```
package system.pilot

message Inc { int32 n }
message Get { }
message GetReply { int32 value }

interface senderReceiver IncIface { data Inc inc }
interface clientServer CounterSrv { operation Get(in req: Get) returns GetReply }

node atomic CounterNode {
    tipc type=0xD0010001 instance=0
    ports {
        server   srv    provides CounterSrv
        receiver inc_in requires IncIface
    }
}
```

```
package system.pilot

composition CounterProc { prototype CounterNode counter }
cluster Applications    { composition CounterProc p1 }
```

The language, element by element: `references/art-lang-grammar.md`.

### 2. Check (in the workspace, or in `theia/`)

```sh
artheia parse system/system.art              # resolves all imports, prints the tree
artheia check-addresses system/system.art    # no two nodes share a TIPC address
```

`theia manifest` runs the address check again and refuses on an error.

### 3. Generate the code (in the workspace)

```sh
artheia gen-fc system/pilot/component.art --out apps --proto-out proto
```

| Generator | Writes | For |
| --- | --- | --- |
| `gen-fc` | `<Comp>/{lib,impl,main}` per composition | a C++ program |
| `gen-fc-lib` | `src/{lib,impl}`, no `main` | a package that others link |
| `gen-fc-lib --vendored` | the same plus a copy of the runtime | a library that builds without Theia |
| `gen-fc --composition X --library` | `library/` in place of `main/` | a node that a running process loads |
| `gen-go` | `<Comp>/{lib,impl,main}` in Go | a Go program (guide `go`) |

`lib/`, `main/` and the proto are written anew each time. `impl/` is yours: written once, then kept. Details, options
and the rules for a service of Theia: `references/artheia-gen-fc.md`.

### 4. Generate the manifest (in the workspace)

```sh
artheia gen-manifest system/pilot/component.art manifest/pilot/manifest.py
theia manifest pilot
```

The first writes `manifest.py` (always new) and `executor.py` (the supervisor's tree; yours once you edit it). The second
turns the rig into JSON below `dist/manifest/`. Run both after each change of nodes, params, config or compositions.
Files, fields and the AUTOSAR terms: `references/manifests.md`.

### 5. Choose the kind of repository

| `theia init --kind` | For | Generator |
| --- | --- | --- |
| `ws` | an application | `gen-fc` |
| `package` | nodes that other workspaces import and link | `gen-fc-lib` |
| `lib` | a library with its own copy of the runtime | `gen-fc-lib --vendored` |
| `plugin` | a process, and a node that another running process loads | `init` runs the generator itself |

The command sequences for `package`, `lib` and `plugin`: `references/repository-kinds.md`.

### 6. Change a service of Theia (in `theia/`)

```sh
artheia gen-fc system/services/<fc>/package.art --out services/<fc> --proto-out platform/proto --ns ara::<fc>
bazel build --config=linux //services/<fc>/main:<fc>
python -m robot testing/scenarios/_selftest/fc_regen_stability/fc_regen_stability.robot
```

The last line checks that the committed `lib/`, `main/` and `impl/BUILD.bazel` equal the generator's output. Commit the
generated files together with the `.art`. If the message types changed, run `go/gen.sh` as well (guide `go`).

## How you know it worked

- `artheia parse` and `artheia check-addresses` end with exit code 0.
- A second run of the generator changes nothing: `git status` stays clean for committed output.
- `bazel build //apps/...` passes, and after `theia manifest` each process is in
  `dist/manifest/<machine>/execution.json`.

## Traps

- **Field numbers are positions.** The first field has tag 1, the next tag 2. To rename, change the name in place. To
  delete, write `reserved <oldname>` there. Add only at the end. A field inserted in the middle shifts all later tags,
  and stored values are then read into the wrong fields.
- **`--force` overwrites `impl/`**: handlers, state and BUILD file. Leave it away.
- **Strings and lists have a size.** Without `[max_size:N]` a string or bytes field gets 64, without `[max_count:N]` a
  list gets 16.
- **params are not config.** `params` are static, in `config/<process>.json`, read once at start. `config <Msg>` is
  stored by `per` and can change at run time. The header comment of the grammar file calls params "etcd-backed"; the
  comment at the rule itself says the opposite, and the code reads JSON.
- **The arrow in a state machine is `→` (U+2192).** `->` is a syntax error.
- **Say `extern` for a forward declaration.** Its body must be empty. A few files of the tree still have empty bodies
  without `extern`; do not copy them.
- **The address type `0x80010000` with instance 0 is reserved** for the gateway.
- **`on process P1` does not split a composition.** It is only a hint for CPU affinity. One composition is one process.
- **An empty cluster** makes `gen-fc` stop with exit code 2.
- **Leftover output.** When a composition is renamed or removed, delete its old directory below `apps/`; otherwise
  `//apps/...` still builds it against the new model.
- **A hand-edited `executor.py` is not refreshed.** `gen-manifest` warns and names the processes that are missing. Such a
  process is in the manifest and is never started.
- `gen-app` no longer exists. Its error message names the replacement.

## Where it is defined

In `artheia`: `artheia/grammar/artheia.tx` (the grammar, with comments), `artheia/model/loader.py`,
`artheia/model/validators.py`, `artheia/cli.py`, `artheia/generators/fc_app.py`, `artheia/generators/lib_app.py`,
`artheia/generators/manifest_gen.py`, `artheia/generators/templates/fc_app/`, `artheia/manifest/deployment.py`.
In `theia`: `system/`, `ci/demo/system-apps/` (a full example), `tools/theia.py` (`theia init`),
`testing/scenarios/_selftest/fc_regen_stability/`.
