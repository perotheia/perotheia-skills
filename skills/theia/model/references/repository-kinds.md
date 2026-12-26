# Packages, vendored libraries and plugins

A plain workspace (`--kind ws`) is in the guide `source-tree`. This page has the three other kinds. Each lives in a
repository or directory of its own, outside the Theia checkout. Activate first: `source ../theia/env.sh` in it.

## Package: nodes that others link

A package has nodes, messages and handlers, and no program. It carries a small tester program that uses it as a stranger
would. These are the steps of CI scenario s4 for a package `widget`:

```sh
theia init --kind package --name widget
artheia gen-fc-lib system/widget/package.art --out src --proto-out proto --ns ara::widget
artheia gen-fc system/widget_tester/component.art --out apps --proto-out proto
artheia gen-manifest system/widget_tester/component.art manifest/widget/manifest.py
bazel build //apps/...
theia manifest rig && theia install rig && theia start -d
robot test/widget.robot
theia stop
```

| Path | Content |
| --- | --- |
| `system/widget/package.art` | the package. Its node is `WidgetCtrl` with the operation `Ping` |
| `system/widget_tester/component.art` | the tester |
| `src/lib/`, `src/impl/` | generated; written once and yours |
| `manifest/rig/rig.py` | the rig. The target is `rig`, not the package's name |
| `local_setup.sh` | activation (here not `setup_local.sh`) |
| `test/widget.robot`, `test/widget_lib.py` | the test |

- The package and its tester must be two directories. Two files in one directory are read as one package.
- Do not generate into `system/`. It holds hand-written files only.
- The test shows that the node answers over TIPC. `ready` in the answer stays false until you write the handler.
- The test calls the declared address, so it reaches the default stack only, not one started with `--instance N`.

### Use a package in a workspace (CI scenario s5)

1. Put the package's repository below `packages/widget`, for example as a submodule.
2. Add to `MODULE.bazel`:

   ```
   bazel_dep(name = "widget", version = "0.1.0")
   local_path_override(module_name = "widget", path = "packages/widget")
   ```

3. Let the model find it: `ln -s ../packages/widget/system/widget system/widget`
4. In `component.art`: `import system.widget.*`, then `prototype WidgetCtrl ctrl` in a composition.
5. Generate the package's own code in its directory, then yours:

   ```sh
   ( cd packages/widget && artheia gen-fc-lib system/widget/package.art --out src --proto-out proto --ns ara::widget )
   artheia gen-fc system/pilot/component.art --out apps --proto-out proto
   bazel build //apps/...
   ```

A package that itself uses another package must name it with `bazel_dep` in its own `MODULE.bazel`: Bazel shows a module
only what that module declares.

## Library with its own runtime

For a target that is built without Theia:

```sh
theia init --kind lib --name sensor
artheia gen-fc-lib --vendored system/sensor/package.art --ns ara::sensor
bazel build //:sensor_impl
```

The output holds `runtime/`, `lib/`, `impl/`, `generated/` and `main.example.cc`, a program to copy from. Its activation
file is `local_setup.sh`. The host must have nanopb installed; the scaffold's `.bazelrc` names `/usr/include/nanopb`.
`ci/run.sh` does not cover this kind, so no CI run shows that it builds.

## Plugin

A plugin is a process of its own (`RadioPlugin`) and a node in a shared library (`RadioView`) that another running
process loads.

```sh
theia init --kind plugin --name radio --id 20
bazel build //apps/...
bazel build @pero_theia//platform/runtime:node_host @pero_theia//platform/supervisor/main:supervisor
python3 test/try_plugin.py
```

| Option | Meaning |
| --- | --- |
| `--id N` | 1 to 32766, required the first time: the plugin's number, the TIPC instance of both nodes |
| `--node-type 0x...`, `--view-type 0x...` | the TIPC types of the two roles. Defaults `0xD0500001`, `0xD0500002` |
| `--shared FILE.art` | a package of your system that the plugin imports. May be repeated |
| `--template DIR` | files that every plugin of your system has. Existing files stay |
| `--set KEY=VALUE` | a placeholder `@KEY@` for the template. May be repeated |

- `init` runs `gen-fc` itself. After a change of the model, run the same `init` again.
- `.theia` remembers `--shared`, `--template` and `--set`.
- `apps/*/impl/` is yours; `lib/`, `main/` and `library/` are generated.
- The library fits one build of the runtime only.
- The build refuses a library that would carry a second runtime, or that could never be unloaded (CI scenario s6).
