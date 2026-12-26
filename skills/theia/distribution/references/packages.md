# What the packages hold, and where they are stored

Back to the task: [../GUIDE.md](../GUIDE.md).

## The base plane

Two packages, version `_VERSION` in `packaging/theia/BUILD.bazel` (0.3.4 in the sources read).

| Package | Holds | On installation |
|---|---|---|
| `theia-runtime` | `/opt/theia/bin/supervisor`, `theia-tree`, `theia-update`, `theia-migrate` | makes the system user `theia`, gives it `/opt/theia`, gives the supervisor its two file capabilities (`cap_sys_nice`, `cap_net_admin`) |
| `theia-services` | the services `com per sm ucm log shwa nm osi phm rds tsync crypto diag fw idsm`, and `theia-state`, in `/opt/theia/bin` | gives its files to `theia`; on a board with `nvpmodel` it also sets up the power control of `shwa` |

`theia dist` adds the default settings of each role to `theia-services` (`/opt/theia/config/master/`, `.../zonal/`), and
computes the package's dependencies anew from its binaries where `dpkg-shlibdeps` is there.

The binaries for arm64 with the rpi4 target link gRPC and protobuf statically; x86 and `ai64` packages depend on the
libraries of their own distribution. So a `noble` package does not install on `jammy`.

## The store (S3)

| Bucket | Key | Written by |
|---|---|---|
| `theia-runtime` (`--bucket`, `$THEIA_RUNTIME_BUCKET`) | `<version>-<abi>/` | `theia release --s3` |
| `theia-swp` (`$THEIA_SWP_BUCKET`) | `user-software/<fleet>/<rig>/<version>-<abi>/` | `theia release-swp --s3` |
| `theia-roles` | `<fleet>/<version>/<role>.mender` | `theia release-role --s3` |
| `theia-distributions` | `<name>/<version>/index.json` | the ground station |
| `theia-rollouts` | `<name>/index.json` | the ground station |

One runtime release:

```
theia-runtime/0.3.4-bookworm-arm64/
  theia-runtime_0.3.4_arm64.deb
  theia-services_0.3.4_arm64.deb
  index.json          plane, version, distro, key, debs: [{file, sha256}]
  manifest.tar.gz     <role>/{machine,executor,...}.json, <role>/config/, theia-run.sh, ota/modules/
  manifest/           the same manifest, unpacked
```

The board's launcher (`theia-run.sh`) and the two Mender modules travel in `manifest.tar.gz`. A change of one of them
reaches boards only with a new runtime release.

## The app plane: inside a software package

| Path | What |
|---|---|
| `bin/` | your programs |
| `manifest/machines.json`, `manifest/<machine>/{machine,executor,application}.json` | the tree of each machine that runs a process of the app |
| `app.json` | name, artifact, ABI, needed runtime, the processes that must run, `gate`, `together` |
| `version.txt` | the artifact's name, `<rig>-<version>-<abi>` |
| `requires_runtime.txt` | the runtime it needs |
| `health` | your own check, if there is one |
| `schema.json`, `migration/` | the shapes of the settings, and their migration |

The services are not in it. The board joins the package with the services, and the services' settings, of its own
runtime. The settings files of your own processes (`config/<process>.json`) are not in it either: see Open in the guide.

## A whole release as one Mender artifact

`theia release-role --role R --arch A` packs the runtime and services of one ABI as an artifact of the type
`theia-release`: `dist/roles/<role>-<version>.mender`. In the ground station, `mender/artifact/build-artifact.sh
<version> <release-dir> [device-type] [out]` packs a release folder. `release-role` puts only `bin/` and `lib/` into it;
whether a board accepts it without `config/` is not checked. The base plane's usual way is colony.
