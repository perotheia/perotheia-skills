# Deploy bundles from Bazel: the rig extension

How to compile is in the guide `build`. This page covers one thing: how a workspace gets, per machine, the programs and a
package from Bazel alone.

You do not need it to run an application locally: `theia install` does that. `theia init` does not write it. The living
example is scenario s2 in `ci/run.sh`.

## Declare it

In the workspace's `MODULE.bazel`, for a rig in `manifest/apps/rig.py`:

```python
rig_ext = use_extension("@pero_theia//rules:rig.bzl", "rig_ext")
rig_ext.declare(name = "rig_apps", rig_module = "manifest.apps.rig", rig_attr = "RIG")
use_repo(rig_ext, "rig_apps")
```

One `declare` per rig. When Bazel loads the workspace, `rules/rig.bzl` runs
`artheia serialize-manifest manifest.apps.rig --attr RIG` and makes a repository `@rig_apps` from the JSON. The rule looks
for `artheia` in the workspace's `.venv`, then in the framework's, then in `PATH`.

## Targets

| Target | Result |
| --- | --- |
| `@rig_apps//<machine>:components` | all programs of that machine |
| `@rig_apps//<machine>:image` | a package with each program at `/opt/theia/bin/<process>` and the `executor.json`; the architecture comes from `machine.json` |
| `@rig_apps//<machine>:executor` | the `executor.json` alone |
| `@rig_apps//:machines_json` | the list of machines |
| `@rig_apps//:all` | the packages of all machines |

```sh
bazel build @rig_apps//central:components      # in the workspace
bazel build @rig_apps//central:image
```

`/opt/theia` is the path on the board, not on your machine.

The programs are named by the string `executable` of each process in `execution.json`. Labels that begin with
`//platform/` or `//services/` are taken from `@pero_theia`, all others from the workspace. They must exist, so generate
the code first.

`theia dist` is another way to a package: `rules/dist_ipk.bzl` packs from the JSON in `dist/manifest/` and runs no
Python. See the guide `distribution`.

## When it fails

| What you see | Do |
| --- | --- |
| `artheia serialize-manifest ... failed` while loading | run that command alone; it is an import error in the rig, or the validation refuses it |
| `Could not find artheia CLI` | activate the environment (`source env.sh`) |
| a label does not exist | run `gen-fc` for the composition; compare with `execution.json` |
