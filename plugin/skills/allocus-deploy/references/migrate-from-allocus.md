# Migrate an app from Allocus

Help the app graduate to the user's chosen platform. Deliver working configuration,
necessary code changes, app-specific scripts, and a verified destination when access
allows. A migration is not complete just because an empty app boots: persistent data,
background work, secrets, and traffic must also be accounted for.

## Establish the source and destination

Inspect `allocus.yaml`, Dockerfiles, start commands, dependency locks, CI, and relevant
application code. Preserve the existing Allocus deployment as a fallback while preparing
the destination. If the source or target is ambiguous, use repo evidence, then ask only
for the missing choice. Do not replace the user's selected host with a preferred one.

Use installed CLI help and current official platform docs to verify commands, supported
deployment methods, runtime restrictions, and plan/region capabilities before relying
on them. Check Allocus CLI help before assuming it can export secrets, execute commands,
open a shell, transfer files, or reach a private database. A local Docker daemon does
not provide access to the remote box. Missing Allocus login should not prevent local
preparation from the repo.

Produce a short inventory mapping each source component to its intended destination:

- Public HTTP services, private APIs, workers, schedulers, and one-shot migration jobs;
  include commands, build contexts, runtime versions, and resource needs.
- Named volumes, bind mounts, SQLite files, uploads, and every database, cache, or queue;
  distinguish disposable caches from durable queues and customer-owned external stores.
- Environment variable **names**, secret scopes, build args, internal URLs, domains,
  path prefixes, and external integrations such as OAuth callbacks and webhooks.
- Existing deployment automation and any box-level setup the app actually relies on.

For each mismatch, state the impact, proposed fix, and whether it blocks deployment,
data transfer, or traffic cutover. Distinguish facts from assumptions and unresolved
checks. Continue configuration and script work that does not depend on an open question.
If blocked, name the exact access, user action, or architectural decision needed.

## Translate the deployment model

`allocus.yaml` is not a portable Compose deployment specification. Do not upload it
or the rendered Compose file and assume the destination will reproduce the stack.

| Allocus feature or dependency | Migration work |
| --- | --- |
| Multiple `services:` with different images/build contexts | Map each to supported process types, separate apps/services, or managed backing services. Check whether one destination app can use different build artifacts. |
| Fixed `port:` | Adapt public servers to the destination's assigned port and interface; verify startup command expansion of `$PORT`. |
| Private service names such as `db`, `redis`, `api` | Replace with destination connection URLs or supported private service discovery. Do not silently expose a private API to make it reachable. |
| `path:` and `strip_path:` through Traefik | Recreate routing with a supported gateway/proxy, consolidate entrypoints, or split domains. Preserve prefix handling; check browser API URLs, CORS, cookies, and authentication. |
| Named volumes or local persistent files | Use managed databases, object storage, or documented persistent disks. A successful image build does not transfer volume contents. |
| `depends_on`, health conditions, one-shot `migrate` service | Use the destination's release/deployment hook or an explicit one-off task. Add connection retries where needed; do not assume startup ordering survives. |
| Per-service `secrets:` allowlists | Preserve isolation. If the destination shares app config across process types, split apps or use another supported secret boundary. |
| `cpus:`, `memory:`, restart policies | Select suitable destination resources and lifecycle settings; these fields do not carry over. Check sleep/restart behavior and graceful shutdown. |
| One SHA deploys/rolls back the whole stack | Coordinate separate releases and schema compatibility. Code rollback does not restore data or undo schema changes. |
| `build_args:` and runtime `${KEY}` interpolation | Separate public build-time config from runtime secrets. Regenerate bundled frontend URLs; do not embed credentials in images or browser assets. |
| Allocus hostname/TLS and custom domains | Configure destination domains/certificates. Do not assume the platform-owned `*.allocus.dev` hostname can move; use a new URL or a user-controlled domain. |

Check app-specific constraints such as native packages, privileged operations, writable
paths, scheduled jobs, singleton workers, request duration, WebSockets, connection
limits, outbound access, and external allowlists when the app uses them. Do not turn
this into an unrelated infrastructure audit.

### Heroku starting points

- Choose buildpacks or containers based on the app. For buildpacks, recover runtime
  pins, OS dependencies, and build steps from the Dockerfile; add a `Procfile` and
  `app.json` only as needed. For containers, prepare the supported Dockerfile layout
  or `heroku.yml` and verify build context and image requirements.
- The public server must bind to `$PORT`. Container deployment does not preserve
  Compose networking or volumes; local state needs a separate home. See
  [Container Registry and Runtime](https://devcenter.heroku.com/articles/container-registry-and-runtime).
- Only `web` receives external HTTP traffic in an app. Multiple Allocus public
  services therefore need explicit routing or separate apps; naming a process `api`
  does not expose it. Map workers using the
  [Procfile model](https://devcenter.heroku.com/articles/procfile).
- Replace database/cache containers with suitable managed or external services.
  Use a [release phase](https://devcenter.heroku.com/articles/release-phase) where
  appropriate for schema migrations, and validate its failure behavior.

### Scalingo starting points

- Prepare the supported buildpack/runtime configuration and a
  [Procfile](https://doc.scalingo.com/platform/app/procfile); a Dockerfile's existence
  alone does not establish a supported deployment path. Verify the current build
  options before reusing images. `scalingo.json` can describe initial app setup
  where useful; it is not a general conversion of `allocus.yaml`.
- Bind the public server to `0.0.0.0:$PORT`. For private APIs, check the selected
  region/offer's [private networking](https://doc.scalingo.com/platform/networking/private/overview)
  and discovery rules rather than carrying over Compose hostnames.
- Use managed/external stores for persistent data; application filesystems are
  ephemeral (see [storage limitations](https://doc.scalingo.com/databases/sqlite)).
  Check the [postdeploy hook](https://doc.scalingo.com/platform/app/postdeploy-hook)
  for schema migrations and its timing/failure semantics; do not copy a Heroku
  `release:` entry assuming equivalence.

For other hosts, apply the same inventory and mappings using their official docs.
Do not promise production reliability from a provider name alone: match the selected
resources, backups, and availability features to the user's stated needs.

## Transfer configuration and secrets

Write a names-only mapping of required variables, their destination scope, and how
they will be supplied. Preserve application signing/encryption keys when existing
sessions or stored ciphertext depend on them. Recreate platform-specific credentials
and replace internal connection strings with destination URLs, including required TLS.
Let managed-service attachments supply their own variables where supported.

Use available secret stores or secure local input for values. Do not put values in
chat, committed manifests, generated runbooks, shell tracing, or printed CLI output.
Do not assume `allocus secrets list` reveals values or invent an export command. If
values cannot be retrieved through supported authorized access, list which names the
user must supply from their own records. Keep dump files and local secret files out
of git and protect their permissions. Validate presence without printing contents.

## Plan and assist with data transfer

Determine who controls each store and whether it stays in place or moves. A
customer-owned external database may need only a new allowlist entry or connection
configuration; do not copy or replace it without the owner's authorization. Separate
schema migrations from copying existing records.

For each store being moved, establish:

- Source access through a supported export, app-level export, approved tunnel, or
  owner-run command. If unavailable, provide the exact export requirements and
  destination import steps; do not invent remote execution or publicly expose a DB.
- Engine/version compatibility, required extensions, roles/ownership, encoding,
  destination privileges, capacity, and a suitable dump/import or replication method.
  For PostgreSQL, tools such as `pg_dump`/`pg_restore` may fit; verify client versions
  and the provider's restore procedure, such as
  [Heroku Postgres import/export](https://devcenter.heroku.com/articles/heroku-postgres-import-export).
- A consistent snapshot and a plan for writes during transfer: measured downtime
  with writes paused, or a supported replication/final-sync procedure. Include workers,
  scheduled jobs, webhooks, uploads, and durable queue producers/consumers.
- A rehearsal into an isolated target and validation of records, constraints,
  application queries, uploaded objects, and queue state. Compare useful counts or
  checksums without disclosing customer records.

Prefer logical exports or engine-native backups over copying a live database volume.
SQLite needs a consistent backup and, if the target requires another engine, an
explicit schema/data conversion. Redis may be a durable queue or session store, not
just a disposable cache; decide whether to drain, transfer, or deliberately rebuild it.
Do not promise zero downtime or lossless transfer without a verified mechanism.

Write app-specific export/import, validation, and deployment scripts when useful.
Require explicit source/destination identifiers, use secure credential inputs, fail
on errors, and separate read-only checks/export from restore and traffic switching.
Avoid destructive defaults, automatic retries of restores, overwriting existing
backups, and logging secrets. Verify syntax and exercise scripts locally against
disposable fixtures where feasible. Explain prerequisites and commands the owner
must run when live access is unavailable.

## Deploy, verify, and cut over

A request to migrate authorizes preparation and execution within available access;
do not stop at a plan when implementation is possible. Resolve missing account,
region, paid resource choices, or permissions only when they affect the next action.
Complete the independent preparation before asking for a decision. Before an
irreversible restore, destructive schema change, or production traffic switch, ensure
the specific target, write-handling plan, and rollback limits are understood and
authorized. Do not treat teardown or subscription cancellation as implied by migration.

1. Build and deploy the destination using explicit app/account/region identifiers.
   Rehearse with isolated data; prevent duplicate scheduled jobs, queue consumers,
   emails, or payment/webhook side effects while both deployments exist.
2. Validate through the destination URL: routing and prefixes, auth, DB reads/writes,
   uploads, workers, TLS, logs, and restart persistence. Check critical app behavior,
   not only HTTP status. Keep destination writers stopped until the chosen transfer
   and cutover plan permits them.
3. Take and verify the final backup, pause source writers or perform the agreed final
   sync, restore/validate data, and apply schema changes in the established order.
4. Switch the user-controlled domain or publish the new URL; update callbacks,
   webhooks, allowed origins, and frontend build config. Account for DNS propagation
   and traffic still reaching the old URL. Enable destination writers and jobs once.
5. Monitor errors and data integrity. Keep the source available for the agreed
   rollback window. After destination writes begin, routing back alone can lose data;
   define reconciliation/reverse sync or an explicit recovery procedure first.

Update deployment documentation and CI for the destination. Retire the Allocus
workflow when cutover is complete so a push cannot unintentionally revive old writers;
preserve fallback files until they are no longer needed. Leave source data and other
apps on the box intact unless cleanup is explicitly requested.

Report what was prepared, executed, and verified separately. Link generated files,
give the destination URL if deployed, and identify remaining blockers with concrete
next actions. Say clearly when the app is ready to deploy, deployed for testing, or
fully cut over; do not describe an unverified data migration as complete.
