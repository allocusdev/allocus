---
name: allocus-deploy
description: Deploy the current web app to the developer's Allocus box. Use when the user says "deploy this to allocus", "ship this to allocus", "put this on my allocus box", or otherwise wants to host a web app on allocus.dev. Scaffolds a Dockerfile + allocus.yaml for the repo and runs `allocus deploy` so the app goes live at <app>.<you>.allocus.dev with HTTPS.
---

# Deploy an app to Allocus

Allocus hosts a web app as a container on the developer's own box, reachable at
`<app>.<developer>.allocus.dev` with automatic HTTPS. Your job: make this repo
deployable and ship it — the developer should not have to hand-write Docker or CI.

## 0. Preconditions (check, don't assume)

Run `allocus status`.
- **Command not found** → the CLI isn't installed. Tell the user to run
  `curl -fsSL https://allocus.dev/install | sh` (or `uv tool install allocus`), then
  `allocus login` (they paste the API key from their dashboard). Stop until done.
- **"not logged in"** → have them run `allocus login`.
- **box status `pending`** → tell them to click **Launch my box** on the dashboard
  (or `allocus` will report it). A box must be `provisioned`/`active` to deploy.

## 1. Understand the app

Inspect the repo to determine the stack, the **start command**, and the **port** the
app listens on:
- Look for `package.json` (Node), `requirements.txt`/`pyproject.toml` (Python),
  `go.mod` (Go), a static `index.html`, etc.
- Find or choose the listen **port** (default 8080). The app MUST listen on
  `0.0.0.0:<port>`, not `127.0.0.1`.

## 2. Write a real Dockerfile

Write a correct, minimal multi-stage-where-sensible `Dockerfile` for the detected
stack (do NOT leave the `allocus init` placeholder). It must:
- build/install the app,
- `EXPOSE` the port,
- start the server bound to `0.0.0.0:<port>`.

If a good Dockerfile already exists, keep it — just confirm the port.

## 3. Write `allocus.yaml`

A minimal manifest the CLI reads:
```yaml
name: <app-slug>     # dns-safe: lowercase, hyphens; defaults to the repo name
port: <port>
```
Keep `name` short and DNS-safe — it becomes the subdomain `<name>.<you>.allocus.dev`.

## 4. Deploy

Run `allocus deploy`. It builds the Dockerfile, pushes the image to the developer's
private registry namespace, and tells their box to pull + run it. On success it
prints the live URL.

## 5. Confirm

`curl -sSI https://<name>.<developer>.allocus.dev` should return `200`/redirect with
valid TLS within a minute (the box pulls the image and the router picks it up). Share
the URL with the user.

## Optional — deploy on every push (CI)

If the user wants auto-deploy on push to `main`, add
`.github/workflows/allocus-deploy.yml` that installs the CLI and runs `allocus
deploy`, authenticating with an `ALLOCUS_API_KEY` repo secret. (The production path is
GitHub OIDC — no stored secret — once the platform's OIDC broker is enabled.)

## Notes

- One app = one Compose stack; the CLI generates the Compose + Traefik labels for
  you from `allocus.yaml`, so you never write routing config by hand.
- Overloading the box just slows it down — that's expected at the spaghetti stage.
- Rollback: `allocus rollback <previous-sha>`.
