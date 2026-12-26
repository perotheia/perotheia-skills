# Compile Theia

**Use this when** you compile the framework, one of its parts or a workspace, run the Bazel tests, need a compile
database, or have to explain a build that fails.

**Not for** getting the sources and the environment (`source-tree`), changing the model or generating code (`model`),
the content of applications (`app`, `go`), boards in detail (`cross-compile`), packages for a board (`distribution`),
or the Robot Framework tests (`test`). For the overview read `orient`.

## What you need first

- The checkout with filled submodules and its venv (guide `source-tree`, steps 1 to 3). `source env.sh` in every shell.
- The toolchain that the tree asks for:

| What | Version | Named in |
| --- | --- | --- |
| Bazel | 9.1.0 (Bazelisk picks it by itself) | `.bazelversion` |
| C++ | gcc of the host, C++17 | `.bazelrc`, the `copts` in the BUILD files |
| nanopb, the generator | 0.4.9.1, fetched by Bazel | `MODULE.bazel` |
| nanopb, the headers (`pb.h`) | **the host's**: the generated `.pb.h` includes `<pb.h>` from the system, and `--config=linux` adds `-I/usr/include/nanopb` | `.bazelrc`; packages `nanopb libnanopb-dev` |
| protobuf (for nanopb code) | 33.4, built by Bazel | `MODULE.bazel` |
| `protoc` and `grpc_cpp_plugin` | the host's; they must match the host's `libprotobuf` | `services/com/BUILD.bazel` |
| Go | 1.26.0, fetched by Bazel only for a Go target | `MODULE.bazel` |

- The host libraries that CI installs on Ubuntu (`.github/workflows/selftest.yml`, job `user-flow`): `build-essential
  cmake pkg-config libboost-system-dev libboost-thread-dev libboost-random-dev libssl-dev libprotobuf-dev
  protobuf-compiler libgrpc++-dev protobuf-compiler-grpc libabsl-dev libcpprest-dev libnftables-dev libmnl-dev
  libnl-3-dev libnl-route-3-dev nanopb libnanopb-dev` (on Ubuntu 22.04 CI also links the nanopb headers into place: read the job).
- Network access for the first build.

## Steps

### 1. Compile (in `theia/`)

| What | Command |
| --- | --- |
| the runtime | `bazel build --config=linux //platform/runtime` |
| the supervisor | `bazel build --config=linux //platform/supervisor/main:supervisor` |
| one service | `bazel build --config=linux //services/<fc>/main:<fc>` |
| all services | `bazel build --config=linux //services/...:all` |
| the Go runtime and its tests | `bazel build --config=linux //go/...` |
| the tools (one label each) | `//platform/supervisor/tree:theia-tree`, `//tools/theia_migrate:theia-migrate`, `//tools/tap:tap_rds`, `//tools/supervisor-gui:supervisor-gui` |

Results are below `bazel-bin/`. `theia`, `tdb` and `rtdb` are Python and are not compiled.

Some parts need more from the host. What links `//services/rds/transport` (the demo and tests of `rds`, `tap_rds`,
applications with `requires_rds`) needs the iceoryx development libraries and `libacl`. So `//services/...` needs them
too; the service `rds` itself does not. The GUI needs wxWidgets. `--define theia_ebpf=on` for `idsm` needs libbpf, clang
and bpftool.

### 2. Compile a workspace (in the workspace)

```sh
bazel build //apps/...
```

The workspace's own `.bazelrc` already sets `--config=linux`. A target of the framework is reached as
`@pero_theia//...`. `theia install <target>` builds the supervisor, the services of the manifest (in `THEIA_ROOT`) and
your programs, then stages them. `theia manifest` builds nothing.

### 3. Choose a configuration

| In `.bazelrc` | For |
| --- | --- |
| no flag | `-c opt`, with frame pointers for crash traces |
| `-c dbg` | a debug build. Unoptimised code can miss real-time deadlines |
| `--config=linux` | x86-64 host with gcc |
| `--config=rpi4`, `orin`, `ai64` | cross compilation for that board |
| `--config=ci` | no progress display; for tests also the output of failures |
| `user.bazelrc` | your own local options; read if it exists. Do not commit it |

For another architecture, one line: `bazel build --config=rpi4 //platform/supervisor/main:supervisor`. It needs the cross
compiler and a sysroot: guide `cross-compile`.

### 4. Know how generated code enters the build

| Code | Made by | When |
| --- | --- | --- |
| C++ of the services, `lib/` and `main/` | `artheia gen-fc` | by hand, then committed. The build does not run it |
| C++ or Go of an application | `artheia gen-fc`, `gen-go` | by you, before `bazel build` |
| `.proto` and `.options` | artheia | the framework's are committed under `platform/proto/` |
| nanopb `.pb.c`, `.pb.h` | `nanopb_codec` in `platform/runtime/nanopb.bzl`, with the build's own tools | in the build |
| libprotobuf and gRPC C++ (`com`, trace decoder) | the host's `protoc` | in the build |
| Go messages of the framework, `go/msgs/` | `go/gen.sh` | by hand, then committed |
| rig repositories (`@rig_...`) | `artheia serialize-manifest`, run by `rules/rig.bzl` | when Bazel loads a workspace that declares one |
| AUTOSAR protos | `artheia gen-platform-protos` in `rules/psp.bzl` | in the build of a workspace that uses the rule |

So some steps call `artheia`, and `.bazelrc` passes your `PATH` into the actions. The framework's venv must be first in
`PATH`. `source env.sh` does that; for one command, `PATH="$PWD/.venv/bin:$PATH" bazel build ...` in `theia/`.

### 5. Test

```sh
bazel test --config=linux //platform/... //services/...      # the C++ tests
bazel test --config=linux //platform/runtime:tests           # one
bazel test //go:go_test                                      # Go; guide `go` for TIPC and interop
python -m pytest artheia/ -q && python -m pytest tools/ -q   # generators and the theia command
```

`rds_roundtrip` and `test_proc_live` are plain programs, run by the Robot suites on a live stack.

What CI builds: `ci/run.sh` builds each scenario's `//apps/...`, in s3 every service through `theia install`, in s6 also
the supervisor, `theia-tree` and `theia-update`. The workflow adds the pytest suites, the Go tests and
`test_memory_max`. No workflow runs the `bazel test` line above, so a failing C++ test is not seen by CI.

### 6. Make a compile database

```sh
theia compdb                       # services and platform, in theia/
theia compdb //apps/...            # in a workspace
```

It writes `compile_commands.json` for clangd, with `--config=linux` unless you give another `--config`.

### 7. Clean

| Command | Removes | Cost |
| --- | --- | --- |
| `theia clean` | `install/` and `dist/manifest/` of the workspace | regenerated by `theia install` and `theia manifest` |
| `theia clean --bazel` | also runs `bazel clean` in `THEIA_ROOT` and the workspace | a full rebuild |
| `bazel clean --expunge` | all of Bazel's state for the tree | rebuild and new downloads |

Run `theia stop` first; `theia clean` does not. None of them touches `impl/` or `.art` files.

### 8. Keep the machine usable

Practice of the agent that works in the tree daily, not from the sources:

- On a shared machine run one large build at a time, with `--jobs=N` and a memory bound around it:
  `systemd-run --user --scope -p MemoryMax=8G -- bazel build --jobs=4 ...`
- After a pull, run `git submodule update` before you blame the build.

## How you know it worked

Bazel ends without an error and the program is in `bazel-bin/`. The scenario of `ci/run.sh` nearest to your change passes.

## Failures

| What you see | Cause | Do |
| --- | --- | --- |
| etcd or `per` does not build, no `CMakeLists.txt` | the submodule `third_party/etcd-cpp-apiv3` is empty | `git submodule update --init third_party/etcd-cpp-apiv3` |
| `pb.h: No such file or directory` | the host has no nanopb headers | install `nanopb libnanopb-dev` |
| `Could not find artheia CLI` | a rig is declared and the venv is missing or not in `PATH` | make the venv, `source env.sh` |
| `artheia serialize-manifest ... failed` while loading | an error in the rig module | run that command alone and read its message |
| `name 'set' is not defined` in `cc_toolchain_config` | the workspace's `.bazelversion` is older than Theia's | run `theia init` again there |
| `#error` about a newer `protoc` in a `.pb.h` | the host's `protoc` and `libprotobuf` do not match | install both from one source |
| iceoryx headers or `-liceoryx_...` not found | `//services/rds/transport` on a host without iceoryx | install it, or build the services by name |
| undefined handler such as `on_config_update` | a generated handler was deleted from `impl/` | put it back, empty |
| `a dependency links //platform/runtime:runtime` | a plugin library would carry a second runtime | depend on `node_library_headers` |
| `compdb is PARTIAL` | some default targets do not exist in this tree | ignore it, or name the targets |
| all is analysed again and again | builds with and without `--config=linux` alternate | always use it, as `theia install` does |
| `tdb info` shows `not-stamped` | only builds by `theia` are stamped | nothing |

## Where it is defined

`MODULE.bazel`, `.bazelrc`, `BUILD.bazel`, `platform/runtime/nanopb.bzl`, `rules/rig.bzl`, `rules/psp.bzl`,
`third_party/BUILD.bazel`, `services/com/BUILD.bazel`, `services/rds/transport/BUILD.bazel`, `go/defs.bzl`,
`tools/theia.py` (`cmd_compdb`, `cmd_clean`, `cmd_install`), `ci/run.sh`. More on rig bundles:
`references/build-system.md` in the guide `app`.

## Open

- `BUILD.bazel` names `bazel build //... --config=linux` for everything. It also takes in `ci/demo/trace`, which refers to
  a proto package that only a workspace has, so it probably fails (not checked). Use the lines of step 1.
