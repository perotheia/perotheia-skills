# Update a board over the air

**Use this when** you make an app package that boards in the field shall take, sign and publish it, roll it out, or must
understand why a board refused an update or went back.
**Not for** the plain build of packages (`distribution`), the first setup of a board or its runtime
(`provision-deploy`), changed settings between two versions (`config-migration`), or the rules on who signs and what a
board must check (`security`).

## How it works

A **release** is a folder `/opt/theia/releases/<name>/` on the board. The link `current` names the one that runs,
`previous` the one before. There are no A/B partitions.

| Part | Does |
|---|---|
| Mender | brings the package to the board, calls the steps, reports the result |
| `theia-update` (in `theia-runtime`) | all that happens on the board: judge, lay, switch, restart the supervisor, check, keep or go back. The only writer of `current` and `previous` |
| `ucm` | only for a vehicle with several boards: lets all keep the update, or takes all back |
| supervisor | starts the tree of the release that `current` names |

Two Mender types: `theia-swp` is an app package, laid over the services of the board's runtime. `theia-release` is a
whole release with `bin/`, `lib/` and `config/`. The runtime itself is not updated this way as a rule: colony installs it.

## What you need first

- A board that is provisioned and has a runtime of 0.3.3 or newer (0.3.4 for a vehicle with several boards).
- A rig and a build for the board's ABI (`rig`, `distribution`), and `mender-artifact` on the build machine.
- The fleet's signing key, or a way to have the package signed on the ground station's host. Who may do this, and with
  which proof: see the guide `security`.

## Steps

1. **Give the package a check of its own** (optional, from the workspace's root). An executable `apps/demo/health`. It
   runs on the board after the switch, as the user `theia`, in the release's folder, with `THEIA_ROOT`,
   `THEIA_RELEASE`, `THEIA_ARTIFACT` and `LD_LIBRARY_PATH`. Exit 0 is healthy; its last line goes into the log.

2. **Build and sign** (from the workspace's root, after `theia manifest bench1`):

   ```sh
   theia release-swp demo --arch rpi4 --swp-version 1.1.0 --requires-runtime 0.3.4 \
       --fleet demo-fleet --gate wait_s=120 --sign-key <file> --s3 "$S3_URL"
   ```

   With `$THEIA_SWP_SIGN_KEY` set, `--sign-key` can be left out. The last lines must say `SIGNED`.
   Bring the package into Mender with `theia deploy ... --publish` or on the page. Its limits are in
   `provision-deploy`, Traps.

3. **Or sign on the ground station's host**, when the key must not leave it. Build without `--s3`, copy the `.mender`
   there, then from the ground-station checkout:

   ```sh
   tools/swp-publish.sh --dry-run --device-type demo-fleet <file>.mender     # sign and check, no upload
   tools/swp-publish.sh --device-type demo-fleet <file>.mender
   ```

   It packs the content anew, signs it, checks the signature and puts it into Mender. The type must be the one that the
   boards enrolled as; the default is `theia-rig`.

4. **Roll it out:** one board first (`theia deploy`), then a group in phases (`theia rollout`). Guide
   `provision-deploy`, steps 5 and 6.

5. **By hand on one bench board**, as root: `mender-update install <file>.mender`, then `mender-update commit` to keep it
   or `mender-update rollback` to go back.

### All boards of a vehicle, or none

1. Build one package for each ABI with `--together` added.
2. Put them into Mender with `tools/swp-publish.sh` or the page.
3. On the page: **Vehicles, Update all boards**. Or `POST /api/vehicles/<vehicle>/update` with
   `{"name": "demo-110", "boards": [{"device": "bench1", "artifact": "<artifact name>"}, ...]}`.
4. Each board lays its release, checks it and holds. When all hold, `ucm` says go. With `require_user_confirm` = 1 for
   `ucm_daemon` in `config/ucm.json` of board 0, a person does, on the page or with `POST .../go`
   (`{"name", "try_nr"}`). `POST .../back` takes it back before the go.

Such a package is refused as a plain rollout, and a plain one is refused here.

## What a board does

| Mender's step | `theia-update` |
|---|---|
| install | reads and judges the package, lays the release beside the running one, switches, restarts the supervisor, **checks** |
| commit | writes down that it stays; checks nothing more |
| rollback | back to the former release, with the same check |
| cleanup | removes old releases, but not `current`, `previous`, any `runtime-*` and the three newest others |

**Refused before anything changes:** a name that is not one plain word of `A-Z a-z 0-9 . _ + -`, up to 64 characters; the
release that runs already; a package called `runtime-*`; a damaged archive, or one with links, absolute paths or `..`; a
runtime of another major or minor version; a tree that cannot be read, that is for another machine, or that starts a
program which is not there.

**The check:** within `wait_s` the supervisor answers and every permanent process keeps its process id for `stable_s`;
then `health`. Defaults 60, 10 and 10 seconds; `--gate wait_s=,stable_s=,hook_timeout_s=` asks for more, up to 300, 60
and 60.

## How you know it worked

- `theia rollout status <name> --ucm` or `theia deploy status <device>`.
- On the board `readlink /opt/theia/current` names the new release, and `/var/lib/theia/update/record.json` says what
  happened: `step` (`judging`, `laying`, `switching`, `checking`, `checked`, `done`), `reason`, and `result`:

| `result` | |
|---|---|
| `good` | kept |
| `refused` | nothing was changed |
| `back` | it failed; the former release runs and was checked |
| `back failed` | the former one is not well either: a person is needed |

- `theia-update record` prints the board's record from the vehicle's shared store. The update never waits for that store.

## A unit with an image takes the bundle, not this

Everything above is `theia-update`: release folders on a board that colony brought in. **A unit that runs an image
(AGL, a board or an emulator's guest) does not use `theia-update` for its software.** It takes one kind of update,
the bundle: RPM packages (Theia's own, the application, its libraries, plugins, and one configuration package for
each target), the first one whole and the later ones partial. The installer lays them with `rpm`, restarts the
units, reloads the tree and checks every group with `theia-tree reload --check` (guide `diagnose` for its exit
codes). So such a unit gets its next runtime as a package of the bundle. How the installer works belongs to the
image's own skill, not to this one: read it there.

## Traps

- **A package without a signature is made with only a warning**, and a board of a fleet refuses it.
- **The runtime first.** A package that needs another runtime is refused at once, it does not wait.
- **The new tree is the whole tree.** What runs now and is not in it is gone after the switch; the log says
  `WARNING: runs with ... and is not started by ...`.
- **A slow start needs `--gate`.** A program that loads for longer than 60 seconds sends the update back.
- **Nothing asks whether the vehicle is parked.** `theia-state --is PARKED` answers that for a script on the board
  (0 yes, 1 no, 3 no answer).
- **A plugin** (its file in `/usr/lib/theia/tree.d`) outlives a `theia-update` update, but is not part of its check.
  Look with `theia-tree list` after an update. With the bundle every group is checked, a plugin's included.
- **A package from before runtime 0.3.4** whose tree starts `vucm` is refused: build it again.
- **Several boards:** no go within 20 minutes takes all back; a board that hears nothing for 30 minutes goes back by
  itself. Power lost between a board's go and its commit leaves that board on the former release: the update ends as
  `broken` with the board's name, and a person decides. The same release for all boards once more is a normal update.

## Where it is defined

- theia: `platform/runtime/ota/README.md` (the full text; it wins over this page), `platform/runtime/ota/update/theia_update.cc`,
  `platform/runtime/ota/modules/`, its test `platform/runtime/ota/test/test_theia_update.py`; `services/ucm/`;
  `tools/theia.py`, `cmd_release_swp`, `cmd_cert`
- ground-station: `tools/swp-publish.sh`, `api/gs_api/routers/vehicles.py`, `docs/two-plane-ota-ops.md`

## Open

- **An update that brings a plugin** is not built: `theia-update` lays no file in `/usr/lib/theia/tree.d`.
- **Packages of the board's system (RPM or `.deb`)** are not touched by `theia-update`; it only reads the version of the
  installed `theia-runtime` (`dpkg-query`, then `rpm`, then `opkg`).
