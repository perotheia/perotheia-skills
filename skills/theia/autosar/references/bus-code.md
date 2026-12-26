# Code that reads and writes bus frames

These generators of `artheia` make C code and protobuf messages for a gateway. They read the **DBC and FIBEX files**,
or the `psp_manifest.json` that an earlier generator wrote; only `gen-signal-filter` reads `catalog.json`. **PSP** is the folder with
the bus files and the code made from them.

| Command | Input | Output |
|---|---|---|
| `gen-platform-protos` | `--fibex F`, `--dbc FILE:BUS` (repeat) | code and messages for all buses in one run; equal layouts are shared |
| `gen-can-codec` | `--dbc F --namespace N` | code and messages for one CAN bus |
| `gen-fibex-codec` | `--fibex F --namespace N` | the same for FlexRay |
| `gen-codec-dispatch` | `--psp-root D` | `dispatch_local.c`: from message name to its functions |
| `gen-app-dispatch` | `--psp-root D --csv F` | the tables for one application |
| `gen-gw-types` | `--psp-root D` | `gw_bus_types.h`: a number for each bus |
| `gen-psp-registry` | `--can-namespaces N` (repeat), `--include D` | `psp_can_registry.c` and `.h` |
| `gen-signal-filter` | `--vendor-root D` | `signal_filter.csv`, from the `gateway_route` blocks of the models |
| `signal-filter` | `--config D`, or `--fibex` and `--dbc FILE:BUS` | a prompt to search signals and write such a file |

All need `--out`, except: `gen-platform-protos` takes `--out-src` and `--out-proto`, and `signal-filter` takes none.
`artheia <command> --help` lists the rest.

## Usual order

From the root of the bus workspace. `<bus>` as in the import.

```sh
artheia gen-platform-protos --dbc $PSP/config/dbc/body.dbc:body --fibex $PSP/config/cluster.xml \
    --namespace-fr demo_car --out-src $PSP/src --out-proto $PSP/proto --all-signals
```

- `--all-signals` makes everything. `--csv FILE` (`signal_name,message_name`) makes a part.
- `--encode-only` or `--decode-only` halves the code.

`gen-codec-dispatch` and `gen-gw-types` search the folder `src/` below `--psp-root` for `psp_manifest.json`, which the
three code generators at the top of the table write. So run one of those first, with its output below `src/`.

## In Bazel

`rules/psp.bzl` has `psp_generate` (runs `gen-platform-protos`) and `psp_library` (also compiles the result). Both need
a FIBEX file **and** at least one DBC file. `artheia` must be on the path of the build:

```sh
PATH="$THEIA_ROOT/.venv/bin:$PATH" bazel build //<package>:<target>
```

## Notes

- `gen-psp-registry` and `gen-can-codec --include` want header files of a gateway library that is not in the public
  repositories.
- `gen-routing` is something else: headers for the links between Theia processes.
- Commit the generated files or none of them, and say which in the workspace's README. Mind the rights in the bus files.
