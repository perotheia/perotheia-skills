# The fleet verbs of `theia`

Back to the task: [../GUIDE.md](../GUIDE.md). A `<device>` is a board's name or its id. Each verb calls the ground
station named in `$THEIA_GS_URL`; what the ground station refuses, do not work around: mend the cause.

## Variables

| Variable | Meaning |
|---|---|
| `THEIA_GS_URL` | the ground station's address; the built-in default is `http://localhost:8088` |
| `THEIA_GS_CA`, `THEIA_GS_CERT`, `THEIA_GS_CERT_KEY` | for an `https` address: the fleet's CA, the operator's certificate and its key |
| `THEIA_GS_KEY_FILE` (or `THEIA_GS_KEY`) | the API key; sent only to the local machine |

Who may do this, and with which proof: see the guide `security`.

## Boards

| Command | What |
|---|---|
| `theia enroll pending` | boards that call and are not admitted |
| `theia enroll connect <mac> [--name N] [--fleet F] [--group G] [--watch]` | admit a pending board |
| `theia enroll preauth [--id UUID] --pubkey <pem or @file> [--name N] [--fleet F] [--description D]` | admit a board before its first call; without `--id` it prints a new one |
| `theia enroll identity <host> <uuid>` | give a reachable board a lasting Mender identity, over SSH; then `preauth` with the same UUID |
| `theia enroll probe <host>` | read the MAC and host name over SSH; changes nothing |
| `theia fleet [list] [--fleet F or --group G]` | the boards: name, type, runtime, address, group |
| `theia fleet types`, `theia fleet groups` | the device types; the groups |
| `theia fleet group <device> <group>`, `theia fleet ungroup <device> [group]` | move a board into or out of a group |
| `theia target list` | the same boards with pin and state, also ghosts: admitted, but never heard of |
| `theia target pin <device>`, `unpin <device>` | guard against deletion |
| `theia target delete <device>` | the board leaves the fleet; refused while pinned |
| `theia target clear [device]` | clear **finished** runs from the history; without a board, of all boards |

## Builds

| Command | What |
|---|---|
| `theia releases [base or app or roles]` | the builds in the store; `L` is in use, `P` is pinned |
| `theia releases pin or unpin or delete base <key>` | a runtime, for example `0.3.4-bookworm-arm64` |
| `theia releases pin or unpin or delete app <fleet> <app> <version>` | an app's package |
| `theia distributions [list]` | the Distributions |
| `theia distributions create <name> <version> --role <role>:<abi>:<base key>[:<app package>] ...` | make one; one `--role` a role |
| `theia distributions delete <name> <version>` | |

Do not delete a build that is in use, and do not write one anew under the same version: make a new version.

## Software onto boards

| Command | What |
|---|---|
| `theia provision <device> [--version KEY] [--host HOST[:PORT]] [--watch]` | the runtime alone (colony's orchestrate, role `master`); give `--host`, or colony must know the name from a registry file |
| `theia provision status [device]`, `theia provision --list` | the base plane's runs; the runtimes |
| `theia deploy <distribution> <device> [--version V] [--ip IP] [--publish] [--watch]` | runtime and app on one board; one-role Distributions |
| `theia deploy status [device]`, `theia deploy --list` | the history of both planes; the Distributions |
| `theia rollout create <name> --app A --to V [--fleet F or --group G] [--from V] [--phases N] [--scheduled]` | app only, in phases (default 2); `--scheduled` starts none. Default fleet `theia-rig` |
| `theia rollout advance <name>` | start the next phase |
| `theia rollout status <name> [--ucm]` | phases and boards; `--ucm` asks each board too |
| `theia rollout abort <name>`, `list`, `delete <name>` | stop; list; remove the record, not the deployments |

`--from` is a note for the direction (up or down); it does not pick boards.

## The calls behind them

| Verb | Call |
|---|---|
| `enroll` | `GET /api/devices/pending`, `/probe`; `POST /api/devices/connect`, `/preauthorize`, `/set-identity` |
| `fleet`, `target` | `GET /api/devices`, `/types`, `/groups/list`; `POST` and `DELETE /api/devices/{id}/group`; `POST /api/devices/{id}/pin`; `DELETE /api/devices/{id}`; `POST /api/deployments/clear` |
| `releases` | `GET /api/planes/runtime`, `/apps`, `/roles`; `POST .../pin`; `DELETE` |
| `distributions` | `GET`, `POST`, `DELETE /api/planes/distributions` |
| `provision` | `POST /api/deployments/base` |
| `deploy` | `POST /api/planes/apps/publish`, `POST /api/deployments/distribution`, `GET /api/deployments`, `GET /api/deployments/{id}/devices` |
| `rollout` | `/api/deployments/rollouts`, `/rollouts/advance`, `/rollouts/{name}`, `/rollouts/{name}/abort` |
