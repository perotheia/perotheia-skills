# Tools: the MCP servers of a source checkout

**Use this when** an agent session should call Theia's tools directly, or a server does not start.
**Not for** how skills are linked into a session (the README of this repository), or what the tools' commands mean
(`model`, `app`, `test`, `operate`).

An **MCP server** is a small program that a session starts and talks to over standard input and output. It offers
functions, called **tools**. Theia has four: `artheia` (model and code generation), `theia` (build, start, inspect),
`rf-theia` (tests) and `work-with-me` (what the person edits).

## What you need first

- A theia checkout with the submodules `artheia` and `rf-theia`, and one virtual environment `.venv` in its root. All
  four servers use that one environment.

## Steps

### 1. Install what the servers need

From the theia root:

```sh
git submodule update --init artheia rf-theia
python3 -m venv .venv
./.venv/bin/pip install -e artheia/
./.venv/bin/pip install fastmcp httpx
./.venv/bin/pip install -e 'rf-theia/[mcp,dev]'
./.venv/bin/pip install -e 'artheia/[probe]'
./.venv/bin/pip install -r contrib/skills/work-with-me/requirements.txt
```

| Server | Needs |
|---|---|
| artheia | `artheia/` |
| theia | `fastmcp`, `httpx`; for cast, call and the `tdb_*` tools also `artheia/[probe]` |
| rf-theia | `rf-theia/[mcp,dev]` |
| work-with-me | its `requirements.txt` |

### 2. Open the session in the right folder

A server works on **one** folder, fixed at its start.

- **To work on the framework:** start the session in the theia root. The file `.mcp.json` there names the four servers:

  | Server | Command in `.mcp.json` |
  |---|---|
  | artheia | `artheia/run_mcp.sh` |
  | rf-theia | `rf-theia/run_mcp.sh` |
  | theia | `tools/run_mcp.sh` |
  | work-with-me | `.venv/bin/python contrib/skills/work-with-me/server.py` |

- **To work on a workspace:** start the session in the workspace root. `theia init` writes a `.mcp.json` there with the
  same four servers. They run from the framework's `.venv` and act on the workspace.

The paths in `.mcp.json` are relative, so the session must start in the folder that holds the file. Approve the servers
when the session asks.

### 3. Check them

Ask for one harmless answer of each: `list_generators` (artheia), `tdb_ps` (theia, with a running stack),
`list_scenarios` (rf-theia).

A server can also be started by hand, from the theia root: `./tools/run_mcp.sh`. It then waits for input without a
word; that is right. If something is missing, it says which `pip install` to run. End it with Ctrl-C.

## What each server offers

### artheia

| Tool | Does |
|---|---|
| `list_generators`, `describe` | the commands of the `artheia` program, and the options of one |
| `parse` | read an `.art` file and print its tree, or the error and its place |
| `check_addresses` | every node has an address of its own |
| `gen_fc`, `gen_fc_lib` | C++ code of a process, or of a library without `main` |
| `gen_manifest`, `gen_proto`, `gen_schema`, `gen_netgraph` | the named output |
| `gen` | any other command: `command`, and its `args` as a list |

### theia

| Tool | Does |
|---|---|
| `theia_init`, `theia_manifest`, `theia_install`, `theia_start`, `theia_stop` | the local loop; start always goes to the background |
| `theia_cast`, `theia_call` | send to a running node, or ask it |
| `tdb_apps`, `tdb_ps`, `tdb_trace` | the stack on this host; `tdb_trace` returns the next `count` records (50) |
| `rtdb_machines`, `rtdb_ps` | the machines, through com on this host |
| `colony_rigs`, `colony_deploy`, `colony_deployment_status`, `colony_deployment_log` | deployments through the colony service |

Releases (`release`, `release-swp`, `release-role`) are left out on purpose: a person runs them.

### rf-theia

| Tool | Does |
|---|---|
| `list_scenarios`, `list_keywords` | the suites, and the library's keywords |
| `run_scenario` | one suite: `scenario_path`, `timeout` (120 s), `tags`, `dryrun` |
| `create_scenario` | write a suite below the scenario folder |
| `get_test_results` | the results of a run |
| `analyze_trace` | a summary of a trace **file** |
| `tail_supervisor_log` | the last lines of any file you name |

### work-with-me

`watch_me`, `check_me`, `fix_me`, `ignore_me`, `focus_me`, `compare_me`, `undo_me`, `list_me`: follow the edits a
person makes and comment on them. See `contrib/skills/work-with-me/README.md`.

## Settings

| Variable | For | Default |
|---|---|---|
| `THEIA_INVOCATION_CWD` | the folder that `artheia` and `theia` work on | the theia root, or the folder of the session |
| `RF_THEIA_WORKSPACE` | the root for `rf-theia` | the folder that holds `rf-theia/` |
| `RF_THEIA_SCENARIOS` | the suites | `testing/scenarios` below that root |
| `COLONY_API_URL` | the colony service | `http://localhost:8081` |
| `COLONY_API_KEY` | the key for it | none |

Who may deploy, and with which proof: see the guide `security`. Put no key into `.mcp.json`; give it in the
environment of the session.

## How you know it worked

- The session lists the four servers as connected.
- `parse` on `system/services/sm/package.art` prints a tree with `SmDaemon`.
- `tdb_ps` shows the same rows as `tdb ps` in a shell.

## Traps

- **The wrong workspace.** No tool takes a workspace as an argument. A session started in the theia root builds and
  starts there, and the theia root itself is not a stack. For another folder start another session, or use the commands
  in a shell.
- After a change of a server's source, or after you installed something, restart the server. It keeps the old code.
- `gen_fc_lib` has no field for a namespace. Use `gen` with `command="gen-fc-lib"` and the option in `args`.
- `theia_init` cannot make a plugin with an id or shared packages. Use `theia init` in a shell.
- `rtdb_*` ask com on this host only. For another host use `rtdb -t host:port` in a shell.
- `tdb_*` and `rtdb_*` end after 90 seconds. `tdb_trace` waits for `count` records: on a quiet stack ask for few, and
  switch the trace of a node on first (`tdb trace <node>` in a shell; there is no tool for it).
- `run_scenario` with only skipped tests is not a pass (see `test`).
- `theia_install` may need `sudo` for the supervisor's capabilities. A server cannot type a password: run it in a shell.

## Where it is defined

- `.mcp.json`, `tools/run_mcp.sh`, `tools/theia_mcp.py`
- `artheia/run_mcp.sh`, `artheia/artheia/adapters/mcp_server.py`
- `rf-theia/run_mcp.sh`, `rf-theia/rf_theia/adapters/mcp_server.py`
- `contrib/skills/work-with-me/server.py`
- `tools/theia.py` (`_INIT_MCP_JSON`: the file that `theia init` writes)
