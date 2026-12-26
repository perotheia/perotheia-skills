# Security: who may do what, and what an agent never does

**Use this when** a step needs a key, a certificate or a login; before you write code that touches an identity, a
network port, an update or a log; before you report a result that involves a secret.
**Not for** the procedures themselves (`provision-deploy`, `ota`, `trial`).

## The one text

The rules are in one place, the **Perotheia security model** (the theia wiki, page `Security-Model`). This guide
does not repeat them: a second copy would drift. Beside it stands the **alignment page** (`Security-Alignment`):
what the code does not yet keep, most dangerous first, and the work that closes it.

Read them in this order for a task:

1. In the model, the rule's letter: **A** authorities and the vault, **Z** the security zone on a board,
   **I** identities, **P** provisioning, **N** networks, **U** updates, **B** on the board, **H** people.
2. In the alignment page, whether that rule is kept today. A rule on the gap list is not yet true. **Do not rely
   on it, and do not use the gap as a way of working.**

## The shape of it, in eight lines

| Who | Proves it by | May |
|---|---|---|
| the fleet owner | being at the ground station's host | every deed on the vault: fleets, people, strikes, the spare key |
| a person, role `operator` | a certificate of at most 7 days, got by signing with the SSH key listed for them | work the ground station for their own fleet |
| a person, role `service` | a certificate of 1 day | a shell on a unit of their fleet |
| a person, role `release` | their listed key over one update's checksum | have that update signed with the fleet's release key |
| a station | its station certificate | provision the units named in its run |
| a board | its board certificate, for its life; the register says whether it is active | talk to its fleet's services |
| the signer | nothing: it is the only reader of the vault | sign what a caller has proved a right to |
| a VPN | nothing | reach, never prove: it is access, not authority |

A board keeps its keys under `/security-zone`, in an engine reached through PKCS#11; on a board without the
hardware the engine is emulated, and the model says what that proves and what it does not.

## What an agent never does

- Type, read aloud, print or log a key, a token, a password or a code. A result names a file and a checksum,
  never a value. A secret lives in a file with mode 0600, never in a chat, a configuration under version control,
  a commit, a URL or a log.
- Sign in for a person, press a consent for them, or make a key, an account or a client in their name. The person
  does that; you say what is needed and wait.
- Use a setting that switches a check off (an unverified update, an unchecked server, a development certificate)
  on anything but a unit of your own made for the trial, and never to get past a refusal on someone's unit. A
  refusal is a result: report it.
- Carry a key from one machine to another. A unit makes its own keys; a station is told a public half.
- Write an address, a machine's name, an account or a person's name into a public repository, a page or a note.
- Touch a unit, a guest, a port or a vault you did not make.

## When your change touches a rule

1. Name the rule's letter and number in the change's description.
2. Write the test that fails when the rule is taken out of the code, and show it failing once.
3. Say what was not shown: a board, a real update server, a reboot. "Not run" is a line of the report.
4. If the code cannot keep the rule yet, do not weaken the rule in the text: add the case to the alignment page
   through whoever keeps the model.

## Where it is defined

The theia wiki: `Security-Model`, `Security-Alignment`. The ground station's own guide for a fleet's host
(`docs/INSTALL-FLEET-HOST.md` in the ground-station repository).
