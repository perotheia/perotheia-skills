# Environment variables

Each row was checked: the file named reads the variable. Paths are in the `theia` repository unless another one is
named. A command-line option, where there is one, comes before the variable.

Keys and certificates: who may use them, and with which proof, see the guide `security`. Put no secret into a file that
is committed.

## Developer's machine: tools and workspaces

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_ROOT` | `tools/theia.py`, `tools/rtdb/rtdb_client.py`, `tools/tap/tap.py`, `platform/runtime/ota/update/theia_update.cc` | the checkout of the tool; on a board `/opt/theia` | where the framework is. `env.sh` sets it |
| `THEIA_WORKSPACE` | `tools/theia.py`, `tools/tap/tap.py`, `env.sh` | the current folder | the workspace to work on. `env.sh` and `setup_local.sh` set it |
| `THEIA_INVOCATION_CWD` | `tools/theia.py`, `tools/theia_mcp.py`, `tools/run_mcp.sh`, `artheia/run_mcp.sh` (artheia) | the current folder | the folder the command was started from |
| `THEIA_PROTO_PATH` | `artheia/gen_server/probe/codec.py` (artheia), used by `tdb`, `theia call` | empty | further folders of `.proto` files, separated by `:` |
| `THEIA_DEV_CERT_SANS` | `tools/gen_dev_certs.sh` | empty | further names for the developer's server certificate |
| `THEIA_PREBUILT_OWNERS` | `artheia/generators/_art_clusters.py` (artheia) | empty | parts whose programs are installed, not built |
| `ARTHEIA_GW_BUS_TYPES_H` | `artheia/model/bus_catalog.py` (artheia) | a few usual places | the header with the bus numbers of a gateway |
| `RF_THEIA_WORKSPACE` | `rf-theia/run_mcp.sh`, `rf_theia/adapters/mcp_server.py` (rf-theia) | the folder that holds `rf-theia/` | the root for test runs |
| `RF_THEIA_SCENARIOS` | the same | `testing/scenarios` below that root | the suites |
| `COLONY_API_URL` | `tools/theia_mcp.py` | `http://localhost:8081` | the colony service |
| `COLONY_API_KEY` | `tools/theia_mcp.py`; `api/colony_api/app.py` (colony), which does not start without it | none | a secret: the key of that service |

## Releases and the ground station

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_SIGNING_DIR` | `tools/theia.py` | `deploy/signing` in the workspace | the key pair that signs packages |
| `THEIA_SWP_SIGN_KEY` | `tools/theia.py` (`release-swp`) | the private key in that folder, if any | the signing key's file |
| `THEIA_RUNTIME_BUCKET` | `tools/theia.py` | `theia-runtime` | store for runtime packages |
| `THEIA_SWP_BUCKET` | `tools/theia.py` | `theia-swp` | store for software packages |
| `THEIA_MODELS_BUCKET` | `tools/theia.py` | `theia-models` | store for models |
| `THEIA_S3` | `tools/theia.py` (`models`, `release-swp`, `cert copy`) | none | address of the S3 store |
| `THEIA_S3_URL` | `tools/theia.py` (`cert copy` only) | `THEIA_S3` | older name of the same |
| `THEIA_S3_ENDPOINT` | `ansible/inventory/hosts` (colony), `docker-compose.yml` (ground-station) | none: required there | address of the S3 store, as controller and boards reach it |
| `THEIA_WS_DIR` | `docker-compose.yml` (ground-station) | `../theia` | the workspace the ground station reads |
| `THEIA_GS_URL` | `tools/theia.py` | `http://localhost:8088` | the ground station |
| `THEIA_FLEET_DIR` | `tools/theia.py` | `~/.config/theia-fleet` | folder with `ca.crt`, `operator.crt`, `operator.key`, for an `https` address |
| `THEIA_GS_CA`, `THEIA_GS_CERT`, `THEIA_GS_CERT_KEY` | `tools/theia.py` | the three files above | each file by itself |
| `THEIA_GS_KEY`, `THEIA_GS_KEY_FILE` | `tools/theia.py` | none | a secret, or the file that holds it. Sent only to an `http` address on this host |

## The supervisor and its children

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_ROOT_DIR` | `platform/runtime/ota/theia-run.sh`, `platform/supervisor/impl/core/runtime.cpp` | `/opt/theia` | the installation on a board |
| `THEIA_INSTALL_DIR` | `platform/supervisor/impl/supervisor_env_check.cc`, `platform/supervisor/impl/SupervisorWorker_handlers.cc`, `theia-run.sh` | supervisor: required | folders with the programs of the children, separated by `:` |
| `THEIA_SUPERVISOR_MANIFEST` | `platform/supervisor/impl/SupervisorWorker_handlers.cc` | required | the file `executor.json` |
| `THEIA_MACHINE_INSTANCE` | `platform/runtime/src/MachineInstance.cc`, `theia-run.sh` | `0` | the number of this machine; added to the instance of each node |
| `THEIA_PG_SUPERVISOR_INSTANCE` | `platform/runtime/include/PgClient.hh`, `go/ref.go`, `tools/tap/tap.py` | `0` | a second stack on one host; `theia start --instance N` sets it |
| `THEIA_TREE_DIR` | `platform/supervisor/impl/core/fragments.cpp` | `/usr/lib/theia/tree.d` | folder of further groups. For tests: when it is set, the check of the files' owner is looser |
| `THEIA_PROCESS_NAME` | `platform/runtime/include/ParamsConfig.hh`, `go/process.go` | the compiled name | the process's name. The supervisor sets it |
| `THEIA_CONFIG` | `platform/runtime/include/ParamsConfig.hh`, `go/config.go` | none | one params file, by full path |
| `THEIA_CONFIG_DIR` | the same | `config` | the folder of the params files |
| `THEIA_SHARE_DIR` | `platform/runtime/include/ParamsConfig.hh`, `tools/theia.py` | `share`; for `theia models` `/opt/theia/share` | the folder of data files |
| `THEIA_NODE_CFG` | each generated `main.cc` | off | CPU and scheduler per node. The supervisor sets it |

## Updates on a board

All read by `platform/runtime/ota/update/theia_update.cc`.

| Name | Default | What it does |
|---|---|---|
| `THEIA_UPDATE_DIR` | `/var/lib/theia/update` | the record of the running update |
| `THEIA_OTA_HEALTH_WAIT_S` | `60` | seconds for the check after an update; `0` switches the check off, do not use it on a board |
| `THEIA_OTA_APP_STABLE_S` | `10` | seconds each process must run without a restart |
| `THEIA_OTA_HOOK_TIMEOUT_S` | `10` | seconds for the release's own `health` program |
| `THEIA_SWP_RUNTIME_WAIT_S` | `0` | seconds to wait for a fitting runtime |
| `THEIA_SWP_RETAIN` | `3` | old releases to keep |
| `THEIA_MACHINE` | from the tree | this machine's name. Also read by `services/com/impl/ComGrpcProxy_handlers.cc` (`central`), `services/ucm/impl/UcmDaemon_handlers.cc` (`master`), `tools/theia.py` |

For the `health` program of a release, `theia-update` itself sets `THEIA_RELEASE` (the release's folder) and
`THEIA_ARTIFACT` (its name).

## com, TLS and TIPC

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_COM_LISTEN` | `services/com/impl/ComGrpcProxy_handlers.cc` | param `grpc_listen`, `0.0.0.0:7700` | address of the main server |
| `THEIA_COM_TRACE_LISTEN` | `services/com/impl/TraceForwarder_handlers.cc`, `tools/supervisor-gui/src/grpc_client.cpp` | `0.0.0.0:7710` | address of the trace stream |
| `THEIA_COM_LOG_LISTEN` | `services/com/impl/LogForwarder_handlers.cc`, the same GUI file | `0.0.0.0:7711` | address of the log stream |
| `THEIA_COM_POLL_MS` | `services/com/impl/ComGrpcProxy_handlers.cc` | `1000` | how often com asks for the tree; below 50 is ignored |
| `THEIA_COM_TLS_REQUIRED` | `services/com/impl/com_tls.hpp` | off; `theia-run.sh` sets it on a board | mutual TLS and roles, or com does not start |
| `THEIA_COM_TLS_CERT`, `THEIA_COM_TLS_KEY` | `services/com/impl/com_tls.hpp` | none | com's certificate and key |
| `THEIA_COM_TLS_CA` | `services/com/impl/com_tls.hpp`, `tools/rtdb/rtdb_client.py`, the GUI; `api/gs_api/com_client.py` (ground-station) | none | the authority for the other side |
| `THEIA_COM_TLS_SLOT` | `services/com/impl/com_tls.hpp` | off | take certificate and key from a slot of `crypto` |
| `THEIA_CRYPTO_ENGINE` | `services/com/impl/com_tls.hpp` | `theia_crypto_engine.so` | the library for that |
| `THEIA_COM_TLS_CLIENT_CERT`, `THEIA_COM_TLS_CLIENT_KEY` | `tools/rtdb/rtdb_client.py`, the GUI | rtdb: `$THEIA_ROOT/dist/manifest/<machine>/certs/` | the tool's own certificate and key |
| `THEIA_COM_TLS_NAME` | the same two | the host of the target | the name to check in com's certificate |
| `THEIA_PKI_DIR` | `platform/runtime/ota/theia-run.sh` | `/etc/theia/pki` | the board's certificate, key and authority |
| `THEIA_MACHINE_MANIFEST` | `services/com/impl/machine_manifest.cc`, `services/com/impl/ComGrpcProxy_handlers.cc`, `theia-run.sh` | none | folder of `machines.json`, for the machines' names |
| `THEIA_TIPC_SCOPE` | `platform/runtime/src/TipcMux.cc`, `go/tipc.go` | this machine only | `cluster`: other machines of the TIPC cluster reach the nodes. There is no login |
| `THEIA_TIPC_NETID` | `theia-run.sh`, `tools/theia.py` | from the manifest | keeps two systems on one network apart |

**Two debug switches. Do not rely on them, and never set them on a board in use:** `THEIA_COM_INSECURE=1`
(`theia-run.sh`) lets com serve without TLS; `THEIA_COM_DEBUG_RPCS=1` (`services/com/impl/com_authz.hpp`) opens calls
that are refused otherwise.

## Logs, traces, crashes

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_LOGGER` | each generated `lib/Log.hh`, `go/log.go` | `stdio` | `stdio`, `null`, `file:<path>` or `syslog`. The supervisor sets it for its children |
| `THEIA_LOG_LEVEL` | each generated `main.cc`, `go/log.go`, `theia-run.sh` | `info` | `trace`, `debug`, `info`, `warn`, `error` |
| `THEIA_LOGGER_POLICY` | `platform/supervisor/impl/core/runtime.cpp` | `file:/tmp/theia` | where the logs are, as the supervisor reports it |
| `THEIA_TRACE` | `platform/runtime/include/Tracer.hh` | off | trace each node from the start |
| `THEIA_TRACE_CPU` | `platform/supervisor/impl/core/runtime.h` | off | log the raw CPU figures |
| `THEIA_RDS_TRACE` | `services/rds/transport/iceoryx_transport.cc` | off | an existing folder for the times of each chunk |
| `THEIA_TOMBSTONE_DIR` | each generated `main.cc` | off | folder for crash reports. The supervisor sets it |
| `THEIA_TRACE_DECODER_PATH` | `tools/supervisor-gui/src/trace_decoder_lib.cpp`, `rf_theia/adapters/trace_decoder.py` (rf-theia) | `env.sh` sets it | folders with trace decoders |
| `THEIA_TRACE_DECODER` | `tools/supervisor-gui/src/trace_decoder_lib.cpp` | off | one decoder; older form |

## Settings store and keys

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_PER_BACKEND` | `services/per/impl/PerClient_handlers.cc` | etcd | `mem`: keep settings in memory only |
| `THEIA_NETGRAPH` | `services/per/impl/PerClient_handlers.cc` | `netgraph.json` | addresses of the nodes that `per` informs |
| `THEIA_CRYPTO_SLOT_DIR` | `services/crypto/impl/CryptoProvider_handlers.cc`, `services/crypto/engine/theia_crypto_engine.cc` | `/etc/theia/crypto` | folder of the key slots |
| `THEIA_CRYPTO_HSM` | `services/crypto/impl/CryptoProvider_handlers.cc` | none | the hardware key store |
| `THEIA_CRYPTO_SLOT_PROVIDERS` | the same | all in software | `slot=hw` or `slot=sw`, separated by commas |

## Build and cross-compile

| Name | Read by | Default | What it does |
|---|---|---|---|
| `THEIA_RPI4_SYSROOT` | `toolchains/aarch64_linux_gnu/rpi4_sysroot.bzl`, `cmake/toolchain-rpi4.cmake` | `third_party/sysroot/rpi4` | the files of the target system |
| `THEIA_ORIN_SYSROOT` | the same `.bzl` | `third_party/sysroot/orin` | the same |
| `THEIA_AI64_SYSROOT` | the same `.bzl`, `third_party/sysroot/setup_ai64.sh` | `third_party/sysroot/ai64` | the same |
| `THEIA_CODEGEN_DIR` | `toolchains/codegen/theia_codegen.bzl` | `third_party/codegen-bookworm-x86` | ready code generators |
| `THEIA_NANOPB_GEN_DIR` | the same | from `.venv` | the nanopb generator |
| `THEIA_TARGET_SYSROOT`, `THEIA_TARGET_GCC_PREFIX`, `THEIA_TARGET_CPU`, `THEIA_TARGET_LIB_TRIPLE` | `cmake/toolchain-cross.cmake` | native build | a CMake cross-build |
| `THEIA_VERSION` | `.github/scripts/build-rpi4-runtime-deb.sh`, `.github/scripts/build-tools-deb.sh` | `0.1.0` | version of the packages these scripts make |

## Tests only

| Name | Read by | What it does |
|---|---|---|
| `THEIA_REQUIRE_TIPC` | `platform/runtime/test/own_net.hh`, `go/internal/tipctest/tipctest.go` | a test fails, instead of being skipped, without TIPC |
| `THEIA_UPDATE_CUT_AT` | `platform/runtime/ota/update/theia_update.cc` | ends the update at a named step, to test a power cut |
| `THEIA_COM_ENDPOINT`, `THEIA_COLLECTOR_ENDPOINT` | `testing/scenarios/services/log/trace_egress_lib.py` | com, and its trace stream |
| `THEIA_MIGRATE`, `CM_MIGRATION_DIR`, `CM_V1_DIGEST`, `CM_V2_DIGEST`, `CM_CONFIG_KEY`, `CM_ETCD_CONTAINER` | `testing/scenarios/services/config_migration/config_migration_lib.py` | the migration test, see `config-migration` |

`THEIA_TIPCTEST_INSIDE` is set and read by the Go tests themselves. Do not set it.

## Not environment variables

`${THEIA_WORKSPACE}` and `${THEIA_ROOT}` inside a file under `deploy/config/` are placeholders: `theia install`
replaces them.
