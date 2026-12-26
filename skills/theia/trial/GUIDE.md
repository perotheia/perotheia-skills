# A trial on a unit of your own

**Use this when** you must show that something works on a unit before it is landed: a package, an update, a
provisioning, a key in the security engine.
**Not for** the procedure itself (`provision-deploy`, `ota`), who may do it (`security`).

## What you need first

A guest of your own: the emulator started from an image's disk with a copy-on-write layer over it (a qcow2 over
the raw image), its own forwarded port for the shell, its memory and processors given. Never another's port,
disk or running guest. Who may reach a unit, and with which proof: see the guide `security`.

## One package without a whole image build

| You want | Do |
|---|---|
| to run an image's program on the build machine | unpack its packages into a folder (`rpm2cpio X.rpm \| cpio -idm`), then run it with the image's own loader and libraries: `ROOT/lib/ld-linux-*.so.* --library-path ROOT/usr/lib:ROOT/lib ROOT/usr/bin/PROG`. Shown to work for openssl, softhsm2-util, the update client and theia's tools |
| one recipe rebuilt | `bitbake -c compile RECIPE` in the build tree that exists, then take its package from the deploy folder. Never a second image build beside a running one |
| one file on a running unit | an update of one file (`mender-artifact write module-image -T single-file --compatible-types TYPE -f dest_dir -f filename -f permissions -f FILE`); it restarts nothing |

## A provisioning trial, in this order

1. A fresh unit in a guest of your own.
2. Its key is made on the unit, or in its security engine. The station is told the PUBLIC half only, beforehand.
3. The unit's update client signs in. Look for it in the update server's list of devices; then see that it
   reports its inventory.
4. One small deployment (a single file); then a whole bundle.
5. When done, remove your own test devices and artifacts, by their identifiers. Never a unit you did not make.

## A key in the security engine (PKCS#11)

- The provider between OpenSSL and the engine, pkcs11-provider, before its version 1.3 writes the public half of
  a P-256 key with the curve's numbers instead of its name. A server written in Go refuses that
  ("invalid ECDSA parameters"); Python and `openssl` accept it. The mend is the provider's own (in 1.3.0).
- So test the public half with a reader written in Go, not with `openssl` and not with Python.
- SoftHSM, the engine's stand-in, needs its `slots.mechanisms` set without the plain ECDSA-with-hash mechanisms,
  so that the provider chooses the right one (the image's configuration has the line).

## A guest as slow as a small board

Give the guest one processor (`-smp 1`) and start N busy loops inside it
(`systemd-run --unit=busyN sh -c 'while :; do :; done'`). A CPU quota on a user scope of the host does nothing.

## How you know it worked

State what was run and where: in a folder on the build machine, in a guest, or on a board. They are three
different proofs, and a report that does not say which is not a result.

## Where it is defined

The update client's configuration and the engine's in the image's layer; `platform/runtime/ota/` in the theia
repository for the installer; the security rules in the guide `security`.
