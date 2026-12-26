# Keywords of rf-theia

Library line of a suite: `Library    rf_theia.TheiaTestLibrary`. One instance per suite. The truth is
`rf-theia/rf_theia/TheiaTestLibrary.py`; the MCP tool `list_keywords` prints them too.

## State machine of a running node

These attach to the running default stack. They switch the state trace of the node on, listen to the trace stream, and
send events from a tester node to the gate node. A **gate** is the node that takes messages from outside and passes
them to the state machine in its process.

| Keyword | Arguments |
|---|---|
| `Start Statem Stack` | `node` (prototype name), `gate`, `tester`, `art` (path from the theia root), `within=12s` |
| `Emit Statem Event` | `event`, then its fields |
| `Wait For Statem State` | `state`, `within=2s` |
| `Assert Statem Data` | expected fields of the machine's data |
| `Stop Statem Stack` | none; use it as `Suite Teardown` |

```robotframework
*** Settings ***
Library           rf_theia.TheiaTestLibrary
Suite Teardown    Stop Statem Stack

*** Test Cases ***
Machine Boots
    [Tags]    live
    Start Statem Stack    node=sm_daemon    gate=SmGate    tester=SmTester
    ...    art=system/services/sm/package.art
    Emit Statem Event    SystemBoot
    Wait For Statem State    STARTING
    Emit Statem Event    StartupComplete
    Wait For Statem State    RUNNING
```

They need: the TIPC module, the supervisor of stack 0, the gate's address bound, and the `log` process running.

## Supervision

| Keyword | Arguments and meaning |
|---|---|
| `Load Rig` | `path`; attaches. The argument `supervisor` is not used: the library goes over TIPC. An absent supervisor gives a warning only |
| `Tear Down Rig` | none |
| `Load Supervision` | path of an executor description to compare with |
| `Get Supervisor Tree` | the rows of the running tree |
| `Crash Child` | name of the process to end |
| `Assert Healthy` | `name`, `within=5s` |
| `Assert Restart Order` | expected names, `crashed=`, `within=10s` |
| `Assert Restart Within Limit` | the restart limit was kept |

## Traces and time

`Open Trace` reads a **text file** of trace records; `Close Trace` ends it. An expression is checked over events:

| Keyword | Meaning |
|---|---|
| `Assert Eventually` | `expr`, `within=5s`: becomes true in that time |
| `Assert Always` | `expr`, `during=1s`: stays true |
| `Assert Never` | `expr`, `during=1s`: never becomes true |

Expressions: `trace.event('x', on='node')`, `trace.count(...)`, `service.state(name)`, `service.restart_count(name)`,
`flow(name).active`, `flow(name).state`.

## Topology of a model, without a stack

`Load Topology`, `Assert Routes To`, `Assert Reachable`, `Assert Not Reachable`, `Assert Netgraph Matches Rig`,
`Get Topology Issues`.

## Components inside the test process

`Run Component` (`name`, `on=`, `as_=`; known names: `Echo`, `Sink`, `SmProber`, `SmStub`), `Component Call`,
`Component Expect`, `Stop Component`.

## Flows and time partitions

- `Start State Machine` (only the flow `RestartChild` exists), `Stop State Machine`, `Emit Event`, `Wait For State`,
  `Verdict`.
- `Create Partition`, `Add Transition`, `Set Signal`, `Run Time Engine`, `T Wait`: signals over time phases, in the
  test process.
