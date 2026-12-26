# Build what a board receives

**Use this when** you build the runtime for a board, or your app as a software package, and publish them so that a
fleet can take them.
**Not for** the machines and the placement (`rig`), the compiler and sysroot for another CPU (`cross-compile`),
putting it on a board (`provision-deploy`), or what the board does with an update (`ota`).

Everything here is output **for a target**: a board or a unit. Theia itself is not distributed to a developer or to
another workspace; you work from the source tree.

## The parts

A board runs two **planes** that are built, published and replaced apart.

| Plane | What | Built by | Reaches the board by |
|---|---|---|---|
| base | the **runtime** (supervisor, `theia-update`, `theia-migrate`, `theia-tree`) and the platform's **services**, as two `.deb` packages, with the manifest of each role | `theia dist`, `theia release` | colony, over SSH, from the S3 store |
| app | a **software package** (SWP): your programs and the board's process tree, one `.mender` file | `theia release-swp` | Mender |

A **release** is one published build of one plane, for one ABI. The **ABI key** names CPU and distribution, for
example `bookworm-arm64`; binaries of two keys are not interchangeable. A **Distribution** is a record in the ground
station that binds, for each role, one base release and one app release of the same ABI. Contents of each package and
the layout of the store: [references/packages.md](references/packages.md).

## What you need first

- An activated checkout (`source env.sh`, guide `source-tree`), and for the app a workspace with a rig (`rig`).
- For another CPU: the sysroot of that target (`cross-compile`). An x86 target is built on a machine of the same
  Ubuntu release: `noble` on 24.04, `jammy` on 22.04.
- To make a `.mender`: the program `mender-artifact`. Without it `release-swp` writes only the `.tar.gz` payload.
- To publish: the `aws` command line and the address of the fleet's S3 store, `$S3_URL` below. The commands read
  `MINIO_USER` and `MINIO_PASSWORD`; set both.
- Who may do this, and with which proof: see the guide `security`.

## Steps

### The runtime, for each board type (from the theia checkout)

1. `theia manifest services`
2. `theia dist services --arch rpi4`
   `--arch` takes target names (`host`, `noble`, `jammy`, `rpi4`, `orin`, `ai64`), several with commas (`jetson` is
   registered too, but see Open in `cross-compile`).
   Result: `dist/debian/theia-runtime/*.deb` and `dist/debian/theia-services/*.deb`.
3. Publish: `theia release services --arch rpi4 --version 0.3.4 --s3 "$S3_URL"`
   It does steps 1 and 2 itself, then uploads to `theia-runtime/0.3.4-bookworm-arm64/`.

`--version` is not the version it builds. That one is `_VERSION` in `packaging/theia/BUILD.bazel`. `--version` picks
the packages to upload by name and forms the key; a package of another version is skipped.

### The app (from the workspace's root)

4. `theia manifest bench1`
5. Build the package, without publishing:

   ```sh
   theia release-swp demo --arch rpi4 --swp-version 1.0.0 --requires-runtime 0.3.4
   ```

   `demo` is the application's name in `dist/manifest/<machine>/application.json`. The result is named after the
   **rig**: `dist/apps/demo/bench1-1.0.0-bookworm-arm64.mender`, and beside it the `.tar.gz`.
6. Publish: the same command with `--fleet demo-fleet --s3 "$S3_URL"`. It goes to
   `theia-swp/user-software/demo-fleet/bench1/1.0.0-bookworm-arm64/`. `--fleet` is also written into the package as
   the Mender device type that may take it; the default is `theia-rig`.
7. The next version: `--patch --s3 "$S3_URL"` takes the highest published one and raises the last number.

A fleet's board takes only a package that is signed; how, and all about the update itself, is in the guide `ota`. All
options: [references/release-swp.md](references/release-swp.md).

### The Distribution

8. `theia distributions create demo 1.0 --role master:bookworm-arm64:0.3.4-bookworm-arm64:bench1-1.0.0-bookworm-arm64`

   One `--role <role>:<abi>:<base key>[:<app package>]` for each role. The ground station refuses it when the ABIs
   differ. `theia distributions` lists them.

## How you know it worked

- Runtime: `dpkg-deb -c dist/debian/theia-runtime/<file>.deb` lists `supervisor`, `theia-tree`, `theia-update` and
  `theia-migrate` under `/opt/theia/bin`. For another CPU, unpack one and run `file` on it.
- `theia release` ends with `pushed 2 runtime .deb(s) + index + manifest`. A line `skipping ... (version != ...)`
  means that `--version` does not match what was built.
- `release-swp` says `wrote ... .mender (SIGNED with ...)` or `(UNSIGNED ...)`, and names the processes that it
  declares for the check on the board.
- `theia releases base` and `theia releases app` show the new builds, with the runtime that the app asks for.

## Traps

- **`theia dist` on an app's rig is a different build.** When `machines.json` has an application, `dist` packs one
  `.deb` a machine, `dist/manifest/<machine>/<machine>.deb`, and `theia release` finds no runtime to push. Built from
  source, that `.deb` holds the supervisor and every service of the rig, not your app alone. There `--arch` takes only
  `x86_64` or `aarch64`, uses the first value alone, and `aarch64` always means the rpi4 target. For any other board
  use `release-swp --arch`. See Open.
- **The manifest that lies there is the one that ships.** `dist` and `release-swp` read `dist/manifest/` as it is.
  Run `theia manifest` again after every change of the model or the rig, and never with `--out`.
- **`dist/debian/` keeps old packages**, and all arm64 targets share one file name. Build and publish one target after
  the other, and look at the names in the upload's output.
- **Without `--requires-runtime` nothing guards the pair.** The board compares major and minor of its runtime.
- **`--migrate` is another task**: guide `config-migration`.
- **Never ship key material.** Every packaging command scans its result (`tools/no_keys_gate.py`) and removes what
  fails. Do not work around it; find the file it names.
- A manifest with a `test_only` process is refused.
- **Data files of the rig** (`resources`) go into the `.deb` of `theia dist`, not into a software package. Use
  `--asset` there.
- `mender-artifact` missing is only a message, not an error: look for the `.mender` file.

## Where it is defined

- `tools/theia.py`: `cmd_dist`, `cmd_release`, `_release_runtime_plane`, `cmd_release_swp`, `cmd_distributions`
- `packaging/theia/BUILD.bazel`: what the two packages hold, their version and dependencies
- `rules/dist_ipk.bzl`, `rules/pack_ipk.py`, `rules/deb.bzl`; `rules/config/targets.bzl` (the ABI keys)
- `tools/no_keys_gate.py`
- ground-station: `api/gs_api/routers/planes.py` (releases and Distributions)
- Build system in short: [references/build-system.md](references/build-system.md)

## The RPM packages of a target with an image

*From the agent that works in the tree daily, 26 December 2026; the branch named here is not on `main` yet, so
read it there before you rely on a line.*

A unit that runs an image (an AGL image on a board or in an emulator's guest) gets **RPM packages only**.

| What | Where | How |
|---|---|---|
| Theia's own packages, `theia-runtime` and `theia-services`, as RPM | the theia repository, branch `target/agl`: `rules/rpm.bzl` (the rule), `rules/rpmpack.py` (the same package from the same input, every time), `rules/pkg_stage.bzl` (the staging it shares with the `.deb` rule), `packaging/theia` | built with the image's SDK as the toolchain: `bazel build --config=agl //packaging/theia:rpms` |
| into the image | the image's recipe unpacks Theia's RPM and packs **the same files** anew, under the same name and architecture. The files are unchanged; the package is not the same byte for byte | so a later `rpm -U` of Theia's own package replaces exactly the files the image laid |
| the application, after the first installation | bundles of RPM packages through the update server and the bundle installer: the first one whole, the later ones partial | see the guide `ota` |
| Theia's own update planes | the update modules `theia-swp` and `theia-release` | see the guide `ota` |

The `.deb` packages of the steps above are still in the code for boards with a Debian-derived system that colony
brings in. Whether any board still takes that road is not known here: ask before you build on it, and do not
write it dead either.

There is no distribution of Theia for a developer or for another workspace. Work from the source tree
(`source-tree`, `build`). The verbs `build-debs` (the developer's package set), `install` and `init` against an
installed Theia are not ways of working for an agent.

## Open

- **How do the settings of an app's own processes reach a board?** `theia manifest` writes `config/<process>.json`,
  but `release-swp` packs only the three tree files, and `theia-update` takes other settings from the runtime's
  release. This is an item for `release-swp`. It does not touch a unit with an image: there every program's own
  files travel in its RPM.
- **Does any board still take the `.deb` road?** See above.
