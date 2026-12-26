# Build for another board

**Use this when** the board has another CPU or another distribution than your machine, a program does not start on the
board because of `GLIBC_...` or `Exec format error`, or a new kind of board must be added.
**Not for** what goes into the packages (`distribution`), or putting them on a board (`provision-deploy`).

## The idea

A **target** is a pair of CPU and distribution, not a CPU alone. Two arm64 boards with different C libraries need
different builds. A cross build has three parts:

| Part | For the rpi4 target |
|---|---|
| platform: what Bazel selects on | `//rules/config:rpi4` (`cpu:aarch64`, `os:linux`) |
| toolchain: the compiler | `aarch64-linux-gnu-gcc` of your machine, `//toolchains/aarch64_linux_gnu` |
| **sysroot**: a root file system of the board's distribution, to compile and link against | `third_party/sysroot/rpi4` |

All arm64 targets share one toolchain; `--define theia_target=<name>` picks the sysroot. `rpi4` is the default, so the
name must be given for every other board. The shorthands `--config=rpi4`, `orin` and `ai64` do it.

## Targets

| Name | Board and system | Least glibc | ABI key | How |
|---|---|---|---|---|
| `host` | your machine, x86-64 | | `amd64` | native; for local work, not for a fleet |
| `noble` | x86-64, Ubuntu 24.04 | 2.39 | `noble-amd64` | native, on a 24.04 machine |
| `jammy` | x86-64, Ubuntu 22.04 | 2.35 | `jammy-amd64` | native, on a 22.04 machine |
| `rpi4` | Raspberry Pi 4, Debian 12 | 2.36 | `bookworm-arm64` | cross, `setup_rpi4.sh` |
| `orin` | NVIDIA Jetson Orin, Ubuntu 22.04 | 2.35 | `jammy-arm64` | cross, `setup_orin.sh` |
| `ai64` | BeagleBone AI-64, Debian 13 | 2.41 | `trixie-arm64` | cross, `setup_ai64.sh`, on Ubuntu 24.04 or newer |
| `jetson` | NVIDIA Jetson AGX, Ubuntu 20.04 | 2.31 | `focal-arm64` | registered only: see Open |

## What you need first

- The checkout activated, with its submodules (guide `source-tree`).
- Packages of your system: `gcc-aarch64-linux-gnu`, `g++-aarch64-linux-gnu`, `debootstrap`, `qemu-user-static`, `curl`;
  for `orin` also `cmake` 3.22 or newer and `git`.
- `sudo` and the network, for the sysroot scripts only. About 450 MB for `rpi4`, 800 MB for `ai64`.

## Steps

All from the root of the theia checkout.

1. **Make the sysroot, once a target.**

   | Target | Command |
   |---|---|
   | `rpi4` | `./third_party/sysroot/setup_rpi4.sh` |
   | `ai64` | `./third_party/sysroot/setup_ai64.sh` |
   | `orin` | `./third_party/sysroot/setup_codegen_x86.sh`, then `./third_party/sysroot/setup_orin.sh` |

   Each also needs the code generators for your own machine (`third_party/codegen-bookworm-x86`). The first two scripts
   put them there; `setup_orin.sh` stops when they are missing. It also builds gRPC from source, which takes long.
   Without a sysroot as its argument `setup_codegen_x86.sh` warns that protobuf's standard `.proto` files are missing
   and that the etcd client's build may fail. Give it one that has them, for example `third_party/sysroot/rpi4`.
   A sysroot may lie elsewhere: a link at its place, or `THEIA_RPI4_SYSROOT`, `THEIA_ORIN_SYSROOT`,
   `THEIA_AI64_SYSROOT` for the build. Of the scripts only `setup_ai64.sh` reads its variable.

2. **Try it with one program:**

   ```sh
   bazel build --config=ai64 //platform/supervisor/main:supervisor
   file -L bazel-bin/platform/supervisor/main/supervisor        # must say: ELF 64-bit, ARM aarch64
   ```

3. **Build the base packages:** `theia manifest services`, then `theia dist services --arch ai64`.

4. **Build an app for the board** (from the workspace's root): `theia release-swp demo --arch ai64 ...`. The sysroot of the
   checkout is found from the workspace too. Options: guide `distribution`.

## Add a board

**arm64 with another distribution:**

1. `rules/config/targets.bzl` and `_TARGETS` in `tools/theia.py`: the same entry in both.
2. `rules/config/BUILD.bazel`: a `platform()` and a `config_setting` `target_<board>`; copy those of `ai64`, with
   `arm64_cross_ai64`.
3. `third_party/sysroot/setup_<board>.sh`.
4. `toolchains/aarch64_linux_gnu/`: a repository rule in `rpi4_sysroot.bzl`, its use in `extension.bzl`, a branch in the
   `sysroot` select of `BUILD.bazel`; and the rule's name in `use_repo(...)` in `MODULE.bazel`.
5. `.bazelrc`: a block `build:<board>` as for `ai64`.
6. **Every other select on the target.** `git grep -nE 'target_ai64|arm64_cross_ai64|ai64_sysroot'` lists them; in the sources
   read they are in `third_party/`, `packaging/theia/`, `services/com/`, `services/per/impl/` and
   `services/rds/transport/`. A place left out falls back to the default, often the rpi4 sysroot.

**Another CPU:** all of that, and a toolchain of its own: a folder `toolchains/<triple>/` like `aarch64_linux_gnu`,
registered with `register_toolchains` in `MODULE.bazel`. No such target exists yet; expect more places that know only
x86-64 and arm64, for example the package's architecture in `packaging/theia/BUILD.bazel`.

## How you know it worked

- `file -L` names the right CPU.
- `dist/debian/theia-runtime/` and `theia-services/` hold packages that end in `_arm64.deb`.
- No binary asks for a newer C library than the board has:
  `aarch64-linux-gnu-objdump -T <binary> | grep -o 'GLIBC_[0-9.]*' | sort -Vu | tail -1` is not above the table's value.
- On the board the supervisor starts. This is the only full proof.

## Traps

- **Both `--platforms` and the define.** `--platforms=//rules/config:orin` alone builds against the rpi4 sysroot, without a
  complaint. Use `--config=orin`.
- **`theia dist` on an app's rig knows one arm64 board**, the rpi4. For others use `release-swp` (guide `distribution`).
- **Arm64 packages have one file name for all targets.** `theia-runtime_<version>_arm64.deb` for rpi4 and ai64 overwrite
  each other in `dist/debian/`. Build and publish one target after the other.
- **`bazel-bin` shows the last build**, whichever target it had.
- **`ai64` on Ubuntu 22.04 does not link**: its cross library is too old.
- **`qemu-aarch64-static -L <sysroot> <program>`** runs a small program, but it has no TIPC sockets. A supervisor with
  services needs the board.
- **`.github/scripts/build-rpi4-runtime-deb.sh` is not for a board of a fleet.** It packs the supervisor alone, without
  `theia-update`, and such a runtime is of no use to colony. Use `theia dist`.
- Your own Bazel settings go into `user.bazelrc`, which `.bazelrc` reads if it is there.

## Where it is defined

- `rules/config/targets.bzl`, `rules/config/BUILD.bazel`, `_TARGETS` in `tools/theia.py`, `.bazelrc`
- `toolchains/aarch64_linux_gnu/`, `toolchains/codegen/`
- `third_party/sysroot/README.md` and the head of each `setup_*.sh`: why each distribution was chosen

## Open

- **`jetson` cannot be built from this tree as it is.** There is no sysroot script and no `--config`, and the toolchain's
  sysroot select has no branch for it: `--arch jetson` would take the rpi4 sysroot and still call the result
  `focal-arm64`. Comments speak of a build on the board itself; the steps for that are not in the sources.
- The build pipeline makes packages for x86-64 only. A cross build is not tested by it.
- Whether a target with RPM packages is built with one of these sysroots or by its own image build is not in the
  sources (see Open in `distribution`).
