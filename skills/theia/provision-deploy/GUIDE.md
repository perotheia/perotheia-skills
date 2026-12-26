# Bring a board into a fleet and put software on it

**Use this when** a new board must join a fleet, a board needs another runtime, an app must go onto one board or
onto many, or a board must leave.
**Not for** building the releases (`distribution`), what the board does with an update, signing, and vehicles with
several boards (`ota`), or looking at a running board (`operate`).

## The parts

- The **ground station** is the server of a fleet: a web page, its API (`gs-api`), a store (S3) and a Mender server.
- **colony** sets boards up over SSH with Ansible. In a fleet it runs as `colony-api` beside the ground station,
  which calls it. **Mender** carries app packages; the board fetches them itself.
- **provision** prepares a board once: folders, OS packages, etcd on the master, the TIPC link, the Mender client with
  the two update modules, the board's certificate. It installs **no** runtime.
- **orchestrate** installs or changes the runtime and services from the store, writes the settings and starts the
  supervisor. **cleanup** is the inverse.
- A board has a **role**: `master` (all services and the shared store) or `zonal` (a further board of the same vehicle).

## What you need first

- A ground station that runs ([references/ground-station.md](references/ground-station.md)), and its address in
  `$THEIA_GS_URL`.
- A runtime release for the board's ABI in the store, and for an app a signed package (`distribution`, `ota`).
- A board with a Debian system (`apt`), reachable by SSH, whose provisioning user accepts the fleet's public SSH key
  and may use `sudo`. colony's first task checks it and refuses every other kind of system before anything is laid on
  it ("no apt on it"; opkg boards were dropped on 26 December 2026, as there is no platform for them).
- Who may do this, and with which proof: see the guide `security`.

## Steps

`theia` runs from any directory in a shell with the checkout activated. All its verbs here only call the ground
station; every verb and option is in [references/fleet-cli.md](references/fleet-cli.md).

1. **Check that you reach the fleet.** `theia fleet`, and `theia releases base` for the runtimes in the store.

2. **Provision the board.** On the ground station's page: **Fleet, Add device**: a name, the address, the SSH user, the
   role, the runtime. The same as a call: `POST /api/rigs` with
   `{"name": "bench1", "address": "<address>", "user": "<user>", "role": "master", "runtime_version": "0.3.4-bookworm-arm64"}`.
   It answers with a `run_id`; `GET /api/runs/<run_id>` shows the steps. When the run succeeds the ground station
   accepts the board in Mender by itself, if the key that the board shows is the one read over SSH.
   A board of a vehicle with several boards also needs three things together: its number (0 is the master), the network
   link, the vehicle's number.

3. **If it stays pending:** `theia enroll pending`, then
   `theia enroll connect <mac> --name bench1 --fleet demo-fleet --watch`. To admit a board before it has ever called:
   `theia enroll preauth --id <uuid> --pubkey @bench1.pem --name bench1`.

4. **Install the runtime.** On the page **Deploy runtime** (`POST /api/rigs/bench1/deploy` with
   `{"runtime_version": "0.3.4-bookworm-arm64"}`); it takes the address and the role from the board's record. For a master
   also from the command line: `theia provision bench1 --version 0.3.4-bookworm-arm64 --host <address>`

   Despite its name this verb runs colony's **orchestrate**, always with the role `master`, so never use it for a zonal
   board. Without `--host` it does not look up the board's address. It waits until colony is done.
   `theia provision status bench1` shows the runs, `--list` the runtimes.

5. **Put an app on one board.**

   ```sh
   theia distributions                                             # is there one for this app and ABI?
   theia deploy demo bench1 --version 1.0 --publish --watch
   ```

   `deploy` first orchestrates the Distribution's runtime, then makes the Mender deployment. `--publish` copies the
   package from the store to Mender first; it is needed the first time for each version. It takes Distributions with
   one role only; for more, use the page's **Deployment** view, or `POST /api/deployments/distribution`.

6. **Or put a new version on a group, in phases.**

   ```sh
   theia rollout create demo-110 --app bench1 --to 1.1.0-bookworm-arm64 --group demo-group --phases 3
   theia rollout status demo-110 --ucm
   theia rollout advance demo-110
   ```

   `create` starts phase 1; each further phase waits for your `advance`. `--app` is the package's name, that is the
   rig's; `--to` is the version with its ABI, as `theia releases app` shows it. A rollout never changes the runtime:
   boards whose runtime does not fit (major and minor) are left out and listed as blocked. `abort` ends deployments that
   are under way and starts no further phase; boards that are done keep the new version.

7. **Take a board out:** `theia target unpin <device>` if it is pinned, then `theia target delete <device>`. That
   removes it from the fleet's records. To take the software off the board, run colony's cleanup first:
   [references/colony.md](references/colony.md).

## How you know it worked

- `theia provision` ends with `runtime provisioned`; a failure names the failed step.
- `theia fleet` lists the board with its runtime.
- `theia deploy status bench1` lists `[base]` and `[app]` rows. `success` and `already-installed` are good.
- On the board: `systemctl is-active theia-supervisor`; `readlink /opt/theia/current` names the release that runs; the
  record of the last update is `/var/lib/theia/update/record.json`.

## Traps

- **The newest version is a comparison of letters** in `theia deploy`: 0.10.0 comes before 0.9.0. Always give
  `--version`.
- **`--publish` looks only under the fleet `theia-rig`** in the store, and splits the package's name at the first `-`. A
  package released with another `--fleet`, or from a rig with a hyphen in its name, is not found: publish it on the
  ground station's host with `tools/swp-publish.sh` (`ota`).
- **The ABI key must be the board's.** The ground station works out `jammy-amd64` or `noble-amd64` from an x86 board. A
  runtime built with `--arch host` has the key `amd64` and does not match.
- **One run at a time for a board.** A second one is refused (409) while the first is pending.
- **The runtime must be 0.3.3 or newer.** colony refuses an older one before it touches the board.
- **Settings of one board** belong into `deploy/config/<role>/` and `deploy/config/<rig>/` of the workspace that colony
  reads; the rig's file wins. They are laid at every orchestrate. `executor.json` is not taken from there.
- **Do not edit `/opt/theia/current`, and do not switch the link by hand.** `theia-update` is its only writer.
- The names `theia orchestrate` and `theia cleanup` do not exist; they are colony's.
- `theia rig up` starts containers that play boards on your own machine, for trials (`deploy/README.md`). It has no part
  in a fleet.

## Where it is defined

- theia: `tools/theia.py` (`cmd_enroll`, `cmd_fleet`, `cmd_provision`, `cmd_deploy`, `cmd_rollout`, `cmd_target`)
- colony: `bin/colony`, `ansible/{provision,orchestrate,cleanup}.yml`, `ansible/tasks/`, `api/README.md`
- ground-station: `api/gs_api/routers/{rigs,deployments,devices,planes}.py`, `web/src/App.jsx`,
  `docs/INSTALL-FLEET-HOST.md`, `docs/two-plane-ota-ops.md`

## Open

- **How the command line proves who it is.** `tools/theia.py` speaks `https` with an operator's certificate to the page's
  port, and a key at the host's own door. In the ground-station sources read, the page is served without `https` and
  `gs-api` has no port on the host. Which form your ground station has: ask before you connect.
- **A first provision by command line.** `theia` has no verb for it; there is the page, the API, or colony itself.
- **AGL units (RPM).** colony does not provision them: their base plane is in the image that Yocto builds, and their
  updates are Mender bundles of RPMs (the IVX image's `ivx-bundle` update module). colony is for Debian rigs.
