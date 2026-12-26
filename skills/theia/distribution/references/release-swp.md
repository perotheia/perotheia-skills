# `theia release-swp`: the options

`theia release-swp <app> [options]`, from the workspace's root after `theia manifest <rig>`. Back to the task:
[../GUIDE.md](../GUIDE.md).

| Option | Default | Meaning |
|---|---|---|
| `--swp-version V` | 0.1.0 | the package's version |
| `--arch A` | `host` | target name: `host`, `noble`, `jammy`, `rpi4`, `jetson`, `orin`, `ai64`. One build for each ABI |
| `--machine M` | the one that has the app | the machine whose processes are packed |
| `--fleet F` | `theia-rig` | the Mender device type, and the folder in the store |
| `--requires-runtime V` | none | the runtime it needs; major and minor are compared |
| `--patch` | | the highest published version (needs `--s3`) or `--from V`, last number + 1 |
| `--from V`, `--to V` | | the version to start from; an exact target instead |
| `--migrate`, `--migration P`, `--from-schema P` | | a version with changed settings: guide `config-migration` |
| `--health P` | `apps/<app>/health`, if it exists | your own check; it must be executable |
| `--gate K=N,...` | | times of the board's check: `wait_s` (60, at most 300), `stable_s` (10, at most 60), `hook_timeout_s` (10, at most 60) |
| `--together` | | one of the packages that several boards of a vehicle keep together (guide `ota`) |
| `--asset SRC:DESTDIR` | | another file into the package |
| `--null` | | the services alone, without any app program. For a rig with several machines also `--machine` |
| `--sign-key P` | `$THEIA_SWP_SIGN_KEY`, then the workspace's generated key | signs the `.mender` |
| `--s3 URL` | | publish; without it only the local files |
| `--mender-only` | | write the file, do not publish even with `--s3` |

**Data files** (`resources` in the rig). A plain file is **not** packed by this command, only by `theia dist`; bring it
with `--asset`. A source `model:<category>/<name>` is fetched by the board, so the package must say from where: give
`--s3` or set `THEIA_S3`, an address that the board reaches.

**An option that has no effect:** `--env PROC:KEY=VALUE` is read, but the changed tree is not written into the package in
the sources read. Set a process's variables in the rig instead: `PROCESS_NODES["<process>"]["env"]`, which reaches
`executor.json`.
