---
name: allocus-deploy
description: Deploy a web app — a single container or a multi-service stack (frontend + backend + database) — to the developer's Allocus box. Use when the user says "deploy this to allocus", "ship this to allocus", "put this on my allocus box", or wants to move/port an app to allocus.dev, including porting an app currently on Heroku, Scalingo, Render, or a bare Flask/Django/Rails/Node app with no Dockerfile. Scaffolds the Dockerfile(s) + allocus.yaml (+ optional GitHub Actions) and runs `allocus deploy` so the app goes live at <app>.<you>.allocus.dev with HTTPS.
---

# Deploy an app to Allocus

Allocus hosts an app as **one or more containers** on the developer's own box,
reachable at `<app>.<developer>.allocus.dev` with automatic HTTPS. Your job: make
this repo deployable and ship it — the developer should not have to hand-write
Docker, Compose, Traefik, or CI.

## 0. Preconditions (check, don't assume)

Run `allocus status`.

- **Command not found** → the CLI isn't installed. Tell the user to run
  `curl -fsSL https://allocus.dev/install | sh`, then `allocus login` (they paste
  the API key from their dashboard). Stop until done.
- **"not logged in"** → have them run `allocus login`.
- **box status `pending`** → tell them to click **Launch my box** on the dashboard.
  A box must be `provisioned`/`active` to deploy.

## 1. Understand the app — and where it deploys today

Inspect the repo to determine the stack, the **start command**, and the **port** the
app listens on. Also detect whether it's already deployed somewhere and **port it**
(see [Porting](#porting-an-app-deployed-elsewhere)):

- **Heroku / Scalingo / Render:** `Procfile`, `app.json`, `scalingo.json`,
  `render.yaml`, `runtime.txt`, `.python-version`, `Aptfile`.
- **Bare frameworks (no Dockerfile):** Flask/Django (`app.py`, `wsgi.py`,
  `manage.py`, `requirements.txt`, `pyproject.toml`), Rails (`Gemfile`, `config.ru`),
  Node (`package.json` `"start"`), static (`index.html`, a `build/` step).

Then decide the shape:

- **One process, no database** → a **single container** (§2–§3).
- **Multiple components** (frontend + API, an app + Postgres/Redis, a worker) →
  a **stack** (§Multi-service).

## 2. Write a real Dockerfile

Write a correct, minimal (multi-stage where sensible) `Dockerfile` for the detected
stack — never leave the `allocus init` placeholder. It must:

- build/install the app,
- `EXPOSE` the port,
- start the server bound to **`0.0.0.0:<port>`** (not `127.0.0.1`).

If a good Dockerfile already exists, keep it — just confirm the port.

## 3. Write `allocus.yaml`

For a single container:

```yaml
name: <app-slug>     # dns-safe: lowercase, hyphens; becomes <name>.<you>.allocus.dev
port: <port>
```

For multiple components, use the `services:` form below.

## Multi-service apps (frontend + backend + database)

Deploying a **stack** is a first-class Allocus feature and a key reason to use it.
Declare the components under `services:` — the CLI builds every service that has a
`build:` context, passes stock images through, and **generates the Traefik routing,
the `edge`/`internal` networks, and the volumes for you**. Do not hand-write Traefik
labels or networks.

```yaml
name: shop
services:
  web:                       # the ONE public entrypoint
    build: ./frontend        # a local build context → the CLI builds + pushes it
    port: 8080
    expose: true             # gets shop.<you>.allocus.dev + HTTPS
  api:
    build: ./backend         # internal only; reachable at http://api:3000
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
  db:
    image: postgres:16       # stock image → pulled directly, not built
    volumes: ["pgdata:/var/lib/postgresql/data"]   # named volume = persistence
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
```

Rules to follow when authoring a stack:

- **Exactly one service is public** — set `expose: true` (or name it `web`) and give
  it a `port`. Everything else stays private.
- **Services reach each other by service name** on the internal network:
  the API's DB host is `db`, the frontend's API host is `api`. Use those in env vars.
- **Persistence lives in named volumes** (declare `["<name>:/path"]`). Never rely on
  a container's own filesystem — containers are recreated on every deploy.
- **One git SHA pins the whole stack** → atomic deploy and rollback together.
- **Never put secrets in `allocus.yaml`.** Set them with `allocus secrets set
  KEY=value` (encrypted at rest; written to the box's `.env` at deploy time) and
  reference them as `${KEY}` in the manifest, or read them as env vars in the
  container. E.g. `allocus secrets set DB_PASSWORD=…`, then
  `DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app`.

## 4. Deploy

Run `allocus deploy`. It builds every service, pushes to the developer's private
registry namespace, and tells their box to pull + run the stack. It prints the live
URL on success.

## 5. Confirm

`curl -sSI https://<name>.<developer>.allocus.dev` should return `200`/redirect with
valid TLS within a minute. Share the URL.

## Porting an app deployed elsewhere

When dropped into a repo that deploys to another platform, translate its config to a
Dockerfile + `allocus.yaml`. Common mappings:

| You find | Do |
| --- | --- |
| `Procfile` `web: <cmd>` | That's your container start command → Dockerfile `CMD`. |
| `worker:` / `clock:` in `Procfile` | Extra services in a **stack** (own `build:`, no `expose`). |
| `runtime.txt` / `.python-version` / `.nvmrc` | Pin the Dockerfile base image to that version. |
| Heroku/Scalingo **Postgres/Redis addon** (`DATABASE_URL`/`REDIS_URL`) | Add a `db`/`redis` **service** to a stack; point the env at `db`/`redis` by name. |
| `app.json` / `scalingo.json` env vars | Carry them into the relevant service's `environment:`. |
| `Aptfile` / apt buildpack | `apt-get install` those packages in the Dockerfile. |
| Static site with a build step | Build in one stage, serve the output with an `nginx` image. |
| App reads `$PORT` (Heroku convention) | Pick a fixed `port` (e.g. 8080), set it in `allocus.yaml`, and make the app bind it (`gunicorn -b 0.0.0.0:8080`, or set `PORT` in `environment:`). |

Always end with a **real Dockerfile in the repo** — the point of porting is that the
app no longer depends on the other platform's buildpacks.

## Deploy on every push (GitHub Actions)

If the user wants auto-deploy on push to `main`, add
`.github/workflows/allocus-deploy.yml`:

```yaml
name: Deploy to Allocus
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - name: Install the allocus CLI
        run: pipx install git+https://github.com/allocusdev/cli
      - name: Deploy
        run: |
          allocus login --key "${{ secrets.ALLOCUS_API_KEY }}" --url https://allocus.dev
          allocus deploy
```

Then tell the user to add their API key as a repo secret: **Settings → Secrets and
variables → Actions → New repository secret**, name `ALLOCUS_API_KEY`, value = the
key from their dashboard. The runner builds and pushes the image itself, so no extra
registry setup is needed. (A keyless GitHub-OIDC path is on the roadmap; until then,
the repo secret is the supported method.)

## Notes

- **One app = one Compose stack.** The CLI generates the Compose + Traefik labels +
  networks from `allocus.yaml`, so you never write routing config by hand.
- Overloading the box just slows it down — that's expected at the spaghetti stage.
- **Secrets** (any app, not just stacks): `allocus secrets set KEY=value` — encrypted,
  written to the box `.env` at deploy, exposed to containers as env vars. Use this for
  API keys / DB passwords instead of committing them or baking them into the image.
- Rollback (whole stack, one SHA): `allocus rollback <previous-sha>`.
- Full docs: <https://allocus.dev/docs>.
