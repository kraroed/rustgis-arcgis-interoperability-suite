# Native Capability and Existing Converter Audit

**Audit date:** 2026-12-20  
**RustGIS target baseline:** 0.11.0  
**Status:** Preliminary source audit; M1 is not complete.  
**Evidence policy:** Source inspection is distinct from runtime installation, conversion, and visual-fidelity testing.

## 1. RustGIS native capabilities observed

| Capability | Finding | Implication |
|---|---|---|
| Shapefile input | RustGIS documents native .shp + .dbf (and .shx) support, including .prj CRS handling and ZIP workflows. | Do not build a duplicate Shapefile importer. Add only ArcGIS-specific metadata/fidelity support if the audit proves a real gap. |
| File Geodatabase | RustGIS has a native FileGDB reader in crates/data/src/filegdb.rs, with catalog listing, feature classes, tables, CRS, and geometry. | Use existing RustGIS data paths where available; do not ship a competing general-purpose .gdb reader. |
| FileGDB limitations | Native reader is 2D; multipatches become footprints with Z summary fields; curves are straightened; compressed tables, standalone raster fields, and newer sparse row layouts are unsupported natively. GDAL vector fallback is described for unsupported tables. FileGDB raster datasets use GDAL 3.7+ raster reading. | The .gdb workflow is primarily an audit/coordination/fidelity layer until a concrete missing workflow is proven. Reports must expose limitations and whether GDAL fallback was used. |
| Native style library | RustGIS uses .rgisstyle; native commands include style import and style file add/open workflows. | Target the native schema and use the documented import workflow where safe and supported. |
| Native layout | RustGIS uses .rgislayout; native layout.import accepts a path or JSON text. RustGIS has a full layout model and editing/export commands. | Target this schema and validate converted layouts through the native import workflow. |
| Project package | Published v0.11.0 has no native ArcGIS package reader; it recognizes .ppkx as unsupported. Upstream main at `dc0e4ed05df23cb7f6810e356d76301b2c83e7e6` retains native Add Data support for .ppkx/.mpkx/.lpkx/.mpk/.lpk and documents selecting multiple contained dataset paths, but this remains unreleased. | For the v0.11.0 target, retain the plugin's safe package inspection/extraction. For a later release containing the native feature, reuse native unpack/data-add behavior rather than duplicating it; project/APRX, map/layer definitions, styles, layouts, and external dependency interpretation remain plugin work. |
| Plugin model | RustGIS supports .rgplugin packages, manifest-declared tools, optional plugin tabs, process plugins, and Python process plugins. Tool groups can be nested using toolbox. | One manifest can provide the single ArcGIS Import tab and group tools under the requested sections. |

### 1.1 Saved-style symbol-layer limitation (confirmed)

A real RustGIS 0.11.0 application test exposed a gap not captured by the initial style-library audit. The unified ArcGIS Import plugin converted 87 items from the user's Watercolor `.stylx` library, and point symbols rendered correctly. Line symbols lost their layered/picture appearance and rendered as solid strokes; polygon symbols lost picture fills/strokes and rendered with thick black outlines.

Source inspection confirms that v0.11.0's `crates/engine/src/project.rs` `StyleItem` stores name, geometry, renderer, labels, transparency, and read bookkeeping, but does not store the layer's `fill_layers`, `line_strokes`, `stroke_levels`, or `fill_outline_level`. The native style save/apply/import workflow therefore cannot round-trip those properties through `.rgisstyle`.

**Approved response (2026-12-18):** the user approved a narrowly scoped change in the existing fork [kraroed/RustGIS](https://github.com/kraroed/RustGIS), with upstream contribution preferred. No new fork is to be created, and unrelated RustGIS development remains out of scope. See [RUSTGIS_STYLE_CAPABILITY_PLAN.md](RUSTGIS_STYLE_CAPABILITY_PLAN.md).

An existing branch `feature/saved-style-symbol-layers` at `c7fc76eb243945aa98a56422db5e610eac7fbe29` already contains promising work: StyleItem stack fields, save/apply/import wiring, `style-symbol-layers` capability declaration, picture-marker capability handling, and polygon-boundary stacked-stroke rendering/tests. It is not yet validated. It was 28 commits ahead and 65 commits behind current upstream main (`5fbd7d7ec2b456a68af888643369ce0bf116f7ef`). Its changes have now been ported as six focused commits across 15 files to `feature/saved-style-symbol-layers-upstream` at `15d754aabbf5c7254320e93cbf1bbb4136880c6f`, based exactly on that upstream main commit. Draft upstream PR [#4910](https://github.com/opengeos/RustGIS/pull/4910) is open. The port includes the generated project schema update and a `style.apply` regression test that checks picture fills, picture strokes, and level settings are restored. Its CI workflow is currently `action_required`; no Rust test jobs have run. The capability remains unvalidated until CI and real Watercolor round-trip tests pass.

### 1.2 ArcGIS package support in current upstream main (not in the published baseline)

**Compatibility review date:** 2026-12-18  
**Published RustGIS release:** `v0.11.0`, published 2026-12-14, tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`.  
**Upstream source reviewed:** `opengeos/RustGIS` `main` at `8e0353a6476ba085878a02d79cd91a6091cbac33` (2026-12-18), 250 commits ahead of the v0.11.0 tag. This is source-head evidence, not a published release or proof of the user's installed build.

Upstream main includes native ArcGIS package support introduced by commit [1cc17f86](https://github.com/opengeos/RustGIS/commit/1cc17f86c0a61be33a49fd99f837f063463b3039) on 2026-12-15. Source reviewed:
- [Native package reader and safe unpacker](https://github.com/opengeos/RustGIS/blob/main/crates/data/src/package.rs)
- [Native Add Data package workflow](https://github.com/opengeos/RustGIS/blob/main/crates/engine/src/cmd/packages.rs)
- [ArcGIS package regression tests](https://github.com/opengeos/RustGIS/blob/main/crates/engine/src/tests/esri_packages.rs)
- [RustGIS data-format guide](https://github.com/opengeos/RustGIS/blob/main/docs/user-guide/data.md)

Observed current-main behavior:
- Recognizes `.ppkx`, `.mpkx`, `.lpkx`, `.mpk`, and `.lpk` as 7-Zip/ArcGIS packages.
- Uses native `sevenz-rust2` decoding and a bounded, staged unpack into a per-package folder; validates paths, duplicate/case/Unicode collisions, special files/links, entry count, expanded size, memory planning, available disk space, and cancellation. Failed/cancelled staging is cleaned up; completed folders can be reused.
- Native Add Data adds datasets in `commondata/` and the newest version folder. Package datasets can be listed and selected by their path inside the package.
- The native workflow explicitly reports project/map/layer documents, toolboxes, and styles as left out; it does not reconstruct the embedded `.aprx` project or resolve all project-level external references.
- This package path is native/desktop-only; the browser cannot unpack to a local package folder.
- The package support is not present at the published `v0.11.0` tag. The user's documented target baseline remains `0.11.0` until a newer release is published and compatibility is checked.

**Implementation consequence:** do not remove the plugin's v0.11.0-compatible safe inspection/extraction path on the basis of unreleased upstream source. Before targeting a later RustGIS release, verify the feature is in that release and assess an integration path that reuses native Add Data for contained datasets. Do not duplicate the native unpacker once the released runtime provides it. The ArcGIS Import plugin still needs to preserve and interpret APRX project definitions, maps/layers, styles, layouts, toolboxes, and external dependencies through supported routes; native package Add Data is not full project import.

This is a source-level capability finding only. No RustGIS build from current upstream main was installed or exercised in this review.

### Primary RustGIS source references

- Workspace/version and dependencies: https://github.com/opengeos/RustGIS/blob/main/Cargo.toml
- Supported data formats: https://github.com/opengeos/RustGIS/blob/main/docs/user-guide/data-formats.md
- Plugin architecture and manifest: https://github.com/opengeos/RustGIS/blob/main/docs/plugins.md
- Native plugin manifest type: https://github.com/opengeos/RustGIS/blob/main/crates/plugins/src/manifest.rs
- Native FileGDB reader: https://github.com/opengeos/RustGIS/blob/main/crates/data/src/filegdb.rs
- Native layout import command: https://github.com/opengeos/RustGIS/blob/main/crates/engine/src/cmd/layout.rs
- Native style import commands: https://github.com/opengeos/RustGIS/blob/main/crates/engine/src/cmd/items.rs
- Native project-item format guide: https://github.com/opengeos/RustGIS/blob/main/docs/user-guide/data.md

## 2. Existing converter implementation inventory

### 2.1 ArcGIS Style Converter

Repository: https://github.com/kraroed/rustgis-arcgis-style-importer

Observed source structure:
- src/style_converter.rs: .stylx SQLite/CIM parsing and native symbol conversion.
- src/protocol.rs, src/tools.rs, src/main.rs: Rust process-plugin protocol and dispatch.
- plugin.json: separate plugin identity and a Styles tab.
- Dependencies include rusqlite, serde_json, image, base64, and anyhow.

Observed behavior:
- Opens .stylx read-only and reads ITEMS/CLASSES data.
- Converts supported CIM point, line, and polygon symbols to .rgisstyle.
- Preserves embedded picture-marker imagery; includes picture-fill/stroke approximations and explicit loss messages.
- Reports imported, skipped, simplified, and image-related counts.
- Legacy ArcMap .style is not supported.
- Tests cover SQLite fixture parsing, CIM classification, picture-marker tinting, and picture fill/stroke mappings.

Consolidation guidance:
- Preserve the converter module and regression tests.
- Replace standalone plugin identity/manifest wiring with unified registration.
- Retain all existing warnings and symbol-specific behavior; normalize reports around existing diagnostics.

### 2.2 ArcGIS Layout Converter

Repository: https://github.com/kraroed/rustgis-arcgis-layout-importer

Observed source structure:
- src/arcgis.rs: .pagx CIM parsing and native .rgislayout generation.
- src/protocol.rs, src/tools.rs, src/main.rs: Rust process-plugin protocol and dispatch.
- bridge/ and docs/: ArcGIS Pro bridge material.
- plugin.json declares .pagx, .aprx, .mxd and its own ArcGIS Import tab.
- Dependencies currently include anyhow, base64, serde, and serde_json.

Observed behavior and status:
- .pagx first-pass conversion handles page dimensions, map frames, some camera values, simple rectangles, text, embedded PNG/JPEG picture elements, legends, and scale bars.
- Unsupported CIM elements and approximations are reported.
- Complex/non-rectangular polygons and polygons with holes are omitted rather than distorted into rectangles.
- .aprx and .mxd are declared in the manifest, but the current tool dispatcher returns an explicit error for them; direct conversion is not implemented in the current Rust binary.
- README describes ArcPy/ArcGIS Pro bridge strategies, but direct bridge orchestration remains unsupported/pending.
- Automated tests cover CIM-to-native-layout conversion; README says Windows RustGIS visual placement/fidelity testing remains pending.

Consolidation guidance:
- Preserve .pagx conversion logic and tests.
- Keep .aprx/.mxd visibly marked as bridge-dependent/not available until implemented and tested; manifest declarations alone are not proof of support.
- Reuse RustGIS native .rgislayout structure and import workflow.

### 2.3 ArcGIS Project Package Importer

Repository: https://github.com/kraroed/rustgis-arcgis-project-importer

Observed structure:
- Python process plugin under plugin/, with plugin/plugin.json, plugin/main.py, plugin/rustgis_plugin.py, and plugin/requirements.txt.
- Python tests under tests/test_package.py.
- Manifest uses runtime: process, Python 3.12, and run: ["python", "main.py"].

Observed behavior:
- Inspects .ppkx as a ZIP-based package and inventories members, extension counts, likely project definitions, and geodatabase locations.
- Safely extracts resources with path traversal, absolute-path, symbolic-link, entry-count, per-file-size, and total-uncompressed-size checks.
- Writes a JSON package report.
- README explicitly says it does not yet reconstruct or convert the .aprx project.
- Current tests cover inventory and path traversal/absolute path rejection; more security and real-package fixtures remain needed.
- .mpk is explicitly deferred and is outside the approved current format list.

Consolidation guidance:
- Preserve safe extraction and inspection behavior/tests.
- Keep package inspection/extraction as a distinct workflow.
- Route package contents to data, style, layer, and layout modules; do not treat extraction as successful project conversion.

## 3. Integration findings and architectural decision still required

The existing modules use two process-plugin implementations:
- Style and layout: Rust process binaries with line-oriented JSON protocol.
- Project package: Python 3.12 process plugin with its own protocol helper.

RustGIS loads a process plugin from one manifest and one configured process entry point. Therefore the unified plugin must choose one top-level runtime/entry point. Evaluate these options:

1. Rust host process with a Python helper for package operations — preserve Rust converters directly and invoke the package helper through a bounded internal interface.
2. Python host process with Rust converter helpers — preserve the package importer and invoke platform-specific Rust converter binaries through a protocol bridge.
3. Port only package safety/inspection into the Rust host — keep the two Rust converters intact while reimplementing the package inspection/extraction layer in Rust with equivalent tests and security limits.

**Recommended direction after checking the official process-plugin documentation:** use the existing Python process plugin as the single top-level host/orchestrator, keep the package inspection/extraction code in Python, and bundle the existing Rust style/layout executables as platform-specific helper programs. The Rust helpers currently use the same one-request/one-response JSON-line protocol and do not make host calls, so the Python host can forward the request and relay the helper result without changing the conversion algorithms. RustGIS supports a managed Python environment, relative helper executable paths, per-platform run/package definitions, and process-plugin tool groups. This is the least disruptive way to retain all three implementations.

Before implementing, verify helper invocation and output forwarding with a small integration harness, ensure progress/cancellation behavior remains correct, and decide whether to publish platform-specific packages to avoid shipping binaries for other operating systems. This is an implementation decision within approved scope, not a change to the product direction.

The unified manifest should declare one plugin id, one ArcGIS Import tab, and nested tool groups. It should not preserve separate Styles and Layouts tabs from the source manifests.

## 4. Current evidence gaps

- Full RustGIS native capability matrix is not complete; this records source findings, not every reader/writer or API.
- RustGIS v0.11.0 application-level tests have not been run as part of this audit.
- Source inspection does not replace building or installing the unified plugin.
- ArcGIS Pro bridge for .aprx/.mxd remains unimplemented in the inspected layout dispatcher.
- Package importer has inspection/extraction, not project reconstruction.
- Real-world .ppkx mixed-resource conversion is not demonstrated.
- Current release/tag/CI/test results for all three source repositories still need inventory.
- Cross-platform process-plugin packaging and Python dependency management need validation through a prototype wrapper/harness.
- The Python-host/Rust-helper arrangement now has an isolated protocol adapter and a cross-platform CI workflow in https://github.com/kraroed/rustgis-arcgis-import. Its actual-binary tests are pending; this is not yet a passed integration gate.
- The style and layout source repositories currently expose no published GitHub releases. The unified build therefore needs to compile pinned source revisions per platform rather than download release binaries.
- The inspected style repository has multi-platform build and release workflows; the layout repository has a multi-platform build workflow but no release workflow in its current default-branch tree. The package repository has Python 3.12 compile/test/manifest CI.

## 5. Next audit actions

1. Complete the cross-platform helper protocol CI in the unified repository using pinned source revisions, then validate successful output-file creation with representative fixtures.
2. Complete native .rgisstyle and .rgislayout schema/validation inspection and define acceptance tests.
3. Inventory release tags, CI status, and test evidence for all three source repositories.
4. Define the unified manifest, one ArcGIS Import tab, and grouped tools.
5. Define shared report/progress/error contracts and package history persistence.
6. Create the unified plugin skeleton only after the helper harness passes; then consolidate modules with regression tests.

**M1 status remains in progress.** No milestone is marked complete, no existing source repository has been modified, and no converter has been consolidated or re-released by this audit.


## 1.3 APRX/CIM project-relationship capability (2026-12-19)

The published RustGIS target remains v0.11.0 and has no native APRX/CIM project parser or project-package reconstruction path. Current upstream package Add Data is a separate source-head capability and does not replace this work. The suite's standard-library APRX reader is therefore an ArcGIS-specific plugin capability, not a duplicate of a native RustGIS parser.

The reader now distinguishes references to parsed CIM XML/JSON parts from references to other archive resources (including binary resources), missing archive members, and invalid paths. It uses archive-root CIMPATH matching; it does not resolve paths relative to the source CIM file and no longer treats a unique basename as sufficient evidence. It rejects case-folded/Unicode-normalized duplicate archive member paths, traversal/absolute/drive paths, and malformed path segments. This is structural relationship classification only; it does not establish semantic project graph completeness or create RustGIS maps/layers/layouts.

The new resolver implementation is in draft standalone importer PR [#2](https://github.com/kraroed/rustgis-arcgis-project-importer/pull/2), stacked as an independent branch against the existing APRX reader. Synthetic regression coverage is added; exact-head CI and real-fixture aggregate classification are pending. No RustGIS installation, desktop test, or conversion is claimed.


### APRX relationship classification test evidence (2026-12-18 local)

The independent APRX reader's exact archive-root resolver passed 20 synthetic/fixture tests in standalone importer PR #2 run [50450014577](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450014577) on commit `56b488fea4ef3531a3a71f6ff8048caea3a69a8a`. Both private PPKX fixtures were extracted and all four APRX files inspected; the sanitized artifact was verified. The aggregate unresolved-reference total was 4 per fixture. The subsequent report-generator change that exposes CIM-part/resource/missing/invalid categories is on current PR head `a23824630cb637b79552f0dbcec44060e7119c24` and remains untested. This is parser evidence only; no native RustGIS project capability has been established by it.


### Exact-head CIMPATH classification results (2026-12-18 local)

Standalone importer PR #2 exact head `a23824630cb637b79552f0dbcec44060e7119c24` passed [CI run 50450098879](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450098879): 28 tests passed, private fixtures checked out, both PPKX files extracted, all four APRX files inspected, and sanitized artifact `17294331712` verified. Fixture 1: 64 CIM-part targets, 22 other package resources, 2 missing, 2 invalid (90 total). Fixture 2: 237 CIM-part targets, 80 other package resources, 0 missing, 4 invalid (321 total). This validates the parser's structural target classification on the supplied fixtures; it does not demonstrate native RustGIS project support or semantic relationship completeness.


### Unified ArcGIS Import resolver integration (2026-12-18 local)

The standalone reader's exact CIMPATH archive-member resolver is now ported into unified PR #5. The adapter aggregates references to parsed CIM parts, other package resources, missing targets, and invalid paths. A unified synthetic package test covers both a CIM target and a non-CIM binary resource. The current head `eecdc0edfd6463d14c10764ebb50dacb529d0f7f` is under cross-platform CI [run 50450370734](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450370734). This does not change the native RustGIS capability assessment: APRX project reconstruction remains a missing native capability and the plugin remains responsible for ArcGIS-specific parsing/mapping. Unified integration acceptance is pending CI and desktop validation.


### Current unified APRX resolver CI head (2026-12-18 local)

The unified plugin now carries the exact archive-root CIMPATH resolver and four-way reference classification from standalone PR #2. Latest head `08a96b1bbfa5210dee9acbd02e2d9a305b9df5b0` is under cross-platform CI [run 50450405594](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450405594). Windows, Linux, and macOS are active. This is still plugin-level structural inspection; native RustGIS does not yet reconstruct APRX project graphs or layouts.


## 1.4 Native RustGIS project reconstruction API audit — source head 2026-12-19

Audited the user's RustGIS repository at upstream `main` commit `507819d5c7eface0b07ef919a7d20544ba0e15d8` (2026-12-17T01:28:42Z). The previously confirmed user installation baseline remains RustGIS v0.11.0; the repository's GitHub Releases API currently returns no release entries, so this source-head review is not represented as a newer published release.

Source evidence:
- `crates/engine/src/project.rs` defines the native serialized `Project` document. Relevant fields include `format`, `name`, `maps`, `active_map`, `tables`, `layouts`, `open_layout`, `styles`, `ramps`, `folders`, and coordinate-system metadata. The project is JSON (`.rgis`); `Project::FORMAT`/`READ_FORMAT` are explicit compatibility gates.
- `crates/engine/src/cmd/project.rs` exposes `project.openText`, documented as opening project JSON from text; its `package` option explicitly tells the reader not to restore saved layer secrets. This is a potential native handoff for a generated RustGIS project, subject to process-plugin command/permission verification and runtime acceptance.
- `crates/map/src/lib.rs` defines `Map` with ordered `layers`, basemap, camera, projection, bookmarks, groups and view settings. `Layer` contains `id`, `name`, visibility, `Dataset`, renderer, labeling, transparency, scale limits, definition query and other rendering/editing properties.
- `crates/data/src/lib.rs` defines `Dataset` with name, geometry type, fields, features, optional source, CRS, coordinate holding and loss flags. Native source readers are in `crates/data/src/source/` and `crates/data/src/filegdb.rs`; the package importer should route supported extracted geodatabase resources through RustGIS's native file-geodatabase/data reader rather than duplicate a data engine.
- `crates/map/src/layout.rs` defines native `Layout` as page width/height plus typed `Element` values. `Element` includes geometry/placement and an `ElementKind`; map frames are part of the native layout model. The native API therefore provides a real target for supported ArcGIS layouts, but the CIM-to-RustGIS mapping and fidelity are not yet implemented.
- `crates/plugins/src/manifest.rs` defines process-plugin runtime, Python environment, run declaration, permissions, tools and tab declarations. `crates/engine/src/cmd/plugins.rs` describes plugin commands running through the session and the host bridge. Exact ability to invoke `project.openText` from the unified process plugin remains to be confirmed against the bridge permissions and a desktop test.

Capability conclusion: native RustGIS already has a JSON project model, map/layer/dataset structures, a native FileGDB/data path, and a substantial layout model. The missing work is ArcGIS CIM object parsing, relationship/data-source mapping, safe dataset handoff, and translating supported map/layout/style properties into the existing RustGIS schema. Do not create a parallel RustGIS project format, data engine, or layout renderer. Use the native schema and commands where supported; mark unsupported CIM features and fidelity losses explicitly. No RustGIS core change is currently required by this evidence.

References: `crates/engine/src/project.rs` (`Project` schema and format compatibility), `crates/engine/src/cmd/project.rs` (`project.openText`), `crates/map/src/lib.rs` (`Map`/`Layer`), `crates/data/src/lib.rs` (`Dataset`), `crates/map/src/layout.rs` (`Layout`/`Element`), `crates/plugins/src/manifest.rs` and `crates/engine/src/cmd/plugins.rs` (plugin integration). Source head: `507819d5c7eface0b07ef919a7d20544ba0e15d8`.


### Process-plugin handoff for native project reconstruction (source head 2026-12-17)

The RustGIS plugin contract in `docs/plugins.md` confirms that process plugins can issue host requests for any RustGIS command id within their declared permissions. The host-request table includes arbitrary command ids, and the process protocol is JSON-lines. `project.openText` is declared in `crates/engine/src/cmd/project.rs` with `Effect::Replaces`; the plugin documentation says project-changing commands require the `edit` permission. The current ArcGIS Import manifest declares only `files`, so it cannot yet perform the final native-project handoff. The approved project-import workflow will need to declare `edit` with a clear install-time permission explanation before using `project.openText` (and native `layer.addData` commands). This is an expected permission for the approved project-import capability, not a scope expansion; user consent is handled by RustGIS's install prompt. `host.layers` and `host.features` can provide layer metadata and GeoJSON to a process command, while a process tool cannot make host requests. Therefore reconstruction should be implemented as a command workflow with a folder picker, not as a file-input tool that attempts to call the host. Desktop integration and permission behavior still require testing.


## 1.5 Latest upstream compatibility and project-handoff restriction — 2026-12-19

**Latest published release checked:** RustGIS `v0.11.0`, published 2026-12-14, release tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7` ([release](https://github.com/opengeos/RustGIS/releases/tag/v0.11.0)). No newer published release was listed by the upstream Releases API at this review. The user's fork `kraroed/RustGIS` main remains at `507819d5c7eface0b07ef919a7d20544ba0e15d8` (2026-12-17); latest upstream `opengeos/RustGIS` main is `22176ca5f91bee746976afce35793508e55499b3` (2026-12-19). This is source review, not a newer installed release.

Relevant upstream source was rechecked at `22176ca5f91bee746976afce35793508e55499b3`: `crates/engine/src/project.rs` (Project JSON schema), `crates/engine/src/cmd/project.rs` (`project.openText`), `crates/map/src/lib.rs` (Map/Layer), `crates/data/src/filegdb.rs` (native FileGDB reader), `crates/map/src/layout.rs` (Layout/Element), and `docs/plugins.md` (plugin host request and permission contract). The native models still provide the intended target structures and native FileGDB read capability.

**Important correction to §1.4:** `project.openText` exists, and its parameters say `package` prevents restoration of saved layer secrets, but it has `Effect::Replaces`. Current plugin documentation explicitly states that no plugin may replace the project. Process plugins are unsandboxed programs but their host requests are still checked against plugin permissions and the same policy. Therefore `project.openText` is **not an available plugin handoff** under the current plugin contract; do not call it or imply it is callable by ArcGIS Import. A process plugin can request permitted host commands, but it cannot bypass the host's project-replacement restriction.

This creates a real integration design gate for full project reconstruction. Supported alternatives to evaluate are: (a) generate a native `.rgis` project file as a separate output for the user to open through RustGIS's normal Open Project UI; or (b) add a narrowly scoped native import/append capability in the user's existing RustGIS fork, using an explicit user-approved action and normal undo/permission safeguards, so a plugin can add supported maps/layers/layouts without silently replacing the active project. The approved 2026-12-18 core-capability exception may cover the latter if the current API cannot faithfully import the ArcGIS project; any materially broader permission/security policy change still requires a scope alert and approval. Do not make project replacement a plugin capability by weakening the existing host restriction.

The published v0.11.0 compatibility baseline remains unchanged. Current upstream main has no newer release evidence, and no desktop acceptance was run.


### Native FileGDB dataset verification through the plugin command API — source head 2026-12-19

A further useful native capability is `info.fileLayers`, declared in `crates/engine/src/cmd/layer.rs` with `Effect::Files`. It accepts a FileGDB folder path and returns its dataset names/count (and raster names when present). The implementation uses `rustgis_data::filegdb::list` directly for a FileGDB; only when that reader returns a non-refusal error and GDAL is available does it attempt the GDAL fallback. The same file declares `layer.addData`, which can add a FileGDB dataset/layer by its path, and documents `info.fileLayers` as the listing source for the dataset parameter.

The process-plugin contract in `docs/plugins.md` says commands may issue host requests for any command id within declared permissions. Therefore a dedicated ArcGIS Import **command** (not the existing long-running extraction tool) can call `host.run("info.fileLayers", {"path": ...})` with the plugin's existing `files` permission to verify actual FileGDB catalog dataset names using RustGIS's native reader. The Python process SDK explicitly limits tools to logging/progress only; tools cannot make host requests. Keep native catalog verification in a command workflow, or another approved route, rather than trying to call it from the extraction tool. A command is subject to the desktop command time limit, so batch/limit the number of workspaces and report incomplete validation rather than blocking too long.

This makes it possible to distinguish (1) workspace directory found inside the package, (2) FileGDB opened by RustGIS's native reader, (3) referenced dataset found in the catalog, and (4) actual dataset successfully loaded into a map. These are separate evidence levels. No such native host-command validation has been executed yet.


### Native append/import commands avoid active-project replacement — source head 2026-12-19

The same RustGIS source review identifies non-replacing import commands that are available to process plugins under their declared `files` permission:

- `map.import` in `crates/engine/src/cmd/items.rs` accepts a `.rgismap`, `.rgis` project, or `.rgispkg`. When given a project, `import_maps` parses its maps (up to 100), resolves relative file paths against the source file's directory, clears saved login bindings, and appends maps to `s.project.maps`; it does not replace the active project. It then resolves project data connections and makes the last imported map active.
- `style.import` in the same file accepts `.rgislyr`, `.rgismap`, or `.rgis` and extracts styles from feature layers in the file/project, appending/replacing named styles in the current project.
- `layout.import` in `crates/engine/src/cmd/layout.rs` accepts `.rgislayout` path or text and imports a layout into the current project.
- `info.fileLayers` lists FileGDB catalog datasets using the native FileGDB reader; `layer.addData` can add a dataset or layer from a FileGDB path.

All of these commands declare `Effect::Files` (or their documented file requirement) and can be called by a process-plugin **command** through `host.run` within the plugin's declared `files` permission. The Python process SDK does not allow tools to make host requests, so host-command handoff must be in a command workflow, not the extraction tool. This provides a possible license-free, non-destructive import architecture: build a native `.rgis` document with maps/layers, append maps via `map.import`, append supported styles via `style.import`, import each supported `.rgislayout` via `layout.import`, and verify/load FileGDB data with `info.fileLayers`/`layer.addData`. Standalone tables still need their own import path audit. This is source-level feasibility only; no real package has yet been imported into a live RustGIS project through these commands.


### ArcGIS Import native FileGDB catalog verification command — implementation pending CI (2026-12-19)

Unified ArcGIS Import PR #5 now has a command `verify-extracted-data` with a folder picker in the Projects & Data ribbon group. It scans extracted APRX files, builds the local graph, resolves in-package FileGDB workspaces, and calls RustGIS `info.fileLayers` once per distinct workspace. It compares referenced dataset names to the native command's catalog listing and emits only aggregate counts; no names, paths, or connection strings are returned. The manifest declares the existing `files` permission required by `info.fileLayers`.

Important accuracy rule: `info.fileLayers` lists catalog names but does not expose feature-dataset parent paths. The command therefore treats a bare dataset-name match for a reference with a `featureDataset` parent as **unverified**, unless the catalog returns the exact qualified `FeatureDataset/Dataset` name. It does not claim a match by basename alone. Catalog truncation, missing workspace paths, unsupported APRX files, missing dataset names, non-FileGDB connections, and catalog failures are separately reported. The verification method is described as `info.fileLayers` because RustGIS uses its native FileGDB reader first but may use its supported GDAL fallback for eligible errors.

Current unified PR #5 head `9037e35747df1b3b46d99eeaf0469d4fdd060475`; exact-head cross-platform CI [50452468983](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452468983) is in progress. Automated tests mock the host catalog response; no live RustGIS desktop command execution or real FileGDB catalog verification has yet occurred. Do not claim the feature is verified until CI passes and a desktop test is performed.


### ArcGIS Import native FileGDB verification command — implementation in draft PR #5 (2026-12-19)

Unified ArcGIS Import PR #5 now adds a command-form workflow, `Verify Extracted Project Data`, which accepts the extracted PPKX folder and calls RustGIS `info.fileLayers` through the process-plugin command API. It uses the host's native FileGDB catalog reader (with the native command's supported GDAL fallback), batches one catalog read per distinct in-package workspace, and compares referenced dataset names exactly. For a CIM feature dataset, a bare matching dataset name is deliberately **not** counted as verified; only an exact qualified `feature-dataset/dataset` catalog name is accepted. Missing, unresolved, truncated, unsupported and catalog-read-failure cases are reported separately as aggregate counts. Names and paths are not serialized. The command does not add layers or convert data.

The command uses the plugin's existing `files` permission and `commands[].form` folder picker, available in the published RustGIS v0.11.0 plugin contract. Synthetic regression tests cover exact matches, missing datasets, feature-dataset false-positive prevention, and qualified feature-dataset matches. Current PR head `9037e35747df1b3b46d99eeaf0469d4fdd060475` is under Windows/Linux/macOS CI [run 50452468983](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452468983); CI is not yet complete. No live RustGIS execution of the command has been performed.


### Published v0.11.0 FileGDB catalog and append-only project import APIs — 2026-12-19

Rechecked the exact published release commit 277d8b3f0a659a79931e0eb1a58276c92b3691a7, not just upstream main:

- info.fileLayers is present with Effect::Files. Its FileGDB branch calls rustgis_data::filegdb::list and returns the catalog's layer/table names (count, layers, and optional rasters) without opening or modifying the project.
- layer.addData is present with Effect::Files; its FileGDB path uses RustGIS's native filegdb::read_dir reader. It can stage supported feature classes/tables without ArcGIS Pro or Esri components.
- map.save writes a native .rgismap file; map.import accepts .rgismap, .rgis, or .rgispkg and appends maps to the current project. It does not replace the project.
- style.import accepts native layer/map/project files and extracts renderer/label styles from their feature layers.
- layout.save writes .rgislayout; layout.import accepts .rgislayout and appends the layout.
- layer.remove has no additional effect permission, so a process plugin can remove temporary staging layers after saving map files. These operations can use the existing files permission; no broad edit permission or project-replacement command is needed.
- The plugin policy explicitly prohibits plugins from replacing the current project. The correct workflow is therefore append-only: stage supported data with native FileGDB commands, save native map files, remove temporary layers, then call map.import/style.import/layout.import. The plugin must not call project.open or project.openText.

This confirms an in-scope native handoff path for the next reconstruction milestone on the user's published v0.11.0 baseline. The current unified PR #5 implements graph inspection and read-only catalog verification only; native map/layout reconstruction is not yet implemented or desktop-tested.


### Native project skeleton and per-map data handoff — source head 2026-12-19

A concrete non-destructive reconstruction route is now identified in upstream source:

- `schema/fixtures/empty.rgis` is a valid minimal native RustGIS project document with one empty map, current map camera/basemap defaults, `active_map`, and default project collections. A converter can use this schema fixture as a template, replace the project/map names, and emit one native `.rgis` skeleton per ArcGIS CIM map. Use the current project format version and keep the document limited to supported native fields.
- `map.import` accepts a `.rgis` project and appends its maps to the current project. Its implementation sets the last imported map active; it does not replace the active project. This allows a command to import one empty native map, then populate that active map, repeating for each ArcGIS map.
- `layer.addData` supports ArcGIS packages and their already-unpacked folder. Its documented `layers` array accepts several dataset paths within the package in one call, and the package reader adds supported datasets in one request/undo step. The path may reuse a folder unpacked earlier. `info.fileLayers` supplies the catalog dataset names used to validate candidates first.
- A candidate per-map sequence is therefore: resolve the map's layer/data-connection references; generate and import a one-map `.rgis` skeleton; call `layer.addData` with the exact package-relative dataset paths for that map; record any failed/unsupported datasets; continue to the next map. This avoids needing a plugin to replace the active project and uses native readers rather than duplicating FileGDB parsing.

**Not yet implemented or proven:** correct CIMMap-to-layer ownership/order mapping, exact package-relative dataset path conventions for feature datasets, adding standalone tables, map camera/CRS transfer, and actual desktop execution. The current `verify-extracted-data` command only calls `info.fileLayers`; it does not import maps or layers. Treat this as the next architecture candidate, not completed conversion.


### Command responsiveness limit for FileGDB catalog verification — 2026-12-19

The unified `verify-extracted-data` command now caps each invocation at 64 distinct FileGDB catalog reads. This is intentional because RustGIS desktop commands run on the window thread and cannot draw/cancel until the command returns; the command form is limited to the desktop's 120-second maximum. Workspaces beyond the cap are counted as skipped, their dataset references remain unverified, and the overall status is partial. This avoids an unbounded command over the 88 in-package FileGDB workspaces observed across the real fixtures. A later workflow can support bounded batches or a background native API if the 64-workspace cap proves too restrictive. The cap does not claim the remaining workspaces are invalid.


### Correction: FileGDB addData path and catalog batching — 2026-12-19

**Correction to §1.7's package-folder wording:** RustGIS `layer.addData` does not take an arbitrary folder previously extracted by the plugin as the `path` for its ArcGIS-package branch. The package branch calls `package::unpack_within` on the original `.ppkx` file and reuses a folder in RustGIS's own Packages directory when its package marker/fingerprint matches. It does not directly consume a separate plugin extraction directory.

For a plugin-extracted FileGDB, the direct supported route is different: `layer.addData` detects `rustgis_data::filegdb::is_geodatabase(path)` and calls `add_geodatabase`; that calls `filegdb::read_dir(path, layer)`. Therefore the candidate map import sequence is `map.import` with a native one-map `.rgis` skeleton, followed by `layer.addData` with `path` set to the exact extracted `.gdb` directory and `layer` set to the dataset's exact catalog name. The native reader's `named()` selection currently matches by dataset name only (case-insensitive); it does not distinguish a feature dataset parent path. Do not pass `featureDataset/dataset` as if the current reader were proven to support it. If duplicate dataset names exist across feature datasets, the current native API cannot safely select the intended one; leave it unsupported/unverified until a narrowly scoped native catalog/path capability is approved or an alternative is validated.

The verification command now supports bounded pagination: `workspace_offset` selects a 64-workspace batch, and the report returns `workspace_catalog_next_offset` when more remain. The user can rerun the command with that offset. Counts describe the selected batch only; combine batch reports to assess the whole package. This is safer than a single long desktop command over all 88 observed FileGDB workspaces.


## APRX package FileGDB catalog verification — 2026-12-19

**Native capability reused:** RustGIS v0.11.0 exposes the `info.fileLayers` command in `crates/engine/command-surface.txt` at published release commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`. The implementation in `crates/engine/src/cmd/layer.rs` calls `rustgis_data::filegdb::list` first for FileGDB paths, with GDAL fallback when available. The native reader is documented in `crates/data/src/filegdb.rs` and does not require ArcGIS Pro or an Esri runtime.

**Plugin use:** The draft `Verify Extracted Project Data` command calls `host.run("info.fileLayers", {"path": workspace})` for each unique, resolved FileGDB workspace discovered by the APRX graph. It compares APRX dataset/feature-dataset references with RustGIS's catalog output and reports verified, missing, unverified, non-FileGDB, workspace-error, and truncated counts. It does not add layers or convert data. A 64-workspace cap and a 512-entry catalog cap are enforced. The command is declared with file-read permission only and is exposed under Projects & Data.

**Evidence:** The unified plugin's mocked host-response tests passed on PR #5 code head `ba16550fcaf2045caa7709d58d9e277b5fb59c99`, [Windows/Linux/macOS CI run 50452878790](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452878790). This confirms command wiring and response handling, not actual desktop invocation. Real extracted FileGDB catalog reads and dataset-level verification remain pending user acceptance.

**Design decision:** Do not implement a second FileGDB reader in the plugin. Use the published RustGIS catalog command; keep APRX-specific parsing and source-to-destination mapping in the interoperability plugin.


## Native APRX reconstruction primitives confirmed — 2026-12-19

The published RustGIS v0.11.0 source provides a license-free construction path without replacing the open project:

- `map.new` appends a new map to the current project and returns its unique name; `map.activate` selects it.
- `layer.addData` accepts a path and optional exact dataset name. Its FileGDB branch calls `rustgis_data::filegdb::read_dir(path, layer)` and uses RustGIS's native reader; the `.gdb` directory is passed directly, not the original `.ppkx`.
- `layer.move` supports explicit layer ordering within the new map.
- `map.zoomToExtent` accepts a longitude/latitude bounding box; `map.goToXY` can set a center and scale when a verified coordinate transformation is available.
- `map.save` writes a native `.rgismap`; `map.import` reads a map file and appends it. It does not replace the current project.
- `layout.new` creates a native layout (including blank or map-template page presets); `layout.addElement` creates native frames, text and surrounds; `layout.save` writes `.rgislayout`; `layout.import` appends it.

The correct implementation is incremental and append-only: create each destination map with `map.new`, add only verified supported datasets using the extracted `.gdb` directory and exact catalog name, restore layer order with `layer.move`, set the extent only when its CRS conversion is validated, and create supported layout elements through native layout commands. Preserve unsupported CIM properties in a conversion report rather than guessing. Do not call `project.open`/`project.openText`, and do not duplicate the native FileGDB reader.

This is a source/API capability audit, not a completed implementation or desktop test. Duplicate dataset names across feature datasets remain ambiguous because the native selector is name-only. Map coordinate transformation, renderer/label translation, standalone table loading, and full layout element mapping require separate tests.


### Standalone-table reference resolution corrected — 2026-12-19

A cross-platform regression exposed a case-sensitive property-path mismatch in `CIMMap.standaloneTables`. The analyzer now selects the exact property spelling present in the CIM object and uses that same spelling when looking up its indexed CIMPATH edge. This corrected the earlier aggregate result: fixture 2 does contain **14 map standalone-table references, all 14 resolved** to their corresponding `CIMStandaloneTable` objects; fixture 1 has none. Fixture 2 also has 72/72 resolved map-layer references, including 46 nested group/subtype references; fixture 1 has 12/12 direct references. The prior statement that no map-table references were observed is superseded.

Standalone importer PR #3 exact head `e62338a6cd7eb084f8f94b773737ec7babf2a8fd` passed 37 tests in [run 50454650630](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454650630). Sanitized artifact `17295928050` was downloaded and inspected (SHA-256 `961672ffeee5ecb530ca656164d4dd8687d27047cfe983fa57d6c40a153d3cfc`); it contains only the two aggregate JSON reports and privacy flags are all false for names/paths/connections/raw CIM. The unified plugin has the same property-path correction on its current PR #5 head; exact-head cross-platform CI is pending. This remains relationship analysis, not successful table loading or project conversion.

### APRX map/layer/table graph evidence and native handoff — 2026-12-19

Standalone graph PR #3 exact head e62338a6cd7eb084f8f94b773737ec7babf2a8fd passed 37 tests in run 50454656435. Sanitized fixture results: fixture 1 — 12 resolved map-layer references (12 top-level, 0 nested), 0 map-owned tables; fixture 2 — 72 resolved map-layer references (26 top-level, 46 nested), 14 resolved map-owned standalone-table references. All are project-root reachable. The sanitized artifact 17296625445 was verified and contains aggregate counts only.

For construction, prefer the published RustGIS v0.11.0 map.new plus map.activate commands over importing a placeholder map file. This creates an appended map and makes it active; then call layer.addData with the exact extracted .gdb directory and bare dataset name. Use layer.move, layer.visibility, and layer.rename to restore supported order/display properties. Never guess feature-dataset parent paths or select duplicate bare names. Use map.zoomToExtent only when the extent is validated/transformed to longitude/latitude; otherwise leave the default camera or use a verified center/scale transform. This remains a source/API design, not a desktop acceptance test.


### Native layer-group construction and map-camera behavior — 2026-12-19

A further source audit of the published v0.11.0 command surface confirms `group.add`, `group.setParent`, `layer.group`, `group.set`, and `group.move` are native operations. A CIMGroupLayer tree can therefore be represented as native RustGIS groups, with nested group parentage and layer membership reconstructed after the corresponding feature layers are loaded. Preserve the original ordered `layer_order_path`; create parent groups before child groups/layers, then place items explicitly. Group visibility and transparency can be mapped where CIM values are understood; unsupported group blend/scale behavior must be reported.

`map.new` appends a new map but inherits the current active map's basemap/paper and may inherit its camera/projection in the project's coordinate system. It is not a clean ArcGIS camera import. APRX map spatial reference, extent, rotation, and scale must be parsed and transformed explicitly; only set a RustGIS extent/center after validating the source CRS transformation. If that cannot be established, preserve the safe default view and report the omitted extent rather than misplacing data.

This expands the native construction audit only; no group or camera conversion code has been implemented or desktop-tested.

### Native group hierarchy and project-table APIs — 2026-12-19

The v0.11.0 command registry confirms the native primitives needed to preserve the APRX layer tree without inventing a second group model:

- map.new creates a uniquely named map and makes it active; map.activate selects an existing map by name.
- layer.addData loads a specific FileGDB dataset by exact bare dataset name from the extracted .gdb directory.
- group.add creates a group, optionally under a parent group and/or with existing layer IDs.
- layer.group moves a layer into/out of a group and supports a before placement; group.setParent nests a group and supports before placement.
- group.set preserves group name, visibility and transparency; group.scaleRange preserves min/max scale visibility.
- group.move and layer.move preserve the layer-tree drawing order.
- info.project returns project map names, the active map's layers/groups, and the project-level tables list. Use includeFields=false to keep the response small; this can be used to avoid adding the same standalone table twice across map imports.

These commands have no edit permission effect; they append/organize content in the active project. The planned importer should build groups parent-first, add exact supported data sources, move each layer into its group in source order, then apply visibility/transparency/scale ranges. It must skip ambiguous dataset names and preserve unsupported CIM properties in the report. This is source/API inspection only; no desktop import test has been performed.


### Unified plugin CIM relationship fix — exact-head cross-platform build verified (2026-12-19)

The unified ArcGIS Import plugin now uses the exact CIM `standaloneTables` property spelling when constructing its graph reference path, matching the standalone source fix. This resolves the earlier false-unresolved table reference case. Unified PR #5 head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed Windows/Linux/macOS in [run 50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672); each platform ran 13 helper tests and 24 unified tests. Windows artifact `17296630917` was downloaded and inspected: outer ZIP SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`. It contains 17 entries, both APRX modules, the graph adapter, batch/ambiguity-aware verifier, and the `verify-extracted-data` command with `files`-only permission; all 12 Python files compile. The build is ready for manual RustGIS v0.11.0 installation testing. No desktop installation, live catalog call, map/table loading, project reconstruction, or conversion fidelity is claimed.


### Native temporary-map lifecycle for safe append-only APRX import — 2026-12-19

Rechecked published v0.11.0 and current upstream main `507819d5c7eface0b07ef919a7d20544ba0e15d8`:

- `map.new` creates and activates a new empty map.
- `layer.addData` accepts a FileGDB folder and can add every supported dataset or a selected dataset by name, using the native FileGDB reader first and GDAL fallback where supported.
- `map.save` writes the active map as `.rgismap`.
- `map.remove` removes the named temporary map; the project retains at least one map, and this workflow begins with the user's existing map plus the newly created staging map.
- `map.import` accepts a native map file and appends it to the current project, with name collision handling. It does not replace the project.
- `style.import` and `layout.import` append native styles/layouts.

This establishes a viable append-only sequence: create staging map, load datasets, save the map file, remove staging map, then import the saved map. The implementation must use `try/finally`-style cleanup, never remove the user's original map, and report partial imports. A staging map should be removed before final import so the imported map is not duplicated. This is an API/source audit, not an implemented workflow or desktop acceptance.

Latest upstream main changed native FileGDB catalog listing: `filegdb::list` now returns a listing object and stops enumerating after 512 entries, reporting the omitted count. `info.fileLayers` exposes this as `leftOut`. The unified plugin verifier already classifies references in truncated catalogs as unverified rather than missing. The native commands relied on by the current plugin remain present.

### FileGDB feature-dataset name selection — source-level confirmation (2026-12-19)

RustGIS v0.11.0 crates/data/src/filegdb.rs confirms that filegdb::layers lists dataset names from the geodatabase catalog, while filegdb::read iterates all own catalog tables and, when a layer name is supplied, retains every table whose bare name matches case-insensitively. It does not use a feature-dataset parent path to disambiguate. This means a unique bare-name match in a complete catalog is safe for the native selector even when CIM records a feature-dataset parent. Multiple same-name catalog entries would all be loaded and are therefore ambiguous; a truncated catalog cannot establish uniqueness. A qualified-only string is not a match for the native selector. The verifier must enforce these exact semantics and never proceed on duplicates or truncated catalogs.

### RustGIS source review refresh — 2026-12-19

- Latest published upstream release remains `v0.11.0`, tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`, published 2026-12-14. This remains the user's installed compatibility baseline.
- User fork `kraroed/RustGIS` `main` remains at `507819d5c7eface0b07ef919a7d20544ba0e15d8` (2026-12-17); it is not the same as upstream `main`.
- Upstream `opengeos/RustGIS` `main` is now `95b0b15d517cde16bebb15961b2f10b88a2be331` (2026-12-19), 36 commits ahead of the previously reviewed `b3c2ea2714e2089480b1a934187e299b8635d570`. The relevant new source-head addition is `crates/engine/src/cmd/packages.rs`: native Add Data can unpack ArcGIS package formats (.ppkx, .mpkx, .lpkx, .mpk, .lpk), enumerate package datasets through `info.fileLayers`, and add supported datasets. The command surface documents package-path and dataset-layer selection.
- That `packages.rs` implementation is absent at the published `v0.11.0` tag and is therefore **unreleased**. Do not make the current plugin or user's installed RustGIS depend on it. It is a future native capability to reuse if and when it reaches a published release.
- The native package Add Data path handles data resources; it is not an APRX CIM parser or a full project/map/layout reconstruction engine. It does not remove the need for the suite's license-free APRX relationship parser or the separate fidelity/acceptance gates.
- The process-plugin manifest ABI remains `1` in the inspected release and source head. No change to the current v0.11.0 target or this PPKX extraction task is justified by the source-head additions.


### RustGIS upstream source-head refresh — 2026-12-19 17:27Z

The latest published release is still `v0.11.0` (tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`, 2026-12-14). Upstream `opengeos/RustGIS` `main` is now `3881536d795b750420fe378db8c53297bc9fc129` (2026-12-19 16:27:18Z). The latest commit updates LAS and Zarr WKT parsing so dropped vertical CRS information is surfaced with a dedicated loss note. Its diff does not touch the plugin SDK, package commands, PPKX archive handling, FileGDB package extraction, or the native package Add Data implementation previously audited. Therefore it does not change the current RustGIS v0.11.0 compatibility baseline or the PPKX extraction design. The upstream-only native ArcGIS package Add Data capability remains unreleased and must not be treated as available in the installed target.


### Upstream compatibility refresh and APRX reconstruction design — 2026-12-19

The published release check still identifies RustGIS `v0.11.0` at tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7` as the applicable released baseline. A fresh upstream `opengeos/RustGIS` main-branch check now resolves to `e3a8957fc825423e012f8c42dd0f21ea4e82ffd0` (2026-12-19 22:57:15Z). Its latest commit concerns keyless streamed-view revision tracking and numeric Size-by range scanning; it does not change the plugin SDK, FileGDB, APRX, map import, or project reconstruction commands reviewed here. This is unreleased source-head evidence and does not change the v0.11.0 target.

The user's fork `kraroed/RustGIS` main was not re-read in this pass; its last verified SHA in this audit remains `507819d5c7eface0b07ef919a7d20544ba0e15d8` from 2026-12-17. Do not conflate that fork with upstream main or imply the fork has advanced.

The new unified-plugin design document `NATIVE_APRX_RECONSTRUCTION_DESIGN.md` records a conservative staged approach: read-only preflight, exact catalog/identity validation, transaction-owned staging maps, native map/layer/group construction, save-and-append commit, per-map partial-commit reporting, and fault-injected cleanup. It explicitly forbids project replacement, broad rollback by name, unverified dataset selection, and silent approximation. This is a design gate only; no host-mutation implementation or desktop reconstruction has been demonstrated.

### 1.3 RustGIS release and FileGDB API refresh — 2026-12-20

**Latest published release checked:** `v0.11.0`, published 2026-12-14, tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7` ([release](https://github.com/opengeos/RustGIS/releases/tag/v0.11.0)). No newer published release was listed by the upstream Releases API.

**Latest upstream source checked:** `opengeos/RustGIS` main commit `dc0e4ed05df23cb7f6810e356d76301b2c83e7e6` (2026-12-20T01:50:12Z). Relevant command source: [`crates/engine/src/cmd/layer.rs`](https://github.com/opengeos/RustGIS/blob/main/crates/engine/src/cmd/layer.rs). The current-main command descriptor documents native package Add Data for ArcGIS package formats, including selection of multiple contained dataset paths in one request. This is an unreleased source capability and must not be assumed available in the v0.11.0 target.

The published v0.11.0 `info.fileLayers` implementation remains the compatibility contract for the plugin's declared minimum version: it returns a catalog count and dataset names (with raster handling in the current native reader); it does not return per-dataset byte sizes or feature counts. Current upstream main adds optional raster names and a `leftOut` count when a catalog listing is truncated, but these changes are not in the published target release. This reinforces the test-only budget design: derive conservative workspace-level byte bounds from the extracted package's own inspected file inventory, label them as overestimates, and never invent per-layer statistics.

No newer RustGIS release was installed or exercised. This refresh is source-level compatibility evidence only; no desktop runtime, live catalog, native package import, APRX reconstruction, or visual acceptance is claimed.


## RustGIS v0.11.0 standalone-table recovery contract — 2026-12-20

Source-audited against the published `v0.11.0` tag:

- `info.project` returns standalone `tables` with numeric `id`, `name`, row count, and field metadata.
- `table.remove` accepts a table name or exact ID; the old positional `at` parameter is explicitly refused. The importer must use the exact numeric ID from the before/after inventory, never a name.
- The engine's `table_remove_takes_a_standalone_table_out_of_the_project` test verifies that removing a table creates one undo step, does not change map layers, and undo restores the table. It also verifies IDs are not reused.
- `CommandSpec::new` defaults to `mutates: true`; `policy::effects::declared` adds `Effect::Edits` for mutating commands. `table.remove` therefore requires the plugin's `edit` permission.
- `PluginCommand::mutates` is based on the manifest's `edit` permission. The enclosing plugin command takes the guarded project snapshot; nested RustGIS commands execute as shared steps in that transaction.

Importer implication: the fake-host runner may safely model cleanup of one newly added table by exact ID and verify the complete table inventory returns to baseline. It must not auto-repair multiple additions or changed/removed pre-existing tables. The importer remains `files`-only and no live host mutation is enabled; `edit` permission still requires separate approval and disposable-project desktop acceptance.

Source references:
- [RustGIS v0.11.0 layer command definitions](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/layer.rs#L830-L848)
- [RustGIS v0.11.0 project inventory](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/project.rs#L1518-L1540)
- [RustGIS v0.11.0 command effect derivation](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/policy/effects.rs#L64-L75)
- [RustGIS v0.11.0 plugin edit-permission transaction flag](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/plugins/src/lib.rs#L400-L412)
- [RustGIS v0.11.0 `layer.addData` table-ID result shape](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/layer.rs#L2460-L2478)
- [RustGIS v0.11.0 standalone-table result IDs](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/layer.rs#L5772-L5785)
- [RustGIS v0.11.0 table removal and undo regression](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/tests/engine_part1/main.rs#L285-L320)


## RustGIS v0.11.0 map-import resource boundary — 2026-12-20

Source review of `crates/engine/src/cmd/items.rs::import_maps` establishes that `map.import` imports map objects, not the source project's standalone-table collection:

- A standalone map file is deserialized as one `Map`; a project/package import reads a `Project` but the importer takes only `project.maps` and pushes those maps into the destination project.
- Before pushing, the importer calls `m.renew_instance_id()` on the map object. It does not regenerate the contained layer IDs or group IDs. RustGIS's sample-project construction explicitly renews map IDs and then separately renews each layer ID when that is desired.
- Therefore, for the importer schedule (which imports one saved staging map), the exact layer/group ID sets should survive `map.save` → `map.import`, and the project-global standalone-table inventory should remain unchanged.
- The transaction runner currently verifies only layer/group counts after import. The next safety step is to verify exact ID sets and unchanged standalone-table inventory, including when `map.import` mutates and then returns an error or loses its response. Any unexpected table change must be reported as imported/unverified; do not guess cleanup for a map-import side effect.

Source references:
- [RustGIS v0.11.0 map import implementation](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/items.rs#L565-L708)
- [RustGIS v0.11.0 project inventory tables](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/project.rs#L1520-L1538)
- [RustGIS v0.11.0 sample map and layer identity renewal](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/sample.rs#L270-L278)


## RustGIS v0.11.0 process-plugin trust and edit-permission boundary — 2026-12-20

Important security qualification for this importer:

- RustGIS documents `runtime: "process"` plugins as programs running on the user's computer and explicitly says they are **not sandboxed**. The manifest's `files`-only declaration is not an OS-level filesystem sandbox and must not be described as one. The process plugin can use ordinary operating-system file APIs; it must be treated as trusted executable code.
- `map.save` is registered with `.view()` and `Effect::Files`: `.view()` sets `mutates = false`, so this command can be used under the current `files` permission without taking an automatic project-edit transaction.
- `map.import` is registered with `Effect::Files` but does not call `.view()`. `CommandSpec::new` defaults to `mutates = true`; policy adds `Effect::Edits` to every mutating command. A plugin therefore needs `edit` permission to invoke `map.import`.
- `PluginCommand::mutates()` is determined by whether the plugin manifest has `Permission::Edit`; enabling `edit` is a broad trust/transaction change for the plugin, not a narrowly scoped permission for one importer operation. The enclosing plugin command receives the host's guarded project-edit transaction.
- `table.remove` is also mutating and requires `edit`.

Consequences: the current `files`-only manifest intentionally cannot run the real `map.import`/table-cleanup transaction. The fake-host runner is not a live host adapter. Do not add `edit` permission until the user explicitly approves the broader process-plugin trust boundary, the exact command plan is audited, and disposable RustGIS Desktop acceptance is available. Do not claim the process plugin is sandboxed or that `files`-only confines its operating-system file access.

Source references:
- [RustGIS plugin runtime security description](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/plugins/src/lib.rs#L1-L18)
- [RustGIS `map.save` and `map.import` declarations](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/items.rs#L68-L80)
- [RustGIS command constructor defaults to mutating](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/lib.rs#L190-L210)
- [RustGIS `.view()` disables automatic project mutation](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/lib.rs#L293-L301)
- [RustGIS mutating commands gain the Edits effect](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/policy/effects.rs#L64-L75)
- [RustGIS plugin edit-permission transaction flag](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/plugins/src/lib.rs#L400-L405)


## RustGIS v0.11.0 group structure inventory — 2026-12-20

The published group command contract provides enough inventory to verify group parentage and direct layer membership:
- `group.add` creates a group with direct child layer IDs and an optional parent group ID.
- `group.setParent` changes the group's parent; its optional `before` argument also affects placement in the mixed Layers-pane outline.
- `info.project` reports each group with `id`, `layers` (direct child layer IDs), and `parent` (parent group ID or null).

The transaction runner now derives expected parent IDs and direct layer memberships from `group.add`/`group.setParent` schedule operations and verifies them both before saving and after import. It rejects boolean/non-numeric parent and child IDs. The published `info.project` response does not emit the outline directly, but it exposes the ordered layer IDs plus group IDs, direct child layer IDs, and parent IDs. Those fields are sufficient to port RustGIS `Map::outline` and reconstruct the mixed outline. `group.setParent`'s `before` argument changes layer order/parentage rather than persisting a separate `before` field. The runner still needs an exact outline reconstruction/verification step; do not claim drawing-order fidelity until that implementation and its regressions pass.

Source references:
- [RustGIS v0.11.0 group command declarations](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/group.rs#L10-L35)
- [RustGIS v0.11.0 group.add and group.setParent handlers](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/group.rs#L112-L225)
- [RustGIS v0.11.0 info.project layer and group inventory](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/project.rs#L1435-L1532)


### Mixed outline reconstruction source audit

RustGIS v0.11.0 `Map::outline(parent)` builds a mixed layer/group outline from the ordered `Map.layers` vector and each group's `children` and `parent` fields. `info.project` returns those component fields, so no new native query command is required to reconstruct the outline. The `LayerGroup` struct has no persistent `before` field; `group.setParent`/ `place_group` adjusts parentage and layer ordering. The importer plan already carries `order_path` and `before_node_key`, so the next implementation should port the upstream outline algorithm and compare the actual tree to the plan.

Source references:
- [RustGIS v0.11.0 Map::outline, chains, and layer_chains](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3210-L3315)
- [RustGIS v0.11.0 LayerGroup serialized fields](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L2720-L2770)
- [RustGIS v0.11.0 place_group ordering behavior](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3563-L3618)
- [RustGIS v0.11.0 info.project layer/group fields](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/project.rs#L1420-L1532)



### Shared layer/group identity and group-anchor resolution — 2026-12-20

RustGIS v0.11.0 uses one map-wide numeric ID namespace for layers, service groups, and layer groups. `Map::next_id` checks all three collections before allocating an ID; `Map::add_group` and dataset/layer creation both use that allocator. The fake host must not maintain independent layer and group counters: overlapping IDs would make numeric `group.setParent` before-anchors ambiguous.

The published `group.setParent` handler resolves a numeric `before` argument as a layer first, then as a group. When it is a group, `before_of` converts it to the first descendant layer in that group. This behavior depends on the shared ID namespace to avoid a group ID being mistaken for a layer ID.

The test-only fake host and transaction runner should therefore:
- Use one monotonically allocated item ID across layers and groups.
- Resolve a group `before` anchor to its first descendant layer in drawing order, and reject an empty group as an anchor.
- Mirror `Map::place_group` behavior for non-empty groups (move their descendant layer block) and empty groups (parent change plus group-vector end placement only).
- Reconstruct the mixed outline from `info.project` layer order and group `id`, `layers`, and `parent` fields, then compare it with the planned `order_path` tree.

Source references:
- [RustGIS v0.11.0 Map::next_id and shared ID allocation](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3094-L3108)
- [RustGIS v0.11.0 Map::add_group](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3136-L3151)
- [RustGIS v0.11.0 Map::add_dataset](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L4045-L4050)
- [RustGIS v0.11.0 group before-anchor resolution](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/group.rs#L196-L205)
- [RustGIS v0.11.0 Map::outline](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3277-L3312)
- [RustGIS v0.11.0 Map::place_group](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3563-L3611)

This is a source-level contract audit only. No live host mutation or desktop acceptance is implied.


## ArcGIS serialized layer order versus RustGIS Layers-pane order — 2026-12-20

Esri's public CIMMap API describes the map as an ordered list of layers where each layer draws on top of its preceding layers. `CIMGroupLayer` is described as an ordered collection of layers. The APRX graph reader currently records each map/group array position directly in `layer_order_path`; that path is therefore a serialized order, not yet proven to be identical to RustGIS's top-first Layers-pane outline.

RustGIS v0.11.0's `Map::outline` reads `Map.layers` in top-first order. `Map::add_dataset` allocates a map-wide item ID and inserts the new layer on top (`insert_on_top`, index 0); the `layer.addData` command delegates to that path. A fake host that appends layers is not faithful to the published command contract.

Before accepting mixed-outline verification, the importer must explicitly normalize the ArcGIS map and group child order paths to RustGIS's top-first outline semantics. The plan builder's sibling sorting and `group.setParent` before-anchor direction must be checked against that normalization. Test the map-level and nested-group cases separately, including loose layers and groups, rather than assuming raw ascending `order_path` is already top-first.

Source references:
- [Esri CIMMap ordered-layer drawing semantics](https://pro.arcgis.com/en/pro-app/3.5/sdk/api-reference/topic2824.html)
- [Esri CIMGroupLayer ordered collection](https://pro.arcgis.com/en/pro-app/3.5/sdk/api-reference/topic1991.html)
- [Esri CIMGroupLayer.Layers property](https://pro.arcgis.com/en/pro-app/3.6/sdk/api-reference/topic2001.html)
- [RustGIS v0.11.0 Map::insert_on_top](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3763-L3767)
- [RustGIS v0.11.0 Map::add_dataset](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L4045-L4050)
- [RustGIS v0.11.0 layer.addData handler](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/layer.rs#L2084-L2095)
- [RustGIS v0.11.0 Map::outline](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3277-L3312)

This is a source-level contract finding. It does not by itself prove the precise serialized direction of every APRX layer/group array variant; that must be validated in the parser/plan and against representative APRX data.


### ArcGIS CIM versus RustGIS layer-order direction — 2026-12-20

A source/official-documentation cross-check establishes the direction conversion:
- Esri's published `CIMMap` reference says the map contains an ordered layer list and each layer draws on top of its preceding layers. Thus CIM array order is bottom-to-top (first entry draws first/bottom; later entries draw above).
- The APRX graph reader preserves CIM array indices in ascending `order_path`.
- RustGIS v0.11.0 `Map.layers`/Layers-pane outline is top-first, and `Map::add_dataset` inserts each new layer on top. Therefore adding layers in ascending CIM order naturally produces the reversed, top-first RustGIS order.
- RustGIS `Map::outline` uses this top-first layer order plus group parent/children; empty groups are appended at the end of each level (bottom of the top-first outline).
- Consequently, the executor's group placement anchor must be the previous sibling in ascending CIM order (the lower sibling), not the next sibling. Empty groups must be a leading block in ascending CIM order, corresponding to a trailing block in RustGIS's top-first outline. Empty groups need their group-vector insertion order reversed to preserve top-first order among them; they should not be moved by a later `group.setParent` call.

This corrects the earlier experimental implementation that treated empty groups as a trailing block in CIM order and used the next sibling as the anchor. That logic must be replaced before any order-fidelity claim.

Sources:
- [Esri CIMMap: ordered list, each layer draws above its preceding layers](https://pro.arcgis.com/en/pro-app/3.5/sdk/api-reference/topic2824.html)
- [Esri Layers: layers at the bottom appear first and draw below layers above](https://doc.esri.com/en/arcgis-pro/latest/help/mapping/layer-properties/layers.html)
- [RustGIS v0.11.0 Map::add_dataset inserts on top](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L4046-L4060)
- [RustGIS v0.11.0 Map::add_group appends to group vector](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3139-L3160)
- [RustGIS v0.11.0 Map::outline is top-first and appends empty groups](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3210-L3315)


### Map-local resource ID identity across map import — 2026-12-20

RustGIS v0.11.0 `Map::next_id` allocates from one map-local namespace shared by layers, service groups, and layer groups. `Map::renew_instance_id` changes only the map's live `instance_id`; it does not regenerate child layer or group numeric IDs. The native `map.import` handler deserializes the saved map, renews the map instance identity, and inserts it into the project. Thus exact layer/group numeric-ID set verification after import is consistent with the published source contract.

The fake host now models one shared map-local ID counter for layers and layer groups. It does not model service groups; a future service-group feature must extend that allocator and inventory before execution is broadened.

Sources:
- [RustGIS v0.11.0 Map::renew_instance_id and shared Map::next_id allocator](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3050-L3105)
- [RustGIS v0.11.0 layer/group ID allocation](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3139-L3160)
- [RustGIS v0.11.0 map.import handler](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/items.rs#L640-L675)


## RustGIS group-depth ceiling — 2026-12-20

RustGIS v0.11.0 defines `MAX_GROUP_DEPTH = 8`. `Map::group_chain` and `Map::group_chains` stop at that ceiling; `Map::add_group` will not preserve a parent whose depth is already at the limit, and `Map::place_group` rejects a resulting hierarchy deeper than eight levels. The APRX read-only plan builder must reject a deeper group tree before any host call, and the test-only outline reconstruction must use the same limit rather than an arbitrary larger recursion cap.

Source references: [MAX_GROUP_DEPTH](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L2712), [Map::add_group parent-depth behavior](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3142), [Map::group_chain](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3195), [Map::group_chains](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3234), and [Map::place_group depth validation](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3546-L3547).

Implementation verification — 2026-12-20: the unified APRX planner now enforces this ceiling before schedule construction. Planner and executor share one `RUSTGIS_MAX_GROUP_DEPTH = 8` constant; the executor validates the complete group inventory, including deferred groups, and the fake host/outline reconstruction use the same value. Eight levels are accepted and a ninth is rejected in planner, executor, fake-host, and outline regressions. Exact code head `b317d87fb2f5e262010170c334e2c8c36eca2bd5` passed Windows/macOS/Linux push CI [50643747079](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50643747079) and PR CI [50643752370](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50643752370), with 178 unified tests run per platform; 177 passed and one private real-PPKX test was skipped. This validates read-only planning and fake-host behavior only; it does not authorize live mutation or establish nested CIM group-array direction.


### Nested CIMGroupLayer order-direction evidence limit — 2026-12-20

Esri's CIMMap documentation establishes bottom-to-top drawing order for the map-level layer list. The public `CIMGroupLayer.Layers` property documentation establishes that the child collection is ordered, but does not explicitly state the direction. The current importer normalizes nested group child paths using the same bottom-to-top assumption as the map-level list. Keep that assumption marked unverified until a representative PPKX fixture or stronger authoritative evidence confirms it; the private fixture CI test was skipped in the latest accepted run.


### Native project inventory ID contract — 2026-12-20

Published RustGIS v0.11.0 `info.project` emits numeric IDs for map layers, layer groups, and project tables. The test-only runner now requires non-negative integer IDs and rejects missing, boolean, string, negative, or duplicate IDs before converting records to ID-keyed dictionaries. The mixed-outline reconstruction additionally rejects duplicate layer-order IDs, malformed group IDs, absent group-child layer references, and duplicate child membership.

Exact code head `d604cf7bb0e8c54e7bce859f5725550a2750604a` passed Windows/macOS/Linux push CI [50644993168](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644993168) and PR CI [50644997113](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644997113): 183 unified tests ran per platform, 182 passed and one private real-PPKX test was skipped. This validates only the fake-host inventory/outline contract, not live Desktop behavior or nested CIM child-array direction.


### Published-release and upstream-source refresh — 2026-12-20

The current GitHub Releases listing for `opengeos/RustGIS` still identifies `v0.11.0` (published 2026-12-14; tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`) as the latest published release. Current upstream `main` has advanced to `bb5df31ecaf8a62400de52f9fed3a29a1a2d7426` (2026-12-20); its latest commit concerns QGIS style export and does not establish a new RustGIS release or alter this plugin's target baseline.

Relevant current-main source was rechecked at this head: `crates/data/src/package.rs` (blob `a75534373370f2f4c6fc25d848e60b358fded22c`), `crates/engine/src/cmd/packages.rs` (blob `a2961dfda6968d00bb4f9cbe70f0a7bc1f8af915`), `crates/data/src/filegdb.rs` (blob `1c5ec4a69c714cfa1995851656a7e45b374e6dd4`), and `docs/plugins.md` (blob `67ff814e01de5886fba7df94d879e5012d6a7d31`). The current source continues to describe native, bounded ArcGIS package unpacking and Add Data selection by contained dataset path, and FileGDB catalog listing of feature classes, tables, and raster dataset names (up to its documented limit). It does not make those unreleased current-main changes part of the v0.11.0 runtime contract. The published v0.11.0 compatibility conclusion remains unchanged; no current-main build was installed or exercised in this refresh.
### RustGIS release and plugin-contract refresh — 2026-12-20

The current GitHub Releases listing for `opengeos/RustGIS` still identifies **v0.11.0**, published 2026-12-14 at tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`, as the latest published release. Current upstream `main` is `35ae86ec7eb1aaedb84649d9cb84986462b4863e` (2026-12-20). Its latest commit is a georeferencing UI change; it is unreleased and is not the plugin compatibility baseline.

Relevant source comparison:
- `crates/plugins/src/lib.rs` is blob `451ba1e3c8943ee2c9e9699eef7353e91bff3d8c` at both v0.11.0 and current main.
- `crates/plugins/src/process.rs` is blob `9bb27da4a6014cce99ebd6e5e770b2b97a14a98d` at both v0.11.0 and current main. It continues to define the process-plugin ABI behavior, including the 120-second command timeout and 3-second exit grace.
- `crates/plugins/src/manifest.rs` changed from v0.11.0 blob `9fde0f3d2ea159dfcebe1ee0dce4a8891431dc41` to main blob `b7c3acf080311f1d4bde489f039bcbbd5148927a`; the inspected `Permission` enum remains `edit`, `files`, and `network`, with `files` defined for user-named file reads/writes and `edit` for project changes/layer addition.
- Plugin documentation changed from `777a322ba0f09eec27614452a1180f4b8a0a8a06` at v0.11.0 to `67ff814e01de5886fba7df94d879e5012d6a7d31` on main; the process-plugin not-sandboxed warning remains.

The current importer artifact manifests were independently inspected and still declare ABI 1, minimum RustGIS 0.11.0, process runtime, and only the `files` permission. No reason was found to change the supported v0.11.0 baseline or introduce host mutation for this read-only preview. No current-main build was installed or exercised.

### Documentation-head CI and package evidence — 2026-12-20

Importer PR #5 documentation head `85e1e85fa3200df362a1ecd2d2d98c3359108d0f` passed exact-head PR CI [50676594795](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50676594795) on Windows, Linux, and macOS. All three platform artifacts were inspected; each contains 20 entries and 15 parseable Python files, with ABI 1, RustGIS 0.11.0 minimum, process runtime, files-only permissions, and three non-mutating commands. Shared non-binary package files match across platforms after line-ending normalization. The private real-PPKX test was skipped on every platform because the fixture Actions secret is unavailable.

This CI/package result does not establish the serialized nested-group array direction or live RustGIS behavior. Preserve the ordering limitation and keep project reconstruction/host mutation disabled until the separate real-PPKX and user-acceptance gates are satisfied.
### Latest documentation-head compatibility verification — 2026-12-20

Importer documentation-only head `74fec29f158dfb7c8d3427122814f04233c06320` passed push CI [50677230673](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50677230673) and PR CI [50677234952](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50677234952) on Windows, Linux, and macOS. All three PR artifacts were inspected and retain ABI 1, RustGIS minimum 0.11.0, process runtime, files-only permission, and three non-mutating commands. This confirms package compatibility with the published v0.11.0 baseline for this docs-only head; it is not a RustGIS installation or Desktop acceptance test.

The private real-PPKX test was skipped because `ARCGIS_FIXTURES_TOKEN` remains unconfigured. The nested `CIMGroupLayer.Layers` direction remains unverified; map-level ordering documentation cannot substitute for a real serialized sequence compared against a known original Contents-pane order.



### APRX nested group-order evidence refresh — 2026-12-21

The optional Esri Utility Network Display visual-oracle test now executes successfully against the private fixture package and confirms the documented CIMSubtypeGroupLayer direct-child sequence (Unknown, Pipe Casing). Repeated matching map instances are resolved by a unique ordered signature; production parser/order code remains unchanged.

At importer documentation head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, push Linux passed with 13 package-inspection tests and 185 unified foundation tests; the visual oracle ran and passed. Push Windows was still in progress and macOS queued; PR Linux/Windows were still in progress and macOS queued. Earlier macOS jobs were cancelled by concurrency and are not accepted as passes. Exact-head runs: [push 50834256605](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834256605) and [PR 50834267245](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834267245).

The fourth fixture includes both ordinary CIMGroupLayer and subtype group types (2 and 12 respectively), but no ordinary-group screenshot oracle has been established. The tutorial-derived Madrid Solar Project example documents an ordinary group with two named children, but its workflow adds a live web feature layer to a new map and does not provide a saved matching APRX/PPKX in the tutorial. It is therefore not yet a valid serialized-versus-original-project oracle. Keep ordinary CIMGroupLayer direction provisional.


### Exact-head visual-oracle CI status — 2026-12-21

At importer documentation head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, the visual-oracle test passed on push Linux and Windows and PR Linux. Each completed job checked out private fixtures and passed 13 package-inspection tests and 185 unified foundation tests. PR Windows remained in progress and macOS was queued in both runs at this update. Earlier macOS jobs were cancelled and are not counted as successful. The subtype result does not establish ordinary CIMGroupLayer ordering.

### Exact-head CI and group-order evidence refresh — 2026-12-21

At importer head `5b79045af3ad9eaa36fb972dfa66a79673497aad`, push Linux/Windows and PR Linux/Windows passed. Both macOS jobs are still queued. The completed jobs checked out private fixtures and passed 13 package-inspection tests, 185 unified foundation tests, and the subtype-group visual oracle. The oracle validates only the documented subtype-group sequence; it does not validate ordinary `CIMGroupLayer` ordering. [Push run 50834256605](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834256605); [PR run 50834267245](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50834267245).

Esri's group-layer documentation says group sublayers can be in any order but does not define how the serialized `CIMGroupLayer.Layers` array maps to the Contents pane. The Madrid Solar example lacks a matching saved project package and is not an acceptable visual oracle. Ordinary group ordering remains provisional; do not change production order based on the subtype result or generic drawing-order documentation.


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


## Published RustGIS v0.12.0 release review — 2026-12-21

The latest published release is now [RustGIS v0.12.0](https://github.com/opengeos/RustGIS/releases/tag/v0.12.0), published 2026-12-21 (release tag target 143e916b667f8c49f614f86204360d83e338fac5). The previously documented v0.11.0 target remains the validated API baseline for the current ArcGIS Import PR #5; do not silently change that target or infer that the user has installed v0.12.0.

Relevant v0.12.0 capability change: native ArcGIS package opening through Add Data was released (RustGIS PR [#4629](https://github.com/opengeos/RustGIS/pull/4629), building on safe package unpacking in [#4515](https://github.com/opengeos/RustGIS/pull/4515)). The release notes say ArcGIS packages can be opened through Add Data. The implementation description states that the native workflow unpacks .ppkx and related packages and adds contained datasets through the native data-add path. It explicitly reports project-document resources such as .aprx, .mapx, .lyrx, .pagx, .mxd, and .lyr as dropped package documents pending separate project support. Therefore this capability may replace or complement parts of package data extraction/addition in a future v0.12-compatible workflow, but it is not evidence of APRX map/group reconstruction or preservation of project documents.

Compatibility actions before changing the importer target or enabling runtime reconstruction:
- Compare the published v0.12.0 plugin/command contract and native package APIs with the v0.11.0 APIs pinned by PR #5.
- Determine whether native package Add Data can safely be reused without bypassing the importer's user-selected extraction workflow, source inspection, sanitized dependency report, or project reconstruction plan.
- Keep the APRX CIM graph, ordering, and project-document reconstruction work separate from native package dataset addition.
- Record v0.12.0 installation/runtime evidence separately; release publication and source/PR inspection do not prove the user's installed version or desktop behavior.

This review is a release-note and merged-source capability finding only. No v0.12.0 desktop installation or runtime test was performed.


## Importer exact-head push CI rerun completed — 2026-12-22

The separate push workflow [50922304586](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50922304586) for importer head `07a968198745f5644c4872a2a5fbdb51762096fb` is now completed successfully. Its previously cancelled macOS job was rerun individually and passed (job `157203519592`); Windows `157203521684` and Linux `157203602409` also passed. This corrects the earlier pending/cancelled status recorded in the historical entries above. The exact-head PR workflow `50922309140` was independently green on all three platforms and its artifacts were structurally inspected.

This CI result validates the tested source/test suite on those runners only. It does not establish RustGIS desktop runtime behavior, native package-add interoperability, APRX reconstruction, or visual fidelity. PR #5 remains open, draft, and unmerged; no host execution or permission escalation is authorized.


## RustGIS v0.12.0 plugin/API compatibility review completed — 2026-12-22

Compared the published v0.11.0 tag (`277d8b3f0a659a79931e0eb1a58276c92b3691a7`) with v0.12.0 (`143e916b667f8c49f614f86204360d83e338fac5`) in `docs/plugins.md`, `crates/plugins/src/manifest.rs`, `crates/engine/command-surface.txt`, and the group, layer, and project command implementations.

- Plugin ABI remains version 1; the permission enum remains `edit`, `files`, and `network`. The importer can retain its current minimum-version declaration and files-only permission on the evidence reviewed.
- The native reconstruction command subset remains available in both versions: `map.import`, `layer.addData`, `group.add`, `group.move`, `group.set`, `group.scaleRange`, `group.setParent`, `layer.group`, `layer.move`, and `info.project`. The inspected group move/parent and layer move implementations are unchanged in the two tags.
- v0.12.0 expands native `layer.addData` package handling, with a package-aware preparation path; v0.11.0's Add Data implementation refuses Esri packages. The new behavior must not be assumed by PR #5's v0.11.0 target.
- v0.12.0 native package Add Data adds contained datasets but drops ArcGIS project-document resources (APRX, MAPX, LYRX, PAGX, MXD, LYR). It is not project-document import or reconstruction and does not replace the APRX reader/graph/planner.
- `project.openText` accepts RustGIS project JSON, not ArcGIS APRX documents.

Decision: retain the v0.11.0 minimum version and design reconstruction against that version's existing native APIs. Treat v0.12.0 package Add Data as an optional future data-ingestion capability only, subject to explicit version approval and runtime testing. This is a source-level contract review, not desktop/runtime compatibility evidence.

The exact importer head `7f79fde826438594d7be380ee50b6bea36b64ebe` now has successful exact-head push [51077145160](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51077145160) and PR [51077161432](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51077161432) workflows. The PR workflow's latest attempt 5 passed on macOS (`157822480392`), Windows (`157822483740`), and Linux (`157822579718`). This closes the latest cross-platform CI gate only; it does not prove desktop runtime, package import, project reconstruction, or visual fidelity. PR #5 remains open/draft/unmerged, host execution disabled, and manifest permission files-only.


## v0.11.0 APRX reconstruction command permission audit — 2026-12-22

Direct source review resolved the host-command permission classification for the test-only reconstruction transaction. In RustGIS v0.11.0, `CommandSpec::view()` sets `mutates = false`; otherwise `CommandSpec::new` starts with `mutates = true`. The policy derives `Effect::Edits` from `mutates`, and the plugin policy checks `Permission::Edit` for `Edits`; declared `Effect::Files` separately requires `Permission::Files`.

| Command | Source classification | Permission |
|---|---|---|
| `map.new`, `map.remove` | Mutating | `edit` |
| `map.activate` | `.view()`, no edit effect | No `edit` requirement of its own |
| `layer.addData` | Mutating + Files | `edit` + `files` |
| `group.add`, `group.setParent` | Mutating | `edit` |
| `map.save` | `.view()` + Files | `files` |
| `map.import` | Mutating + Files | `edit` + `files` |
| `info.project` | Read-only `.view()` | No `edit` requirement of its own |

Primary source references: [navigate.rs](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/navigate.rs), [items.rs](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/items.rs), [layer.rs](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/layer.rs), [group.rs](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/group.rs), [CommandSpec::view and mutates](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/lib.rs), [effect derivation](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/policy/effects.rs), [plugin effect decisions](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/policy/decide.rs), and [plugin host command bridge](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/engine/src/cmd/plugins.rs).

This confirms that `map.activate` is view-only; the `edit` requirement is still necessary for map.new/remove, layer.addData, group.add/setParent, and map.import. `map.save` needs files but not edit by itself. This is source-level permission analysis only. The process-plugin runtime is not sandboxed, so manifest permissions are host-request gates, not operating-system isolation. The user's approval for `edit` + `files` and the disposable-project desktop test plan remains outstanding; retain the current files-only manifest and execution-disabled state.
