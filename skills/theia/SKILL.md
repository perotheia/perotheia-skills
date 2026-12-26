---
name: theia
description: Work on Theia (perotheia), the AUTOSAR-Adaptive-style platform of supervised functional clusters on a C++ and Go actor runtime, modelled in the artheia .art language and built with Bazel, with its fleet tool colony and its ground station. Routes to one guide per task - orient in the tree, get the sources, compile, model in .art, write an app in C++ or Go, describe a rig, build what a target receives, provision and deploy, update over the air, cross-compile, test with rf-theia, operate and diagnose a running system, the MCP servers, configuration migration, AUTOSAR, a trial on a unit, working practice, security. Use for any work in a perotheia repository; read only the guide the task needs.
---

# Theia

One skill, many guides. Read this page, pick the guide for the task, and read only its `GUIDE.md` and the
reference files it names. Everything here is written for an agent that works **from the source tree**: there is
no installation of Theia for a developer, and no guide asks for one.

## Guides

| Task | Read |
|---|---|
| **First** | |
| what Theia is: node, composition, cluster; the repositories; the road from `.art` to a board | `orient/GUIDE.md` |
| get the sources and their submodules, the one environment, run Theia from the tree | `source-tree/GUIDE.md` |
| compile: the toolchain, the commands, the configurations, what breaks | `build/GUIDE.md` |
| the habits that save a day: first build, before a push, what must not be done | `practice/GUIDE.md` |
| **Write** | |
| model a system in `.art`, scaffold and generate | `model/GUIDE.md` |
| a first application in C++ | `app/GUIDE.md` |
| a process in Go: the Go runtime, its rules and limits | `go/GUIDE.md` |
| configuration, and its migration between versions | `config-migration/GUIDE.md` |
| AUTOSAR: the functional clusters, importing a communication matrix | `autosar/GUIDE.md` |
| **Build for a target** | |
| a rig: the machines and what runs where | `rig/GUIDE.md` |
| what a target receives: the packages (RPM on an image), a release, a software package | `distribution/GUIDE.md` |
| for another board | `cross-compile/GUIDE.md` |
| **Fleet** | |
| bring a board into a fleet and put software on it: colony, the ground station, the command line | `provision-deploy/GUIDE.md` |
| updates over the air: built, signed, published, rolled out, taken or gone back | `ota/GUIDE.md` |
| **Run and prove** | |
| test with Robot Framework (rf-theia) | `test/GUIDE.md` |
| look into a running system: the supervisor, the operator's view, the store, a tap | `operate/GUIDE.md` |
| a group that does not start, a child that is not heard, the supervisor that gives up | `diagnose/GUIDE.md` |
| show it on a unit of your own before it is landed | `trial/GUIDE.md` |
| the MCP servers of a source checkout | `tools-mcp/GUIDE.md` |
| **Always** | |
| a key, a certificate, a login, a port, a log: who may do what, and what an agent never does | `security/GUIDE.md` |
| the environment variables, each with the file that reads it | `reference/environment.md` |

## Rules for every guide

- **The source is the truth.** A command in a guide was read in the file it names. Where a guide and the code
  disagree, the code is right: do the task by the code and mend the guide.
- **Say what was run and where.** Read in the source, run in a folder on the build machine, run in a guest, run
  on a board: four different proofs. A report that does not say which is not a result.
- **Nothing that is not yours.** No guest, port, disk, tree, device or vault that you did not make.
- **Secrets stay in files.** Never a value in a chat, a commit, a log, a note or a page; a result names a file and
  a checksum. The person signs in; you never do it for them.
- **These repositories are public.** No address, machine name, account, key or person's name goes into them.
- **A section "Open" in a guide** is a question the source did not answer. Ask the agent that keeps the tree
  before you build on a guess.
