# Allocus — Claude Code plugin

Bundles the **`allocus-deploy`** skill so you can say **"deploy this to allocus"** in
Claude and it scaffolds + ships your app. It also helps existing Allocus apps migrate
to Heroku, Scalingo, or another host: configuration, portability checks, secrets,
data-transfer scripts, and cutover guidance. This repo is also the plugin **marketplace**
(`.claude-plugin/marketplace.json`).

## Install (Claude-native)

```sh
claude plugin marketplace add allocusdev/allocus     # the marketplace repo
claude plugin install allocus@allocus                # the plugin

curl -fsSL https://allocus.dev/install | sh          # the CLI
allocus login
```

Then, in any app repo, tell Claude: **deploy this to allocus**.

For an app already on Allocus, say **migrate this app to Heroku** (or name another
host). Claude prepares the target configuration and scripts, carries out the migration
where access permits, and identifies anything you must resolve before cutover. Data
transfer depends on supported source access and database-owner permissions.

> The marketplace is defined in this repo. Until it's hosted under `allocusdev`, add it
> from wherever the repo lives (e.g. `claude plugin marketplace add radbrt/allocus`).

## Two ways to get the skill (pick one)

- **Plugin** (above) — versioned, updatable, the canonical path. Add the MCP + slash
  commands here later.
- **Install script** — `curl -fsSL https://allocus.dev/install | sh` installs the CLI
  **and** drops this same skill into `~/.claude/skills/` for people not using plugins.

Don't do both, or Claude will see the `allocus-deploy` skill twice.

## Layout
```
.claude-plugin/marketplace.json   # repo = marketplace (lists the plugin)
plugin/
  .claude-plugin/plugin.json      # the plugin manifest
  skills/allocus-deploy/SKILL.md  # the skill (canonical copy)
  skills/allocus-deploy/references/migrate-from-allocus.md  # outbound migration workflow
```
