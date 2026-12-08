# zuora-operations-and-workflows

A Claude plugin marketplace with one plugin: a single skill covering Zuora day-to-day operations and Zuora Workflow automation through the Zuora MCP connection.

## What it covers

| Part | Capabilities |
|------|--------------|
| Operations | Account lookups, subscriptions, product catalog, billing documents, billing previews, payments, credit/debit memos, reports, RevPro, billing investigations |
| Workflows | Discovering, designing, building, importing, running, and monitoring Zuora Workflows; task types, Liquid, JSONata, CSV file-upload parameters, bulk update patterns |

## Install

This repository is private. You need read access to it on GitHub before you can add it.

### Claude desktop app

1. Open **Customize** and go to plugins
2. Choose **Add marketplace** and enter `nicoleta-hegedus/zuora-operations-and-workflows`
3. Sync, then install **zuora-operations-and-workflows**

### Claude Code (CLI)

```
/plugin marketplace add nicoleta-hegedus/zuora-operations-and-workflows
/plugin install zuora-operations-and-workflows@zuora-operations-and-workflows
/reload-plugins
```

### Update

```
/plugin marketplace update zuora-operations-and-workflows
/plugin update zuora-operations-and-workflows@zuora-operations-and-workflows
```

## Requirements

- A Zuora MCP connector configured and authenticated against your tenant (sandbox or production)
- No credentials or MCP configuration ship with this plugin

## Related

- `zuora-template-converter` covers billing document template conversion, which is out of scope here.
- This plugin supersedes the separate `zuora-operations` and `zuora-workflow-creator` skills.
