# PROJECT_SCOPE.md
# RustGIS ArcGIS Interoperability Suite

**Status:** Approved baseline scope with an approved RustGIS core-capability extension  
**Last updated:** 2026-12-18  
**Authority:** This file is the single source of truth for suite-wide scope, milestones, acceptance gates, and compatibility governance.

## 1. Mission

Build a high-fidelity ArcGIS-to-RustGIS interoperability suite that makes ArcGIS data, projects, styles, layouts, and packages usable as native RustGIS resources wherever technically supported.

The long-term user-facing product is **ArcGIS Import**: one unified, installable RustGIS plugin with one user-facing tab and a collection of focused conversion tools.

**License-free interoperability is a non-negotiable product requirement.** The primary RustGIS ArcGIS Import workflows, including APRX/PPKX inspection and conversion, must operate without ArcGIS Pro, ArcPy, an ArcGIS Pro SDK installation, or an Esri license. A core purpose of RustGIS is to make GIS tools and interoperability available to people who cannot afford or access Esri software. Do not make Esri software a required, bundled, downloaded, or silently invoked dependency. Prefer native, independently implemented parsers for documented or carefully reverse-engineered file structures, with explicit version coverage, safety limits, and fidelity reporting. Optional external comparison by maintainers must never be a product or user acceptance prerequisite.

This is primarily a plugin project for the RustGIS desktop application. An explicit exception was approved on 2026-12-18: when a verified native RustGIS limitation prevents faithful ArcGIS conversion, narrowly scoped changes may be developed in the user's existing fork at https://github.com/kraroed/RustGIS and proposed upstream. The plugin must continue to use supported extension points; the fork is not a reason to duplicate native functionality.

## 2. Product structure: one plugin, multiple modules

### 2.1 User experience

The only user-facing plugin tab is **ArcGIS Import**. Organize its workflows into these sections:

#### Projects & Data
- **Import ArcGIS Project Package** — import `.ppkx` packages.
- Treat package import as a dedicated workflow: packages may contain multiple resource types, data sources, styles, layouts, metadata, and dependencies.
- Inspect package contents before conversion; identify supported, unsupported, missing, and external dependencies.
- Convert supported contents into RustGIS resources and produce a package-level report.

#### Layouts
- **Import ArcGIS Layout** — import `.pagx` layouts.
- Import layouts contained in `.aprx` projects.
- Support appropriate `.mxd` layout migrations where source structure and RustGIS capabilities permit.
- Preserve page dimensions, map frames, extents, map surrounds, text, graphics, symbols, and placement to the extent supported by RustGIS.
- Report every unsupported or approximated element.

#### Styles & Symbols
- **Import ArcGIS Style Library** — convert `.stylx` style libraries.
- Preserve point, line, polygon, picture-marker, fill, stroke, color, size, rotation, and other supported symbol properties.
- Convert to native RustGIS styles where possible; document any fidelity loss or approximation.

#### Conversion Utilities
- Conversion reports.
- Unsupported-content and approximation warnings.
- Import history.
- Source and destination summaries.
- Validation and preflight results.
- Progress, cancellation, and actionable error details.

### 2.2 Internal architecture

- One plugin package, one plugin registration/entry point, and one user-facing ArcGIS Import tab.
- Separate, independently testable conversion modules for package, layout, style, and future import workflows.
- Shared services for source inspection, validation, path handling, progress, cancellation, diagnostics, logging, and report generation.
- Each tool retains an appropriate workflow, source selection, conversion options, and destination handling.
- Avoid duplicate UI and conversion infrastructure across modules.
- Keep module boundaries clear so that one workflow's special handling does not make unrelated workflows fragile.

### 2.3 Consolidation strategy

Preserve existing converter repositories as development histories and source references. Consolidate their working implementations into the unified plugin through controlled extraction, adaptation, and integration.

Do not rewrite a functioning converter from scratch merely to achieve a unified package. First inventory its code, dependencies, tests, user-visible behavior, and known limitations. Preserve functionality and regression-test it during consolidation.

The unified plugin becomes the installable product. The individual repositories are not to be presented as three separate user-installed tabs or packages once consolidation is complete. Their archival/reference status and any future maintenance policy must be documented before changing or archiving them.

## 3. Accepted format scope

| Format | Scope and intended handling |
|---|---|
| `.gdb` | ArcGIS File Geodatabase data inspection and import/conversion, subject to RustGIS/GDAL capability audit and format limitations. |
| `.shp` | Compatibility only. RustGIS already accepts Shapefile input; do not create a duplicate base Shapefile importer. Audit whether any missing ArcGIS-specific metadata or fidelity enhancement is justified. |
| `.lyr` | ArcGIS layer-file migration where the source version/content can be parsed; convert supported data references and renderer/symbology properties. |
| `.lyrx` | ArcGIS Pro layer-file migration, including supported renderers, labeling, symbol layers, and data references. |
| `.mxd` | Supported ArcMap map-document migration; preserve supported maps, layers, data sources, symbology, and layouts, with explicit warnings for unsupported content. |
| `.aprx` | ArcGIS Pro project migration, including supported maps, layers, layouts, styles, and data references. |
| `.pagx` | ArcGIS Pro layout import and conversion. |
| `.stylx` | ArcGIS style-library conversion to native RustGIS styles. |
| `.ppkx` | ArcGIS Pro project-package extraction and conversion of supported contained resources and dependencies. |

Format support is not a blanket promise of complete fidelity. Exact support is determined by source version, content type, RustGIS APIs, dependencies, and successful test evidence. The plugin must state the actual support level and limitations.

## 4. Native RustGIS capability audit — mandatory

Before implementing any format reader, writer, renderer, project feature, or UI workflow:

1. Inspect the current RustGIS source, public APIs, plugin SDK/registry, existing readers/writers, project model, style model, layout model, and UI extension points.
2. Record which required capabilities already exist, which are partial, and which are missing.
3. Reuse existing RustGIS functionality wherever possible.
4. Do not duplicate a native reader/writer or recreate application functionality in the plugin.
5. Implement only the missing ArcGIS-specific parsing, mapping, conversion, metadata preservation, or fidelity enhancement.
6. Distinguish an existing format reader from complete ArcGIS workflow support. For example, accepting Shapefile input does not by itself prove support for ArcGIS layer definitions, renderers, or metadata.
7. Record source references and test evidence for every capability conclusion.

**Audit status:** In progress. Preliminary native-capability and converter findings are recorded in [NATIVE_CAPABILITY_AUDIT.md](NATIVE_CAPABILITY_AUDIT.md). The full API/schema audit and unified runtime decision remain pending. Do not treat dependency declarations or unverified assumptions as proof of working application capability.

## 5. Conversion fidelity and safe degradation

The suite must maximize preservation of:

- Coordinate reference systems, authority identifiers, and original WKT when available.
- Geometry types and dimensionality, including Z/M and complex/curved geometries where supported.
- Feature attributes, field types, nullability, aliases, constraints, and relevant metadata.
- Attribute domains, coded/range values, subtypes, relationship classes, and other geodatabase structures where feasible.
- Layer order, visibility, grouping, scale ranges, definition queries, renderers, labels, and symbol properties.
- Project maps, map extents, layouts, page properties, map frames, text, graphics, map surrounds, and resource dependencies.
- Package manifests, internal paths, relative references, and dependency relationships.

When exact preservation is not possible:

- Use the closest safe native RustGIS representation only when semantics remain understandable.
- Never silently discard data, styling, layout elements, metadata, or dependencies.
- Emit a specific warning identifying the source item, unsupported property, chosen fallback (if any), and likely impact.
- Distinguish preserved, converted, approximated, skipped, missing, and failed content in reports.
- Keep original source files unchanged.
- Avoid destructive overwrite by default; require explicit confirmation and provide a recoverable backup when replacement is supported.

## 6. Shared architecture and engineering standards

- Idiomatic, modular, documented Rust compatible with the supported RustGIS plugin API.
- One stable plugin entry point and unified tab; modular tool pages/panels or sections within that tab.
- Separate source adapters/parsers from normalized intermediate representations and RustGIS output adapters.
- Prefer a shared intermediate representation for reusable ArcGIS concepts, but do not force unrelated resource types into an unsuitable abstraction.
- Shared validation, preflight, progress reporting, cancellation, structured diagnostics, logging, and conversion reports.
- Deterministic conversion behavior where possible.
- Clear errors with source path, resource identity, failure stage, and practical next action.
- No silent data loss and no unverified success claims.
- Avoid unnecessary dependencies; document external libraries, GDAL requirements, licensing, and platform constraints.
- Keep user workflows integrated and familiar to RustGIS. Avoid disconnected or confusing popups when a coherent in-plugin workflow is feasible.
- Do not modify RustGIS for convenience or as a shortcut. The approved exception permits only documented, evidence-backed core changes that are necessary to preserve ArcGIS interoperability and are maintained in the user's existing fork, with upstream contribution considered.

## 7. Milestones and phase gates

Milestones are quality-driven, not deadline-driven. A phase is not complete merely because code compiles or a plugin installs.

### M1 — Shared interoperability foundation
- [ ] Audit RustGIS plugin APIs, native capabilities, data/project/style/layout models, and UI extension points.
- [ ] Establish unified plugin skeleton and ArcGIS Import tab.
- [ ] Define module boundaries, shared services, normalized conversion/report model, and error taxonomy.
- [ ] Define test fixtures, representative source files, and fidelity acceptance criteria.
- [ ] Record capability matrix with source references and confidence/evidence.

### M2 — Geodatabase and vector data
- [ ] Audit and implement only missing `.gdb` import/conversion functionality.
- [ ] Validate schema, CRS, geometry, dimensionality, attributes, and supported geodatabase semantics.
- [ ] Document Shapefile compatibility and any justified ArcGIS-specific enhancements without duplicating the native reader.
- [ ] Test representative real-world datasets, including unsupported/edge cases.

### M3 — Layer files and symbology
- [ ] Integrate `.lyr` and `.lyrx` migration workflows where feasible.
- [ ] Complete the approved RustGIS saved-style symbol-layer capability: persist and apply stacked fill layers, line strokes, picture elements, and level behavior; preserve backward compatibility and capability declarations.
- [ ] Preserve supported renderers, labels, symbol layers, picture markers, and data references.
- [ ] Reuse and consolidate the existing Style Converter implementation.
- [ ] Regression-test point, line, and polygon symbol fidelity, including picture-marker imagery and color behavior.

### M4 — Map documents and ArcGIS Pro projects
- [ ] Assess and implement supported `.mxd` and `.aprx` migration workflows.
- [ ] Map supported maps, layers, data sources, renderers, labels, and project settings.
- [ ] Report unsupported or approximated content explicitly.
- [ ] Test representative real-world documents and projects.

### M5 — Layout conversion
- [ ] Integrate the existing Layout Converter implementation.
- [x] First-pass PAGX-to-editable-RGISLAYOUT conversion exists in [rustgis-arcgis-layout-importer](https://github.com/kraroed/rustgis-arcgis-layout-importer) and is included in the unified plugin's layout helper.
- [ ] Validate real-world PAGX import and rendered layout in RustGIS on Windows. Existing automated tests cover the CIM-to-native conversion pipeline; the supplied PAGX was inspected, but desktop rendering acceptance is still pending.
- [ ] Extend beyond the first-pass subset: current support includes page dimensions, map frames, selected camera coordinate systems, simple axis-aligned rectangles, text, legends, scale lines, and embedded PNG/JPEG pictures. Unsupported graphics (including non-rectangular polygons/holes), external or unresolved pictures, advanced symbol effects, and ArcGIS dynamic text require warnings/manual review.
- [ ] Complete APRX/MXD layout extraction through the suite's license-free project parsers and existing CIM-to-native layout converter. No ArcGIS Pro, ArcPy, SDK, or Esri license may be required.
- [ ] Support `.pagx` and layouts extracted from supported `.aprx`/ `.mxd` sources.
- [ ] Preserve supported page, map-frame, text, graphic, legend, scale, north-arrow, and placement properties.
- [ ] Test real-world layouts and document fidelity limits.

### M6 — Project packages and dependency extraction
- [ ] Integrate the `.ppkx` importer as its own package-aware workflow.
- [ ] Inspect package manifest and contents before conversion.
- [ ] Resolve internal paths and identify missing/external dependencies.
- [ ] Convert supported contained data, maps, layers, styles, and layouts through the appropriate modules.
- [ ] Produce package-level summaries and item-level conversion reports.
- [ ] Test real-world packages with mixed resource types and missing dependencies.

### M7 — Consolidation, fidelity, and production readiness
- [ ] Complete consolidation of all approved modules into the single ArcGIS Import plugin package.
- [ ] Verify one user-facing tab and coherent workflows for each tool.
- [ ] Preserve converter functionality and pass regression tests against pre-consolidation behavior.
- [ ] Run cross-platform/build/CI checks supported by RustGIS.
- [ ] Complete representative real-world conversion and fidelity tests.
- [ ] Publish clear support matrix, known limitations, installation guidance, and release notes.
- [ ] Establish archival/reference policy for individual converter repositories.

## 8. Mandatory phase acceptance gate

Every milestone/phase must pass all applicable checks before the next phase is treated as underway:

1. Build and automated tests pass.
2. Plugin installs successfully into the target RustGIS version.
3. User launches and exercises the workflow in the actual RustGIS application.
4. At least one representative real-world source is converted.
5. Output is opened/inspected in RustGIS and checked against the source.
6. Unsupported content and warnings are verified.
7. Regression tests pass for previously working workflows.
8. Documentation, support status, and this scope file are updated.

Record actual results. Never claim installation, conversion, fidelity, or compatibility testing unless performed and confirmed.

## 9. RustGIS release compatibility policy

RustGIS releases frequently (approximately weekly). Review new releases on a weekly development cadence and whenever a release affects plugin APIs, data models, dependencies, or behavior.

For each review:

- Record RustGIS version, release date, and source/release reference.
- Review relevant code/API/dependency changes.
- Identify impact on the unified plugin and each affected module.
- Decide whether no action, compatibility updates, or regression testing is required.
- Do not modify a plugin solely because RustGIS has a new version; first assess actual impact.
- Re-test every affected workflow after a relevant change.

### Baseline record

| Field | Baseline |
|---|---|
| Latest published RustGIS release | 0.12.0 (2026-12-21) |
| PR #5 minimum-version compatibility target | 0.11.0 |
| Latest compatibility review | 2026-12-22 |
| Compatibility status | Published latest is v0.12.0; ArcGIS Import PR #5 intentionally remains minimum RustGIS 0.11.0. Plugin ABI v1 and the inspected reconstruction command subset are unchanged across tags; v0.12.0 native package Add Data drops project documents. Source-level review only; no v0.12 desktop/runtime test |
| Latest release source reviewed | `opengeos/RustGIS` v0.12.0 tag `143e916b667f8c49f614f86204360d83e338fac5` |
| Native ArcGIS package capability | Published in v0.12.0; adds contained datasets but drops APRX/MAPX/LYRX/PAGX/MXD/LYR project documents; see `NATIVE_CAPABILITY_AUDIT.md` |
| Review cadence | Weekly |
| Deadline policy | No fixed deadlines; quality and phase gates govern progress |



### Compatibility review update (2026-12-18)

The latest published upstream release remains `v0.11.0` (2026-12-14; tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`). Current upstream `main` is `dc0e4ed05df23cb7f6810e356d76301b2c83e7e6` (2026-12-20T01:50:12Z), which is source-head evidence only and not a published release. Current main retains native desktop Add Data support for ArcGIS packages (`.ppkx`, `.mpkx`, `.lpkx`, `.mpk`, `.lpk`) introduced by [commit 1cc17f86](https://github.com/opengeos/RustGIS/commit/1cc17f86c0a61be33a49fd99f837f063463b3039), and its Add Data command now documents selecting multiple contained dataset paths in one request. Current-main `info.fileLayers` also reports catalog names/count, raster names when present, and omitted-entry count when the catalog limit is reached. It still does not expose per-dataset byte sizes or feature counts, and this source-head behavior is not in the published v0.11.0 target. None of these native package additions reconstruct APRX projects or convert package project/map/layer documents, styles, layouts, or toolboxes. The unified plugin therefore retains its v0.11.0-compatible safe package inspection/extraction and uses package-inventory file sizes for conservative test-only workload bounds. Future release compatibility work must avoid duplicating native package unpack/data-add behavior once a released RustGIS version includes it. Full plugin compatibility and Windows desktop acceptance remain pending.

### Per-plugin/module compatibility record

For each tested release, record: plugin version/commit, RustGIS version, operating system, build/install result, workflows tested, real-world fixtures, output inspection results, known regressions, and final compatibility status.

Weekly reviews are a documented process only. Do not imply background monitoring or automatic checks unless a real scheduled automation is separately configured.

## 10. Source repositories and implementation lineage

Initial implementation sources:

- Style converter: https://github.com/kraroed/rustgis-arcgis-style-importer
- Layout converter: https://github.com/kraroed/rustgis-arcgis-layout-importer
- Package importer: https://github.com/kraroed/rustgis-arcgis-project-importer

These repositories are preserved as development histories and source references. The unified plugin is the intended installable product. No source repository is to be deleted or archived as part of consolidation without an explicit documented decision.

## 11. Scope boundaries

Included: the formats listed in Section 3, their supported contained resources/dependencies, the unified ArcGIS Import plugin, shared conversion infrastructure, fidelity reporting, testing, documentation, and compatibility maintenance.

Not included unless formally approved (except the approved 2026-12-18 RustGIS style-capability work recorded in [RUSTGIS_STYLE_CAPABILITY_PLAN.md](RUSTGIS_STYLE_CAPABILITY_PLAN.md)):
- Unrelated modifications to or feature development in the RustGIS application. The approved exception is limited to the saved-style symbol-layer capability needed by ArcGIS style conversion.
- Building duplicate importers for formats already adequately supported natively.
- Replacing functioning converter implementations with unnecessary rewrites.
- Claiming full ArcGIS compatibility where only partial parsing or approximation exists.
- Unrelated GIS editing, analysis, rendering, or project-management features that do not directly support the approved import/conversion workflows.

## 12. Scope change control

This file is authoritative. Before proposing or implementing a change that expands, removes, or materially alters approved scope:

1. Stop work on the proposed change.
2. Issue a clear **⚠️ SCOPE CHANGE ALERT**.
3. Explain the rationale, affected modules/milestones, technical and testing impacts, and alternatives.
4. Ask for explicit approval using the word **“Approved”**.
5. Do not change this file or implement the scope change until approval is received.

Clarifications and implementation details that remain within the approved scope do not require a scope-change approval.

## 13. Documentation and progress maintenance

After every completed feature, bug fix, milestone, or approved scope adjustment:

- Update this file's milestone checkboxes and status.
- Update compatibility/test records with evidence.
- Update Next Steps and Future Development below.
- Provide the user with the updated document link or exact Git diff summary.
- Keep claims aligned with actual repository state and test evidence.


### 13.1 CI-first parallel development workflow

Follow the standard process in [DEVELOPMENT_WORKFLOW.md](DEVELOPMENT_WORKFLOW.md) at every meaningful milestone: inspect existing CI, trigger required checks without duplicating valid runs, record exact commits and run links, and work on independent tasks while checks are pending. Revisit outstanding runs at natural checkpoints, resolve failures with focused fixes and reruns, and resume dependent work only after required checks pass. Treat `action_required`/approval-required, queued, skipped-required, partial, and failed states as incomplete—not as success. Keep pending work isolated so parallel changes do not invalidate the commit under test. CI success does not replace RustGIS desktop installation, real-world conversion, output inspection, or user acceptance. This is an active-development practice, not background monitoring; never imply continuous checks between sessions.

## 14. Next steps

1. The original `feature/saved-style-symbol-layers` branch is preserved. Its implementation has been ported to current upstream main in `feature/saved-style-symbol-layers-upstream` (six focused commits, 15 files including schema and style-application regression tests); the latest corrected head is `88ce03319bab378ce58cb66e736b4f8d3cfa684a`. Draft upstream [PR #4910](https://github.com/opengeos/RustGIS/pull/4910) remains open.
2. The first maintainer-approved CI attempt ran on the earlier head and exposed a missing `style-symbol-layers` capability entry in the generated schema plus a rustfmt import-order change. Both were corrected on the latest head. Its new CI run [50223255956](https://github.com/opengeos/RustGIS/actions/runs/50223255956) is `action_required` pending maintainer approval again; the updated commit's Rust tests have not yet run. After approval, require schema, formatting, focused, and full CI checks to pass.
3. Review style serialization, capability declarations, style add/apply/import, picture fills/strokes, polygon boundary strokes, and rendering; resolve any test or review findings.
4. Build a testable RustGIS fork revision and verify that Watercolor's line and polygon picture elements survive `.rgisstyle` save, reopen, and application in the Windows UI.
5. Complete the companion converter fix in [Style Importer PR #2](https://github.com/kraroed/rustgis-arcgis-style-importer/pull/2): convert polygon `CIMPictureStroke` layers to boundary markers and declare `style-symbol-layers`/`picture-markers` requirements. Its CI run [50220081385](https://github.com/kraroed/rustgis-arcgis-style-importer/actions/runs/50220081385) has passed on Linux, macOS, and Windows, including tests, release builds, and package creation. Keep the PR in draft until the RustGIS capability is available and the Watercolor UI round trip is verified. Then rerun the 87-item Watercolor real-world test against a RustGIS build containing the new capability.
6. The unified ArcGIS Import package workflow is in draft [ArcGIS Import PR #1](https://github.com/kraroed/rustgis-arcgis-import/pull/1). Latest PR #1 head `1031a2407d3629a02d983ece84cefed081d7a0d8` passed Windows, Linux, and macOS in [run 50233914503](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50233914503), including ZIP/7-Zip archive tests, destination-isolation regression tests, unified-plugin tests, and platform builds. Follow-up PR #2 added actual decompressed-byte limits for ZIP extraction and passed in [run 50238031648](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50238031648). Draft PR #3 consolidates the extraction-hardening chain and adds py7zr 1.1.4 `WriterFactory` runtime limits for 7-Zip, special-member rejection, and cleanup tests; its exact head `2aedbb0301c37ae4480c768efdbdb49063ff8ab0` passed Windows, macOS, and Linux helper-protocol CI in [run 50239299445](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50239299445). Draft PR #4 adds an inspection-coverage summary and explicit limitations to the PPKX report; its exact head `fef882baa0adb62f48a5a0f754da63fbb0b348b6` passed Windows, macOS, and Linux helper-protocol CI in [run 50239657442](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50239657442). Neither PR has real-world fixture or RustGIS desktop acceptance yet. The importer safely inventories/extracts package resources but does not yet reconstruct APRX projects or resolve their full dependencies. The license-free APRX direction is a bounded native parser for ZIP-contained CIM XML/JSON parts and their project relationships. The independent reader has passed an initial real-fixture CI run on the standalone importer branch: all four embedded APRX files in both PPKX fixtures were recognized, CIM XML/JSON parts were counted, and sanitized reports were generated. The exact latest importer head `6f3764ccaab8fc3744c4451e829f1aa19a2a863f` subsequently passed [run 50449185023](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50449185023), including the hardening and valid JSON artifact checks. No ArcGIS Pro or ArcPy dependency is permitted. Keep the PR draft pending real-world package inspection/extraction and RustGIS UI acceptance. Both source fixtures are stored in the private repository [rustgis-arcgis-test-fixtures](https://github.com/kraroed/rustgis-arcgis-test-fixtures): `Fixture B` (7,912,361 bytes) and `Fixture A` (1,532,063 bytes). Standalone importer real-fixture tests have now executed successfully on commit `324d916127f37144d989678928926f9de83a5cb7` in [run 50317239557](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50317239557): private checkout succeeded and pytest reported 7 passed. Both packages passed basic 7-Zip inspection assertions. Detailed inventory export, real extraction verification, unified-plugin fixture execution, and full dependency resolution remain outstanding; no ArcGIS Pro comparison is required.
7. Continue the unified plugin acceptance sequence with real `.pagx` and `.ppkx` files after style fidelity is accepted. Keep standalone plugins installed until all relevant workflows pass.

## PPKX dependency-analysis design reference

The package importer now has an initial resource inventory, APRX compatibility-variant identification, ZIP/7-Zip extraction, and cross-platform destination-isolation tests. The two real-world acceptance fixtures are stored in the private [rustgis-arcgis-test-fixtures](https://github.com/kraroed/rustgis-arcgis-test-fixtures) repository. Both passed the standalone importer real-file archive-inspection tests in [run 50317239557](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50317239557); detailed member inventories, real extraction, unified-plugin execution, and end-to-end conversion remain outstanding. Dependency resolution and project reconstruction remain unimplemented. The parser strategy, credential-redaction requirements, and fixture plan are documented in [PPKX_DEPENDENCY_ANALYSIS.md](PPKX_DEPENDENCY_ANALYSIS.md). The APRX inspection direction is a license-free native CIM XML/JSON parser. ArcGIS Pro/ArcPy is not a product dependency or acceptance prerequisite.


### Layout converter implementation and acceptance status (2026-12-18)

The separate [ArcGIS Layout Converter & Importer](https://github.com/kraroed/rustgis-arcgis-layout-importer) provides a first-pass direct `.pagx` CIM JSON converter to editable `.rgislayout` output. An independent input-safety hardening change is proposed in [Layout Importer PR #1](https://github.com/kraroed/rustgis-arcgis-layout-importer/pull/1): it enforces a 64 MiB PAGX inspection cap with metadata plus a bounded read and includes regression tests for oversized files, malformed JSON, unsupported page units, external pictures, unsupported graphics, and warning accuracy. The expanded test suite passed Windows, macOS, Linux, and packaging in [run 50238956238](https://github.com/kraroed/rustgis-arcgis-layout-importer/actions/runs/50238956238) on head `1e78ec8b65f47ca88947fe24fd526c064c51ca1d`. The initial head `e4b121219990e589d5fcc535bd870a0e6c938b1f` failed cross-platform CI because the new code referenced `PROJECT_INSPECTION_LIMIT` without defining it in the `arcgis` module ([run 50236742118](https://github.com/kraroed/rustgis-arcgis-layout-importer/actions/runs/50236742118)). This was corrected in commit `70d85f151b762de4e68a24d304163f320fd9ed2c` by defining the 64 MiB constant in `src/arcgis.rs`; corrected-head CI passed on Windows, macOS, and Linux, including packaging, in [run 50237107161](https://github.com/kraroed/rustgis-arcgis-layout-importer/actions/runs/50237107161). The PR remains draft and unmerged pending review and later RustGIS desktop acceptance. The unified ArcGIS Import plugin stages this converter as its layout helper. Its latest source commit `b4e189294d6e3e7b4fa984918f0b06224c9264e9` passed cross-platform CI in [run 50203670829](https://github.com/kraroed/rustgis-arcgis-layout-importer/actions/runs/50203670829). The converter has synthetic end-to-end tests and a reviewed real PAGX fixture, but real RustGIS Windows import/render fidelity has not been accepted. Current first-pass support and explicit omissions are recorded in the converter's [format support matrix](https://github.com/kraroed/rustgis-arcgis-layout-importer/blob/main/docs/FORMAT_SUPPORT.md). APRX/MXD project/layout extraction must use license-free suite parsers; no ArcGIS Pro/ArcPy bridge is part of the product path. Do not mark M5 complete until desktop acceptance and conversion-report review pass.

### License-free APRX structural reader prototype (2026-12-19)

Draft standalone importer PR #1 now contains an independently written, standard-library APRX CIM XML/JSON reader. It was validated against all four embedded APRX files in the two private PPKX fixtures in [run 50448997473](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50448997473): 18 tests passed, both packages were extracted, and sanitized structural inventories were uploaded. The report confirms both XML and JSON CIM parts in the real fixtures, and enumerates aggregate maps, layouts, layer objects, standalone tables, and CIMPATH references. Unresolved references are reported rather than treated as resolved. This is structural-inspection evidence only; complete project graph reconstruction, dependency resolution, conversion, RustGIS installation, and desktop fidelity acceptance remain open. See [PPKX_DEPENDENCY_ANALYSIS.md](PPKX_DEPENDENCY_ANALYSIS.md), section 2F. PR #1 remains draft. The exact latest standalone importer head `6f3764ccaab8fc3744c4451e829f1aa19a2a863f` passed [run 50449185023](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50449185023): 18 tests passed, all four APRX files were re-inspected, and the sanitized artifact was downloaded and verified. The standalone license-free graph analyzer also passed real-fixture validation in draft importer PR #3, exact head `d94127f4faaa0ee965bf5d697b5982fb6fe5b691`, [run 50451576640](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451576640): 35 tests passed, all four APRX variants graph-analyzed, and sanitized reports verified. The graph found 4/84 FileGDB workspaces in fixture 1/2 (respectively) resolving to exact directories inside the packages, with dataset-level existence still unverified. The graph module is ported into unified PR #5; current head `de6c83ef158242d0374514c926effdf93671bd90` is under [run 50452186694](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452186694); the latest commits update documentation only. The unified plugin now includes a draft `Verify Extracted Project Data` command that calls RustGIS's published `info.fileLayers` API to compare APRX FileGDB dataset references against the extracted geodatabase catalog. The API is present in v0.11.0 and uses RustGIS's native FileGDB catalog reader first (GDAL fallback if available). This avoids duplicating the native reader; actual desktop invocation against the real extracted fixtures remains untested. Current unified PR #5 head `ad648bbe60c7ba7e8fc4cc4177310c57d78a1dbf` is under [PR run 50452744028](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452744028). Full project reconstruction, data conversion, and RustGIS desktop acceptance remain open. The standalone parser is now being integrated into the unified product in draft [ArcGIS Import PR #5](https://github.com/kraroed/rustgis-arcgis-import/pull/5), stacked on PR #4. Its current head `828b987f5ca9abf780a451c8939fb4cc960c2248` is under Windows/Linux/macOS push CI [run 50451123246](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50451123246) and PR CI [run 50451111297](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50451111297). The prior platform run passed but artifact inspection found the parser file missing from the package; the packaging manifest is fixed and the rebuilt artifact must be checked before this phase gate passes. it vendors the standalone parser's 22-test, real-fixture-validated archive-wide reference resolution. Keep it draft until all jobs and package artifacts pass.

## 15. Future development

Potential future ArcGIS formats or resource types may be evaluated after the approved baseline is stable. They are not automatically in scope. Each addition requires the scope-change process in Section 12.

### PPKX project-definition model clarification (2026-12-18)

A .ppkx is an APRX-centered project package. Maps and their layer definitions are stored as project items in the embedded .aprx compatibility project(s); standalone .lyrx and .mapx files are optional independent resources/attachments, not required members for every map/layer. Esri documents two compatibility variants (2.x and 3.x) in the standard package structure, while current-version-only packages may have a single variant. The importer must inventory all APRX variants, not require exactly two, and must not flag absent .lyrx/.mapx resources as missing project content. Full project dependency discovery and reconstruction must target the APRX CIM XML/JSON parts and project relationship structures through a bounded, license-free parser; do not query undocumented SQLite tables. The standalone .lyrx adapter remains an optional path for actual .lyrx resources.


### 13.2 Mandatory AI-assisted development governance

The repository-root [AGENTS.md](AGENTS.md) contains mandatory instructions for every AI-assisted task across the suite. [TASK_CHECKLIST.md](TASK_CHECKLIST.md) is the required pre-work, implementation, post-work, and acceptance checklist. These files operationalize—not replace or override—this document. If a local repository instruction or prior conversation conflicts with this file, stop and resolve the conflict against this authoritative scope. The governance CI workflow validates that the required files and critical controls remain present. CI validation of the documents does not prove that a human or agent followed them; each task must still record evidence using the checklist.


### Unified PPKX 7-Zip dispatch defect (2026-12-18)

The first RustGIS Windows installation of the unified ArcGIS Import test artifact was confirmed by the user, but the first `.ppkx` inspection failed with `The selected .ppkx is not a valid ZIP-based ArcGIS package.` Source tracing identified a mismatch: the preserved package module supports ZIP and 7-Zip, while the unified root `main.py` contained a stale ZIP-only preflight that blocked all 7-Zip packages before adapter dispatch. This is an in-scope integration bug; no scope change is required. The unified entry point was corrected in commit `9ad1c3b544d4749e4f874c412a1ac3766e7fb73b`, and a synthetic 7-Zip regression test was added in commit `8ef4d55fb18d7182291ba98f030bf358ae9cf650`. The previous CI run 50239657442 predates the fix and is not evidence for it. Corrected-head CI and a replacement Windows `.rgplugin` have since passed and been verified in [run 50346137610](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50346137610). The replacement is ready for installation. Standalone real-fixture archive-inspection tests also passed in [run 50317239557](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50317239557), but unified-plugin fixture execution, real extraction, installation of the replacement, and desktop acceptance remain pending. Do not ask the user to retry with the earlier artifact.


### 7-Zip dispatch fix — CI status update (2026-12-18)

The user's installed first test artifact failed because the unified wrapper rejected 7-Zip before the preserved package adapter ran. The wrapper fix and synthetic 7-Zip regression test are committed in the unified PR #4 branch. CI was initially absent because PR #4 targets `hardening/ppkx-7z-runtime-extraction-limits`, but the workflow's pull-request branch filter only included `main`. The filter was updated on the base branch (`0801734f37402caec3ab40372e9e1149e2455759`) and PR branch (`7d75ddeba3dce35f1cff3643aa05fa7466e7fb51` — see current PR history for exact head). Corrected-source PR CI run [50345934273](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50345934273) was observed in progress: Windows/Linux jobs running, macOS cancelled at that snapshot. Base-branch workflow update run [50345987826](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50345987826) was also queued/in progress. Neither run is a pass yet. No replacement plugin artifact has been built or installed. Real fixture validation remains blocked until corrected-source CI and packaging pass.


### Real-world PPKX fixture CI evidence (2026-12-18)

The standalone package importer now has confirmed automated coverage against both private real-world packages. CI run [50317239557](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50317239557) ran on importer commit `324d916127f37144d989678928926f9de83a5cb7`; the private fixture checkout succeeded at fixture commit `d0abf5a3ed670ce271a30a388d83d6bf83a44576`, the fixture tests ran (not skipped), and pytest reported 7 passed. The two fixture tests assert 7-Zip container format, positive member count, and positive uncompressed byte count. They do not emit a detailed inventory or verify extraction. The unified PR #4 corrected build has separate synthetic ZIP/7-Zip wrapper regression coverage and cross-platform packaging success in [run 50346137610](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50346137610); it has not yet been run against the private fixtures. No RustGIS installation or desktop acceptance is claimed.

### Compatibility review refresh (2026-12-18 local)

The latest published RustGIS release remains `v0.11.0` (2026-12-14; [release](https://github.com/opengeos/RustGIS/releases/tag/v0.11.0)). Current upstream `main` was checked at `916d5d328039b64089e3fe05839ca9157e3b8a4e` (commit timestamp `2026-12-19T04:16:24Z`, equivalent to 2026-12-18 local time). Its latest commit concerns PostGIS/GeoPackage editable-row loss reporting, not ArcGIS package APIs. The prior source-level finding remains: native ArcGIS package Add Data is present in upstream main but not published v0.11.0; the plugin's v0.11.0-compatible package path remains necessary. No new PPKX API change was identified in this refresh.


### Sanitized private-fixture inventory evidence (2026-12-18 local)

The standalone PPKX importer now generates sanitized aggregate inventory JSON for both private real-world fixtures using its production package-inspection parser. Draft source PR [#1](https://github.com/kraroed/rustgis-arcgis-project-importer/pull/1), head `dd7e48f0018ffa36588ce4184104d5ff06ee014f`, passed [CI run 50447588391](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447588391): private fixture checkout succeeded, pytest reported 8 passed, both reports were generated and uploaded, and manifest validation passed. Artifact `sanitized-ppkx-inventories` (ID `17292694634`) was downloaded and verified to contain exactly two JSON reports, no raw package files, and no member paths.

The reports show:
- Fixture 1: 113 archive files, 2,932,356 uncompressed bytes, 2 APRX definitions, and 106 geodatabase member files.
- Fixture 2: 518 archive files, 51,218,368 uncompressed bytes, 2 APRX definitions, and 511 geodatabase member files.

This closes the sanitized aggregate inventory CI step only. It does not close real-package extraction, APRX parsing/reconstruction, dependency resolution, unified plugin fixture execution, RustGIS installation, or desktop conversion/fidelity acceptance. Keep source PR #1 draft and do not merge/release without user approval.


### Real private PPKX extraction validation (2026-12-18 local)

Standalone importer implementation head `2bacedf815462c725e10753389dceb90e3d7ecda` passed [CI run 50447923042](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447923042). The private fixtures were checked out successfully and **12 pytest tests passed**. Both real PPKX fixtures were extracted into isolated temporary directories; every extracted file was checked against the production inspection inventory for exact relative path membership and byte size, with total count/size checks, symlink rejection, and root containment verification. Additional regressions verify that a non-empty destination is rejected without modifying its sentinel file and a non-directory destination is rejected. Extraction now also rejects symlink destinations.

This closes the Linux CI real-fixture extraction gate for the standalone importer. It does not establish Windows behavior, APRX parsing/reconstruction, dependency resolution, unified plugin runtime, RustGIS desktop installation, or conversion fidelity. The latest standalone README-only commit `6492a3d6492d03e6185ff5d0dee3c2a1aa846d1a` also passed exact-head [CI run 50447957850](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447957850), including private fixture checkout, tests, sanitized report generation/upload, and manifest validation. Keep source PR #1 draft and do not merge/release without explicit user approval.


### APRX relationship resolver progress (2026-12-19)

The standalone APRX structural reader is being extended with exact CIMPATH archive-member classification in draft [standalone importer PR #2](https://github.com/kraroed/rustgis-arcgis-project-importer/pull/2). This corrects the initial basename-only fallback by distinguishing parsed CIM parts, other package resources, missing targets, and invalid paths. The implementation follows the documented archive-root URI form and rejects unsafe or ambiguous normalized paths. Synthetic tests are added; CI and real-fixture target classification remain pending. This is an in-scope parser refinement under the approved license-free APRX work. It does not claim semantic graph resolution, project reconstruction, or conversion. The PR must remain draft and unmerged without explicit approval.


### APRX relationship resolver — first real-fixture evidence (2026-12-18 local)

Standalone importer PR #2 passed CI on commit `56b488fea4ef3531a3a71f6ff8048caea3a69a8a` in [run 50450014577](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450014577): 20 tests passed; both private PPKX fixtures were extracted; all four embedded APRX files were inspected; sanitized artifact `17294610490` was downloaded and verified. Exact archive-root matching reported 4 unresolved CIMPATH references per fixture, compared with the earlier basename-fallback counts of 26 and 84. The latest PR head `a23824630cb637b79552f0dbcec44060e7119c24` adds sanitized per-category reference counts, but that reporting-only commit has not yet passed CI. The PR remains draft. The results do not establish semantic graph completeness, project reconstruction, RustGIS installation, or conversion fidelity.


### APRX CIMPATH resolver — exact-head validation (2026-12-18 local)

Standalone importer draft PR #2 current head `a23824630cb637b79552f0dbcec44060e7119c24` passed [CI run 50450098879](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450098879): **28 tests passed**, both private PPKX fixtures extracted, all four APRX files inspected, and sanitized artifact `17294331712` verified. Aggregate reference categories: fixture 1 — 90 total, 64 CIM-part targets, 22 other package resources, 2 missing, 2 invalid; fixture 2 — 321 total, 237 CIM-part targets, 80 other package resources, 0 missing, 4 invalid. This closes the standalone parser/resolver synthetic and real-fixture structural-classification gate for this commit only. It does not establish semantic project-graph completeness, data-source resolution, map/layout reconstruction, conversion, or RustGIS desktop acceptance. Keep PR #2 draft.


### Unified ArcGIS Import CIMPATH resolver integration (2026-12-18 local)

The exact archive-root CIMPATH resolver validated in standalone importer PR #2 has been ported into unified ArcGIS Import draft PR #5. The unified adapter now exposes aggregate CIM-part, other-resource, missing, and invalid target counts, and the unified regression fixture covers both a map/layer CIM part and a non-CIM binary resource. Parser regression tests have been ported. Current unified PR #5 head `eecdc0edfd6463d14c10764ebb50dacb529d0f7f` is under exact-head cross-platform CI [run 50450370734](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450370734). This integration is not accepted until Windows, macOS, and Linux checks plus `.rgplugin` artifact verification pass. It remains structural inspection, not project reconstruction or conversion. Keep the PR draft.


### Unified APRX resolver CI refresh (2026-12-18 local)

The current unified ArcGIS Import PR #5 head is `08a96b1bbfa5210dee9acbd02e2d9a305b9df5b0`. It contains the exact CIMPATH resolver port, target-category report aggregation, and a non-CIM resource regression test. Cross-platform CI [run 50450405594](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450405594) is active on Windows, Linux, and macOS after the workflow was updated to include feature/stacked branches. Earlier attempts were cancelled and are not acceptance evidence. Keep PR #5 draft until all required jobs and package artifact verification pass.


### Native RustGIS project-model audit and unified APRX CI correction (2026-12-19)

The current RustGIS source head `507819d5c7eface0b07ef919a7d20544ba0e15d8` confirms that native RustGIS already has a JSON `.rgis` Project model (`maps`, `tables`, `layouts`, `styles`, etc.), native Map/Layer/Dataset models, native file-geodatabase/data readers, and a typed Layout/Element model. `project.openText` is the native project-JSON opening command and explicitly supports package-safe opening that does not restore saved layer secrets. The next implementation must map supported ArcGIS CIM content into these native models rather than invent a parallel project representation or duplicate native data/layout engines. Process-plugin bridge permission for `project.openText` remains to be verified; no desktop import is claimed. See `NATIVE_CAPABILITY_AUDIT.md` §1.4.

Unified PR #5 CI [run 50450405594](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450405594) failed in Linux and macOS integration tests because the adapter expected `archive_member_count`, which the new standalone resolver's return schema omitted; Windows was cancelled. The unified reader now adds that field and a regression assertion. Current PR #5 head is `d80e27f9ab151b84fb202d2638480c7113a3ecf7`; exact-head cross-platform CI [run 50450806336](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450806336) is in progress. The plugin remains draft and no artifact/install/desktop acceptance is claimed.


### Unified plugin package artifact verification (2026-12-19)

Cross-platform code and package-build CI passed for unified PR #5 code head `bb2069b2a78bcc7b767bff4694876df741250d0e` in [run 50450780629](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450780629). Manual Windows artifact inspection then found that the package omitted `source/package/plugin/aprx_reader.py`, a runtime dependency dynamically loaded by `arcgis_import/package_import.py`. This means the artifact was defective despite CI success. The packager was corrected in commit `67a9c0bb24a410048582c984b2f206ba692d3319`; require a fresh exact-head cross-platform run and verify the reader is inside the Windows `.rgplugin` before installation. Do not treat the prior artifact as installable.


### APRX project graph and dependency inventory milestone (2026-12-19)

Standalone draft PR #3 now implements a local typed CIM object graph, CIMPATH edges, layer/table data-connection extraction, and exact relative FileGDB workspace-directory matching. Exact-head CI [run 50451491020](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451491020) passed the Python test suite, private-fixture analysis, sanitized artifact generation, and manifest validation on head `b198c2b089a6aca9f5983d513b26afaf20de27e3`. The sanitized real-fixture artifact [17295106695](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451491020) reports:

- `Fixture A`: 2 APRX projects; 24 CIM parts; 4 maps; 2 layouts; 14 layer objects; 4 data connections; 64 CIM-part reference edges; 22 package-resource edges; 2 missing and 2 invalid references; all 4 FileGDB workspace directories found inside the extracted package.
- `Fixture B`: 2 APRX projects; 95 CIM parts; 2 maps; 0 layouts; 75 layer objects; 14 standalone tables; 86 data connections; 237 CIM-part edges; 80 package-resource edges; 0 missing and 4 invalid references; 84 FileGDB workspace directories found inside the package, plus 2 non-FileGDB connections.

These are aggregate parser results only. “Inside package” proves an exact workspace directory exists, not that a named feature class/table exists or is readable. The detailed local graph contains names and paths and is not published. This milestone does not reconstruct a RustGIS project or convert data.

The graph analyzer and its tests are being ported into unified ArcGIS Import PR #5; current unified CI is pending. See `PPKX_DEPENDENCY_ANALYSIS.md` §2P.

**Project handoff constraint:** latest upstream RustGIS plugin docs say no plugin may replace the active project. Although `project.openText` exists, it has `Effect::Replaces` and is not a valid process-plugin host request under current policy. Full project reconstruction must therefore either produce a separate native `.rgis` output for normal user opening or use a narrowly scoped approved native append/import capability. Do not bypass the host restriction. Detailed latest-release/API review is in `NATIVE_CAPABILITY_AUDIT.md` §1.5.


### Non-destructive native import route — design candidate (2026-12-19)

The current RustGIS plugin API prohibits replacing the active project, but native `files`-permission commands provide a non-destructive route to evaluate: `map.import` appends maps from a native `.rgis` project file; `style.import` can import styles from a `.rgis` project; `layout.import` appends a `.rgislayout`; `info.fileLayers` lists FileGDB datasets using RustGIS's native reader; and `layer.addData` adds selected FileGDB datasets. The unified plugin may generate native intermediate files and invoke these commands from a process-plugin command, which is permitted to make host requests; the long-running extraction tool itself cannot make host requests. This preserves the user's active project and avoids weakening host policy. Standalone tables and full project object mapping still require capability audit. No live desktop import has been demonstrated. See `NATIVE_CAPABILITY_AUDIT.md` §1.5 and §1.6.


### Native FileGDB dataset-reference verification command (2026-12-19)

Unified ArcGIS Import PR #5 now implements a phone-friendly `verify-extracted-data` command with an extracted-folder picker, surfaced in Projects & Data. It uses RustGIS `info.fileLayers` through the process-plugin host API to inspect FileGDB catalogs, rather than adding a second FileGDB reader. The report is aggregate-only. Feature-dataset references are not treated as found from a bare dataset name; they remain unverified unless the native catalog provides an exact qualified name. Catalog truncation and non-FileGDB sources remain explicit limitations. Current exact-head CI [50452468983](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452468983) is running on head `9037e35747df1b3b46d99eeaf0469d4fdd060475`; no live RustGIS desktop validation has been performed. This stays within the approved scope: reuse native FileGDB catalog capability and preserve the active project.


### Native FileGDB dataset verification command — implementation pending CI (2026-12-19)

Draft unified PR #5 adds `Verify Extracted Project Data`, a folder-picker command that reads embedded APRX data connections and invokes RustGIS `info.fileLayers` once per distinct in-package FileGDB workspace. Dataset-name comparisons are exact. Feature-dataset references require an exact qualified `feature-dataset/dataset` catalog entry; a bare-name match is left unverified to avoid a false positive. Reports contain aggregate counts only. This establishes the next evidence level after exact workspace-directory resolution: native catalog opened and referenced dataset name found. It does not add layers, verify feature readability/geometry/fields, or reconstruct the APRX project. Synthetic tests are included; exact PR head `9037e35747df1b3b46d99eeaf0469d4fdd060475` is in [CI run 50452468983](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452468983), currently in progress. Live desktop execution remains pending.


### APRX graph and native source verification progress — 2026-12-19

Standalone draft PR #3 adds a local CIM object graph, CIMPATH edges, project-root reachability, and data-source connection records. Its tested code head d94127f4faaa0ee965bf5d697b5982fb6fe5b691 passed 35 tests and real-fixture inventory generation; sanitized artifact 17294746972 was downloaded and inspected. Fixture 1: 22 reachable CIM parts, 2 unreachable, 54 unique part edges, 4 FileGDB data connections, all 4 workspaces inside the package. Fixture 2: 93 reachable CIM parts, 2 unreachable, 209 unique part edges, 86 data connections (84 FileGDB workspaces inside the package and 2 other connection types). The two unreachable parts are not classified as unused. Exact CIMPATH references and object counts are detailed in the standalone PR #3 body.

Unified ArcGIS Import draft PR #5 now ports the graph analyzer and adds the read-only verify-extracted-data command. It calls RustGIS v0.11.0's info.fileLayers to compare APRX dataset references with the native FileGDB catalog. It avoids basename guessing; where the native catalog does not expose feature-dataset parent paths, those references remain unverified rather than being marked as matches. The command does not edit the project and requires only the existing files permission. Current PR #5 documentation head `a7012f95d0f7efbcdde378cb280ed35bef89e5a5` follows validated code head `42a6c5d999b1d5707a2e708931e77c39391ef920`, which passed cross-platform CI run [50453347326](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453347326). The batch-enabled Windows artifact `17295712420` was inspected; SHA-256 `cd8b013ef75c779078fa5047d208a87219d5652ee8626f73f37200d356c80a8e`.

The next in-scope implementation uses RustGIS's append-only native APIs (map.import, style.import, layout.import) rather than replacing the open project. Dataset catalog verification and full project reconstruction remain separate acceptance gates. No desktop verification or conversion fidelity is claimed.


**Unified APRX verification test correction (2026-12-19):** PR #5 head `9037e35747df1b3b46d99eeaf0469d4fdd060475` exposed one macOS test failure because a privacy assertion incorrectly checked the entire local package inventory, which intentionally lists package member paths. The graph-summary privacy boundary is the APRX summary only. The test now checks that scope and the explicit graph privacy flags. The corrected test passed in exact-head cross-platform CI [run 50453347326](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453347326); the Windows artifact was subsequently inspected for the batch-offset command. Desktop command execution and installation remain pending.


### Native project reconstruction route — design established (2026-12-19)

Upstream RustGIS provides a concrete non-destructive path: build a minimal native `.rgis` project from the `schema/fixtures/empty.rgis` map/project structure; use `map.import` to append one map skeleton and make it active; then use `layer.addData` with `path` set to the exact extracted `.gdb` directory and `layer` set to the exact dataset name to add supported datasets to that map. The package-import branch expects the original `.ppkx` and RustGIS's own Packages folder, not an arbitrary plugin extraction directory. Repeat for each CIMMap. `layer.addData`'s package `layers` array can add several datasets in one call/undo step. `info.fileLayers` remains the native catalog verification stage. This reuses RustGIS's FileGDB reader and preserves the active project. It is a design-level route only; map-to-layer ownership/order, feature-dataset paths, standalone tables, camera/CRS, symbology/layouts, and desktop acceptance remain open. See `NATIVE_CAPABILITY_AUDIT.md` §1.7.


### Unified APRX graph and data-source verification build — 2026-12-19

Unified ArcGIS Import draft PR #5 exact head ba16550fcaf2045caa7709d58d9e277b5fb59c99 passed Windows, Linux, and macOS in CI run 50452878790. Windows artifact 17295516504 was downloaded and inspected. The inner .rgplugin SHA-256 is 15611e05b58db0fc1205316e12adfdbbec70924f8a52c7245fd03647319a847f (1,653,245 bytes). It includes aprx_reader.py, aprx_graph.py, the package adapter, and the read-only verify-extracted-data command. All 12 packaged Python files compile. Manifest targets RustGIS 0.11.0 and requests only files permission.

This closes the unified cross-platform/package gate for graph inspection and native FileGDB catalog verification. It does not close the live desktop verification gate: the command has only been exercised with mocked host responses in CI. No installation, real catalog query from RustGIS desktop, map/layout reconstruction, or conversion fidelity is claimed. PR #5 remains draft and unmerged.


### FileGDB handoff path correction and verification paging — 2026-12-19

The direct extracted-FileGDB handoff must use `layer.addData` with `path` set to the `.gdb` directory and `layer` set to the exact dataset name. RustGIS detects a FileGDB folder and calls its native `filegdb::read_dir(path, layer)` implementation. The ArcGIS-package branch instead expects the original `.ppkx` file and uses RustGIS's own Packages folder; it does not consume an arbitrary folder extracted by the plugin. The native FileGDB selector currently matches dataset names only and cannot distinguish duplicate names by feature-dataset parent. Such references must remain unsupported/unverified until a verified solution exists. The APRX verification command now accepts `workspace_offset` and returns `workspace_catalog_next_offset` for sequential 64-workspace batches; batch counts are not whole-package totals.


### Batched native FileGDB catalog verification — 2026-12-19

The read-only Verify Extracted Project Data command now supports batches of up to 64 distinct in-package FileGDB workspaces. The user can run the first batch with offset 0 and use workspace_catalog_next_offset from the report to request the next batch. The command rejects negative, fractional, boolean and nonnumeric offsets; it still returns aggregate-only counts and never modifies the current project. Separate batch reports are not automatically merged. Tests cover first and subsequent batches and invalid offsets.

Validated code head `e5eb62cc114fd285bc2288405438a8728e1a273e` passed exact-head CI run `50453948232`. Batch-enabled Windows artifact `17295628539` was inspected and contains both APRX modules plus the numeric `workspace_offset` form; SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`. Current PR head `a7012f95d0f7efbcdde378cb280ed35bef89e5a5` contains documentation-only updates. No desktop installation, live FileGDB catalog read, map reconstruction or fidelity acceptance has occurred.


### Batched native FileGDB catalog verification — 2026-12-19

Unified ArcGIS Import PR #5 adds repeatable pagination to the read-only native FileGDB catalog verifier. It accepts workspace_offset, checks up to 64 sorted workspaces per run, and returns workspace_catalog_next_offset when more remain. The command remains read-only; separate batch reports are not automatically combined. The manifest exposes the offset as a numeric command-dialog field. Regression coverage includes first/next batch and invalid offsets. Exact code head `42a6c5d999b1d5707a2e708931e77c39391ef920` passed all-platform CI run `50453347326`; batch-enabled artifact `17295712420` was inspected and verified. No live RustGIS desktop run or dataset catalog verification has occurred.


### APRX map-to-layer relationship milestone — standalone prototype passed (2026-12-19)

Standalone graph PR #3 now extracts ordered top-level CIMMap layer references, resolves each reference to a unique layer object, and records the corresponding data-source indexes. Exact-head CI [50453795254](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50453795254) passed; sanitized artifact `17296370022` was downloaded and inspected. The real fixtures show 12/12 map-layer references resolved in fixture 1 and 26/26 in fixture 2. This is the first direct mapping from an ArcGIS map to the data connections needed to populate a native RustGIS map. It is not complete hierarchy: group-layer children and standalone-table-to-map associations remain open. The feature is currently in standalone PR #3 and must be ported to unified PR #5 before installation. See `PPKX_DEPENDENCY_ANALYSIS.md` §2S.


### APRX map-layer relationship graph and native construction plan — 2026-12-19

Standalone graph analysis now records ordered map-layer references and associated data-source indexes, not just global object counts. Exact PR #3 head 2d7b772332326836f90c68cbf8265fef0d884207 passed 36 tests; sanitized real-fixture artifact 17296370022 shows 12/12 map-layer references resolved in fixture 1 and 26/26 in fixture 2. This establishes object relationships only, not successful dataset loading.

The native construction route has been audited against RustGIS v0.11.0: `map.new`, `layer.addData` (native FileGDB reader), `layer.move`, `map.zoomToExtent`, `map.save`/`map.import`, and `layout.new`/`layout.addElement`/`layout.save`/`layout.import`. Use append-only creation; do not replace the current project. Next gate is exact map-layer-to-data-source joining and safe loading, with duplicate dataset names, unsupported data types, and unknown CRS/camera transforms explicitly unverified. No desktop conversion is claimed.


### Duplicate-safe batched verification command — exact code-head CI passed (2026-12-19)

Unified PR #5 code head `e5eb62cc114fd285bc2288405438a8728e1a273e` passed Windows/Linux/macOS in [run 50453948232](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453948232). The command now limits each run to 64 workspaces, accepts `workspace_offset`, returns `workspace_catalog_next_offset`, and reports found/not-found/unverified/ambiguous counts for the selected batch only. Package-wide totals and references outside the batch are separate. Duplicate catalog names are ambiguous/unverified; feature-dataset parent paths are not guessed. Windows artifact `17295628539` was downloaded and inspected; inner `.rgplugin` SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`, 17 entries, both APRX modules, batch command form, 12 Python sources compile. PR head `f6aeab20f648edd235d02afef27100e3691159fe` contains documentation-only updates after this tested code head; exact-head CI is rerunning. No desktop install or live FileGDB catalog validation is claimed.


### Ambiguity-aware verifier evidence — 2026-12-19

Unified PR #5 code head `e5eb62cc114fd285bc2288405438a8728e1a273e` passed Windows/Linux/macOS CI run 50453948232, with 13 helper tests and 24 unified plugin tests per platform. Its Windows `.rgplugin` artifact 17295628539 was inspected (SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`); it contains both APRX modules, the adapter, batched verifier and ambiguity reporting, and all 12 Python sources compile. The latest branch head `4f3eefbbfeae8291a3d5388ddbc3be4f6ee8a5ee` is documentation-only beyond that tested code and is in exact-head CI run 50454291853. No desktop install or live native catalog verification has occurred.


### Ordered APRX map/layer/table graph port — 2026-12-19

Unified draft PR #5 now ports the standalone APRX graph's ordered `map_layer_references` and `map_table_references`. Each layer record carries map identity, layer order path, nesting depth, parent layer relationship, exact resolved CIM layer object, resolution status, and associated data-source indexes. The resolver follows direct CIMMap references and nested group/subtype layer collections, and supports inline layer objects. Standalone table references are associated with their owning map and data-source indexes. Sanitized summaries expose counts/statuses only; raw CIM object references and project names remain internal to conversion logic.

The code and regression tests were ported from standalone PR #3 head `107b0348cb6551d024c2d2c5ebed7104a3486227` into unified PR #5 commits `a0756e8b11d5529c6d43a87393d91124458727ba` and `b5e134fc3bc151b83a5cd180c9b7ff7828c95df4`. Exact unified CI run `50454347341` was pending/in progress. Next step is to join ordered layer references to exact source records and reject duplicate/ambiguous dataset selection before invoking RustGIS `layer.addData`. Group hierarchy preservation, source-to-dataset matching, CRS/camera conversion, renderer/label mapping, and layout reconstruction remain open. No desktop import or conversion fidelity is claimed.


### Nested map-layer graph coverage — 2026-12-19 (supersedes earlier reference counts)

Standalone importer PR #3 now includes nested group/subtype layer relationships and ordered layer paths. Exact head `fb1dbf2cda618a0748cbb2bad09ae5037414166c` passed [PR run 50454373679](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454373679): 37 tests passed. Sanitized artifact `17296226378` was downloaded and inspected (SHA-256 `77756ad2604f6012c16adfc92718345988e2e1fc09ebefeb08d94ddf5e9cd6d1`); it contains only the two aggregate JSON reports and privacy flags confirm no project/item names, member/workspace paths, connection strings, dataset names or raw CIM.

Updated map-layer reference totals include nested group members and therefore supersede the earlier direct-only counts: fixture 1 has 12 resolved map-layer references; fixture 2 has 72 resolved map-layer references (including nested group/subtype members). Both have zero unresolved map-layer references. Fixture 2 still has 14 standalone table objects, but no map-table references were observed in the sanitized summary. This is graph resolution only; data loading and conversion remain unverified.


### Standalone-table reference resolution corrected — 2026-12-19

A cross-platform regression exposed a case-sensitive property-path mismatch in `CIMMap.standaloneTables`. The analyzer now selects the exact property spelling present in the CIM object and uses that same spelling when looking up its indexed CIMPATH edge. This corrected the earlier aggregate result: fixture 2 does contain **14 map standalone-table references, all 14 resolved** to their corresponding `CIMStandaloneTable` objects; fixture 1 has none. Fixture 2 also has 72/72 resolved map-layer references, including 46 nested group/subtype references; fixture 1 has 12/12 direct references. The prior statement that no map-table references were observed is superseded.

Standalone importer PR #3 exact head `e62338a6cd7eb084f8f94b773737ec7babf2a8fd` passed 37 tests in [run 50454650630](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454650630). Sanitized artifact `17295928050` was downloaded and inspected (SHA-256 `961672ffeee5ecb530ca656164d4dd8687d27047cfe983fa57d6c40a153d3cfc`); it contains only the two aggregate JSON reports and privacy flags are all false for names/paths/connections/raw CIM. The unified plugin has the same property-path correction on its current PR #5 head; exact-head cross-platform CI is pending. This remains relationship analysis, not successful table loading or project conversion.


### CIM standalone-table relationship correction — 2026-12-19

The initial unified graph-port CI exposed a property-path mismatch in the synthetic standalone-table case (49 passed, 1 failed on Linux and macOS). The resolver now selects the exact standaloneTables property spelling present in the parsed CIM object and uses the same key when constructing the JSON-pointer path. The corresponding standalone importer test workflow passed after the correction (run `50454565627`, 7 tests passed). Unified PR #5 head `a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27` is under cross-platform CI run `50454637261`. This is a regression fix, not a scope change. No desktop import or conversion acceptance is claimed.

### Nested APRX map/layer/table graph — validated standalone source (2026-12-19)

Standalone importer PR #3 exact head e62338a6cd7eb084f8f94b773737ec7babf2a8fd passed run 50454656435 with 37 tests and sanitized real-fixture artifact 17296625445 verified. Fixture 1 has 12 resolved top-level map-layer references and no map-owned standalone tables. Fixture 2 has 72 resolved map-layer references (26 top-level plus 46 nested group/subtype members) and 14 resolved map-owned standalone-table references. All are project-root reachable. This is a validated structural graph, not data loading or conversion.

Unified ArcGIS Import PR #5 is porting this nested layer/table graph. Current head a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27 is under Windows/Linux/macOS CI run 50454637261. Do not accept or provide a new unified plugin artifact until all three jobs and Windows package inspection pass. Next implementation remains append-only native map creation via map.new/map.activate, exact layer.addData, and verified ordering; preserve unsupported relationships in the report.


### Nested map-layer and standalone-table relationship milestone — standalone prototype passed (2026-12-19)

Standalone graph PR #3 now resolves nested group/subtype-group layer references and CIMMap standalone-table references. Real fixture 2 has 72 resolved map-layer references (26 top-level + 46 nested) and 14/14 resolved standalone-table references; fixture 1 has 12/12 resolved top-level map-layer references and no standalone tables. Exact standalone code head `e62338a6cd7eb084f8f94b773737ec7babf2a8fd` passed CI [50454656435](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454656435); sanitized artifact `17296625445` was inspected. The unified PR #5 port now has corresponding tests and a table-property casing fix in progress; do not count unified CI as passing until the current exact head completes. See `PPKX_DEPENDENCY_ANALYSIS.md` §2T.


### Nested APRX map-layer and standalone-table relationship graph — 2026-12-19

Standalone importer draft PR #3 now resolves ordered top-level and nested CIMGroupLayer/CIMSubtypeGroupLayer references, parent/depth/order paths, per-layer data-source indexes, and map-owned standalone-table references. Exact PR head e62338a6cd7eb084f8f94b773737ec7babf2a8fd passed 37 tests in run 50454656435. Sanitized artifact 17296625445 was downloaded and inspected; it contains only two aggregate JSON inventories and no project/item names, member/workspace paths, connection strings, dataset names, or raw CIM.

Real-fixture results: fixture 1 has 12 top-level map-layer references, all resolved and reachable, with no standalone tables. Fixture 2 has 26 top-level plus 46 nested map-layer references (72 total), all resolved and reachable, plus 14 standalone-table references, all resolved and reachable. Fixture 2 has 75 layer objects; three are not represented in the resolved map-layer reference tree and are not assumed unused. This proves structural membership only; it does not verify feature data loading, geometry/fields, rendering, or project fidelity. The unified plugin port and aggregate report integration remain separate acceptance gates.


### Unified plugin CIM relationship fix — exact-head cross-platform build verified (2026-12-19)

The unified ArcGIS Import plugin now uses the exact CIM `standaloneTables` property spelling when constructing its graph reference path, matching the standalone source fix. This resolves the earlier false-unresolved table reference case. Unified PR #5 head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed Windows/Linux/macOS in [run 50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672); each platform ran 13 helper tests and 24 unified tests. Windows artifact `17296630917` was downloaded and inspected: outer ZIP SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`. It contains 17 entries, both APRX modules, the graph adapter, batch/ambiguity-aware verifier, and the `verify-extracted-data` command with `files`-only permission; all 12 Python files compile. The build is ready for manual RustGIS v0.11.0 installation testing. No desktop installation, live catalog call, map/table loading, project reconstruction, or conversion fidelity is claimed.


### Ordered APRX graph and exact-head test build — 2026-12-19

The standalone graph analyzer and unified port now preserve ordered map-layer references, nested group/subtype hierarchy, parent relationships, map-owned standalone tables, and data-source indexes. The unified standalone-table path correction resolves the actual `CIMMap.standaloneTables` spelling. Real-fixture aggregate results: fixture 1, 12/12 map-layer references resolved; fixture 2, 72/72 map-layer and 14/14 standalone-table references resolved. This does not imply that all dataset contents are loadable or that any map/layout was reconstructed.

Unified ArcGIS Import PR #5 exact head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed all three platform jobs in [run 50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672), with 13 helper protocol tests and 24 plugin tests per platform. Windows artifact `17296630917` was downloaded and inspected: outer SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`; 17 package entries, both APRX modules present, all 12 Python files compile. It is an installable test artifact, not a published release. No RustGIS desktop installation or live fixture validation has occurred.

The next reconstruction design is an isolated temporary-map workflow using published v0.11.0 native commands: `map.new`, `layer.addData`, `map.save`, `map.remove`, then `map.import` to append the native map to the user's existing project. Style/layout imports can follow through `style.import` and `layout.import`. The plugin must clean up the temporary map on failure and must not replace the current project. Latest upstream main `507819d5c7eface0b07ef919a7d20544ba0e15d8` adds a 512-entry FileGDB catalog listing cap with `leftOut`; the current verifier already handles truncated catalogs as unverified.

### Unified APRX graph port — cross-platform package gate passed (2026-12-19)

Unified ArcGIS Import PR #5 code head ef5d179f9521dcab5500ecb3f079deba8d74024e passed Windows/Linux/macOS CI run 50454866672. Windows artifact 17296630917 was inspected; inner plugin SHA-256 a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1. Both APRX modules and the graph adapter are packaged, the batch/ambiguity-aware verifier is present, all 12 Python files compile, and the manifest targets RustGIS 0.11.0 with files permission only. The adapter exposes aggregate top-level/nested map-layer and map-owned table reference counts/statuses in Inspect and Extract reports. This closes the unified parser/graph packaging gate for this code head.

Still open: join each graph node to supported FileGDB datasets, safely create maps/groups/layers/tables with native RustGIS commands, translate camera/CRS and symbology, convert layouts, install the plugin in RustGIS, and validate real project fidelity. The PR remains draft; no installation or conversion acceptance is claimed.


### Unified aggregate APRX relationship report — 2026-12-19

Unified ArcGIS Import PR #5 now exposes aggregate map/layer/table relationship results in the Inspect/Extract report. The adapter publishes top-level/nested map-layer counts, map-owned standalone-table counts, reachability, and resolved/unresolved status counts. The raw graph, object names, dataset names, member/workspace paths, connection strings and raw CIM remain internal. It marks inspection partial when map-layer or table references are unresolved.

Code head 4254d297cfe9a11ad614e7e5129122da17edf733 passed Windows/Linux/macOS in run 50455195467; each platform passed 13 helper-protocol tests and 25 unified plugin tests. Windows artifact 17296348265 was downloaded and inspected: outer ZIP SHA-256 471d1a813fab2c9210f5f93580a10864d60baa8b9d6e30fbfafd1b4d277ef67a; inner .rgplugin SHA-256 b47941817bb73bca3da6b3c3ef31f39e01916e6263fdedc8d04228e3254809aa. It contains both APRX modules, the aggregate adapter, batch/ambiguity-aware verifier, and Windows converter binaries; all packaged Python files compile. This is an installable test artifact, not a release.

The next milestone is native map/layer/table reconstruction using RustGIS v0.11.0 append-only APIs. No RustGIS desktop installation, live native catalog read, feature loading, project reconstruction, or conversion fidelity has yet been validated. Keep PRs draft; do not merge or release without explicit approval.


### APRX native import plan — implementation started (2026-12-19)

The unified importer now has a pure planning layer that translates the existing
CIM relationship graph into a deterministic append-only map/layer/table plan.
It joins layer and table references to native FileGDB catalog results only by
exact dataset identity, rejects ambiguous duplicates, requires qualified names
for feature-dataset references, and treats incomplete catalogs as unverified.
It preserves nested layer order/parent relationships and table order. The plan
is confirmation-gated and does not mutate the current project.

Implementation is in draft PR #5 at code head
`354fe192e8c5dd81e751f941503b8a315abbafd7`. Exact-head CI is pending:
[50455879142](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50455879142).
This does not yet execute native map/layer/table creation. Next gates are exact
cross-platform CI, package inclusion inspection, planner integration with the
native catalog command, and then an isolated temporary-map execution design
with failure cleanup and append-only import. No ArcGIS Pro, ArcPy, or Esri
license may be required for the primary workflow.

### APRX import plan and feature-dataset verification policy — 2026-12-19

Standalone importer PR #3 exact head 72213ccf273ccfc1e20cad4e6bc4b5aeb851db8f passed 41 tests and sanitized real-fixture import-plan artifact 17296521913. Fixture 1 has 4 eligible feature layers and 8 layer objects without supported data sources. Fixture 2 has 72 layer-tree nodes, 2 immediately eligible feature layers, 52 feature-dataset sources requiring catalog uniqueness verification, 2 no-source layer objects, 4 unsupported layer types, and 14 eligible standalone tables. The plan is internal and pure; no native data has been loaded.

Native RustGIS FileGDB source confirms the selector loads every catalog entry matching a bare dataset name. A feature-dataset parent does not require rejection if a complete native catalog contains exactly one bare-name match. Duplicate names are ambiguous and must be skipped; truncated catalogs cannot prove uniqueness and remain unverified. Unified PR #5 current head 4b8fabccf5ed7a080e028914a03d3571343b64cb implements this verifier policy; run 50455727258 is in progress. No map/layer/table reconstruction is yet implemented.


The planning prototype is now surfaced as a read-only **Preview Native APRX
Import Plan** command in the unified ArcGIS Import tab. It reuses native
FileGDB catalog batches and returns aggregate map/layer/table action counts,
while suppressing all project and dataset names and paths. It cannot execute
the plan and cannot modify the active project. Exact-head cross-platform CI is
pending for code head
`e2f970b8bb0ad3c25d56b01067a1e920b1e93c93`; see
[run 50456203609](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456203609).


### Unified APRX preview CI regression and correction — 2026-12-19

Exact-head run [50456338406](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456338406) completed with Windows successful and macOS/Linux failing in the unified Python test step. Both failures were isolated to newly added test fixtures: the integration test contained an invalid doubled line-continuation character, and the nested-group planner test omitted the parent layer's own `layer_part` and `layer_object_path` identity. The integration test now uses a parenthesized context manager, and the nested fixture now provides those exact parent identity fields. No production planner behavior was altered to mask the failures.

Corrections were committed as `e79d335f0ca153da213849bb04775af89ea848cf` and `1e9a625d29f58dc5d26c46c3c7b11638746e3ac3`. Exact-head run [50456860150](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456860150) is queued for PR #5 head `1e9a625d29f58dc5d26c46c3c7b11638746e3ac3`. Previous run evidence does not validate this corrected head. The PR remains draft; no installable artifact, desktop test, project reconstruction, or fidelity acceptance is claimed.

Feature-dataset matching policy: prefer an exact qualified catalog path when exposed. If the complete native catalog exposes only a unique bare dataset-name match, the planner may schedule the dataset but explicitly records that its feature-dataset parent association is unverified and not preserved. Duplicate bare names and incomplete/truncated catalogs are never treated as matches. This matches the audited RustGIS v0.11.0 selector behavior while keeping the fidelity limitation visible.


### Nested APRX group-parent fixture correction — 2026-12-19

The follow-up exact-head CI run [50456860150](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50456860150) confirmed the prior syntax error was fixed, and all three platforms passed converter builds, helper protocol tests, and the preserved package importer tests. Linux and macOS then exposed one remaining planner-test fixture error: the child reference's `parent_layer_object_path` incorrectly pointed to the child's path rather than the group's path. The production parent lookup correctly returned no parent for that inconsistent fixture. The fixture now points to the group's exact `layer_part` + `layer_object_path`; no production behavior was weakened.

Correction commit: `2e6508137245dc412370e23828d64029fb234448`. PR #5 remains draft. Exact-head CI run [50457171899](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50457171899) is queued. Do not treat run 50456860150 as passing; it failed the same planner test on Linux and macOS. Package inspection and desktop acceptance remain blocked on the corrected head.


### RustGIS standalone-table cleanup API verification — 2026-12-19

A further API check against the exact RustGIS `v0.11.0` tag confirms the engine command surface declares `table.remove table` (alongside `info.project` and `layer.addData`). The command surface and engine/UI test code exercise `table.remove` with a table name. This corrects the earlier assumption that no table-removal command had been found. It provides a candidate cleanup operation for temporary project-level tables created during staging.

This is API-surface/source-test verification, not yet an end-to-end plugin transaction test. Before using it in the importer, verify exact name resolution, behavior with duplicate table names, undo/redo interaction, and cleanup after partial import failure. Since tables are project-global rather than map-local, stage only uniquely named importer-owned tables, snapshot the pre-existing table inventory, and remove only tables positively identified as created by the current import attempt. Never delete a pre-existing table to make a name available. No executor is implemented yet.


### Corrected APRX preview CI and package verification — 2026-12-19

Unified importer PR #5 head `2e6508137245dc412370e23828d64029fb234448` passed the complete Linux, Windows, and macOS workflow in [run 50457171899](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50457171899). The Windows `.rgplugin` artifact `17297352270` was inspected; the archive passed ZIP CRC validation and includes the planner module, manifest command, and Windows converter binaries. These checks validate CI and package structure only. They do not claim desktop installation, runtime execution, live FileGDB reads, or native project reconstruction.

The PR remains draft and unmerged. The next implementation milestone is an append-only reconstruction engine with explicit transaction boundaries, safe rollback of importer-owned resources, and tests proving pre-existing project content survives failures. ArcGIS Pro, ArcPy, and Esri licensing remain prohibited as primary-workflow prerequisites.


### RustGIS v0.11.0 append-only transaction API audit — 2026-12-19

Source inspection against the exact `opengeos/RustGIS` `v0.11.0` tag confirms the candidate command surface: `map.new` creates and activates a uniquely named map; `map.remove` removes a named map but protects the project's last map; `map.activate` restores a named map; `layer.addData` adds a source to the active map; `layer.remove` accepts layer IDs; `group.add` and `group.setParent` create and organize groups; `info.project` reports map names and project-level standalone-table IDs; and `table.remove` accepts a table ID. The table-removal implementation explicitly says a name selects the first matching table, so a transaction must capture and remove newly created numeric table IDs, not rely on names.

Proposed transaction boundary: snapshot existing map names and table IDs, create a uniquely named staging map, populate only that map, capture each new project-level table ID from `info.project`, validate the staging map, and on failure remove only those new table IDs plus the staging map; finally reactivate the original map. This is still a source-audited design, not an implementation. The outstanding checks are asynchronous Add Data completion/failure, per-step inventory consistency, exact layer/table creation behavior, undo/redo, and proof that all pre-existing project resources survive injected failures. No ArcGIS Pro/ArcPy/Esri license is required or permitted.


### APRX structural group handling — 2026-12-19

The native import plan now distinguishes `CIMGroupLayer` structural nodes from data-bearing layers. A group with no data connection is planned as `create_group`, not `skip_unverified_source`; child layer order and parent references remain in the plan. The group and nested fixture is updated accordingly. This is a planning correction only: native group construction is not yet implemented, and exact-head cross-platform CI is pending for commits `9262e597a76f98f6499737ee797cfb019652638e` and `bddd28d4dfbbe5aec3738caf451d3812b48c6166`.


### Native group API detail for APRX reconstruction — 2026-12-19

RustGIS v0.11.0 `group.add` accepts `name`, `parent`, and `layers` (layer names or IDs); supplied layers are moved together into the new group in their existing drawing order. `group.setParent` accepts a group identifier, parent group identifier or null, and optional `before` layer/group position. The likely construction sequence is to add data-bearing layers first, create group nodes using captured layer IDs, then set nested parent relationships and explicit sibling positions. Capture returned group IDs because names are not safe identifiers. This is source-verified behavior only; live ordering and rollback tests remain outstanding.


### Exact-head APRX import-plan validation — 2026-12-19

Unified ArcGIS Import PR #5 exact head `9f0127f5fab28ad35340655a17365ca75bc58d8a` passed Windows, macOS, and Linux in [CI run 50457888488](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50457888488). All three platform artifacts were downloaded and inspected: Windows `17297482009`, macOS `17297806176`, Linux `17297885615`. Each outer archive and inner `.rgplugin` passes CRC validation; each package contains 19 entries, the APRX planner, root dispatcher, manifest preview command, and platform-specific converter binaries. All 14 packaged Python files compile for each platform.

This verifies the read-only import-plan code at this exact head and its cross-platform package contents only. It does not establish desktop installation, runtime execution, live FileGDB catalog access, or native map/group/layer/table reconstruction. The next implementation must preserve append-only semantics and transaction-safe cleanup. The primary importer remains fully independent of ArcGIS Pro, ArcPy, and Esri licensing.

### Native importer command bridge and staging-map constraints — 2026-12-19

The process-plugin SDK exposes synchronous `host.run(command, params)`, allowing ArcGIS Import to orchestrate native RustGIS v0.11.0 commands directly. Source audit confirms `map.new` appends/activates a uniquely named map and returns its name; `map.remove` refuses to delete the last map; `map.activate` and `map.move` support restoring the original active map and imported map order. `info.project` exposes active-map layer/group inventories and project-global standalone-table IDs.

FileGDB `layer.addData` must specify the selected catalog item with its `layer` parameter. A workspace-only add can add multiple datasets. Geometryless datasets become project-global tables with numeric IDs, while spatial datasets become active-map layers. The importer must inventory-diff after each operation, validate exactly which resources were added, and clean up only IDs created by the current transaction. `group.add` returns numeric group IDs and accepts layer IDs; `group.setParent` supports nested group placement. Mixed sibling ordering still requires executable tests.

Proposed isolated transaction: snapshot existing map names and table IDs; create one staging map per planned APRX map; add individually selected datasets; capture all new layer/table IDs; create groups and set parent/order relationships; validate; then keep the new maps appended. On any failure, remove only newly created standalone tables and staging maps, then reactivate the original map. The implementation must handle unexpected multi-layer adds, partial FileGDB failures, duplicate names, and injected failures without touching pre-existing content. This remains a design, not an implemented executor. ArcGIS Pro, ArcPy, and Esri licensing remain prohibited prerequisites.


### Stable CIM identity keys and duplicate group-name safety — 2026-12-19

The active unified import planner now includes internal object keys derived from CIM part paths and object paths for each map, layer/group, table, and parent group. Display names are not unique, so they must never be used as reconstruction identifiers. A regression test with two same-named groups confirms that their children retain distinct parent identities.

Exact unified PR #5 head `d78d0a18f96225ec1847ceba888d79e9a0844cea` passed Windows, macOS, and Linux in [CI run 50458668434](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50458668434). Artifacts Windows `17297507835`, macOS `17297887063`, and Linux `17298440539` passed outer/inner ZIP CRC checks; each contains the planner, preview command, root dispatcher, and platform-specific converter binaries; all 14 Python files compile. These are package checks, not desktop runtime or reconstruction acceptance.

Future execution must use stable CIM keys for internal associations and RustGIS numeric IDs for created resources. Map tab order is not yet preserved by the planner; this must be implemented or explicitly reported before fidelity claims. Native group ordering, mixed empty/non-empty groups, rollback, and live FileGDB behavior still require executable tests.

### Stable CIM identity validation — 2026-12-19

Importer PR #5 exact head `d78d0a18f96225ec1847ceba888d79e9a0844cea` passed all three CI platforms in [run 50458668434](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50458668434). Stable identities based on CIM part and object path now distinguish maps/layers/groups/tables even when names duplicate; the new regression test verifies children of same-named groups remain distinct.

Windows `17297507835`, macOS `17297887063`, and Linux `17298440539` artifacts were inspected. All ZIP CRC checks passed; all packages include the planner and preview command, with 14/14 Python files compiling. This is still planner and packaging validation only. Do not claim desktop installation, live FileGDB execution, native reconstruction, rollback, or fidelity. The importer must remain usable without ArcGIS Pro, ArcPy, or an Esri license.

### Native group rollback constraint clarified — 2026-12-19

RustGIS v0.11.0 source confirms `group.add` returns a numeric group ID and moves specified layer IDs together in drawing order. `group.setParent` uses group IDs and supports a `before` anchor, but a group anchor resolves to its first child layer; empty groups cannot serve as anchors. `group.remove` recursively removes the group's layers and subgroups, so it is unsafe as a generic rollback operation. The safe rollback boundary is the whole newly created staging map, plus explicitly captured transaction-created project tables by numeric ID.

`info.project` exposes layer IDs, group IDs, parent/child membership, map names, active map, and standalone table IDs. `map.new` returns the unique new map name and activates it; `map.move` takes a zero-based destination index. These semantics narrow the implementation plan but do not prove runtime ordering behavior. Keep empty-group and mixed sibling-order cases as explicit tests/limitations. No executor is implemented yet.


### APRX execution schedule: validation-only stage — 2026-12-19

A pure schedule builder now exists in the unified importer branch. It turns a fully ready append-only plan into symbolic native-command operations, validates stable CIM identities and package-contained FileGDB paths, and deduplicates project-global tables. It is intentionally non-executing (`execution_enabled: false`). The first review identified that nested group parent links still need explicit `group.setParent` schedule entries; no transaction runner, live command invocation, or rollback has been implemented. Keep the read-only preview as the only user-facing workflow until schedule correctness, mock transaction/failure tests, exact-head cross-platform CI, and eventual RustGIS desktop tests are complete.


### Nested group schedule correction — 2026-12-19

The validation-only APRX schedule now represents nested group parenting with explicit symbolic `group.setParent` operations after group creation, keyed by stable CIM identities, and rejects cyclic parent graphs. This is not runtime execution: numeric RustGIS IDs are not resolved, no mutation command is called, and no rollback has been tested. Empty groups and mixed sibling ordering remain fidelity risks. Keep execution disabled pending exact-head CI, a mockable transaction runner with failure injection, and RustGIS desktop validation.


### FileGDB Add Data partial-result constraint — 2026-12-19

RustGIS v0.11.0 `layer.addData` may return a combined `layers`/`tables` response after multiple FileGDB reads. Individual failures can be reported while other datasets are still added, so a successful command response is not sufficient evidence that the requested catalog item was the only resource created. Any future runner must diff full `info.project` inventories before and after every add, accept only the exact expected new layer/table IDs, treat partial or extra results as transaction failure, and roll back importer-created resources only. This behavior is source-audited in `crates/engine/src/cmd/layer.rs` at RustGIS tag `v0.11.0`; live runtime confirmation remains required.


### APRX mixed outline order and empty-group limitation — 2026-12-19

The symbolic schedule now places top-level and nested groups relative to the next mixed sibling via `group.setParent` and stable node keys. Empty groups cannot serve as `before` anchors in RustGIS v0.11.0, so the scheduler refuses a sequence that requires such an anchor instead of silently producing a wrong outline. This is still validation-only and has not been run against a live project. Exact sibling order, empty-group support, and transaction rollback remain gated.


### APRX schedule validation hardening (2026-12-19)

The importer schedule builder now rejects malformed layer/group sibling-order paths before deriving mixed-outline placement. Order paths must be arrays of non-negative integer indexes; a focused regression test covers malformed input. The previous exact-head run 50460060188 passed all three platforms, but this hardening is newer and requires its own exact-head CI. The preview remains read-only and the schedule remains non-executing. Native transaction execution, resource inventory diffing, rollback, and RustGIS desktop fidelity remain future gates.

### PPKX nested FileGDB extraction regression — 2026-12-19
The unified ArcGIS Import PPKX inspection path extracts the package into a temporary directory before analyzing embedded APRX content. A user-reported real-world failure occurs in the bounded 7-Zip writer's destination-containment check while creating a nested File Geodatabase member. The exact cause is not yet established, and no relaxation of containment or archive safety is approved.

The unified importer PR #5 now adds a synthetic nested-FileGDB 7-Zip regression test and privacy-preserving extraction tests for the two private PPKX fixtures. Its CI workflow conditionally checks out `kraroed/rustgis-arcgis-test-fixtures` when `ARCGIS_FIXTURES_TOKEN` is configured. The real-fixture tests explicitly skip if the token is unavailable; skipped tests are not acceptance evidence. CI failure messages withhold private member names and paths.

**Next acceptance gate:** configure `ARCGIS_FIXTURES_TOKEN` in the unified repository and execute the real-fixture inspection test, then request the user's RustGIS desktop retest of Inspect. Validate explicit full Extract against the real fixtures separately. Do not promote PR #5 out of draft until the private-fixture and user acceptance gates are resolved.

**Exact-head CI result — 2026-12-19:** Unified PR #5 head `e358c1c31bab8e2842f7bd77256449f1cec871c4` passed Windows/Linux/macOS in [run 50510095346](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50510095346); the synthetic nested FileGDB extraction regression passed. The two real-fixture tests were skipped on every platform because `ARCGIS_FIXTURES_TOKEN` is not configured in the unified repository. The Windows artifact `17318627195` was structurally inspected (outer SHA-256 `180b0a06241fb02fd1f49f3d31b3c7fb37b7f6f4d439e44cfdffd9deb2d701b7`; inner `.rgplugin` SHA-256 `dcb07854cd9ac6183e22bb156f3442a20572c74d798c30f598e311c66fd863de`; 20 entries; 15 Python files compile; RustGIS 0.11.0; files-only permission). This is not real-fixture acceptance and is not ready for user retesting. Configure the repository secret and rerun both private-fixture tests before changing the production extraction code or claiming the reported defect resolved.

**Selective inspection and archive-safety correction — 2026-12-19:** Inspect now materializes only embedded APRX members and creates empty placeholders for exact FileGDB workspace roots; it no longer invokes full package extraction or decompresses FileGDB components. This preserves package-membership classification but does not verify datasets. Archive preflight also rejects directory-marked symlinks/junctions and special members before the directory fast path. Exact PR-head run [50511679413](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50511679413) passed Windows/Linux/macOS on code head `34698a4c1647d9ee9b7171017e8fb6f2185995fb`. The synthetic inspection and archive-safety regressions passed. The private real-fixture inspection test was skipped on all platforms because `ARCGIS_FIXTURES_TOKEN` is not configured; this is not real-fixture acceptance. Windows artifact `17319865062` passed ZIP integrity checks (outer SHA-256 `7267208e50eb27320923715b6391b774c7b2bca96674fe25393a6bd94fdadd12`; inner `.rgplugin` SHA-256 `fb877856b3144bedbc91c524d5e4be8e03a0bdb9338917053b4b32e727dd20c8`; 20 entries; 15 Python files compile; RustGIS 0.11.0; files-only permission). PR #5 remains draft; no user desktop acceptance is claimed.

**Real-package desktop acceptance — 2026-12-19:** The user installed the supplied Windows selective-inspection test build (artifact `17319865062`; inner `.rgplugin` SHA-256 `fb877856b3144bedbc91c524d5e4be8e03a0bdb9338917053b4b32e727dd20c8`) and successfully ran **Inspect ArcGIS Project Package** on the previously failing `Make_a_layout.ppkx`. User-reported result: `Completed — Inspected Make_a_layout.ppkx: 113 resource file(s) found.` This closes the user desktop acceptance gate for Inspect on this fixture. The count is an inspection report count, not evidence that every resource was extracted, opened, or dataset-verified. The separate full Extract operation remains unverified and is the next user acceptance step. PR #5 remains draft; private-fixture CI remains skipped until `ARCGIS_FIXTURES_TOKEN` is configured.


### RustGIS source-head refresh — 2026-12-19 17:27Z

The latest published upstream release remains `v0.11.0` (published 2026-12-14; tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`). Upstream `opengeos/RustGIS` `main` has advanced to `3881536d795b750420fe378db8c53297bc9fc129` (2026-12-19 16:27:18Z). The latest commit changes LAS/Zarr WKT handling to report dropped vertical CRS information; review of its diff found no change to the process-plugin SDK, PPKX package extraction, archive safety, or native package Add Data behavior. The prior unreleased native ArcGIS package Add Data capability remains upstream-only and is not part of the published v0.11.0 target. No importer code or compatibility target change is justified by this source-head update.

## Real-package Import workflow extraction failure — 2026-12-19

The user tested the two-input **Import ArcGIS Project Package** workflow with `Make_a_layout.ppkx` and an empty destination. It failed with `Package path escapes destination: p20/make_a_layout.gdb/a00000001.gdbindexes`. This is the full import/extraction workflow, not the previously accepted Inspect action. The user's UI exposes two required fields (PPKX path and empty destination); do not ask them to find a separate Extract action.

Unified importer fix commits: `719d9c804c043e1d0134775060c9f7676f9517ba` updates destination containment checks to use resolved paths with platform-native `normcase/commonpath`; `2449ff35ac8d984334800952d9380fec571e8127` adds a synthetic 7-Zip nested FileGDB `.gdbindexes` regression. This preserves fail-closed behavior for different roots/drives and does not weaken archive traversal, symlink, junction, collision, special-member, or size protections. The precise platform-specific cause of the false rejection is not yet proven. Exact-head cross-platform CI, Windows artifact inspection, and a user retest remain pending. Private-fixture CI remains unavailable until `ARCGIS_FIXTURES_TOKEN` is configured.

Inspect desktop acceptance remains passed for `Make_a_layout.ppkx` (113 resource files reported). It does not imply extraction, dataset readability, native project reconstruction, or fidelity acceptance.

### Nested FileGDB extraction containment fix — exact-head verification — 2026-12-19

Unified importer PR #5 exact head `fc978eb8122a2d78876aed71a17e05439e3591ed` passed Windows, Linux, and macOS in [run 50515653750](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50515653750). Preserved package importer tests: 59 passed per platform with one expected duplicate-member warning. Unified plugin foundation: 50 passed and one private-fixture inspection test skipped per platform. Helper protocol: 13 tests per platform; Windows passed all, Linux/macOS each skipped five platform-specific fixtures. Private fixture checkout was skipped because `ARCGIS_FIXTURES_TOKEN` is not configured, so this is not private real-package CI acceptance.

Windows artifact `17320737246` was downloaded and inspected: outer and inner ZIP integrity passed; 20 plugin entries; `plugin.json`, requirements, 15 Python modules, and both Windows converter binaries present; all 15 Python modules compile. Inner `.rgplugin` SHA-256 `8902df451b25cded04c95fe3e6a551a23e206bab0bad6143382a15779a00af3e`. Manifest targets RustGIS `0.11.0` and requests `files` permission only. The artifact is structurally verified but not desktop-installed or real-fixture-tested.

The Windows artifact is ready for the user's retest of the same two-input **Import ArcGIS Project Package** workflow with `Make_a_layout.ppkx` and a newly empty destination. Inspect acceptance remains distinct and already passed (113 resource files reported). Successful extraction must be followed by a destination-content check and separate dataset-readability verification. PR #5 remains draft; no full project reconstruction or fidelity acceptance is claimed.


## APRX project reconstruction — current acceptance boundary (2026-12-19)

The user has now confirmed a successful full extraction of the representative `.ppkx` package: **113 resource files extracted** to a newly empty destination. The user then ran **Verify Extracted Project Data** and reported `status: verified`: 2/2 embedded APRX files readable; 2/2 FileGDB workspace catalogs read; 4/4 dataset references resolved and found; zero missing, unverified, ambiguous, unresolved FileGDB, or non-FileGDB references. The verifier used RustGIS `info.fileLayers` with its native FileGDB reader and supported GDAL fallback. The report privacy flags confirmed no project names, workspace paths, dataset names, connection strings, or raw CIM were included.

These results close the representative package's extraction and **catalog-name verification** acceptance gates only. They do not demonstrate loading the four datasets into maps, validating feature rows/geometry/fields, loading standalone tables, reconstructing map/group relationships, converting layouts/styles, or visual fidelity.

The next approved implementation work is documented in the unified importer branch's `NATIVE_APRX_RECONSTRUCTION_DESIGN.md`. It specifies a preflight-first, append-only, staged-map approach against published RustGIS v0.11.0, with transaction-owned identity tracking, safe cleanup, per-map partial-commit reporting, and fault-injection tests. No runtime host-mutation code has been enabled. The current APRX executor remains a pure schedule builder.

At this review, unified ArcGIS Import PR #5 remains **open and draft** at head `741bfc4ec70c10e89565bd41d80cbaebc54cf7a9`. Its latest exact-head workflow run [50555603527](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50555603527) is pending; the preceding documentation-head run [50555573758](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50555573758) is in progress. Private fixture checkout remains skipped when `ARCGIS_FIXTURES_TOKEN` is unavailable; that is not real-fixture CI acceptance. Keep PR #5 draft until all applicable CI, artifact, desktop runtime, conversion, and fidelity gates are satisfied.


## APRX scheduler CI gate update — 2026-12-20

The pure per-map scheduler continues to reject executable standalone-table actions; resolved standalone tables must be explicitly deferred because published RustGIS v0.11.0 table-add semantics are not yet verified. Exact-head run [50556859280](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50556859280) found that the second map in one synthetic regression fixture still used the obsolete `add_table` action. The fixture was corrected in commit `5455cb64657b330a5e513b04b42a00d4b6932108`; production validation was not weakened. Fresh exact-head cross-platform CI and artifact inspection are pending. Private real-fixture checkout remains a separate acceptance gate. The executor remains a non-executing schedule builder; no native project mutation is enabled.

## APRX cross-platform validation boundary — 2026-12-20

The unified importer schedule/plan code at PR #5 head `063a5fe044514cc9cd203f6eac7db1` passed Windows, Linux, and macOS CI. All three produced artifacts whose package structure, manifest, entry safety, and platform binary formats were inspected; normalized non-binary contents match across platforms. Private PPKX fixtures remained unavailable to CI and their tests were skipped. This is not desktop installation, runtime import, data-content, project reconstruction, or visual-fidelity acceptance. PR #5 remains draft; next step is a fake-host transaction lifecycle with deterministic fault injection while actual host mutation stays disabled.
## APRX fake-host boundary — 2026-12-20

A test-only RustGIS v0.11.0 host command model is being added outside the plugin package. It models the published map-name, active-map inventory, layer/group ID, and map save/import response contracts with deterministic mutation faults. It is not production code and does not call or mutate a real RustGIS project. The next gate is a transaction lifecycle runner and comprehensive rollback/partial-commit tests; actual host mutation remains disabled.

### RustGIS release/source refresh — 2026-12-20

The upstream Releases API was rechecked: `v0.11.0` (published 2026-12-14; tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`) remains the latest published release. Upstream `main` is now `dc0e4ed05df23cb7f6810e356d76301b2c83e7e6` (2026-12-20T01:50:12Z). The published v0.11.0 `info.fileLayers` source still returns catalog names/count, not per-dataset byte sizes or feature counts. Current unreleased main extends the catalog response with raster and truncation information and documents multiple selected package datasets for native Add Data; neither changes the v0.11.0 runtime target or provides APRX reconstruction. The budget prototype therefore continues to derive conservative workspace byte bounds from the extracted package inventory, not from native per-layer statistics. No newer published release or installed desktop build was tested.

### APRX fake-host deadline and inventory gate — 2026-12-20

The unified importer now has a test-only monotonic guard around every fake-host request when calibration is supplied. Normal requests preserve a shared cleanup reserve; rollback/restoration requests consume it. Layer-add calls include the inventory-derived workspace byte upper bound, and the estimator rejects insufficient cleanup calibration. The inventory mapper cross-checks matched workspace identity and counts only package-inspector FileGDB components. Corrected PR #5 head `8567d5504014df2388f8fb25b1ff86cd4f7a6720` passed Windows/macOS/Linux in [run 50570988332](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50570988332): 124 unified tests per platform (one private fixture test skipped), 62 preserved package importer tests per platform, and 13 helper-protocol tests per platform. All three artifacts passed archive, manifest, path-safety, binary-format, and cross-platform source-content inspection. This is a fake-host safety model only: no live host mutation, calibrated desktop timing, native project reconstruction, or fidelity acceptance is claimed.


## APRX group-depth and order-path preflight — 2026-12-20

The unified importer now enforces the published RustGIS v0.11.0 eight-level group ceiling in the read-only plan builder before schedule construction. The planner and executor share one `RUSTGIS_MAX_GROUP_DEPTH = 8` constant; the executor checks all structural groups, including deferred groups, and the fake host/outline reconstruction consume the same constant through the executor. The planner rejects empty or malformed order paths, duplicate sibling paths, missing/non-group parents, parent-inconsistent path prefixes, inconsistent declared depth, and cyclic group ancestry. The executor retains independent preflight checks before any host operations can be generated.

New regressions cover the eight-level boundary, rejection of a ninth group (including a deferred group), multiple layers inside nested groups, and multiple empty groups at root and nested levels. Exact code head `b317d87fb2f5e262010170c334e2c8c36eca2bd5` passed Windows/macOS/Linux push CI [50643747079](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50643747079) and PR CI [50643752370](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50643752370): 178 unified tests ran per platform; 177 passed and one private real-PPKX inspection test was skipped. All three PR artifacts were inspected; detailed hashes and package checks are in the importer `PROTOTYPE_STATUS.md`.

This closes the planner/executor structural-preflight and fake-host regression gate only. The CI fixture checkout was skipped because `ARCGIS_FIXTURES_TOKEN` is not configured, so real PPKX nested `CIMGroupLayer.Layers` direction remains unverified. No live RustGIS Desktop behavior or native project reconstruction is accepted. Keep PR #5 draft, manifest permissions `files`-only, and `execution_enabled=false`.

The importer documentation refresh at head `68afcc3321f871eb9562ccd00945eb65748a3fe7` also passed docs-inclusive push CI [50644348355](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644348355) and PR CI [50644353193](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644353193) on Windows/macOS/Linux. This confirms the Markdown workflow path filter; the code and artifact evidence above remains tied to tested code head `b317d87fb2f5e262010170c334e2c8c36eca2bd5`.


## APRX native-ID and outline-inventory integrity — 2026-12-20

The test-only transaction runner now requires non-negative numeric IDs in RustGIS `info.project` layer/group/table inventories and rejects missing, boolean, string, negative, or duplicate IDs before dictionary construction. The outline reconstruction independently rejects duplicate layer-order IDs, malformed group IDs, missing group-child layer references, and duplicate layer membership. This prevents ambiguous IDs or memberships from being silently collapsed during mixed-outline comparison.

Exact code head `d604cf7bb0e8c54e7bce859f5725550a2750604a` passed Windows/macOS/Linux push CI [50644993168](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644993168) and PR CI [50644997113](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644997113): 183 unified tests ran per platform; 182 passed and one private real-PPKX inspection test was skipped. All three PR artifacts were inspected; hashes and package checks are recorded in importer `PROTOTYPE_STATUS.md`.

This remains fake-host/test-only evidence. Private real-PPKX inspection remains skipped because `ARCGIS_FIXTURES_TOKEN` is not configured. Nested `CIMGroupLayer.Layers` direction and live RustGIS Desktop behavior remain unverified. Keep PR #5 draft, manifest permissions `files`-only, and `execution_enabled=false`.

The importer documentation refresh at head `68123f79bcabb9a9dc5f5e48a713da23a31dc556` passed docs-inclusive push CI [50645527833](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50645527833) on Windows/macOS/Linux. Its PR run [50645532979](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50645532979) passed Windows/Linux; the macOS job remains queued.


### RustGIS upstream refresh — current-main reconciliation — 2026-12-20

The latest published RustGIS release remains **v0.11.0**, published 2026-12-14 at tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`. Current upstream `main` is `35ae86ec7eb1aaedb84649d9cb84986462b4863e` (2026-12-20T20:10:52Z), 55 commits ahead of the previously recorded source head `dc0e4ed05df23cb7f6810e356d76301b2c83e7e6`.

A targeted source comparison for this importer task found:

- `crates/plugins/src/lib.rs` and `crates/plugins/src/process.rs` are byte-identical between v0.11.0 and current main. The published process-plugin runtime contract and timeout behavior used by this prototype are unchanged.
- `crates/plugins/src/manifest.rs` has evolved (including additional parameter kinds and dialog behavior), but the permission enum remains `edit`, `files`, and `network`. The importer remains correctly scoped to the published v0.11.0 ABI and `files`-only permission.
- `crates/engine/src/cmd/arcgis.rs` changed callback-port validation only; no impact on APRX inspection or the current process-plugin workflow.
- Current main adds native ArcGIS package Add Data implementation in `crates/engine/src/cmd/packages.rs`, including package extraction and adding selected datasets. This is unreleased source-head capability, not available in the v0.11.0 support baseline and not a replacement for the importer’s APRX/CIM inspection, dependency analysis, or fidelity reporting.
- No reason was found to change the importer’s v0.11.0 compatibility target or enable host mutation. No current-main build was installed or tested.

This refresh supersedes the earlier `dc0e4ed...` current-main reference above for the date of this review. The nested `CIMGroupLayer.Layers` serialized direction remains unresolved and is independent of these upstream changes.

### Official PPKX acceptance-fixture provenance — 2026-12-21

The two private acceptance-fixture names were matched to official Esri tutorial sources: `Make_a_layout.ppkx` corresponds to the [Make a layout quick-start tutorial](https://doc.esri.com/en/arcgis-pro/latest/get-started/add-maps-to-a-layout.html) (ArcGIS Online item `e17cdd54fe5b4cac9d84ecbfbd1ec159`), and `Stormwater_Utility_Network.ppkx` corresponds to [Get started with ArcGIS Utility Network for stormwater](https://learn.arcgis.com/en/projects/get-started-with-arcgis-utility-network-for-stormwater/) (item `b279eb6f6f2140048b371cc3564c200a`). The published Make a layout Contents-pane screenshot shows layout elements rather than a map's nested layer tree. The stormwater screenshot shows GPS Points/symbology; its text mentions Dirty Areas under Stormwater Utility Network but does not publish the complete expanded group-child sequence. Thus provenance is established, but neither screenshot supplies the same-map expected nested-group order needed to validate serialized `CIMGroupLayer.Layers` direction. Keep that fidelity gate open; do not infer direction or alter the planner. Full assessment is in the importer design/status docs. No code, runtime, or permission changes follow from this discovery.

 
### Private fixture CI credential and verification update — 2026-12-21

The user confirmed that the unified importer repository's `ARCGIS_FIXTURES_TOKEN` Actions secret is configured with read-only access to the private fixture repository. Importer PR #5 head `402848a066c572de64aeb3abf0237030ae291438` now adds fixed-schema aggregate-only logging and privacy assertions to the real-fixture test. The prior importer runs [50818672941](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50818672941) and [50818664227](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50818664227) predate the user's secret configuration; their private-fixture checkout steps were skipped and are not real-fixture validation.

**Current gate:** fresh exact-head push and PR CI for `402848a066c572de64aeb3abf0237030ae291438` must demonstrate successful private checkout on all three platforms. Review only sanitized aggregate log output and privacy flags. Group/nested counts can establish structural presence, not nested child order direction. Keep PR #5 draft, host execution disabled, and manifest permissions files-only.

 
### First fixture-enabled CI attempt — schema assertion correction — 2026-12-21

The fresh importer run successfully checked out the private fixture repository on all three platforms. The Linux PR job then failed at a stale test assertion expecting `archive_format` at the package-report root; the actual report schema places it under `inspection_summary`. The failure occurred before APRX graph parsing/aggregate assertions and is not a parser failure or fixture finding. Importer PR #5 head `8dca0853aaff986cd8286961d5abe897a6262ded` corrects the assertion. Fresh exact-head push/PR CI is now required; do not accept the previous run as fixture validation.

 
### Real private-fixture nested-group evidence — 2026-12-21

The corrected importer fixture-enabled runs now pass the package inspection (13 tests) and unified plugin foundation (184 tests) on Linux and Windows, for both push run [50823828554](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50823828554) and PR run [50823836815](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50823836815). Private fixture checkout and both test steps succeeded; privacy assertions passed before aggregate-only output. The macOS jobs were still queued at documentation time, so full three-platform CI remains pending.

Sanitized aggregates for fixture indices 1/2/3 respectively report group-layer counts 0/0/12 and nested map-layer reference counts 0/0/46. The third fixture reports 72 layer-tree nodes, 72 resolved references, and zero unresolved references. These aggregate counts confirm actual nested group structures in a real private package, but they do not reveal private fixture contents or establish serialized sibling direction versus ArcGIS Contents-pane visual order.

Importer documentation was updated at commit `360b4f77f290b688698575ec97fe0cce5d14b53c`. Keep planner ordering provisional until an independent complete same-map expected Contents-pane sequence is available. PR #5 remains draft; host execution remains disabled; importer manifest permissions remain files-only. No ArcGIS Pro installation/license or user desktop testing is required.

 
### Group-child multiplicity investigation — 2026-12-21

Importer PR #5 now includes aggregate-only immediate-child multiplicity statistics for actual CIMGroupLayer instances: histogram, count of groups with multiple children, and maximum child count. The implementation groups internal graph records by map/object identity but emits only counts; the synthetic regression asserts both the child-count histogram and that no fixture names or paths enter the summary. Importer head is `448397c048e23a36e3a5bacfeaff69dc442c60f1`; fresh push CI run [50825501010](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50825501010) is pending, with the corresponding PR run expected from the same head. Prior real-fixture runs established 12 group layers and 46 nested references in the third fixture, but did not reveal how many groups have multiple children.

A further review of the official [Esri Make a geoprocessing model tutorial](https://doc.esri.com/en/arcgis-pro/latest/get-started/make-a-geoprocessing-model.html) confirms that the tutorial describes a ModelBuilder group layer containing a buffer layer, but its published page does not show the complete expanded same-map Contents-pane sibling sequence. That source therefore does not resolve serialized order direction. Do not infer ordering from it. Keep planner ordering provisional, PR #5 draft, host execution disabled, and manifest permissions files-only.

 
### Package-level group-child statistics wiring — 2026-12-21

Importer head advanced to `4d11f35f273eb7cc3825de8fdc218c7dc048a2a2`. The privacy-safe per-project group-child histogram, multi-child group count, and maximum child count are now propagated into the package-level APRX graph summary consumed by the private-fixture test. The test reads only these aggregate fields; the report does not include per-group identifiers, names, paths, or serialized order arrays. This fixes the aggregation boundary before fixture analysis. Fresh push/PR CI at this head must pass before accepting the added statistics.

 
### Graph privacy assertions before group-child logging — 2026-12-21

Importer head advanced to `6baaa191d8a0ac31549d1c4277087cb390ed3737`. The private fixture test now asserts every APRX graph-summary privacy flag—project/item names, member/workspace paths, connection strings, dataset names, and raw CIM—before emitting the aggregate group-child histogram and multiplicity counts. Package and import-plan privacy checks remain in place. Fresh exact-head push/PR CI is required to validate the completed aggregate-report path.

 
### Official group-layer visual-reference audit — 2026-12-21

Additional Esri documentation review did not produce the required nested-order oracle:
- The [ArcGIS Pro 2.7 ModelBuilder output screenshot](https://pro.arcgis.com/en/pro-app/2.7/get-started/whats-new-in-arcgis-pro.htm) shows a Contents-pane ModelBuilder group with one visible child. It confirms the group/child UI shape, but a one-child group cannot distinguish sibling ordering.
- The [Work with group layers documentation](https://pro.arcgis.com/en/pro-app/3.0/help/mapping/layer-properties/work-with-group-layers.htm) states that layers within a group can be in any order and that drawing order still applies; it does not define how serialized CIMGroupLayer.Layers array indices map to top-first or bottom-first Contents-pane order.
- The [Make a geoprocessing model tutorial](https://doc.esri.com/en/arcgis-pro/latest/get-started/make-a-geoprocessing-model.html) refers to a ModelBuilder group layer containing the buffer layer but does not publish the complete expanded sibling sequence for the same map.

Therefore no official visual source currently establishes nested serialized direction for the private fixture. Keep the planner's nested interpretation provisional. The new sanitized group-child histogram will establish whether real groups with multiple children exist, but counts alone are not order evidence.

 
### Group-layer statistics scope correction — 2026-12-21

Importer head advanced to `17b501463d6f6858d47d661b46095ba38d4cc2a1`. The initial child histogram counted only exact CIMGroupLayer nodes, while the planner's group classification includes any layer type containing GroupLayer. The graph summary now covers all recognized group-layer types, emits their type-count histogram, and computes child-count histogram/multi-child/max-child aggregates across those types. The package-level report propagates both histograms and counts. Synthetic regression coverage includes CIMGroupLayer and CIMSubtypeGroupLayer. This corrects aggregate scope only; it does not change parser behavior or ordering. Fresh exact-head push/PR CI must validate the change.

 
### CIMGroupLayer SDK semantics review — 2026-12-21

Esri's [CIMGroupLayer SDK reference](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1991.html) describes CIMGroupLayer as a "simple ordered collection" of other layers, and its [Layers property](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic2001.html) exposes the child layer URIs as a string array. This confirms that child sequence is semantically ordered and worth preserving exactly. The API reference does not state whether index zero is the first/topmost or last/bottommost item in the ArcGIS Pro Contents pane. It therefore strengthens the case for preserving raw serialized indices but does not resolve the direction question. Do not infer direction from the phrase "ordered collection."

 
### Group aggregate consistency checks — 2026-12-21

Importer head advanced to `590bfdf6fc4aae5b9053253db5f66a3b531c6d82`. The private-fixture test now fails closed unless (a) the group-layer type histogram count equals the import-plan group-layer count and (b) the group-child histogram's weighted total equals the graph's nested map-layer reference count. Both checks run before aggregate output. Fresh exact-head push/PR CI must validate these checks.

 
### Sanitized group-layer type allowlist — 2026-12-21

Importer head advanced to `c03bd8aacb4bf54448bf5cd18b2d5a0586846578`. The aggregate group-layer type histogram now emits only the fixed labels `CIMGroupLayer`, `CIMSubtypeGroupLayer`, or `OtherGroupLayerType`; unknown type strings from fixture CIM are not copied to CI output. A regression test injects a sensitive unknown type/object identity and asserts that only the fixed bucket appears. This is an additional privacy safeguard before interpreting group-child multiplicity. Fresh exact-head CI is required.

 
### Group-child accounting boundary — 2026-12-21

Importer head advanced to `5928ba5ba089726a34d0ebbf833b963b61c7f611`. The parser traverses nested layer collections beyond group layers (including other composite-layer definitions), so total nested map-layer references are not necessarily equal to group-child references. A separate group-child reference count is now emitted, and the child-count histogram is checked against that group-only count. Total nested references remain separately reported. This keeps the new statistics semantically scoped and privacy-safe. Fresh exact-head CI must validate.

 
### Completed private fixture structural analysis — 2026-12-21

Importer head `5928ba5ba089726a34d0ebbf833b963b61c7f611` passed the push workflow on all three platforms in [run 50827680534](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50827680534). All platforms checked out private fixtures, passed 13 package inspection tests, and passed 184 unified plugin foundation tests. Same-head PR run [50827693106](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50827693106) passed Linux and Windows; macOS was still queued at the time of this note.

Sanitized aggregate findings:
- Fixture indices 1 and 2 contain zero group layers.
- Fixture index 3 contains 12 group-like layers, all CIMSubtypeGroupLayer; no regular CIMGroupLayer instances were found.
- The third fixture contains 46 group-child references across those 12 groups. Child-count distribution: 1 child × 2 groups, 2 × 4, 3 × 2, 5 × 2, 10 × 2. Ten groups have multiple children; maximum child count is 10.
- All 72 map-layer references in the third fixture resolved; none were unresolved.

Privacy assertions and aggregate consistency checks passed before output. No private fixture details are disclosed. This is real structural evidence for CIMSubtypeGroupLayer only; it does not prove serialized sibling direction or validate ordinary CIMGroupLayer. Keep planner ordering provisional.

**Candidate visual oracle:** Esri's [Configure a map for ArcGIS Utility Network tutorial](https://learn.arcgis.com/en/projects/configure-a-map-for-arcgis-utility-network/) shows the original map's expanded subtype group with two children in the Contents pane and links to the matching public [Utility Network Display project package](https://arcgis.com/sharing/rest/content/items/7b4ffab427e4486582049184b062d9ce/data). Adding this package to the private fixture repo would enable a same-map serialized-versus-visible subtype-group comparison. The tutorial page identifies the screenshot as the initial project state, before later edits.

 
### Optional same-map subtype-group oracle test prepared — 2026-12-21

Importer head advanced to `104a0c63ee450851139d401f898bbdf8c51eb799`. A conditional fixture test is ready for Esri's public Utility Network Display project package. If present in the private fixture checkout, it captures the APRX graph in memory, selects the documented Structure Line CIMSubtypeGroupLayer, and compares its serialized child sequence with the tutorial's initial Contents-pane screenshot sequence. The test uses fixed generic failure messages and emits no group/child names, paths, object identifiers, or raw CIM. It skips until the optional package is added. Full package extraction remains prohibited.



### Subtype-group ordering oracle result — 2026-12-21

Importer code head `5c96e6450ce467457a7c579482d5047b3feb9ae8` changes only the optional visual-oracle test's selection logic: repeated instances of the documented subtype group are accepted only when every candidate yields the same ordered child signature. Missing candidates and conflicting signatures still fail with sanitized aggregate counts. Production parser and ordering logic were not changed.

The test successfully compares the serialized direct children against the published Esri Utility Network Display tutorial's initial Contents-pane sequence (Unknown, Pipe Casing). At subsequent documentation head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, the push Linux job passed and its logs show the oracle test passed, all 13 package-inspection tests passed, all 185 unified foundation tests passed, and private fixtures were checked out. Exact-head push Windows was still running and macOS queued; PR Linux/Windows were still running and macOS queued. The prior macOS jobs were cancelled by concurrency after documentation commits, not passed. See [push run 50834256605](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834256605) and [PR run 50834267245](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834267245).

Fixture index 4 has 14 group layers (2 CIMGroupLayer and 12 CIMSubtypeGroupLayer), 108 group-child references, 14 groups with multiple children, maximum child count 23, 130 resolved map-layer references, and zero unresolved references. These aggregate counts do not prove ordinary CIMGroupLayer ordering. The visual oracle validates the cited subtype-group case only. Keep ordinary group ordering and the general planner direction provisional until an ordinary group has an independent same-map visual oracle. PR #5 remains draft and unmerged; host execution remains disabled; manifest permissions remain files-only.


### Exact-head CI status refresh — 2026-12-21

At importer documentation head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, push Linux and Windows are successful; both executed and passed the subtype-group visual oracle, 13 package-inspection tests, and 185 unified foundation tests with private fixtures checked out. PR Linux is successful; PR Windows is still running; macOS is queued for both. This is not yet a complete three-platform push/PR pass. See [push run 50834256605](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834256605) and [PR run 50834267245](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834267245).

### Exact-head CI refresh — 2026-12-21

At importer head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, push Linux and Windows and PR Linux and Windows have all completed successfully. Both macOS jobs remain queued. All four completed jobs checked out private fixtures and passed the subtype visual-oracle, 13 package-inspection tests, and 185 unified foundation tests. The visual oracle executed rather than skipped and confirms only the documented `CIMSubtypeGroupLayer` case. Do not close the all-platform CI gate until both macOS jobs finish. See [push run 50834256605](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834256605) and [PR run 50834267245](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834267245).

Ordinary `CIMGroupLayer` ordering remains provisional. Esri's group-layer documentation states sublayers can be in any order but does not specify serialized array direction relative to Contents-pane order. The Madrid Solar example is not a valid same-map oracle because its workflow does not establish a matching saved source APRX/PPKX. Keep production ordering unchanged until a separate ordinary-group package/screenshot oracle is validated. PR #5 remains open, draft, and unmerged; host execution disabled; manifest permission files-only.


### Candidate ordinary-group visual oracle identified — 2026-12-21

A promising candidate is Esri's [Explore imagery — Temporal resolution tutorial](https://learn.arcgis.com/en/projects/explore-imagery-temporal-resolution/). Its instructions link the downloadable `Temporal_resolution.ppkx` package (ArcGIS item `b092d1ac4f5b456a939e9841ce334c2f`), state that the package opens with the Prey Lang map selected, and then direct the reader to inspect the expanded Time series group. The linked initial Contents-pane screenshot shows four direct children in this visible order: PS - Today 03-02-2026.tif; PS - Suspicious road activity 02-02-2021.tif; PS - Legal deforestation starts 04-29-2020.tif; PS - Pre-deforestation 01-04-2020.tif. This appears to pair an initial-state screenshot with its downloadable project package, making it a stronger candidate than the rejected Madrid Solar example.

This candidate is NOT yet an accepted oracle. The package bytes have not yet been obtained/inspected in this environment, so the group has not been confirmed as an ordinary `CIMGroupLayer`, and no serialized child order has been compared. Do not change production ordering. Next gate: obtain the exact public package, parse the matching Prey Lang map, confirm the Time series layer type and direct-child references, then compare the ordered child names against the screenshot. If package access or exact map matching cannot be established, record the candidate as blocked and keep ordering provisional.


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

**Validation status at this documentation update:** PR #5 remains open, draft, and unmerged. The new test commit is awaiting fresh exact-head push and pull-request CI. The prior documentation head `d587eac2ac1ce76bfd4359de34260fd53ec2c7e3` passed all three push and PR platform jobs; its CI cannot validate this newly added test. Keep host execution disabled, manifest permission files-only, and all ArcGIS Pro/ArcPy/Esri-license dependencies out of the primary workflow.


### Latest exact-head CI refresh — importer 3452d890 — 2026-12-21

At importer head `3452d8902fb067f02905dc7cb7711f1ddae9aa45`, push run [50839301021](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50839301021) has completed successfully on macOS, Linux, and Windows. The ordinary-group regression test `test_ordinary_group_layer_children_follow_serialized_array_order` passed in all three push jobs. All three jobs checked out the private fixture repository. Three platform artifacts were uploaded (Linux, Windows, macOS); they have not yet been downloaded or inspected, so package integrity is not claimed.

PR run [50839313619](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50839313619) has successful Windows and Linux jobs; macOS remains queued at this update. The same ordinary-group regression test passed in both completed PR jobs, and both checked out the private fixtures. Two PR artifacts (Windows and Linux) were uploaded and have not yet been inspected. Keep the full PR cross-platform gate pending until macOS completes. PR #5 remains open, draft, and unmerged; branch `feature/license-free-aprx-inspection`; base `improvement/ppkx-inspection-coverage-report`; host execution disabled; manifest permissions files-only. No RustGIS installation, real-world conversion, or desktop visual acceptance was performed in this CI cycle.


## RustGIS v0.12.0 release and APRX reconstruction compatibility update — 2026-12-22

The latest published RustGIS release is [v0.12.0](https://github.com/opengeos/RustGIS/releases/tag/v0.12.0), published 2026-12-21 at tag target `143e916b667f8c49f614f86204360d83e338fac5`. This supersedes older ledger statements that v0.11.0 is the latest published release. The unified ArcGIS Import PR #5 intentionally retains `minRustgisVersion: 0.11.0`; release publication does not imply the user installed v0.12.0.

A source-level comparison of v0.11.0 (`277d8b3f0a659a79931e0eb1a58276c92b3691a7`) and v0.12.0 reviewed `docs/plugins.md`, `crates/plugins/src/manifest.rs`, `crates/engine/command-surface.txt`, and relevant group/layer/project command implementations. Plugin ABI remains version 1, the permission model remains `edit`/`files`/`network`, and the inspected native reconstruction commands remain present in both releases: `map.import`, `layer.addData`, `group.add`, `group.move`, `group.set`, `group.scaleRange`, `group.setParent`, `layer.group`, `layer.move`, and `info.project`. The inspected group-parent/move and layer-move implementations retain their v0.11 semantics.

RustGIS v0.12.0 adds native package-aware Add Data; v0.11.0's Add Data path refuses Esri package files. The v0.12.0 package path adds contained datasets but drops project-document resources (APRX, MAPX, LYRX, PAGX, MXD, and LYR). It does not reconstruct project maps, groups, order, layouts, or project metadata. Keep package data ingestion separate from APRX reconstruction and retain the v0.11.0 compatibility target unless a version change is explicitly approved and runtime-tested.

The existing planning-only reconstruction prototype is schema version 1 with a deterministic command schedule and fake-host transaction runner. Tests cover empty reachable maps, staging/save/import, stable IDs, nested groups, mixed outline ordering, failure injection, rollback, and budget preflight. This remains test-only; no production host adapter or real host execution is enabled. The proposed `edit` + `files` permission, install-prompt explanation, and disposable-project desktop test plan remain unapproved. Keep the packaged manifest files-only and PR #5 draft/open/unmerged.

Current exact importer head `b3394c0cce4fc17a72c9f4e1fb674203a048f763` contains documentation-only updates after validated code. Exact-head push run [51112108813](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51112108813) and PR run [51112124784](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51112124784) are pending at the time of this entry; suite governance run [51112126438](https://github.com/kraroed/rustgis-arcgis-interoperability-suite/actions/runs/51112126438) passed. Do not treat pending importer workflows as green. M4/M6 and the overall phase acceptance gates remain open because desktop installation, real-world conversion, output inspection, and fidelity review have not been performed.


### v0.11.0 native reconstruction command permission classification — 2026-12-22

The v0.11.0 source audit confirms the intended test-only transaction command set's permission effects: `map.new`/`map.remove`, `layer.addData`, `group.add`/`group.setParent`, and `map.import` require `edit`; `layer.addData`, `map.save`, and `map.import` require `files`. `map.activate` and `info.project` are view-only; `map.save` is view-only plus file output. Source: RustGIS v0.11.0 `CommandSpec::view`, effect derivation, plugin policy, and the relevant command registrations; detailed links are in `NATIVE_CAPABILITY_AUDIT.md` and importer `NATIVE_APRX_PERMISSION_AND_DESKTOP_TEST_PLAN.md`.

This resolves the permission classification, not user approval. The proposed `edit` + `files` permission and non-sandboxed process-plugin install explanation remain unapproved. Keep PR #5's manifest files-only and execution disabled until the user explicitly approves the change and disposable-project test plan.


## Nested group ordering investigation — 2026-12-22

A new candidate visual oracle was identified in Esri's [Configure a map for ArcGIS Utility Network tutorial](https://learn.arcgis.com/en/projects/configure-a-map-for-arcgis-utility-network/). The tutorial's Contents-pane screenshot shows the nested hierarchy `Water Utility Network` → `Dirty Areas`, with five direct children under Dirty Areas in visible order: `Disabled`, `Dirty`, `Error`, `Dirty and Error`, `Subnetwork Error`. The screenshot is reached after adding/reordering a separate Water Line layer; the tutorial does not reorder the Dirty Areas children before showing them.

Importer commit `32a558940c483dbf9377d67a386a95a24520d5ba` adds `test_utility_network_display_nested_ordinary_group_order_matches_esri_tutorial`. It uses the optional Utility Network Display package fixture and resolves the nested pair only if both are ordinary `CIMGroupLayer` objects in the same map, then verifies the five direct children and compares ascending serialized index order with the published screenshot. It emits only sanitized candidate counts and direction booleans on failure, does not extract the full package, and emits no fixture identifiers or raw CIM.

This is a test candidate, not an accepted result. Exact-head push and PR workflows must pass on macOS, Windows, and Linux with the private fixture checkout before accepting it. If the target group pair/child set cannot be resolved or the order differs, keep nested interpretation provisional and use only sanitized counts/type buckets to guide the next investigation. Do not change production ordering until the oracle passes. Ordinary direct-child ordering from Temporal Resolution and the Structure Line subtype oracle remain separate evidence classes.


### Nested-group oracle diagnostic refinement — 2026-12-22

The first broadened CI diagnostic still found zero target and parent label matches, so the visible Contents-pane labels have not yet been tied to CIM references. Importer commit `0522129b53f13fe6fe33cb52e4db5b4168962f08` refines the test to normalize candidate labels (case-folding and removing punctuation/spacing) and emit only counts for matching target/parent label tokens. This will distinguish a name-normalization mismatch from an absent candidate without logging private fixture names or paths. The nested group type and serialized order remain unknown pending exact-head CI.


### Replacement nested-group oracle — 2026-12-22

The proposed Dirty Areas screenshot was not usable as a map-layer graph oracle for the current Utility Network Display fixture: sanitized diagnostics found zero matching target labels in the parsed map-layer references. This does not establish how utility-network internal sublayers are represented; the candidate was dropped rather than treated as a CIMGroupLayer.

The replacement is the tutorial's initial-state Contents-pane screenshot at step 4. It shows `Water Distribution Editor` expanded with eight direct children in visible order: Light Gray Reference, Water Utility Network, Water Device, Water Assembly, Water Junction, Structure Junction, Structure Line, Water Networks. Structure Line is visibly a child group and its own two-child subtype order already has a passing visual-oracle test. Importer commit `14300636327776d16cbb52dc4e0185c9c2d778cf` adds `test_utility_network_display_nested_parent_group_order_matches_esri_tutorial` to compare the parent group's serialized order and verify the nested group child. This is pending exact-head three-platform CI; no production ordering change is authorized by the test alone.


### Nested parent candidate matching refinement — 2026-12-22

The first parent-label matcher found no matching CIM layer name in CI. The independent Structure Line subtype oracle passed, and sanitized fixture summaries confirmed group references, so this was a candidate-identification failure rather than an ordering result. Importer commit `ef459d6dd997f0db10ac1ad475b2e7685e5cf207` now anchors the parent through the parent-reference fields of the verified Structure Line child, then checks the eight-child screenshot signature and order. This remains pending exact-head three-platform CI; no production ordering change is included.


### APRX ordering scope clarification — 2026-12-23

The Utility Network Display screenshot heading `Water Distribution Editor` is a map heading, not a nested `CIMGroupLayer`. The exact map-root oracle at importer head `07358025a4043e395a1b4013ea6fa27d24cb7678` passed all three push platforms and found two matching map instances, each with the eight screenshot labels exactly once as resolved map-root references in the fixture's expected serialized sequence. The earlier nested-parent test candidate (`ef459d6dd997f0db10ac1ad475b2e7685e5cf207`) is superseded and is not part of the current importer head.

This result does not resolve generic `CIMMap.Layers` direction or generic `CIMGroupLayer.Layers` direction. Preserve serialized order, disclose the visual-direction uncertainty, and keep production ordering unchanged. The ordinary `Time series` group and `Structure Line` subtype-group tests remain separate, type-specific evidence.

