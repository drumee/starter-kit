# Drumee Starter Kit

The fastest way to get a full Drumee running on your machine and start building
on it.

- **Website:** [drumee.com](https://drumee.com)
- **Documentation:** [docs.drumee.com](https://docs.drumee.com/introduction/)

> This kit is for **development**. It runs on a simplified, localhost-only
> setup and is not meant for production. For a real instance, use
> [docker-hosted](https://github.com/drumee/docker-hosted),
> [debian-hosted](https://github.com/drumee/debian-hosted) or
> [synology-hosted](https://github.com/drumee/synology-hosted).

---

## What this is

This repository is **not** the Drumee application source. It is a scaffolding kit
that configures, builds and runs a local Drumee instance inside a Docker
container, and clones the real sources next to it so you can edit them:

| Path | What lands there |
|---|---|
| `drumee-os/server-team` | Back-end source, cloned from [server-team](https://github.com/drumee/server-team) |
| `drumee-os/ui-team` | Front-end source, cloned from [ui-team](https://github.com/drumee/ui-team) |
| `runtime/` | Built output, bind-mounted into the container |
| `storage/db`, `storage/data` | MariaDB and the Drumee meta filesystem — your persistent state |

`drumee-os/`, `runtime/`, `storage/` and the generated config files do not exist
in a fresh clone. They appear when you run the setup below.

Drumee is a pure client-side-rendering application: the back-end serves the
loader and a WebSocket connection, and there is no server-side rendering of the
front-end.

## Requirements

- Docker 28 or newer
- Node.js 22 or newer
- 8 GB RAM, 2 GHz CPU, and disk space for whatever you plan to store

If you do not have them: [Docker install guide](https://docs.docker.com/engine/install/debian/) ·
[Node.js downloads](https://nodejs.org/en/download/)

## Setup

Setup is deliberately split in two — once on the host, once inside the container.
Both are one-time.

```console
git clone https://github.com/drumee/starter-kit.git
cd starter-kit
npm i
npm run configure
```

`npm run configure` renders the templates in `configure/templates/`, clones and
builds the back-end and front-end sources, and starts the container.

```console
npm run server.configure
```

This runs the in-container setup: infrastructure, MariaDB, the pre-built schema
pools, and the admin user.

## Running it

```console
npm run server.start
```

Then open `storage/data/tmp/welcome.html` and click the link to set the admin
password. The link is **single-use** — to change the password afterwards, use the
Drumee interface.

The container exposes HTTP on **`8080`** and HTTPS on **`4443`** by default. Both
are set by the `--http-port` / `--https-port` arguments in the `configure`
script, so change them there if they clash with something.

### Everyday commands

All `server.*` and `log.*` scripts are `docker exec` wrappers around the
container named `starter-kit`.

| Command | What it does |
|---|---|
| `npm run server.start` | Start the daemons — MariaDB, nginx, Redis, the pm2 ecosystem |
| `npm run server.stop` | `pm2 stop all` |
| `npm run server.status` | `pm2 list` |
| `npm run server.shell` | A bash shell inside the container |
| `npm run log.main` | Tail the `main` process log |
| `npm run log.service` | Tail the `main/service` process log |

## How the back-end is laid out

Three pm2-managed processes:

- **`factory`** — pre-builds database schemas into a pool for dynamic allocation.
- **`main`** — serves the application loader and holds the client WebSocket.
- **`main/service`** — the microservices runner. The available services are
  declared in `drumee-os/server-team/acl`.

## Development loop

Edit the cloned sources in place and run their watchers:

```console
cd drumee-os/server-team && npm run dev   # syncs to runtime/server/main, restarts
cd drumee-os/ui-team && npm run dev       # bundles into runtime/ui/main, restarts
```

`runtime/` is bind-mounted into the container, so a rebuild on the host is picked
up by the running server without restarting it yourself.

## Layout

| Directory | Purpose |
|---|---|
| `configure/` | Host-side configurator and its templates |
| `docker.d/` | Mounted at `/var/lib/drumee/start.d`; in-container entrypoints and the DB seeders |
| `docker.d/schemas/templates/` | Schema SQL and the seed databases |
| `bin/` | Host scripts mounted read-only at `/usr/share/drumee/bin` |

`docker.yaml`, `setup` and `docker.d/configure` are **generated**. Edit the
templates in `configure/templates/`, not the generated output.

## Troubleshooting

**Ports already in use.** `8080` and `4443` are the defaults; change them via the
`configure` arguments.

**`npm i` fails.** Clear the cache with `npm cache clean --force` and retry. Note
that the `preinstall` hook also installs dependencies in `docker.d/` and
`configure/`, so a failure there stops the whole install.

**The container is up but nothing responds.** Check the processes with
`npm run server.status`, then read `npm run log.main` and `npm run log.service`.

## Contributing

See the org [CONTRIBUTING guide](https://github.com/drumee/.github/blob/main/CONTRIBUTING.md).
Questions: [Discussions](https://github.com/orgs/drumee/discussions).

## License

AGPL-3.0 — see [LICENSE](LICENSE).
