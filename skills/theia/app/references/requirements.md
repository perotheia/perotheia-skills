# Functional and non-functional requirements

Read this before you remove, simplify or rewrite code.

| Kind | What | Rule |
| --- | --- | --- |
| **functional** | what the system needs to do its work: the whole data path. For example the gateway with its parsing of bus descriptions, the bus nodes and their interfaces, the supervisor starting children, the trace output, the storage and migration of config | It works or it does not. Keep it |
| **non-functional** | speed, security, comfort, elegance | Almost always a compromise. Improve it until it is good enough |

## The rule

When a functional part has a non-functional problem, keep the function and work around the problem: resolve lazily, show a
reduced view, put the costly case behind an option, set a limit, do it later. Never take the function away to make the
other problem go.

Before you remove code, ask: is it a part of the data path? If yes, it stays.

Security is listed as non-functional here in the sense of "weighed against cost". The rules that must hold are in the
guide `security`; this page does not relax them.

## Compromises that are accepted

- The model of a full bus parses slowly. `artheia parse` therefore shows such a package by its nodes only; `--force`
  opens it in full.
- Trace settings go from `tdb` to the supervisor, not through `com`.
- A snapshot of `per` holds the config only. It is not a backup of etcd.

## The mistake behind this page

To make a slow parse go away, working bus nodes and their interfaces were once deleted. The work that followed only
rebuilt what had been there. The right answer was a reduced view of the model.
