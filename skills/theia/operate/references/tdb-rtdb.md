# tdb and rtdb: the verbs

Both share one set of verbs (`tools/tdb/tdb_commands.py`). `tdb` goes over TIPC on this host, `rtdb` over gRPC to com.

## Options before the verb

| Tool | Option | Meaning |
|---|---|---|
| tdb | `-i N[,N]` | the supervisor(s) to ask, by instance |
| tdb | `--proto DIR` | a further folder of `.proto` files, to decode messages of another package; repeat it, or set `THEIA_PROTO_PATH` |
| rtdb | `-t`, `--target host:port` | com to ask; default `127.0.0.1:7700` |
| rtdb | `-i N` | the machine, by index |

## Shared verbs

| Verb | What it does |
|---|---|
| `apps [name] [--follow [s]]` | the supervision tree |
| `ps [--follow [s]]` | processes and threads: id, load, memory, state |
| `ps <name>` | one process or node: uptime, memory, restarts, last exit code |
| `supervisor` | facts of the host |
| `info` | host, build, start time |
| `trace`, `trace <node>`, `trace <node> <KIND> [off]`, `trace <node> off`, `trace off` | show or set tracing; `--instance N[,M]` for a node with several instances |
| `trace-config` | the stored trace settings |
| `tracecat [--json] [--count N]` | follow the trace stream |
| `logcat [<tag>:<level> ...] [--json]` | follow the log stream; the tag may hold `*` |
| `loglevel [node [trace\|debug\|info\|warn\|error]]` | show or set |
| `restart <name>` | restart a child |
| `terminate <name>` | stop a child and hold it |
| `wifi scan [iface]`, `wifi status` | the wireless networks in range; the state of the network |

`tdb` only: `wifi add <ssid> [psk] [priority]`, `wifi rm <ssid>`, `wifi confirm`, `wifi abort`, `vpn on|off`. In `rtdb`
these are not connected yet.

A change of the network settings has two steps. It is applied, then it waits for `wifi confirm`. Without that word it
goes back by itself, so a wrong setting does not cut the machine off for good.

## Only tdb

| Verb | What it does |
|---|---|
| `get-snapshot <label> [--schema FILE] [--dir DIR]` | the stored settings as JSON; see `config-migration` for the folder to give |
| `clusterid` | the TIPC network id of this host |

## Only rtdb

| Verb | What it does |
|---|---|
| `repl` | a prompt |
| `machines` | the machines com knows, with index and name |
| `schemas`, `snapshot` | the settings store, read through com |
| `sw` | do not use: it reads a message that the update service no longer has |

`rtdb tracecat` uses port 7710 and `rtdb logcat` port 7711 of the target's host. A firewall that opens 7700 only stops
both.

## The stubs of rtdb

`source env.sh` makes the gRPC stubs again when the `.proto` is newer. By hand, from the theia root:

```sh
./tools/rtdb/gen_protos.sh
```

## TLS of rtdb

| Variable | File |
|---|---|
| `THEIA_COM_TLS_CA` | the authority that signed com's certificate |
| `THEIA_COM_TLS_CLIENT_CERT`, `THEIA_COM_TLS_CLIENT_KEY` | your own certificate and key |
| `THEIA_COM_TLS_NAME` | the name to check when you connect by address |

Example, from a workspace whose machine is `central`:

```sh
C="$PWD/dist/manifest/central/certs"
export THEIA_COM_TLS_CA="$C/ca.crt" THEIA_COM_TLS_CLIENT_CERT="$C/client.crt" THEIA_COM_TLS_CLIENT_KEY="$C/client.key"
rtdb ps
```

These are developer's certificates. Who may do this on a real machine, and with which proof: see the guide `security`.
