# rds: large data through shared memory

For camera frames, point clouds and the like. Small messages go over TIPC. A large chunk is written once into shared
memory by the **writer**, and each **reader** gets a pointer to it. The library is `ara::rds`
(`services/rds/include/ara/rds/stream.h`); below it is iceoryx, whose broker is called **RouDi**.

## Declare

```
node atomic Camera {
    tipc type=0xD0010002 instance=0
    requires_rds
    rds { stream frames { role=writer chunk_size=1048576 history=4 } }
}
node atomic Viewer {
    tipc type=0xD0010003 instance=0
    requires_rds
    rds { stream left { role=reader from=cam_left.frames chunk_size=1048576 history=4 } }
}
```

| Word | Meaning |
|---|---|
| `requires_rds` | the process joins the broker at its start. Without it `artheia parse` warns, and the process ends at its first stream |
| `from` | readers only: the writer's **prototype** name, and its stream when the names differ |
| `history` | chunks kept for late readers, and the length of a reader's queue |
| `chunk_size` | a note; the broker's pools must fit what the writer really asks for |

The stream's name is `/<Writer>/<stream>`: prototype `cam_left` with stream `frames` is `/Cam_left/frames`. RDS exists
for C++ only, not for Go.

## Use it in C++

`gen-fc` gives the node `make_<stream>_writer()` or `make_<stream>_reader()`.

| Writer | Reader |
|---|---|
| `Connect()` | `Connect()` |
| `Loan(size)`: a free chunk | `Take()`: the next chunk, or none |
| fill it in place | read it in place |
| `Publish(chunk)` | `Release(chunk)`: always, or the pool runs dry |

A reader may use `OnData(callback)`. All readers of a process share one thread for it: only post a message to the node
there. A complete pair: `system/services/rdsdemo/` and `services/rds/demo/`.

## The broker

The `rds` process starts `/usr/bin/iox-roudi`, with `-c /etc/iceoryx/roudi_config.toml`. The host needs the iceoryx
packages and that file. To use a file of your workspace, write `deploy/config/<machine>/rds.json`:

```json
{"nodes": {"roudi": {"args": "-c ${THEIA_WORKSPACE}/deploy/iceoryx/roudi_config.toml"}}}
```

`theia install` fills in the path. Without the `-c` option iceoryx takes its small default pools.

```toml
[general]
version = 1

[[segment]]

[[segment.mempool]]
size = 1049600      # one frame of 1 MiB and its description
count = 64
```

There is **one** broker for a host. Where one already runs, switch the second off:
`{"nodes": {"roudi": {"enabled": false}}}`.

## Check

From the theia root, with a broker running:

```sh
bazel build //services/rds/demo/... //services/rds/test:rds_roundtrip
bazel-bin/services/rds/test/rds_roundtrip
```

It prints `rds-roundtrip: OK`, or `SKIP` when no broker answers. On a stack: `theia call RdsCtl GetStatus`; `roudi_up`
is real, `n_streams` is not counted.

## Measure

- `THEIA_RDS_TRACE=<existing folder>` before `theia start`: each process writes the times of its chunks there. Then
  `python3 "$THEIA_ROOT/tools/rds_trace.py" <folder> --streams /Cam_left/frames`.
- Without a stack: `bazel build -c opt //services/rds/test:rds_latency_bench`, then
  `bazel-bin/services/rds/test/rds_latency_bench --writers 8 --bytes 1048576 --frames 200`.

## Traps

- `LOAN_FAILED`: no chunk of that size is free. Enlarge the pools, or look for a reader that does not release.
- A stack started with `--instance N` names its streams `<Writer>@N`; it does not see the default stack's.
- The model speaks of a TIPC message "frame ready". There is no such message in the source; use `OnData`.
