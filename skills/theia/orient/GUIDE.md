# Orient: what Theia is and where things are

**Use this when** you start work on Theia and do not know its parts, its words or which repository holds what.

**Not for** doing a task. For that read one of: `source-tree` (check out, make a workspace, run), `build` (compile),
`model` (the `.art` language and the generators), `app` (a C++ application), `go` (a Go process), `rig`, `distribution`,
`provision-deploy`, `ota`, `cross-compile`, `test`, `operate`, `tools-mcp`, `config-migration`, `autosar`, `security`.

## What Theia is

Theia is a platform in the style of AUTOSAR Adaptive. **Functional Clusters** (FCs: platform services such as
persistency or logging) and applications run as separate processes under one supervisor. The processes are made of
**nodes**, which exchange typed messages over TIPC, a socket family of the Linux kernel. The whole system is described
in `.art` files, the language of the `artheia` tool. Code and manifests are generated from them. Bazel builds the result.

## What you need first

A checkout of `theia` with its submodules filled (guide `source-tree`). To read only, the sources are enough.

## Steps

### 1. Learn the three primitives

| Primitive | Is a | Owns |
| --- | --- | --- |
| **node** | thread (in Go: a goroutine) | one TIPC address (`type` and `instance`), ports, state, handlers |
| **composition** | process, one executable | node instances and the wiring between them |
| **cluster** | unit of packaging | compositions and the wiring between processes |

### 2. Find the repository

| Repository | Holds |
| --- | --- |
| `theia` | runtime, supervisor, services, build rules, the `theia` command, CI |
| `artheia` | the `.art` grammar, the generators, the manifest model, the language server. Submodule of `theia` |
| `rf-theia` | the Robot Framework test library. Submodule of `theia`. The test scenarios themselves are in `theia` |
| `colony` | the deployment adapter: Ansible over SSH, plus an API. It reads released files and never builds Theia |
| `ground-station` | the fleet side: web UI, API, enrolment, updates through Mender. It never builds Theia |

An application lives in its own repository, a **consuming workspace** made by `theia init`. It uses Theia as the Bazel
module `@pero_theia`.

### 3. Find the directory in `theia`

| Path | Holds |
| --- | --- |
| `system/` | the `.art` model. Directories follow package names: `system.services.sm` is `system/services/sm/` |
| `services/<fc>/{lib,main,impl}/` | the C++ of a service: `lib` and `main` generated, `impl` written by hand |
| `platform/runtime/` | the C++ runtime |
| `platform/supervisor/` | the supervisor |
| `platform/proto/` | the committed `.proto` and `.options` files of the framework |
| `go/` | the Go runtime |
| `manifest/services/` | the manifest and the rig of the services |
| `tools/` | `theia.py` (the `theia` command), `tdb`, `rtdb`, `tap`, the supervisor GUI, the MCP server |
| `ci/` | scenarios that scaffold, build and run workspaces |
| `testing/scenarios/` | Robot Framework tests of this repository |
| `rules/`, `toolchains/` | Bazel rules, target platforms, cross compilers |
| `packaging/theia/` | the packages built for a board |
| `deploy/` | a local fleet in containers |

### 4. Know the services

`cluster Services` in `system/services/cluster.art` has 15 members, one process each:

| FC | Role |
| --- | --- |
| `com` | gRPC bridge between the supervisor and tools outside |
| `crypto` | one broker in front of the crypto providers |
| `diag` | diagnostics: a DoIP server and a UDS router |
| `fw` | firewall rules for the IP boundary |
| `idsm` | intrusion detection: collects events of detectors |
| `log` | log and trace. Trace records go to a process group that observers join |
| `nm` | network readiness, reported to `sm` |
| `osi` | cgroup limits and accounting per FC |
| `per` | persistency: the only process that talks to etcd |
| `phm` | health: a fault state machine per entity, escalates to `sm` |
| `rds` | raw data streams over shared memory (the iceoryx broker) |
| `sm` | state management, a state machine |
| `tsync` | time synchronisation |
| `ucm` | an update of several boards: all keep it or none |
| `shwa` | hardware telemetry and power mode |

Execution Management (`exec`) is the supervisor itself. `core` is a note without a process.

### 5. Know the runtime in brief

- A node handles one message at a time, on its own thread. Its state needs no lock.
- A **cast** is sent and not answered. A **call** waits for a reply. A **broadcast** goes to a process group: all nodes
  that joined for that message type.
- A plain `atomic` node is a `GenServer`. With a state machine it is a `GenStateM`. A `runnable` node is a `GenRunnable`,
  a free worker thread. These are the C++ base classes.
- Messages are protobuf on the wire. C++ uses nanopb, so strings and lists have fixed sizes.
- The supervisor starts what the manifests declare, watches heartbeats and restarts by policy. A process that ends with
  code 78 (its address is taken) is not restarted.
- On stop the supervisor sends SIGTERM to all workers together and waits against one deadline, then kills.

### 6. Know the pipeline

```
system/<name>/*.art
   | artheia gen-fc  (C++)  or  artheia gen-go  (Go)
   v
apps/<Composition>/{lib,impl,main}          -- bazel build --> executables
system/<name>/component.art
   | artheia gen-manifest
   v
manifest/<name>/manifest.py + executor.py   + rig.py, which binds processes to machines
   | theia manifest <target>
   v
dist/manifest/<machine>/*.json
   | theia install <target>, theia start     run on this machine
   | theia dist, release, ...                 to a board: guides distribution, provision-deploy
```

### 7. Learn the words

| Word | Meaning |
| --- | --- |
| ARA | the AUTOSAR interfaces that applications see |
| rig | the Python module that says which machines exist and what runs on each |
| target | the directory name of a rig below `manifest/`, given to `theia manifest` |
| machine | one board or host of a rig. The scaffold calls it `central` |
| master, zonal | roles: the machine with the shared services, and a worker machine |
| `executor.json` | the supervisor's tree of processes for one machine |
| params | static values of a node, read once at start from `config/<process>.json` |
| config | a message type with a node's stored settings, kept by `per`, changed at run time |
| process group | the receivers of one message type; the supervisor keeps the list |
| prebuilt node | a node that wraps a program that is not Theia's |

## How you know it worked

You can name, for your task, the repository, the directory and the one guide to open next.

## Traps

- The framework root has no application. `apps/` belongs to a workspace.
- The target `services` of the framework root is the fleet's deployment, not a local development stack. To run the
  services on your machine, make a workspace with `--with-services` (guide `source-tree`).
- In older text `log` keeps a ring buffer and offers `Subscribe`. It has neither: trace and log followers are live.
- Never repair a generated file by hand. Change the `.art` and generate again (guide `model`).
- Before you remove or simplify code, read `app/references/requirements.md`.

## Where it is defined

In `theia`: `README.md`, `system/system.art`, `system/services/cluster.art`, `platform/runtime/include/`,
`platform/supervisor/impl/core/runtime.cpp`, `system/services/log/package.art`, `tools/theia.py`, `ci/README.md`.
In the others: `artheia/artheia/grammar/artheia.tx` and the `README.md` of `rf-theia`, `colony` and `ground-station`.
