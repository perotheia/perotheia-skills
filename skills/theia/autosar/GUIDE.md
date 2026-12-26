# AUTOSAR: the functional clusters, and importing a communication matrix

**Use this when** you look for the service that does a job, or bring a vehicle's bus description (DBC or FIBEX) into
Theia.
**Not for** the `.art` language (`model`), building a service (`app`), or settings (`config-migration`).

Theia follows the **shape** of the AUTOSAR Adaptive Platform: small platform services, one process each, described by
models and manifests. It is not certified, claims no compatibility, and its interfaces are its own.

| AUTOSAR term | In Theia |
|---|---|
| functional cluster | a **composition** in `system/services/<fc>/`: one process |
| execution management | the supervisor, `platform/supervisor/` |
| ARXML | `.art` files (`artheia`) |
| SOME/IP | TIPC, with protobuf messages |
| event | **cast**: `interface senderReceiver`; no answer, many receivers |
| method | **call**: `interface clientServer`; one answer |
| manifests | `gen-manifest`, then `theia manifest` (see `rig`) |

## The functional clusters

Fifteen services form `cluster Services` in `system/services/cluster.art`. One section for each:
`references/functional-clusters.md`.

| Service | Job |
|---|---|
| `com` | the door to the outside, over gRPC |
| `crypto` | keys and certificates; other services never see a private key |
| `diag` | a diagnostic tester, over DoIP and UDS |
| `fw` | the firewall rules of the machine |
| `idsm` | intrusion detection |
| `log` | the log and trace streams |
| `nm` | the state of the network; wireless and tunnel |
| `osi` | CPU and memory limits for each process |
| `per` | stored settings (`config-migration`) |
| `phm` | health: counts faults and reports them upwards |
| `rds` | large data through shared memory: `references/rds.md` |
| `sm` | the state of the machine and of the function groups |
| `tsync` | the common time |
| `ucm` | the update of a vehicle with several boards |
| `shwa` | accelerator and host figures, power mode |

Two names are placeholders without a process: `exec` (the supervisor does the work) and `core`, in `services/nop/`.
Which service talks to which: `references/communication-matrix.md`.

## Import a communication matrix

A **DBC** file describes a CAN bus, a **FIBEX** file a FlexRay cluster. The import makes `.art` files from them, so
that nodes can use the frames as messages. A **PDU** is one frame's payload.

### What you need first

- An activated source tree (`source-tree`). The importers are part of `artheia`; nothing else is to install.
- The bus files. They usually belong to a vehicle maker: ask whether they, **and what is generated from them**, may go
  into the repository you use.
- A repository for the vehicle's bus model. It is a workspace of its own, not the framework.

### Steps

All from that workspace's root. The example vehicle is called `demo_car`.

1. Name the folders. The last folder of the output must have the bus's name:

   ```sh
   AR=demo_car
   PSP=vendor/autosar/$AR          # the bus files lie in $PSP/config
   OUT=$PSP/system/$AR
   ```

2. Import each CAN bus:

   ```sh
   artheia import-dbc --dbc $PSP/config/dbc/body.dbc --bus body \
       --out $OUT/body --package system.autosar.$AR
   ```

3. Import the FlexRay cluster. With a real file this takes minutes; `--no-validate` leaves out the parse of the result:

   ```sh
   artheia import-fibex --fibex $PSP/config/cluster.xml --bus flexray \
       --out $OUT/flexray --package system.autosar.$AR --no-validate
   ```

4. Join the buses. `--catalog` is repeated, once for each bus:

   ```sh
   artheia gen-autosar-system --catalog $OUT/body/catalog.json --catalog $OUT/flexray/catalog.json \
       --out $OUT/system.art --package system.autosar.$AR
   ```

5. Make the address table of each bus, for the gateway process:

   ```sh
   artheia gen-psp-netgraph --catalog $OUT/body/catalog.json --out $OUT/body/netgraph.json
   artheia gen-psp-netgraph --catalog $OUT/flexray/catalog.json --out $OUT/flexray/netgraph.json
   ```

6. Let the workspace find the package: `ln -s ../$PSP/system system/autosar`. Folder and package name must agree:
   `system/autosar/demo_car/` holds `system.autosar.demo_car`.

7. Use it in a node's `.art`:

   ```
   import system.autosar.demo_car.body.*
   ```

   Each frame `Speed_01` has an interface `Speed_01_Iface` for a `receiver` port.

8. Generate the code that reads and writes the frames, when a gateway needs it: `references/bus-code.md`.

| Option of the importers | Meaning |
|---|---|
| `--csv FILE` | take only the frames listed there (columns `signal_name`, `message_name`) |
| `--package P` | the package prefix; the default is `vendor.autosar`, so always give it |
| `--no-validate` | do not parse the result |

### How you know it worked

- Each import prints the number of frames. Compare it with the source.
- `artheia parse $OUT/system.art` ends without an error and shows one node `<Bus>_Bus` for each bus.
- A second run gives the same files: `git diff` is empty.

## Traps

- **Never edit the generated `.art`.** Mend the input or the importer, and run it again.
- `system.art` is thin: it only imports the buses. The bus nodes are in `<bus>/component.art`, the messages in
  `<bus>/package.art`.
- A bus node's address is made up; no process listens on it. The gateway sends the frames.
- The same frame name on two buses: use the full name, `system.autosar.demo_car.flexray.Speed_01_Iface`.
- `diag` accepts any tester that reaches TCP port 13400: there is no login, the UDS service SecurityAccess (0x27) is not
  implemented, and a write of a data identifier is not guarded. Do not rely on that door, and keep it off networks you
  do not trust. Who may do this, and with which proof: see the guide `security`.
- The comments in `system/services/*/package.art` name documents under `docs/`. They are not in the repository.

## Where it is defined

- `system/services/cluster.art`, `system/services/<fc>/package.art` and `component.art`, `services/<fc>/impl/`
- `artheia/artheia/cli.py`, `artheia/artheia/importers/autosar.py`
- `artheia/artheia/generators/autosar_system.py`, `psp_netgraph.py`

## Open

- The gateway process that reads `netgraph.json` and moves the frames is in none of the public repositories read for
  this guide. The import ends at the generated files.
