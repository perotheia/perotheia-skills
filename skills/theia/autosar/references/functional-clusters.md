# The functional clusters, one by one

For each: model in `system/services/<fc>/package.art`, code in `services/<fc>/impl/`. "Ask" shows a call that only
reads; run it from a workspace with the services. "Settings" are config (stored, may change while it runs) or params
(a file, read at the start); see `config-migration`.

## com: communication

The bridge between the inside (TIPC) and the outside (gRPC). `ComGrpcProxy` serves the supervisor's view, settings,
network and update calls on port 7700; `TraceForwarder` the traces on 7710; `LogForwarder` the logs on 7711. com takes
its certificate from files or from a key slot of `crypto`. Param: `grpc_listen`. Rules of the door:
`services/com/README.md`.
Ask: `theia call ComDaemon Ping`.

## crypto: keys

One node, `CryptoProvider`. Callers name a **slot** and never see the private key. Two interfaces: one with a context
(create, start, update, finish) for data of any length; `CryptoOneShotIf` for small ones (`Hash`, `Sign`, `Verify`,
`GetCert`). OpenSSL does the work; a slot can be sent to a hardware provider. Config: `CryptoConfig` with the folder of
the slots and which provider serves which slot. Who may use a key: see the guide `security`.

## diag: diagnostics

`DoipServer` listens on TCP 13400 for a tester (DoIP, ISO 13400) and hands UDS requests to `UdsRouter`. Served: session
control (0x10), read data (0x22), write data (0x2E), fault codes (0x19), tester present (0x3E). Any other service gets
"not supported", also SecurityAccess (0x27). AUTOSAR calls this cluster `dm`. It has no login: see Traps in the guide.

## fw: firewall

`FwDaemon` writes rules for nftables, the packet filter of Linux, and applies them. The base: incoming traffic is
dropped, except com's ports and the local loop. Files `*.nft` in the folder `fw_d_dir` (`config/fw.d`) are added. It
filters IP only, never TIPC. Config `FwConfig`: `dmz_tcp_ports`, `default_policy`, `grpc_client_cidrs`, `mgmt_iface`,
`egress_policy` and more; the comments in `package.art` explain each. It needs the right to change the network.
Ask: `theia call FwDaemon GetFirewallStatus`. `FW_DEGRADED` means: the rules you want are **not** in force.

## idsm: intrusion detection

`IdsmDaemon` looks for listeners and programs that should not be there, by reading `/proc` and the socket list, and, on
a host with eBPF, takes events from the kernel. Each finding goes into the trace stream as kind SECURITY. Config
`IdsmConfig`: `expected_listeners`, `known_fcs`, `elf_digests`, `escalate_severity`.
Ask: `theia call IdsmDaemon GetIdsStatus`. Today a severe finding is counted and logged; the port to `sm` is declared
and nothing is sent on it.

## log: logs and traces

Logs do not travel between processes: each process writes to its own target (`THEIA_LOGGER`). `LogStreamPump` reads
those files while somebody listens and sends the lines out. `TraceStreamPump` takes the trace records of all nodes and
sends each one to all listeners. Nothing is kept: who joins late misses what was before. Which node is traced, the
supervisor remembers, not `log`. See `operate`.

## nm: network

A state machine that says how far the network is:

`NETWORK_OFF`, `LINK_AVAILABLE`, `WIFI_ASSOCIATED` (wireless only), `IP_ACQUIRED`, `VPN_ESTABLISHED`,
`NETWORK_OPERATIONAL`; `DEGRADED` when a step is lost.

`NmPoller` reads links, addresses, the wireless link (`iw`) and the tunnel (`tailscale status`, else `wg show`). By
default it only watches. With `auto_connect` it joins a known wireless network (`wpa_cli`), with `auto_vpn` it brings
the tunnel up. Changes through `NmCfgGate` are applied, then need `ConfirmConfig`, else they go back.
Ask: `theia call NmDaemon GetNetworkStatus`.
Its config can hold a wireless password and a tunnel key. Never commit such a file.

## osi: operating system interface

`OsiCtl` measures CPU and memory of each process and sets limits with Linux control groups (`cpu.max`, `memory.high`,
below `theia.slice`). It starts no process; the supervisor does. It is not the OSI network model. Without the right to
write control groups it only measures.
Ask: `theia call OsiCtl GetResourceStatus`.

## per: persistency

The only process that talks to etcd. `PerClient`: `GetConfig`, `PutConfig`, `WatchConfig`. `PerManager`: schemas,
snapshots, migration. A changed value is sent to the nodes that watch it as `ConfigUpdated`. If etcd is away at the
start, `per` keeps values in memory; if it goes away later, reads and writes are refused until it is back. Params:
`etcd_endpoint`, `snapshot_dir`. See `config-migration`.

## phm: health

`PhmGate` counts what goes wrong for each process and node: restarts and missing heartbeats (from the supervisor),
calls that took too long, wrong order or state (`PhmCheckpoint`, sent by applications), and health reports of the
services. `PhmFsm` turns that into `OK`, `WARNING`, `DEGRADED`, `FAILED`, tells `sm`, and keeps the fault codes for
`diag`. Config `PhmConfig`: limits, and `entity_policies` for single processes.
Ask: `theia call PhmGate GetHealthStatus`.

## rds: raw data stream

Large data through shared memory: `rds.md`.

## sm: state management

`SmDaemon` holds the state of the machine: `OFF`, `STARTING`, `RUNNING`, `DEGRADED`, `UPDATE`, `SHUTDOWN`, and for a
vehicle `PARKED`, `READY`, `DRIVING`. A vehicle state must be repeated within 3 seconds, else it falls back to
`RUNNING`. `SmGate` takes the events (`SystemBoot`, `StartupComplete`, `UpdateRequest` and so on); the state machine
itself takes none from outside. `FunctionGroupSm` keeps a state for each **function group** (machine, platform,
network, host services, applications). That state is a record: it starts and stops nothing. `phm` and `nm` feed it
through `FgGate`.
Ask: `theia call SmDaemon GetState`. In a script on the board: `theia-state --is PARKED` (see `diagnose`).

## tsync: time

Keeps the clocks of several machines together. `ptp4l` and `phc2sys` (from linuxptp) run as children of the
supervisor. An outside source, such as a satellite receiver's service, registers with `RegisterTimeSource` and sends
`TimeObservation`; `TsyncCtl` takes the best live one. It sets the system clock only when the config
`discipline_clock` is true. State: `UNAVAILABLE`, `UNLOCKED`, `HOLDOVER`, `LOCKED`. On a developer's machine
`UNAVAILABLE` is normal.
Ask: `theia call TsyncCtl GetSyncStatus`.

## ucm: updates of several boards

It installs nothing. Each board is updated by its own update program; `ucm` keeps one record, the **campaign**: which
board takes which release, and whether all are ready. States: `CMP_NONE`, `CMP_OPEN`, `CMP_HELD` (waits for a person),
`CMP_GO`, `CMP_DONE`, `CMP_BACK`, `CMP_BROKEN` (some kept it and one did not: a person decides). Calls: `Start`, `Go`,
`Back`, `GetCampaign`, `GetBoard`. Params: `open_budget_s` (1200), `go_budget_s` (2100), `require_user_confirm`,
`enforce_sm`, `enforce_nm`, `enforce_phm`, `window_start_min`, `window_end_min`. One per vehicle, on the board with the
settings store. See `ota`.
Ask: `theia call UcmDaemon GetCampaign`.

## shwa: accelerator and host figures

`ShwaDaemon` sends load, memory, temperature, power and fan every `poll_ms`, and sets the power mode of a Jetson board.
Which board code is built in is chosen when you build: the plain host by default, the Jetson code with
`--define jetson=on`. Config `ShwaConfig`: `poll_ms`, `power_mode`, `jetson_clocks`.
Ask: `theia call ShwaDaemon GetAccelStatus`.

## exec and core

`exec` is the supervisor. `services/nop/` holds only a description that points to it. `core` is a note.
