# The build behind the packages, in short

Back to the task: [../GUIDE.md](../GUIDE.md). The tree and its first build: guide `source-tree`.

- **Bazel** builds everything that a board gets. The version is in `.bazelversion`; the module is `pero_theia`
  (`MODULE.bazel`). The compile mode is always `-c opt` (`.bazelrc`).
- A **workspace** is its own module and uses the checkout beside it by `local_path_override`. There a framework label
  is written `@pero_theia//...`, your own `//...`.
- What a manifest names is what is built. `theia manifest` writes `dist/manifest/BUILD.bazel` with one
  `<machine>_pkg` target a machine, from that machine's `execution.json`.

| Build this | Command (from the theia checkout) |
|---|---|
| the supervisor | `bazel build //platform/supervisor/main:supervisor` |
| one service | `bazel build //services/per/main:per` |
| the two packages, without the settings | `bazel build //packaging/theia:theia-runtime_deb //packaging/theia:theia-services_deb` |
| for another board | the same with `--config=rpi4`, `--config=orin` or `--config=ai64` |

To add a program to what every board gets, add it to `_RUNTIME_PROGRAMS` or `_SERVICES_PROGRAMS` in
`packaging/theia/BUILD.bazel`, nowhere else. A new service must also be in the generated `manifest/services/`: a tree
that names a program which is not there takes its group down.

- **Where the version comes from:** `_VERSION` in `packaging/theia/BUILD.bazel`. `theia` also stamps the commit of the
  checkout into the supervisor (`tools/workspace_status.sh`).
- **`bazel-bin` shows the last build.** After a build for another CPU it points there: run `file -L` on a binary before
  you copy it by hand.
- **Generated code is not packaged by hand.** Generators are in the guide `model` and `app`.
- An etcd client is built from `third_party/etcd-cpp-apiv3` as a static library; no such `.so` is on the board.
