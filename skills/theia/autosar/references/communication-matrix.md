# Which service talks to which

Taken from the ports in `system/services/*/package.art` and the links in `services/*/impl/`. To see the ports yourself,
from the theia root:

```sh
grep -nE '^ *(sender|receiver|client|server) ' system/services/*/package.art
```

**cast**: sent to all who listen, no answer. **call**: one asks, one answers.

| From | To | What | Kind |
|---|---|---|---|
| com | supervisor | tree, control, trace settings | call |
| supervisor | com, phm | events: a child ended, started | cast |
| com | crypto | certificate and signature for TLS | call |
| com | per | schemas, snapshots, table view | call |
| com | nm | network state; settings with confirmation | call |
| com | ucm | campaigns | call |
| com | diag | UDS requests of the operator's window (a debug call) | call |
| sm | com | the machine's state | cast |
| shwa | com | load and temperature | cast |
| every node | log | trace records | cast |
| log | com, tdb | trace and log streams | cast |
| idsm | log | findings, as trace records | cast |
| diag | phm | health, for fault codes | call |
| phm | diag | each fault | cast |
| com, fw, idsm, nm, osi, per, tsync | phm | own health, only when it changes (`FcHealthReport`) | cast |
| applications | phm | checkpoints (`PhmCheckpoint`) | cast |
| phm | sm (`FgGate`) | health level | cast |
| nm | sm (`FgGate`) | network state | cast |
| ucm | sm, nm, phm | may an update start now | call |
| every node with config | per | get, put, watch | call |
| per | the node that watches | `ConfigUpdated` | cast |
| a time source | tsync | register, then observations | call, cast |

## Declared, but nothing is sent or read today

| Port | State |
|---|---|
| idsm to sm (`IdsmModeStream`) | the message is empty; the code only counts and logs |
| osi to idsm (`OsiStatusStream`) | idsm has no handler for it |
| ucm to idsm (`IdsmDigestFeed`) | idsm can take it; ucm has no such port. Set `elf_digests` in idsm's config |
| idsm to crypto (`CryptoOneShotIf`) | not called |
| shwa excursion (`ShwaExcursionStream`) | the message is empty and never sent |

## Not ports on purpose

- The trace and log streams are written by hand for speed.
- Large data goes through shared memory (`rds.md`).
- Outside of the machine there is only com, and the tester's door of `diag`.
