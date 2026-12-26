# Write a first application in C++

**Use this when** you write an application process in C++ on Theia, from the model to an answered call on this machine.

**Not for** a process in Go (`go`), the language in full (`model`), the environment (`source-tree`), build failures
(`build`), several machines (`rig`), stored settings and their versions (`config-migration`) or automatic tests (`test`).
For the overview read `orient`.

## What you need first

- A workspace made against a source checkout: `source ../theia/env.sh`, `theia init --name pilot` (guide `source-tree`).
- To run it: the TIPC kernel module and `sudo`.
- Before you remove or simplify existing code: `references/requirements.md`.

All commands below run in the workspace. The example is a counter: `Inc` adds a number and has no answer, `Get` returns
the value.

## Steps

### 1. Write the model

Replace the placeholder in `system/pilot/package.art`:

```
package system.pilot

message Inc { int32 n }
message Get { }
message GetReply { int32 value }

interface senderReceiver IncIface { data Inc inc }
interface clientServer CounterSrv { operation Get(in req: Get) returns GetReply }

node atomic CounterNode {
    tipc type=0xD0010001 instance=0
    ports {
        server   srv    provides CounterSrv
        receiver inc_in requires IncIface
    }
}
```

and in `system/pilot/component.art`:

```
package system.pilot

composition CounterProc { prototype CounterNode counter }
cluster Applications    { composition CounterProc p1 }
```

Keep the cluster's name `Applications`: `system/system.art` refers to it. `p1` becomes the name of the process.

### 2. Check it

```sh
artheia parse system/system.art
artheia check-addresses system/system.art
```

### 3. Generate the code

```sh
artheia gen-fc system/pilot/component.art --out apps --proto-out proto
```

| Path below `apps/CounterProc/` | Owner |
| --- | --- |
| `lib/`, `main/` | generated, written anew each time |
| `impl/CounterNode_state.hh` | yours: the state |
| `impl/CounterNode_handlers.cc` | yours: the handlers |
| `impl/BUILD.bazel` | yours: add here what your code links |

### 4. Fill the handlers

Edit the generated files in place. In `impl/CounterNode_state.hh` add one field to the struct:

```cpp
int32_t counter = 0;
```

In `impl/CounterNode_handlers.cc` fill two bodies, inside the generated namespace `system_pilot`:

```cpp
void CounterNode::handle_cast(const Inc& msg, CounterNodeState& s) {
    s.counter += msg.n;
}

GetReply CounterNode::handle_call(const Get& /*req*/, CounterNodeState& s) {
    GetReply reply{};
    reply.value = s.counter;
    return reply;
}
```

Leave `init` and `handle_info` as they are. All generated functions must stay defined.

### 5. Build

```sh
rm -rf apps/Pilot          # only if you generated the placeholder before; its node is gone from the model
bazel build //apps/...
```

The program is `//apps/CounterProc/main:pilot`: the composition gives the directory, the package's last part the name.

### 6. Run

```sh
artheia gen-manifest system/pilot/component.art manifest/pilot/manifest.py
theia manifest pilot
theia install pilot
theia start -d
theia cast CounterNode Inc --data '{"n": 5}'
theia call CounterNode Get
theia stop
```

### 7. Go further

| You want | Use | Example in `theia` |
| --- | --- | --- |
| start work when the node starts | `init`, then `theia::runtime::post_info(*this, "run")`; it arrives in `handle_info` | `ci/demo/impl/Demo3WayP1/impl/DriverNode_handlers.cc` |
| a timer | `theia::runtime::send_after(theia::runtime::process_timers(), 100, *this, "loop")` | `.../TickerNode_handlers.cc` |
| send to another node | a `sender` port, `connect`, then `theia::runtime::cast(*this, msg, <ns>::netgraph::<peer>)` | `.../DriverNode_handlers.cc` |
| call another node | a `client` port, `connect`, then `netgraph::<Peer>Ref`, `connect()`, `theia::runtime::call<Reply>(...)` | `.../DriverNode_handlers.cc` |
| log | `this->log().info(...)` | all of them |
| static settings | `params` in the model, `theia::runtime::get_config()` | `services/com/impl/ComGrpcProxy_handlers.cc` |
| a state machine | a `statem` block | `ci/demo/impl/Demo3WayP4/`, `ci/demo/system-apps/package.art` |
| a second process | a second composition in the same cluster | `ci/demo/system-apps/component.art` |
| deploy bundles from Bazel | the rig extension | `references/build-system.md` |

After each change of the model: `gen-fc`, `gen-manifest`, build, `theia manifest`, `theia install`.

## How you know it worked

- `theia call CounterNode Get` prints `value` 5 after the cast above.
- `tdb ps` lists the process `p1`. Its log is `/tmp/theia/p1.log`.
- The same path, with four processes, passes in CI: `./ci/run.sh s2` in `theia/`.

## Traps

- **Do not replace the generated handler file by one of your own.** A missing function (`handle_info`,
  `on_config_update`) is an undefined symbol at link time.
- **A handler runs alone on the node's thread.** No locks for the state, but a long handler holds up all other messages.
  The heartbeat of a C++ node has its own thread: the supervisor warns after 3 s in one handler and restarts the process
  only if you set `handler_limit_ms` in the node's section of its config file.
- **Two nodes that call each other from their handlers wait for each other** until the timeout.
- **A call can fail in three ways**: check the tag of the result for `Reply`, `Timeout` and `Error`.
- **Sizes are fixed.** A longer string or list than the model allows does not fit the C++ struct. Set `[max_size:N]` and
  `[max_count:N]`.
- **Addresses are unique in the system.** A second process on a taken address ends with code 78 and is not restarted.
- **An enum in `--data`** is written `<Enum>_<LABEL>` or as a number.
- The `do_loop` of a `runnable` node must end when `stop_requested()` is true. `handler_limit_ms` does not cover it: its
  heartbeat goes on while the loop hangs.
- Do not edit `config/<process>.json` below `install/`. Put the change into `deploy/config/<machine>/<process>.json` and
  run `theia install` again. A change of params needs a restart.
- The generated `lib/<package>_codecs.hh` is not where to add a message: change the `.art`.

## Where it is defined

In `theia`: `platform/runtime/include/` (`GenServer.hh`, `GenStateM.hh`, `GenRunnable.hh`, `TimerService.hh`,
`ParamsConfig.hh`), `ci/demo/`, `ci/run.sh` (s1, s2), `tools/theia.py`. In `artheia`:
`artheia/generators/templates/fc_app/handlers.cc.j2`, `state.hh.j2` and `main.cc.j2` in the same directory.
