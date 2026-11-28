# Changelog

All notable changes to `n8n-hubspot-sandbox-to-production-schema-promoter` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-28

### Added
- Initial release of `n8n-hubspot-sandbox-to-production-schema-promoter`.
- Dual Manual and Webhook trigger support with safe `dry_run: true` default.
- HubSpot CRM API v3 extraction across Property Groups, Custom Properties, and Pipelines for `contacts`, `companies`, `deals`, and `tickets`.
- JavaScript Schema Diff Engine (`schema_version: "1.0.0"`) with strict dependency ordering (`CREATE_GROUP` -> `CREATE_PROPERTY` -> `UPDATE_PROPERTY_SAFE` -> `CREATE_PIPELINE` -> `UPDATE_PIPELINE_STAGES`).
- Destructive change guardrails (`SKIPPED_DESTRUCTIVE`) blocking field type mismatches, option value deletions, and Production-only object removals.
- Throttled batch execution (`SplitInBatches` + `250ms` `Wait`) with non-blocking error logging.
- Repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-migration-plan.md`).