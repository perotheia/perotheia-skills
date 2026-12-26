# Diagnose: the supervisor, its groups, and a child that is not heard

**Use this when** a group does not start, a program restarts, or the supervisor itself gives up.
**Not for** the tools an operator looks with (`operate`), writing tests (`test`).

## What you need first

A unit or a guest where the supervisor runs as `theia-supervisor`, and a shell on it. Who may have that shell,
and with which proof: see the guide `security`.

## How the supervisor knows its groups

The supervisor reads one group per file from `/usr/lib/theia/tree.d/*.json`. A **group** is a set of programs it
starts, watches and restarts together.

| Command | What it does |
|---|---|
| `theia-tree list` | the groups as the running supervisor has them: taken, or refused with the reason |
| `theia-tree reload --check NAME` | reads the folder again; succeeds only when NAME's programs then run 10 seconds without a restart |
| `theia-tree check BASE FOLDER [ROOT]` | judges an image's files at build time; needs no supervisor |
| `theia-state --is PARKED` | asks state management for the machine's state; an installer waits for it |

**The exit codes of `theia-tree reload --check`, and the one that is misread:**

| Exit | Means | Do |
|---|---|---|
| 0 | taken and healthy | go on |
| 1 | refused, or not healthy; the reason is printed | read the reason |
| 2 | wrong use | mend the command |
| 3 | **no supervisor answers** | ask again when it answers. It does NOT mean that the group does not run |

Three faults in an installer came from reading 3 as "does not run".

## A child that is not heard

1. Read the supervisor's own words:
   `journalctl -u theia-supervisor | grep -E 'missed heartbeats|engine loop (stalled|exited)'`
2. Know the limit: a supervisor allows 3 restarts in 5 seconds. A fourth ends the supervisor itself
   ("engine loop exited (rc=1)"); systemd starts it again, and it starts every group anew. So one program that
   falls four times quickly looks like "everything restarted".
3. Know the old fault: a supervisor built before commit 6ffea336 (the version number does not tell: builds with and without the fix are both called 0.3.4) hears no heartbeat while it stops many children at once (about a
   second for each). Restart every group at the same moment and it takes its services for dead and gives up.
   From the fix on (commit 6ffea336: a child is ended for its silence only while the others are heard) this is
   gone. On an older one: restart the groups one after another, a couple of seconds apart, and ask
   `theia-tree list` between.
4. Under heavy load, a supervisor that is started under the load may never hold, while one that was up before
   the load does. This is suspected, not shown: say "suspected" when you report it.
5. Which thread is busy: read `/proc/PID/task/*/stat` of the supervisor or of the data broker twice, 5 seconds
   apart, and compare.

## Traps

- Restarting everything "to be sure" is the action that produces the fault of step 3.
- A CPU quota on a user scope does not slow a guest. To try a slow board, see `trial`.

## Where it is defined

`platform/supervisor/tree/theia_tree.cc` (the tool and its exit codes), `platform/supervisor/impl/core/` (the
restart limit), `services/sm/ask/theia_state.cc`.
