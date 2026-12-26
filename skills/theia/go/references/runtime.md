# The Go runtime, function by function

Package `theia`, import path `github.com/perotheia/theia/go`. Truth: the files in `go/`. In generated code `s.n` is the
node with the generated methods; it contains the `*theia.Node`.

## Process (`process.go`)

| Function | Does |
| --- | --- |
| `NewProcess(name)` | reads `--tipc`, `THEIA_LOGGER`, `THEIA_LOG_LEVEL` and the config file. `THEIA_PROCESS_NAME` replaces the name |
| `p.Node(name, addr)` | adds a node |
| `p.Go(name, fn)` | runs `fn` beside the nodes. Its context ends on SIGTERM; an error ends the process |
| `p.Fail(err)`, `p.Stop()` | end the process, with or without an error |
| `p.Run()` | serves, and returns the exit code: 0, 1, or 78 when an address is taken |
| `p.StopTime` | limit of an orderly stop, 1.5 s. Keep it below the child's `shutdown` time in the manifest |

On SIGTERM every node finishes its mailbox. After half of `StopTime` the nodes' contexts end. After all of it the process
prints all goroutines and exits with 1. A second signal ends it at once.

## Node (`node.go`)

| Function | Does |
| --- | --- |
| `OnInit(fn)`, `OnStop(fn)` | first and last thing that runs in the node |
| `OnCast(n, fn)` | handler for casts and broadcasts of a type |
| `OnLatest(n, fn)` | the same, but a waiting message is replaced by the next (`conflate` in the `.art`) |
| `OnCall(n, fn)` | handler for calls with a request type |
| `Post(fn)` | runs `fn` in the node. False: the node is stopping |
| `After(d, fn)` | once, `d` from now; returns a timer to stop |
| `Every(d, fn)` | repeatedly; returns the function that ends it. No second run is queued while one waits |
| `Context()` | ends when the node must stop |
| `Log()` | a `log/slog` logger that follows the supervisor's level |
| `Params(&v)` | fills a struct from the node's section of the config file. Set the defaults first |

Register handlers before `Run`; later it panics. `Silent` turns the heartbeat off (`reporting = false`).

## Talking to a node (`ref.go`)

| Function | Does |
| --- | --- |
| `Peer(name, addr)` | a reference to a node as the `.art` declares it. In a stack started with `--instance N` it adds N |
| `NewRef(name, addr)` | the same for exactly this address |
| `r.Cast(ctx, m)` | sends, does not wait for the handler |
| `Call[*Reply](ctx, r, req)` | sends and waits for the reply |
| `CallInto(ctx, r, req, rep)` | a call with messages the program was not built with (`dynamicpb`, from descriptors) |

A reference connects at the first use and again after a failure. A message that failed is lost and the error says so;
nothing is sent twice. All messages through one reference arrive in order. While a peer is not there yet, the send tries
again until the context ends.

## Process groups (`groups.go`)

| Function | Does |
| --- | --- |
| `Join[*Msg](ctx, n)`, `Leave[*Msg](ctx, n)` | become or stop being a receiver of broadcasts of the type |
| `Watch[*Msg](ctx, n)` | keeps the list of members; needed before a broadcast |
| `n.Broadcast(m)` | sends to every member without waiting. `ErrNotWatched` without a `Watch` |
| `Members[*Msg](n)` | the members now |

The supervisor keeps the groups, so these need a running supervisor. A process that runs alone can still cast and call.

## Presence (`topology.go`)

`n.WatchAddrs(type, lower, upper, fn)` calls `fn(addr, up)` in the node when an address appears or goes, first for those
already there. A node that hangs still counts as there.

## Settings of the environment

| Variable | Meaning |
| --- | --- |
| `THEIA_CONFIG`, `THEIA_CONFIG_DIR` | the config file, or its directory (default `config`) |
| `THEIA_TIPC_SCOPE` | a value that begins with `c` makes the nodes visible in the whole TIPC cluster |
| `THEIA_LOGGER` | `stdio`, `null`, `file:PATH`, `syslog` |
| `THEIA_LOG_LEVEL` | `trace`, `debug`, `info`, `warn`, `error` |
| `THEIA_PG_SUPERVISOR_INSTANCE` | the number of a second stack on one host; set by `theia start --instance N` |

In a node's section of the config file, `"enabled": false` keeps the node from starting and `start_delay_ms` delays it.

## Limits

| What | Limit | Where |
| --- | --- | --- |
| payload of a cast, call or reply | 48 KiB less the 24-byte header (`ErrTooBig`) | `frame.go` |
| payload of a broadcast | 65,000 bytes | `frame.go` |
| a string | `max_size` less one byte, or `max_length` | `limits/`, from the `.options` file |
| bytes | `max_size` | same |
| a list | `max_count` elements | same |
| a call without a deadline | 3 s | `tipc.go` |
| the mailbox | none, as in C++: a sender never waits for a slow node | `mailbox.go` |

Size limits are registered by the generated message packages (`limits.go` in each) and checked for every message before it
is sent. For a message made from a descriptor they hold only after `limits.Set`.
