# Get and arrange the sources, run Theia from them

**Use this when** you check out Theia, set up the environment, make a workspace against the checkout, run the platform on
this machine, or repeat what CI does.

**Not for** compiling in detail: host libraries, targets, configurations, failures (`build`). Not for the model language
(`model`), application code (`app`, `go`), machines and roles (`rig`), boards (`cross-compile`, `distribution`,
`provision-deploy`) or test writing (`test`). For the overview read `orient`.

## What you need first

- Linux, Python 3.10 or later, and Bazel with the host libraries that the guide `build` lists.
- To run anything: the TIPC kernel module (`sudo modprobe tipc`), and `sudo`, because `theia install` gives the
  supervisor its capabilities.

## Steps

### 1. Check out, with submodules

`.gitmodules` names `artheia` and `rf-theia` by SSH. Without an SSH key, use HTTPS as CI does:

```sh
git clone https://github.com/perotheia/theia && cd theia
git config submodule.artheia.url https://github.com/perotheia/artheia.git
git config submodule.rf-theia.url https://github.com/perotheia/rf-theia.git
git submodule update --init artheia rf-theia third_party/etcd-cpp-apiv3
```

| Submodule | Needed for |
| --- | --- |
| `artheia` | everything: grammar, generators, manifests |
| `rf-theia` | the Robot Framework tests |
| `third_party/etcd-cpp-apiv3` | the service `per`. Bazel builds it; do not build it yourself |

`colony` and `ground-station` are separate repositories. You need them only for fleet work.

### 2. Make the environment (once, in `theia/`)

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install -e 'artheia/[probe]' -e 'rf-theia/[mcp]'
```

`[probe]` is what `theia call`, `tdb` and `rtdb` need. The install is editable: a change in `artheia/` works at once.

### 3. Activate it (every shell)

```sh
source env.sh        # in theia/; it must be sourced, not run
artheia parse system/system.art
```

`env.sh` sets `THEIA_ROOT`, activates the venv and puts `theia`, `artheia`, `tdb` and `rtdb` on the path.

### 4. Make a workspace

An application does not live in Theia's tree. Make a directory beside the checkout:

```sh
mkdir ../my_ws && cd ../my_ws
source ../theia/env.sh                  # here, so that THEIA_WORKSPACE is this directory
theia init --name pilot
```

| `theia init` option | Effect |
| --- | --- |
| `--kind ws` | a workspace (default). Others: `package`, `lib`, `plugin` (guide `model`); `plugin` needs `--id N` as well |
| `--name NAME` | the application, its `.art` package and the manifest target. Default: the directory's name |
| `--with-services` | also links the platform services into the workspace |
| `--with-go` | also adds a Go module (guide `go`) |

| It writes | For |
| --- | --- |
| `system/pilot/{package,component}.art` | your model, with one placeholder node `PilotNode` |
| `manifest/pilot/rig.py` | a rig with one machine, `central` |
| `MODULE.bazel`, `.bazelrc`, `.bazelversion`, `proto/` | the build. `local_path_override` binds `pero_theia` to the checkout |
| `deploy/config/` | your overrides per machine |
| `setup_local.sh`, `.theia`, `.mcp.json`, `.gitignore`, `README.md` | activation, the record of the binding, tools |

The workspace needs no venv: it uses the framework's. `init` never overwrites your files, so you may repeat it, for
example to add an option.

### 5. Generate, build, run (in the workspace)

These are the steps of CI scenario s1:

```sh
artheia gen-fc system/pilot/component.art --out apps --proto-out proto
artheia gen-manifest system/pilot/component.art manifest/pilot/manifest.py
bazel build //apps/...
theia manifest pilot
theia install pilot
theia start -d
theia call PilotNode Ping
theia stop
```

| Command | What it does |
| --- | --- |
| `theia manifest T` | checks addresses, writes `dist/manifest/`, merges `deploy/config/<machine>/*.json` |
| `theia install T` | serializes again into `install/manifest/`, builds the programs, stages `install/<machine>/` |
| `theia start [-d] [--instance N]` | runs the supervisor, in the foreground without `-d`. N gives a second stack on one host |
| `theia stop` | SIGTERM, then after 20 s SIGKILL |

Logs: `install/<machine>/supervisor.log` with `-d`, and `/tmp/theia/<process>.log` per process.

### 6. Run the platform services locally

Do step 4 with `--with-services`, then step 5. `per` needs an etcd at `127.0.0.1:2379`, which `theia start` does not
start. `nm` needs network rights. To hold both, as CI does, write `deploy/config/central/executor.json` before
`theia install`:

```json
{"children":[{"name":"services_sup","children":[
  {"name":"per","run_on_start":false},{"name":"nm","run_on_start":false}]}]}
```

### 7. Repeat CI

```sh
./ci/run.sh              # in theia/: all scenarios, s1 to s7
./ci/run.sh s1 s4        # some of them
NO_LIVE=1 ./ci/run.sh    # generate and build only: no TIPC, no sudo
```

Every run makes fresh workspaces under `ci/.work/` with the real commands. When a document and `ci/run.sh` disagree,
`ci/run.sh` is right.

| Scenario | Covers |
| --- | --- |
| s1 | a bare workspace |
| s2 | an application of four processes, with a state machine |
| s3 | `--with-services` |
| s4, s5 | a package, and two packages used by a workspace |
| s6, s7 | a plugin, and one with shared packages |

## How you know it worked

- `artheia parse system/system.art` ends with exit code 0.
- `theia call PilotNode Ping` gets an answer. `tdb ps` lists the processes.
- `ci/run.sh` prints `PASS` for each scenario. Its build logs are in `ci/.work/logs/`, the test reports in
  `ci/.work/robot/`.

## Traps

- Source `env.sh` again in each workspace, or its own `setup_local.sh`. `theia` prefers `THEIA_WORKSPACE` to the current
  directory, so with an old value it works on another workspace.
- `theia init` is refused inside the Theia checkout.
- `theia manifest` and `theia install` need the target. The scaffold's `README.md` shows them without it; that is out
  of date.
- `theia install` does not read `dist/manifest/`. Edits there are lost; use `deploy/config/<machine>/`.
- An override file has the name of the process, not of the workspace. The scaffold's process is `app`, so its file is
  `deploy/config/central/app.json`.
- Two stacks on one host need `--instance`. `theia start` refuses when the supervisor's address is in use.
- s6 and s7 use a private network namespace. Ubuntu 24.04 forbids that to users until
  `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0`.
- Do not commit `MODULE.bazel.lock`. After a new version of Theia, run `theia init` again in the workspace: it updates
  `.bazelversion`.
- `artheia/` and `rf-theia/` are repositories of their own: commit there first, then move the submodule in `theia`.

## Where it is defined

In `theia`: `env.sh`, `.gitmodules`, `tools/theia.py`, `ci/run.sh`, `ci/README.md`, `.github/workflows/selftest.yml`,
`system/services/per/package.art`.

## Open

- Streams over shared memory (`requires_rds`) need the iceoryx broker and a memory pool file on the host. The sources give
  no full local setup from the source tree.
- How to run an etcd for development is not described in the sources; they only name its address.
