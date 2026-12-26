# theia tap: record traffic and play it back

Source: `tools/tap/tap.py`. It records casts on TIPC interfaces, and chunks of shared-memory streams (RDS, see
`autosar`). It needs a running supervisor; for streams also the broker RouDi.

| Command | Options |
|---|---|
| `theia tap record <dir>` | `--tipc ...`, `--rds ...`, `--seconds S`, `--join-timeout 120`, `--instance N`, `--ws DIR` |
| `theia tap info <dir>` | none |
| `theia tap replay <dir>` | `--speed X`, `--only ...`, `--start-delay-ms 1000`, `--instance N`, `--ws DIR` |

Run them from the workspace, or name it with `--ws`: the tool finds interfaces and message types in the workspace's
`.art` files.

## The stream half

It is a C++ program. Build it once, from the theia root:

```sh
bazel build //tools/tap:tap_rds
```

## What a recording holds

| File | Content |
|---|---|
| `meta.yaml` | what was recorded, and when |
| `<wire type>.jsonl` | one line per message: receive time, send time, the decoded message, the bytes |
| `streams.txt`, `*.bin` | the streams and their chunks |

## Replay

Replay sends the messages again with the old distances in time, divided by `--speed`. The receivers must run; the
original senders should not, or both speak at once. `--only` takes a part. `--start-delay-ms` gives receivers time to join.
