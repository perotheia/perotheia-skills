# Describe a rig: the machines and what runs where

**Use this when** you add a machine, move a process to another machine, change the start or the limits of a
process for one deployment, or need the JSON manifest that every later step reads.
**Not for** the nodes and messages themselves (`model`), your C++ (`app`), building packages (`distribution`),
or putting them on a board (`provision-deploy`).

A **rig** is one deployment: its machines and what each runs. It is a Python file, `manifest/<rig>/rig.py`, that
exports a `DeploymentLayer`, by default under the name `RIG`. A **layer** is a partial description; layers are
combined. The **manifest** is the JSON that `theia manifest <rig>` writes from it, one folder a machine.

## What you need first

- A theia checkout that is activated (`source env.sh`, guide `source-tree`).
- For your own app: a workspace beside the checkout, made by `theia init --name demo` (guide `app`). It already
  holds `manifest/demo/rig.py`, one machine named `central`. With `--with-services` that rig also holds the
  platform's services.
- The generated base, made from the workspace's root after each change of the model:
  `artheia gen-manifest system/demo/component.art manifest/demo/manifest.py`.

The theia checkout has one rig itself: `manifest/services/rig.py`, the runtime of every board. Its two machines are
named by **role**: `master` (all services and the shared store, etcd) and `zonal` (a further board, only `shwa`).
You do not write another one for a new board.

## Steps

All from the workspace's root, in a shell where the framework is activated for this workspace: `source setup_local.sh`.

1. **Make the rig's folder.** `manifest/bench1/__init__.py` (empty) and `manifest/bench1/rig.py`. Start from the
   file that `theia init` wrote: it loads the generated base and re-exports what the serializer reads.

2. **Describe the machines and place the processes.** Two machines as an example:

   ```python
   from artheia.manifest.algebra import Append, Explicit
   from artheia.manifest.deployment import (
       ApplicationLayer, ApplicationSetLayer, DeploymentLayer, ExecutionLayer,
       MachineLayer, MachineSetLayer, ProcessLayer)
   from manifest.demo.manifest import (            # the generated base and its side data
       DEPLOYMENT as BASE, PROCESS_CONFIG_DEFAULTS, PROCESS_NODES, PROCESS_PARAMS)
   from manifest.demo.executor import SUPERVISORS

   RIG = BASE.combine(DeploymentLayer(
       machines=MachineSetLayer(machines={
           MachineLayer(name="master", role=Explicit("master"), etcd=Explicit(True),
                        arch=Explicit("aarch64"), cores={0, 1, 2, 3},
                        machine_states={"Startup", "Running"}),
           MachineLayer(name="zonal", role=Explicit("zonal"),
                        arch=Explicit("aarch64"), cores={0, 1},
                        machine_states={"Startup", "Running"}),
       }),
       execution=ExecutionLayer(processes={
           Append(ProcessLayer(name="planner", machine=Explicit("master"))),
           Append(ProcessLayer(name="sensor", machine=Explicit("zonal"))),
       }),
       applications=ApplicationSetLayer(applications={
           Append(ApplicationLayer(name="demo", host_machine=Explicit("master"))),
       }),
   ))
   ```

   Every process needs a place: `machine=Explicit("<name>")`, or `machines={"a", "b"}` when the same process runs
   on several. The application's name is the one the generated base has.

3. **Change what the base says** with edits: `Append(X(name=..., field=Explicit(...)))` changes the member of that
   name or adds it, `Remove(X(name=...))` takes it away. All fields and rules:
   [references/manifest-py-syntax.md](references/manifest-py-syntax.md).

4. **Keep the side data.** The serializer reads four more names from the rig's module. Without `SUPERVISORS` no
   child is started; without `PROCESS_NODES` the tree has no node data; without `PROCESS_PARAMS` and
   `PROCESS_CONFIG_DEFAULTS` no `config/` files are written.

5. **Settings for one machine only** do not go into the rig. Put them in `deploy/config/<machine>/<process>.json`,
   or `deploy/config/<machine>/executor.json` for the tree, for example a service that must not start:

   ```json
   {"children": [{"name": "services_sup", "children": [{"name": "tsync", "run_on_start": false}]}]}
   ```

6. **Write the manifest:** `theia manifest bench1`

   | Option | Meaning |
   |---|---|
   | `--attr NAME` | another exported layer of the same file instead of `RIG` |
   | `--tipc-netid N` | the number that keeps this rig's TIPC network apart from another on the same wire (also `$THEIA_TIPC_NETID`) |
   | `--out DIR` | another folder, for a look only: `theia dist` cannot use it |

   It checks the TIPC addresses, validates the rig, and writes `dist/manifest/`.

## How you know it worked

- The last line names the machines: `theia manifest [bench1]: 2 machine(s) ['master', 'zonal'] → <workspace>/dist/manifest/`.
- `dist/manifest/` holds `machines.json`, `BUILD.bazel`, and for each machine `machine.json`, `execution.json`,
  `service.json`, `application.json`, `executor.json` and `config/`.
- `machines.json` has the keys below. Look at `on` and `machine_index`.

| Key | Meaning |
|---|---|
| `machines`, `rig` | the machine names; the rig's name, which also names its software package |
| `apps` | one entry for each application that is not the platform's: `app`, `rig`, `application`, `roles`, `arity`, `on` (the machines that run it). Empty: this is a runtime manifest |
| `role_map`, `machine_index` | machine to role; machine to number, 0 is the master |
| `tipc_netid` | only when given |
| `app`, `application`, `roles`, `arity`, `on` | the same as in `apps`, when there is exactly one application |

- `execution.json` of each machine lists the processes you placed there, and `executor.json` has them in its tree.

## Traps

- **A plain member does not override.** Two plain sets are joined by name and the lower member stays. To change a
  member of the base, use `Append(...)`. One set holds plain members or edits, never both.
- **Take away all of it.** `Remove` a process and also its service instances and its name in the application, or
  the validation refuses the rig (`provided_by` names a process that is not there).
- **A package for two machines and their names.** A board with the runtime alone knows itself as `master` or
  `zonal`. `theia-update` takes the part of a package that has the running tree's machine name; a package with
  several machines and none of that name is refused. Name the machines of a several-board rig `master` and `zonal`.
- **The tree of a package is the whole tree.** A rig without the services, put on a board that runs them, stops
  them. For a board use a rig made with `--with-services`.
- **Services that need hardware.** The runtime's own rig holds back `nm`, `fw`, `tsync` and `rds` (`run_on_start`
  false, in `manifest/services/rig.py` and `deploy/config/master/executor.json`). A workspace's rig is built on the
  generated services manifest and does not inherit that. If the board lacks what they need, hold them back with
  step 5, or they fail again and again and end the tree.
- **Do not edit `dist/manifest/`.** Every run writes it anew. Lasting changes go into the rig or `deploy/config/`.
- **These settings reach the local start and the base plane, not a software package.** For a board, colony applies
  `deploy/config/<role>/` and `deploy/config/<rig>/` when it installs the runtime (guide `provision-deploy`). Only the
  tree (`executor.json`) travels in a package.
- **An override of a file that was not written is skipped.** A name that matches no process changes nothing.
- **Test processes** (`test_only=Explicit(True)`) go on a layer of their own beside `RIG`. Every production build
  refuses a manifest that holds one.
- `theia manifest` also writes a development certificate set into `dist/manifest/<machine>/certs/`. It is for the
  local machine. Never commit or copy it. Rules: guide `security`.

## Where it is defined

- `artheia/artheia/manifest/algebra.py`, `deployment.py`, `supervisor.py`
- `artheia/artheia/cli.py`, `serialize_manifest_cmd` (`artheia` is a repository of its own, a submodule of theia)
- `tools/theia.py`, `cmd_manifest`, `_apply_config_overrides`, `cmd_init`
- `manifest/services/rig.py`, `deploy/config/master/`
- `platform/runtime/ota/update/theia_update.cc`, `Board::machine_folder`
