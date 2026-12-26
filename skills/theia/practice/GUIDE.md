# Working practice: from a clean checkout to a landed branch

**Use this when** you are new to the tree, before your first build, and before every push.
**Not for** what the build makes (`source-tree`), a running system that misbehaves (`diagnose`), a trial on a unit (`trial`).

These are the habits of the agent that works in this tree every day. Each line was run by it in December 2026
unless it says otherwise.

## From a clean checkout to a first build

1. Clone with the submodules: `git clone --recurse-submodules <the theia repository>`. After a plain clone:
   `git submodule update --init` (artheia, rf-theia, third_party/etcd-cpp-apiv3). A tree without them does not
   fail at the clone; it fails at the first generator.
2. One environment for the whole workspace, from the repository's root:
   `python3 -m venv .venv && . .venv/bin/activate && pip install -e artheia/ -e 'rf-theia/[mcp]'`
3. `source env.sh` (it sets `THEIA_ROOT`, the path and the environment).
4. Build: `PATH="$PWD/.venv/bin:$PATH" bazel build //services/...:all`
5. The supervisor's own tests: `bazel test //platform/supervisor/...`

**What breaks first**

| What you see | Cause | Do |
|---|---|---|
| a generator is not found during the build | the environment is not first in the path of Bazel's actions | put `$PWD/.venv/bin` first in `PATH` for the build, as in step 4 |
| a build that worked fails after a pull | a submodule is behind | `git submodule update` again |
| a pasted line fails in zsh with "no matches found" | zsh expands a pattern that matches nothing; its global aliases change words | run long scripts as `bash script.sh`; `setopt nonomatch` helps |

**On a machine you share:** one large build at a time. Give the build a bound: `--jobs=N`, and memory around it:
`systemd-run --user --scope -p MemoryMax=8G -- bazel ...`. A test without a memory bound can take the machine
from everyone.

## Before a push

1. Your own tests, all of them, not the ones near your change.
2. **A test's controls.** Take each rule out of the code in turn and see its test fail, then put it back. A rule
   that no test sees is not tested. Write the controls into the suite itself, so the next agent has them.
3. **Read every added line before it goes to a public repository**: search the diff for private paths, home
   folders, private addresses, key blocks and tokens. A repository's history cannot be cleaned.
4. `git pull --rebase`, then push. Never force.
5. Read it back: `git ls-remote origin refs/heads/main`. Only then report the commit. The order is push, read
   back, report.
6. A change of the ground station that sends something to a unit: the station checks a bundle before it sends
   it, and the unit checks it again. Both checks stay; neither stands in for the other.

## What must not be done (each cost a day)

- Take "the supervisor does not answer" for "the program does not run". See `diagnose`.
- Restart every group of a supervisor at once on a version up to 0.3.4. See `diagnose`.
- Trust `openssl` or Python to say that a key is fit for the update server. Go is stricter; test with Go. See `trial`.
- Run a second image build beside a running one.
- Touch a guest, a port, a disk or a tree that is not yours, or remove another's devices, images or volumes.
- Put a unit's place, a key, a token or a private path into a log, a note or a public repository.
- In a script that watches for a program, name a pattern that also matches the watcher's own command line:
  `pgrep -f "name"` finds the shell around it. Write `pgrep -f "[n]ame"`. Do not let an outer shell expand a
  script's variables.

## Where it is defined

`env.sh`, `.mcp.json`, `ci/run.sh` and `ci/README.md` in the theia repository; the supervisor's tests under
`platform/supervisor/`.
