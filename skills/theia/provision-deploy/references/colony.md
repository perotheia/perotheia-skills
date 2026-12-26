# colony: by hand, and its web API

Back to the task: [../GUIDE.md](../GUIDE.md). In a fleet the ground station calls colony; use it by hand on a bench, or
to take the software off a board. Who may do this, and with which proof: see the guide `security`.

## By hand (from the colony checkout)

```sh
export THEIA_S3_ENDPOINT=<the store's address>          # required
export THEIA_WORKSPACE=<workspace>                      # holds deploy/config/; default: the current directory
bin/colony provision   bench1 --host <address>[:<port>] --role master -e runtime_version=0.3.4-bookworm-arm64
bin/colony orchestrate bench1 --host <address>[:<port>] --role master -e runtime_version=0.3.4-bookworm-arm64
bin/colony cleanup     bench1 --host <address>[:<port>] --role master
```

`--host` and `--role` go together. Without both, colony looks for `deploy/registry/bench1.yml` in the workspace (or in
`$COLONY_REGISTRY`), whose fields it passes on; `ansible_host` must be one. All other arguments go to
`ansible-playbook`. `$COLONY_ANSIBLE` names another playbook folder.

| Variable (`-e name=value`) | Meaning |
|---|---|
| `runtime_version` | the key `<version>-<abi>` in the store. For `provision` it says where the update modules come from |
| `ansible_user` | the SSH user; default `root` |
| `machine_instance` | the board's number in its vehicle; default 0, the master. Every zonal board needs its own |
| `tipc_bearer`, `tipc_netid` | the network link between the boards; the vehicle's number |
| `etcd_external` | true: do not install etcd on this board; the default for `zonal` |
| `mender_device_type` | what the board enrols as; default `theia-rig`. It must equal the package's `--fleet` |
| `autostart` | false: install, do not start the supervisor |
| `clean_app`, `clean_runtime`, `clean_mender`, `wipe_etcd` | the scope of `cleanup`; the first two are true, the others false |

What `orchestrate` does, in order: reads the release's `index.json`, installs the two packages after a check of their
sha256, renews the board's certificate, lays the modules and the launcher, makes the runtime a release
(`theia-update first runtime-<version>`), writes the settings with the overrides of `deploy/config/`, installs the
systemd unit `theia-supervisor` and starts it. The same runtime once more leaves a running app package in place.

A board without `apt` is refused by the play's first task, before anything is laid on it.

## The web API (`colony-api`)

It listens on port 8081 inside the ground station's container network only. Every route except `GET /health` needs the
header `X-Colony-Key`.

| Call | What |
|---|---|
| `POST /deployments` | start a run |
| `GET /deployments`, `GET /deployments/{id}` | the journal; one run, with its progress while it runs |
| `GET /deployments/{id}/log` | the end of Ansible's output |
| `POST /deployments/{id}/abort` | stop a waiting run |
| `DELETE /deployments?rig=&finished_only=` | clear the journal |
| `GET /rigs`, `GET /rigs/{name}` | the registry, if there is one |
| `GET /probe?host=&user=`, `GET /pubkey` | look at a board over SSH; the fleet's public SSH key |
| `POST /set-identity`, `POST /normalize-key` | a lasting Mender identity; a public key in the form Mender wants |

```json
{"rig": "bench1", "kind": "orchestrate", "host": "<address>:22",
 "extra": {"role": "master", "runtime_version": "0.3.4-bookworm-arm64", "machine_instance": "0"}}
```

- `kind` is `provision`, `orchestrate` or `cleanup`. Optional: `schedule` (a unix time), `name`, `secrets`. Secret values
  go into `secrets`, never into `extra`, which is kept in the journal.
- `status` is `pending`, `scheduled`, `inprogress` or `finished`. There is no `failed`: a run is good when `status` is
  `finished`, `statistics.status.success` is above 0 and `statistics.status.failure` is 0.
- 409: the board has a run already. 422: an unknown field or a value that is not allowed. 404: no `host` given, and no
  registry entry.
- One worker runs one play after another.

## Traps

- colony adds the board as a host inside a play that itself runs on the controller. Another transport is set with
  `target_connection`, never with `ansible_connection`.
- The settings are laid from the workspace that colony sees. In the ground station's container that is the folder named
  by `THEIA_WS_DIR` in its `.env`, not your own workspace.
