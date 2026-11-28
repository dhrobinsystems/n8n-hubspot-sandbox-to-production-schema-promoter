# n8n-hubspot-sandbox-to-production-schema-promoter

An idempotent, non-destructive HubSpot CRM schema diffing and promotion engine built in **n8n**. It compares custom property groups, custom properties, and pipeline/stage definitions between a **HubSpot Sandbox** (Developer or Enterprise) and a **HubSpot Production** portal through the CRM v3 APIs. Every run produces a structured migration diff plan (`schema_version: "1.0.0"`) and human-readable Markdown report with a dry-run approval gate before any write request is sent to Production.

```text
HubSpot Sandbox (groups · properties · pipelines)
   contacts ─► companies ─► deals ─► tickets
      │           │          │          │
      ▼           ▼          ▼          ▼
strip hubspotDefined ─► diff vs. Production ─► migration plan + markdown report
                                                         │
                                     DRY_RUN ◄───────────┤
                                                         │
                                                         ▼
          ordered v3 apply (1. groups ─► 2. properties ─► 3. pipelines/stages)
                                                         │
                                                         ▼
          throttled batch execution (SplitInBatches + 250ms Wait) ─► audit & error log
```

Safe by default. Out of the box, `dry_run` defaults to `true` (`dry_run ?? true`) when omitted or `true`, producing a full diff report without sending `POST` or `PATCH` schema writes to Production. Live schema updates only run when `dry_run` is explicitly set to `false`.

## Contents

- [Why this design](#why-this-design)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Execution steps: going live](#execution-steps-going-live)
- [Input parameters and configuration](#input-parameters-and-configuration)
- [Diff rules, ordering, and destructive-change guardrails](#diff-rules-ordering-and-destructive-change-guardrails)
- [Error handling and rate limits](#error-handling-and-rate-limits)
- [Troubleshooting](#troubleshooting)
- [Repository layout](#repository-layout)
- [Author](#author)
- [Disclaimer](#disclaimer)
- [License](#license)

## Why this design

| Problem in CRM schema promotion | How this engine handles it |
| :--- | :--- |
| **Blind schema pushes break live forms or integrations** | Every run defaults to `dry_run: true` and outputs a versioned plan (`schema_version: "1.0.0"`) plus a `markdown_report` before any `POST` or `PATCH` call is made. |
| **Creating properties before their field group exists** | Actions are strictly ordered by dependency: `CREATE_GROUP` (`order: 1`) runs before `CREATE_PROPERTY` and `UPDATE_PROPERTY_SAFE` (`order: 2`), which run before `CREATE_PIPELINE` and `UPDATE_PIPELINE_STAGES` (`order: 3`). |
| **Changing field types or deleting dropdown options corrupts data** | Type or `fieldType` mismatches, removed options, option `value` changes, and removed pipeline stages are isolated under `SKIPPED_DESTRUCTIVE` rather than applied automatically. |
| **Accidental deletion of Production-only fields or pipelines** | Properties or pipelines that exist in Production but are absent in Sandbox are never deleted or archived. |
| **System/default HubSpot fields pollute diffs** | Properties and groups marked `hubspotDefined: true` or `archived: true` are filtered out so only custom schema definitions are compared. |
| **Bursting HubSpot APIs triggers 429 rate-limit errors** | Live execution loops through `Split In Batches` (`batchSize: 1`) paired with a `250ms` `Wait` node and `continueOnFail: true` error logging. |

## Architecture

![Workflow Overview](assets/workflow-overview.png)

```mermaid
flowchart TD
    T1[Manual Trigger] --> CFG
    T2[Webhook Trigger] --> CFG
    CFG[Normalize Run Config<br/>dry_run default true · object_types] --> SBG[Sandbox: Get Property Groups]
    CFG --> SBP[Sandbox: Get Properties]
    CFG --> SBPI[Sandbox: Get Pipelines]
    CFG --> PRG[Production: Get Property Groups]
    CFG --> PRP[Production: Get Properties]
    CFG --> PRPI[Production: Get Pipelines]
    SBG --> BND[Bundle Sandbox & Prod Schemas]
    SBP --> BND
    SBPI --> BND
    PRG --> BND
    PRP --> BND
    PRPI --> BND
    BND --> DIFF[Schema Diff Engine v1.0.0<br/>CREATE · UPDATE_SAFE · SKIPPED_DESTRUCTIVE]
    DIFF --> GATE{Safety Gate:<br/>dry_run === true?}
    GATE -- yes --> DRY[Dry Run Report Output<br/>JSON plan + markdown_report]
    GATE -- no --> EXP[Explode Ordered Actions<br/>1. Groups -> 2. Properties -> 3. Pipelines]
    EXP --> BAT[Split In Batches<br/>batchSize: 1]
    BAT -- done --> AUD[Execution Audit & Error Logger]
    BAT -- next --> EP[Resolve HubSpot v3 Endpoint<br/>POST / PATCH]
    EP --> APP[Production: Apply Schema Change<br/>continueOnFail: true]
    APP --> WAIT[Rate Limit Throttle<br/>250ms Wait] --> BAT
```

The workflow in `workflow.json` uses core n8n nodes (`manualTrigger`, `webhook`, `code`, `httpRequest`, `if`, `splitInBatches`, `wait`, and `stickyNote`) with `hubspotAppToken` predefined credentials (`YOUR_SANDBOX_HUBSPOT_CREDENTIAL` and `YOUR_PROD_HUBSPOT_CREDENTIAL`).

## Prerequisites

- **n8n 1.x or later** (self-hosted or cloud) with `workflow.json` imported.
- **Two HubSpot Private Apps** (one in your Sandbox portal and one in your Production portal) with schema scopes matching the object types you promote:
  - `crm.schemas.contacts.read` and `crm.schemas.contacts.write`
  - `crm.schemas.companies.read` and `crm.schemas.companies.write`
  - `crm.schemas.deals.read` and `crm.schemas.deals.write`
  - `crm.schemas.tickets.read` and `crm.schemas.tickets.write`
- **Two n8n HubSpot App Token credentials** configured using placeholder naming:
  - `YOUR_SANDBOX_HUBSPOT_CREDENTIAL` (with Sandbox token `YOUR_SANDBOX_HUBSPOT_TOKEN`)
  - `YOUR_PROD_HUBSPOT_CREDENTIAL` (with Production token `YOUR_PROD_HUBSPOT_TOKEN`)
- **Schema backup & staging verification:** Back up your Production schema metadata and always validate with a dry run first.

## Quick start

1. **Import `workflow.json` into n8n:** Open n8n → **Workflows** → **Import from File** → select `workflow.json`.
2. **Assign credentials:** Attach `YOUR_SANDBOX_HUBSPOT_CREDENTIAL` to the three `Sandbox - Get *` HTTP Request nodes, and `YOUR_PROD_HUBSPOT_CREDENTIAL` to the `Production - *` HTTP Request nodes.
3. **Run a dry run:** Execute **Manual Trigger** (or send a `POST` request to `https://your-n8n-instance.example/webhook/hubspot-schema-promoter` with `{"dry_run": true}`).
4. **Inspect `Dry Run Report Output`:** Review `summary`, `markdown_report`, `actions`, and `skipped` before enabling live writes.

## Execution steps: going live

| Step | Configuration / Action | What happens |
| :--- | :--- | :--- |
| **1. Dry-run baseline** | `dry_run: true` (default) | Extracts Sandbox and Production groups, properties, and pipelines; builds the `v1.0.0` diff plan and Markdown report; makes zero `POST`/`PATCH` changes to Production. |
| **2. Review diff & skipped list** | Inspect `markdown_report` and `skipped` | Confirm `CREATE_GROUP`, `CREATE_PROPERTY`, `UPDATE_PROPERTY_SAFE`, `CREATE_PIPELINE`, and `UPDATE_PIPELINE_STAGES` match expectations; manually review any `SKIPPED_DESTRUCTIVE` items. |
| **3. Scoped object test** | `dry_run: false`, `object_types: ["contacts"]` | Applies non-destructive changes for a single object type first and inspects `Execution Audit & Error Logger`. |
| **4. Full non-destructive promotion** | `dry_run: false`, `object_types: ["contacts", "companies", "deals", "tickets"]` | Executes all safe actions in dependency order (`1 -> 2 -> 3`) through the `250ms` throttled batch loop. |
| **5. Post-run verification** | Re-run with `dry_run: true` | Confirms planned additive actions drop to zero for already-promoted groups, properties, and pipelines. |

## Input parameters and configuration

Both the **Manual Trigger** and **Webhook Trigger** (`POST /webhook/hubspot-schema-promoter`) pass input through **Normalize Run Config**:

```json
{
  "dry_run": true,
  "object_types": [
    "contacts",
    "companies",
    "deals",
    "tickets"
  ]
}
```

| Parameter / Env Var | Default | Behavior |
| :--- | :--- | :--- |
| `dry_run` | `true` | Defaults to `true` when omitted (`dry_run !== undefined ? Boolean(raw.dry_run) : true`). When `true`, routes to **Dry Run Report Output** without applying schema writes. |
| `object_types` | `["contacts", "companies", "deals", "tickets"]` | List of HubSpot object types queried across `/crm/v3/properties/{objectType}/groups`, `/crm/v3/properties/{objectType}`, and `/crm/v3/pipelines/{objectType}`. |
| `N8N_WEBHOOK_URL` | `https://your-n8n-instance.example/webhook/hubspot-schema-promoter` | Example webhook endpoint in `.env.example`. |
| `HUBSPOT_SANDBOX_PORTAL_ID` / `HUBSPOT_PROD_PORTAL_ID` | `YOUR_SANDBOX_PORTAL_ID` / `YOUR_PROD_PORTAL_ID` | Placeholder portal identifiers in `.env.example` (no live IDs or tokens). |
| `SLACK_ALERT_CHANNEL_ID` | `YOUR_SLACK_CHANNEL_ID` | Optional notification channel placeholder in `.env.example`. |

## Diff rules, ordering, and destructive-change guardrails

The **Schema Diff Engine** (`schema_version: "1.0.0"`) filters out `archived` entities and `hubspotDefined: true` system properties, then classifies differences as follows:

- **`CREATE_GROUP` (`order: 1`, `POST /crm/v3/properties/{objectType}/groups`):** Creates non-system property groups present in Sandbox that do not exist in Production.
- **`CREATE_PROPERTY` (`order: 2`, `POST /crm/v3/properties/{objectType}`):** Creates custom properties present in Sandbox that do not exist in Production, copying `name`, `label`, `type`, `fieldType`, `groupName`, `description`, and `options` (e.g., `onboarding_status`, `customer_tier`).
- **`UPDATE_PROPERTY_SAFE` (`order: 2`, `PATCH /crm/v3/properties/{objectType}/{propertyName}`):** Updates `label`, `description`, and newly appended dropdown/radio `options` when `type` and `fieldType` match and no existing option `value` keys are removed.
- **`CREATE_PIPELINE` (`order: 3`, `POST /crm/v3/pipelines/{objectType}`):** Creates pipelines (such as `Enterprise Sales Pipeline`) and their stages when missing in Production.
- **`UPDATE_PIPELINE_STAGES` (`order: 3`, `PATCH /crm/v3/pipelines/{objectType}/{pipelineId}`):** Appends new pipeline stages while preserving existing Production stages.
- **`SKIPPED_DESTRUCTIVE` (Never auto-applied):** Flags `type` or `fieldType` mismatches, removed property options or changed option `value` keys, and Production pipeline stages missing in Sandbox so a human admin can handle them safely. Production-only properties and pipelines are left untouched.

## Error handling and rate limits

| Failure or condition | Behavior |
| :--- | :--- |
| **Non-pipeline object (`contacts`, `companies`) on `GET /crm/v3/pipelines/{objectType}`** | `continueOnFail: true` prevents workflow failure and resolves to an empty pipeline list during bundling. |
| **HubSpot API burst / rate limits (`429`)** | **Split In Batches** processes `1` item at a time with a `250ms` **Rate Limit Throttle** `Wait` node between requests. |
| **Individual `POST` or `PATCH` error during live apply** | `Production - Apply Schema Change` has `continueOnFail: true` so one failed item does not abort the remaining queue; **Execution Audit & Error Logger** reports `applied_count`, `failed_count`, and `errors`. |
| **Dry-run mode (`dry_run: true`)** | Halts at **Safety Gate (Is Dry Run?)** and returns the migration plan and `markdown_report` without calling write endpoints. |

## Troubleshooting

| Symptom | Cause / fix |
| :--- | :--- |
| **No changes applied when expecting updates** | Confirm `dry_run` is explicitly `false` in the trigger payload and inspect `summary` / `skipped` in **Schema Diff Engine** to see if differences were classified as `SKIPPED_DESTRUCTIVE` or system-defined. |
| **401 / 403 error on `Get Property Groups` or `Get Properties`** | Verify the Private App token has both `.read` and `.write` schema scopes for the requested `object_types` and is assigned to the right credential (`YOUR_SANDBOX_HUBSPOT_CREDENTIAL` vs. `YOUR_PROD_HUBSPOT_CREDENTIAL`). |
| **404 / 400 when creating a custom property** | Check that the target `groupName` exists in Production or was included in `CREATE_GROUP` (`order: 1`), and verify `fieldType` is valid for the property `type`. |
| **Rate limit errors (`429`) during large migrations** | Increase **Rate Limit Throttle (250ms)** from `250` ms to `500`–`1000` ms. |

## Repository layout

```text
n8n-hubspot-sandbox-to-production-schema-promoter/
├── workflow.json                  # Importable n8n workflow (Manual + Webhook triggers, diff engine, safety gate, throttled apply)
├── README.md                      # Architecture, safety rules, setup guide, disclaimer, and license
├── DISCLAIMER.md                  # Standalone liability limitation and CRM schema risk notice
├── LICENSE                        # MIT License (Copyright (c) 2026 DH Robin Systems)
├── CHANGELOG.md                   # Release history (v1.0.0)
├── .env.example                   # Sanitized environment variable template with placeholders only
├── .gitignore                     # Ignores secrets, local test payloads, and diff exports
└── examples/
    └── sample-migration-plan.md   # Sanitized example of a v1.0.0 dry-run Markdown diff report
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-sandbox-to-production-schema-promoter`) are provided "as is", without warranty of any kind, express or implied, for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows, including unintended schema modifications, API rate-limit disruptions, or downstream integration issues.
- **CRM Schema & Production Risks:** Schema modifications in a live HubSpot Production environment carry inherent operational risks. Misconfigured credentials, swapped Sandbox/Production tokens, incorrect `object_types` filters, or malformed payloads can create unintended custom fields, alter labels or dropdown choices, or affect connected automations. Always run in `dry_run: true` mode first, inspect the migration diff plan, and back up your HubSpot portal schema before applying changes.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts (including GDPR, CCPA, and CASL), API rate limits, and the Terms of Service of HubSpot, n8n, and any other provider you connect.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md).
