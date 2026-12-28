# The rig's layers: fields, edits and checks

How a deploy rig (`manifest/<rig>/rig.py`) composes a `DeploymentLayer`.
Source of truth: `artheia/artheia/manifest/algebra.py` (the monoid engine) +
`artheia/artheia/manifest/deployment.py` (the four ARA axes). This is the
deploy side: the `.art` model (guide `model`) describes the system, a rig describes
where and how it is deployed. Back to the task: [../GUIDE.md](../GUIDE.md).

`theia manifest <rig>` imports `manifest.<rig>.rig`, takes its `RIG` (or `--attr NAME`),
validates it, then writes the JSON of each machine.

## The four orthogonal axes

A `DeploymentLayer` is the product of four independent axes — each answers one
question and composes on its own:

| axis (field)            | layer types                         | question |
| ----------------------- | ----------------------------------- | -------- |
| `execution`             | `ExecutionLayer{processes}` of `ProcessLayer` | WHAT processes run, on which machine, sched/affinity |
| `service`               | `ServiceLayer{instances}` of `ServiceInstanceLayer` | HOW they talk (interface, instance id, endpoint, provided_by) |
| `machines`              | `MachineSetLayer{machines}` of `MachineLayer` | WHERE — the ECUs (name, arch, cores, states) |
| `applications`          | `ApplicationSetLayer{applications}` of `ApplicationLayer` | the AA grouping (which processes, which host) |

`combine()` folds each axis independently — there is no cross-axis coupling at
combine time (cross-axis CONSISTENCY is checked later by `validate()`).

## ConfigField — scalar precedence (the field-level monoid)

Every scalar field on a `*Layer` is a `ConfigField`. When two layers combine,
each field combines by these rules:

| marker        | meaning                                   | combine behaviour |
| ------------- | ----------------------------------------- | ----------------- |
| `Explicit(v)` | a concrete value                          | wins over anything below; upper Explicit wins |
| `Default(v)`  | a fallback                                | loses to a concrete base; else carries |
| `Undefined()` | not set (the monoid identity)             | inherits whatever the other side has |
| `Defer(fn)`   | computed at simplify time                 | upper Defer wins |

A field left `Undefined` with no default that's still unset at `simplify()` is
a **required-field error**. Use `Explicit("central")` to pin, `Default(0)` for a
fallback.

```python
MachineLayer(name="central", arch=Explicit("aarch64"), cores={0, 1, 2, 3})
ProcessLayer(name="tsync", machine=Explicit("central"))   # bind to a machine
```

## The fields

Name only what differs from the default. "Set" fields hold a Python set.

| Layer | Field | Default | Meaning |
|---|---|---|---|
| `MachineLayer` | `name` | | the machine; names are unique in a rig |
| | `arch` | `aarch64` | `x86_64` or `aarch64` |
| | `os` | `linux` | distribution tag |
| | `cores` | set | the core numbers it has |
| | `machine_states` | set | the function-group states |
| | `role` | the name | `master` or `zonal`: which part of the runtime manifest the board gets |
| | `etcd` | `False` | it holds the shared store |
| | `network_interfaces`, `os_packages`, `time_base`, `com_endpoint` | | written into `machine.json` |
| `ProcessLayer` | `name`, `executable`, `start_cmd` | | from the generated base |
| | `machine` | none | the one machine it runs on |
| | `machines` | set | several machines that all run it; joined with `machine` |
| | `cpu_affinity` | set | core numbers; each must exist on the machine |
| | `scheduling`, `priority` | `OTHER`, 0 | the scheduler's class and priority |
| | `mem_limit_bytes`, `memory_max_bytes` | none | see below |
| | `depends_on` | set | names of processes |
| | `resources` | `()` | `(("<source>", "<destination>"), ...)`: data files for the process, packed by `theia install` and `theia dist` only. A source `model:...` is fetched by the board later |
| | `test_only`, `ports` | `False`, `()` | see below |
| `ServiceInstanceLayer` | `name`, `interface`, `version`, `instance_id`, `binding`, `endpoint`, `provided_by` | version `1.0`, binding `tipc` | who offers what |
| `ApplicationLayer` | `name`, `host_machine`, `processes` | | the group that becomes one software package |

## Set fields — `Append` / `Remove` (the monoid set edits)

`processes`, `instances`, `machines`, `applications` are SET fields. A set field
holds **EITHER plain members OR a set of edits — never both**. To MODIFY a set a
lower layer contributed (e.g. `BASE`), the overlay carries edits:

- **`Append(X)`** — add `X`; or if `X` is `Identifiable` (every `*Layer` is) and
  a member with the same identity (`name`) exists, `combine()` them.
- **`Remove(X)`** — drop the member matching `X`. For an `Identifiable`, match is
  by the IDENTITY field only — write `Remove(ProcessLayer(name="p1"))`; the other
  fields are ignored. (Else by `==`.)
- **Plain on plain is a union by identity:** a plain member whose name the lower layer
  already has does not replace it, the lower one stays. To change one, use `Append`.
- In one edit set, **all `Remove`s apply before `Append`s** → `{Remove(X),
  Append(X')}` is a deterministic REPLACE (drop old, add new), order-independent.

```python
from artheia.manifest.algebra import Append, Remove, Explicit
from artheia.manifest.deployment import (
    DeploymentLayer, ExecutionLayer, ProcessLayer, MachineSetLayer, MachineLayer,
    ApplicationSetLayer, ApplicationLayer, ServiceLayer, ServiceInstanceLayer)

RIG = BASE.combine(DeploymentLayer(
    machines=MachineSetLayer(machines={
        MachineLayer(name="central", arch=Explicit("aarch64"), cores={0,1,2,3}),
    }),
    execution=ExecutionLayer(processes={
        Remove(ProcessLayer(name="p1")),                 # drop a BASE process
        Append(ProcessLayer(name="tsync", machine=Explicit("central"))),
    }),
))
```

### Deleting from BASE — the gotcha

`Remove`-ing a process is not enough if other axes still reference it. Removing
process `p1` while leaving its `ServiceInstanceLayer` (whose `provided_by="p1"`)
orphans the service → `validate()` REFUSES to serialize. Remove all the pieces:

```python
# rpi4 service-test rig — drop the demo apps entirely (derive the names from the
# apps manifest so it tracks demo changes):
_APP_PROCS = {p.name for p in _members(APPS.execution.processes)}
_APP_SVCS  = [s.name for s in _members(APPS.service.instances)]
_APP_APPS  = [a.name for a in _members(APPS.applications.applications)]

RIG = BASE.combine(DeploymentLayer(
    execution=ExecutionLayer(processes={Remove(ProcessLayer(name=p)) for p in _APP_PROCS}
                              | {Append(ProcessLayer(name=n, machine=Explicit("central")))
                                 for n in _SVC_PROCS}),
    service=ServiceLayer(instances={Remove(ServiceInstanceLayer(name=s)) for s in _APP_SVCS}),
    applications=ApplicationSetLayer(applications={
        Append(ApplicationLayer(name="services", host_machine=Explicit("central"))),
        *(Remove(ApplicationLayer(name=a)) for a in _APP_APPS)}),
))
```

(`_members` comes from `artheia.manifest.deployment`; `_members(layer.set_field)` folds a set field to its plain members — use it to
read what BASE contributed.)

## The rig shape

`serialize-manifest` reads the layer and four more names from the rig's module (the rig
that `theia init --name <name>` writes, `manifest/<name>/rig.py`, has this shape):

```python
from manifest.<name>.manifest import DEPLOYMENT as BASE   # gen-manifest output
from manifest.<name>.manifest import PROCESS_NODES        # per-process node metadata (prune to match RIG)
from manifest.<name>.manifest import PROCESS_PARAMS        # -> config/<process>.json
from manifest.<name>.manifest import PROCESS_CONFIG_DEFAULTS  # -> config/config-defaults.json
from manifest.<name>.executor import SUPERVISORS          # the supervision tree

RIG = BASE.combine(DeploymentLayer(...))   # the deployment (REQUIRED, via --attr)
```

- `BASE` = the generated deployment (open machines — no host bound); with
  `--with-services` the scaffold combines the framework's services manifest
  (`$THEIA_ROOT/manifest/services/manifest.py`) with the workspace's own.
  A rig binds machines + processes and applies its deploy delta.
- If a rig drops processes from `RIG`, prune `PROCESS_NODES` to match (a dict
  comprehension filtering the removed names) so the executor tree has no
  dangling children.

## Validation (run automatically by `theia manifest`)

`validate()` collects findings before anything is written. An error stops the command; there is no switch to skip
it. A rig can also check itself with `RIG.verify()`.

| Error | |
|---|---|
| a process without a machine, or on one that is not declared | give it `machine` or `machines` |
| a core in `cpu_affinity` that the machine has not | |
| a `ports` value that is not `("tcp"|"udp", 1..65535)` | |
| `provided_by`, `host_machine`, a process of an application or a `depends_on` that names nothing | usually a half `Remove` |
| two different processes on one TIPC endpoint | change the address in the model |
| a required field still `Undefined`, a `Defer` that cannot be computed, two members of one name | |

| Warning | |
|---|---|
| an application with no processes | |
| two instances of one interface with the same `instance_id` | |
| a circle in `depends_on` | |
| a process state that its machine does not have | |

The serializer then numbers the machines (`machine_index`): number 0 must be the master, that is the machine with the
role `master` or `central`, or with `etcd`, or named `central`; the others follow in the order of their names.

## A group that may fail alone: `on_limit`

A supervisor group (`SupervisorNode` in `executor.py`, a node with `children` in
`executor.json`) that uses up `max_restarts` in `max_seconds` ends the whole supervisor, and the
init system starts everything again. For children that must not take the rest with them, plugins
for example:

```python
SupervisorNode(name="plugins_sup", children=["radio"], on_limit="stop_group")
```

```json
{"name": "plugins_sup", "on_limit": "stop_group", "children": [...]}
```

At the limit the children of this group are left stopped, the healthy ones too; every other
group runs on. The log says `GIVEN UP on group plugins_sup` once, `tdb ps` shows `given up`
(`ChildState.flags`, bit 2, on the children's rows and the group's). `RestartChild` or
`StartChild` with a child's name starts that one, `RestartChild` with the group's name all of
them, each with a full budget. The default is `"escalate"`; the root cannot have `stop_group`.
A supervisor from before this ignores the word. A child that dies more slowly than the limit
counts is restarted for ever, as in any group.

## A group that comes with a package: the files of the tree

A plugin does not change `executor.json`. What it runs is one file, `/usr/lib/theia/tree.d/NAME.json` when the
image brings it, `/var/lib/theia/tree.d/NAME.json` when it is installed on the board (Theia `62fe5ec3` or later), and
whoever lays it tells the supervisor to look (today by hand or the plugin's package; `theia-update` is to do
it when an update brings plugins, which is not built yet). An image with a fixed set of plugins lays their files itself, as
files of its own packages; `theia-update` takes away only what it laid.

```json
{"name": "radio", "version": "1.2.0", "strategy": "one_for_one", "max_restarts": 3, "max_seconds": 5,
 "children": [{"name": "radio_daemon", "type": "worker", "restart": "permanent", "shutdown": 1000,
               "start_cmd": ["/usr/lib/plugins/radio/radio"],
               "nodes": [{"name": "radio_plugin", "tipc_type": "0x80010100", "tipc_instance": "0"}]}]}
```

```sh
theia-tree reload --check radio   # 0: its children run for 10 s without a restart; 1: why not
theia-tree list                   # every file, its version, and why one is refused
```

- One file is one group, called like the file, of workers only. `version` is for people (`tdb ps` shows it).
  The other words are those of `executor.json`. `on_limit` is `stop_group`: a plugin takes nobody with it.
- The groups start after the base tree, in the order of the file names. A supervisor that starts anew reads
  the same folder, so it has the same tree.
- `reload`: a new file starts its group, a changed one is stopped and started anew, one that is gone is
  stopped and out of the tree. A file with the same content is not touched, and what is held stays held.
- What an install step calls on a running board, after the programs and the file are laid: `theia-tree reload --check NAME`, once
  for each file of the package, and nothing else. A new file starts its group, a changed one starts it anew, and with `--check`
  one that is THE SAME does too, for its programs may be new: the `version` need not move. 1 is the step's failure. It takes
  10 s or more. Do not restart the group beside it.
- The way back is the same call after the former package is laid again. Did the former one have no such file, or is the package
  taken out: the file away, then `theia-tree reload` without a name.
- Refused, with the reason in the log, in `theia-tree list` and in `tdb ps`: a name or a TIPC address that the
  base tree or an earlier file has; a group in the group; a child `X` beside a group `X_sup`; a program that is
  not an absolute path, that is missing, or under `/opt/theia`; a `shutdown` over 30 s. A refused file does
  not keep its former group: that is stopped. The other files are taken.
- Only root may be able to write the folder, the file, the program and the folders above them. `THEIA_TREE_DIR`
  names another folder for a test; there they may be the supervisor's own user's too, and the log says so.
- A changed `executor.json` is not taken by a reload, which then refuses as a whole: restart the supervisor.
- When an image is built: `theia-tree check EXECUTOR_JSON /usr/lib/theia/tree.d ROOTFS`.
- The two folders are read in that order, by the same rules: a name the image's folder has is the image's, and the
  installed file is refused. `theia-tree list` shows an installed file as `/var/lib/theia/tree.d/NAME.json`.
- `"user": "NAME"` runs a child as that user, with its groups, `HOME`, `USER` and `LOGNAME`, `CAP_SYS_NICE` and
  `no_new_privs`. A file may name only a user of the root's `"child_users": [...]` in `executor.json`, never root; the
  supervisor needs `cap_setuid,cap_setgid` (theia-runtime's postinst sets them). Without `user`: the supervisor's;
  but when `child_users` names any, every child of a file must have one (Theia `8e53cb35`): a child of the supervisor's
  own user could write its install and its control groups, and pass for another child. A group's own users need no
  listing: the one called like the group, and `GROUP.SOMETHING`. A file in `/var/lib/theia/tree.d` always names a
  user, and only its group's own (the installer makes it). The supervisor needs `cap_kill` beside `cap_setuid` and
  `cap_setgid` to stop such a child (theia-runtime 0.3.8 sets it); without it, it refuses to start one.
- `"rtprio_limit": N` (0 to 99) is the child's `RLIMIT_RTPRIO`, for a program that raises its own threads (PipeWire's
  module-rt). Over the supervisor's own hard limit the child does not start; raise that in the supervisor's unit.
- `theia-tree restart NAME` starts a child or a group again, also a `temporary` one that has ended: what a udev rule
  calls when a device comes.
- More words of a child (Theia `7b073aa5`, packages 0.3.6), each what a systemd unit said:
  `"sys_nice": true` (CAP_SYS_NICE; off by default for a child with a `user`), `"env_files": ["-/etc/x.env"]`
  (NAME=VALUE, root's alone, read at each start; `$NAME` / `${NAME}` in an argument is replaced when the child's env or
  these files set NAME, any other `$` is left to the program), `"umask": "0077"`, `"core": false`,
  `"address_families": ["unix", "inet"]` (any other socket fails, by seccomp), `"needs_path": "/dev/x"` or a list (waits for all,
  spends no restart, is not missing at boot). A group's `"retry_after_s": N` starts it again N s after it gave up.
- A child exiting with 78 (its TIPC address is served by another process) is not restarted. With `memory_max_bytes`
  its swap is 0. No mount namespace: what a child may write is what its own user may write.

## How much memory a child may use: `memory_max_bytes`

```python
ProcessLayer(name="radio", ..., memory_max_bytes=Explicit(64 * 1024 * 1024))
```

In `executor.json` it is `"memory_max_bytes": 67108864` in the worker's entry. It counts real memory, of
all the child's processes together, held by a control group. Over it the kernel ends the child, the log
says `OVER ITS MEMORY LIMIT`, its row in the state call has `ChildState.flags` bit 3 until it ends another
way, and the restart type and the group's `on_limit` apply as for any death.

`mem_limit_bytes` is something else: address space (`RLIMIT_AS`). A process with ten threads reserves
hundreds of megabytes that it never uses, so give it only as a wide bound, or not at all.

The supervisor needs a control group it may divide: `Delegate=yes` in the `[Service]` part of its systemd
unit, cgroup v2 with the memory controller, and no other program in that unit. With the first such child
it moves itself and its children into `<its group>/supervisor`. Where that is not possible the child runs
all the same, and at each start the log says `runs WITHOUT its memory_max_bytes` and why. A supervisor from
before this ignores the word.

## A process for tests only, and its own ports: `test_only`, `ports`

```python
RIG_VIZ = RIG.combine(DeploymentLayer(execution=ExecutionLayer(processes={
    Append(ProcessLayer(name="viz", ..., machine=Explicit("central"),
                        test_only=Explicit(True),             # production builds refuse it
                        ports=Explicit((("tcp", 8090),)))),   # its own inbound port
})))
```

Put such a process on a layer of its own beside `RIG`, never on the base rig, and name the layer when
you serialize: `theia manifest <target> --attr RIG_VIZ`. `theia install` stages a `test_only` process;
`theia dist` and `theia release-swp` refuse a manifest that holds one.

`ports` are the process's own inbound ports, `("tcp"|"udp", 1..65535)` pairs; `validate()` reports any
other value. From them `theia install` writes `config/fw.d/<process>.nft`, one `accept` rule a port, and
the fw FC merges the files of `config/fw.d/` into its ruleset.
