# The ground station: parts, start, views

Back to the task: [../GUIDE.md](../GUIDE.md). The one text for the installation is `docs/INSTALL-FLEET-HOST.md` in the
ground-station repository. Follow it there; this page says what it sets up. Who may do this, and with which proof: see
the guide `security`.

## Parts

| Part | What it is |
|---|---|
| Mender server | upstream, at a pinned release, started by `mender/server/up.sh`; its own compose project |
| `gs-s3` | the store: runtimes, app packages, roles, Distributions, rollouts |
| `gs-api` | the API behind the page; also signs the boards' certificates |
| `colony-api` | runs colony's plays |
| `gs-web` | the page; it passes `/api` on to `gs-api` |

## Start and stop (from the ground-station checkout, on the fleet's host)

1. `mender/server/up.sh up` starts the Mender server. It comes first: it makes the network the rest joins.
   `up.sh user <email> <password>` makes the first administrator, `up.sh down` stops it.
2. Write `.env` as the install document says. `docker compose` refuses to start until these are set: `MENDER_TOKEN`,
   `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `GS_API_KEY`, `COLONY_API_KEY`, `GS_COM_AGGREGATOR`, `MENDER_CA_PATH`,
   `MENDER_GATEWAY_IP`, `SSH_KEY`, `GS_PKI_PATH`, `THEIA_S3_ENDPOINT`.
3. `docker compose up -d --build`. `gs-api` makes missing buckets itself.
4. Publish the public half of the signing key to the store before the first board is provisioned: from the workspace
   that holds the key pair, `theia cert copy --s3 <url>`. colony refuses to provision a board without it.

`GET /api/health` answers when `gs-api` runs.

## Views of the page

| View | For |
|---|---|
| Deployment | choose boards and a Distribution, deploy, see the history of both planes |
| Fleet | the boards; Add device, Deploy runtime, groups, pins |
| Releases | the runtimes and app packages in the store |
| Distributions | bind a runtime and an app package for each role |
| Rollouts | an app version onto a group, in phases |
| Vehicles | an update that all boards of a vehicle keep, or none (guide `ota`) |

## Tools in the repository

| Tool | What |
|---|---|
| `tools/swp-publish.sh` | sign an app package and put it into Mender (guide `ota`) |
| `tools/operator-cert.sh <name>` | an operator's certificate for tools that speak to a board |
| `tools/gs.py` | a small client of the API for scripts: `devices`, `apps`, `runtime`, `deployments`, `status`, `deploy-app` |
| `fleet/fleet.py` | a client of Mender itself |
| `contrib/mcp_gs.py` | an MCP server over the API |
