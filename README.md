# Docker Dev Env

A lightweight Docker development environment manager for Linux.

`dde` manages isolated Docker Compose environments for multiple projects, with a shared Nginx reverse proxy and a simple CLI.

Each project controls its own Docker environment. There are no predefined databases, runtimes, or required services.

## Features

- Independent Docker Compose environment per project.
- Different runtime versions for different projects.
- Support for arbitrary Docker services.
- Source code stays on the host.
- Dependencies such as `node_modules` stay on the host.
- Interactive terminal access inside a project's workspace container.
- Optional shared Nginx reverse proxy.
- Several HTTP hostnames per project, such as `project-a.dev` and `admin.project-a.dev`.
- TCP services on their own hostname, such as `postgres.project-a.dev`.
- Project-specific `.dev` hostnames.
- No need to install project runtimes directly on the host.

## Architecture

```text
Pop!_OS Host
│
├── ~/.dde/
│   ├── bin/
│   │   └── dde
│   ├── projects/
│   │   └── project-a.json
│   └── proxy/
│       ├── compose.yml
│       ├── nginx.conf
│       └── conf.d/
│
└── ~/projects/
    ├── project-a/
    │   ├── .dde.json
    │   ├── compose.yml
    │   ├── package.json
    │   ├── node_modules/
    │   └── src/
    │
    └── project-b/
        ├── .dde.json
        ├── compose.yml
        └── ...
```

### Components

**1. dde CLI**

Manages project registration, Docker Compose commands, workspace access, and proxy configuration.

**2. Project environments**

Every project owns its complete `compose.yml`. You decide which services, images, versions, volumes, and networks it needs.

**3. Shared Nginx**

A single Nginx container routes local hostnames to the appropriate project's web-facing service.

## Installation

### Prerequisites

- Linux (Pop!_OS / Ubuntu)
- Docker Engine
- Docker Compose plugin

The install script installs `jq` when it is missing.

### Install Docker Dev Env

From this repository:

```bash
chmod +x install
./install
```

`chmod +x install` makes the install file executable. The script then copies `dde` and the proxy files to `~/.dde`, marks `dde` executable, and adds `~/.dde/bin` to `PATH` in `~/.bashrc`. Run it again after pulling updates. Project registrations, proxy routes, and certificates are left in place.

Open a new terminal, or reload the current one:

```bash
source ~/.bashrc
```

## Creating a project

Each project requires two files:

```text
project-a/
├── .dde.json
└── compose.yml
```

### 1. Project metadata

Create `.dde.json`:

```json
{
  "name": "project-a",
  "domain": "project-a.dev",
  "compose": {
    "file": "compose.yml",
    "workspace": "workspace",
    "image": "node:24-bookworm",
    "command": "if ! command -v corepack >/dev/null 2>&1; then npm install -g corepack; fi"
  },
  "expose": [
    {
      "service": "web",
      "port": 3000,
      "protocol": "http",
      "hosts": ["project-a.dev"],
      "hostPort": 3000
    },
    {
      "service": "server",
      "port": 4000,
      "protocol": "http",
      "hosts": ["server.project-a.dev"]
    },
    {
      "service": "admin",
      "port": 3001,
      "protocol": "http",
      "hosts": ["admin.project-a.dev"]
    },
    {
      "service": "postgres",
      "port": 5432,
      "protocol": "tcp"
    }
  ]
}
```

`domain` defaults to `<name>.dev`. Each `expose` entry publishes one service.

- `protocol` is `http`, `https`, or `tcp`. It defaults to `http`.
- `hosts` defaults to `<service>.<domain>`, so the Postgres entry above is `postgres.project-a.dev`.
- `"primary": true` uses the bare domain, such as `project-a.dev`, when `hosts` is omitted.
- `hostPort` is optional. When it is set, Docker publishes that port on every interface and forwards it to the service `port`. `localhost` and the machine's IP both reach it. Ports 80 and 443 stay reserved for the shared proxy.
- One project can expose as many HTTP and HTTPS servers as it needs. Each hostname is a separate Nginx server.
- TCP services keep their normal port. Postgres stays on 5432.

`compose.workspace` is the service name `dde enter` opens. `compose.image` is the image for that container. `compose.command` is an optional shell snippet run in that container before Corepack and `sleep infinity`. Use it when the image does not include a tool you need, such as Corepack on Node 26. The project Compose file does not define this service. On `register` and `start`, the CLI writes it into the override.

### 2. Project Compose configuration

Example:

```yaml
services:
  web:
    image: node:24-bookworm
    working_dir: /workspace
    volumes:
      - .:/workspace
    command: sleep infinity

  postgres:
    image: postgres:18
    environment:
      POSTGRES_USER: project
      POSTGRES_PASSWORD: development
      POSTGRES_DB: project_a
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Do not attach the shared proxy network yourself, and do not define the workspace service yourself. Host `ports:` in the project file are optional. They still apply when you run Compose without dde. On `register` and `start`, the CLI writes a Compose override that:

- creates the workspace service from `compose.image`, mounts the project directory at `/workspace`, and on a Node image runs `corepack enable` before `sleep infinity`
- joins each HTTP and HTTPS service to the `dde-proxy` network and clears that service's host ports, except a `hostPort` publish
- replaces each TCP service's host ports with its own loopback address, for example `127.0.0.2:5432:5432`
- publishes `<hostPort>:<port>` on every interface when an entry sets `hostPort`

An `expose` entry can name the workspace service. Use that for apps you start inside the workspace, on the port each one listens on. The workspace stays on the project network and also joins `dde-proxy`. One container can have several hostnames:

```json
{ "service": "workspace", "port": 3000, "protocol": "http", "primary": true },
{ "service": "workspace", "port": 5000, "protocol": "http", "hosts": ["admin.project-a.dev"] },
{ "service": "workspace", "port": 8000, "protocol": "http", "hosts": ["server.project-a.dev"] }
```

Those apps must listen on `0.0.0.0`. The browser uses port 80: `http://project-a.dev`, `http://admin.project-a.dev`, and `http://server.project-a.dev`.

`https` uses the same proxy path. Nginx listens on `127.0.0.1:443` and forwards to the container's plain HTTP port. On `register` and `start`, the CLI uses `mkcert` to create one certificate for every HTTPS hostname and installs that local CA so the browser trusts it. `mkcert` must be installed on the host.

```json
{ "service": "workspace", "port": 4983, "protocol": "https", "hosts": ["drizzle.project-a.dev"] }
```

The browser opens `https://drizzle.project-a.dev`. The process inside the container keeps listening on port 4983 without TLS.

You do not have to use these services. You can define any services you need.

## Workspace and application services

The workspace is the interactive development environment. `dde` creates that container in the override. For `compose.image` set to `node:24-bookworm`, the generated service is:

```yaml
workspace:
  image: node:24-bookworm
  working_dir: /workspace
  volumes:
    - .:/workspace
  command:
    - bash
    - -c
    - if ! command -v corepack >/dev/null 2>&1; then npm install -g corepack; fi; if command -v corepack >/dev/null 2>&1; then corepack enable || true; fi; exec sleep infinity
```

`register` creates this container the first time. `compose.command` runs first when it is set. `corepack enable` then puts `pnpm` and `yarn` on the PATH. The first `pnpm` run downloads the version in `package.json` `"packageManager"`. `sleep infinity` keeps the container running so you can enter it. Change the image or command in `.dde.json` and run `register` again.

You can use this same container to run your application:

```bash
dde enter project-a
pnpm install
pnpm dev -- --host 0.0.0.0
```

A separate `app` service is optional.

Use one when you want your application server to run independently of your interactive workspace.

A project with no `expose` entries is not published on a hostname. TCP-only projects do not start the shared Nginx.

## Host files and dependencies

Source code and dependencies remain on the host.

Example:

```text
project-a/
├── src/
├── node_modules/
├── package.json
└── compose.yml
```

The Compose bind mount:

```yaml
volumes:
  - .:/workspace
```

makes the host project directory available inside the container.

This means:

- Edit files using your host IDE.
- Install dependencies from the container terminal.
- Dependencies are written to the host project directory.
- Runtime tools are provided by Docker images.

### Native dependency compatibility

Native packages may depend on the Node.js version, Linux libraries, and architecture.

Use compatible container and host environments when installing native dependencies.

## Hostnames

HTTP and TCP are published differently because TCP has no Host header. After DNS, a TCP connection is only an IP address and a port.

| Hostname | Kind | Where it lands |
|---|---|---|
| `project-a.dev` | HTTP | shared Nginx on `127.0.0.1:80`, then the `web` container |
| `server.project-a.dev` | HTTP | shared Nginx, then the `server` container |
| `admin.project-a.dev` | HTTP | shared Nginx, then the `admin` container |
| `drizzle.project-a.dev` | HTTPS | shared Nginx on `127.0.0.1:443`, then the container's HTTP port |
| `postgres.project-a.dev` | TCP | `127.0.0.2:5432`, then Postgres in that project |

Several projects can all use port 3000 or 5432. HTTP and HTTPS names share `127.0.0.1` and Nginx chooses the container. Each TCP service gets its own address in `127.0.0.0/8`, which Linux already treats as loopback, so the usual port still works:

```bash
psql -h postgres.project-a.dev -U project -d project_a
```

The CLI writes these names into `/etc/hosts` between `# BEGIN dde` and `# END dde`. That step uses `sudo`. HTTP names and HTTPS names point at `127.0.0.1`. HTTP stays on port 80. HTTPS stays on port 443.

## Daily workflow

### Register a project

```bash
cd ~/projects/project-a
dde register .
```

`dde register PATH` registers that directory. `.` is the current directory.

`--alias` adds a Bash alias named after the project:

```bash
dde register --alias .
```

The alias is written into the `# Docker Dev Env` section of `~/.bashrc`. Open a new terminal, or run `source ~/.bashrc`. After that, type the project name in the terminal to check it out:

```bash
project-a
```

That runs `dde checkout project-a`.

### Add a checkout alias

`dde alias` adds the same kind of Bash alias after a project is registered. Pass an alias name, or omit it to use the project name:

```bash
dde alias project-a
dde alias project-a pa
```

`dde alias project-a` lets you type `project-a`. `dde alias project-a pa` lets you type `pa`. Both run `dde checkout project-a`. Open a new terminal, or run `source ~/.bashrc`.

### Start the environment

```bash
dde start project-a
```

### Enter the workspace

```bash
dde enter project-a
```

Once inside the container:

```bash
node --version
corepack enable
pnpm install
pnpm dev -- --host 0.0.0.0
```

You are now working directly inside the project's Docker environment.

Exit the workspace:

```bash
exit
```

Your workspace container continues running.

### Checkout a project

`checkout` opens the workspace. If the project is stopped, it starts the project first.

```bash
dde checkout project-a
```

If a checkout alias exists, type that alias:

```bash
project-a
```

Closing the terminal that was running a dev server can leave that process in the workspace, so the port stays busy. `--fresh` restarts the project services first, which releases those ports, then opens the workspace:

```bash
dde checkout --fresh project-a
```

### Access the application

HTTP and HTTPS services:

```text
http://project-a.dev
http://server.project-a.dev
http://admin.project-a.dev
https://drizzle.project-a.dev
```

TCP services use the hostname and their normal port. For the example above, Postgres is `postgres.project-a.dev:5432`.

## CLI commands

| Command | Description |
|---|---|
| `dde register [--alias] PATH` | Register a project directory. `.` registers the current directory. `--alias` adds a Bash alias so typing the project name runs `dde checkout` |
| `dde alias PROJECT [ALIAS]` | Add a Bash checkout alias. Omit `ALIAS` to use the project name |
| `dde list` | List registered projects |
| `dde start PROJECT` | Start project services |
| `dde stop PROJECT` | Stop project services |
| `dde restart PROJECT` | Restart project services |
| `dde checkout [--fresh] PROJECT` | Start the project if it is stopped, then open a workspace shell. `--fresh` restarts services first so leftover listeners release their ports |
| `dde enter PROJECT` | Open an interactive workspace shell |
| `dde exec PROJECT COMMAND` | Execute a one-off command |
| `dde docker compose -p PROJECT COMMAND` | Run Docker Compose with the project file and the generated override merged |
| `dde logs PROJECT` | Follow project logs |
| `dde status PROJECT` | Show service status |
| `dde destroy [-v] PROJECT` | Remove project containers and networks. `-v` also removes named volumes |
| `dde proxy-start` | Start shared Nginx |
| `dde proxy-reload` | Reload Nginx configuration |
| `dde help` | Display help |

## Project isolation

Each project has its own Compose project name and private Docker network.

This provides:

- Independent service lifecycles.
- Different runtime versions.
- Independent named volumes.
- Independent service configurations.
- No requirement for globally installed project runtimes.

The shared proxy network is the intentional exception: HTTP and HTTPS services join it. TCP services stay on the project network and are published on a loopback address.

## Important notes

- Docker must be running before using the CLI.
- Host ports 80 and 443 on `127.0.0.1` must be free for shared Nginx.
- `https` routes need `mkcert` on the host. The CLI installs its local CA and writes the certificate.
- Run `./install` again after updating the kit. It refreshes `dde` and the shared proxy files.
- Applications must listen on `0.0.0.0` inside their containers.
- `register` and `start` ask for sudo when `/etc/hosts` changes.
- Stopping a project does not remove its data or its hostnames.
- Destroying a project removes its containers, networks, hostnames, and proxy configuration. Named volumes and source files are preserved. `dde destroy -v PROJECT` also removes named volumes. Source files stay either way. Destroy also removes checkout aliases for that project.

## Design principles

1. Docker Compose is the source of truth for project services.
2. Projects can use any Docker image or service.
3. No predefined service requirements.
4. Source code and dependencies stay on the host.
5. Runtime environments stay inside Docker.
6. The CLI generates the workspace container from `compose.image`. The project Compose file defines the other services.
7. Shared Nginx is used for HTTP and HTTPS services. TCP services are published on loopback addresses.
8. The CLI manages publication and the workspace container. It does not define application or data services.

---

**Docker Dev Env: one command to enter any project's isolated development environment.**