# Suites of the framework, and how to add one

## The folders

| Folder under `testing/scenarios/` | Holds |
|---|---|
| `_selftest/` | tests of the harness itself |
| `services/<fc>/` | one folder per functional cluster (com, config_migration, diag, idsm, log, nm, rds, sm) |
| `platform/` | the executor and the supervisor |
| `applications/`, `integration/`, `fixtures/` | applications, cross-process cases, shared data |

## Tags

| Tag | Meaning |
|---|---|
| `hermetic` | needs no running stack; CI runs these on every push |
| `live` | needs a running stack |
| `live-bazel` | builds with Bazel during the test |
| `selftest` | tests the harness |

Give every new suite `hermetic` or `live`. Run a dry check of the syntax first: `python -m robot --dryrun <file>`.

## Add a suite for a functional cluster

1. Make `testing/scenarios/services/<fc>/<name>.robot`, and beside it `<name>_lib.py` when you need keywords of your own.
2. Say in `Documentation` what must run, and which state it leaves behind.
3. To drive a state machine, add a tester node to the cluster's `package.art` with a `sender` port on the gate's
   interface and an address of its own, and put it in **no** composition. Copy `SmTester` in
   `system/services/sm/package.art`. Then check the addresses, from the theia root:
   `artheia check-addresses system/system.art`.
4. If the suite is hermetic, add its path to `.github/workflows/selftest.yml`.

## The generated code is up to date

`_selftest/fc_regen_stability/` makes the code of the clusters again and compares. Run it after a change of a
`.art` file or of the generator:

```sh
python -m robot --outputdir out testing/scenarios/_selftest/fc_regen_stability/fc_regen_stability.robot
```

## Add a scenario to the user flow

1. Put the user-side source into `ci/seeds/` (never generated files).
2. Write a function `sN()` in `ci/run.sh`, following the others: init, copy the seed, generate, build, install, live
   part inside the live check.
3. Write the suite `ci/test/sN_<name>.robot`. The library `ci/test/user_flow_lib.py` gives `Theia Call`, `Tipc Bound`,
   `Tipc Not Bound` and `Supervised Process Count`.
4. Nothing under `ci/` may be used by framework code (`ci/README.md`).

## Suites with a setup of their own

- `services/config_migration/`: needs etcd in a container, a seeded value and a built plugin; see `config-migration`.
- `testing/deploy/`: `python -m pytest testing/deploy/ -q` needs `ansible-core` and `ansible-lint`.
