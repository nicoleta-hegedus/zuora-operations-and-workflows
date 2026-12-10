---
name: zuora-operations-and-workflows
description: >
  Your go-to skill for anything Zuora: day-to-day operations and Workflow automation. Operations:
  accounts, subscriptions, orders, product catalog, billing, payments, invoices, credit/debit memos,
  reports, billing previews, revenue recognition (RevPro), querying Zuora objects, and billing
  troubleshooting ("check this account", "why was this invoice wrong", "cancel subscription",
  "set up a product", "run a report"). Workflows: create, design, import/export, update, run, and
  monitor Zuora Workflows and their tasks (callouts, queries, exports, emails, iterators, JSON
  transforms), plus any multi-step Zuora automation such as dunning, late fees, subscription
  suspension, chargebacks, payment retry, data sync, or CSV-driven mass updates, even if the user
  does not say "workflow". Excludes billing templates (use zuora-template-converter).
---

# Zuora Operations and Workflows

Entry point for any Zuora request handled through the Zuora MCP connection. This file routes; the domain files carry the method. Billing document templates are out of scope and have a dedicated skill (`zuora-template-converter`).

## How this skill is layered

| Layer | Answers | Loaded |
|---|---|---|
| **Core context** (this file) | Which tools exist and which domain owns the request | Always |
| **Domain** | How to do the work correctly: playbooks, patterns, rules | Routed by subject |
| **Domain references** | Field-level detail: pricing models, task types, data sources, Liquid, JSONata | On trigger from the domain file |

## Step 1: Route to the domain

Route by what the user wants done, not by the words they use. Read the domain entry point before acting.

| If the request involves... | Read |
|---|---|
| Data, an answer, or a one-off change on a specific account, subscription, order, invoice, payment, credit/debit memo, product, rate plan, report, billing preview, or RevPro report; billing troubleshooting | `references/domains/operations/operations.md` |
| A repeatable, scheduled, event-driven, or bulk multi-step process (dunning, late fees, suspension, chargebacks, payment retry, data sync, CSV-driven mass updates); anything mentioning workflows, tasks, callouts, Liquid, or JSONata | `references/domains/workflows/workflows.md` |

Many requests span both. Workflow design relies on the Operations domain for tenant research (`query_objects` for IDs, custom fields, and data validation), and an operational task that turns out to be recurring or bulk is a candidate for a workflow. Load both entry points when that is the case.

## Step 2: Load domain references only on trigger

Each domain entry point names the reference files it owns and when to read them. Do not load them up front.

| Domain | Reference | Contents |
|---|---|---|
| Operations | `references/domains/operations/subscription-lifecycle.md` | Creating, amending, renewing, and cancelling subscriptions; mid-term changes and proration |
| Operations | `references/domains/operations/pricing-models.md` | All charge types and charge models |
| Workflows | `references/domains/workflows/task-types.md` | Every workflow task type with field-by-field explanations and templates |
| Workflows | `references/domains/workflows/data-sources.md` | Database tables, queryable objects, export data sources, joins, filter operators |
| Workflows | `references/domains/workflows/liquid-reference.md` | Liquid tags, filters, objects, and Zuora-specific extensions |
| Workflows | `references/domains/workflows/jsonata-reference.md` | JSONata navigation, expressions, and built-in functions |

## Available MCP Tools

Pick the right tool for the job. Do not default to `ask_zuora` when a direct action tool exists.

| Tool | When to Use |
|------|-------------|
| `query_objects` | **The workhorse.** Look up any Zuora object: accounts, subscriptions, invoices, payments, products, rate plans, charges, credit/debit memos, orders, usages, and 30+ more object types. Supports filtering, sorting, pagination, field selection, and expanding related objects. |
| `get_account_summary` | Quick account overview with recent credit/debit memos. Use when the user asks about a specific account. |
| `create_subscriptions` | Create new subscriptions with any pricing model. Supports new or existing accounts, all 16+ charge models, custom fields. Has a `help` mode for guidance. |
| `cancel_subscriptions` | Cancel subscriptions with configurable policy (end of term, end of last invoice period, specific date). Handles billing and credit options. |
| `renew_subscriptions` | Renew termed subscriptions. Extends the current term with existing renewal settings. |
| `create_products` | Create new products in the catalog. |
| `create_product_rate_plans` | Create rate plans within a product. |
| `create_product_rate_plan_charges` | Create charges within a rate plan. Supports all 16 charge models including tiered, volume, overage, discount, and multi-attribute pricing. Has a `help` mode. |
| `manage_billing_documents` | Generate PDFs, list files, email, or download invoices, credit memos, and debit memos. |
| `manage_billing_previews` | Preview future billing before it happens. Create preview runs, check status, download CSV results. |
| `manage_reports` | Search, list, run, export, and manage Zuora Billing reports. |
| `run_reports` | Run a specific report by name or ID with auto-polling for completion. |
| `manage_revenue_reports` | Zuora Revenue (RevPro) reports — list, run, check status, download. |
| `manage_workflows` | Discover, inspect, create, and manage workflows. Operations: `workflow_guidance`, `list_workflows`, `get_workflow_details`, `match_workflows`, `update_workflow`, `delete_workflow`, `import_workflow`, `export_workflow`. |
| `run_workflows` | Execute workflows and monitor runs. Operations: `run_workflow`, `get_run_status`. |
| `ask_zuora` | General Zuora knowledge questions — concepts, best practices, how things work. Use when you need to explain something or when no direct action tool applies. |
| `zuora_codegen` | Generate integration code (Java, Python, Node.js, C#, curl). Use only when the user needs code, not for operational tasks. |
| `zuora_approval` | Approve or reject sensitive operations that require confirmation. |

## Rules that apply in every domain

1. **Confirm before mutating data.** Creating, cancelling, renewing, importing, activating, or running anything that changes the tenant: summarize what is about to happen and get the user's OK.
2. **Do not guess IDs.** Query for them or ask. Never fabricate Zuora IDs.
3. **Query for tenant data; use `ask_zuora` for knowledge.** When the user wants actual data from their tenant, query it.
