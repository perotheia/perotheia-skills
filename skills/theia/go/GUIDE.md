# Write a process in Go

**Use this when** you write a Theia process in Go, generate one from `.art`, or change the Go runtime itself.

**Not for** C++ applications (`app`), the model language (`model`), the environment (`source-tree`), compiling in general
(`build`), or test scenarios (`test`). For the overview read `orient`.

## What it is

`go/` in `theia` is the module `github.com/perotheia/theia/go`: a runtime in pure Go, without cgo. A Go process has the
same place in the system as a C++ one:

| Shared with C++ | How |
| --- | --- |
| bus and frame | TIPC, the 24-byte header of `platform/runtime/include/TheiaMsgHeader.hh` |
| messages | the same `.proto` files, protobuf on the wire |
| model and manifest | the same `.art`, `gen-manifest`, `theia manifest`, `theia install` |
| supervision | the same start arguments, heartbeats, process groups, restart policy, exit code 78 |
| settings and log | `config/<process>.json`, `THEIA_LOGGER`, `THEIA_LOG_LEVEL`, level changes at run time |

A Go node and a C++ node cannot tell each other apart. One composition is one process in one language; a cluster may mix
them.

## What you need first

- A workspace and an activated environment (guide `source-tree`), with `artheia[probe]` installed or `protoc` in `PATH`.
- For generating: the Go toolchain, `go` and `gofmt`. `go/go.mod` asks for Go 1.26.0. The generator installs
  `protoc-gen-go` v1.36.12 for each run, so Go must reach its module proxy or have it in its cache.
- For building with Bazel alone: nothing. Bazel fetches its own Go SDK.

## Steps

### 1. Add Go to the workspace (in the workspace)

```sh
theia init --name car --with-go       # also for an existing workspace
```

It writes `go.mod` (with a `replace` to the checkout's `go/`), `go.sum` and a root `BUILD.bazel`, and appends the Go
rules to `MODULE.bazel`. Existing files stay.

### 2. Generate

```sh
artheia gen-go system/car/component.art --out apps --proto-out proto
```

For two languages in one `.art`, name the composition: `gen-go --composition A ...` and `gen-fc --composition B ...`.

| Path | Content | Owner |
| --- | --- | --- |
| `apps/<Comp>/lib/<node>.go` | the handler interface; `Call<Op>`, `Join<Msg>`, `Watch<Msg>`, `Broadcast<Msg>`, `To<Peer>` | generated |
| `apps/<Comp>/main/` | the program | generated |
| `apps/msgs/` | your messages and their size limits | generated |
| `apps/<Comp>/impl/<node>.go`, `impl/BUILD.bazel` | state and handlers | yours, written once; `--force` overwrites |

Messages of the framework come with the runtime (`go/msgs/`) and are not generated again.

### 3. Write the handlers

In `impl/<node>.go`:

| Method | Runs |
| --- | --- |
| `Init() error` | in the node, before its first message. An error ends the process |
| `On<Msg>(m)` | for each cast or broadcast of that type |
| `Handle<Op>(req) (rep, error)` | for each call. On an error no reply is sent |
| `OnConfigUpdated(m)` | with `config` in the model |
| `Run(ctx) error` | for a `runnable` node, in a goroutine of its own |

The generated `Init` joins the groups of what the node receives and watches the groups of what it sends. Delete a line
when the peers use a direct connection. The runtime's functions, one by one: `references/runtime.md`.

### 4. Build and run (in the workspace)

```sh
bazel build //apps/...
artheia gen-manifest system/car/component.art manifest/car/manifest.py
theia manifest car && theia install car && theia start -d
```

The program is `//apps/<Comp>/main:car`, the same label a C++ process would have. The rule `go_process` in `go/defs.bzl`
builds a static program without cgo and puts it where `theia install` looks. For an arm64 board no sysroot is needed:
`bazel build --platforms=@pero_theia//rules/config:rpi4 //apps/<Comp>/main:car`.

### 5. Change the runtime (in `theia/`)

```sh
bazel build //go/...
bazel test //go:go_test --test_env=THEIA_REQUIRE_TIPC=1
bazel test //go/interop:interop_test --test_env=THEIA_REQUIRE_TIPC=1
( cd go && go vet ./... && THEIA_REQUIRE_TIPC=1 go test -race $(go list ./... | grep -v /interop) )
go/gen.sh        # after a change below platform/proto/ or of go/interop/peer/interop.proto
```

The last test line is what CI runs. CI also checks that `go/gen.sh` leaves the committed `go/msgs/` unchanged.

**The interop test** shows that both languages work together. It starts the real supervisor with a C++ process
(`go/interop/peer/peer.cc`) and a Go process, and is itself a third one. It covers casts, calls and broadcasts both ways,
every field type, 40,000 bytes, order across types, restart of either side, a hanging handler, a taken address and a
clean stop.

The live tests need TIPC and a private network namespace (`go/internal/tipctest`), no root. Without
`THEIA_REQUIRE_TIPC` they are skipped where that is missing.

## How you know it worked

- `theia call <Node> <Op>` gets an answer, and `tdb ps` lists the process.
- `go build ./...` in the workspace passes.
- For the runtime: both `bazel test` lines pass with `THEIA_REQUIRE_TIPC=1`, so nothing was skipped.

## What Go does not have

`gen-go` refuses:

- a node with `statem`;
- `node prebuilt`; keep it in a C++ process;
- `requires_rds`;
- a node imported from a package: declare it in this `.art`;
- one message type on two receiver ports of a node, or one request type for two operations: a frame carries only its
  type;
- an operation without a reply type;
- two client operations of one name in a node.

At run time: trace control is accepted, a warning is logged once, and nothing is traced. `handler_limit_ms` and the CPU
affinity of nodes (`THEIA_NODE_CFG`) are not read.

## Traps

- **Do not block in a handler.** This differs from C++: a Go node stops its heartbeat when one handler runs for more than
  about a second, and the supervisor ends the process after 3 s of silence. Put long work in a goroutine and return with
  `Post`.
- **Touch the node's state only in the node.** From another goroutine use `s.n.Post(func() { ... })`.
- **A failed handler is silent for the caller**: the wire has no error reply, so the call times out. Put errors that the
  caller must see into the reply.
- **Pass `s.n.Context()` to calls**, so that they do not hold up a stop. Without a deadline a call gets 3 s.
- **Two nodes that call each other from their handlers** wait until that deadline.
- **Sizes are checked at the sender.** A string, bytes or list longer than the `.art` allows gives `limits.Err`, since a
  C++ receiver could not decode it.
- **Broadcast needs a `Watch`** first, reaches the members of that moment, and is not repeated. Between broadcasts of two
  types there is no order; through one `theia.Ref` there is.
- **A new import in `impl/`** needs a line in `impl/BUILD.bazel`.
- After a change of the `.art`, the compiler names the handlers that `impl/` lacks.
- An error message of `gen-go` tells you to run `artheia gen-proto-package`. That command no longer exists.
  `gen-fc` and `gen-fc-lib` write the `.proto` of a package and of what it imports.

## Where it is defined

In `theia`: `go/*.go`, `go/defs.bzl`, `go/BUILD.bazel`, `go/limits/limits.go`, `go/interop/`, `go/gen.sh`,
`tools/theia.py` (`_init_go`), `tools/test_init_go.py`, `.github/workflows/selftest.yml` (job `go`).
In `artheia`: `artheia/generators/go_app.py`, `artheia/generators/templates/fc_app/go_*.go.j2`, `tests/test_go_app.py`.

## Open

- No CI job runs `//go/interop:interop_test`, and no scenario of `ci/run.sh` uses `--with-go`. Run both yourself.
