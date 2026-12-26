# Operate: look into a running system

**Use this when** you want to see what a running stack does: processes, state, logs, traces, values, load.
**Not for** a group that does not start or a supervisor that gives up (`diagnose`), automated checks (`test`), changing a
release on a board (`ota`), or setting up a board (`provision-deploy`).

**Terms.** The **supervisor** starts, watches and restarts all processes of a machine. A **node** is one thread with an
address; a **process** holds one or more nodes. **com** is the process that serves the outside over gRPC. **TIPC** is
the kernel's message transport inside a machine or a cluster of machines.

## What you need first

- An activated source tree: `source env.sh` in the theia root, or `source ../theia/env.sh` in a workspace. It puts
  `theia`, `tdb` and `rtdb` on the path (see `source-tree`).
- For `tdb`, from the theia root: `./.venv/bin/pip install -r tools/tdb/requirements.txt` and
  `./.venv/bin/pip install -e 'artheia/[probe]'`.
- A running stack. From the workspace: `theia start -d` (see `app`).
- Who may do this, and with which proof: see the guide `security`.

## Which tool

| Tool | Reaches | Use it for |
|---|---|---|
| `tdb` | the supervisor of this host, over TIPC | a stack on your own machine |
| `rtdb` | com of any host, over gRPC, port 7700 | another machine; several machines |
| `theia observer` | com, over mutual TLS | the graphical view: load, tables, traces |
| `theia cast`, `theia call` | one node, over TIPC | send a message, ask a node |
| `theia tap` | any interface | record traffic, play it back |

## Steps

### 1. Is everything there

From the workspace:

```sh
tdb ps                      # processes and threads, and the tree files in use
tdb apps                    # the supervision tree
tdb ps --follow 2           # again every 2 seconds
tdb ps sm                   # one process: uptime, memory, restarts, last exit code
tdb info                    # host, build, start time
```

Read the state column: `running`, `stopped`, `terminating`, `given up` (the group used up its restarts), `given up, over
memory`. If the output says `TRUNCATED`, rows are missing.

### 2. Read the logs

| Where | What |
|---|---|
| `install/<machine>/supervisor.log` in the workspace | the supervisor, when started with `-d` |
| `/tmp/theia/<process>.log` | each process, by the default log policy |
| `/tmp/theia/i<N>/<process>.log` | the same for a stack started with `--instance N` |

Live, from any folder of the activated shell:

```sh
tdb logcat                  # all
tdb logcat sm:debug '*:warn'   # sm from debug, the rest from warn
tdb loglevel                # levels in use
tdb loglevel sm_daemon debug   # change one while it runs
```

### 3. Watch messages

A **trace** is a copy of each message a node sends or takes. It is off until you ask for it.

```sh
tdb trace sm_daemon              # on, all kinds
tdb trace sm_daemon STATEM       # only state changes
tdb tracecat                     # follow the stream; --json, --count N
tdb trace-config                 # what is on
tdb trace off                    # all off
```

Kinds: `CAST_OUT`, `CAST_IN`, `CALL_OUT`, `CALL_IN`, `STATEM`, `OTHER`. The supervisor remembers the setting and gives it
to a process that restarts, so switch it off when you are done.

### 4. Ask one node

From the workspace:

```sh
theia call SmDaemon GetState
theia cast CounterNode Inc --data '{"n": 5}'
```

Options: `--data` (JSON), `--instance N`, `--machine M`, `--timeout S` (call; 2.0 if not given). Enum fields take a
number or `<Enum>_<LABEL>`.

### 5. Restart or hold one process

```sh
tdb restart log             # restart now
tdb terminate log           # stop, and keep it stopped
```

`tdb restart` also brings a held process back. Both count as a restart in the process's record.

### 6. Look at another machine

```sh
rtdb -t bench1:7700 machines
rtdb -t bench1:7700 ps
rtdb -t bench1:7700 ps compute    # one machine of a system with several
rtdb -t bench1:7700 logcat
```

com on the target serves mutual TLS as soon as it has certificates. Then `rtdb` needs three files, given by
`THEIA_COM_TLS_CA`, `THEIA_COM_TLS_CLIENT_CERT` and `THEIA_COM_TLS_CLIENT_KEY`. For your own workspace they lie in
`dist/manifest/<machine>/certs/` after `theia manifest`. All verbs: `references/tdb-rtdb.md`.

### 7. The operator's window

From the workspace:

```sh
theia observer
```

It builds the program with Bazel the first time, takes the certificates of the workspace, and connects to com on this
host. Tabs and menus: `references/operator-gui.md`.

### 8. Record and replay

```sh
theia tap record rec1 --tipc <interface> --seconds 30
theia tap info rec1
theia tap replay rec1 --speed 1
```

Details and the stream half: `references/tap.md`. Stacks side by side and several machines:
`references/instances-and-machines.md`.

## How you know it worked

- `tdb ps` lists every process of the manifest as `running`, and `restarts` in `tdb ps <name>` stays the same over a
  minute.
- `tdb logcat` prints lines while the stack works.
- After `tdb trace <node>`, `tdb tracecat --count 5` ends by itself with five records.
- In the operator's window the machine is listed and its load moves.

## Traps

- **Certificates made after the start.** com reads them at its start. If you ran `theia manifest` or `theia observer`
  for the first time while the stack was up, stop and start the stack.
- **`rtdb` in a workspace does not find the workspace's certificates.** It looks under the framework's folder,
  `$THEIA_ROOT/dist/manifest/<machine>/certs`. Set the three variables of step 6.
- Without a CA file, `rtdb` and the window program itself fall back to a channel without TLS. Do not rely on it, and
  start the window with `theia observer`, which refuses that.
- **A developer's stack without certificates serves ports 7700, 7710 and 7711 on all interfaces with no login.** The
  switch `THEIA_COM_INSECURE=1` does the same on a board, and `THEIA_COM_DEBUG_RPCS=1` opens debug calls. None of the
  three is a way of working.
- Whoever reaches TIPC on the host can use `tdb`, `theia cast` and `theia call`; there is no login there. The
  default of `THEIA_TIPC_SCOPE` is this machine only. `cluster`, for systems with several machines, opens it to all of
  them: keep their network apart from others.
- `tdb` with no verb opens a prompt. `rtdb` with no verb prints help; its prompt is `rtdb repl`.
- `tdb machines` prints only a hint. Use `rtdb machines`.
- `rtdb sw` reads a message type that the update service no longer has. Do not use it.
- `tdb ps` answers for one stack. For another, `tdb -i N ps`.

## Where it is defined

- `tools/tdb/tdb.py`, `tools/tdb/tdb_commands.py`, `tools/rtdb/rtdb.py`, `tools/rtdb/rtdb_client.py`
- `tools/theia.py` (`cmd_start`, `cmd_observer`, `cmd_call`, `cmd_cast`), `tools/tap/tap.py`
- `tools/supervisor-gui/`, `services/com/README.md`, `services/com/impl/com_tls.hpp`

## Open

- `rtdb sw`, and the view of software updates in the window, still read the rows of an older update service. The source
  shows no newer reader. To see a campaign, ask the service: `theia call UcmDaemon GetCampaign`.
