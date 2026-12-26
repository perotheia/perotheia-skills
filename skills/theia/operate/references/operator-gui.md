# The operator's window (supervisor-gui)

A desktop program (wxWidgets) that talks to com. Source: `tools/supervisor-gui/`.

## Start

From the workspace: `theia observer`. It

1. takes the certificates under `dist/manifest/`, or makes developer's certificates when there are none;
2. builds `//tools/supervisor-gui:supervisor-gui` with Bazel when the program is missing;
3. starts it with `--manifest-dir dist/manifest`, so that it knows the machines by name.

When step 1 made new certificates and the stack was already running, com still serves without TLS and the window does
not connect. Stop and start the stack.

`theia observer` takes no machine name, although its help shows one.

## Build with CMake instead

From the theia root. Needs wxWidgets (core, base, aui), protobuf, gRPC for C++, `protoc` and `grpc_cpp_plugin` of the host.

```sh
cd tools/supervisor-gui && cmake -S . -B build && cmake --build build -j
```

| Option of the program | Meaning |
|---|---|
| `--machines-json`, `-m` | the list of machines |
| `--manifest-dir`, `-d` | a manifest folder with that list |

With neither it searches `dist/manifest`, then takes this host, port 7700.

## Tabs

| Tab | Shows |
|---|---|
| System | facts of the machine |
| Load Charts | CPU, memory and more, over time |
| Applications | the supervision tree |
| Processes | the flat list |
| Table Viewer | the settings store, decoded |
| Trace | the trace stream |
| Diagnostic | a health card, a form for UDS requests, a log |

## Right click in Applications

| On | Menu |
|---|---|
| a supervisor | Restart subtree |
| a process | Kill (it is restarted); Download tombstone, when it has crashed |
| a node | Log level; Configure trace |

A **tombstone** is the report a process writes when it crashes.

## Notes

- The UDS form uses a debug call of com. com refuses it where TLS is required, and it is not a way of working on a
  real machine.
- To see messages decoded in Trace, the program needs decoder libraries. `env.sh` sets their folders in
  `THEIA_TRACE_DECODER_PATH`.
- Labels next to machines come from `machines.json`. A machine com knows only by number is shown as `m<N>`.
