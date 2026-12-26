# The `.art` language

The truth is `artheia/artheia/grammar/artheia.tx` in the `artheia` repository, and the checks in
`artheia/artheia/model/`. This page is a summary. When in doubt, read the grammar: it is commented.

## File

```
package system.pilot            // optional line, but every real file has it
import system.services.sm.*     // all imports come before the first declaration
// declarations
```

- `package.art` and `component.art` in one directory are merged into one model. Their `package` lines must be the same.
- `import a.b.*` is looked up in the directory `a/b/`, in this order: `system.art`, `cluster.art`, `package.art`,
  `component.art`.
- A name may be written bare when it is unique, else with its package in front.
- Comments: `//` and `/* */`.

Top-level declarations: `message`, `enum`, `interface`, `node`, `composition`, `cluster`, `bus`, `gateway_route`.

## message and enum

```
message Status {
    uint32 seq
    string label = "none" [max_size:32]
    repeated Item items   [max_count:8]
    Mode mode
    reserved old_field
}
enum Mode { IDLE = 0  RUNNING = 1 }
```

- Types: `int32 int64 uint32 uint64 sint32 sint64 fixed32 fixed64 sfixed32 sfixed64 float double bool string bytes`, or
  the name of a message or enum.
- The tag of a field is its position, counted from 1. `reserved` keeps a slot of a deleted field.
- `= value` is a default. It is not part of the wire. It seeds the stored config at first start and feeds migrations.
- Options go to nanopb: `max_size`, `max_length`, `max_count`, `fixed_count`, `callback`. Without them: 64 for strings and
  bytes, 16 for lists.

## interface

```
interface senderReceiver LogStream { data LogRecord record }        // one way: cast or broadcast

interface clientServer Ctl {                                        // request and reply: call
    operation Start(in r: StartRequest) returns StartReply
    operation Stop()
}
```

Directions are `in`, `out`, `inout`. Parameters and `returns` may be left out.

## node

The parts must stand in this order; all but `tipc` are optional.

```
node atomic Name {
    tipc type=0xD0010001 instance=0
    path = "/usr/sbin/tool"        // node prebuilt only
    requires_timers
    requires_rds
    reporting = false
    tag = "NAM"
    config NameConfig
    ports  { ... }
    params { ... }
    rds    { ... }
    statem { ... }
}
```

| Kind | Meaning | C++ base class |
| --- | --- | --- |
| `atomic` | handles messages | `GenServer`; with `statem`, `GenStateM` |
| `runnable` | a free worker | `GenRunnable` |
| `prebuilt` | wraps a program that is not Theia's: starts it, sends its output to the log, stops it | generated `GenRunnable` |

| Part | Meaning |
| --- | --- |
| `tipc` | the address. Required, unless the node is `extern` or inherits it. Unique in the system |
| `requires_timers` | the node uses timers |
| `requires_rds` | the process links the shared-memory streams. Without it an `rds` block gives a warning, and the process aborts at the first stream |
| `reporting` | default `true`: the node sends heartbeats and the supervisor watches it |
| `tag` | a short id for log lines. Default: the node's name |
| `config M` | the message type of the stored settings, kept by `per` |

`node atomic B prototype A { tipc ... }` takes over everything from A that B does not declare itself. A part that B
declares replaces A's part as a whole. Tracing needs no declaration: it is switched on at run time.

### ports

| Port | Interface | The node |
| --- | --- | --- |
| `server x provides I` | clientServer | answers calls |
| `client x requires I` | clientServer | calls |
| `sender x provides I [reliable or best_effort]` | senderReceiver | sends |
| `receiver x requires I [reliable or best_effort] [conflate]` | senderReceiver | receives |

(The brackets mean "optional"; they are not written.) `best_effort` is for feeds such as logs, where a loss must not
block the sender. `conflate` keeps only the newest message that waits: for a feed of states into a slower reader.

### params

```
params {
    period_ms : uint32 = 10
    const unit_id : string = "a1"
}
```

Types: `int32 int64 uint32 uint64 float double bool string`. The values become `config/<process>.json`, are read once at
start, and need a restart to change. `const` marks a value that must not be changed later.

Every node also understands, without declaring them: `enabled`, `start_delay_ms`, and in C++ `handler_limit_ms`.

### rds

```
rds {
    stream frames { role=writer chunk_size=1048576 history=4 }
    stream left   { role=reader from=cam_left.frames history=4 }
}
```

`from` names the writer's prototype and, if it differs, the writer's stream. Only readers have it.

### statem

```
statem {
    states [Off, Starting, Running]
    initial Off
    data SmData
    on Off:
        event PowerOn → Starting after 30s
    on Starting:
        event Ready → Running
        timeout → Off
    on Running:
        event PowerOff → halt
}
```

`after` arms the state's timeout; units are `ms`, `s`, `m`, `h`. `halt` ends the state machine.

## composition and cluster

```
composition Drive {
    prototype SpeedNode  speed
    prototype TorqueNode torque on process P1
    composition Extras   extras
    connect speed.out to torque.speed_in
}

cluster Applications {
    composition Drive drive
    connect drive_ctl.out to monitor.in
}
```

- `prototype` makes one instance of a node. Its name is unique in the whole model and is the node's name at run time.
- `on process P1` is a CPU affinity hint.
- A nested `composition` is spliced into its parent.
- `connect` in a composition is inside the process; in a cluster it goes over TIPC between processes. The two ports must
  have the same interface, one providing and one requiring it.
- The member name in the cluster (`drive`) is the name of the process.

## extern

```
import system.supervisor.*
extern composition Supervisor { }
```

A forward declaration of something defined in an imported package. The body must be empty. It may stand before `node`,
`composition`, `cluster` and `interface`. A message has no `extern`: `message Name { }` alone is its forward declaration.

`system/system.art`, `system/services/cluster.art` and the scaffold still have empty bodies without `extern`. They work;
write new ones with `extern`.

## bus and gateway_route

```
bus kcan kind = can channels = [A, B]
gateway_route SpeedPublisher {
    can id=0x42 bus=kcan dlc=8
    direction = in
}
```

A route is `signal=<Message>`, `can ...` (`id`, `bus`, `channel_idx`, `dlc`, `extended_id`, `rtr`) or `flexray ...`
(`slot`, `bus`, `channel`, `cycle`, `pdu_offset`). They occur in generated AUTOSAR models (guide `autosar`).

## Check and edit

```sh
artheia parse <file.art>            # -L N: depth; -f NAME: one element; --no-recurse: this file only
```

Common errors: an import after a declaration; a node without `tipc`; an `extern` with a body; `->` for `→`; `provides`
with the wrong kind of interface; parts of a node in the wrong order. The language server is `artheia-lsp`; clients for
VS Code and Emacs are in `theia/contrib/editors/`.
