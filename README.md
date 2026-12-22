# RustGIS ArcGIS Interoperability Suite

A coordinated set of ArcGIS-to-RustGIS import and conversion capabilities, delivered to users through one unified RustGIS plugin: **ArcGIS Import**.

## Product direction

**ArcGIS Import** is the single installable plugin and the only user-facing plugin tab. It groups focused conversion workflows into separate modules while sharing validation, progress, diagnostics, and reporting infrastructure.

Initial tool areas:

- **Projects & Data** — Import ArcGIS Project Package (`.ppkx`), with package-aware extraction and conversion of supported contents.
- **Layouts** — Import ArcGIS Layout resources (`.pagx`), layouts from `.aprx`, and supported `.mxd` migrations.
- **Styles & Symbols** — Import ArcGIS Style Libraries (`.stylx`) and convert supported symbols to native RustGIS styles.
- **Conversion Utilities** — Conversion reports, unsupported-content warnings, import history, and source/destination summaries.

The package importer remains a distinct workflow because a `.ppkx` can contain multiple resource types and dependencies.

## Repository purpose

This repository is the suite-wide governance and architecture home. Individual converter repositories remain preserved as development histories and source references. Consolidation should reuse and adapt their working implementations; it must not casually replace them with rewrites.

See [PROJECT_SCOPE.md](PROJECT_SCOPE.md) for the authoritative scope, requirements, milestones, compatibility policy, and change-control process.

Current engineering notes:
- [NATIVE_CAPABILITY_AUDIT.md](NATIVE_CAPABILITY_AUDIT.md) — preliminary RustGIS native capability and converter inventory.
- [UNIFIED_PLUGIN_ARCHITECTURE.md](UNIFIED_PLUGIN_ARCHITECTURE.md) — proposed one-plugin packaging and module architecture.
- [DEVELOPMENT_WORKFLOW.md](DEVELOPMENT_WORKFLOW.md) — CI-first milestone checks, parallel independent work, pending-run tracking, and acceptance gates.
- [PPKX_IMPORT_STRATEGY.md](https://github.com/kraroed/rustgis-arcgis-import/blob/main/PPKX_IMPORT_STRATEGY.md) — staged package inspection, dependency analysis, resource conversion, and project reconstruction plan.

## Current baseline

- Latest published RustGIS release: **v0.12.0** (released 2026-12-21).
- ArcGIS Import PR #5 minimum-version target remains **v0.11.0** pending its separately documented compatibility and runtime acceptance gates.
- v0.12.0 adds native ArcGIS package Add Data but drops project-document resources; it does not replace APRX project reconstruction. See `NATIVE_CAPABILITY_AUDIT.md` and `PROJECT_SCOPE.md`.
- No claim is made here that every target format or converter has passed production validation.


## Mandatory development governance

Every contributor and AI-assisted task must follow [AGENTS.md](AGENTS.md), complete [TASK_CHECKLIST.md](TASK_CHECKLIST.md), and use [DEVELOPMENT_WORKFLOW.md](DEVELOPMENT_WORKFLOW.md). [PROJECT_SCOPE.md](PROJECT_SCOPE.md) remains the authoritative scope and approval policy. A governance CI check helps detect missing controls; task records remain necessary to demonstrate compliance.
