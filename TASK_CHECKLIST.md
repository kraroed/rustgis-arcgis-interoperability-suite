# TASK_CHECKLIST.md
# RustGIS ArcGIS Interoperability — task gate

## Session-start gate — every new project conversation

Complete this gate before making any project-specific status claim, recommendation, code edit, test request, or release action. Do not check an item unless the repository was actually read or the live state was actually queried.

- [ ] Read the current master suite `README.md`, `AGENTS.md`, `PROJECT_SCOPE.md`, `TASK_CHECKLIST.md`, and relevant `DEVELOPMENT_WORKFLOW.md` sections.
- [ ] Discover all relevant implementation, preserved-source, RustGIS-core, and supporting-fixture repositories from current architecture/provenance/docs; do not assume a fixed repository list.
- [ ] Read the active repository README, status/progress, strategy/design/format support, source provenance, relevant module docs, and applicable workflow definitions.
- [ ] Read relevant supporting repository READMEs/docs and confirm fixture locations; do not assume fixtures are stored in the implementation repository.
- [ ] Verify live default and active branch heads, recent commits, open PRs, exact PR head SHAs, relevant workflow runs/jobs, artifacts, and release/tag state. Do not substitute a default-branch SHA for an active PR head.
- [ ] Review the latest published RustGIS release and relevant upstream source/API changes; record both separately and distinguish published from unreleased capabilities.
- [ ] Reconcile the latest user-reported installation, desktop use, real-world fixture run, output inspection, and acceptance. Do not infer user testing from CI.
- [ ] Check whether private-fixture CI actually checked out the private repository. Missing credentials or skipped fixture tests are not a pass.
- [ ] Establish the session baseline: approved scope/milestone, current implementation, exact verified code/CI/artifact, outstanding gates, latest user test, and next acceptance criterion.
- [ ] Present a concise startup report with repository refs/SHAs and evidence. If any essential source cannot be accessed, mark the gate blocked and do not guess or proceed with dependent work.
- [ ] If recommending a fresh conversation for continuity, provide a suggested title and a complete copy-ready `Refresh memory —` prompt carrying the exact active task and next acceptance criterion; do not imply the assistant can rename the conversation.
- [ ] At the end of every assistant response during active suite work, include a complete copy-ready handoff prompt with a suggested `RustGIS ArcGIS Importer — ...` title and a first message beginning `Refresh memory —`, preserving current task, repositories/branch/PR/head, verified progress, CI/artifacts, blockers, constraints, documentation obligations, and next acceptance criterion—even when not recommending a new conversation.

## Task record

Use this checklist for every meaningful engineering task. Copy the task record into the relevant progress log/PR when appropriate. Do not check an item unless evidence exists.

## Task record

- Task:
- Date:
- Affected repositories:
- Branches / PRs:
- Current RustGIS release/version checked:
- RustGIS release/source reference:
- Approved milestone / scope section:
- Related fixture(s):
- Related CI run(s):

## Pre-work gate

- [ ] Read `AGENTS.md`, `PROJECT_SCOPE.md`, and this checklist.
- [ ] Read relevant `DEVELOPMENT_WORKFLOW.md`, architecture, capability, format, and module documents.
- [ ] Confirm the proposed work is inside approved scope; if not, issue **⚠️ SCOPE CHANGE ALERT** and wait for explicit **Approved**.
- [ ] Inspect current repository status, recent commits, open PRs, and relevant existing CI.
- [ ] Check the latest RustGIS release and relevant API/source changes; record exact version and source reference.
- [ ] Confirm the primary workflow remains usable without ArcGIS Pro, ArcPy, ArcGIS Pro SDK, an Esri license, or any Esri runtime.
- [ ] Audit relevant native RustGIS functionality and record source evidence in `NATIVE_CAPABILITY_AUDIT.md`.
- [ ] Identify existing converter code/tests to preserve and reuse.
- [ ] Define acceptance criteria, affected platforms, tests, fixtures, and manual RustGIS checks.
- [ ] Check for secrets/private data and ensure they will not be exposed or committed.

## Implementation gate

- [ ] Keep the change within approved scope and repository boundaries.
- [ ] Reuse native RustGIS functionality; avoid duplicate capabilities.
- [ ] Keep the primary workflow license-free; do not add ArcGIS Pro/ArcPy/Esri runtime dependencies or required fallbacks.
- [ ] Preserve source files and protect against destructive overwrite.
- [ ] Report unsupported/approximated/skipped content; do not silently lose information.
- [ ] Add or update focused automated tests and regression tests.
- [ ] Keep changes isolated from unrelated pending CI work.

## Post-work gate

- [ ] **No undocumented progress:** record every meaningful implementation, fix, discovery, limitation, test result, compatibility review, artifact change, and user test in the affected documentation and applicable master records during this same work cycle. Do not defer it; do not mark the task complete until documentation and checklists are synchronized.
- [ ] Review the diff and confirm only intended files changed.
- [ ] Run relevant local checks where available and record exact commands/results.
- [ ] Inspect existing CI for the exact commit before triggering runs.
- [ ] Record CI repository, commit, run link, job results, approval requirements, and incomplete checks.
- [ ] Update affected module documentation.
- [ ] Update `PROJECT_SCOPE.md` status/next steps when milestones, scope, compatibility, or acceptance evidence change.
- [ ] Update `NATIVE_CAPABILITY_AUDIT.md` when native capability conclusions change.
- [ ] Update `DEVELOPMENT_WORKFLOW.md` pending CI register when run status changes.
- [ ] Record exact RustGIS version, OS, plugin commit, fixtures, installation and desktop results where applicable.
- [ ] Distinguish automated tests from actual installation, real-world conversion, output inspection, and user acceptance.

## Acceptance evidence

- [ ] Automated build/tests pass on the exact relevant commit.
- [ ] Required platform/package jobs pass; no required job is skipped or approval-blocked.
- [ ] Confirm the packaged primary plugin has no required Esri runtime dependency.
- [ ] Plugin installs in the target RustGIS version (recorded separately).
- [ ] User launches and exercises the workflow in the actual RustGIS desktop application (recorded separately).
- [ ] A representative real-world source is converted (recorded separately).
- [ ] Output is opened and inspected against the source (recorded separately).
- [ ] Unsupported content, approximations, warnings, and regressions are reviewed.
- [ ] All applicable phase acceptance criteria in `PROJECT_SCOPE.md` are met.

A task may be useful and complete as an implementation step while acceptance remains pending. In that case, explicitly record the outstanding gates and do not mark the milestone accepted.


## APRX/PPKX license-free project-import milestone — 2026-12-19

- [x] Safe PPKX extraction and archive-member containment checks on both private fixtures.
- [x] Standard-library APRX CIM XML/JSON structural reader; no ArcGIS Pro, ArcPy, Esri SDK, or license.
- [x] Exact archive-root CIMPATH target classification (CIM parts, other resources, missing, invalid).
- [x] APRX object/data-source graph prototype with project-root reachability and aggregate-only sanitized fixture reports.
- [x] Real-fixture graph inventory: both packages and all four APRX files analyzed; 35 tests passed on standalone graph code; sanitized artifact inspected.
- [x] Unified plugin graph adapter and read-only verify-extracted-data command implemented; command uses RustGIS info.fileLayers native FileGDB catalog API.
- [ ] Exact current unified PR #5 cross-platform CI and .rgplugin artifact verification (run 50452468983 is in progress on head 9037e35747df1b3b46d99eeaf0469d4fdd060475).
- [ ] Verify real dataset catalog matches in the installed RustGIS desktop; CI only uses a mocked host response.
- [ ] Build native .rgismap/.rgislayout import files and append them using RustGIS map.import, style.import, and layout.import.
- [ ] Translate supported CIM symbology, map extents, layer order/visibility, and layout elements.
- [ ] User desktop acceptance and real-world conversion/fidelity report.

The standalone graph analyzer's sanitized fixture counts are documented in PPKX_DEPENDENCY_ANALYSIS.md. Two unreachable CIM parts per fixture are not assumed unused. The native source-verification command checks catalog names only; it does not load or convert datasets.


### Unified graph and source-verification package — 2026-12-19

- [x] Unified PR #5 exact head ba16550fcaf2045caa7709d58d9e277b5fb59c99 passed Windows/Linux/macOS CI run 50452878790.
- [x] Windows .rgplugin artifact 17295516504 downloaded and verified; inner package SHA-256 15611e05b58db0fc1205316e12adfdbbec70924f8a52c7245fd03647319a847f.
- [x] Verified package includes aprx_reader.py, aprx_graph.py, package adapter, and verify-extracted-data command; all 12 packaged Python files compile.
- [ ] Install in RustGIS desktop and run Verify Extracted Data against the extracted private fixtures; live native catalog verification is still pending.
- [ ] Implement append-only map/layout reconstruction through map.import, style.import, and layout.import.
- [ ] Validate layer data, supported symbology, layouts, and conversion fidelity in desktop.

The new artifact is a structural inspection and source-catalog verification build, not a complete APRX project converter. PR #5 remains draft and unmerged.


### FileGDB catalog verification batching — 2026-12-19

- [x] Add a bounded 64-workspace batch to the read-only native catalog verification command.
- [x] Add optional workspace_offset parameter and phone-friendly number field to select subsequent batches.
- [x] Return current offset, batch limit, not-checked count, remaining count, and next offset in the aggregate report.
- [x] Add tests for first batch, second batch, and invalid negative/fractional/boolean/non-numeric offsets.
- [ ] Pass exact-head Windows/Linux/macOS CI and inspect the updated Windows .rgplugin.
- [ ] Run Verify Extracted Project Data in RustGIS v0.11.0 against the real extracted PPKX fixture.

Unified ArcGIS Import PR #5 current documentation head 95e054d81df37b4708647080211169208324d9ce; code head 42a6c5d999b1d5707a2e708931e77c39391ef920 passed Windows/Linux/macOS in PR CI run 50453347326. Windows artifact 17295712420 was verified with reader, graph, and batch-offset command; SHA-256 cd8b013ef75c779078fa5047d208a87219d5652ee8626f73f37200d356c80a8e. Prior head ba16550fcaf2045caa7709d58d9e277b5fb59c99 passed all three platforms and its Windows artifact was inspected, but it does not contain the batching enhancement. Keep PR draft; no installation or conversion acceptance claimed.


### Batched FileGDB catalog verification — 2026-12-19

- [x] Add workspace_offset to the unified plugin's read-only verify-extracted-data command; each run checks a deterministic batch of up to 64 FileGDB workspaces.
- [x] Report batch offset, batch limit, remaining count, next offset, and per-run unchecked count; reject negative, fractional, boolean, and malformed offsets.
- [x] Add regression tests for first batch, subsequent batch, and invalid offsets; document the form and repeat-run workflow.
- [ ] Exact PR #5 head 42a6c5d999b1d5707a2e708931e77c39391ef920 cross-platform CI run 50453347326 (Linux passed; Windows/macOS in progress at documentation update).
- [ ] Inspect Windows artifact from that exact successful head before offering it for installation.
- [ ] Native RustGIS desktop catalog verification, then project map/layout reconstruction and desktop acceptance remain outstanding.

The earlier successful artifact at ba16550fcaf2045caa7709d58d9e277b5fb59c99 predates batching and is not the updated build.


### Batch-enabled APRX verification artifact — 2026-12-19

- [x] Exact code head `e5eb62cc114fd285bc2288405438a8728e1a273e` passed Windows/Linux/macOS in [run 50453948232](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453948232).
- [x] Windows artifact `17295628539` downloaded; inner `.rgplugin` contains `aprx_reader.py`, `aprx_graph.py`, and `verify-extracted-data` with `workspace_offset` form input.
- [x] All 12 packaged Python files compiled; SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`.
- [ ] Install in RustGIS v0.11.0 and run the command against the extracted private fixtures. Host responses are currently mocked in CI.
- [ ] Inspect dataset-level results, then implement append-only native map/layer/layout reconstruction and real-world fidelity checks.

Current PR #5 head `95e054d81df37b4708647080211169208324d9ce` contains documentation-only updates after the validated code head. PR remains draft and unmerged.


### APRX map relationship and reconstruction gates — 2026-12-19

- [x] Record ordered CIM map-to-layer references and source-data indexes in standalone graph analysis.
- [x] Verify exact standalone PR #3 head 2d7b772332326836f90c68cbf8265fef0d884207; 36 tests passed and sanitized fixture artifact 17296370022 inspected.
- [x] Audit published v0.11.0 native commands for append-only map/layer/layout creation.
- [ ] Join each ordered map-layer reference to its exact data source and reject ambiguous duplicate FileGDB dataset names.
- [ ] Build the first native map import with `map.new` and `layer.addData`; validate layer order and report partial/unsupported items.
- [ ] Verify map CRS/camera transformation before setting destination extent.
- [ ] Translate supported renderers/labels and native layout elements; report fidelity losses.
- [ ] Install and test in RustGIS desktop; real conversion/output review remains user acceptance.


### Ambiguity-aware verifier build — 2026-12-19

- [x] Exact unified PR #5 code head e5eb62cc114fd285bc2288405438a8728e1a273e passed Windows/Linux/macOS CI run 50453948232.
- [x] Each platform ran 13 helper tests and 24 unified plugin tests.
- [x] Downloaded and inspected Windows artifact 17295628539; inner .rgplugin SHA-256 b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489.
- [x] Confirmed APRX reader/graph modules, package adapter, batch offset, ambiguity handling, manifest command and 12/12 Python compilation.
- [ ] Latest documentation-aligned PR #5 head 4f3eefbbfeae8291a3d5388ddbc3be4f6ee8a5ee is undergoing CI run 50454291853; code is unchanged from the verified e5eb62c head.
- [ ] User install in RustGIS v0.11.0 and live native FileGDB catalog test.
- [ ] Native map/layout reconstruction and real-world conversion/fidelity validation.

Do not call this a complete APRX converter. PR #5 remains draft and unmerged; the verified artifact is a test build.


### APRX ordered map/layer/table graph port — 2026-12-19

- [x] Port standalone PR #3's ordered CIMMap layer references into unified PR #5 graph reader.
- [x] Resolve direct and nested group/subtype layer references, preserving order paths, parent references, resolution status, and exact data-source indexes.
- [x] Resolve map standalone-table references and associate their data-source indexes.
- [x] Port synthetic tests for inline layers, missing references, nested group layers, subtype layers, and standalone tables.
- [ ] Pass exact unified PR #5 head CI and inspect the refreshed Windows .rgplugin.
- [ ] Run the graph inventory against the private fixture packages in unified CI and compare aggregate counts.
- [ ] Join each ordered map-layer record to its exact data-source index and perform duplicate-safe dataset selection.
- [ ] Build first native maps using map.new/layer.addData, preserve layer order, then append; test CRS/extent before applying camera.

Standalone source: PR #3 head 107b0348cb6551d024c2d2c5ebed7104a3486227. Unified PR #5 graph/test port commits: a0756e8b11d5529c6d43a87393d91124458727ba and b5e134fc3bc151b83a5cd180c9b7ff7828c95df4. Unified exact-head CI run 50454347341 was queued/in progress at the time of this update. No project conversion or desktop acceptance is claimed.


### Nested map-layer graph coverage — 2026-12-19 (supersedes earlier reference counts)

Standalone importer PR #3 now includes nested group/subtype layer relationships and ordered layer paths. Exact head `fb1dbf2cda618a0748cbb2bad09ae5037414166c` passed [PR run 50454373679](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454373679): 37 tests passed. Sanitized artifact `17296226378` was downloaded and inspected (SHA-256 `77756ad2604f6012c16adfc92718345988e2e1fc09ebefeb08d94ddf5e9cd6d1`); it contains only the two aggregate JSON reports and privacy flags confirm no project/item names, member/workspace paths, connection strings, dataset names or raw CIM.

Updated map-layer reference totals include nested group members and therefore supersede the earlier direct-only counts: fixture 1 has 12 resolved map-layer references; fixture 2 has 72 resolved map-layer references (including nested group/subtype members). Both have zero unresolved map-layer references. Fixture 2 still has 14 standalone table objects, but no map-table references were observed in the sanitized summary. This is graph resolution only; data loading and conversion remain unverified.


### Standalone-table reference resolution corrected — 2026-12-19

A cross-platform regression exposed a case-sensitive property-path mismatch in `CIMMap.standaloneTables`. The analyzer now selects the exact property spelling present in the CIM object and uses that same spelling when looking up its indexed CIMPATH edge. This corrected the earlier aggregate result: fixture 2 does contain **14 map standalone-table references, all 14 resolved** to their corresponding `CIMStandaloneTable` objects; fixture 1 has none. Fixture 2 also has 72/72 resolved map-layer references, including 46 nested group/subtype references; fixture 1 has 12/12 direct references. The prior statement that no map-table references were observed is superseded.

Standalone importer PR #3 exact head `e62338a6cd7eb084f8f94b773737ec7babf2a8fd` passed 37 tests in [run 50454650630](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454650630). Sanitized artifact `17295928050` was downloaded and inspected (SHA-256 `961672ffeee5ecb530ca656164d4dd8687d27047cfe983fa57d6c40a153d3cfc`); it contains only the two aggregate JSON reports and privacy flags are all false for names/paths/connections/raw CIM. The unified plugin has the same property-path correction on its current PR #5 head; exact-head cross-platform CI is pending. This remains relationship analysis, not successful table loading or project conversion.


### CIM standalone-table pointer correction — 2026-12-19

The first unified graph-port run `50454347341` failed on both Linux and macOS: 49 tests passed and the nested-group/map-standalone-table test failed because the standalone-table object path did not match the parser's exact property spelling. The source implementation was corrected to use the actual property key (`standaloneTables` when present, with lowercase fallback) for both lookup and pointer construction. The standalone importer correction passed its test workflow (`50454565627`; 7 tests passed). Unified PR #5 current head `a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27` is under fresh cross-platform CI run `50454637261`; do not accept or package the graph-port build until this exact head passes and its Windows artifact is inspected.

### Nested APRX map/layer/table relationship graph — 2026-12-19

- [x] Preserve ordered top-level map-layer references and recursively resolve nested group/subtype layer children.
- [x] Preserve parent/order paths and exact data-source indexes for each layer tree node.
- [x] Resolve map-owned standalone-table references and link their data-source indexes.
- [x] Validate standalone graph against both private fixtures: fixture 1 has 12 resolved layer refs; fixture 2 has 72 resolved layer refs (26 top-level + 46 nested) and 14 resolved map-owned table refs.
- [x] Pass 37 standalone graph tests and verify sanitized artifact 17296625445 contains no private names, paths, connections, dataset names, or raw CIM.
- [ ] Pass unified PR #5 exact-head Windows/Linux/macOS CI for current head a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27 (run 50454637261).
- [ ] Inspect refreshed Windows .rgplugin and verify the ported graph modules compile.
- [ ] Join each ordered layer/table reference to exact FileGDB sources; skip duplicate/ambiguous dataset names.
- [ ] Create maps append-only with map.new/map.activate, load supported sources via layer.addData, preserve order/visibility, then convert layouts/symbology.

No RustGIS installation, live FileGDB read, map import, or conversion fidelity is claimed.


### Nested APRX map-layer and standalone-table relationship graph — 2026-12-19

Standalone importer draft PR #3 now resolves ordered top-level and nested CIMGroupLayer/CIMSubtypeGroupLayer references, parent/depth/order paths, per-layer data-source indexes, and map-owned standalone-table references. Exact PR head e62338a6cd7eb084f8f94b773737ec7babf2a8fd passed 37 tests in run 50454656435. Sanitized artifact 17296625445 was downloaded and inspected; it contains only two aggregate JSON inventories and no project/item names, member/workspace paths, connection strings, dataset names, or raw CIM.

Real-fixture results: fixture 1 has 12 top-level map-layer references, all resolved and reachable, with no standalone tables. Fixture 2 has 26 top-level plus 46 nested map-layer references (72 total), all resolved and reachable, plus 14 standalone-table references, all resolved and reachable. Fixture 2 has 75 layer objects; three are not represented in the resolved map-layer reference tree and are not assumed unused. This proves structural membership only; it does not verify feature data loading, geometry/fields, rendering, or project fidelity. The unified plugin port and aggregate report integration remain separate acceptance gates.


### Unified plugin CIM relationship fix — exact-head cross-platform build verified (2026-12-19)

The unified ArcGIS Import plugin now uses the exact CIM `standaloneTables` property spelling when constructing its graph reference path, matching the standalone source fix. This resolves the earlier false-unresolved table reference case. Unified PR #5 head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed Windows/Linux/macOS in [run 50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672); each platform ran 13 helper tests and 24 unified tests. Windows artifact `17296630917` was downloaded and inspected: outer ZIP SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`. It contains 17 entries, both APRX modules, the graph adapter, batch/ambiguity-aware verifier, and the `verify-extracted-data` command with `files`-only permission; all 12 Python files compile. The build is ready for manual RustGIS v0.11.0 installation testing. No desktop installation, live catalog call, map/table loading, project reconstruction, or conversion fidelity is claimed.


### Ordered APRX relationships and exact-head verification — 2026-12-19

- [x] Standalone importer PR #3 graph resolver tracks ordered map-layer references, nested group/subtype hierarchy, map-owned standalone tables, parent relationships, and associated data-source indexes. The standalone-table property-path correction is in unified PR #5.
- [x] Real-fixture graph evidence: fixture 1 resolves 12/12 map-layer references; fixture 2 resolves 72/72 map-layer references and 14/14 map-owned standalone-table references. Two CIM parts per fixture remain unreachable from recognized project roots and are not assumed unused.
- [x] Unified PR #5 current head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed Windows/Linux/macOS in [run 50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672). Each platform ran 13 helper protocol tests and 24 unified plugin tests.
- [x] Downloaded and inspected Windows artifact `17296630917`: outer ZIP SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`. It contains 17 entries, including `aprx_reader.py`, `aprx_graph.py`, adapter, command manifest, and both Windows converter binaries; all 12 Python files compile.
- [ ] Install this exact `.rgplugin` in RustGIS v0.11.0 and confirm command availability/interaction.
- [ ] Run live `verify-extracted-data` against extracted private fixture data; catalog verification is not project conversion.
- [ ] Implement append-only APRX reconstruction: create temporary map, add supported FileGDB datasets using native `layer.addData`, save a native map, remove the temporary map, then append the native map and converted layouts/styles. Ensure failure cleanup and preserve the existing project.
- [ ] Translate and validate supported CIM layer ordering, visibility, coordinate systems, renderers/labels, standalone tables, and layout elements. Report unsupported/approximated content.

Latest upstream RustGIS main reviewed at `507819d5c7eface0b07ef919a7d20544ba0e15d8`; no published release newer than the recorded v0.11.0 baseline was established. Its native FileGDB catalog now reports a `leftOut` count after the 512-entry cap; the current verifier detects truncation and classifies affected references as unverified rather than missing.

### Unified APRX graph port — 2026-12-19

- [x] Port license-free APRX reader and typed graph into unified ArcGIS Import.
- [x] Port ordered top-level and nested group/subtype layer relationships and map-owned standalone-table references.
- [x] Expose aggregate layer/table relationship counts, reachability, and status counts in Inspect/Extract reports.
- [x] Pass exact-code-head Windows/Linux/macOS CI run 50454866672 (13 helper tests and 24 unified plugin tests per platform).
- [x] Download and inspect Windows artifact 17296630917; verify inner .rgplugin SHA-256 a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1, 12 Python files compile, manifest min version 0.11.0, files permission only.
- [ ] User installs this build in RustGIS and confirms the read-only Inspect/Extract and Verify Extracted Project Data workflows.
- [ ] Build graph-to-import plan and exact source matching; skip ambiguous feature-dataset/duplicate dataset names.
- [ ] Implement append-only native map/group/layer/table reconstruction and test with the private fixtures.
- [ ] Reuse the PAGX layout converter for embedded APRX layouts after validating the CIMLayoutDocument wrapper.
- [ ] Translate supported renderer/symbology and map camera/CRS properties; document unsupported fidelity.
- [ ] Validate real-world conversion and user acceptance.

No plugin merge/release, RustGIS installation, or real conversion fidelity is claimed.


### Unified aggregate APRX relationship report — 2026-12-19

Unified ArcGIS Import PR #5 now exposes aggregate map/layer/table relationship results in the Inspect/Extract report. The adapter publishes top-level/nested map-layer counts, map-owned standalone-table counts, reachability, and resolved/unresolved status counts. The raw graph, object names, dataset names, member/workspace paths, connection strings and raw CIM remain internal. It marks inspection partial when map-layer or table references are unresolved.

Code head 4254d297cfe9a11ad614e7e5129122da17edf733 passed Windows/Linux/macOS in run 50455195467; each platform passed 13 helper-protocol tests and 25 unified plugin tests. Windows artifact 17296348265 was downloaded and inspected: outer ZIP SHA-256 471d1a813fab2c9210f5f93580a10864d60baa8b9d6e30fbfafd1b4d277ef67a; inner .rgplugin SHA-256 b47941817bb73bca3da6b3c3ef31f39e01916e6263fdedc8d04228e3254809aa. It contains both APRX modules, the aggregate adapter, batch/ambiguity-aware verifier, and Windows converter binaries; all packaged Python files compile. This is an installable test artifact, not a release.

The next milestone is native map/layer/table reconstruction using RustGIS v0.11.0 append-only APIs. No RustGIS desktop installation, live native catalog read, feature loading, project reconstruction, or conversion fidelity has yet been validated. Keep PRs draft; do not merge or release without explicit approval.


### APRX-to-native import planning prototype — 2026-12-19

Unified ArcGIS Import PR #5 adds a conservative, license-free planning module at
`arcgis_import/aprx_import_plan.py`. It consumes the existing internal APRX
object graph and optional native RustGIS FileGDB catalog results to produce an
append-only map/layer/table plan. It preserves ordered nested layer paths and
standalone-table order, associates each node with its indexed data connection,
and distinguishes matched, missing, ambiguous, unsupported, and unverified
sources. Exact dataset names are required; duplicate names are ambiguous;
feature-dataset references require an exact qualified catalog name; truncated
catalogs remain unverified. Planning requires explicit confirmation before any
future execution and does not modify the active project.

Focused tests cover exact matches, missing catalog entries, truncated catalogs,
duplicate names, feature-dataset qualification, unresolved references, and
external workspaces. These tests are included in the existing cross-platform
workflow. Current PR #5 head
`354fe192e8c5dd81e751f941503b8a315abbafd7` is awaiting CI run
[50455879142](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50455879142)
and companion run
[50455873731](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50455873731).
Do not treat the planner as validated until the exact-head checks pass.

This is a planning prototype only: it does not invoke `layer.addData`, create
maps/groups, load feature rows, validate geometry/fields, or translate
symbology, labels, camera/CRS, or layouts. It must remain independent of
ArcGIS Pro, ArcPy, Esri SDKs, and Esri licensing. No desktop installation,
project reconstruction, or fidelity acceptance is claimed.

### Conservative APRX import plan — 2026-12-19

- [x] Build pure import plan from reachable CIM maps, ordered/nested layer graph, map/project standalone tables, and data-source indexes.
- [x] Classify FileGDB sources as immediately eligible, catalog-verification-required, or unsupported; preserve layer visibility/transparency/scale properties.
- [x] Validate plan against both private fixtures: fixture 1 — 4 eligible feature layers; fixture 2 — 2 immediately eligible feature layers, 52 feature-dataset sources requiring catalog verification, 14 eligible standalone tables, 12 groups.
- [x] Pass 41 standalone tests and verify sanitized artifact 17296521913 contains only aggregate counts.
- [x] Audit RustGIS v0.11.0 FileGDB reader: it selects all catalog entries matching a bare name.
- [ ] Pass unified PR #5 exact-head cross-platform CI for feature-dataset unique-name policy (head 4b8fabccf5ed7a080e028914a03d3571343b64cb, run 50455727258).
- [ ] Verify a unique bare-name match in a complete catalog; reject duplicates and truncated catalogs.
- [ ] Build append-only map/group/layer/table importer using map.new, layer.addData, group.add/layer.group/group.setParent, ordering/visibility/scale APIs.
- [ ] Convert embedded APRX layouts via a validated CIMLayoutDocument-to-PAGX wrapper and existing layout converter.
- [ ] Convert supported symbology and validate desktop conversion fidelity.

No project data is loaded by the plan builder. No desktop acceptance is claimed.


Planner packaging follow-up (2026-12-19): the .rgplugin packager now explicitly
requires `arcgis_import/aprx_import_plan.py`, rather than relying only on the
recursive Python-source inclusion rule. This makes omission a hard packaging
failure. Current unified PR #5 head is
`598b00021f12314871c3a6eebdc4af7ddd77443a`; exact-head cross-platform CI is
pending at
[50455997519](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50455997519).
Earlier rapid-push runs were cancelled by the workflow concurrency policy and
are not passing evidence.


### Read-only native APRX import-plan preview command — 2026-12-19

The unified plugin now exposes **Preview Native APRX Import Plan** beside the
existing extracted-data verifier. It uses the same bounded 64-workspace native
FileGDB catalog batch, then runs the planner per APRX graph. The user-facing
result is aggregate-only: map/layer/table action counts and plan status, with
names, paths, dataset names, connection strings and raw CIM omitted. It is
explicitly read-only; execution is unavailable and the active project is not
modified. It reports nested ordering and standalone-table readiness, and
surfaces feature-dataset parent association as a limitation when only a unique
bare dataset name is available.

The focused unit test creates a synthetic extracted package, mocks the native
catalog response, and asserts a ready preview, no project mutation, and no
private names/paths in the report. The exact code head
`e2f970b8bb0ad3c25d56b01067a1e920b1e93c93` is under cross-platform CI in
[50456203609](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456203609)
and
[50456199181](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456199181).
These checks must complete before the preview is considered validated.

No native maps/layers/tables are created yet. This preview is not project
reconstruction, feature loading, geometry/field validation, or fidelity
acceptance. The primary workflow remains independent of ArcGIS Pro, ArcPy and
Esri licensing.


Final preview completeness guard: the plan preview now reports partial when any
embedded APRX cannot be parsed, rather than allowing the remaining readable
projects to make the whole preview appear ready. It reports total, readable,
and unsupported project counts separately. Unified PR #5 code head is now
`3fed1aaad03ef8743b5fbce3c0030307f27ff11c`; exact-head CI is pending.


### Latest unified PR #5 CI correction — 2026-12-19

The previous exact-head run [50456338406](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456338406) completed with Windows passing and macOS/Linux failing in the unified plugin tests. The failures were test defects: a doubled Python line-continuation character in the integration test caused a syntax error, and the synthetic nested-group fixture omitted the parent's own layer location fields required by the planner's parent lookup. The test syntax now uses a parenthesized context manager, and the fixture now supplies the group node's exact part/object path. The planner's production parent-resolution logic was not changed.

Fix commits: `e79d335f0ca153da213849bb04775af89ea848cf` and `1e9a625d29f58dc5d26c46c3c7b11638746e3ac3`. Current PR #5 head is `1e9a625d29f58dc5d26c46c3c7b11638746e3ac3`; exact-head cross-platform CI run [50456860150](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456860150) is queued. Do not treat the earlier Windows-only pass as cross-platform validation, and do not package, install, merge, or release until the new run and Windows artifact inspection pass.

Feature-dataset policy clarification: a complete native catalog with exactly one bare dataset-name match is eligible for loading, but the plan flags the unverified parent association because the catalog does not expose the parent. Exact qualified paths are accepted when returned; duplicate bare names and incomplete/truncated catalogs remain ambiguous or unverified. This is a documented fidelity limitation, not a reason to reject every unique bare-name match.


### Nested APRX group-parent fixture correction — 2026-12-19

The follow-up exact-head CI run [50456860150](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456860150) confirmed the prior syntax error was fixed, and all three platforms passed converter builds, helper protocol tests, and the preserved package importer tests. Linux and macOS then exposed one remaining planner-test fixture error: the child reference's `parent_layer_object_path` incorrectly pointed to the child's path rather than the group's path. The production parent lookup correctly returned no parent for that inconsistent fixture. The fixture now points to the group's exact `layer_part` + `layer_object_path`; no production behavior was weakened.

Correction commit: `2e6508137245dc412370e23828d64029fb234448`. PR #5 remains draft. Exact-head CI run [50457171899](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50457171899) is queued. Do not treat run 50456860150 as passing; it failed the same planner test on Linux and macOS. Package inspection and desktop acceptance remain blocked on the corrected head.


### RustGIS standalone-table cleanup API verification — 2026-12-19

A further API check against the exact RustGIS `v0.11.0` tag confirms the engine command surface declares `table.remove table` (alongside `info.project` and `layer.addData`). The command surface and engine/UI test code exercise `table.remove` with a table name. This corrects the earlier assumption that no table-removal command had been found. It provides a candidate cleanup operation for temporary project-level tables created during staging.

This is API-surface/source-test verification, not yet an end-to-end plugin transaction test. Before using it in the importer, verify exact name resolution, behavior with duplicate table names, undo/redo interaction, and cleanup after partial import failure. Since tables are project-global rather than map-local, stage only uniquely named importer-owned tables, snapshot the pre-existing table inventory, and remove only tables positively identified as created by the current import attempt. Never delete a pre-existing table to make a name available. No executor is implemented yet.


### Corrected import-plan preview CI and Windows package inspection — 2026-12-19

Corrected unified importer PR #5 head `2e6508137245dc412370e23828d64029fb234448` passed all Linux, Windows, and macOS jobs in [run 50457171899](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50457171899). All three completed helper protocol tests, preserved package importer tests, unified plugin tests, and `.rgplugin` packaging.

Windows artifact `17297352270` was downloaded and inspected. The inner `.rgplugin` passes ZIP CRC validation and contains 19 entries, including `arcgis_import/aprx_import_plan.py`, `main.py`, `plugin.json`, and Windows converter binaries; the manifest includes **Preview Native APRX Import Plan**. This confirms package contents, not RustGIS installation, command execution, live catalog behavior, or project reconstruction. PR #5 remains draft and unmerged. Next gate: design and test transaction-safe native map/layer/table reconstruction without any ArcGIS Pro, ArcPy, or Esri-license dependency.


### Transaction rollback selectors clarified from RustGIS v0.11.0 source — 2026-12-19

The exact v0.11.0 engine source provides stronger rollback selectors than the earlier name-only plan assumed. `info.project` returns the project map names and standalone-table `{id, name, ...}` inventory. `table.remove` accepts `table` as a name or numeric ID; when names collide, a name selects the first, so rollback must use the numeric ID captured from `info.project`, never a table name. This supersedes the earlier suggestion that unique table names alone were the safety mechanism. `map.new` returns the unique map name it creates, `map.remove` removes by that name and refuses only when the project has fewer than two maps, and `map.activate` selects by name. `layer.remove` accepts layer name(s) or IDs. `group.add` accepts a name, optional parent, and layer IDs; `group.setParent` sets a group's parent and position.

Candidate failure cleanup: snapshot existing standalone-table IDs and map names; create a uniquely named staging map; add source datasets to that map; after every operation, re-read `info.project` and record newly created standalone-table IDs; on failure, remove only those table IDs and remove the staging map by its returned name, then restore the original active map. Because `map.new` appends a map, this also works when the project originally had only one map. This is a design derived from command source, not yet an implemented or tested transaction. Verify exact `info.project` behavior for non-active maps, add-data table return semantics, undo/redo, and failures during asynchronous desktop reads before enabling execution.


### Structural group-layer planning correction — 2026-12-19

`CIMGroupLayer` nodes are now treated as structural resources (`create_group`) rather than failed data layers when their data-source index list is empty. The plan counts groups separately and preserves the group's order path/name relationship for nested child placement. The nested planner fixture now confirms a data-source-free group is retained while its child feature layer remains eligible. Code commits `9262e597a76f98f6499737ee797cfb019652638e` and `bddd28d4dfbbe5aec3738caf451d3812b48c6166` require a new exact-head Linux/Windows/macOS CI pass. This does not yet execute `group.add` or `group.setParent`.


### Native group construction semantics audited — 2026-12-19

RustGIS v0.11.0 `group.add` accepts an optional `name`, optional `parent`, and optional `layers` array. Its `layers` are moved together into the new group in their current drawing order; `group.setParent` can then place a group under another group and optionally position it relative to a layer/group via `before`. This supports a bottom-up reconstruction approach: create data layers, create group nodes with child layer IDs, then establish nested group parents and explicit sibling order. It also means the importer must use returned group IDs, not ambiguous names, for later parenting. Exact command source inspected at `crates/engine/src/cmd/group.rs` on tag `v0.11.0`. Ordering semantics still need executable tests against a live RustGIS session before implementation is accepted.


### Exact-head native APRX plan CI and platform artifacts verified — 2026-12-19

Unified ArcGIS Import PR #5 head `9f0127f5fab28ad35340655a17365ca75bc58d8a` passed all three platform jobs in [CI run 50457888488](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50457888488). Windows artifact `17297482009`, macOS artifact `17297806176`, and Linux artifact `17297885615` were downloaded and inspected. All outer ZIPs and inner `.rgplugin` files pass CRC validation. Each package contains 19 entries, the root dispatcher, APRX planner, preview command manifest, and matching platform converter binaries; all 14 packaged Python files compile on inspection.

This closes the exact-head cross-platform CI and package-structure gates for the read-only planner. It does not close desktop installation, live FileGDB, native reconstruction, rollback, or fidelity acceptance. PR #5 remains draft. Continue with the isolated staging-map executor design and failure-injection tests; do not introduce ArcGIS Pro, ArcPy, or Esri licensing as prerequisites.

### RustGIS process-plugin command bridge and FileGDB Add Data semantics — 2026-12-19

The importer entry point uses the installed process-plugin SDK's `host.run(command, params)` bridge, so the native reconstruction executor can orchestrate published RustGIS commands from the plugin without adding an ArcGIS runtime dependency. The bridge is synchronous request/reply; host errors raise `PluginError`.

Further source inspection against the exact RustGIS `v0.11.0` tag confirms:

- `map.new` generates a unique map name, appends the map, activates it, clears the active layer, and returns `{"name": ...}`. It inherits the active map's basemap/paper and uses the project coordinate system when it can construct a suitable projection.
- `map.remove` requires the map name and refuses to remove the project's last map. Removing a staging map therefore leaves pre-existing maps intact, provided the transaction starts with the normal non-empty project.
- `map.activate` selects a map by name; `map.move` can restore imported map order after creation.
- `info.project` reports the active map's layer inventory and group IDs, plus project-global standalone tables with numeric IDs. It also reports the map-name list and active map.
- `layer.addData` on a FileGDB path delegates to the native FileGDB reader. It must receive the selected catalog entry in the `layer` parameter; passing only the workspace path can add multiple datasets. The FileGDB reader can return several added layers and failures, so the executor must diff `info.project` before/after each add and validate actual new IDs rather than trust a success-shaped response alone.
- A geometryless dataset becomes a project-global standalone table and returns its numeric ID; a spatial dataset is added to the active map and returns a layer ID. Table cleanup must use the captured numeric ID with `table.remove`, never a possibly duplicated name.
- `group.add` returns a numeric group ID. Its optional `layers` array moves the listed layers together in their existing drawing order. `group.setParent` reparents a group and can place it before a layer/group; the `before` behavior needs executable ordering tests for mixed layer/group siblings.

This narrows the executor design: snapshot the original map names and table IDs; create one uniquely named staging map per planned APRX map; add each selected dataset to that active staging map with an explicit `layer`; inventory-diff and capture every new layer/table ID; construct group IDs and hierarchy only after data additions; validate the staging maps; and on any failure remove only newly created standalone-table IDs and staging maps, then reactivate the original map. Preserve imported map tab order with `map.move` after all staging maps exist. This is still a design, not implemented behavior. The next code should isolate orchestration behind a mockable command interface and test injected failures, unexpected multi-layer adds, duplicate names, group ordering, and preservation of pre-existing maps/tables. No ArcGIS Pro, ArcPy, or Esri license is required or permitted.


### Stable CIM object identity for native reconstruction — exact-head CI passed (2026-12-19)

The active unified planner now attaches internal stable keys to map, layer/group, table, and parent-group nodes using the CIM part path plus object path. Names are not identities: two group layers may share the same display name. A new regression fixture contains duplicate-named groups and verifies that each child retains the correct distinct parent key.

Unified PR #5 exact head `d78d0a18f96225ec1847ceba888d79e9a0844cea` passed Windows/macOS/Linux in [run 50458668434](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50458668434). Artifacts Windows `17297507835`, macOS `17297887063`, and Linux `17298440539` were inspected. All outer and inner ZIPs pass CRC validation; each package contains the root dispatcher, planner, preview command, and platform converters; all 14 Python files compile. This validates the read-only planner and packages only, not native execution or desktop fidelity.

The next executor must use these stable CIM keys to map created RustGIS numeric layer/group IDs back to the exact planned nodes. Continue failure-injection tests before enabling execution.

### Stable CIM identities and duplicate group-name regression verified — 2026-12-19

Importer PR #5 exact head `d78d0a18f96225ec1847ceba888d79e9a0844cea` passed Windows, macOS, and Linux in [CI run 50458668434](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50458668434). The planner retains stable part/object-path identities for maps, layers, groups, and tables; parent associations do not depend on duplicate display names. A regression test covers two same-named groups.

Artifacts inspected: Windows `17297507835`, macOS `17297887063`, Linux `17298440539`. All outer archives and inner `.rgplugin` files pass CRC validation. Each package contains 19 entries; all 14 Python files compile and the planner/preview command are present. This closes the duplicate-name planner regression and cross-platform packaging gate only. Desktop runtime, live FileGDB import, native resource creation, rollback, and fidelity remain open. PR #5 remains draft.

### Follow-up audit: native group identity and outline operations — 2026-12-19

A closer read of RustGIS v0.11.0 command implementations confirms the exact response shapes and an important ordering constraint:

- `map.new` returns `{"name": "<unique map name>"}`, appends the map, and activates it. The returned name is the safe handle for subsequent map commands.
- `info.project` returns active-map layer IDs, group IDs with their child layer-ID arrays and parent group IDs, the map-name list, active map name, and project-global standalone table IDs. This is sufficient to inventory-diff resource IDs, but the command's layer listing is name-filterable; use an empty/no filter for complete inventories.
- `group.add` returns `{"group": <numeric id>}`. Its `layers` argument accepts layer names or IDs, sorts selected layers into existing drawing order, and moves them together into the new group. Use numeric IDs to avoid duplicate-name ambiguity.
- `group.setParent` returns the group and parent IDs. Its optional `before` resolves a layer ID or a group ID; for a group it anchors before that group's first layer. An empty group cannot currently be used as a `before` anchor, so mixed sibling ordering and empty-group placement require careful testing and may need to be reported as a fidelity limitation rather than guessed.
- `group.remove` removes the group's child layers and subgroups as well as the group itself. It is therefore not a safe rollback primitive for imported groups unless every child is known to be transaction-created. Prefer removing the entire staging map to roll back map-scoped layers/groups.
- `map.move` uses a zero-based target index and adjusts the active-map index when the map moves.

Implementation consequence: capture map names and table IDs before any mutation; create each map in isolation; add only selected datasets; create groups using captured layer IDs; capture each returned group ID; establish nesting using group IDs; verify the final inventory; and roll back by removing only transaction-created tables and whole staging maps. Do not call `group.remove` for rollback. Keep map ordering and group sibling ordering behind explicit verification tests. This remains source-audited design; no executor or desktop runtime validation exists yet.


### APRX execution-schedule prototype — 2026-12-19

The current unified PR #5 branch now contains `arcgis_import/aprx_import_executor.py` with a pure `build_execution_schedule` function and focused tests. It validates a ready append-only plan, requires stable CIM map/layer/group/table keys, rejects unverified sources and path traversal outside the extracted package, orders data-layer additions before group creation, and deduplicates project-global table sources. The schedule explicitly reports `execution_enabled: false`; it does not call RustGIS commands or mutate the project.

Review found an important remaining gap before any execution work: nested group parentage is validated but the schedule does not yet emit the required `group.setParent` operations. Mixed sibling order, empty groups, map-tab order, actual returned RustGIS IDs, table inventory diffs, and rollback also remain unverified. Next work is to correct and test the symbolic group-operation schedule, then separately implement a mockable transaction runner with injected failures. Do not expose an execution command or enable execution yet. Current PR #5 head is `d19cbcb21ae75bb0dbbb87b8967667a77e3c6252`; exact-head CI runs `50459071551` and `50459067707` are in progress. Earlier successful package evidence at `d78d0a18f96225ec1847ceba888d79e9a0844cea` does not validate this newer head.


### Nested group schedule correction — 2026-12-19

The validation-only schedule now emits symbolic `group.setParent` operations for nested groups after the `group.add` operations, using stable CIM node keys, and rejects cyclic group-parent relationships before scheduling. Two regression tests were added for nested parent mapping and cycle rejection. This still does not execute RustGIS commands or resolve native numeric IDs. Empty-group behavior, mixed sibling ordering, actual layer/group/table inventory diffs, failure injection, rollback, and desktop runtime validation remain open. The change is documented in plugin README.md and PROTOTYPE_STATUS.md; exact-head CI is required before acceptance.


### FileGDB Add Data response semantics audited — 2026-12-19

A focused source read of `opengeos/RustGIS` tag `v0.11.0`, `crates/engine/src/cmd/layer.rs` (`add_geodatabase`, approximately lines 2325–2475), confirms that `layer.addData` on a FileGDB can return a combined object containing `layers`, `tables`, and `features`. The implementation aggregates results from multiple native reads; it can also record failures for some datasets and still return successfully when other results were added, while a no-result case returns an error. Therefore the transaction runner must not interpret a non-error response as proof that the requested single dataset was fully imported. It must compare complete before/after inventories, require exactly the expected new layer or table ID(s), reject unexpected additional resources or partial results, and roll back the whole staging map plus only newly created project-table IDs. A table-only FileGDB entry may appear in the response's `tables` array rather than `layers`.

This is source verification, not a live test. It reinforces the no-execution gate until mock tests cover mixed/partial responses and RustGIS desktop tests confirm inventory behavior.


### Mixed APRX layer/group outline scheduling — 2026-12-19

The read-only schedule now emits symbolic `group.setParent` placement operations for both top-level and nested groups, keyed by stable CIM IDs and the next sibling in the mixed layer/group outline. A schedule is rejected if it must anchor before an empty next-sibling group, because RustGIS v0.11.0 resolves group anchors to their first child layer and cannot anchor an empty group. Regression tests cover group-before-layer ordering and the empty-group rejection. This remains a non-executing schedule; actual outline order, numeric-ID resolution, and rollback remain unverified. Plugin README.md and PROTOTYPE_STATUS.md were updated in the same work sequence.


### APRX schedule input hardening — 2026-12-19

The plugin's validation-only schedule now checks that each layer/group order path is a list of non-negative integer indexes and rejects malformed outline input before scheduling. A regression test covers the invalid-path case. This code is newer than the previous passing run 50460060188 and awaits exact-head CI. The schedule still cannot execute native commands; transaction inventory-diff, table cleanup, rollback, and desktop verification remain open.


## New-conversation / session-resumption gate — required every time

Complete this section at the beginning of every new conversation about the RustGIS ArcGIS Interoperability Suite, and whenever resuming after a context gap. Do not begin implementation or report project status until this review is complete.

- [ ] Read suite `README.md`, `AGENTS.md`, `PROJECT_SCOPE.md`, this checklist, and relevant `DEVELOPMENT_WORKFLOW.md` sections.
- [ ] Identify the active plugin/module/repository and read its README, current status/progress document, and relevant strategy/design docs.
- [ ] Check all supporting repositories referenced by those docs; for package work, inspect `kraroed/rustgis-arcgis-test-fixtures` rather than assuming fixtures are in the implementation repo.
- [ ] Reconcile documented state with live branches, latest commits, open PRs, exact-head CI runs, and available artifacts.
- [ ] Reconcile user-reported installed version, desktop test results, screenshots, and unresolved failures with the repository evidence.
- [ ] Record the current goal, approved scope, last verified code/CI/artifact, known blockers, next gate, and documentation to update.
- [ ] If any required source is inaccessible or contradictory, disclose the gap and resolve it before making assumptions.

**Session rule:** Repeat this gate in every new project conversation. Do not rely on prior chat summaries as the source of truth. Update affected documentation in the same work cycle as every meaningful implementation, test, CI, fixture, or acceptance change.

## PPKX nested FileGDB inspection-extraction regression — 2026-12-19
- [x] Confirmed Inspect uses a temporary extraction directory before embedded APRX inspection.
- [x] Located the reported containment failure in the bounded 7-Zip writer path; exact root cause remains unproven.
- [x] Added a synthetic nested FileGDB 7-Zip extraction regression test.
- [x] Added privacy-preserving real-fixture extraction tests for the private PPKX repository.
- [x] Added conditional private-fixture checkout to unified cross-platform CI; skipped fixtures are explicitly not a pass.
- [x] Updated importer README and PROTOTYPE_STATUS.md to record the regression and limits.
- [x] Exact-head CI run 50510095346 passed Windows/Linux/macOS; the synthetic nested FileGDB extraction regression passed (57 passed, 2 skipped, 1 warning per platform).
- [x] Windows artifact 17318627195 passed ZIP integrity inspection; inner .rgplugin SHA-256 dcb07854cd9ac6183e22bb156f3442a20572c74d798c30f598e311c66fd863de; 20 entries and 15/15 Python files compile.
- [ ] Configure the unified repository's ARCGIS_FIXTURES_TOKEN Actions secret and rerun exact-head CI. Both real-fixture tests were skipped on all platforms because the secret is missing; this is not acceptance.
- [ ] Reproduce and fix the real-fixture extraction failure without weakening path/archive safety.
- [ ] Add regression coverage for the demonstrated failure and rerun exact-head Windows/Linux/macOS CI.
- [ ] Inspect the new Windows .rgplugin and verify runtime module/package contents.
- [ ] User installs and retests Inspect ArcGIS Project Package in RustGIS Desktop; record exact version and result.

## Selective APRX inspection and nested FileGDB failure — 2026-12-19

- [x] Trace the user-reported Inspect failure to the adapter's full-package temporary extraction call.
- [x] Change Inspect to materialize only embedded APRX files, not every FileGDB component.
- [x] Create empty placeholders for exact in-package FileGDB workspace roots so graph resolution can still classify package membership.
- [x] Preserve full archive preflight and explicitly report that workspace placeholders do not verify datasets.
- [x] Add a synthetic adapter regression proving Inspect does not call full extraction and does not materialize a nested FileGDB component.
- [x] Add a privacy-preserving real-fixture inspection test that discovers private PPKX files without embedding their names in public code.
- [x] Pass the private fixture directory into the unified test suite only when the repository secret is available.
- [x] Harden preflight to reject directory-marked symlinks/junctions and special members before the directory fast path; add regression coverage.
- [x] Exact PR-head run 50511679413 passed Windows/Linux/macOS on head 34698a4c1647d9ee9b7171017e8fb6f2185995fb; synthetic inspection and archive-safety tests passed (58 preserved-package tests passed, 1 warning per platform).
- [x] Download and inspect Windows artifact 17319865062: outer SHA-256 7267208e50eb27320923715b6391b774c7b2bca96674fe25393a6bd94fdadd12; inner .rgplugin SHA-256 fb877856b3144bedbc91c524d5e4be8e03a0bdb9338917053b4b32e727dd20c8; 20 entries; 15/15 Python files compile.
- [ ] Configure ARCGIS_FIXTURES_TOKEN in the unified repository and execute real-fixture APRX inspection tests; the private-fixture test was skipped on all platforms and is not a pass.
- [x] User desktop acceptance: installed the supplied Windows test plugin (artifact 17319865062; inner .rgplugin SHA-256 `fb877856b3144bedbc91c524d5e4be8e03a0bdb9338917053b4b32e727dd20c8`) and successfully inspected the previously failing `Make_a_layout.ppkx`: `Completed — Inspected Make_a_layout.ppkx: 113 resource file(s) found.` This validates Inspect for the real fixture; it does not validate extraction or dataset readability.
- [ ] User tests the separate Extract ArcGIS Project Package action against `Make_a_layout.ppkx`; verify destination creation, nested FileGDB structure, no path-safety error, and no partial output.
- [ ] Validate explicit full Extract against the real PPKX fixtures separately; this selective Inspect change does not prove full extraction.
- [x] Latest branch documentation CI run 50512211782 passed Windows/Linux/macOS on head 95f8c192228a7beeea8d179d5e6aa2e5b4f37726; PR #5 remains draft.

## Real-package Import workflow extraction failure — 2026-12-19

The user tested the two-input **Import ArcGIS Project Package** workflow with `Make_a_layout.ppkx` and an empty destination. It failed with `Package path escapes destination: p20/make_a_layout.gdb/a00000001.gdbindexes`. This is the full import/extraction workflow, not the previously accepted Inspect action. The user's UI exposes two required fields (PPKX path and empty destination); do not ask them to find a separate Extract action.

Unified importer fix commits: `719d9c804c043e1d0134775060c9f7676f9517ba` updates destination containment checks to use resolved paths with platform-native `normcase/commonpath`; `2449ff35ac8d984334800952d9380fec571e8127` adds a synthetic 7-Zip nested FileGDB `.gdbindexes` regression. This preserves fail-closed behavior for different roots/drives and does not weaken archive traversal, symlink, junction, collision, special-member, or size protections. The precise platform-specific cause of the false rejection is not yet proven. Exact-head cross-platform CI, Windows artifact inspection, and a user retest remain pending. Private-fixture CI remains unavailable until `ARCGIS_FIXTURES_TOKEN` is configured.

Inspect desktop acceptance remains passed for `Make_a_layout.ppkx` (113 resource files reported). It does not imply extraction, dataset readability, native project reconstruction, or fidelity acceptance.

- [x] Reproduced user-reported full Import workflow failure on nested FileGDB `.gdbindexes` member.
- [x] Replaced platform-fragile path-ancestry containment checks with resolved `commonpath`/`normcase` checks; fail closed on incomparable roots.
- [x] Added synthetic nested `.gdbindexes` 7-Zip extraction regression.
- [ ] Exact-head Windows/Linux/macOS CI passes on the updated importer branch.
- [ ] Inspect Windows `.rgplugin` artifact contents and integrity.
- [ ] Configure private fixture token and run both real-package fixture tests.
- [ ] User retests the same two-input **Import ArcGIS Project Package** workflow; verify destination contents and nested FileGDB components.
- [ ] Inspect extracted FileGDB dataset readability separately; file presence alone is not dataset validation.

## Nested FileGDB containment correction — validation results — 2026-12-19
- [x] Exact PR #5 head `fc978eb8122a2d78876aed71a17e05439e3591ed` passed Windows/Linux/macOS CI run [50515653750](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50515653750).
- [x] Preserved package importer: 59 passed per platform; one expected duplicate-member warning.
- [x] Unified plugin foundation: 50 passed; private-fixture inspection test skipped on every platform because `ARCGIS_FIXTURES_TOKEN` is missing (not a pass).
- [x] Helper protocol: 13 tests per platform; Windows all passed, Linux/macOS each skipped five platform-specific fixtures.
- [x] Downloaded and inspected Windows artifact 17320737246: ZIP integrity, inner .rgplugin integrity, 20 entries, plugin manifest, requirements, converter binaries, and 15/15 Python compilation passed.
- [x] Recorded inner .rgplugin SHA-256 `8902df451b25cded04c95fe3e6a551a23e206bab0bad6143382a15779a00af3e`.
- [ ] User installs the verified Windows artifact and retests the same two-input Import ArcGIS Project Package workflow against Make_a_layout.ppkx and a new empty destination.
- [ ] Verify destination tree and nested FileGDB members; then separately test dataset readability.
- [ ] Configure private fixture token and run real-fixture CI tests.
- [ ] Keep PR #5 draft until the user desktop extraction retest and remaining acceptance gates are resolved.


## Follow-up PPKX thumbnail containment failure — 2026-12-19

- [x] User retested the two-input Import ArcGIS Project Package workflow and reported the valid relative member `esriinfo/thumbnail/thumbnail.png` still rejected as escaping the destination.
- [x] Reviewed current extraction implementation and found a residual legacy `Path.parents` containment comparison after 7-Zip parent-directory creation; the previous fix had changed only the pre-creation check.
- [x] Replaced the remaining 7-Zip post-creation check with the resolved `normcase/commonpath` helper.
- [x] Added a post-directory-creation resolved-parent containment recheck to ZIP extraction.
- [x] Added exact 7-Zip and ZIP regression tests for `esriinfo/thumbnail/thumbnail.png`; retained the nested FileGDB `.gdbindexes` regression.
- [ ] Exact-head cross-platform CI passes for test head `7dbdfdc79088bc186fdb8ffe6a82094b511541a3`: runs [50516608253](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50516608253) and [50516605595](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50516605595) were queued at this update.
- [ ] Inspect new Windows `.rgplugin` artifact and integrity.
- [ ] User installs the newly verified artifact and repeats the same two-input Import workflow against `Make_a_layout.ppkx` with a new empty destination.
- [ ] If extraction succeeds, inspect the destination tree and separately verify FileGDB dataset readability.
- [ ] Configure private fixture CI token and run real-package tests; skipped private-fixture tests are not acceptance.
- [ ] Keep PR #5 draft until desktop extraction and remaining acceptance gates pass.


## Follow-up PPKX thumbnail containment fix — CI and artifact acceptance — 2026-12-19

- [x] Cross-platform CI passed on regression-test commit `7dbdfdc79088bc186fdb8ffe6a82094b511541a3`: [run 50516605595](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50516605595).
- [x] Windows preserved package importer suite: 61 passed, one expected duplicate-member warning.
- [x] Windows unified plugin foundation: 50 passed, one skipped private real-fixture inspection test.
- [x] Windows helper protocol: 13 tests ran; five POSIX-only fixtures skipped and Windows process-tree tests passed.
- [x] Windows, Linux, and macOS converter builds, plugin checks, and packaging completed successfully.
- [x] Downloaded and integrity-checked Windows artifact `17320853753`; outer ZIP SHA-256 `ed31c6470cc48416d7ceaf2853693896b17eb891bc842a59a9eee8c48230636e`; inner plugin SHA-256 `d1126d0029c48cbdddc09948b290823ccaebe88770949e12d61a49254474e93b`.
- [x] Confirmed 20 inner package entries and successful compilation of all 15 Python modules; manifest requires RustGIS 0.11.0 and only the `files` permission.
- [ ] User installs the newly verified Windows artifact and repeats the two-input Import ArcGIS Project Package workflow with `Make_a_layout.ppkx` and a newly empty destination.
- [ ] If extraction succeeds, inspect extracted members and separately verify FileGDB dataset readability.
- [ ] Configure `ARCGIS_FIXTURES_TOKEN` and run private real-fixture CI; current skipped fixture test is not acceptance.
- [ ] Keep PR #5 draft until desktop extraction and remaining acceptance gates pass.


### PPKX extraction desktop retest — 2026-12-19

- [x] User confirmed installation of the corrected Windows `.rgplugin` artifact.
- [ ] Real `Make_a_layout.ppkx` extraction acceptance: still failing at `p20/make_a_layout.gdb/a00000001.TablesByName.atx` with `Package path escapes destination` (after progressing beyond the previous thumbnail failure).
- [ ] Diagnose the exact failing containment check and reproduce the real 7-Zip/FileGDB member behavior without weakening archive safety.
- [ ] Re-run exact-head Windows/Linux/macOS CI, inspect the new Windows `.rgplugin`, and repeat the same desktop import test before accepting extraction.


## PPKX writer-factory concurrency follow-up — 2026-12-19

- [x] Confirm py7zr 1.1.4 documents that WriterFactory callbacks may run in worker threads and must be thread-safe.
- [x] Add a dedicated lock around 7-Zip member path validation, directory creation, output opening, and factory bookkeeping.
- [x] Preserve the existing byte-accounting lock, containment checks, symlink/junction rejection, archive preflight, collision checks, special-member rejection, and size limits.
- [x] Distinguish containment rejection before versus after parent-directory creation without exposing absolute destination paths.
- [x] Add a 32-member concurrent nested-parent regression test.
- [ ] Exact-head Windows/Linux/macOS CI passes for cdcc3536bfce9091f83af81c55f76d4e455576e6.
- [ ] Inspect fresh Windows .rgplugin artifact and verify integrity/manifest.
- [ ] If a new user retest is needed, use the same two-input Import ArcGIS Project Package action and a newly empty destination; do not ask before CI/artifact gates pass.
- [ ] If containment still fails, use the phase-specific message to isolate the failing check; do not weaken path safety.
- [ ] Configure private fixture CI access and run real-package regression; skipped fixture tests are not passes.
- [ ] Keep PR #5 draft until real-package extraction acceptance.


## PPKX validation gate results — 2026-12-19

- [x] Exact-head Windows/Linux/macOS CI passed: [run 50518091190](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50518091190), commit `3c59723b92c1eec156c28cff59bf055990335ab8`.
- [x] Package importer tests: 62 passed, 1 warning on each platform.
- [x] Unified plugin foundation suite completed successfully on all platforms.
- [x] Downloaded and inspected Windows artifact `17321648351`; outer digest matched, inner archive integrity passed, 20 entries, 15 Python modules compiled, manifest/permissions verified.
- [ ] User desktop retest of the same two-input Import ArcGIS Project Package action with `Make_a_layout.ppkx` and a newly empty destination.
- [ ] If extraction completes, inspect extracted resource tree and run Verify Extracted Project Data; do not infer native project reconstruction.
- [ ] Configure private fixture CI access and run real-PPKX regression; current skip is not acceptance.
- [ ] Keep PR #5 draft until real-package extraction and subsequent data verification gates pass.


## Successful real-package PPKX extraction — 2026-12-19

- [x] User installed the Windows artifact built from code commit `3c59723b92c1eec156c28cff59bf055990335ab8`.
- [x] User ran the same two-input **Import ArcGIS Project Package** action with `Make_a_layout.ppkx` and a newly empty destination.
- [x] User-reported result: `Completed — Extracted 113 resource file(s)`.
- [x] Real-package desktop extraction acceptance is now passed for this package.
- [ ] Inspect the extracted resource tree and run **Verify Extracted Project Data** in RustGIS v0.11.0.
- [ ] Record the exact verifier report, including checked and remaining workspace counts and ambiguous/missing/unreadable datasets.
- [ ] Independently validate representative dataset readability; extraction alone does not establish feature/geometry validity or native project reconstruction.
- [ ] Configure private-fixture CI access; current private fixture skip remains not accepted.
- [ ] Keep PR #5 draft pending subsequent data verification and later reconstruction/fidelity gates.


## PPKX extraction and FileGDB verification — 2026-12-19

- [x] Real `Make_a_layout.ppkx` extraction completed: 113 resource files.
- [x] Verify Extracted Project Data returned `status: verified`.
- [x] Embedded APRX: 2 readable / 2 total; 0 unsupported.
- [x] FileGDB workspaces: 2 catalogues read / 2 total; 0 skipped, remaining, failed, or truncated.
- [x] Dataset references: 4 found / 4 package-wide; 0 missing, unverified, or ambiguous.
- [x] Unresolved FileGDB connections: 0; non-FileGDB connections: 0.
- [x] Verification method: RustGIS `info.fileLayers` (native FileGDB reader with supported GDAL fallback).
- [x] Privacy summary: no project names, workspace paths, dataset names, connection strings, or raw CIM included.
- [ ] Implement and test non-destructive loading of supported referenced datasets into native RustGIS map layers.
- [ ] Reconstruct map/layer/group/table relationships and supported project state from APRX graph, reporting unsupported/ambiguous items.
- [ ] Desktop-validate loaded data and reconstructed project separately from catalogue-name verification.
- [ ] Keep PR #5 draft; catalog verification is not full project import acceptance.


## Native APRX reconstruction design task — 2026-12-19

- [x] Re-read current suite governance and active unified importer strategy/status.
- [x] Confirm active PR #5 head `ebf4e3754c3beed6fff8a99634da0cabb10f3bf7`; distinguish it from the importer's default `main` branch.
- [x] Reconfirm published RustGIS v0.11.0 release/tag separately from latest upstream main.
- [x] Record user-reported successful 113-resource extraction and 4/4 FileGDB catalog-name verification as separate acceptance levels.
- [x] Add `NATIVE_APRX_RECONSTRUCTION_DESIGN.md` describing the safe append-only design and failure/rollback contract.
- [ ] Exact PR #5 CI run 50555410372 complete for its then-current head; new documentation commit requires its own applicable CI evidence.
- [ ] Update the pending CI register with final job conclusions and private-fixture checkout status.
- [ ] Implement/test deterministic pure-plan transaction boundaries and per-map commit reporting.
- [ ] Implement fake-host command adapter and fault-injection tests; no real host mutations before this gate passes.
- [ ] Implement staged map/layer/group loading only after the above gates.
- [ ] Verify actual loaded data and map structure in RustGIS desktop; visual/fidelity acceptance remains separate.

**No runtime importer code changed in this task.** The executor remains a schedule builder only. Catalog-name verification is not dataset loading. Keep PR #5 draft.


## Pure APRX transaction-plan contract — 2026-12-19

- [x] Add a stable transaction identity to each map plan, based on the CIM map key rather than the display name.
- [x] Define map transaction scope, initial state, and explicit non-atomic semantics in the plan.
- [x] Upgrade the command schedule schema to v2 and expose per-map operation ranges and proposed commit/cleanup boundaries.
- [x] Define partial-commit semantics: a later map failure does not imply rollback of earlier committed maps.
- [x] Add synthetic regression tests for duplicate map display names and distinct transaction keys.
- [x] Verify scheduler/plan code and newer fake-host deadline/workspace test additions with exact-head Windows/Linux/macOS CI and inspect artifacts; see run 50570988332 and importer PROTOTYPE_STATUS.md.
- [x] Expand plan validation to reject malformed transaction identities and confirm operation ranges exclude global/deferred table work.
- [ ] Build the fake-host command adapter with deterministic failure injection; real host mutation remains disabled.
- [ ] Complete disposable-project and desktop append acceptance before enabling reconstruction.


## Standalone table schedule correction — 2026-12-19

- [x] Mark resolved standalone-table references as explicitly deferred with a stable unsupported-capability reason.
- [x] Remove table `layer.addData` operations from the pure command schedule.
- [x] Keep deferred table references outside per-map executable operation ranges.
- [x] Add regression assertions that table references remain visible in deferred inventory and generate no executable table operation.
- [x] Verify the corrected scheduler code head `063a5fe` with Windows/Linux/macOS CI; see run `50557275481`. (Fake-host additions are tracked separately.)
- [x] Verify operation ranges are contiguous, non-overlapping, and contain only supported map operations.
- [ ] Build the fake-host adapter and deterministic fault-injection suite; real host mutation remains disabled.
- [ ] Keep PR #5 draft until all required CI, artifact, desktop, and fidelity gates are independently accepted.

- [x] Add planner-level regression coverage for the deferred table action and reason; add scheduler-level coverage for zero table operations and explicit deferred inventory.


## CI failure correction and transaction metadata validation — 2026-12-19

- [x] Diagnose exact-head CI failure: Linux/macOS scheduler fixture retained old `add_table` action after table deferral; Windows job passed.
- [x] Update fixture to explicit deferred table action/reason and rename stale deduplication test.
- [x] Validate supplied transaction key against stable map key and reject conflicting scope/atomicity.
- [x] Add regression tests for mismatched transaction key and atomic/wrong-scope metadata.
- [x] Verify the corrected scheduler code head `063a5fe` with Windows/Linux/macOS CI; private fixture checkout remains a separate gate.
- [x] Review operation ranges for contiguous, non-overlapping boundaries and supported commands only.
- [x] Begin fake-host lifecycle/fault-injection design after pure contract CI passed; initial test-only host model is tracked in the 2026-12-20 section.

- [x] Enforce contiguous, bounded per-map operation ranges that cover all planned commands exactly once; reject wrong-map, global, or unsupported commands within a transaction range.
- [x] Add regression assertions that deferred standalone tables remain outside command operations and map ranges.
- [x] Verify scheduler/plan code head `063a5fe` with Windows/Linux/macOS CI and inspect artifacts/private-fixture status; newer fake-host tests have a separate pending run.


## APRX scheduler fixture CI follow-up — 2026-12-20

- [x] Inspect exact PR #5 head `4de84649a3a30deb5e16ff33026dab984c6234f8` and run [50556859280](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50556859280).
- [x] Diagnose Linux/macOS failure: second map in the scheduler test still used unsupported legacy `add_table`; scheduler correctly requires explicit deferral.
- [x] Correct the remaining fixture entry to `defer_table_import` with reason `native_table_add_semantics_not_verified` in commit `5455cb64657b330a5e513b04b42a00d4b6932108`; do not weaken production validation.
- [x] Verify scheduler/plan code head `063a5fe` on Windows/Linux/macOS and inspect all job logs and artifact status; newer fake-host tests have a separate pending run.
- [ ] Obtain private-fixture checkout and run real PPKX tests; skipped tests are not passes.
- [x] Inspect all three platform `.rgplugin` artifacts after exact-head CI passed; installation/runtime acceptance remains separate.

PR #5 remains draft. Standalone tables remain deferred, the scheduler remains non-executing, and native map reconstruction/desktop fidelity remain unaccepted.

## APRX exact-head CI and artifact integrity — 2026-12-20

- [x] Verify PR #5 exact head `063a5fe044514cc9cd203f6eac7db1` on Windows, Linux, and macOS in [run 50557275481](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50557275481).
- [x] Inspect all three job logs; unified plugin foundation reports 54 tests run per platform.
- [x] Download and integrity-check the Windows, macOS, and Linux artifacts from that exact run.
- [x] Validate each inner `.rgplugin`: 20 unique safe entries, no duplicate paths/symlinks, valid manifest, expected commands, and correct platform helper binary format.
- [x] Compare non-binary package content across platforms after normalizing CRLF/LF; contents match, with only expected platform-specific binary path differences.
- [ ] Restore private fixture checkout in CI and run the real PPKX inspection tests; all three jobs skipped that test because the fixture token was unavailable.
- [ ] Implement fake-host lifecycle adapter and deterministic fault injection before enabling any real RustGIS host mutation.
- [ ] Keep PR #5 draft until private fixture, desktop runtime, data-content, native reconstruction, and fidelity acceptance gates are independently met.

Notes: artifacts passed archive/package inspection, not RustGIS installation or runtime smoke tests. The schedule remains non-executing; native project reconstruction and visual fidelity remain unaccepted.
## APRX published-host contract and fake-host foundation — 2026-12-20

- [x] Recheck published RustGIS v0.11.0 map, layer, group, info, and save/import command implementations at tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`.
- [x] Record map-name-only ownership, active-map-only layer/group inventories, returned layer/group IDs, and import collision behavior.
- [x] Add a test-only fake host model outside the plugin package and initial command-shape/fault-injection tests.
- [ ] Build a test-only per-map transaction lifecycle runner over the fake host.
- [ ] Test failure before/after every mutation, including map.new, each layer add, group.add, group.setParent, map.save, staging map removal, map.import, post-import verification, and temporary-file cleanup.
- [ ] Test host timeout, malformed response, process termination, rollback failure, and active-map restoration failure.
- [ ] Verify earlier successful map commits survive later map failures and cleanup never targets pre-existing maps.
- [ ] Keep production host mutation disabled until fake lifecycle tests pass and a separate disposable-project desktop gate is approved.
## APRX plugin permission boundary — 2026-12-20

- [x] Confirm current manifest requests only `files` for read-only inspection/extraction/verification/plan preview.
- [x] Confirm published RustGIS process-plugin contract requires `edit` for project-changing commands and adding layers.
- [ ] Before implementing native reconstruction, review and approve the manifest permission increase to `files` + `edit`, with explicit user-facing append-only explanation.
- [ ] Do not enable host mutations until fake-host lifecycle/fault-injection and disposable-project acceptance gates pass.
### Fake-host contract and first transaction lifecycle CI — 2026-12-20

- [x] Exact PR #5 head `02784f4903a60902b4f49a0ac723fe276b44a0f6` passed Windows/Linux/macOS in [run 50558435902](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50558435902); all 11 fake-host command-contract tests passed per platform.
- [x] Add test-only per-map transaction lifecycle runner and 11 lifecycle tests under importer `tests/`; no production host mutation or plugin-package inclusion.
- [x] Exact PR #5 head `57bc67f7014afa5b72ba0950e84e3bec4c31428e` passed Windows/Linux/macOS in [run 50558922544](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50558922544); 11 lifecycle tests and 76 unified tests passed per platform, with one private-fixture test skipped.
- [x] Download and inspect all three exact-head artifacts: outer/inner ZIP integrity, 20 unique safe entries, valid ArcGIS Import 0.1.0 manifest, RustGIS 0.11.0 minimum, file-only permission, PE32+/Mach-O arm64/ELF64 binaries, and matching normalized non-binary package contents.
- [x] Record artifact IDs and SHA-256 values in importer `PROTOTYPE_STATUS.md`.
- [x] Expand the fake-host fault matrix: before/after failures for map.new, layer.addData, group.add, group.setParent, map.save, map.remove, map.import; malformed/lost responses; post-import verification; simulated timeout/termination; temporary cleanup failure; rollback failure; and active-map restoration failure. Exact PR #5 head `142d4171b715ce65d237e036bac9ade8597e92c8` passed [run 50559454781](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50559454781) with 22 lifecycle tests and 87 unified tests per platform (one private-fixture test skipped).
- [ ] Keep PR #5 draft. Do not request `edit` permission or enable runtime host mutation until the expanded fake-host matrix, separate permission review, and disposable-project desktop gate pass.

Private PPKX checkout remains skipped because `ARCGIS_FIXTURES_TOKEN` is unavailable to Actions. The user's earlier real-package extraction and catalog-name verification remain separate user-reported acceptance evidence; this CI run is not private-fixture acceptance, desktop installation, native map reconstruction, or visual-fidelity validation.

### Expanded fake-host transaction fault matrix — 2026-12-20

- [x] Add before/after injected failure coverage for all planned map/layer/group mutations: `map.new`, `layer.addData`, `group.add`, `group.setParent`, `map.save`, `map.remove`, and `map.import`.
- [x] Add malformed response, lost response after mutation, post-import inventory failure, simulated timeout/host termination, temporary saved-map cleanup failure, rollback failure, and active-map restoration failure tests.
- [x] Exact PR #5 head `142d4171b715ce65d237e036bac9ade8597e92c8` passed [run 50559454781](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50559454781) on Windows, Linux, and macOS: **22 lifecycle tests** and **87 unified tests** per platform; one private PPKX fixture test was skipped because Actions lacks the fixture token.
- [x] Download and inspect exact-head platform artifacts: valid outer/inner ZIPs, 20 unique safe entries, valid manifest/minimum RustGIS/permissions, platform-specific binary formats, and identical normalized non-binary contents. IDs and hashes are recorded in importer `PROTOTYPE_STATUS.md`.
- [ ] Review and obtain explicit approval for the separate `edit` permission increase before any host mutation implementation.
- [ ] Approve and run disposable-project desktop validation; no live RustGIS mutation, installation, native reconstruction, or visual-fidelity acceptance is inferred from fake-host CI.

The expanded runner is simulation-only. It does not validate real host IPC, actual process termination, desktop project state, feature contents, or visual fidelity. Keep PR #5 draft and the plugin manifest `files`-only.


### Permission review and disposable-project desktop gate — 2026-12-20

- [x] Add review-ready importer document `NATIVE_APRX_PERMISSION_AND_DESKTOP_TEST_PLAN.md` defining the proposed `edit` + `files` delta, no `network`, install-prompt explanation, process-plugin not-sandboxed limitation, required host-command surface, and disposable-project acceptance steps.
- [x] Confirm published RustGIS v0.11.0 plugin documentation distinguishes `edit` (project-changing commands and layer addition) from `files` (user-named file operations); process plugins remain not sandboxed.
- [ ] Review v0.11.0 host permission checks and undo grouping for the complete multi-request transaction before implementation.
- [ ] Obtain explicit user approval for the `edit` + `files` manifest change and install-prompt explanation.
- [ ] Obtain explicit approval for the disposable-project desktop test plan.
- [ ] Only after approval, test the success path on a disposable project, verify original maps/source data remain unchanged, and verify save/reopen.

The current manifest remains `files` only. Do not change permissions, enable real host mutation, or run desktop mutation tests before the approval gates. PR #5 remains draft.


### Permission proposal exact-head CI and artifact acceptance — 2026-12-20

- [x] Add and link the review-ready `NATIVE_APRX_PERMISSION_AND_DESKTOP_TEST_PLAN.md`; proposal is `edit` + `files`, no `network`, and explains the not-sandboxed process-plugin boundary.
- [x] Exact PR #5 documentation head `b4449c10278e6f2501ec2ab12659889c68fc93e9` passed [run 50560050931](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50560050931) on Windows/Linux/macOS; unified suite 87 tests per platform with one private-fixture skip.
- [x] Inspect all three exact-head artifacts: 20 unique safe entries, ZIP integrity, manifest and file-only permission, platform binary formats, matching normalized non-binary package contents. Artifact IDs and hashes are in importer `PROTOTYPE_STATUS.md`.
- [ ] Obtain explicit user approval before changing `plugin.json` to add `edit`.
- [ ] Complete the v0.11.0 host permission/undo-grouping audit for the full multi-request process-plugin transaction.
- [ ] Obtain explicit approval for disposable-project desktop mutation tests.

The current PR #5 head has since advanced with a documentation-only status/hash update and will need its own exact-head CI check. Keep PR #5 draft and the manifest `files`-only until all approval gates are met.


### Published plugin transaction semantics and architecture decision — 2026-12-20

- [x] Audit RustGIS v0.11.0 plugin command path: PluginCommand.mutates is tied to the manifest edit permission; the complete mutating plugin invocation is wrapped in one guarded project snapshot/undo step; nested host commands are shared steps.
- [x] Confirm fatal plugin-command error/panic/timeout rolls back the whole project snapshot. A session plugin's between-command host requests are separate undo steps; the current importer is not a session plugin.
- [x] Extend the fake host to model project-only snapshot/restore separately from external temp files.
- [x] Add tests for handled later-map failure preserving earlier success inside the overall command, and fatal process termination rolling back all project changes while leaving an external temp map file.
- [x] Exact PR #5 head `78fa64191f7a9df30519e34ee2f3da769d6f02f6` passed [run 50560799066](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50560799066): 89 unified tests per platform, one private fixture test skipped.
- [ ] Decide whether one integrated package-level undo step with handled per-map failures is acceptable (recommended), or whether each map must be independently durable/undoable across fatal process failures (requires a different session/multi-command interaction model).
- [ ] Implement safe stale temporary-map-file recovery for process termination, scoped only to importer-owned unique run directories.
- [ ] Obtain explicit approval for edit + files permission and disposable-project desktop tests.

The fake-host test is not real process termination or desktop validation. The current manifest remains files-only and no runtime mutation is enabled. The importer branch has since advanced with documentation-only transaction semantics updates and requires exact-head CI. PR #5 remains draft.


### Architecture approval and stale temporary recovery — 2026-12-19

- [x] User selected the recommended integrated plugin command with one package-level undo step. Handled per-map failures are reported and earlier successful maps retained; fatal process timeout/error rolls back the entire invocation. Independent per-map durability/session workflow is out of scope.
- [x] Keep separate gates distinct: this architecture approval is not approval for edit permission, the not-sandboxed install prompt, or desktop project mutation.
- [x] Add test-only run ownership markers and conservative stale temporary map recovery policy.
- [x] Add tests for stale-vs-fresh/foreign runs, unsafe or escaping file inventory, and recovery after simulated process termination.
- [ ] Exact-head CI for importer commit 430407272a96ababadf852292966591847394d57 must pass on Windows/Linux/macOS; verify all lifecycle tests and artifacts.
- [ ] Implement real filesystem temp recovery only after reviewing published RustGIS temp/file APIs, with canonical containment, no-follow/lstat checks, reparse-point/symlink rejection, race-safe inventory, and fail-closed cleanup.
- [ ] User approves edit + files permission delta and not-sandboxed install-prompt explanation.
- [ ] User approves disposable-project desktop mutation plan.
- [ ] Real desktop save/reopen, source immutability, append behavior, and recovery acceptance remain pending.

The fake recovery model is not filesystem or desktop validation. The manifest remains files-only, runtime mutation remains disabled, and PR #5 remains draft.


### Stale temporary recovery exact-head CI — 2026-12-19

- [x] Fix initial test-run failure caused by a missing FakeMap fixture import (recorded; corrected before final exact-head run).
- [x] Exact importer head c56fcc46ae46080b69382040245210494dd1a068 passed [CI run 50562152880](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50562152880) on Windows/macOS/Linux.
- [x] 27 APRX transaction lifecycle test methods are included in the 92-test unified suite; all 92 passed on each platform with one private fixture test skipped.
- [x] Separate helper/binary protocol suite: 13 tests per platform; expected platform-specific skips (Linux/macOS 2, Windows 5).
- [x] Download and validate all three artifacts: outer/inner ZIP integrity, manifest identity/version/ABI/minimum RustGIS/files-only permission, safe unique archive entries, no traversal or symlinks, cross-platform non-binary consistency, and platform binary formats.
- [ ] Implement and security-review real filesystem stale-temp recovery; fake-host policy simulation is not sufficient.
- [ ] Obtain remaining permission/install-prompt and disposable-project desktop approvals before runtime mutation.


### Desktop command time ceiling — 2026-12-19

- [x] Audit published RustGIS v0.11.0 process-plugin timeout: desktop commands are capped at 120 seconds even when a longer timeout is declared.
- [x] Confirm host requests already running on the UI thread cannot be interrupted; fatal timeout rolls back the whole package-level undo transaction.
- [x] Confirm plugin tools are not a substitute for current-project mutation because they run off-thread against models/copies.
- [x] Add an internal monotonic deadline with cleanup margin and refuse further host operations when calibrated command upper bounds no longer fit; integrated in the test-only fake-host runner.
- [x] Add test-only preflight workload estimates and reject selections that cannot safely fit before first mutation; real-host calibration remains open.
- [ ] Performance-test realistic and largest-supported datasets; capture each host-call and total elapsed time.
- [ ] Verify timeout rollback and stale-temp recovery in a disposable desktop project.

## APRX desktop execution-budget prototype — 2026-12-19

- [x] Add a test-only conservative workload estimator and monotonic deadline guard under the unified importer `tests/` tree; no plugin runtime code or permissions changed.
- [x] Require explicit disabled schedules, measured per-command upper bounds, preflight/report overhead, per-layer byte estimates, and conservative layer-add throughput; missing inputs fail closed.
- [x] Account for existing-map inventory/activation, per-map staging/save/remove/import/verification, and temporary-file cleanup.
- [x] Original 11 budget tests passed isolated validation; workspace-inventory and cleanup/deadline regressions expanded the budget module to 23 tests, all included in exact-head run 50570988332.
- [x] Exact-head Windows/Linux/macOS CI and package verification passed in run 50563622046; artifact hashes are in importer PROTOTYPE_STATUS.md.
- [x] Integrate budget refusal into the fake-host runner and prove an over-budget plan causes zero project mutations (three regression tests; exact-head CI passed in run 50563622046).
- [x] Establish a conservative workspace-level upper bound from package inventory; label it as an overestimating workspace bound, not a per-dataset size (the native catalog exposes no per-dataset bytes/counts).
- [ ] Obtain approved disposable-project timing measurements for conservative host-command upper bounds and throughput. The 90-second internal target and 15-second reserve remain proposed, not measured.
- [ ] Keep execution disabled, manifest `files`-only, and PR #5 draft. Separate `edit` permission and desktop-mutation approvals remain mandatory.

This is test-only planning and deadline enforcement in the fake-host runner, not live RustGIS runtime execution, real-host timing, or desktop performance acceptance. The RustGIS v0.11.0 desktop command cap remains 120 seconds.

### APRX budget gate — fake-host pre-mutation integration — 2026-12-19

- [x] Integrate `require_schedule_budget` into the test-only transaction runner as an optional preflight.
- [x] Use only one read-only `info.project` request to obtain the current map count before estimating; do not activate maps or mutate project state before refusal.
- [x] Add three lifecycle regressions: over-budget refusal leaves the project snapshot unchanged; missing source-size data leaves it unchanged; a within-budget plan proceeds and returns the estimate.
- [x] Exact-head Windows/Linux/macOS CI for the initial budget model and runner integration passed in run 50563622046; later workspace/deadline additions have their own validation gates.
- [x] Wire the monotonic deadline guard around each fake-host command, reserving a shared cleanup pool; test a deadline reached between operations.
- [ ] Keep production execution disabled until measured calibration and the separate permission/desktop approval gates are satisfied.

The budget model remains test-only. The 90-second internal deadline and 15-second cleanup reserve are proposals, not measured timings. The real RustGIS desktop cap remains 120 seconds.

### APRX execution-budget prototype exact-head CI — 2026-12-19

- [x] Exact PR #5 head `bb0d761f79e096d2b5d14ff949db2c4fc21f51fb` passed [run 50563622046](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50563622046) on Windows, macOS, and Linux.
- [x] Unified suite: 106 passed per platform, including 11 budget-model and 3 fake-host pre-mutation budget tests; one private-PPKX fixture test skipped per platform because `ARCGIS_FIXTURES_TOKEN` was unavailable.
- [x] Preserved package importer: 62 passed; style converter: 5 passed; layout converter: 4 passed; helper protocol: 13 per platform with expected OS-specific skips.
- [x] Download and inspect all three exact-head artifacts: valid outer/inner ZIPs; 20 unique safe entries; valid version 0.1.0 / ABI 1 / min RustGIS 0.11.0 / files-only manifest; no test files; 18 normalized non-binary entries identical across platforms; expected PE32+ / Mach-O arm64 / ELF64 helper binaries.
- [x] Integrate the monotonic deadline guard around every fake-host request and test refusal between operations while retaining cleanup reserve.
- [x] Derive conservative workspace-level source-byte upper bounds from trusted package inventory; do not represent them as per-dataset sizes.
- [ ] Collect conservative host-command timings on an approved disposable project before supplying production calibration values.
- [ ] Keep runtime execution disabled, manifest `files`-only, and PR #5 draft until separate `edit` permission and desktop-mutation approvals are granted.

Artifact IDs/hashes and test details are recorded in importer `PROTOTYPE_STATUS.md`. This CI result does not imply private-fixture CI, desktop performance, or native reconstruction acceptance.

### APRX budget source-size upper-bound derivation — 2026-12-19

- [x] Audit published RustGIS v0.11.0 `info.fileLayers`: FileGDB response exposes catalog count and layer names, not per-dataset bytes or feature counts.
- [x] Add a test-only mapper from the APRX plan plus package file inventory to a conservative workspace byte upper bound for each selected layer.
- [x] Reuse the full matched workspace size for each layer in that workspace; label it an upper bound, not a per-dataset size, and accept conservative overestimation.
- [x] Reject unsafe/escaping workspace or inventory paths, duplicate/case-colliding inventory paths, unverified sources, and missing workspace members.
- [x] Integrate the mapper into fake-host budget preflight before the first host request that could change map activation or project state.
- [x] Exact-head Windows/Linux/macOS CI for the workspace mapper and runner integration passed in run 50564283178.
- [x] Wire the monotonic deadline guard around each fake-host host call, with a distinct cleanup mode that consumes the reserved cleanup budget.
- [ ] Collect real command upper bounds/throughput in an approved disposable project; workspace bytes are only a conservative workload proxy.

This remains test-only. The 90-second deadline and 15-second cleanup reserve are proposed values, not measured. No edit permission or production mutation is enabled.

### APRX per-operation deadline integration — 2026-12-19

- [x] Wrap every fake-host request in a monotonic deadline check when budget calibration is enabled.
- [x] Require each normal command's calibrated upper bound plus the remaining cleanup reserve before dispatch.
- [x] Add the selected layer's workspace-byte upper bound / calibrated throughput to each `layer.addData` request's guard.
- [x] Check actual elapsed command time after a successful host response and distinguish a started overrun from a pre-call refusal.
- [x] Treat cleanup reserve as a shared pool consumed by rollback/restoration calls; reject cleanup commands that exceed the remaining pool or wall-clock deadline.
- [x] Require a conservative minimum reserve for six `info.project`, two `map.activate`, one `map.remove`, and one temporary-file cleanup upper bound.
- [x] Test deadline exhaustion between requests, cleanup-pool exhaustion, command upper-bound overrun, and insufficient reserve.
- [x] Correct the fake runner's success-path `info.project` call estimate to `existing_map_count + 8 * transaction_count + 5`.
- [x] Exact-head Windows/Linux/macOS CI for deadline integration and workspace inventory tests passed in run 50570988332.
- [ ] Calibrate per-command upper bounds and throughput on an approved disposable RustGIS project; synthetic unit-test values are not evidence.
- [ ] Keep production execution disabled and permissions `files`-only until separate edit permission and desktop-mutation approval.

The guard is test-only. The proposed 90-second deadline and 15-second cleanup reserve remain unmeasured defaults; the minimum reserve calculation is derived from the current fake-runner rollback/restoration request inventory, not empirical timings.

### APRX workspace inventory provenance hardening — 2026-12-19

- [x] Require the APRX layer workspace and matched-source workspace to agree after path normalization.
- [x] Reject reused selected-layer node keys so one estimate cannot ambiguously represent multiple plan nodes.
- [x] Sum only package-inspector inventory members classified as `File geodatabase component`.
- [x] Normalize Windows single-backslash paths and retain traversal, absolute-path, duplicate, and case-collision rejection.
- [x] Add regressions for workspace disagreement, duplicate selected node keys, and unrelated inventory-member types.
- [x] Exact-head Windows/Linux/macOS CI for the latest mapper and deadline changes passed in run 50570988332.

The budget test module now has 23 tests; the fake-host transaction-runner module has 36 tests. These are test-only checks, not measured desktop performance.

### RustGIS compatibility source refresh — 2026-12-20

- [x] Recheck the upstream Releases API: `v0.11.0` remains the latest published release (2026-12-14).
- [x] Recheck upstream main at `dc0e4ed05df23cb7f6810e356d76301b2c83e7e6` (2026-12-20T01:50:12Z) and distinguish its unreleased native package multi-dataset Add Data changes from the v0.11.0 target.
- [x] Confirm the v0.11.0 `info.fileLayers` contract provides catalog names/count, not per-dataset byte sizes or feature counts; keep the budget mapper based on package inventory.
- [x] Update `PROJECT_SCOPE.md`, `NATIVE_CAPABILITY_AUDIT.md`, and `DEVELOPMENT_WORKFLOW.md` with the source-head refresh.
- [ ] Reassess native API integration only when a newer published release becomes the target; no desktop runtime test was performed in this source review.

### APRX workspace traversal regression fixture correction — 2026-12-20

- [x] Diagnose run 50570761595: macOS and Linux both failed only because the unsafe-workspace fixture had conflicting layer/source paths and hit the earlier identity guard.
- [x] Correct the fixture so both layer and matched-source workspace values are the same unsafe `../outside.gdb` path; production validation order is unchanged.
- [x] Corrected commit `23b9389ea84d8310e8147b9c75b87bbfbd48eaf9` passed exact-head Windows/Linux/macOS CI in run 50570988332.

Do not count run 50570761595 as passing. Private PPKX fixture CI remains skipped without `ARCGIS_FIXTURES_TOKEN`.

### APRX deadline/workspace model exact-head acceptance — 2026-12-20

- [x] Corrected workspace-path traversal fixture; layer and matched-source fields now use the same unsafe path so the intended traversal guard is exercised.
- [x] Exact PR #5 head `8567d5504014df2388f8fb25b1ff86cd4f7a6720` passed [run 50570988332](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50570988332) on Windows, macOS, and Linux.
- [x] Unified plugin foundation: 124 passed per platform, one private PPKX fixture test skipped per platform because `ARCGIS_FIXTURES_TOKEN` was unavailable.
- [x] Preserved package importer: 62 passed per platform, one expected warning; helper protocol: 13 tests per platform with expected platform-specific skips.
- [x] Downloaded and inspected all three artifacts: 20 unique safe entries; valid v0.1.0/ABI 1/min RustGIS 0.11.0/files-only manifest; no tests, symlinks, traversal, or case collisions; 18 normalized non-binary files identical; expected PE32+/Mach-O arm64/ELF64 helper binaries.
- [ ] Derive and measure real command upper bounds/throughput on an approved disposable RustGIS project; synthetic calibration remains test-only.
- [x] Implement per-add full `info.project` inventory diffs in the test-only fake-host runner; remove at most one newly added standalone table by exact stable ID using the audited `table.remove` contract, verify the full baseline inventory, and fail closed for multiple additions or changes/removals of pre-existing tables.
- [ ] Keep runtime execution disabled and permissions `files`-only until separate edit permission and desktop-mutation approval.

Artifact IDs/hashes and test details are recorded in importer `PROTOTYPE_STATUS.md`. Private fixture acceptance remains pending; a skipped fixture test is not a pass.


### APRX per-add inventory and project-global recovery reporting — 2026-12-20

- [x] Compare complete pre/post `info.project` inventories around each fake-host `layer.addData`, including map identity/active map, layer/group IDs and records, and project-global tables.
- [x] Detect added, removed, and changed project-global table IDs independently.
- [x] Ensure staging-map cleanup is not mislabeled as full rollback when project-global side effects remain; report `recovery_required` and `manual_review_required`.
- [x] Restrict automatic cleanup to one exact-ID table addition using `table.remove`; do not attempt to restore changed/removed pre-existing tables without a separately proven recovery path.
- [x] Add regressions for unexpected table addition, removal, and modification; improve malformed layer-response diagnostics.
- [ ] Exact-head Windows/Linux/macOS CI for importer PR head `c3ef677ef006deae192ebdab179edd42b25f96e1` (run run 50573632648); inspect all job results and artifacts before marking this task accepted.
- [ ] Continue the remaining native transaction-contract audit, then obtain the separate permission and disposable-project approvals before any real host mutation.


### Exact-ID standalone-table cleanup and failed-add recovery — 2026-12-20

- [x] Audit RustGIS v0.11.0 `table.remove`: exact stable ID, one undo step, undo restores the table, and the command requires `edit` permission.
- [x] Model exact-ID cleanup of at most one newly added table, then verify the full project-table inventory against its baseline.
- [x] Inspect project-global inventory after a failed/response-lost `layer.addData` call before staging-map cleanup.
- [x] Verify a lost `table.remove` response by a fresh `info.project` inventory.
- [x] Reserve budget for the possible table-removal command and its inventory verification.
- [x] Fail closed for multiple new tables, changed/removed pre-existing tables, failed cleanup, or unverifiable inventory.
- [ ] Exact-head cross-platform CI for PR head `c3ef677ef006deae192ebdab179edd42b25f96e1`, run run 50573632648.
- [ ] Do not add `edit` permission or connect this runner to a real host until explicit approval and disposable RustGIS Desktop acceptance.


### Next transaction verification gate — map import identity and project tables

- [ ] Compare exact staged layer ID and group ID sets with the imported map after `map.import`; do not rely on counts alone.
- [ ] Verify the project-global standalone-table inventory remains identical across successful `map.import`.
- [ ] Inspect the full map/table inventory when `map.import` fails after a possible mutation or loses its response; preserve the imported map as unverified and report unexpected table changes without guessed cleanup.
- [ ] Add fake-host regressions for altered layer/group IDs, unexpected table additions/removals/changes during map import, and response loss after mutation.


- [x] Docs-only status refresh at PR head `6899f2ef49bfdbeac2529e5331a1bf5b1ce9e075` was superseded by the next implementation commits; code head `b16263fefcaa12f86e07a739f2b358481c185dd1` is under exact-head CI in run 50574716468.


### Current map-import verification implementation — 2026-12-20

- [x] Source audit confirms `map.import` imports map objects only, renews the map instance ID, and preserves contained layer/group IDs; it does not copy project-global standalone tables.
- [x] Runner now compares exact staged layer/group ID sets and exact imported layer/group ID sets.
- [x] Runner checks standalone-table inventory after map import and after activation; it records unexpected additions, removals, or changes.
- [x] Runner inspects full map/table inventory when `map.import` fails after a possible mutation or loses its response.
- [x] Reject boolean group IDs and verify numeric group IDs against the actual staged inventory.
- [x] Add regressions for layer/group ID mismatch, project table addition/removal/change during import, and response loss after import.
- [ ] Pass exact-head cross-platform CI for head `b16263fefcaa12f86e07a739f2b358481c185dd1`, run 50574716468, and inspect artifacts.


Current runner test method count: 52. Expected unified foundation count is 141, pending actual per-platform CI results.


### Next transaction-contract audit

- [x] Audit map-name collision behavior: RustGIS resolves names case-insensitively and returns the actual unique name. Runner now reports the actual inventory name if the response disagrees or is lost.
- [x] Verify temporary-file cleanup after `map.save` response loss and `map.import` failure before/after mutation; process termination leaves manifest-owned temp files for stale-run recovery.
- [x] Reconcile `map.remove`, `map.activate`, `group.add`, and `group.setParent` failure paths in the fake-host runner; the remaining work is the native process-runtime/filesystem trust boundary and a more detailed native failure-path audit.
- [x] Implementation code head `78d60c7f2503fe1ba30a53b8d8be4c0cf1ea7162` passed exact-head Windows/Linux/macOS CI in run 50575241799; 142 unified tests passed per OS (1 private-fixture skip), 62 package-importer tests passed with one warning, and all three artifacts were inspected.


- [x] Document that RustGIS `process` plugins are not sandboxed; `files`-only is not an OS filesystem sandbox.
- [x] Document that `map.import` and `table.remove` require `edit` permission, while `map.save` is a `.view()` file operation; keep the importer manifest `files`-only until explicit user approval and disposable Desktop acceptance.


### Process-plugin trust decision gate

- [ ] Decide whether the unsandboxed RustGIS `process` runtime is acceptable for this importer. The current `files`-only manifest is not an OS-level sandbox; do not claim it confines filesystem access.
- [ ] Keep `edit` permission disabled until the user explicitly approves the broader process-plugin trust boundary and a disposable RustGIS Desktop test.


- [ ] Exact-head CI after status/design security-document refresh at importer PR head `9d60500c0e703c8390ad21a926fd5890fa571c48`, run 50575620613.


### Group structure verification — accepted test-only milestone

- [x] Source audit confirms `group.add` sets direct layer children and parent, `group.setParent` updates parent, and `info.project` reports group `id`, `layers`, and `parent`.
- [x] Runner derives expected parent/direct-child relationships from the schedule and checks them before save and after import.
- [x] Fail-closed regressions cover staging and imported group parent/membership mismatch and boolean parent IDs.
- [x] Implementation code head `b5a192fe1109ce43c88b784af32aeacc89656e35` passed exact-head Windows/Linux/macOS CI in run 50575894395; 147 unified tests passed per platform (1 private-fixture skip), 62 package-importer tests passed with one warning, and all three artifacts were inspected.
- [x] Audit the published v0.11.0 mixed-outline read-back contract: no direct outline query exists, but ordered layer IDs plus group IDs/children/parents are sufficient to port `Map::outline`; exact verification remains a test-only implementation task.


- [ ] Docs-inclusive run for the previous group-structure head was superseded by the group-name implementation at head `79bac994272b79c70620e89b26b2e16f1adcc314`, run 50576393099.
- [x] Verify expected group names against `info.project` after staging and import; fake host mirrors RustGIS name trimming.
- [x] Source audit found no direct outline query, but `info.project` exposes ordered layers plus group parent/children fields sufficient to port RustGIS `Map::outline`; implement exact mixed-outline verification from those fields.
- [x] Exact-head Windows/macOS/Linux CI passed at importer head `9db0a7c16e42e4522d3c7bdf18ab4877d44364e9` in run 50576595301; 150 unified tests passed per platform (1 private PPKX fixture skipped), 62 preserved package-importer tests passed with one expected duplicate-member warning, and 13 helper tests passed with platform-specific skips. All three artifacts were inspected: 20 safe entries each, `files`-only manifest, 18 matching normalized non-binary files, and expected ELF/PE/Mach-O binaries. Artifact IDs/hashes are recorded in importer `PROTOTYPE_STATUS.md`.


Current APRX test modules at latest native-ID/order-path code head `d604cf7bb0e8c54e7bce859f5725550a2750604a`: transaction runner 73 tests; executor 27; plan builder 18; execution budget 24; fake host 12. Unified foundation: 183 ran per platform (182 passed; 1 private real-PPKX fixture skipped); preserved package importer: 62 passed per platform with one expected duplicate-member warning; helper protocol: 13 per platform with platform-specific skips.


- [ ] Validate the direction of nested `CIMGroupLayer.Layers` arrays against representative PPKX data. The public group-layer property documents an ordered URI collection but does not explicitly state its direction. Do not infer it from CIMMap class remarks or the single map-root fixture; preserve serialized order and keep visual direction unverified.
- [x] Port RustGIS v0.11.0 `Map::outline` using `info.project` layers/groups and compare the actual mixed outline against the normalized APRX plan tree before save and after import.
- [x] Update the fake host to mirror RustGIS `Map::next_id` (one shared map-local ID namespace across layers and layer groups; service groups are not modeled), `layer.addData` inserting at the top, and `group.setParent`/`place_group` ordering, including group anchors resolving to the first descendant layer.
- [x] Add mixed layer/group sibling-order regressions for root and nested groups, multiple loose layers, non-empty and empty groups, group anchors, and imported-map verification.
- [x] Harden empty-group validation against normalized top-first order: empty groups must appear after all layer-backed siblings. In ascending CIM bottom-to-top `order_path`, this is a leading empty-group block; create empty groups in reverse path order and skip redundant `group.setParent` calls.


- [x] Exact-head mixed-outline code CI passed at importer head `10c9177025c3f63250f4ca66b8d17a19a9487894`: PR run 50578356998 and push run 50578353994 passed on Windows/macOS/Linux; all three PR artifacts were inspected and their hashes/package parity recorded in `PROTOTYPE_STATUS.md`.
- [x] Docs-inclusive CI after the latest README/status/design refresh at importer head `767680b157f734a2b950b1441447fe1cdab87d1c`: push run 50578767571 and PR run 50578773693 both passed on Windows/macOS/Linux; Markdown path-filter coverage is confirmed.


- [x] Verify actual `Map::outline` tree against the expected schedule tree after staging and after import; expected sibling order is descending `order_path` (top-first), while layer additions remain ascending (CIM bottom-to-top) because RustGIS inserts each new layer on top.


- [x] Exact-head CI for mixed-outline implementation at importer head `10c9177025c3f63250f4ca66b8d17a19a9487894`, PR run 50578356998 and push run 50578353994; Windows/macOS/Linux passed and all PR artifacts were inspected.
- [x] Audit nested group blocks and multiple empty groups at root/nested levels; add a multiple-layer nested-group fake-host outline regression. Duplicate/missing stable identity edge cases are now covered by the native-ID gate below; live Desktop behavior remains explicitly unverified.

- [x] Enforce RustGIS v0.11.0 `MAX_GROUP_DEPTH = 8` in the read-only plan builder before any host call; the planner, executor, fake host, and outline reconstruction use one shared constant.
- [x] Preflight-reject empty/malformed, duplicate-sibling, and parent-inconsistent `order_path` values during plan construction, before schedule creation.
- [x] Add explicit regressions for multiple layers in nested groups, multiple empty groups at root and nested levels, and the eight-level boundary (eight accepted, nine rejected, including a deferred group).


### APRX partial-plan/deferred-resource gate — accepted test-only milestone — 2026-12-20

- [x] Implement deterministic planner-level deferred-resource inventory for missing, ambiguous, unverified, unsupported, unresolved, unreachable, and standalone-table content.
- [x] Allow partial maps to schedule independently verified resources while ensuring deferred resources never generate native host commands.
- [x] Defer descendants of unsupported/unresolved parent groups; do not silently reparent them.
- [x] Exact implementation head `6d26a539047de62a1402212a3860e9afef3e1076` passed push run [50640627080](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50640627080) and PR run [50640630081](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50640630081) on Windows/macOS/Linux; 168 unified tests passed per platform with one private real-PPKX test skipped.
- [x] Inspect all three push artifacts: Windows `17371917729`, Linux `17372425557`, macOS `17372226217`; ZIP integrity, 20-entry plugin packages, required APRX modules, files-only manifest, platform binaries, and normalized cross-platform non-binary parity verified. Full hashes are recorded in importer `PROTOTYPE_STATUS.md`.
- [x] Preserve files-only permissions, `execution_enabled=false`, and draft PR status; no live host mutation is authorized.
- [ ] Configure `ARCGIS_FIXTURES_TOKEN` with read-only access to private repository `kraroed/rustgis-arcgis-test-fixtures`, rerun CI, and verify the real PPKX inspection test executes rather than skips.
- [ ] Validate nested `CIMGroupLayer.Layers` ordering against representative real PPKX data; public documentation only guarantees an ordered collection.
- [x] Docs/workflow hardening head `a5ce65529e57764705cec814e412998c1938359d` passed exact-head push run [50641230742](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50641230742) and PR run [50641234780](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50641234780) on Windows/macOS/Linux. All three PR artifacts were downloaded and inspected; IDs `17371809325` (Windows), `17372421147` (Linux), and `17372063566` (macOS). Each is a valid 20-entry `.rgplugin`, contains the required APRX modules, retains `files`-only permissions, and has correct platform binaries; all 18 common non-binary entries match after CRLF/LF normalization. Hashes are recorded in the importer artifact table below and PR #5 remains draft.

### Transaction process-termination matrix — accepted test-only gate — 2026-12-20

- [x] Add a 20-case before/after process-termination matrix across `map.new`, `layer.addData`, `group.add`, `group.setParent`, `map.save`, `map.import`, snapshot/import/final `map.activate`, staging `map.remove`, and exact-ID `table.remove`.
- [x] Verify outer-command rollback restores original maps, active map, and pre-existing project-global tables in every case.
- [x] Verify remaining temporary files are exactly manifest-owned and recoverable; recovery permits a predeclared-but-never-written path, but still refuses unsafe paths and unlisted actual files.
- [x] Exact code head `89cfa6e499721177523b12192c90d579daf5d534` passed push CI [50641945685](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50641945685) and PR CI [50641949417](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50641949417) on Windows/macOS/Linux; 169 unified tests passed per platform with one private PPKX test skipped.
- [x] Inspect all three PR artifacts: Windows `17372397539`, Linux `17372477222`, macOS `17371644525`; ZIP integrity, 20-entry package structure, required APRX modules, files-only permissions, RustGIS 0.11.0 minimum, platform binaries, and normalized source parity verified. Hashes are recorded in importer `PROTOTYPE_STATUS.md`.
- [x] Keep this entirely fake-host/test-only. Runtime execution remains disabled; permissions remain files-only; no live host mutation is authorized.
- [ ] Configure `ARCGIS_FIXTURES_TOKEN` with read-only access to `kraroed/rustgis-arcgis-test-fixtures` and verify the real PPKX inspection test executes rather than skips.

### Group-depth and order-path preflight — accepted test-only gate — 2026-12-20

- [x] Planner enforces the published RustGIS v0.11.0 eight-level group limit before schedule construction, including groups that are deferred; executor repeats the check across the full group inventory.
- [x] Planner rejects empty/malformed, duplicate-sibling, and parent-inconsistent order paths and checks parent identities and declared depth before any host command can be scheduled.
- [x] Regressions cover eight-level acceptance, nine-level rejection, a deferred over-depth group, multiple layers in nested groups, and multiple empty groups at root and nested levels.
- [x] Exact code head `b317d87fb2f5e262010170c334e2c8c36eca2bd5` passed push CI [50643747079](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50643747079) and PR CI [50643752370](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50643752370) on Windows/macOS/Linux: 178 unified tests ran per platform; 177 passed and one private real-PPKX test was skipped.
- [x] Inspect all three PR artifacts: Linux `17372877521`, Windows `17372659670`, macOS `17372304067`; all ZIPs valid, 20 safe entries, 15 Python files parsed, files-only manifests, RustGIS 0.11.0 minimum, expected platform binaries, and 18 normalized non-binary entries matched. Full hashes are in importer `PROTOTYPE_STATUS.md`.
- [x] Keep execution disabled, `files`-only permissions, and PR #5 draft.
- [ ] Configure `ARCGIS_FIXTURES_TOKEN` with read-only access to the private fixture repository and rerun CI so the real PPKX inspection test executes rather than skips.
- [ ] Validate nested `CIMGroupLayer.Layers` direction against representative real PPKX evidence; public docs guarantee an ordered collection but do not specify direction.
- [x] Add explicit duplicate/missing stable-identity outline regressions: numeric inventory IDs are mandatory and unique; malformed group IDs, duplicate layer-order IDs, missing group-child references, and duplicate group membership fail closed.
- [ ] Keep live Desktop behavior unverified until a separately approved read-only preview/install acceptance test is performed.

The importer documentation refresh at head `68afcc3321f871eb9562ccd00945eb65748a3fe7` passed docs-inclusive push CI [50644348355](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644348355) and PR CI [50644353193](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644353193) on Windows/macOS/Linux. The `**/*.md` workflow path filter is confirmed.

### Native ID and outline-inventory integrity — accepted test-only gate — 2026-12-20

- [x] Require non-negative numeric IDs for RustGIS `info.project` layer/group/table inventories; reject missing, boolean, string, negative, and duplicate IDs before dictionary construction.
- [x] Reject duplicate layer-order IDs, malformed group IDs, missing group-child layer references, and duplicate group-child membership in the fake-host outline reconstruction.
- [x] Exact code head `d604cf7bb0e8c54e7bce859f5725550a2750604a` passed push CI [50644993168](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644993168) and PR CI [50644997113](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644997113) on Windows/macOS/Linux: 183 unified tests ran per platform; 182 passed and one private real-PPKX test was skipped.
- [x] Inspect all three PR artifacts: Linux `17373737216`, Windows `17372809240`, macOS `17373387995`; all outer ZIPs valid, 20 safe entries each, 15 Python files parsed, files-only manifests, RustGIS 0.11.0 minimum, expected platform binaries, and 18 normalized non-binary entries matched. Full hashes are in importer `PROTOTYPE_STATUS.md`.
- [ ] Configure `ARCGIS_FIXTURES_TOKEN` with read-only access to the private fixture repository and run the real PPKX inspection test.
- [ ] Validate nested `CIMGroupLayer.Layers` direction against representative real PPKX evidence; keep the assumption unverified until then.

The importer documentation refresh at head `68123f79bcabb9a9dc5f5e48a713da23a31dc556` passed docs-inclusive push CI [50645527833](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50645527833) on Windows/macOS/Linux. Docs-inclusive PR CI [50645532979](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50645532979) passed Windows/Linux/macOS; all three jobs completed successfully. The `**/*.md` path filter is confirmed.



The PR artifacts from docs-inclusive run 50645532979 were subsequently downloaded and inspected: Windows `17374007177`, Linux `17373882615`, and macOS `17374302149`. All three outer/inner ZIPs passed integrity checks; each package has 20 unique safe entries, 15 compiling Python files, required APRX reader/graph/planner/executor modules, RustGIS 0.11.0 minimum, process runtime, and files-only permissions. The 18 common non-binary files match after CRLF/LF normalization. See importer `PROTOTYPE_STATUS.md` for hashes.

- [x] User-reported RustGIS desktop read-only `Verify Extracted Project Data` smoke test against an extracted PPKX returned `status=verified`, two readable APRX projects, and two FileGDB workspaces catalog-read in the first 64-workspace batch. This does not verify nested group ordering or project reconstruction.
- [ ] Configure `ARCGIS_FIXTURES_TOKEN` with read-only access to the private fixture repository and rerun CI so the private real-PPKX test executes rather than skips.
- [ ] Validate nested `CIMGroupLayer.Layers` direction against representative real PPKX evidence; keep the assumption unverified until then.
- [ ] Live project reconstruction and visual/fidelity acceptance remain separate future gates.


A 2026-12-20 review of the current Esri ArcGIS Pro 3.7 API and CIM v3 schema confirmed that `CIMGroupLayer.Layers` is an ordered URI array but neither source specifies top-first versus bottom-first direction. The `CIMMap` API does specify its own map-level drawing order; that rule is not proof of the nested group-array direction. Keep nested group ordering unverified until representative serialized PPKX evidence is available. See importer `PROTOTYPE_STATUS.md` for source links and detail.


### Latest importer documentation-head CI and artifact verification — 2026-12-20

- [x] Importer documentation head `f01fba19c53c35d3e07608faaf9738dad2b0839b` passed exact-head push CI [50653740511](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50653740511) and PR CI [50653745863](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50653745863) on Windows/Linux/macOS; all six platform jobs completed successfully.
- [x] Each platform ran 183 unified foundation tests; the private real-PPKX inspection test was skipped because `ARCGIS_FIXTURES_TOKEN` is absent. Style converter: 5 passed; layout converter: 4 passed; helper protocol: 13 per platform with expected OS-specific skips.
- [x] Downloaded and inspected PR artifacts: Linux `17376474111`, Windows `17377023455`, macOS `17377446589`. Outer/inner ZIP integrity, 20 unique package entries, 15 compiling Python files, 18 normalized common non-binary files, identical manifests, files-only permissions, RustGIS 0.11.0 minimum, and expected platform binary signatures verified. Hashes are recorded in importer `PROTOTYPE_STATUS.md`.
- [x] Confirmed the private fixture repository currently lists `Make_a_layout.ppkx` and `Stormwater_Utility_Network.ppkx`; their contents and nested-group structures remain uninspected because the token is not configured.
- [ ] Configure `ARCGIS_FIXTURES_TOKEN` with read-only access to the private fixture repository and run the real PPKX inspection test.
- [ ] Compare a real nested group's serialized `CIMGroupLayer.Layers` sequence against a known original Contents-pane order. The map-level CIM order rule does not prove nested-group array direction.
- [ ] Keep project reconstruction, live Desktop behavior, and visual fidelity as separate acceptance gates. PR #5 remains draft, execution disabled, and permissions files-only.


### Nested group ordering disclosure in read-only preview — 2026-12-20

- [x] Extend `preview-aprx-import-plan` to report documented map-level `CIMMap.layers` order separately from nested `CIMGroupLayer.Layers` order.
- [x] When group layers exist, explicitly report nested group-array direction as `unverified`, identify the current bottom-to-top interpretation as provisional, and add a user-visible fidelity limitation. When no group layers exist, report nested order as `not_applicable`.
- [x] Add flat-map and nested-group preview regressions, including report privacy checks.
- [ ] Run exact-head Windows/macOS/Linux CI and inspect all three PR artifacts.
- [ ] Validate the actual nested-array direction against a real PPKX and known original Contents-pane order; the warning does not resolve that evidence gap.


### Nested-group order preview — exact-head CI and artifact verification — 2026-12-20

- [x] Exact importer PR #5 head `ba850c13e8f751a53e2534af690a0af96dd3e042` passed PR CI [50654532148](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50654532148) on Windows, macOS, and Linux.
- [x] Download and inspect Windows artifact `17377403653`, Linux artifact `17376858929`, and macOS artifact `17378085144`: outer/inner ZIP integrity passed; each plugin has 20 entries and 15 Python files that parse; manifests retain RustGIS 0.11.0, process ABI 1, files-only permissions, and the same three non-mutating commands; 18 common non-binary files match after CRLF/LF normalization. SHA-256 values are recorded in importer `PROTOTYPE_STATUS.md`.
- [x] Preview regression coverage distinguishes documented map-level ordering from unverified nested group-array direction, labels the current nested interpretation provisional, and marks nested ordering not applicable for flat maps.
- [ ] Configure `ARCGIS_FIXTURES_TOKEN` with read-only access to the private fixture repository and rerun CI so the real PPKX test executes rather than skips.
- [ ] Compare a real serialized nested `CIMGroupLayer.Layers` sequence against a known original Contents-pane order. Keep direction unverified until this evidence exists.
- [ ] Keep live project reconstruction, native host execution, and visual/fidelity acceptance separate; PR #5 remains draft, execution disabled, and manifest files-only.

CI run [50654532148](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50654532148) passed all three platform jobs, but each skipped private fixture checkout because the required token is not configured. Artifact inspection is automated packaging evidence, not real-fixture or Desktop acceptance.


- [x] Refresh the latest published RustGIS release and current upstream source head: v0.11.0 remains the latest published release; current main `bb5df31ecaf8a62400de52f9fed3a29a1a2d7426` was reviewed for package, Add Data, FileGDB catalog, and plugin contracts. Exact source blob SHAs and unchanged compatibility conclusion are recorded in `NATIVE_CAPABILITY_AUDIT.md`.
### Latest documentation-inclusive APRX preview CI and artifacts — 2026-12-20

- [x] Confirmed PR #5 remains open, draft, and unmerged at documentation head `85e1e85fa3200df362a1ecd2d2d98c3359108d0f`; implementation head remains `ba850c13e8f751a53e2534af690a0af96dd3e042`.
- [x] Exact-head PR CI [50676594795](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50676594795) passed Windows, Linux, and macOS.
- [x] Each platform ran 184 unified foundation tests (183 passed, one private real-PPKX test skipped); style converter 5 passed, layout converter 4 passed, helper protocol 13 tests with expected platform-specific skips.
- [x] Downloaded and inspected Linux artifact `17386566309`, Windows artifact `17386057828`, and macOS artifact `17385929271`: outer/inner ZIP integrity passed; each plugin has 20 unique entries and 15 parseable Python files; ABI 1, RustGIS 0.11.0 minimum, process runtime, files-only permissions, and the same three non-mutating commands verified; 18 common non-binary files match after line-ending normalization. Hashes are in importer `PROTOTYPE_STATUS.md`.
- [x] Rechecked published RustGIS releases: v0.11.0 (2026-12-14, tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`) remains the latest published release. Current upstream main is `35ae86ec7eb1aaedb84649d9cb84986462b4863e`; relevant process-plugin and permission contracts remain compatible with the v0.11.0 target.
- [ ] Obtain representative real PPKX evidence for the serialized `CIMGroupLayer.Layers` sequence and compare it with a known original Contents-pane order. The private fixture test was skipped because `ARCGIS_FIXTURES_TOKEN` is not configured; do not infer nested direction from “ordered”.
- [ ] Keep live RustGIS Desktop testing, native project reconstruction, real-world conversion, and visual/fidelity acceptance separate. PR #5 remains draft, execution disabled, and manifest files-only.

This documentation-head CI and artifact check does not close the real-fixture ordering gate.
### Latest docs-only head verification — 2026-12-20

- [x] Importer docs-only head `74fec29f158dfb7c8d3427122814f04233c06320` passed exact-head push CI [50677230673](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50677230673) and PR CI [50677234952](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50677234952), with Windows/Linux/macOS success in both runs.
- [x] Downloaded and inspected PR artifacts: Linux `17386489236`, macOS `17386427883`, Windows `17386158429`. All outer/inner ZIPs passed integrity; each package has 20 unique entries and 15 parseable Python files; manifests retain ABI 1, RustGIS 0.11.0 minimum, process runtime, files-only permissions, and the same three non-mutating commands; all 18 common non-binary files match after line-ending normalization.
- [x] Confirmed the only commits after implementation head `ba850c13e8f751a53e2534af690a0af96dd3e042` are documentation-only.
- [ ] Obtain a real serialized nested `CIMGroupLayer.Layers` sequence and compare it with a known original Contents-pane order. The private fixture test still skips because `ARCGIS_FIXTURES_TOKEN` is not configured; the fixture repository contains no recorded expected Contents-pane order.
- [ ] Keep native host execution disabled, manifest files-only, and PR #5 draft until the evidence and separately approved desktop gates are complete.


### Nested-group ordering evidence boundary — 2026-12-20

- [x] Reviewed Esri ArcGIS Pro 3.7 Contents-pane and group-layer documentation. Visible Contents-pane order is top-down and preserved on save; group sublayers may be arranged in any order.
- [x] Reviewed the CIMGroupLayer `Layers` API property description. “Ordered collection” does not specify serialized direction.
- [ ] Do not treat synthetic array-index preservation or the map-level `CIMMap.layers` rule as proof of nested-group direction.
- [ ] Keep nested-group fidelity unverified until a real serialized sequence can be compared with a known expected Contents-pane sequence. This is a maintainer evidence gate for a fidelity claim, not a requirement for users to install ArcGIS Pro or a dependency of the license-free workflow.
- [ ] Keep PR #5 draft, execution disabled, and manifest files-only.

Sources: [ArcGIS Pro 3.7 Contents pane](https://doc.esri.com/en/arcgis-pro/3.7/help/mapping/map-authoring/contents-pane.html), [ArcGIS Pro group layers](https://doc.esri.com/en/arcgis-pro/latest/help/mapping/layer-properties/work-with-group-layers.html), and [CIMGroupLayer.Layers API](https://pro.arcgis.com/en/pro-app/3.6/sdk/api-reference/topic2001.html). The design and importer status records contain the full interpretation.

### Official PPKX fixture provenance review — 2026-12-21

- [x] Identified `Make_a_layout.ppkx` as the official Esri Make a layout quick-start tutorial package (ArcGIS Online item `e17cdd54fe5b4cac9d84ecbfbd1ec159`).
- [x] Identified `Stormwater_Utility_Network.ppkx` as the official Esri stormwater utility-network tutorial package (ArcGIS Online item `b279eb6f6f2140048b371cc3564c200a`).
- [x] Reviewed the public Contents-pane screenshots and surrounding tutorial steps. The Make a layout screenshot shows layout elements, not map nested groups. The stormwater screenshot shows GPS Points/symbology; its text references Dirty Areas under Stormwater Utility Network but does not show the full expanded child order.
- [ ] Do not treat either tutorial's published images as the expected-order oracle for serialized nested group arrays.
- [ ] Keep the nested-group serialized-direction fidelity gate open until a complete same-map expanded Contents-pane order is available for comparison with the real PPKX CIM sequence.
- [ ] Preserve license-free runtime, PR #5 draft, host execution disabled, and files-only manifest permissions.

Full evidence assessment is recorded in importer `NATIVE_APRX_RECONSTRUCTION_DESIGN.md` and `PROTOTYPE_STATUS.md`. Public references: [Make a layout](https://doc.esri.com/en/arcgis-pro/latest/get-started/add-maps-to-a-layout.html) and [Get started with ArcGIS Utility Network for stormwater](https://learn.arcgis.com/en/projects/get-started-with-arcgis-utility-network-for-stormwater/).

### Ordering-evidence wording audit — 2026-12-21

- [x] Clarified the importer design/status history so fake-host mixed-outline tests are described as scheduler/host-contract tests under the current provisional interpretation, not as proof of serialized nested-group direction.
- [x] Corrected the stale status checklist: structural depth/path validation and its synthetic regressions are completed; the remaining ordering gate is real serialized-group comparison against a known same-map expanded Contents-pane sequence.
- [ ] Keep the nested direction unverified and do not change the planner until that comparison is available.
- [ ] Keep PR #5 draft, execution disabled, and manifest permissions files-only.

Importer documentation commits: design c10353570872b280efce69c74e0f0b331bcf7c83; status 08e58a90583c6a255178928a14863b51d76bb615. Exact-head CI is pending at the time of this entry.

 
### Private-fixture credential configured — 2026-12-21

- [x] User confirmed `ARCGIS_FIXTURES_TOKEN` is configured in the unified importer repository with read-only access to the private fixture repository.
- [x] Importer test update emits fixed-schema aggregate counts only and asserts import-plan privacy flags before logging; no fixture names, paths, connection strings, dataset names, or raw CIM are logged.
- [ ] Fresh exact-head push and PR CI for importer head `402848a066c572de64aeb3abf0237030ae291438` successfully checks out the private fixtures on Windows, macOS, and Linux.
- [ ] Inspect only sanitized aggregate log lines and confirm whether the newly added package contains group-layer/nested references; confirm no private details are disclosed.
- [ ] Obtain a complete same-map expected Contents-pane order before accepting serialized `CIMGroupLayer.Layers` direction. Counts and serialized indices alone do not prove visual order.
- [ ] Keep planner ordering provisional, PR #5 draft, host execution disabled, and manifest permissions files-only.

 
### First fixture-enabled CI attempt — schema assertion correction — 2026-12-21

The fresh importer run successfully checked out the private fixture repository on all three platforms. The Linux PR job then failed at a stale test assertion expecting `archive_format` at the package-report root; the actual report schema places it under `inspection_summary`. The failure occurred before APRX graph parsing/aggregate assertions and is not a parser failure or fixture finding. Importer PR #5 head `8dca0853aaff986cd8286961d5abe897a6262ded` corrects the assertion. Fresh exact-head push/PR CI is now required; do not accept the previous run as fixture validation.


### Fixture-enabled CI structural evidence — 2026-12-21

- [x] Configure read-only `ARCGIS_FIXTURES_TOKEN` and verify private fixture checkout succeeds.
- [x] Correct the stale archive-format test assertion to match the existing report schema.
- [x] Verify Linux and Windows fixture-enabled package inspection (13 tests) and unified foundation (184 tests) pass on push and PR runs.
- [x] Verify sanitized aggregate output and privacy assertions; no private names, paths, connection strings, or raw CIM are emitted.
- [x] Confirm real-fixture structural coverage: aggregate group counts 0/0/12 and nested-reference counts 0/0/46 across fixture indices 1/2/3.
- [ ] Confirm both macOS jobs complete successfully on the same exact importer head.
- [ ] Obtain independent complete same-map expected Contents-pane order to resolve serialized nested sibling direction.
- [ ] Keep nested planner interpretation provisional until that evidence exists; keep PR #5 draft, host execution disabled, and manifest permissions files-only.


### Group-child multiplicity follow-up — 2026-12-21

- [x] Add privacy-safe group child-count histogram, multi-child group count, and maximum child count to APRX graph summaries.
- [x] Add synthetic regression assertions for a two-child CIMGroupLayer and summary privacy.
- [ ] Verify fresh importer push/PR CI for head `448397c048e23a36e3a5bacfeaff69dc442c60f1`.
- [ ] Inspect only aggregate output to establish whether the real fixture includes groups with multiple children.
- [ ] Keep serialized sibling direction provisional until an independent complete same-map Contents-pane sequence is available.


### Package-level aggregate wiring — 2026-12-21

- [x] Propagate group-child histograms and multi-child/max-child counts from per-project summaries into the package-level APRX graph report.
- [ ] Verify synthetic graph summary tests and private-fixture push/PR CI on exact head `4d11f35f273eb7cc3825de8fdc218c7dc048a2a2`.
- [ ] Inspect aggregate group-child multiplicity results only; preserve the unresolved visual-order evidence gate.


### Graph summary privacy gate — 2026-12-21

- [x] Assert all graph-summary privacy flags before aggregate fixture logging.
- [ ] Verify synthetic graph summary, package-level aggregation, and fixture-enabled push/PR CI at importer head `6baaa191d8a0ac31549d1c4277087cb390ed3737`.


### Official group-layer visual-reference audit — 2026-12-21

- [x] Review Esri's ModelBuilder group-layer screenshot: one child only, so no sibling-order evidence.
- [x] Review ArcGIS Pro group-layer help: group children can be in any order; no serialized CIM array mapping specified.
- [x] Review geoprocessing model tutorial: group layer is described, but no complete same-map expanded Contents-pane sequence is published.
- [ ] Obtain a complete same-map expected sibling order independently before resolving serialized nested direction.


### Group-layer statistics scope correction — 2026-12-21

- [x] Align group-child aggregation with planner classification of all layer types containing GroupLayer.
- [x] Emit aggregate group-layer type counts and child-count histogram only; no object names or paths.
- [x] Propagate the type histogram through the package-level report.
- [x] Add synthetic CIMGroupLayer and CIMSubtypeGroupLayer coverage.
- [ ] Verify exact-head fixture-enabled push/PR CI for `17b501463d6f6858d47d661b46095ba38d4cc2a1`.


### CIMGroupLayer SDK semantics review — 2026-12-21

- [x] Confirm Esri defines CIMGroupLayer as an ordered collection and exposes child URIs as an array.
- [x] Record that the SDK does not define the array-to-Contents-pane top/bottom mapping.
- [ ] Keep exact serialized sequence preserved; do not assign visual direction without independent same-map evidence.


### Group aggregate consistency checks — 2026-12-21

- [x] Assert graph group-type count equals import-plan group count.
- [x] Assert weighted group-child histogram equals nested map-layer reference count.
- [ ] Verify fresh exact-head push/PR CI at importer head `590bfdf6fc4aae5b9053253db5f66a3b531c6d82`.


### Group-layer type-label privacy — 2026-12-21

- [x] Restrict group-layer type histogram labels to fixed allowlisted values.
- [x] Add regression coverage proving unknown CIM type strings and object identifiers are not emitted.
- [ ] Verify fresh exact-head fixture-enabled CI at importer head `c03bd8aacb4bf54448bf5cd18b2d5a0586846578`.


### Group-child accounting boundary — 2026-12-21

- [x] Separate group-child references from all nested map-layer references.
- [x] Validate child histogram against group-child count only.
- [ ] Verify exact-head push/PR CI at importer head `5928ba5ba089726a34d0ebbf833b963b61c7f611`.


### Private fixture structural analysis — 2026-12-21

- [x] Complete fixture-enabled push CI on Windows, macOS, and Linux at importer head `5928ba5ba089726a34d0ebbf833b963b61c7f611`.
- [x] Confirm 12 CIMSubtypeGroupLayer instances, 46 group-child references, ten multi-child groups, maximum ten children, and zero unresolved map-layer references in fixture index 3.
- [x] Confirm no regular CIMGroupLayer instances exist in the current private fixture set.
- [x] Verify privacy assertions and aggregate consistency checks before logging.
- [ ] Add a same-map subtype-group visual-oracle fixture (candidate: Esri Utility Network Display package) and compare its serialized child sequence with the tutorial's initial Contents-pane screenshot.
- [x] Obtain an independently documented same-map ordinary CIMGroupLayer visual oracle from the supplied Temporal Resolution package; see the confirmed-order section below.
- [ ] Keep planner ordering provisional until evidence is sufficient.


### Optional subtype-group visual-oracle test — 2026-12-21

- [x] Prepare a conditional same-map order test against the public Esri Utility Network Display tutorial screenshot.
- [x] Keep test output and failures generic; never emit fixture names, child names, paths, or raw CIM.
- [ ] Add the public Utility Network Display project package to the private fixture repository.
- [ ] Run fixture-enabled CI and verify the serialized subtype-group sequence against the screenshot.
- [x] Add a separate ordinary CIMGroupLayer visual oracle; see the confirmed-order section below.


### Utility Network Display visual-oracle fixture added — 2026-12-21

- [x] Confirmed the public Utility Network Display project package is present in the private fixture repository `main` at commit `a5c746e774dc15092514e6f7ecac34ccfbec9a7f`.
- [x] Confirmed the existing importer push/PR runs began before that fixture commit and the Windows/Linux visual-oracle test skipped because the package was not in their checkout.
- [ ] Run fresh exact-head importer push and PR CI after the fixture addition; verify the optional visual-oracle test executes rather than skips.
- [ ] Compare the serialized subtype-group child order against the published initial Contents-pane sequence.
- [x] Obtain a same-map ordinary CIMGroupLayer package/screenshot oracle; see the confirmed-order section below.
- [ ] Keep planner ordering provisional, PR #5 draft, host execution disabled, and manifest permissions files-only.

The prior structural fixture evidence remains limited to CIMSubtypeGroupLayer: 12 instances, 46 group-child references, ten multi-child groups, and zero unresolved references. No ordinary CIMGroupLayer instances were found. No sibling direction is inferred from those counts.


### Utility Network Display subtype-group visual oracle — 2026-12-21

- [x] Confirm the public Utility Network Display package is present in the private fixture checkout.
- [x] Correct oracle selection to tolerate repeated map instances only when their ordered child signatures agree.
- [x] Verify the oracle executes (not skips) and matches the published initial Contents-pane sequence: Unknown, Pipe Casing.
- [x] Confirm sanitized fixture index 4 contains 2 CIMGroupLayer and 12 CIMSubtypeGroupLayer instances, 108 group-child references, and zero unresolved map-layer references.
- [x] Confirm Linux test execution at documentation head `5b79045af3ad9eaa36fb972dfa66a79673497aad`; the oracle passed, 13 package-inspection tests passed, and 185 unified foundation tests passed.
- [ ] Complete exact-head push and PR CI on Windows, Linux, and macOS. At this update Linux push passed; Windows was still running; macOS was queued. PR Linux/Windows were still running and macOS was queued.
- [x] Obtain an ordinary CIMGroupLayer package with an independently documented same-map Contents-pane child sequence (Temporal Resolution).
- [ ] Keep extrapolation beyond the independently evidenced ordinary-group and subtype-group cases provisional; keep PR #5 draft, host execution disabled, and manifest permissions files-only.

The earlier macOS jobs on code head `5c96e6450ce467457a7c579482d5047b3feb9ae8` were cancelled after subsequent documentation commits triggered new runs; cancellation is not a pass. Current exact-head runs: [push 50834256605](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834256605) and [PR 50834267245](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834267245).


### Exact-head CI status refresh — 2026-12-21

At importer documentation head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, push Linux and Windows have now both completed successfully. Both jobs ran the visual-oracle test successfully, passed 13 package-inspection tests and 185 unified foundation tests, and checked out the private fixture repository. PR Linux has passed; PR Windows remains in progress. macOS remains queued in both workflows. Do not close the cross-platform gate until macOS and all PR jobs complete. Runs: [push 50834256605](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834256605), [PR 50834267245](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834267245).

### Exact-head CI refresh — 2026-12-21

At importer head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, the push run has successful Linux and Windows jobs; the PR run also has successful Linux and Windows jobs. Both macOS jobs remain queued. The four completed jobs checked out the private fixture repository and passed the visual-oracle/package-inspection/foundation test steps; the exact-head test suite reports 13 package-inspection tests and 185 unified foundation tests, with the documented subtype-group oracle executing successfully. Do not mark the three-platform push/PR gate complete until both macOS jobs finish. Runs: [push 50834256605](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834256605), [PR 50834267245](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834267245).

The ordinary `CIMGroupLayer` ordering gate remains open. Esri's current group-layer documentation says sublayers can be in any order, but does not define the serialized `CIMGroupLayer.Layers` array direction relative to the Contents pane. The Madrid Solar tutorial example remains unsuitable because its displayed group is created in a live workflow and no matching saved source project package was established. Do not reverse or otherwise change production sibling ordering without an independent same-map package/screenshot oracle. The subtype-group result (Unknown, Pipe Casing) is not generalizable to ordinary groups. PR #5 remains draft and unmerged; host execution remains disabled; manifest permission remains files-only.


### Candidate ordinary-group visual oracle identified — 2026-12-21

A promising candidate is Esri's [Explore imagery — Temporal resolution tutorial](https://learn.arcgis.com/en/projects/explore-imagery-temporal-resolution/). Its instructions link the downloadable `Temporal_resolution.ppkx` package (ArcGIS item `b092d1ac4f5b456a939e9841ce334c2f`), state that the package opens with the Prey Lang map selected, and then direct the reader to inspect the expanded Time series group. The linked initial Contents-pane screenshot shows four direct children in this visible order: PS - Today 03-02-2026.tif; PS - Suspicious road activity 02-02-2021.tif; PS - Legal deforestation starts 04-29-2020.tif; PS - Pre-deforestation 01-04-2020.tif. This appears to pair an initial-state screenshot with its downloadable project package, making it a stronger candidate than the rejected Madrid Solar example.

Historical status at the time of this entry: the package had not yet been inspected. This candidate was subsequently confirmed by direct inspection of the user-supplied package; see **Ordinary CIMGroupLayer order confirmed by Temporal Resolution package — 2026-12-21** below. The later evidence supersedes this earlier provisional note.


### CI state correction after documentation commits — 2026-12-21

The prior exact-head runs at importer commit `5b79045af3ad9eaa36fb972dfa66a79673497aad` have now completed with the macOS jobs **cancelled**, not passed. Push run `50834256605`: Linux and Windows succeeded; macOS cancelled. PR run `50834267245`: Linux and Windows succeeded; macOS cancelled. Logs from all four successful jobs confirm the subtype visual-oracle test passed, 13 package-inspection tests passed, 185 unified foundation tests passed, and the private fixtures were checked out. The sanitized fourth-fixture summary includes 2 ordinary `CIMGroupLayer` and 12 `CIMSubtypeGroupLayer` instances, 108 group-child references, 130 resolved map-layer references, and zero unresolved references.

The importer branch's current PR head is now `9a2d6a8ee8d1081d5751600a19563091708a9525`, after documentation-only updates that record the new ordinary-group candidate. No push or pull-request workflow run is currently associated with this latest documentation head. Thus, the successful Linux/Windows evidence belongs to the earlier code/documentation head, and the macOS gate remains unverified. Run fresh push/PR CI at the current head before treating the full cross-platform gate as complete. PR #5 remains open, draft, and unmerged; host execution disabled; manifest permissions files-only.


### Cancelled macOS job retry initiated — 2026-12-21

A targeted retry was accepted for the previously cancelled macOS jobs in push run `50834256605` and PR run `50834267245`. At the latest poll, the PR run exposed a queued macOS retry (job `156894392754`) and a completed successful Linux job; the push run was pending but had not yet exposed its job list. Do not mark either full workflow successful until the rerun jobs are visible and complete. These retries remain attached to importer head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, not the newer documentation-only PR head `6ea11bcb866030e16768734e0e9c3781b98d6112`. The current PR head still has no associated push/PR workflow runs. The latest-head CI gate therefore remains open even if the older macOS retries pass.


## Ordinary CIMGroupLayer order confirmed by Temporal Resolution package — 2026-12-21

The user supplied the original `Temporal_resolution.ppkx` directly in this conversation (187,148,557 bytes). It was inspected locally without uploading the package to GitHub. The 7-Zip archive contains both `p20/Temporal_resolution.aprx` and `p30/Temporal_resolution.aprx`. Both representations identify the `Prey Lang` map and an expanded ordinary `CIMGroupLayer` named `Time series`.

In the ArcGIS Pro 2.9 XML representation, the Prey Lang map references the Time series group and its `CIMGroupLayer.Layers` array resolves in this exact order: (1) PS - Today 03-02-2026.tif; (2) PS - Suspicious road activity 02-02-2021.tif; (3) PS - Legal deforestation starts 04-29-2020.tif; (4) PS - Pre-deforestation 01-04-2020.tif. In the ArcGIS Pro 3.0 JSON representation, `Prey_Lang/New_Group_Layer.json` has `type=CIMGroupLayer`, `name=Time series`, and the same four ordered `layers` references. All four references resolve to the same four child layer names in the same order.

This is a same-package, same-map comparison against the tutorial's initial Contents-pane screenshot, which shows those four Time series children in that same top-to-bottom order. It establishes that for this ordinary CIMGroupLayer case, the serialized child array's ascending index order matches the displayed Contents-pane order. It is not a universal guarantee for every CIM collection or unsupported group subtype; retain type-aware handling and do not reverse the ordinary group array. The current graph analyzer already enumerates array indices and sorts direct child references by ascending index, so no production algorithm change is required for this case.

The package's raster and other data members were not extracted or inspected. Only the two embedded APRX project files and item metadata were read; no raw project content or connection details were emitted to CI or repository artifacts. This local source evidence is not yet a CI regression fixture because the full PPKX is too large for the fixture repository. Next: add a compact, sanitized regression fixture or test representation that exercises the ordinary-group array ordering without storing the full package; rerun CI on the updated PR head. Keep PR #5 draft/open/unmerged, host execution disabled, manifest permission files-only, and retain license-free inspection constraints.


## Ordinary CIMGroupLayer ordering regression coverage — 2026-12-21

A compact, sanitized synthetic APRX regression test has been added at importer commit `3eec5e54d81c6f411df47f7f97c710435cb39066`. It constructs a minimal ZIP-based APRX with one `CIMMap`, one ordinary `CIMGroupLayer`, and four child-layer references, then exercises the production `analyze_aprx_graph` parser and asserts that resolved direct children retain the serialized array's ascending index order. The test fixture uses neutral synthetic names and contains no source-package paths, connection details, raster data, object identifiers, or raw source CIM. It is a compact regression representation of the independently inspected same-project Esri tutorial oracle, not a copy of the 187 MB package.

The test addition does not change production ordering behavior. The exact-package evidence remains limited to the inspected ordinary-group example: ascending serialized child-array order matched the initial Contents-pane order for that map. Do not generalize this to every CIM collection or group subtype.

**Validation status after exact-head CI refresh:** At importer head `3452d8902fb067f02905dc7cb7711f1ddae9aa45`, push run `50839301021` completed successfully on macOS, Linux, and Windows; the ordinary-group regression test passed in all three jobs. PR run `50839313619` has successful Windows and Linux jobs; macOS remains queued, so the PR cross-platform gate remains open. All completed jobs checked out the private fixture repository. Three push artifacts and two PR artifacts were uploaded but have not been inspected. PR #5 remains open, draft, and unmerged; host execution disabled; manifest permission files-only; ArcGIS Pro/ArcPy/Esri-license dependencies remain excluded from the primary workflow.


### Response handoff requirement synchronized — 2026-12-21

The standing user requirement is to include a complete copy-ready continuation prompt at the end of every assistant response during active suite work, even when remaining in the same conversation. The prompt starts with a suggested `RustGIS ArcGIS Importer — ...` conversation title and a first-message prompt beginning `Refresh memory —`; it preserves the active task, repositories, branch/PR/head, verified progress, CI/artifact state, unresolved issues, mandatory constraints, documentation obligations, and next acceptance criterion. This is now explicit in `AGENTS.md` §8 and `DEVELOPMENT_WORKFLOW.md` §Conversation handoff and continuity.


### Latest exact-head CI refresh — importer 3452d890 — 2026-12-21

At importer head `3452d8902fb067f02905dc7cb7711f1ddae9aa45`, push run [50839301021](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50839301021) has completed successfully on macOS, Linux, and Windows. The ordinary-group regression test `test_ordinary_group_layer_children_follow_serialized_array_order` passed in all three push jobs. All three jobs checked out the private fixture repository. Three platform artifacts were uploaded (Linux, Windows, macOS); they have not yet been downloaded or inspected, so package integrity is not claimed.

PR run [50839313619](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50839313619) has successful Windows and Linux jobs; macOS remains queued at this update. The same ordinary-group regression test passed in both completed PR jobs, and both checked out the private fixtures. Two PR artifacts (Windows and Linux) were uploaded and have not yet been inspected. Keep the full PR cross-platform gate pending until macOS completes. PR #5 remains open, draft, and unmerged; branch `feature/license-free-aprx-inspection`; base `improvement/ppkx-inspection-coverage-report`; host execution disabled; manifest permissions files-only. No RustGIS installation, real-world conversion, or desktop visual acceptance was performed in this CI cycle.


### Exact-head APRX CI and artifact verification — 2026-12-21

- [x] Importer head `3452d8902fb067f02905dc7cb7711f1ddae9aa45`: exact-head push run `50839301021` passed Windows/Linux/macOS; exact-head PR run `50839313619` passed Windows/Linux/macOS.
- [x] Ordinary-group serialized-child-order regression passed in all six jobs; all six jobs checked out private fixtures.
- [x] Downloaded and inspected all three PR-run artifacts: Linux `17455171260`, macOS `17454293916`, Windows `17454194601`. Each contains one platform `.rgplugin`, 20 entries, expected APRX reader/graph/import-plan modules, and platform-specific binaries.
- [x] All 15 Python files in each artifact parsed successfully. All manifests target RustGIS `0.11.0` and request exactly `files` permission.
- [x] Targeted package scan found no fixture-repository name, known private fixture filenames, or token-shaped credential in packaged text/configuration. Windows text line endings are CRLF; Linux/macOS are LF.
- [ ] Desktop install/runtime acceptance in RustGIS v0.11.0, live native FileGDB catalog verification, real-world project conversion, and visual/fidelity review remain unperformed.
- [ ] PR #5 remains open/draft/unmerged pending subsequent acceptance gates and explicit user approval. Host execution disabled; no permission change.


## Exact-head ordinary-group regression CI and latest RustGIS release check — 2026-12-21

- [x] Reconcile importer PR #5 at exact head 07a968198745f5644c4872a2a5fbdb51762096fb, branch feature/license-free-aprx-inspection, base improvement/ppkx-inspection-coverage-report; PR remains open, draft, and unmerged.
- [x] PR workflow run [50922309140](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50922309140) passed Windows, macOS, and Linux at that exact head.
- [x] Each PR platform job checked out the private fixture repository and completed the unified plugin test suite (186 tests per platform). The ordinary-group regression test_ordinary_group_layer_children_follow_serialized_array_order passed on all three platforms; sanitized private-fixture summaries were emitted.
- [x] Downloaded and inspected all three PR-run artifacts: Windows 17488734051, macOS 17489419589, Linux 17490098857. Each outer ZIP and inner .rgplugin passed integrity checks; each inner package contains 20 entries, APRX reader/graph/planner modules, and 15 Python files that parse successfully. All manifests declare minimum RustGIS 0.11.0 and exactly files permission.
- [ ] Push run [50922304586](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50922304586) is not complete: Windows and Linux succeeded; macOS job 157193799203 remains queued. Its Windows/Linux artifacts are uploaded; do not claim the push workflow is fully green until macOS completes.
- [x] Checked latest published RustGIS release: v0.12.0, published 2026-12-21. Native Add Data package support was added, but the release/merged implementation explicitly reports ArcGIS project-document resources as dropped. Keep v0.11.0 as the current PR #5 compatibility target pending a deliberate v0.12.0 API review; do not infer user installation.
- [ ] Before any runtime reconstruction change, complete the v0.12.0 native plugin/API compatibility comparison and update the capability audit with source-level evidence.
- [ ] No desktop install, v0.12.0 runtime test, project reconstruction, or visual fidelity acceptance is claimed by this CI/release review.


### Push CI rerun completed — importer 07a968198 — 2026-12-22

- [x] Push workflow [50922304586](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50922304586) completed successfully at exact importer head `07a968198745f5644c4872a2a5fbdb51762096fb`.
- [x] Previously cancelled macOS job `157203519592` was rerun individually and passed; Windows job `157203521684` and Linux job `157203602409` also report success in the latest attempt.
- [x] Exact-head PR workflow `50922309140` was already green on all three platforms; its three platform artifacts were downloaded and structurally inspected as recorded above.
- [ ] Desktop installation/runtime acceptance, live native FileGDB catalog verification, real-world project conversion, and visual/fidelity review remain unperformed.
- [ ] PR #5 remains open, draft, and unmerged pending subsequent acceptance gates and explicit user approval. Host execution disabled; manifest permissions files-only.


## v0.12.0 API compatibility and exact-head CI gate — 2026-12-22

- [x] Compare RustGIS v0.11.0 and v0.12.0 plugin ABI, permission enum, plugin documentation, command surface, and relevant group/layer/project command implementations.
- [x] Confirm plugin ABI remains version 1 and permissions remain `edit`, `files`, and `network`; retain the importer's minimum RustGIS 0.11.0 and files-only permission.
- [x] Confirm the v0.11.0 reconstruction command subset remains present in v0.12.0: `map.import`, `layer.addData`, `group.add`, `group.move`, `group.set`, `group.scaleRange`, `group.setParent`, `layer.group`, `layer.move`, and `info.project`.
- [x] Record the boundary: v0.12.0 adds package-aware native Add Data; v0.11.0 refuses Esri packages; v0.12.0 adds contained datasets but drops ArcGIS project documents. This does not implement APRX reconstruction.
- [x] Close exact-head CI at importer head `7f79fde826438594d7be380ee50b6bea36b64ebe`: push run [51077145160](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51077145160) and PR run [51077161432](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51077161432) both completed successfully on Windows, Linux, and macOS. Latest PR attempt 5 jobs: macOS `157822480392`, Windows `157822483740`, Linux `157822579718`.
- [x] Confirm the planning-only schema version 1, schedule builder, and fake-host transaction runner already exist; tests cover empty reachable maps, one-map staging/save/import, stable IDs, nested groups, mixed outline order, injected failures, rollback, and budget preflight. These are test-only and do not enable real host execution.
- [ ] User explicitly approves the proposed `edit` + `files` permission, install-prompt explanation, and disposable-project desktop test plan. Until then, keep the packaged manifest files-only and execution disabled.
- [ ] Desktop install/runtime acceptance, live native FileGDB catalog verification, real-world project conversion, and visual/fidelity review remain unperformed. PR #5 remains open/draft/unmerged; host execution disabled; manifest permission files-only.


### Native reconstruction permission classification — 2026-12-22

- [x] Audit RustGIS v0.11.0 source for `map.new`, `map.activate`, `map.remove`, `layer.addData`, `group.add`, `group.setParent`, `map.save`, `map.import`, and `info.project` effect/permission behavior.
- [x] Confirm `map.activate`/`info.project` are view-only; `map.save` is files-only; mutation commands and their required files effects require the proposed `edit` + `files` manifest.
- [ ] User explicitly approves `edit` + `files`, acknowledges the process plugin is not sandboxed, and approves the disposable-project test plan. Until then, do not change the files-only manifest or enable execution.


### Nested group ordering oracle — 2026-12-22

- [x] Identify the Esri Utility Network tutorial's nested Contents-pane hierarchy `Water Utility Network` → `Dirty Areas` and five visible child names/order.
- [x] Add sanitized fixture test `test_utility_network_display_nested_group_order_matches_esri_tutorial` at importer commit `b63134cae05e7b6aee41c7c9379899d91d5153d5`; identify same-map parent/child pair, report fixed type buckets, require resolved direct children, and require consistent candidate signatures.
- [ ] Pass exact-head push and PR CI on macOS, Windows, and Linux with the private fixture checkout; inspect sanitized results before accepting the nested ordinary-group order.
- [ ] Do not change production ordering unless the visual oracle passes; if it fails or cannot resolve the candidate, keep nested interpretation provisional and investigate without exposing fixture details.


- [x] Refine nested-group candidate matching to normalize case, whitespace, and punctuation and report only sanitized target/parent label-match counts (importer commit `0522129b53f13fe6fe33cb52e4db5b4168962f08`).
- [ ] Review the new sanitized diagnostic counts; establish whether the tutorial hierarchy maps to parsed CIM group references before interpreting any order.


### Replacement nested parent-group oracle — 2026-12-22

- [x] Drop the Dirty Areas screenshot candidate after sanitized CI diagnostics found no matching map-layer reference in the fixture; do not infer utility-network internal structure.
- [x] Identify the initial-state Water Distribution Editor Contents-pane screenshot with eight direct children, including nested Structure Line.
- [x] Add `test_utility_network_display_nested_parent_group_order_matches_esri_tutorial` at importer commit `14300636327776d16cbb52dc4e0185c9c2d778cf`; compare the parent child order and require Structure Line to resolve as a group child.
- [ ] Pass exact-head push and PR CI on macOS, Windows, and Linux with the private fixture checkout; inspect sanitized result before accepting the parent-group order.
- [ ] Keep production nested-group ordering provisional until the oracle passes; do not generalize beyond the evidenced parent group and nested child type.


### Nested parent matcher refinement — 2026-12-22

- [x] Replace visible parent-label matching with parent-reference traversal from the already-verified Structure Line subtype child (importer commit `ef459d6dd997f0db10ac1ad475b2e7685e5cf207`).
- [ ] Review sanitized candidate counts and exact eight-child signature on macOS, Windows, and Linux before accepting nested parent ordering.


## Nested APRX group-order investigation — 2026-12-22

- [x] Re-read suite governance, importer README/status/design, and relevant package-inspection tests before continuing.
- [x] Reconcile the two prior exact-head runs: Linux push/PR failed the nested-parent candidate lookup; the completed push Windows job also failed that lookup. The push Windows job concluded with failure: the preserved importer test step passed, but the unified foundation test step failed on the same oracle.
- [x] Inspect sanitized diagnostics: two Structure Line candidates, zero candidate parents, zero complete parent child sets. Confirm this is parent identification failure, not ordering mismatch.
- [x] Inspect graph implementation: recursive parent references are emitted as `parent_layer_part` and `parent_layer_object_path`; do not change production graph or ordering without evidence.
- [ ] Validate the signature-based parent candidate test at importer head `d60ddce49a91aa3d625f076f787ee3ec2adcd068` on push and PR Windows/Linux/macOS with private fixtures checked out.
- [ ] Accept only the specific eight-child parent example if all platforms find one consistent, fully resolved child signature and its ascending order matches the initial Esri screenshot.
- [ ] Keep PR #5 open/draft/unmerged, host execution disabled, files-only manifest, and v0.11.0 minimum target. Do not claim installation, conversion, or desktop fidelity.


### Nested APRX parent-group oracle — diagnostic refinement — 2026-12-22

- [x] Reconcile exact-head importer push run [51151353469](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51151353469) and PR run [51151371750](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51151371750) at `cab5181e10351a0d40dc7a042a2d808242f7b4a8`: Linux failed the oracle, Windows passed, and macOS was queued at the last poll.
- [x] Inspect sanitized Linux result: two fully resolved eight-child candidate groups; all 16 child names present and unique within each candidate; all child objects are `CIMFeatureLayer`; no expected screenshot labels matched; Structure Line was not recognized as a group child. This is candidate identity/name mapping failure, not an ordering mismatch.
- [x] Add aggregate-only map-name, target-parent-label, target-map candidate, and direct CIM field-presence diagnostics at importer commit `ebc8e7822d881d9e78ce6a69be3a512b74fe5af0`.
- [ ] Pass exact-head push and PR CI for `ebc8e7822d881d9e78ce6a69be3a512b74fe5af0` on macOS, Windows, and Linux with private fixtures checked out; inspect only sanitized aggregate output.
- [ ] Establish whether the target map/group is absent from the current candidate sets or the visible labels are stored in another CIM field. Do not relax the eight-label screenshot sequence or change production ordering until the correct visual-oracle group is identified and its serialized order is compared.
- [ ] Keep PR #5 open/draft/unmerged, host execution disabled, manifest files-only, and RustGIS minimum target v0.11.0. Do not claim desktop installation, real-world conversion, or visual fidelity.


### Nested APRX visual oracle — map identity follow-up — 2026-12-22

- [x] Inspect exact-head Linux push run [51153384769](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51153384769) and PR run [51153397423](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51153397423) at importer head `ebc8e7822d881d9e78ce6a69be3a512b74fe5af0`.
- [x] Confirm two map names are present but neither matches the assumed `Utility Network Display` CIM map name; zero of 14 group candidates belongs to that assumed map-name identity.
- [x] Confirm two eight-child candidate groups are fully resolved, with eight unique child names each; zero expected screenshot labels match; all 16 children are `CIMFeatureLayer`; no Structure Line group child is identified.
- [x] Confirm tested child object fields `name`, `description`, and `uri` are present, while tested alternative display-name fields are absent. No raw values emitted.
- [x] Add aggregate-only map/group field-presence and child label-value comparison diagnostics at importer commit `5ac74d34ae4438a568f78babf61a61865220c2e6`.
- [ ] Pass exact-head CI for `5ac74d34ae4438a568f78babf61a61865220c2e6` on Windows, Linux, and macOS with private fixtures checked out; inspect sanitized output.
- [ ] Establish the actual CIM map identity and visible-label representation before selecting the parent group. Do not weaken the eight-label screenshot oracle or change production ordering.

### Nested APRX label search — 2026-12-22

- [x] Reconcile exact-head push run [51154242991](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51154242991) and PR run [51154253953](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51154253953) at importer docs head `70c1769dfedf0a40b3af63e76b58712337417776`: Windows passed, Linux failed the candidate-identity oracle, and macOS was queued at the last poll.
- [x] Inspect both Linux logs: identical aggregate diagnostics show 14 group candidates, two fully resolved eight-child candidates, zero expected screenshot labels in tested child `name`/`description`/`uri` fields, and no proven target map/group. This is not an ordering mismatch.
- [x] Extend test-only diagnostics at importer commit `fe4542be1ccaba5f3d517410a9b43401ecd00730` to search all CIM nodes and count exact/substring screenshot-label matches by CIM type and selected textual field. No source values or raw CIM are emitted.
- [ ] Pass exact-head importer push and PR CI on Windows, Linux, and macOS with the private fixture checkout; inspect the all-node label-match aggregates.
- [ ] If expected labels appear on other CIM node types, trace their relationship to the actual map/group references without printing private values. If they do not appear, reassess the screenshot-to-package evidence before further parser changes.
- [ ] Keep the eight-label screenshot order unchanged, nested ordering provisional, production graph/order unchanged, PR #5 open/draft/unmerged, host execution disabled, manifest files-only, and RustGIS minimum target v0.11.0.

### Mixed CIM layer labels and map-reference trace — 2026-12-22

- [x] Inspect exact-head CI for `30b8c639a157ae52c346fedad6edc59299d14362`: Windows passed; Linux push/PR and macOS push failed the candidate-identification assertion; PR macOS remained in progress at last poll.
- [x] Confirm all eight screenshot labels exist in the parsed CIM graph, represented by mixed types: `CIMVectorTileLayer`, `CIMUtilityNetworkLayer`, `CIMSubtypeGroupLayer`, and `CIMGroupLayer`. The earlier feature-layer-only candidate assumption was too narrow.
- [x] Add sanitized map-reference relationship diagnostics in importer commit `cad6211ea85edfa780cc2427321862afaa2deca1`: label counts by layer type, parent-presence counts, and order-path depths.
- [ ] Inspect exact-head push/PR CI after documentation commits and review the map-reference aggregates.
- [ ] Establish whether the eight references share one parent and determine their serialized order before changing graph traversal or accepting the screenshot oracle.
- [ ] Keep PR #5 open/draft/unmerged, host execution disabled, manifest files-only, and RustGIS minimum target v0.11.0.


### Nested APRX parent oracle — map-reference relationship findings — 2026-12-22

- [x] Reconcile exact-head importer CI for documentation head 59cda1571bfc66709eb0062c51272a7e47a13568: Linux push and Linux/macOS PR jobs failed the existing parent-candidate assertion; PR Windows passed; push macOS was queued at last poll. These are oracle-identification failures, not ordering mismatches.
- [x] Inspect sanitized map-reference counts: all eight screenshot labels occur twice as map-layer references across the captured maps; their types are heterogeneous (CIMVectorTileLayer, CIMUtilityNetworkLayer, CIMSubtypeGroupLayer, CIMGroupLayer). Overall map references: 22 map-root and 108 with parents; order-path depths 1 and 2 respectively.
- [x] Add test-only parent type/direct-child-count/expected-label-coverage diagnostics in importer commit 215012c2b0ab9bee2f7983002fa2a2b71850da71. No production graph or ordering behavior changed.
- [ ] Inspect exact-head push and PR CI for commit 215012c2b0ab9bee2f7983002fa2a2b71850da71; determine whether the expected labels share a common parent and whether that parent has additional direct children.
- [ ] Do not change production traversal or ordering until parent relationships and the actual serialized sibling sequence are established. Keep the eight-label screenshot oracle provisional.
- [ ] Keep PR #5 open/draft/unmerged, host execution disabled, manifest files-only, and RustGIS minimum target v0.11.0.


**Exact-head CI refresh — 2026-12-22:** Importer PR #5 now points to head 7f297bb361bb04a9683edf1b2c45ca6929a139ee (base c8051710226c304f7da41c01767eb552f5ffcbd6). Push run 51161286937 and PR run 51161296953 were created for that exact head. At the latest poll, push Windows/Linux were in progress and macOS queued; all three PR platform jobs were in progress. Do not mark this diagnostic gate complete until all jobs finish and the sanitized parent-coverage output is inspected.


### Per-label parent-presence refinement — 2026-12-22

- [x] Reconcile exact-head CI at 7f297bb361bb04a9683edf1b2c45ca6929a139ee: Linux push and Linux/macOS PR failed the existing parent-candidate assertion; Windows passed. Parent-coverage counters were empty for all eight expected labels despite 108 total map references having parents.
- [x] Add test-only per-expected-label parent-presence and order-depth counters in importer commit d45aaeb8f47887b1ee1bee70568e6622f85e95cc.
- [ ] Inspect Linux output from exact-head push run 51162209568 and PR run 51162220337. Do not conclude expected labels are map-root until per-label counts confirm it.
- [ ] Establish the actual parent relationship and serialized sibling sequence before changing production traversal or accepting nested order.


## Nested APRX parent relationship investigation — 2026-12-22

- [x] Exact-head per-label diagnostics distinguish root references from failed parent-node joins.
- [x] Evidence at importer head `b20ec796c098c17c976ceb35385d8e03b80a4a43`: all eight tutorial labels have 0 parented and 2 map-root occurrences each, at order depth 1.
- [x] Confirm that two other eight-child groups are false candidates; do not use them as ordering evidence.
- [ ] Inspect exact-head CI for test-only parent-label search commit `50626c42a0cda7a079fcff58cbf252a18af9d803`.
- [ ] Identify whether the parent label/relationship lives in a CIM structure outside the current map-layer reference traversal, or whether the screenshot and fixture do not correspond.
- [ ] Only after parent identity and direct children are established, test serialized sibling order; do not change production ordering from the current evidence.

PR #5 remains open, draft, and unmerged. No production parser/ordering change, permission escalation, RustGIS installation, or desktop acceptance is authorized or claimed.



### Nested APRX parent-label search follow-up — 2026-12-22

- [x] Run the recursive sanitized parent-label search at importer head `20ed5d8a83bd65128e4dd8174c5cbefed9b7926e`; Linux push/PR diagnostics show two matches in `CIMMap.name`, with additional aggregate matches in other node types/fields.
- [x] Reconcile with per-label evidence: all eight tutorial labels are map-root references twice each at depth 1; group-layer reference names do not match the visible parent label.
- [ ] Confirm whether the visible `Water Distribution Editor` row is the map heading rather than a group layer, using the tutorial screenshot/source context.
- [ ] Add a sanitized per-map ordered root-reference signature and compare it with the eight-label tutorial sequence.
- [ ] Reframe or retire the nested-group oracle only after map identity and serialized root order are confirmed; no production traversal/order changes before then.

Exact-head push run [51163249077](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51163249077) and PR run [51163260558](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51163260558) had Linux nested-oracle failures; macOS was queued and Windows was in progress at the inspection checkpoint. This is a test-oracle/parent-identification issue, not evidence of an order mismatch. PR #5 remains open/draft/unmerged; files-only manifest and disabled host execution remain mandatory.


### APRX map-root parent identity and ordered sibling oracle — 2026-12-22

Importer follow-up commit [558948d617923a668b8d6934952ef0006254c552](https://github.com/kraroed/rustgis-arcgis-import/commit/558948d617923a668b8d6934952ef0006254c552) replaces the failed nested-group assumption with a test-only map-root oracle. It requires an exact normalized `CIMMap.name` match for the visible heading, all eight tutorial labels exactly once per matching map, resolved depth-1/root references, and the expected serialized sibling sequence. The production APRX graph and ordering code are unchanged.

The prior exact-head runs 51163249077 (push) and 51163260558 (PR) found two CIMMap-name substring matches and all eight labels as map-root references twice each. Linux failed the old group-candidate assertion. Windows' raw log also contained the same failing unittest, but the job was reported successful because PowerShell did not propagate the test process's nonzero exit code; the unified test step now uses Bash on Windows. macOS was cancelled. The new exact-head push/PR CI is the acceptance gate; do not claim the map-root interpretation or ordering until the new oracle passes on all three platforms.

Keep Temporal Resolution ordinary CIMGroupLayer ordering and Structure Line subtype ordering as independent evidence. Keep PR #5 open/draft/unmerged, host execution disabled, and the importer manifest files-only.


#### Exact-head CI started for map-root oracle — 2026-12-22

Importer head `558948d617923a668b8d6934952ef0006254c552` has exact-head push run [51164809426](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51164809426) (pending) and PR run [51164821016](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51164821016) (queued; Linux and Windows jobs running, macOS queued at latest poll). The test step uses Bash to ensure Windows propagates unittest failures. Do not mark the map-root relationship or serialized order accepted until the new sanitized oracle passes on all three platforms.


### APRX tutorial map heading and map-root ordering — 2026-12-22

- [x] Confirm the official Esri Contents-pane semantics: the published tutorial screenshot shows **Water Distribution Editor** with the map icon at the Contents-pane root and layer entries beneath it; it is not a group-layer row. Source: [Configure a map for ArcGIS Utility Network](https://learn.arcgis.com/en/projects/configure-a-map-for-arcgis-utility-network/) and [Contents-pane screenshot](https://learn.arcgis.com/en/projects/configure-a-map-for-arcgis-utility-network/GUID-08C922B4-79E4-4624-B8EA-C9C0328BDEC1-web.png).
- [x] Replace the incorrect nested-group test assumption with a test-only exact map-name/root-order oracle at importer head `558948d617923a668b8d6934952ef0006254c552`; production graph and ordering code unchanged.
- [x] Verify all eight expected tutorial labels exactly once in each of two matching maps, resolved at map root/depth 1, with serialized order matching the documented sequence in both maps.
- [x] Inspect sanitized Linux output: 2 exact map-name matches; 65 map-layer references per map; all eight expected labels twice total; 2/2 matching maps complete, root-resolved, and in expected order.
- [x] Reconcile exact-head push run [51164809426](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51164809426) and PR run [51164821016](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51164821016): Linux, Windows, and macOS passed in both workflows; Linux ran 187 tests successfully.
- [x] Preserve separate Temporal Resolution ordinary `CIMGroupLayer` and Structure Line subtype ordering evidence; do not generalize the map-root result to other CIM collections.
- [x] Keep PR #5 open/draft/unmerged, host execution disabled, manifest permissions files-only, and RustGIS minimum target v0.11.0.
- [ ] Continue with the next independent ordering/fidelity acceptance criterion; no production order change is justified by this investigation.
- [ ] Do not claim desktop installation, real-world project reconstruction, or visual-fidelity acceptance until separately tested.


### CIMMap drawing-order direction correction — 2026-12-22

- [x] Review the Esri `CIMMap` class contract: the map contains an ordered layer list and each layer draws on top of its preceding layers; the `CIMMap.Layers` property is the layer-repository-path array.
- [x] Confirm the Contents pane's Drawing Order tab is top-to-bottom, with layers at the top drawing above those below.
- [x] Identify that the prior map-root oracle compared ascending serialized indices directly with the top-to-bottom tutorial sequence, conflating serialized list order with visual order.
- [x] Correct the test-only map-root oracle to compare the reverse of ascending `CIMMap.layers` indices with the screenshot's top-to-bottom sequence. Importer commit: `596e8b5fc7bccf416e6f0587276d673d8ead43af`.
- [x] Update importer README, status, and reconstruction design to supersede the prior direct-equality interpretation. No production graph, parser, planner, or execution behavior changed.
- [ ] Run exact-head push and PR CI on Linux, Windows, and macOS; inspect sanitized oracle output and confirm both matching maps pass the corrected reverse-order comparison.

Exact-head CI is now registered: push run [51196940899](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51196940899) had all three jobs in progress at inspection; PR run [51196951831](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51196951831) had Linux/Windows in progress and macOS queued. These are pending, not passes.
- [ ] If the corrected oracle fails, keep map-root visual order unaccepted and investigate the fixture/API mapping; do not weaken the assertion or change production ordering to force a pass.
- [x] Keep ordinary Temporal Resolution `CIMGroupLayer` and Structure Line subtype-group evidence separate; the `CIMMap` API contract does not define their child-array direction.
- [x] Keep PR #5 open/draft/unmerged, host execution disabled, manifest permissions files-only, and RustGIS minimum target v0.11.0.

Sources: [Esri CIMMap class remarks](https://pro.arcgis.com/en/pro-app/3.4/sdk/api-reference/topic2824.html), [CIMMap.Layers property](https://pro.arcgis.com/en/pro-app/3.4/sdk/api-reference/topic2825.html), and [Contents pane drawing-order semantics](https://doc.esri.com/en/arcgis-pro/latest/help/mapping/map-authoring/contents-pane.html).


### CIMMap serialized-order direction — conservative interpretation — 2026-12-22

- [x] Review the Esri `CIMMap` class remarks, `CIMMap.Layers` property description, Contents-pane drawing-order documentation, and the actual published tutorial screenshot.
- [x] Determine that the public property description identifies an array of layer repository paths but does not explicitly map ascending serialized indices to the top-to-bottom Contents-pane sequence. Do not infer a universal serialized direction from the class remarks alone.
- [x] Supersede the interim reverse-order test change. The fixture-specific test retains its observed ascending serialized sequence match; this is evidence for that exact tutorial package only, not a universal CIMMap direction rule.
- [x] Update the read-only preview to report `serialized_order_preserved` and `map_layer_array_visual_direction: unverified` for arbitrary projects. Production parser, graph traversal, planner sorting, and host execution remain unchanged.
- [x] Update importer README, PROTOTYPE_STATUS.md, NATIVE_APRX_RECONSTRUCTION_DESIGN.md, and preview/test regressions. Importer head: `5dfd110e5208c8ce50d71ba3bcd36fd01ad92e6a`.
- [ ] Complete exact-head PR CI on Linux, Windows, and macOS and inspect sanitized fixture-oracle output. Push run [51197350800](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197350800) had Linux/Windows in progress and macOS queued; PR run [51197359753](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197359753) had all three platform jobs in progress.
- [ ] Obtain explicit source evidence mapping `CIMMap.Layers` serialized indices to Contents-pane direction before replacing the conservative unverified status.
- [x] Keep ordinary Temporal Resolution `CIMGroupLayer` and Structure Line subtype-group evidence separate. Keep PR #5 open/draft/unmerged, host execution disabled, manifest permissions files-only, and RustGIS minimum target v0.11.0.



### Latest exact-head CI — conservative CIMMap direction update — 2026-12-22

Importer head `07358025a4043e395a1b4013ea6fa27d24cb7678` includes the preview direction disclosure and current design/status corrections. PR #5 remains open, draft, and unmerged; base is `c8051710226c304f7da41c01767eb552f5ffcbd6`.

- Push run [51197754407](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197754407): Linux, Windows, and macOS jobs were in progress at the latest inspection. Linux and macOS were checking out private fixtures; Windows was still at repository checkout.
- PR run [51197764551](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197764551): all three platform jobs were queued at the latest inspection.
- No test result or artifact from this head is accepted yet. The preceding `596e8b5` reversal attempt and `5dfd110` intermediate head are superseded; only exact-head runs for `07358025` can validate the current source and docs.
- The next gate is exact-head push and PR CI on all three platforms, including execution of the fixture-specific map-root oracle and the new preview-contract regression. The arbitrary-project map-array visual direction remains `unverified`.



### Map-root ordering acceptance and nested-parent oracle retirement — 2026-12-23

Importer branch `feature/license-free-aprx-inspection` remains at exact head `07358025a4043e395a1b4013ea6fa27d24cb7678`; PR #5 remains open, draft, and unmerged against base `c8051710226c304f7da41c01767eb552f5ffcbd6`.

- [x] Exact-head push run [51197754407](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197754407) passed Linux, Windows, and macOS.
- [x] Sanitized map-root oracle output matched on all three push jobs: 2 exact map-name matches; 65 map-layer references per map; all eight expected labels exactly once per map; all expected references resolved at map root/depth 1; both maps matched the fixture's expected ascending serialized sequence.
- [x] Exact-head PR run [51197764551](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197764551) passed Linux and Windows. Its initial macOS job was cancelled before completing; the single-job retry `159219187094` is queued. This is an incomplete PR gate, not a macOS test failure.
- [x] Inspect all three push artifacts: each contains one platform `.rgplugin`; each inner package has 20 entries and 15 Python files that compile; manifests have ABI 1, minimum RustGIS 0.11.0, process runtime, and `files`-only permissions; all 18 common non-binary files match across platform packages after line-ending normalization. No fixture-specific strings were found in the package contents.
- [x] Retire the earlier nested-parent oracle candidate at importer commit `ef459d6dd997f0db10ac1ad475b2e7685e5cf207` as an acceptance path. The later map-root oracle established that `Water Distribution Editor` is the map heading (`CIMMap`), not a `CIMGroupLayer`; all eight screenshot entries are map-root references. The nested-parent test is not present in the current importer head and must not remain a pending gate.
- [x] Preserve the two independent nested collection oracles: ordinary Temporal Resolution `Time series` (`CIMGroupLayer`) and Utility Network Display `Structure Line` (`CIMSubtypeGroupLayer`). Neither establishes universal direction for other group collections.
- [ ] Complete the PR macOS retry for run `51197764551`; only mark PR acceptance complete after the retry succeeds.
- [ ] Keep generic `CIMMap.Layers` visual direction and generic `CIMGroupLayer.Layers` direction explicitly unverified unless a new same-map source screenshot/package comparison establishes them. Do not change production ordering from this fixture-specific result.
- [ ] Continue with a separate, independently grounded nested-group visual oracle only if its screenshot can be inspected and its exact package can be tied to the same map/group. Do not accept a candidate based only on tutorial prose or an inaccessible screenshot.
- [x] Keep PR #5 open/draft/unmerged, host execution disabled, manifest permissions files-only, and RustGIS minimum target v0.11.0.

