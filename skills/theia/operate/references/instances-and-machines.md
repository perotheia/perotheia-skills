# Several stacks on one host, several machines in one system

## Two stacks on one host

From the workspace: `theia start -d --instance 3`. The stack is kept apart from the default one:

| What | Default stack | Stack N |
|---|---|---|
| the supervisor's address | `0x80020001:0` | `0x80020001:N` |
| logs | `/tmp/theia/` | `/tmp/theia/i<N>/` |
| settings in etcd | `/theia/config/` | `/theia/i<N>/config/` |
| shared-memory streams | `<Writer>` | `<Writer>@N` |

Ask it with `tdb -i 3 ps`, `theia call <node> <op> --instance 3`, `theia tap ... --instance 3`.

Ports are not kept apart: two stacks with com both want 7700, 7710 and 7711. Give the second one other addresses with
`THEIA_COM_LISTEN`, `THEIA_COM_TRACE_LISTEN` and `THEIA_COM_LOG_LISTEN`, or leave com out of it.

`theia start` refuses when the address is taken. The usual cause is a stack of another workspace that still runs: go
there and `theia stop`.

## Several machines

Three names that are easily confused:

| Name | Example | Where it is used |
|---|---|---|
| role | `compute` | the rig's description: what a machine is for |
| machine name | `compute` or `zonal-1` | the folder under `dist/manifest/` and `install/`, and `machines.json` |
| host name | `bench1` | the network; where you deploy to |

`machines.json` gives each machine an index. The supervisor adds that index to the instance of every node, so the same
node on machine 1 has instance 1.

- See them: `rtdb machines`.
- One machine: `rtdb ps <name>`, or `rtdb -i <index> ps`.
- One node on machine 1: `theia call <node> <op> --machine 1`. This works only from a host inside the same TIPC cluster.

How a rig with several machines is described: guide `rig`. How its machines get their software: `provision-deploy`.
