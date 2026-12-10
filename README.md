# zuora-operations-and-workflows

One Claude plugin, one skill: Zuora day-to-day operations and Zuora Workflow automation through the Zuora MCP connection.

---

## What's in the plugin

| Layer | File(s) | Purpose |
|---|---|---|
| Router | `skills/SKILL.md` | Entry point. Tool table, routing table, rules that apply everywhere |
| Operations domain | `skills/references/domains/operations/` | Account lookups, subscriptions, catalog, billing documents, billing previews, payments, memos, reports, RevPro, billing investigations |
| Workflows domain | `skills/references/domains/workflows/` | Discovering, designing, building, importing, running, and monitoring Zuora Workflows; CSV file-upload parameters; bulk update patterns |

The router carries no method. It decides which domain owns a request; the domain entry point (`operations.md` or `workflows.md`) carries the method and names the reference files to load on trigger.

Billing document template conversion is out of scope (`zuora-template-converter`).

---

## Repository layout

```
zuora-operations-and-workflows/
├── .claude-plugin/
│   ├── plugin.json          ← plugin name and version
│   └── marketplace.json     ← makes the repository a marketplace Claude can sync
├── skills/
│   ├── SKILL.md
│   └── references/
│       └── domains/
│           ├── operations/
│           │   ├── operations.md            ← entry point
│           │   ├── subscription-lifecycle.md
│           │   └── pricing-models.md
│           └── workflows/
│               ├── workflows.md             ← entry point
│               ├── task-types.md
│               ├── data-sources.md
│               ├── liquid-reference.md
│               └── jsonata-reference.md
├── README.md
└── CHANGELOG.md
```

---

## Install

This repository is private. Read access on GitHub is required.

### Claude (desktop and web)

Add the marketplace `nicoleta-hegedus/zuora-operations-and-workflows` under plugins, sync, and install **zuora-operations-and-workflows**.

If a Claude organization admin registers this repository as an organization marketplace synced from GitHub, members receive it through that sync instead, and commits to `main` can publish automatically.

### Claude Code (CLI)

```shell
/plugin marketplace add nicoleta-hegedus/zuora-operations-and-workflows
/plugin install zuora-operations-and-workflows@zuora-operations-and-workflows
```

---

## Requirements

- A Zuora MCP connector configured and authenticated against your tenant (sandbox or production)
- No credentials or MCP configuration ship with this plugin

---

## Adding a new domain

1. Create `skills/references/domains/<domain>/<domain>.md` as the entry point, with its reference files beside it.
2. Add a row to the routing table and the reference table in `skills/SKILL.md`.
3. Update the tables and the repository layout in this README.
4. Bump the version and add a `CHANGELOG.md` entry.

---

## Versioning

Semantic versioning. Every change bumps the version in `.claude-plugin/plugin.json` and adds a `CHANGELOG.md` entry. A merge to `main` is a publish.
