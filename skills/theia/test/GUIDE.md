# Test: Robot Framework suites with rf-theia

**Use this when** you write or run a test of a Theia process, a functional cluster, or the whole user flow.
**Not for** looking at a running system by hand (`operate`), a trial on a board or a guest (`trial`), or migration tests
in detail (`config-migration`).

**rf-theia** is a Robot Framework library plus an MCP server. Robot Framework runs **suites** (`.robot` files) made of
**keywords**. A **live** suite needs a running supervisor; a **hermetic** suite needs nothing but Python.

## What you need first

- A theia checkout with its submodules, and its one virtual environment `.venv` (see `source-tree`).
- rf-theia installed into that environment, from the submodule, editable. From the theia root:

  ```sh
  git submodule update --init artheia rf-theia
  ./.venv/bin/pip install -e artheia/
  ./.venv/bin/pip install -e 'rf-theia/[mcp,dev]'
  source env.sh
  ```

  Do not install a separate clone of rf-theia. The state-machine keywords look for the framework three folders above
  their own file, so rf-theia must lie inside the theia checkout.
- For live suites: Linux with the TIPC module (`sudo modprobe tipc`), and a stack that runs. TIPC is the kernel's
  message transport between Theia processes.

## Steps

### Run the hermetic suites

From the theia root, as the CI job does:

```sh
export RF_THEIA_WORKSPACE="$PWD" PYTHONPATH="$PWD"
S=testing/scenarios/_selftest
python -m robot --include hermetic --exclude live --outputdir out \
    $S/components/ $S/keywords_load/ $S/supervision/ $S/topology/ $S/temporal_logic/
python -m robot --include hermetic --exclude live --outputdir out-fc \
    testing/scenarios/services/nm/ testing/scenarios/services/sm/ \
    testing/scenarios/services/log/log_firehose_temporal.robot \
    testing/scenarios/services/com/com_firehose_temporal.robot
```

The Python tests, from the same folder:

```sh
python -m pytest artheia/ -q
python -m pytest tools/ -q
```

### Run a live suite

1. Start a stack **from a workspace that has the services** (see `app`). The harness never starts the platform; it
   attaches to the one that runs.

   ```sh
   theia start -d
   tdb ps
   ```

2. From the theia root, run the suite. Example, the machine state machine:

   ```sh
   python -m robot --outputdir out testing/scenarios/services/sm/sm_fsm.robot
   ```

3. Stop the stack from the workspace: `theia stop`.

The live harness addresses the **default** stack only. A stack started with `theia start --instance N` is not found by
the state-machine keywords.

### Run the whole user flow

`ci/run.sh` makes fresh workspaces with the real tools, builds them, starts them and checks them. From the theia root:

```sh
./ci/run.sh                  # all scenarios, s1 to s7
./ci/run.sh s4 s5            # some
NO_LIVE=1 ./ci/run.sh        # build only: no TIPC, no sudo
```

| Scenario | What it proves |
|---|---|
| s1 | a bare workspace: init, build, install, live ping |
| s2 | the demo with several processes and a state machine |
| s3 | a workspace with all services, live |
| s4 | a package with its own tester |
| s5 | two packages used by a fresh workspace; data flows between them |
| s6 | a plugin loaded and unloaded in a running process |
| s7 | the same with shared packages |

Workspaces are under `ci/.work/`, reports under `ci/.work/robot/`, logs under `ci/.work/logs/`. The live phase needs
`sudo` for the supervisor's capabilities, and no other supervisor on the host.

### Write a test for your own process

The smallest useful test calls the process through the `theia` command line and compares the answer.

1. In the workspace, make a folder `test/` with a keyword library `counter_lib.py`:

   ```python
   import json, os, subprocess
   from robot.api.deco import keyword, library

   WS = os.environ.get("THEIA_WORKSPACE", os.getcwd())

   @library
   class counter_lib:
       def _theia(self, *args):
           r = subprocess.run(["theia", *args], cwd=WS, text=True,
                              capture_output=True, timeout=30)
           if r.returncode != 0:
               raise AssertionError(f"theia {args}: {r.stderr}")
           return r.stdout

       @keyword("Cast Inc")
       def cast_inc(self, n):
           self._theia("cast", "CounterNode", "Inc", "--data", json.dumps({"n": int(n)}))

       @keyword("Counter Value")
       def counter_value(self):
           return int(json.loads(self._theia("call", "CounterNode", "Get"))["value"])
   ```

   `CounterNode`, `Inc` and `Get` are the names of the CI demo model; take the ones of your `.art`.

2. Write the suite `test/counter.robot`:

   ```robotframework
   *** Settings ***
   Documentation    The counter adds what it is sent. Needs a running stack.
   Library          ${CURDIR}/counter_lib.py
   Force Tags       live

   *** Test Cases ***
   Counter Adds
       ${before}=    Counter Value
       Cast Inc    5
       Cast Inc    5
       ${want}=    Evaluate    ${before} + 10
       Wait Until Keyword Succeeds    5s    200ms    Value Is At Least    ${want}

   *** Keywords ***
   Value Is At Least
       [Arguments]    ${want}
       ${now}=    Counter Value
       Should Be True    ${now} >= ${want}
   ```

3. Run it from the workspace: `python -m robot --outputdir out test/counter.robot`.

For state machines, supervision, traces and topology use the ready keywords: `references/keywords.md`. For adding a
suite to the framework or a scenario to `ci/run.sh`: `references/framework-suites.md`.

## How you know it worked

- Robot ends with exit code 0 and the last line counts **passed** tests, not only skipped ones.
- `out/log.html` shows each keyword with its answer.
- For a live suite, `tdb ps` before and after shows the same processes with no new restarts, unless the test caused them.

## Traps

- **"All skipped" is not a pass.** `ci/run.sh` treats a run with no pass and no fail as a failure. Do the same.
- **`Load Rig` does not fail without a supervisor.** It warns and goes on with a stub, and `Crash Child` then only
  writes a mark. Check first that a stack answers (`tdb ps`), or call `Assert Healthy` on a known process.
- `Verdict` only records a word. It does not make a test fail; an assertion does.
- A cast has no answer. Do not read the result at once: wait for it (`Wait Until Keyword Succeeds`).
- Never open a TIPC socket by hand in a test. Use `theia cast`, `theia call`, or the probe behind the keywords.
- A tester must not take the address of a deployed node. Declare a tester node of its own in the `.art`, in no
  composition (example: `SmTester`).
- `Get Supervisor Tree` labels every row "worker", also groups. Do not test on that label.
- Local calls over TIPC ask for no login. That is how the tests reach the stack; it is not something to build on. Who
  may do this, and with which proof: see the guide `security`.

## Where it is defined

- `rf-theia/rf_theia/TheiaTestLibrary.py` (keywords), `rf-theia/rf_theia/runtime/`, `rf-theia/rf_theia/adapters/`
- `rf-theia/pyproject.toml` (extras `mcp`, `dev`)
- `.github/workflows/selftest.yml` (what CI runs), `ci/run.sh`, `ci/README.md`, `ci/test/`
- `testing/scenarios/` (the framework's suites)
