# HubSpot Schema Migration Plan (v1.0.0)

- **Generated At:** 2026-11-28T14:00:00.000Z
- **Execution Mode:** DRY RUN (Preview Only — No Production Changes Applied)
- **Target Objects:** contacts, companies, deals, tickets

## Summary
| Action Category | Count |
| :--- | :---: |
| CREATE_GROUP | 1 |
| CREATE_PROPERTY | 2 |
| UPDATE_PROPERTY_SAFE | 1 |
| CREATE_PIPELINE | 1 |
| UPDATE_PIPELINE_STAGES | 1 |
| SKIPPED_DESTRUCTIVE | 1 |

## Planned Non-Destructive Actions
1. **[CREATE_GROUP]** `contacts` -> `customer_lifecycle_metrics`
2. **[CREATE_PROPERTY]** `contacts` -> `onboarding_status`
3. **[CREATE_PROPERTY]** `companies` -> `customer_tier`
4. **[UPDATE_PROPERTY_SAFE]** `deals` -> `expansion_reason` (label: "Expansion Reason" -> "Primary Expansion Driver"; appended 1 option(s): `multi_region_rollout`)
5. **[CREATE_PIPELINE]** `deals` -> `Enterprise Sales Pipeline`
6. **[UPDATE_PIPELINE_STAGES]** `tickets` -> `Customer Support Pipeline` (add 1 stage(s): `Escalated to Engineering`)

## Skipped / Manual Review Required
1. **[SKIPPED_DESTRUCTIVE]** `contacts` -> `legacy_account_score`: Type mismatch: Sandbox (number/number) vs Production (string/text)