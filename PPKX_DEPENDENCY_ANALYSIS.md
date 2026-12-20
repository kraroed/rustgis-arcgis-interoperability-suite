# PPKX Dependency Analysis Plan

**Status:** ZIP/7-Zip archive support, destination isolation, extraction hardening, and inspection-coverage reporting passed cross-platform CI on unified PR #4 (latest corrected run [50346137610](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50346137610)). The replacement Windows `.rgplugin` was downloaded and structurally verified. Both private real-world PPKX fixtures were successfully opened by the standalone package importer's real-fixture CI tests ([50317239557](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50317239557)): private checkout succeeded and all 7 tests passed. Those fixture tests currently assert 7-Zip format and non-empty archive metadata only; detailed item-by-item inventory, real extraction verification, APRX structural inspection, full dependency resolution, unified-plugin fixture execution, and RustGIS desktop acceptance are tracked as separate gates.  
**Applies to:** The package-aware `.ppkx` workflow in ArcGIS Import.

## 1. Verified package behavior

Esri documents a project package as containing the project file, referenced data, item connections, toolboxes, geoprocessing history, and attachments. Project packages can contain two `.aprx` variants: a `p20` project compatible with ArcGIS Pro 2.x and a `p30` project compatible with ArcGIS Pro 3.x. ArcGIS Pro selects the compatible project when opening the package.

Sources:
- [Esri: Terminology for working with projects](https://doc.esri.com/en/arcgis-pro/latest/help/projects/terminology-for-working-with-projects.html)
- [Esri: A guide to ArcGIS Pro project packages](https://www.esri.com/arcgis-blog/products/arcgis-pro/sharing-collaboration/project-packages-ppkx-files)

Esri also documents that enterprise database data, UNC-path data, styles, and connections may be referenced rather than copied into a package when sharing within an organization. A `.ppkx` therefore must not be assumed to be fully self-contained.

Source:
- [Esri: Share a project package](https://doc.esri.com/en/arcgis-pro/latest/help/sharing/overview/project-package.html)

## 2. Parser strategy by resource

### APRX project archives — license-free CIM route

**Product requirement:** APRX inspection and PPKX project import must run without ArcGIS Pro, ArcPy, the ArcGIS Pro SDK, or an Esri license. This is mandatory for users who cannot afford or access Esri software.

- Treat APRX as a structured archive, not as a SQLite database. Do not query undocumented SQLite tables.
- Inspect the archive's actual members and compatibility variants. Available format research identifies older APRX projects with CIM XML parts and newer projects with CIM JSON parts; confirm serialization and naming against our private real fixtures before making format assumptions.
- Normalize CIM XML and JSON into one internal object representation. Preserve part identity, member order where meaningful, CIM object types, and CIMPATH relationships. Resolve references case-insensitively because member/reference casing can vary.
- Separate archive safety, CIM decoding, project-index/reference resolution, maps/layers/tables/layout discovery, data-source normalization/redaction, and RustGIS conversion.
- Bound member count, per-part size, total decompressed bytes, nesting depth, and parser work. Reject unsafe paths, symlinks, duplicate normalized names, malformed structures, and entity declarations. Never treat an unreadable part as a clean/empty project.
- Preserve unknown CIM object types and source files. Report unknown, unresolved, and unsupported structures explicitly; never silently drop them.
- Keep package compatibility variants distinct during inspection but avoid presenting a p20/p30 pair as two unrelated user projects.
- The MIT-licensed [uhsear/cimscan](https://github.com/uhsear/cimscan) demonstrates license-free reading of APRX CIM XML/JSON and reference traversal using Python's standard library. It is a research/reference implementation, not an automatically approved dependency. Our implementation must undergo independent security review, test coverage, real-fixture validation, and attribution/license review before any code reuse.
- Optional comparison by maintainers who already have ArcGIS Pro may be supplementary only. It must never be a product runtime, distribution, CI, or user-acceptance prerequisite.

Research references:
- [Esri CIM specification](https://github.com/Esri/cim-spec) — describes CIM as the JSON object model for maps, scenes, layouts, layers, symbols, and styles; versioned specification documents.
- [uhsear/cimscan](https://github.com/uhsear/cimscan) — MIT-licensed implementation demonstrating older XML and newer JSON APRX CIM-part inspection without ArcGIS licensing.
- [Esri: ArcGIS Pro project files and packages](https://doc.esri.com/en/arcgis-pro/latest/help/projects/what-is-a-project.html) — describes APRX project content and external data connections.
- [Esri: project package structure](https://doc.esri.com/en/arcgis-pro/latest/help/projects/terminology-for-working-with-projects.html) — documents p20/p30 project compatibility variants in project packages.

### `.lyrx` layer documents

Esri documents that `.lyrx` stores CIM content in JSON, with layer definitions under `layerDefinitions`. Esri's documented CIM examples include a `dataConnection` object with fields such as `workspaceConnectionString`, `workspaceFactory`, and `dataset`.

Sources:
- [Esri: Output symbology in scripts](https://doc.esri.com/en/arcgis-pro/latest/arcpy/geoprocessing_and_python/setting-output-symbology-in-scripts.html)
- [Esri: Updating and fixing data sources](https://doc.esri.com/en/arcgis-pro/latest/arcpy/mapping/updatingandfixingdatasources.html)

The first adapter is implemented in `arcgis_import/lyrx_dependencies.py` and integrated into PPKX inspection. It requires a `layerDefinitions` array, traverses nested CIM objects for `dataConnection` objects, and inspects only documented `workspaceConnectionString`, `workspaceFactory`, and `dataset` fields. It enforces an 8 MiB document limit, 100,000-node traversal limit, and 64-level depth limit. It classifies references as packaged, external, unresolved, or unsupported; packaged matches require an exact normalized package path or geodatabase root, never a basename-only match. Raw connection strings are not persisted, and source `.lyrx` files remain unchanged. This is dependency inventory only, not a layer converter or complete CIM/project dependency parser. Synthetic and PPKX integration tests have been added; real ArcGIS Pro fixtures remain required.

### `.mapx` map documents

- Inspect representative real-world fixtures and current Esri documentation before treating any JSON paths as stable.
- Reuse only connection fields verified against actual map-document samples and supported CIM documentation.
- Keep the parser separate from the `.lyrx` adapter even if both use JSON/CIM structures.


## 2A. ArcGIS package archive containers

The two user-supplied real-world packages, `Fixture B` and `Fixture A`, have the 7-Zip signature `37 7A BC AF 27 1C`; they are not ZIP files. The original importer was ZIP-only and rejected both before inventory.

The current PPKX branch adds pinned `py7zr==1.1.4` support while retaining ZIP compatibility. Member metadata from both formats passes the same cross-platform path normalization, collision, special-member, symlink, entry-count, per-file-size, and total-uncompressed-size checks. For 7z, extraction uses py7zr's `max_extract_size` and sets `enable_symlink=False`. Project and layer member inspection extracts only the selected preflighted member into a temporary directory; oversized members are not inspected. The library version is pinned to 1.1.4, which includes fixes for archive path-write, crafted-header memory-exhaustion, and crafted-stream hang issues.

The first 7-Zip CI attempt [50231264128](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50231264128) found an API mismatch on Linux: py7zr 1.1.4 does not accept the newer enable_symlink argument on extract/extractall. The implementation was corrected to use the stable 1.1.4 API while rejecting symlink/special members in preflight. Corrected head `97a3f806b4f65f753d139db5e2afe3ba2d316b6c` passed all three platforms in [run 50231586962](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50231586962); each platform passed all 15 package tests, including synthetic 7z inspection/extraction, and completed unified-plugin tests and platform package builds. The intermediate-head run [50231202154](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50231202154) was cancelled as superseded. CI uses synthetic 7z fixtures and does not include the user's package files. After CI passes, inspect and extract both supplied packages locally, compare their inventory with known ArcGIS Pro contents, and retain them as real-world acceptance fixtures. Do not upload these private fixtures into the public repository.

Sources: [py7zr API](https://py7zr.readthedocs.io/en/latest/api.html), [py7zr 1.1.4 release and security notes](https://pypi.org/project/py7zr/).

## 2B. Supplied real-world package acceptance fixtures

Two user-supplied packages are available for acceptance testing:

| Fixture | Size | Container signature | Member inventory |
|---|---:|---|---|
| `Fixture B` | 7,912,361 bytes | 7-Zip signature verified | Standalone importer real-fixture inspection test passed; detailed listing not exported |
| `Fixture A` | 1,532,063 bytes | 7-Zip signature verified | Standalone importer real-fixture inspection test passed; detailed listing not exported |

The fixtures are stored in the private repository [kraroed/rustgis-arcgis-test-fixtures](https://github.com/kraroed/rustgis-arcgis-test-fixtures), on `main` at repository root: [Fixture B](https://github.com/kraroed/rustgis-arcgis-test-fixtures/blob/main/Fixture B) (7,912,361 bytes) and [Fixture A](https://github.com/kraroed/rustgis-arcgis-test-fixtures/blob/main/Fixture A) (1,532,063 bytes). GitHub's repository contents API confirmed both exact paths and sizes. Their 7-Zip signature was verified in the earlier file review, but archive member counts/resource lists have not yet been independently confirmed. Earlier descriptions of their contents remain provisional until importer-driven inventory is produced.

The latest cross-platform CI run uses synthetic 7z archives only; it does not contain these private samples. The next real-world acceptance pass must use the Windows plugin artifact from [CI run 50233914503](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50233914503) or a subsequent test build:

1. Inspect each package without extracting it; save the JSON inventory report.
2. Compare archive entry counts, project variants, geodatabase roots, and resource groups against an authoritative ArcGIS Pro view or a separately verified archive listing.
3. Extract each package into a new, empty destination folder.
4. Verify all extracted paths remain inside the destination, original resources are retained, the report is present, and no pre-existing destination content was overwritten.
5. Open representative extracted geodatabases in RustGIS and record any unsupported content as a warning rather than implying project reconstruction.
6. Keep the package importer marked draft until both packages pass.

The Windows artifact is a CI test build, not a published Marketplace release. No private package content is committed to the public repository.

## 3. Dependency classification rules

Classify each extracted connection independently and retain the original resource and layer identity.

| Classification | Required evidence |
|---|---|
| **Packaged** | A normalized relative reference resolves to a specific file or geodatabase root present in the package inventory/extraction. Record the matched package path. |
| **External** | A service URL, UNC path, enterprise database connection, or absolute filesystem path points outside the extracted package. Redact secrets before reporting. |
| **Unresolved** | A relative or otherwise interpretable reference cannot be matched to a packaged resource, or the path cannot be normalized confidently. |
| **Unsupported** | The connection type or data-source structure is recognized but the importer has no safe resolver/converter for it. |
| **Not inspected** | The containing resource is opaque or no validated parser is available. Do not represent this as an empty dependency set. |

Important rules:

- Resolve relative paths against the documented package/project home context, not the process working directory.
- Normalize separators and case for matching Windows paths, while preserving the original source string in a protected diagnostic field only if it contains no credentials.
- Do not classify a path as packaged merely because a filename or basename happens to match; require a defensible normalized path or geodatabase-root match.
- Treat service endpoints, UNC shares, and enterprise geodatabase references as external unless the package inventory proves a matching packaged copy is actually referenced.
- Never claim a package is portable simply because it contains local data. External references may coexist with packaged resources.

## 4. Credential and privacy handling

Connection strings can contain usernames, passwords, tokens, keys, or authentication data. The dependency report must:

- avoid persisting or logging raw connection strings; extract only the database locator needed for local path matching;
- avoid logging raw connection strings in errors;
- avoid exposing full usernames or connection-file contents unless they are demonstrably non-sensitive and required;
- keep source files unchanged;
- use sanitized connection summaries in user-visible reports.

## 5. Implementation sequence

1. **Current inventory foundation:** archive safety, resource groups, geodatabase roots, and p20/p30 project-variant identification. The supplied real-world packages use 7-Zip, so the importer now supports ZIP and 7z through the pinned py7zr 1.1.4 library. The same member-name/collision/size preflight is applied to both; 7z extraction sets a total extraction-size ceiling. Symlink and special-file members are rejected during preflight before any extraction; the stable py7zr 1.1.4 API does not expose the newer enable_symlink argument. Synthetic 7z inspect/extract tests are in CI, but the two supplied packages have not yet been successfully inspected or extracted by the importer. Do not overstate dependency resolution.
2. **Initial `.lyrx` adapter:** implemented with bounded JSON traversal, documented connection fields, credential-safe summaries, exact package-path matching, and synthetic/integration tests. Current-head cross-platform CI passed in [run 50229373442](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50229373442) on Windows, Linux, and macOS. Real-world ArcGIS Pro fixture validation remains open. Real-world fixture validation remains open.
3. **`.mapx` adapter:** proceed only after representative fixtures and verified structure are available.
4. **Project-level APRX access:** implement the bounded, license-free CIM XML/JSON parser and reference resolver; preserve source and report unsupported structures.
5. **Package dependency graph:** connect project/map/layer references to package resources; report missing, external, unsupported, and matched packaged resources with evidence.
6. **Conversion routing:** send only validated, supported resources to the relevant data/style/layout converters. Keep package extraction separate from project reconstruction.

## 6. Required test fixtures

- A package with both `p20` and `p30` project files.
- A layer referencing a packaged file geodatabase and a known feature class.
- A layer referencing a packaged raster or shapefile.
- A layer referencing an external UNC path.
- A layer referencing an enterprise geodatabase/service URL.
- A relative reference that is not present in the package.
- Connection strings containing fake credentials to verify redaction.
- An unknown or unsupported connection type.
- Malformed and oversized JSON resources to verify bounded, failure-safe parsing.
- A package containing multiple similar basenames in different folders to prevent false packaged matches.

## 7. Acceptance boundary

Dependency extraction is not accepted until the parser is tested against representative real-world `.ppkx` files and its classifications are compared with the source project in ArcGIS Pro or another authoritative view. Synthetic fixtures and successful CI are necessary but do not replace this acceptance. A successful ZIP extraction or resource inventory is not proof of project reconstruction or dependency completeness.

## 2C. Correct interpretation of project and layer definitions inside PPKX

The standard project package is centered on its embedded .aprx project file(s). ArcGIS Pro stores maps, layouts, reports, and other project items in the project file; layer objects and their data-source connections are part of those maps. A normal package should therefore not be expected to contain a separate .lyrx for every map layer or a separate .mapx for every map. The standalone formats are independent export/share artifacts, not the canonical internal representation of a packaged project.

Esri documents the PPKX home-folder structure as containing two .aprx compatibility variants: one for ArcGIS Pro 2.x and one for 3.x. The exact folder labels evolve with major versions (for example, p20 and p30); package creation can also be configured for current-version-only output, so the importer must not require exactly two project files. The current inventory already lists every embedded .aprx, records its container signature and size, and classifies known compatibility folders. That is a useful inventory only; it does not parse maps, layers, renderers, layouts, or data connections stored inside the APRX.

Standalone .lyrx and .mapx files may still appear as explicitly added package resources/attachments or as independent project resources. Their absence is normal and must not be reported as missing project content. The Package Project tool supports additional files; attachments are not the authoritative representation of the project's maps and layers.

### Consequences for importer design

1. **Treat embedded APRX as the primary project definition.** Inventory every embedded APRX compatibility variant when present, select/label them by compatibility, and do not double-count a pair of variants as two different projects.
2. **Do not require .lyrx or .mapx members.** Keep their standalone adapters as optional paths for actual members only. An empty group is informational, not a warning.
3. **Move project dependency discovery to APRX.** The existing .lyrx JSON adapter remains useful for standalone .lyrx members, but it cannot discover the package's complete map/layer graph. APRX inspection needs a bounded, license-free CIM XML/JSON parser and project-reference resolver. Do not query undocumented SQLite tables or infer layer definitions from file names.
4. **Separate project structure from datasets.** Once a supported APRX reader exists, report maps, layers, tables, layouts, renderer/symbol references, and data connections as project objects linked to package resources or external sources. Do not mistake a dataset being present in the archive for proof that a particular project layer references it.
5. **Keep extraction and reconstruction claims distinct.** Safely extracting the package preserves the APRX, but it does not import the APRX's map/layer definitions into RustGIS. Until reconstruction is implemented, report the project definition as preserved but not interpreted/reconstructed.
6. **Validate with real projects without Esri prerequisites.** Use the supplied real PPKX fixtures, sanitized structural assertions, synthetic XML/JSON CIM cases, and independent parser cross-checks where available. ArcGIS Pro may be used by maintainers for supplemental comparison if they already have access, but its absence must not block implementation, CI, or acceptance.

Esri references: [Project package structure and compatibility variants](https://doc.esri.com/en/arcgis-pro/latest/help/projects/terminology-for-working-with-projects.html); [Package Project contents and additional files](https://doc.esri.com/en/arcgis-pro/latest/tool-reference/data-management/package-project.html); [Esri guide to PPKX contents and attachments](https://www.esri.com/arcgis-blog/products/arcgis-pro/sharing-collaboration/project-packages-ppkx-files).


## 2D. Extraction destination isolation regression fix

A source review found that the documented requirement to extract only into a new or empty destination was not enforced by the implementation. ZIP extraction opened target files for writing, and 7-Zip extraction used `extractall`, so an existing destination could receive overwritten or mixed content.

The current PPKX branch now checks the destination before inspecting/extracting resources:
- reject a symbolic-link destination;
- reject an existing path that is not a directory;
- reject an existing directory containing any entries;
- create the destination only when it does not already exist.

Regression tests cover both ZIP and 7-Zip archives and verify that an existing sentinel file remains unchanged and no package file is written when the destination is non-empty.

Implementation commits: `fca02f2e6251a538af0120accf88f41eec5557b1` and `1031a2407d3629a02d983ece84cefed081d7a0d8`. Latest branch head: `1031a2407d3629a02d983ece84cefed081d7a0d8`.

**Validation state:** the destination-isolation head passed cross-platform CI in [run 50233914503](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50233914503). Windows, Linux, and macOS jobs all passed, including the ZIP/7-Zip package regression tests. The PR remains draft pending real-world fixture and RustGIS UI acceptance.


## 2E. APRX inspection — license-free native parser (required direction)

**Product requirement:** APRX inspection and PPKX project import must work on a machine with RustGIS and its supported dependencies only. ArcGIS Pro, ArcPy, ArcGIS Pro SDK, and an Esri license must never be required, bundled, installed, or silently invoked by the primary workflow. This is a core accessibility and product-purpose requirement: RustGIS must serve users who cannot afford or access Esri software.

The previous proposal to use an optional ArcGIS Pro bridge as the primary inspection design is superseded. ArcGIS Pro may be used by maintainers as an optional external comparison/validation reference when available, but no product capability or acceptance test may depend on it.

### Parser direction

1. Treat APRX as a structured container and parse it without Esri runtime components. Do not query undocumented SQLite tables or assume every APRX is a SQLite database.
2. Inspect container members and compatibility variants first. Available research indicates that APRX variants can contain CIM XML parts in older projects and CIM JSON parts in newer projects; member naming/casing and internal organization vary. Confirm these facts against the supplied real fixtures before implementing assumptions.
3. Build a bounded, read-only parser for the CIM serializations and project relationship/index structures. Normalize XML and JSON into a common internal representation, preserve object identity/order and relationships, and classify unknown object types rather than silently discarding them.
4. Keep parsing stages separate: container detection; version/variant identification; CIM part decoding; project index/relationship resolution; map/layer/table/layout extraction; data-source normalization and secret redaction; then RustGIS-native conversion.
5. Support multiple APRX compatibility variants when present in a PPKX, identify which variant is selected, and avoid double-counting variants as independent user projects.
6. Never emit raw connection strings, passwords, tokens, credential-bearing URLs, private fixture member paths, or source content into public CI artifacts. Preserve exact source resources during extraction.
7. Use explicit size, entry-count, recursion-depth, and object-count limits. Reject malformed, encrypted, truncated, or unsupported content with precise diagnostics; do not label a partially read project as fully inspected.
8. Make project parsing independently testable with synthetic XML/JSON CIM fixtures and the private real-world PPKX fixtures. Reports must distinguish parsed, unsupported, unresolved, and not-inspected objects.
9. Feed only validated normalized project objects to RustGIS-native map/layer/layout/data converters. Inspection is not reconstruction; do not claim successful project import until the native project model and fidelity tests pass.

### Open-source research lead

The MIT-licensed [uhsear/cimscan](https://github.com/uhsear/cimscan) project demonstrates a no-ArcGIS-license approach to reading APRX CIM XML/JSON parts and normalizing their structures. Its README describes both older XML and newer JSON project parts and explicitly handles malformed/unresolved references. Treat it as a research/reference implementation, not an automatically approved dependency or a substitute for our own architecture, security review, and fixture validation. Review its license, parser boundaries, tests, format-version coverage, and secret-redaction behavior before deciding whether to reuse, adapt, or independently implement any component. Do not copy large portions without a focused code/license review.

### Current state and next gate

No supported APRX parser has yet been accepted or validated in this repository. The first implementation attempt that queried private SQLite tables has been removed. Next work must inventory the actual APRX members in both supplied real-world PPKX fixtures (without publishing their private names), identify XML/JSON serialization and compatibility variants, then implement and test the container/CIM reader. No ArcGIS Pro installation is required for these tasks.

## 2F. RustGIS native ArcGIS package support (upstream main; not in v0.11.0)

The 2026-12-18 compatibility review found that current upstream RustGIS main has moved beyond the published v0.11.0 baseline. Upstream main at `8e0353a6476ba085878a02d79cd91a6091cbac33` is 250 commits ahead of the v0.11.0 tag (`277d8b3f0a659a79931e0eb1a58276c92b3691a7`). Commit [1cc17f86](https://github.com/opengeos/RustGIS/commit/1cc17f86c0a61be33a49fd99f837f063463b3039) adds native opening of ArcGIS packages through Add Data.

The current-main implementation supports `.ppkx`, `.mpkx`, `.lpkx`, `.mpk`, and `.lpk`; it validates and safely unpacks the 7-Zip archive to a per-package folder, reuses completed extraction folders, and adds datasets from `commondata/` and the newest version folder. It reports project/map/layer documents, toolboxes, styles, and other unsupported content as left out. It does not parse/reconstruct APRX project maps/layers/layouts, resolve the complete dependency graph, or make the browser package path available. The core implementation is desktop/native only.

**Version gate:** this feature is not in the published `v0.11.0` release (published 2026-12-14). The current project target is still v0.11.0, so the unified plugin must retain its own safe ZIP/7-Zip inspection/extraction path for that baseline. Do not rely on upstream-main source as a released API. When a later RustGIS release contains this capability, re-evaluate the plugin's package-data path and reuse native Add Data/unpacking rather than maintaining a competing general-purpose extractor. The plugin's project-level APRX interpretation, standalone style/layout conversion, external dependency classification, and project reconstruction remain separate responsibilities.

The current unified PPKX workflow is a process-plugin tool; do not assume it can invoke a native command from a tool callback. Any future native handoff must be designed against the released process-plugin contract and tested, not inferred from the existence of the core command.

Sources: [native package reader](https://github.com/opengeos/RustGIS/blob/main/crates/data/src/package.rs), [native package Add Data workflow](https://github.com/opengeos/RustGIS/blob/main/crates/engine/src/cmd/packages.rs), [package tests](https://github.com/opengeos/RustGIS/blob/main/crates/engine/src/tests/esri_packages.rs), [v0.11.0 release](https://github.com/opengeos/RustGIS/releases/tag/v0.11.0).


## 2G. Unified Windows test package built (2026-12-18)

The unified ArcGIS Import Windows package was produced by PR #4 head `fef882baa0adb62f48a5a0f754da63fbb0b348b6` in [CI run 50239657442](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50239657442), artifact `arcgis-import-windows` (artifact ID `17201098438`). The Windows, Linux, and macOS helper-protocol jobs all completed successfully; each passed converter build/tests, actual helper protocol tests, preserved package importer tests, unified plugin tests, and platform packaging.

The Windows artifact was downloaded and inspected: `arcgis-import-windows.rgplugin`, 1,635,063 bytes, SHA-256 `bbdc535d7bda3b13fb5ca6ffe207977a585b851b009a8bce596c2394ce102ad3`. The package archive integrity test passed; its manifest identifies plugin `arcgis-import` version `0.1.0`, RustGIS minimum `0.11.0`, Python 3.12, and includes the Windows style/layout helper binaries plus the package and LYRX inspection modules. This is a CI test artifact, not a published release.

**Still outstanding:** the artifact has not yet been installed or exercised in RustGIS. Neither private PPKX fixture has yet been inventoried/extracted by this unified package, and no project reconstruction or output-fidelity acceptance is claimed. Keep PR #4 draft until the real-world fixture and Windows desktop gates pass.


## 2H. Unified entry-point ZIP-only regression (2026-12-18)

The user's first installed unified Windows test artifact failed PPKX inspection with a ZIP-only error. Code tracing found the preserved importer already recognized ZIP and 7-Zip, but the unified root `main.py` had a stale `zipfile.is_zipfile()` guard that rejected 7-Zip before calling the adapter. This is a wrapper/adapter integration defect, not evidence that the user's PPKX file is malformed. The root guard was removed so the adapter's existing ZIP/7-Zip parser and archive-safety preflight remain authoritative. A regression test now builds a synthetic 7-Zip package and invokes the unified `inspect-ppkx` handler, asserting a 7-Zip inventory. Fix commit: `9ad1c3b544d4749e4f874c412a1ac3766e7fb73b`; test commit: `8ef4d55fb18d7182291ba98f030bf358ae9cf650`. The plugin progress log was updated in `kraroed/rustgis-arcgis-import` commit `208e2bd365fda9bd8b2dd6398ef4a182e6705687`. Corrected-head CI and a replacement Windows artifact are still pending; prior CI run 50239657442 predates the fix. No private real-world PPKX has yet been inspected successfully.


## 2I. Corrected-source CI pending

The unified wrapper ZIP-only guard has been removed and a synthetic 7-Zip inspection regression test added. PR #4 originally had no matching CI run because its base branch is `hardening/ppkx-7z-runtime-extraction-limits`, while the workflow listened only for pull requests targeting `main`. The workflow's branch filter was updated on the base branch (commit `0801734f37402caec3ab40372e9e1149e2455759`) and PR branch. Corrected-source run [50345934273](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50345934273) was observed with Windows/Linux in progress and macOS cancelled; base workflow run [50345987826](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50345987826) was queued/in progress. Do not treat either as passed. Build a replacement Windows `.rgplugin` only from a successful corrected-source run with all required platform jobs and package artifacts verified.


## 2J. Corrected unified PPKX dispatch CI and replacement artifact (2026-12-18)

The ZIP-only wrapper preflight correction and both archive-format regression tests are now validated on exact PR #4 head `20958c90b50b148ce4273c0e5050d68d7672c944`. [CI run 50346137610](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50346137610) completed successfully. Linux, Windows, and macOS helper-protocol jobs all passed, including preserved package importer tests, unified plugin tests, and platform `.rgplugin` packaging. The Windows artifact `arcgis-import-windows` (artifact ID `17249121508`) was downloaded and inspected. It contains `arcgis-import-windows.rgplugin` (1,635,486 bytes; SHA-256 `a3072fcee041ac8fb27f2cca31834dac0917b2ca568bec685013a9837a82f260`); the inner archive listing confirms the plugin manifest, unified entry points, package importer adapter, and Windows helper binaries are present. This supersedes the defective earlier artifact described in §2G. The prior ZIP-only rejection should now be corrected in this build. **Not yet verified:** installation of this replacement in RustGIS, inspection/extraction of either private real-world PPKX fixture, and end-to-end output fidelity. Keep PR #4 draft and do not claim those gates passed.


## 2K. Standalone importer real-fixture CI (2026-12-18)

The private-fixture CI path is now confirmed working. On standalone importer commit `324d916127f37144d989678928926f9de83a5cb7`, [CI run 50317239557](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50317239557) successfully checked out the private fixture repository at fixture commit `d0abf5a3ed670ce271a30a388d83d6bf83a44576`. The `Check out private ArcGIS test fixtures` step succeeded, the missing-fixtures notice was skipped, `RUSTGIS_FIXTURE_DIR` was set, and `python -m pytest -q` reported **7 passed**. This confirms that both `Fixture A` and `Fixture B` were opened by the standalone importer's real-fixture tests and passed assertions for 7-Zip container format, positive entry count, and positive uncompressed byte count.

**Evidence boundary:** this test invokes `inspect_package()` only. It does not save or publish the detailed member inventory, verify extraction of the real packages, inspect APRX contents, resolve project dependencies, or run through the unified ArcGIS Import entry point. It is automated real-file archive-inspection evidence, not RustGIS desktop acceptance or conversion/fidelity evidence. The standalone source `main` later advanced to `a7b0438b7697006a9f08a1fea4cd05fa06ef9484` with a packaging-workflow-only commit; the tested importer code remained unchanged.


## 2L. Sanitized real-fixture inventory artifact (2026-12-18 local)

Standalone importer PR [#1](https://github.com/kraroed/rustgis-arcgis-project-importer/pull/1), branch `feature/sanitized-real-fixture-inventory`, head `dd7e48f0018ffa36588ce4184104d5ff06ee014f`, adds a sanitized aggregate inventory generator that calls the existing production `inspect_package()` parser. It emits only extension/resource-type counts, package and uncompressed sizes, compression ratio, project-definition counts, and the count of geodatabase member files. The JSON omits all member paths, source paths, connection strings, and package bytes. No archive member names or raw fixture files are included in the artifact.

The PR's exact-head CI [run 50447588391](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447588391) completed successfully. The private fixture checkout succeeded; the absence notice was skipped; plugin compilation passed; pytest reported **8 passed**; both sanitized inventory files were generated; artifact upload and manifest validation passed. Artifact `sanitized-ppkx-inventories` (ID `17292694634`, 1,108 bytes, 14-day retention) was downloaded and inspected. It contains exactly `fixture_1.inventory.json` and `fixture_2.inventory.json`.

Aggregate findings:
- Fixture 1: 113 files; 2,932,356 uncompressed bytes; 2 embedded APRX project definitions; 106 geodatabase member files.
- Fixture 2: 518 files; 51,218,368 uncompressed bytes; 2 embedded APRX project definitions; 511 geodatabase member files.
- Both containers are 7-Zip. Reports show aggregate extensions and resource categories only; they do not reveal internal member names.

**Evidence boundary:** this confirms real-fixture archive inspection and sanitized report generation, not extraction. It does not inspect APRX project databases, enumerate maps/layers/layouts inside APRX, resolve dependencies, convert resources, run the unified plugin, or establish RustGIS desktop installation/acceptance. PR #1 remains draft; do not merge or release without the user's approval.


## 2M. Real private PPKX extraction verification (2026-12-18 local)

Standalone importer branch `feature/sanitized-real-fixture-inventory`, implementation head `2bacedf815462c725e10753389dceb90e3d7ecda`, passed [CI run 50447923042](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447923042). The private fixture checkout succeeded and pytest reported **12 passed**. The two real-fixture extraction tests each:
- extracted the complete package to a fresh temporary directory;
- compared every extracted relative member path and byte size with the production inspection inventory;
- checked the extracted file count and total uncompressed byte count;
- rejected symlinks and verified resolved paths remained within the extraction root.

The extraction function was also hardened to reject a symlink destination, an existing non-directory destination, or a non-empty directory before writing. Regression tests confirmed a pre-existing sentinel file remains unchanged and a file destination is rejected.

The same CI run regenerated and uploaded sanitized inventories. Artifact `sanitized-ppkx-inventories` (ID `17293766180`, 1,108 bytes) was downloaded and inspected; it contains exactly `fixture_1.inventory.json` and `fixture_2.inventory.json`, with privacy flags confirming no member paths, source paths, connection strings, or package contents. Aggregate counts remain 113 and 518 entries respectively.

**Evidence boundary:** this establishes full-member extraction and inventory/size agreement for the two private real-world PPKX files in Ubuntu GitHub Actions. It does not verify Windows extraction behavior, APRX interpretation, map/layer/layout reconstruction, external dependency resolution, unified plugin runtime, RustGIS installation, or conversion fidelity. PR #1 remains draft; do not merge or release without user approval.


## 2F. License-free APRX CIM reader prototype — 2026-12-19

A bounded, read-only native APRX reader has been added to draft standalone importer PR #1. It does not invoke ArcGIS Pro, ArcPy, the ArcGIS Pro SDK, or any Esri runtime. It uses Python's standard library to read ZIP-contained CIM XML/JSON parts, normalize XML/JSON object keys, count CIM object types, and inspect CIMPATH references. It rejects non-ZIP APRX files, unsafe archive paths, symlink members, duplicate normalized CIM-part names, oversized parts/archives, and XML entity declarations. Reports contain aggregate counts only; member names, item names, paths, connection strings, and CIM payloads are excluded.

The MIT-licensed [uhsear/cimscan](https://github.com/uhsear/cimscan) was examined as a research lead. Its README documents APRX XML and JSON generations and a standard-library-only approach. The current importer reader is independently written; no cimscan source is copied or installed as a dependency. The [Esri CIM specification](https://github.com/Esri/cim-spec) supplies the public object-model reference.

**Real-fixture evidence:** exact tested importer head `e5be03ce97c04d467da89dc9a1e776a95badeba8` passed [CI run 50448997473](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50448997473). The run reported **18 pytest tests passed**, extracted both private PPKX fixtures, inspected all four embedded APRX files, and uploaded sanitized artifact [17293797535](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50448997473/artifacts/17293797535). The artifact was downloaded and checked: exactly two JSON inventory files, no private member paths/project names/source paths/connection strings, and aggregate CIM object counts only.

| Private fixture | APRX files recognized | CIM parts | XML parts | JSON parts | Maps | Layouts | Layer objects | Standalone tables | CIMPATH refs | Unresolved refs |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Fixture 1 | 2 | 24 | 12 | 12 | 4 | 2 | 14 | 0 | 90 | 26 |
| Fixture 2 | 2 | 95 | 48 | 47 | 2 | 0 | 75 | 14 | 321 | 84 |

All four APRX files were recognized as containing CIM parts. The XML/JSON mix is confirmed in both supplied real-world package fixtures. The unresolved-reference counts are intentionally visible; they mean the reader has not yet established the full project graph. The counts are not proof that all unresolved references are broken: some may target non-CIM package resources or require source-part-relative resolution. The next task is to classify reference targets, implement the project index/relationship model, and verify every project object is accounted for.

**Evidence boundary:** this is real-world, license-free APRX structural inspection in Ubuntu GitHub Actions. It does not yet prove complete project-object coverage, correct dependency resolution, conversion of maps/layers/layouts, RustGIS installation, Windows runtime behavior, or fidelity. The prototype is not yet part of a released plugin. Later commits harden reference handling and JSON report output; exact latest-head CI is tracked separately in the workflow register. PR #1 remains draft.


## 2G. Unified ArcGIS Import integration — 2026-12-19

The validated standalone APRX reader is now being integrated into the unified ArcGIS Import plugin in draft [PR #5](https://github.com/kraroed/rustgis-arcgis-import/pull/5), stacked on draft PR #4. The unified package inspection and extraction reports will include the same aggregate APRX structure summary. The integration loads the parser from the preserved package source snapshot and keeps the primary workflow independent of ArcGIS Pro/ArcPy/Esri licensing. Inspection uses a temporary extraction directory; the explicit extraction workflow inspects the already-extracted APRX files. Unsupported APRX files are reported as partial inspection rather than silently treated as empty or reconstructed.

PR #5 latest head `828b987f5ca9abf780a451c8939fb4cc960c2248` is under push CI [run 50451123246](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50451123246) and PR CI [run 50451111297](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50451111297). The prior cross-platform run [50450800355](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450800355) passed all platform tests, but post-build artifact inspection found that the packaging script omitted the new APRX reader module. The packaging script now requires and includes that file; do not treat the corrected package as validated until the new artifact is inspected. It vendors the latest standalone reader head `07c446ffbba7c6e06c2d11ee40ff6a287e8797c3`, which passed 22 tests and reduced unresolved CIMPATH references to four per fixture. Windows, Linux, and macOS jobs must all pass, including vendored parser tests, unified PPKX dispatch tests, and platform `.rgplugin` packaging. This is not yet a release or desktop acceptance. Keep PR #5 draft and do not merge without explicit approval.


## 2H. APRX parser input-safety hardening — 2026-12-19

The standalone APRX reader now also bounds CIM XML/JSON nesting depth and total traversed object/reference counts, caps the APRX archive size, and rejects XML DTD/entity declarations anywhere in a part rather than only near its beginning. Exact latest source head `6e3756b4bc880e41321fa1e9352eb3dcd603b663` passed [CI run 50449830472](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50449830472): **20 tests passed**, both real PPKX fixtures extracted, all four APRX files inspected, and sanitized artifact `17293698203` downloaded and verified as two valid JSON files with no private names, paths, connection strings, or raw package content. Aggregate structural counts remain unchanged. This strengthens parser safety; it does not close the unresolved-reference or project-reconstruction work.


## 2I. CIMPATH archive-target classification — 2026-12-19

The initial APRX reader used a permissive basename fallback when a full CIMPATH did not match a parsed CIM part. That could overstate resolution: CIMPATH targets can identify non-CIM project resources such as thumbnail data, and a basename match does not prove that a path identifies the intended archive member. Esri's public SDK documentation describes CIMPATH as an internal project-item URI rather than a filesystem location; its 3.0 migration guide documents map/layer/layout URI forms and the XML-to-JSON suffix change. Public examples also show thumbnail .dat resources referenced by CIMPATH.

Draft standalone importer [PR #2](https://github.com/kraroed/rustgis-arcgis-project-importer/pull/2), branch feature/cimpath-target-classification, replaces basename guessing with exact archive-root member matching. Each reference is classified into one of four aggregate groups: parsed CIM part, other package resource, missing target, or invalid path. URI percent encoding, case, and Unicode normalization are handled conservatively. Absolute/drive paths, traversal segments, empty path segments, and duplicate normalized archive member paths are rejected. The output contains counts only and does not reveal private member names or paths.

Synthetic tests cover archive-root resolution from a nested project part, non-CIM .dat resource targets, missing targets, traversal (including percent-encoded traversal), absolute and drive paths, malformed segments, case-insensitive matching, and duplicate normalized members. The PR remains draft; exact-head CI, real-fixture classification counts, and integration into unified ArcGIS Import are pending. A matched archive member is not proof of semantic project graph completeness. This remains structural inspection, not project reconstruction.


## 2J. CIMPATH resolver first real-fixture run — 2026-12-18 local

Draft standalone importer PR #2, branch feature/cimpath-target-classification, passed CI on source/test/README head `56b488fea4ef3531a3a71f6ff8048caea3a69a8a` in [run 50450014577](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450014577). The private fixture checkout succeeded, **20 tests passed**, both PPKX packages were extracted, all four APRX files were inspected, and sanitized artifact `17294610490` was uploaded and downloaded for inspection. The artifact contained exactly two JSON inventory files and no private member paths, project names, connection strings, or raw CIM content. Exact archive-root matching reduced the unresolved CIMPATH total to 4 references per package (the earlier basename-based summary had reported 26 and 84). The initial artifact generator did not yet expose the new per-category split; a later commit adds CIM-part/resource/missing/invalid totals to the sanitized report and is awaiting fresh CI. This run is evidence for the resolver and synthetic tests at `56b488f`, not for the later report-generator commit or the current PR head. No semantic project-graph validation or conversion is claimed.


## 2I. Archive-wide APRX reference resolution — 2026-12-19

The reader now indexes every APRX archive member, not only CIM XML/JSON parts, and resolves CIMPATH references against all resources. A basename fallback is accepted only when that basename is unique within the archive. This is important because references may target images or other non-CIM resources.

Exact latest standalone importer head `07c446ffbba7c6e06c2d11ee40ff6a287e8797c3` passed [CI run 50450021979](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450021979): **22 tests passed**, both real PPKX packages extracted, all four APRX files inspected, and sanitized artifact `17293688576` was downloaded and checked. It contains exactly two valid JSON files and no private member names, paths, connection strings, or raw package content.

Archive-wide matching reduced unresolved CIMPATH references from 26 to **4** in fixture 1 and from 84 to **4** in fixture 2. This is a major improvement, but the remaining four references per fixture are still unresolved and must be classified before the project graph can be considered complete. Maps/layouts/layers/tables are currently structural counts, not reconstructed RustGIS objects.


## 2K. Exact-head CIMPATH classification results — 2026-12-18 local

The current standalone importer PR #2 head `a23824630cb637b79552f0dbcec44060e7119c24` passed [CI run 50450098879](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450098879). The private fixture checkout succeeded; **28 tests passed**; both PPKX fixtures were extracted; all four APRX files were inspected; sanitized report generation, upload, and manifest validation passed. Artifact `17294331712` was downloaded and inspected. It contains exactly two JSON reports and no private member names, project names, paths, connection strings, or raw CIM payloads.

| Fixture | CIMPATH refs | Parsed CIM part targets | Other package resource targets | Missing targets | Invalid paths | Resolved |
|---|---:|---:|---:|---:|---:|---:|
| Fixture 1 | 90 | 64 | 22 | 2 | 2 | 86 |
| Fixture 2 | 321 | 237 | 80 | 0 | 4 | 317 |

This is a meaningful improvement over the prior reader's unresolved counts (26 and 84) because references to existing non-CIM package resources are no longer incorrectly treated as unresolved. The remaining 4 references in each fixture are explicitly split between missing and invalid paths. These counts still do not prove semantic graph completeness: an existing member match is only a structural target classification. Full project-object relationship modeling, data-source resolution, conversion, and RustGIS desktop acceptance remain open. PR #2 stays draft and unmerged pending explicit user approval.


## 2L. Exact CIMPATH resolver ported into unified ArcGIS Import — 2026-12-18 local

The exact archive-root CIMPATH resolver from standalone importer PR #2 head `a23824630cb637b79552f0dbcec44060e7119c24` has now been ported into the unified ArcGIS Import PR #5 branch. The unified adapter adds aggregate counts for CIM-part targets, other package-resource targets, missing targets, and invalid paths. The unified regression test now includes a CIM map/layer target plus a non-CIM binary thumbnail resource and asserts both target categories separately. The parser's focused tests were also ported, including percent encoding, case/Unicode normalization, traversal/absolute paths, malformed segments, and duplicate normalized member rejection.

Unified PR #5 current head is `eecdc0edfd6463d14c10764ebb50dacb529d0f7f`; exact-head cross-platform CI [run 50450370734](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450370734) has been triggered and is pending. This supersedes the prior basename-fallback adapter description. The standalone exact resolver has passed 28 tests and real-fixture classification (see §2K), but the unified port must pass its own tests and Windows/Linux/macOS package build. No plugin artifact, RustGIS installation, project reconstruction, or desktop acceptance is claimed yet. Keep PR #5 draft.


## 2M. Unified resolver CI rerun — 2026-12-18 local

Unified ArcGIS Import PR #5 now includes the exact archive-root resolver from standalone PR #2, the four-way reference category summary, and the binary-resource regression test. Its latest head `08a96b1bbfa5210dee9acbd02e2d9a305b9df5b0` also broadens workflow triggers to feature/stacked branches. Exact-head cross-platform run [50450405594](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450405594) is active on Windows, Linux, and macOS. Earlier runs 50449648751, 50449891868, 50450211839, and 50450370734 were cancelled/incomplete and do not count as passes. Await the exact current run and verify its Windows `.rgplugin` artifact before any installation request.


## 2N. Unified APRX adapter contract correction and native target mapping — 2026-12-19

The first exact-resolver port into unified PR #5 exposed a schema mismatch: `arcgis_import/package_import.py` aggregates `archive_member_count`, but standalone resolver PR #2's updated report omitted this aggregate. CI run [50450405594](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450405594) caught it in two unified dispatcher tests on Linux and macOS; Windows was cancelled. The unified reader now emits `archive_member_count` from the validated archive-member set, and the focused test asserts the adapter contract. Current PR #5 head `d80e27f9ab151b84fb202d2638480c7113a3ecf7` is under cross-platform CI [50450806336](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450806336). No package artifacts are available yet.

Native RustGIS target audit confirms the intended output path: build a native `.rgis` Project document with `maps`, `tables`, `layouts`, `styles`, and supporting metadata, using the existing Map/Layer/Dataset/Layout/Element schema. Use RustGIS's native file-geodatabase/data readers for extracted datasets. The `project.openText` command is a candidate safe project handoff (`package` option prevents restoring saved layer secrets); process-plugin bridge permissions and desktop behavior must be tested before choosing it as the final handoff. Do not write a second data engine or layout renderer. This architecture is within the approved project-reconstruction scope.


## 2O. Runtime package artifact audit — missing APRX reader and correction (2026-12-19)

The unified code passed all three platforms in [run 50450780629](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450780629), including unified tests and `.rgplugin` creation. Manual inspection of the Windows artifact exposed a packaging-only failure: `arcgis_import/package_import.py` dynamically loads `source/package/plugin/aprx_reader.py`, but `prototype/package_plugin.py` did not include that file in its required/package list. The produced artifact had 14 entries and omitted the reader; it would fail at runtime when inspecting an APRX. The artifact is not accepted for installation.

Fix commit `67a9c0bb24a410048582c984b2f206ba692d3319` adds `source/package/plugin/aprx_reader.py` to the packager's required files. The next acceptance gate is a fresh Windows/Linux/macOS run on the exact current head, then download and inspect the Windows `.rgplugin` to confirm the reader and its runtime adapter dependencies are present. Only after that can the package be offered for RustGIS v0.11.0 installation. Project graph reconstruction remains a separate milestone.


## 2P. Real-fixture APRX object graph and data-source inventory — 2026-12-19

Standalone importer draft PR #3 [Build APRX CIM project graph and data-source inventory](https://github.com/kraroed/rustgis-arcgis-project-importer/pull/3) builds typed CIM object nodes, CIMPATH reference edges, layer/table data-connection records, and exact relative FileGDB workspace-directory matches inside the extracted PPKX. It does not use basename guesses. Detailed local graph data includes names and paths and must never be serialized; `summarize_aprx_graph` returns aggregate-only counts and explicit privacy flags.

Exact-head run [50451491020](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451491020) passed the full Python test suite, both private fixture inspections, graph inventory generation, sanitized artifact upload, and manifest validation on head `b198c2b089a6aca9f5983d513b26afaf20de27e3`. Artifact [17295106695](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451491020) contains two sanitized reports:

| Aggregate | Fixture A | Fixture B |
|---|---:|---:|
| APRX projects | 2 | 2 |
| CIM parts | 24 | 95 |
| Maps | 4 | 2 |
| Layouts | 2 | 0 |
| Layer objects | 14 | 75 |
| Standalone tables | 0 | 14 |
| Data connections | 4 | 86 |
| CIM-part reference edges | 64 | 237 |
| Package-resource edges | 22 | 80 |
| Missing references | 2 | 0 |
| Invalid references | 2 | 4 |
| FileGDB workspaces resolved to an exact in-package directory | 4 | 84 |

Stormwater additionally has 2 non-FileGDB data connections. “Resolved” here means the workspace directory exists inside the extracted package; it does not verify a dataset name or read the FileGDB catalog. Missing/invalid CIMPATH references are reported, not guessed. The fixture reports contain no names, member paths, connection strings, dataset names, raw CIM or package contents.

Unified integration: draft ArcGIS Import PR #5 now includes `source/package/plugin/aprx_graph.py`, its tests, an adapter summary, and a packaging requirement for the graph module. Exact-head cross-platform CI and Windows `.rgplugin` content verification are pending; the previous artifact contained only the APRX reader, so do not install it as a graph-enabled build.

### Project-open handoff restriction

The latest upstream plugin documentation (source head `22176ca5f91bee746976afce35793508e55499b3`) explicitly says plugins may not replace the active project. `project.openText` exists but is marked `Effect::Replaces`, so it cannot be the process-plugin handoff. Full project import must be designed either as a separately generated native `.rgis` project for the user to open normally, or as a narrowly scoped native append/import capability in the user's existing RustGIS fork, subject to normal permissions and undo. Do not weaken the host's project-replacement restriction. See `NATIVE_CAPABILITY_AUDIT.md` §1.5.


## 2K. APRX project graph and FileGDB dependency inventory — 2026-12-19

A license-free graph analyzer has been added to standalone importer draft PR #3 and ported into unified ArcGIS Import draft PR #5. It parses the CIM parts, identifies project roots, creates typed object nodes and CIMPATH edges, traces reachability from CIMProject/CIMGISProject roots, extracts layer/table data-connection metadata, and resolves relative FileGDB workspace paths only when the exact directory is contained in the extracted package. Detailed local graph data retains names and paths only in memory; CI artifacts contain aggregate counts and generic type/status categories only.

**Standalone real-fixture validation:** exact graph source head `d94127f4faaa0ee965bf5d697b5982fb6fe5b691` passed [run 50451576640](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451576640): **35 tests passed**, private fixture checkout succeeded, both PPKX packages extracted, all four APRX files graph-analyzed, and sanitized artifact `17294802863` was downloaded and inspected. It contains exactly two JSON files and no project/item names, archive/workspace paths, connection strings, dataset names, or raw CIM payloads.

| Graph result (counts across APRX compatibility files) | Fixture 1 | Fixture 2 |
|---|---:|---:|
| Project roots | 2 | 2 |
| Maps | 4 | 2 |
| Layouts | 2 | 0 |
| Layer objects | 14 | 75 |
| Standalone tables | 0 | 14 |
| Data connections | 4 | 86 |
| FileGDB workspaces resolved inside package | 4 | 84 |
| Other/unknown workspace connections | 0 | 2 |
| Reachable CIM parts | 22 | 93 |
| Unreachable CIM parts | 2 | 2 |
| Unique part-graph edges | 54 | 209 |
| CIMPATH refs to parsed CIM parts | 64 | 237 |
| CIMPATH refs to other package resources | 22 | 80 |
| Missing CIMPATH targets | 2 | 0 |
| Invalid CIMPATH targets | 2 | 4 |

**Evidence boundary:** the graph roots and reachability are structural. The two unreachable parts in each package are not assumed unused. A resolved FileGDB workspace means the exact directory exists inside the package; it does not prove each referenced feature class/table exists or that the native RustGIS reader can open it. The 2 project compatibility variants per package are counted separately; map/layer/layout counts are not yet deduplicated between p20/p30. No RustGIS project reconstruction, dataset-level verification, data conversion, symbology/layout translation, or desktop fidelity test is claimed.

Unified integration is in draft PR #5, current head `0d4f1f696bcad04c060cad8cb3e40c53c5f9b91c`, with code parent `ba16550fcaf2045caa7709d58d9e277b5fb59c99` passing PR CI [run 50452878790](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452878790); latest commit updates status documentation only. The standalone graph module and tests are pinned in [SOURCE_PROVENANCE.md](https://github.com/kraroed/rustgis-arcgis-import/blob/feature/license-free-aprx-inspection/SOURCE_PROVENANCE.md). Keep PR #5 draft; require all-platform CI and packaged-artifact inspection before installation.


## 2Q. Unified graph integration CI and native FileGDB validation path — 2026-12-19

Unified PR #5 current head `41d4a84671edf5639c4f9e9c4980968c90292dcb` integrates the standalone graph analyzer and sanitized data-source summary, packages both APRX runtime modules, and updates source provenance. Exact-head cross-platform CI [50452014533](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452014533) is queued on Windows/Linux/macOS. Earlier run 50451891115 is for the immediately previous head and is not final evidence. The previous passing unified artifact 17294866257 contained the APRX reader but predates the graph module; do not install it as the graph-enabled build.

The next native dataset-verification step can use RustGIS `info.fileLayers` from a dedicated process-plugin command with `files` permission. It lists FileGDB catalog entries through `rustgis_data::filegdb::list`; `layer.addData` can load selected datasets. The extraction tool cannot issue host requests (the process SDK only permits commands to do so), so catalog verification must be a separate command/workflow. The exact native command route and non-replacing map/style/layout import options are recorded in `NATIVE_CAPABILITY_AUDIT.md` §1.5–§1.6. No native dataset validation or desktop project import has yet been run.


### Part-level project-root reachability evidence (2026-12-19)

Latest standalone PR #3 head `ed389ec8fbdcc995d3e135af64634483492a993b` passed in [run 50451778433](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451778433); sanitized artifact `17294508854` (SHA-256 `83f66ed699bb7ec00a817133badc53c7bf1a6853ccc0e7c7e1a6c768ca368aef`) was downloaded and leak-scanned. The reader recognizes `CIMGISProject` as the project root type used in both real fixtures. Fixture A: 2 roots, 24 parsed CIM parts, 22 reachable, 2 unreferenced, 54 directed CIM-part edges. Stormwater: 2 roots, 95 parsed CIM parts, 93 reachable, 2 unreferenced, 209 directed CIM-part edges. All four APRX projects were graph-analyzed. The 2 unreferenced parts per package are reported, not presumed erroneous; they may be optional/metadata items. This reachability graph follows explicit CIMPATH references only; it does not yet resolve every in-object CIM identity or prove semantic completeness.


## 2R. Native FileGDB catalog verification command implementation — 2026-12-19

Unified ArcGIS Import PR #5 adds a `verify-extracted-data` command with a folder picker, surfaced in the Projects & Data ribbon group. It reads local APRX graph data-source records and calls RustGIS `info.fileLayers` for each unique in-package FileGDB workspace. The command does not add data or replace the current project. The result is aggregate-only: FileGDB workspace/catalog counts and dataset found/not-found/unverified counts. Feature-dataset references are only marked found when the catalog result includes the exact qualified parent/dataset path; a bare dataset name is unverified because the current native `info.fileLayers` result does not expose parent feature-dataset paths. The command also reports unsupported APRX files, missing dataset names, unresolved workspaces, non-FileGDB connections, catalog failures, and truncation.

Latest unified PR #5 head `9037e35747df1b3b46d99eeaf0469d4fdd060475`; exact-head cross-platform CI [50452468983](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452468983) is in progress. Automated tests mock the host command response and redaction; no live RustGIS desktop validation or real catalog read has occurred. Passing CI and a verified `.rgplugin` are still required before install; live desktop verification is a separate acceptance gate.


## 2L. Native RustGIS FileGDB dataset-catalog verification — 2026-12-19

Unified ArcGIS Import draft PR #5 now adds a Projects & Data command, **Verify Extracted Project Data**. After the user extracts a PPKX package, the command re-analyzes embedded APRX data connections and asks RustGIS to list each in-package FileGDB's datasets through the existing `info.fileLayers` command. This avoids implementing a second FileGDB reader in the plugin and makes it possible to distinguish a workspace folder that exists from a referenced feature class/table that actually appears in RustGIS's catalog. The command reports aggregate verified/missing/unverified counts; it does not add layers or convert data.

Native API audit: `info.fileLayers` is present in the published RustGIS `v0.11.0` command surface (`crates/engine/command-surface.txt`, release commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`). Its implementation in `crates/engine/src/cmd/layer.rs` lists FileGDB entries through `rustgis_data::filegdb::list` first, with GDAL fallback when available; `crates/data/src/filegdb.rs` documents the native catalog reader. This is a supported v0.11.0 API, not a dependency on unpublished upstream main or Esri software.

The command and its mocked host-response regression tests are in unified draft PR #5, code head `ba16550fcaf2045caa7709d58d9e277b5fb59c99`, which passed Windows/Linux/macOS in [run 50452878790](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452878790). Current PR head `0d4f1f696bcad04c060cad8cb3e40c53c5f9b91c` adds documentation-only updates. The Windows `.rgplugin` artifact 17295516504 was downloaded and inspected: it contains the reader, graph analyzer, and verification command. SHA-256 `15611e05b58db0fc1205316e12adfdbbec70924f8a52c7245fd03647319a847f`. This verifies command wiring and mocked response handling only; actual RustGIS desktop invocation against the extracted real FileGDBs remains a separate acceptance test.


## 2Q. Native FileGDB catalog verification — implementation pending CI — 2026-12-19

Unified ArcGIS Import draft PR #5 adds the `Verify Extracted Project Data` command for a user-selected extracted PPKX folder. It builds the local APRX graph, groups exact in-package FileGDB workspaces, and calls RustGIS `info.fileLayers` from a process-plugin command to read each workspace's native catalog. It compares dataset identifiers without fuzzy/basename matching. For a connection naming a feature dataset, only the exact qualified `feature-dataset/dataset` catalog name is accepted; a matching bare dataset name is counted as unverified because `info.fileLayers` does not expose parent feature-dataset paths separately. Missing names, unresolved workspaces, non-FileGDB connections, truncated catalogs, and catalog failures remain distinct in aggregate reports. No names, paths, connection strings or raw CIM are emitted.

Synthetic tests cover exact match, absent dataset, feature-dataset false-positive prevention, and exact qualified feature-dataset match. Current unified PR #5 head `42a6c5d999b1d5707a2e708931e77c39391ef920` includes paged verification and is under all-platform CI [run 50453347326](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453347326). This is source-level implementation only until exact-head CI passes and the command is exercised in RustGIS desktop. It verifies FileGDB catalog names only; it does not read the actual feature records or add layers to maps.


## 2P. APRX object graph and data-source inventory — 2026-12-19

Standalone importer draft PR #3 code head d94127f4faaa0ee965bf5d697b5982fb6fe5b691 passed 35 tests and sanitized real-fixture inventory in runs 50451573613 and 50451576640. Artifact 17294746972 contains two aggregate JSON reports and no project/item names, member paths, workspace paths, connection strings, dataset names, or raw CIM.

| Aggregate | Fixture 1 | Fixture 2 |
|---|---:|---:|
| Recognized project roots | 2 | 2 |
| Map objects | 4 | 2 |
| Layout objects | 2 | 0 |
| Layer objects | 14 | 75 |
| Standalone tables | 0 | 14 |
| Reachable CIM parts | 22 | 93 |
| Unreachable CIM parts | 2 | 2 |
| Unique part graph edges | 54 | 209 |
| Data connections | 4 | 86 |
| FileGDB workspaces resolved inside package | 4 | 84 |
| Other connection types | 0 | 2 |

CIMPATH references: fixture 1 — 64 parsed CIM parts, 22 other package resources, 2 missing, 2 invalid; fixture 2 — 237 parsed CIM parts, 80 other package resources, 0 missing, 4 invalid. Reachability is structural traversal from recognized CIMProject/CIMGISProject roots through CIMPATH part references; the two unreachable parts are not assumed unused. A resolved FileGDB workspace only confirms that the exact directory exists inside the package; it does not prove each named feature class/table exists.

Unified ArcGIS Import PR #5 ports the graph analyzer and adds a read-only verify-extracted-data command that queries the published RustGIS v0.11.0 info.fileLayers native catalog API. It compares dataset names without basename guessing. Because info.fileLayers does not expose parent feature-dataset paths, a bare-name match for a source with a feature-dataset context is reported as unverified unless the catalog returns a qualified name. The command does not load feature records or convert layers. Exact-head CI is in progress on unified PR #5 head 9037e35747df1b3b46d99eeaf0469d4fdd060475, run 50452468983. The .rgplugin is not accepted for this newer graph/verification code until that run passes and the packaged reader, graph module, and command manifest are verified.

The next native reconstruction route is append-only: use layer.addData/map.save to stage native FileGDB-backed layers, then map.import/style.import/layout.import to append converted objects. This avoids the plugin-prohibited project-replacement path. No actual native catalog match, desktop import, or conversion fidelity has yet been demonstrated.


### Unified APRX summary privacy assertion correction — 2026-12-19

The first unified verification-command CI attempt on head `9037e35747df1b3b46d99eeaf0469d4fdd060475` failed one macOS test because the test asserted that the whole local package inventory report omitted package member paths. That local inventory intentionally includes its resource paths; the APRX graph summary is the sanitized component. The assertion now targets only `aprx_inspection` and its privacy flags. Corrected PR #5 head `bedfc95a02f1a6240076195cf72bc0f6cec1fd60` is under Windows/Linux/macOS CI [run 50452638261](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452638261). No successful unified exact-head CI or live desktop verification is claimed yet.


The first unified CI attempt for the new verification command exposed a test-scope error, not a reader/API failure: the test searched the entire local package inventory for `data.gdb`, although that inventory intentionally includes member paths. The test now checks only the APRX graph subsummary for redaction. Documentation now distinguishes the aggregate graph/CI summary from the local user-facing package inventory, which retains paths for inspection.


## 2R. Per-map native RustGIS reconstruction route — design established — 2026-12-19

The target format can be bootstrapped from upstream's valid minimal project fixture `opengeos/RustGIS/schema/fixtures/empty.rgis` (reviewed at source head `22176ca5f91bee746976afce35793508e55499b3`). A converter can generate one empty native `.rgis` project per CIMMap, then call `map.import` to append that map to the user's existing project. `map.import` selects the last imported map as active. The converter can then call `layer.addData` with `path` set to the exact extracted `.gdb` directory and `layer` set to the exact dataset name for that map. The package branch instead expects the original `.ppkx` and RustGIS's own Packages folder. The native package reader can reuse the extracted folder and add several datasets in one request/undo step. The workflow repeats map by map, preserving the active project and using RustGIS's native data readers.

This is the next implementation target after the catalog-verification command passes. The graph must first map each CIMMap's layer references to the correct ordered CIM layer/table objects and their data connections. Exact paths for feature datasets and standalone tables need explicit tests. Camera, map CRS, layer visibility/order/name, symbology, labeling, layouts, and unsupported content require separate mapping and loss reporting. No native `.rgis` skeleton has yet been generated from an ArcGIS fixture, and no `map.import`/`layer.addData` desktop command has yet been run by ArcGIS Import.


## 2S. Bounded native FileGDB dataset verification command — 2026-12-19

Unified ArcGIS Import PR #5 implements `verify-extracted-data`, a process-plugin command with a folder picker in the Projects & Data ribbon group. It uses the existing RustGIS `info.fileLayers` command through `host.run`, not a duplicate FileGDB reader. It checks catalog names for referenced datasets, keeps all names and paths out of its report, and never adds layers or replaces the current project. Feature-dataset references are found only when the native catalog exposes the exact qualified path; a bare-name match is unverified because the current catalog listing omits feature-dataset parent paths. It also reports non-FileGDB connections, unsupported APRX files, unresolved workspaces, catalog failures, catalog truncation and missing names.

The command checks at most 64 distinct FileGDB workspaces per run to remain within the desktop's 120-second command limit; remaining workspaces are reported skipped and unverified. Tests cover this cap. Latest unified PR #5 head `ba16550fcaf2045caa7709d58d9e277b5fb59c99`; exact-head CI [50452872861](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452872861) is in progress on Windows/Linux/macOS. No live RustGIS catalog call, desktop import, or data conversion has yet been validated.


## 2Q. Unified graph and native catalog verification package — 2026-12-19

Unified ArcGIS Import PR #5 exact head ba16550fcaf2045caa7709d58d9e277b5fb59c99 passed Windows/Linux/macOS CI run 50452878790. Windows artifact 17295516504 was downloaded and inspected. The inner .rgplugin SHA-256 is 15611e05b58db0fc1205316e12adfdbbec70924f8a52c7245fd03647319a847f (1,653,245 bytes); it contains the license-free APRX reader, graph analyzer, package adapter, and verify-extracted-data command. All 12 packaged Python files compile. Manifest targets RustGIS 0.11.0 and requests only files permission.

The command queries info.fileLayers to compare APRX dataset references with RustGIS's native FileGDB catalog. It does not edit the project. Its host interaction is covered by mocks in CI; actual catalog matches on the installed desktop remain pending. This package closes the unified cross-platform build/artifact gate, not the conversion gate. The next step is append-only map/layout reconstruction using map.import, style.import, and layout.import. No project replacement or Esri runtime is permitted.


### 2R correction — native FileGDB handoff and batch verification — 2026-12-19

RustGIS's package `layer.addData` path expects the original `.ppkx` file; `package::unpack_within` uses the application Packages folder and its own marker to reuse a prior unpack. It does not accept the plugin's arbitrary extraction folder as a pre-unpacked package. For data already extracted by ArcGIS Import, the native direct FileGDB path is `layer.addData({"path": <exact .gdb folder>, "layer": <exact dataset name>})`: RustGIS recognizes the geodatabase folder and calls `filegdb::read_dir(path, layer)`. The current native FileGDB selector matches dataset names only, not `feature-dataset/dataset` paths. Duplicate names across feature datasets cannot be disambiguated safely by the current API and must be skipped/reported rather than guessed.

The unified `verify-extracted-data` command now supports 64-workspace batches using `workspace_offset`; `workspace_catalog_next_offset` tells the caller where the next batch begins. Each report describes only its current batch, and all batches must be combined for whole-package verification. Exact unified PR #5 head `e483df3ccc7c365ea4ec3999a67153bd8fef0065` is in CI [run 50453176801](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453176801). The previous head `ba16550fcaf2045caa7709d58d9e277b5fb59c99` passed all-platform CI and its artifact was verified, but it predates paging support; do not treat that artifact as the final batch-enabled build.


### Unified graph-enabled plugin artifact acceptance — 2026-12-19

Unified ArcGIS Import code head `ba16550fcaf2045caa7709d58d9e277b5fb59c99` passed all three platform jobs in [run 50452878790](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452878790). Windows artifact `17295516504` was downloaded and verified: inner `.rgplugin` SHA-256 `15611e05b58db0fc1205316e12adfdbbec70924f8a52c7245fd03647319a847f`, 17 entries, both APRX runtime modules present, adapter and Windows converter binaries present, `verify-extracted-data` command and folder picker declared, `files`-only permission, and all 12 packaged Python files compile. No ArcPy/Esri dependency. This makes the package ready for a manual RustGIS v0.11.0 install test; it is not evidence of a desktop runtime test, live FileGDB catalog read, project reconstruction, or data conversion. Keep PR #5 draft and do not merge/release without explicit approval.


## 2S. Paged native FileGDB catalog verification — 2026-12-19

The unified Verify Extracted Project Data command now accepts an optional workspace_offset and checks up to 64 distinct FileGDB workspaces per invocation. Its aggregate report includes the offset, batch limit, workspace catalog reads, workspaces not checked in the current invocation, remaining count and next offset. Users can supply the returned next offset to check subsequent batches. Reports are independent and are not persisted or automatically combined; a dataset reference outside the selected batch remains unverified in that invocation. Invalid negative, fractional, boolean and nonnumeric offsets are rejected. Synthetic tests cover the first batch, a subsequent batch, and invalid values.

Unified PR #5 current documentation head `a7012f95d0f7efbcdde378cb280ed35bef89e5a5`; validated code head `42a6c5d999b1d5707a2e708931e77c39391ef920` passed Windows/Linux/macOS in [run 50453347326](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453347326). Windows artifact `17295712420` was downloaded and verified to contain both APRX modules and the batch-offset verification command; SHA-256 `cd8b013ef75c779078fa5047d208a87219d5652ee8626f73f37200d356c80a8e`. Prior head ba16550fcaf2045caa7709d58d9e277b5fb59c99 passed all three platform jobs and its Windows artifact was inspected, but that artifact does not include batch-offset support. No current batch-enabled artifact is accepted until exact-head CI passes and its Windows package is inspected. No live RustGIS catalog read, data loading, project reconstruction or conversion fidelity is claimed.


### Latest standalone graph inventory artifact — 2026-12-19

Standalone code head `d94127f4faaa0ee965bf5d697b5982fb6fe5b691` passed 35 tests and real-fixture analysis in [run 50451576640](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451576640). Latest PR artifact `17294802863`, SHA-256 `d2766cdf25877cf321361a87fb3736087a84a72c21acee7e91fbe5c904062faa`, was downloaded. It contains exactly two JSON inventory reports and passes a leak scan for project names, fixture names, connection strings, workspace/member paths, dataset names, and raw CIM. This is the latest artifact reference for the aggregate counts and reachability data in §2P.


## 2S. APRX map-to-layer reference inventory — standalone graph prototype passed — 2026-12-19

Standalone importer PR #3 head `2d7b772332326836f90c68cbf8265fef0d884207` adds ordered top-level CIMMap layer-reference records. Each local record identifies its map object, layer order, resolved layer object, reference status, and the associated data-source indexes. The aggregate sanitizer exposes counts/statuses only. Exact-head standalone CI [50453795254](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50453795254) passed and produced sanitized artifact `17296370022` (SHA-256 `dda2a6df95fa36489eeaf85d96b3b36e55076ccf3ef950a50a414d6fe51f5c32`); the artifact was downloaded and inspected for name/path leakage.

- Fixture 1: 12 map-layer references; all 12 resolved; 4 maps; 14 layer objects; 4 FileGDB connections.
- Fixture 2: 26 map-layer references; all 26 resolved; 2 maps; 75 layer objects; 14 standalone tables; 86 data connections (84 FileGDB and 2 other/unknown).

This is a first top-level map-to-layer association, not complete layer hierarchy. The current inventory reads the CIMMap `layers`/`layerDefinitions` array; it does not yet recursively expand nested CIMGroupLayer children or map standalone-table relationships. The 14 standalone table objects in fixture 2 remain inventoried but are not yet assigned to their owning map. The map-reference helper is in standalone PR #3 and has not yet been ported to unified PR #5. It provides the next conversion foundation: map skeletons can be created in order and populated with resolved supported datasets, while unsupported/unresolved references remain explicit.


## 2T. APRX map-to-layer relationship inventory and native reconstruction route — 2026-12-19

The standalone graph analyzer now records ordered `map_layer_references`: each record identifies its source map object, layer order, referenced layer object, resolution status, and associated data-source indexes. This closes an important gap between merely counting map and layer objects and knowing which layer objects belong to which map. Latest standalone PR #3 head `2d7b772332326836f90c68cbf8265fef0d884207` passed its exact-head run [50453795254](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50453795254), with 36 tests passing. Sanitized inventory artifact `17296370022` was downloaded and inspected; it contains two aggregate JSON reports.

| Aggregate map-layer relationship | Fixture 1 | Fixture 2 |
|---|---:|---:|
| Map-layer references | 12 | 26 |
| Resolved map-layer references | 12 | 26 |
| Unresolved map-layer references | 0 | 0 |
| Reachable map objects | 4 | 2 |
| Reachable layer objects | 14 | 75 |

These are CIM graph relationships, not successful data loading. Fixture 1's 4 data connections and fixture 2's 86 data connections remain separately counted; the 14 standalone tables in fixture 2 are not map-layer references.

Native construction primitives were re-audited against published RustGIS v0.11.0 commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`: `map.new` appends a map; `layer.addData` reads an exact dataset from an extracted `.gdb` path through the native FileGDB reader; `layer.move` controls drawing order; `map.zoomToExtent` sets a validated lon/lat extent; `map.save`/`map.import` save and append native `.rgismap`; `layout.new`, `layout.addElement`, `layout.save`, and `layout.import` create and append native layouts. No project-replacement API is needed.

Next implementation should join each ordered map-layer reference to its source data connection, verify that the exact workspace/dataset selection is unambiguous, and append supported maps/layers. Preserve unsupported/ambiguous references as explicit losses. Coordinate system and camera conversion, renderer/label mapping, standalone tables, and layout element reconstruction must be separate acceptance gates. No RustGIS desktop reconstruction or conversion fidelity is claimed.


### 2Q refinement — batch-local counts and duplicate-name ambiguity — 2026-12-19

Unified PR #5 code head `e5eb62cc114fd285bc2288405438a8728e1a273e` passed all platform jobs in [run 50453948232](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453948232). Dataset found/not-found/unverified/ambiguous counts now apply only to the selected 64-workspace batch; package-wide reference totals and outside-batch references are separate. Duplicate catalog names are explicitly ambiguous because the native FileGDB reader selects by name only. Feature-dataset references with no qualified catalog path remain unverified. Windows artifact `17295628539` was inspected; inner `.rgplugin` SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`. Current PR head `f6aeab20f648edd235d02afef27100e3691159fe` is documentation-only after the tested code head; exact-head CI rerun pending. No desktop execution or conversion has occurred.


### Latest ambiguity-aware verifier artifact — 2026-12-19

The verifier distinguishes package-wide dataset reference totals from references assessed in the selected 64-workspace batch. It reports duplicate dataset names as ambiguous/unverified and counts a feature-dataset reference as found only when one exact qualified `FeatureDataset/Dataset` entry is returned. Exact code head `e5eb62cc114fd285bc2288405438a8728e1a273e` passed [CI 50453948232](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453948232), with 13 helper tests and 24 unified tests on each platform. Windows artifact `17295628539` was inspected: inner `.rgplugin` SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`, 17 entries, both APRX modules, package adapter, batch verifier, manifest and 12/12 Python compilation. Latest documentation-only branch head is `4f3eefbbfeae8291a3d5388ddbc3be4f6ee8a5ee`; exact-head PR CI 50454291853 is pending. The artifact is a test build only; no desktop install, live catalog query, project reconstruction or fidelity validation is claimed.


## 2U. Ordered APRX map-layer and standalone-table graph port to unified plugin — 2026-12-19

The standalone APRX graph implementation now resolves ordered map-to-layer relationships, including nested group and subtype group children, inline layer objects, and map-owned standalone-table references. Each map-layer record carries a stable order path (including nesting), parent-layer object location, reference status, and the exact indexes of its associated data-source records. Each map-table record carries its map/order association, reference status, and source indexes. These are local internal conversion records; the aggregate sanitizer exposes counts/statuses only.

The feature was ported from standalone PR #3 head `107b0348cb6551d024c2d2c5ebed7104a3486227` to unified PR #5 in code commit `a0756e8b11d5529c6d43a87393d91124458727ba` and test commit `b5e134fc3bc151b83a5cd180c9b7ff7828c95df4`. Exact-head CI run `50454347341` was queued/in progress at this update. The port's synthetic tests cover inline and unresolved references, nested group/subtype layers, ordering/parent paths, and map standalone tables. It is not yet a data-loading implementation. The next stage must join source indexes to exact FileGDB workspace/dataset references, reject ambiguous duplicate names, and then use RustGIS's native reader to populate new maps. No desktop conversion or fidelity is claimed.


### Nested map-layer graph coverage — 2026-12-19 (supersedes earlier reference counts)

Standalone importer PR #3 now includes nested group/subtype layer relationships and ordered layer paths. Exact head `fb1dbf2cda618a0748cbb2bad09ae5037414166c` passed [PR run 50454373679](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454373679): 37 tests passed. Sanitized artifact `17296226378` was downloaded and inspected (SHA-256 `77756ad2604f6012c16adfc92718345988e2e1fc09ebefeb08d94ddf5e9cd6d1`); it contains only the two aggregate JSON reports and privacy flags confirm no project/item names, member/workspace paths, connection strings, dataset names or raw CIM.

Updated map-layer reference totals include nested group members and therefore supersede the earlier direct-only counts: fixture 1 has 12 resolved map-layer references; fixture 2 has 72 resolved map-layer references (including nested group/subtype members). Both have zero unresolved map-layer references. Fixture 2 still has 14 standalone table objects, but no map-table references were observed in the sanitized summary. This is graph resolution only; data loading and conversion remain unverified.


### Standalone-table reference resolution corrected — 2026-12-19

A cross-platform regression exposed a case-sensitive property-path mismatch in `CIMMap.standaloneTables`. The analyzer now selects the exact property spelling present in the CIM object and uses that same spelling when looking up its indexed CIMPATH edge. This corrected the earlier aggregate result: fixture 2 does contain **14 map standalone-table references, all 14 resolved** to their corresponding `CIMStandaloneTable` objects; fixture 1 has none. Fixture 2 also has 72/72 resolved map-layer references, including 46 nested group/subtype references; fixture 1 has 12/12 direct references. The prior statement that no map-table references were observed is superseded.

Standalone importer PR #3 exact head `e62338a6cd7eb084f8f94b773737ec7babf2a8fd` passed 37 tests in [run 50454650630](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454650630). Sanitized artifact `17295928050` was downloaded and inspected (SHA-256 `961672ffeee5ecb530ca656164d4dd8687d27047cfe983fa57d6c40a153d3cfc`); it contains only the two aggregate JSON reports and privacy flags are all false for names/paths/connections/raw CIM. The unified plugin has the same property-path correction on its current PR #5 head; exact-head cross-platform CI is pending. This remains relationship analysis, not successful table loading or project conversion.


### 2V. Standalone-table pointer correction and unified CI rerun — 2026-12-19

The first unified port test run caught a synthetic graph bug: the table list was found, but its reference edge could not be resolved because the object-pointer path used a fixed property spelling rather than the actual parsed key. The resolver now reads `standaloneTables` when present, falls back to the lowercase normalized key, and builds the pointer from the exact selected key. Standalone importer test run `50454565627` passed (7 tests). Unified PR #5 head `a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27` is under fresh cross-platform CI run `50454637261`; results are pending. The previous failed run `50454347341` is explicitly not acceptance evidence.

## 2V. Nested map-layer tree and map-owned standalone tables — 2026-12-19

Standalone importer PR #3 exact head e62338a6cd7eb084f8f94b773737ec7babf2a8fd passed CI run 50454656435: 37 tests passed, both private PPKX fixtures extracted, all four embedded APRX variants analyzed, and sanitized artifact 17296625445 downloaded and verified (SHA-256 31766f8de9b889f28f03d6a3362c05c4ab35fdbe8f2d86fec6e6ce2544403808). It contains two aggregate JSON files only; no project/item names, paths, connection strings, dataset names, or raw CIM.

The current graph recursively resolves direct and nested CIMGroupLayer/CIMSubtypeGroupLayer children, preserves parent/order paths, links exact data-source indexes, and resolves map-owned standalone-table references. Fixture 1: 12 layer references (12 top-level, 0 nested), all resolved; 0 map-owned standalone-table references. Fixture 2: 72 layer references (26 top-level, 46 nested), all resolved; 14 map-owned standalone-table references, all resolved. All these map references are project-root reachable. This supersedes the earlier direct-only counts and the earlier note that no map-table references were observed.

The graph remains structural; it does not read feature rows or reconstruct RustGIS maps/layouts. Unified PR #5 is porting this graph; its exact-head cross-platform CI run 50454637261 is in progress on head a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27. No unified artifact or desktop acceptance is claimed yet.


## 2T. Nested CIM map-layer trees and standalone-table relationships — standalone prototype passed — 2026-12-19

The standalone graph analyzer now recursively resolves nested CIMGroupLayer and subtype-group layer references, preserves sibling order/depth, and maps CIMMap standalone-table references to their CIMStandaloneTable objects and data-source indexes. Exact standalone code head `e62338a6cd7eb084f8f94b773737ec7babf2a8fd` passed all platform-independent tests and private-fixture analysis in [run 50454656435](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454656435). Sanitized artifact `17296625445` (SHA-256 `31766f8de9b889f28f03d6a3362c05c4ab35fdbe8f2d86fec6e6ce2544403808`) was downloaded and inspected; no project/layer names or paths were present.

- Fixture 1: 12 total map-layer references, all 12 top-level and resolved; no standalone tables.
- Fixture 2: 72 total map-layer references, all resolved (26 top-level plus 46 nested group/subtype references); 14 standalone-table references, all 14 resolved to table objects and their data-source indexes.

The earlier fixture 2 count of 26 represented top-level map layers only; it is superseded by 72 total references after nested group-layer expansion. This is still a CIM reference/object graph, not a rendered RustGIS project. It does not convert the group layer hierarchy, symbology, labeling, map extent, standalone table view configuration, or layout frames. The graph module and tests are being ported into unified PR #5; the latest unified standalone-table test exposed a CIM property-path casing issue and is being corrected before exact-head CI passes.


### Nested APRX map-layer and standalone-table relationship graph — 2026-12-19

Standalone importer draft PR #3 now resolves ordered top-level and nested CIMGroupLayer/CIMSubtypeGroupLayer references, parent/depth/order paths, per-layer data-source indexes, and map-owned standalone-table references. Exact PR head e62338a6cd7eb084f8f94b773737ec7babf2a8fd passed 37 tests in run 50454656435. Sanitized artifact 17296625445 was downloaded and inspected; it contains only two aggregate JSON inventories and no project/item names, member/workspace paths, connection strings, dataset names, or raw CIM.

Real-fixture results: fixture 1 has 12 top-level map-layer references, all resolved and reachable, with no standalone tables. Fixture 2 has 26 top-level plus 46 nested map-layer references (72 total), all resolved and reachable, plus 14 standalone-table references, all resolved and reachable. Fixture 2 has 75 layer objects; three are not represented in the resolved map-layer reference tree and are not assumed unused. This proves structural membership only; it does not verify feature data loading, geometry/fields, rendering, or project fidelity. The unified plugin port and aggregate report integration remain separate acceptance gates.

## 2W. Native RustGIS group-preserving import primitives — 2026-12-19

The published v0.11.0 API is sufficient to preserve nested APRX map layer trees without creating a second group model: map.new creates and activates an appended map; layer.addData loads an exact FileGDB dataset; group.add creates parent groups; layer.group places feature layers into groups with before ordering; group.setParent nests groups; group.set/group.scaleRange restore visibility, transparency and scale ranges; group.move/layer.move restore order. info.project returns project-level tables and active-map layer/group metadata; includeFields=false keeps it small and supports standalone-table deduplication.

This refines the implementation sequence: create a new map; build groups parent-first; add only verified feature classes; place layers/groups into the correct parent in CIM order; apply supported visibility/transparency/scale properties; import project/map standalone tables once using info.project deduplication. No project replacement, project.open, or project.openText. This is native API reuse, not yet implemented or desktop-tested.


### Unified plugin CIM relationship fix — exact-head cross-platform build verified (2026-12-19)

The unified ArcGIS Import plugin now uses the exact CIM `standaloneTables` property spelling when constructing its graph reference path, matching the standalone source fix. This resolves the earlier false-unresolved table reference case. Unified PR #5 head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed Windows/Linux/macOS in [run 50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672); each platform ran 13 helper tests and 24 unified tests. Windows artifact `17296630917` was downloaded and inspected: outer ZIP SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`. It contains 17 entries, both APRX modules, the graph adapter, batch/ambiguity-aware verifier, and the `verify-extracted-data` command with `files`-only permission; all 12 Python files compile. The build is ready for manual RustGIS v0.11.0 installation testing. No desktop installation, live catalog call, map/table loading, project reconstruction, or conversion fidelity is claimed.


## 2Q. Ordered APRX object relationships and native reconstruction handoff — 2026-12-19

The graph resolver now inventories ordered map-layer references, nested group/subtype members, parent relationships, map-owned standalone tables, and associated source indexes. The standalone importer PR #3 provides the independent implementation; the unified plugin port is in draft PR #5. A CIM property-path case mismatch in `CIMMap.standaloneTables` was corrected by retaining the exact property spelling found in the source object. Corrected private-fixture aggregate results:

| Relationship check | Fixture 1 | Fixture 2 |
|---|---:|---:|
| Map-layer references resolved | 12/12 | 72/72 |
| Map-owned standalone-table references resolved | 0/0 | 14/14 |

The 72 fixture-2 map-layer references include nested group/subtype members. These are graph relationship results only; they do not demonstrate feature/table reads, conversion, or visual fidelity. Two CIM parts in each fixture remain unreachable from recognized project roots and are not assumed unused.

Unified PR #5 exact head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed Windows/Linux/macOS CI [50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672), 13 helper protocol tests and 24 plugin tests per platform. The Windows test package artifact `17296630917` was downloaded and inspected; outer ZIP SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`. Both APRX modules and the verification command are present; all 12 Python files compile.

Native reconstruction can use an isolated staging map with RustGIS's existing `map.new` → `layer.addData` → `map.save` → `map.remove` sequence, then `map.import` to append the generated map. Native style/layout append commands are `style.import` and `layout.import`. This approach preserves the user's existing map/project and avoids a plugin-forbidden project replacement. It remains to be implemented and tested in the desktop app.

## 2X. Unified nested map/layer/table graph port validated — 2026-12-19

Unified PR #5 code head ef5d179f9521dcab5500ecb3f079deba8d74024e passed Windows, Linux, and macOS in run 50454866672. Windows artifact 17296630917 was downloaded and inspected: inner .rgplugin SHA-256 a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1. The package includes the license-free APRX reader, nested graph analyzer, package adapter, 64-workspace batch verifier with ambiguous-name handling, and manifest. All 12 Python files compile. The package adapter exposes the nested layer and map-table relationship counts/statuses in user-facing Inspect/Extract summaries.

Standalone real-fixture graph evidence remains: fixture 1 — 12 resolved layer refs (12 top-level, 0 nested), 0 map tables; fixture 2 — 72 resolved layer refs (26 top-level, 46 nested), 14 resolved map-owned table refs. This is structural relationship coverage, not native data loading or reconstruction.

Next step is a plan builder that joins graph references to exact package FileGDB sources and marks unsupported/ambiguous references. Native append-only construction uses map.new/map.activate, layer.addData, group.add/layer.group/group.setParent, group.move/layer.move, and info.project table deduplication. Keep PR #5 draft and unmerged. No desktop acceptance.


### Unified aggregate APRX relationship report — 2026-12-19

Unified ArcGIS Import PR #5 now exposes aggregate map/layer/table relationship results in the Inspect/Extract report. The adapter publishes top-level/nested map-layer counts, map-owned standalone-table counts, reachability, and resolved/unresolved status counts. The raw graph, object names, dataset names, member/workspace paths, connection strings and raw CIM remain internal. It marks inspection partial when map-layer or table references are unresolved.

Code head 4254d297cfe9a11ad614e7e5129122da17edf733 passed Windows/Linux/macOS in run 50455195467; each platform passed 13 helper-protocol tests and 25 unified plugin tests. Windows artifact 17296348265 was downloaded and inspected: outer ZIP SHA-256 471d1a813fab2c9210f5f93580a10864d60baa8b9d6e30fbfafd1b4d277ef67a; inner .rgplugin SHA-256 b47941817bb73bca3da6b3c3ef31f39e01916e6263fdedc8d04228e3254809aa. It contains both APRX modules, the aggregate adapter, batch/ambiguity-aware verifier, and Windows converter binaries; all packaged Python files compile. This is an installable test artifact, not a release.

The next milestone is native map/layer/table reconstruction using RustGIS v0.11.0 append-only APIs. No RustGIS desktop installation, live native catalog read, feature loading, project reconstruction, or conversion fidelity has yet been validated. Keep PRs draft; do not merge or release without explicit approval.

## 2Y. Conservative APRX import plan and FileGDB name-selection rule — 2026-12-19

Standalone importer PR #3 exact head 72213ccf273ccfc1e20cad4e6bc4b5aeb851db8f passed run 50455758875: **41 tests passed**, all four embedded APRX files graph-analyzed and import-planned, and sanitized artifact 17296521913 verified (SHA-256 c60b32ee90a2292f9b2ec1b3d6e18ab4f2d5a77024427e420579ac05ead692d5). Fixture 1 plan: 4 maps, 4 eligible feature layers, 8 layer objects without supported data sources, no standalone tables. Fixture 2 plan: 2 maps, 72 layer-tree nodes (12 groups), 2 immediately eligible feature layers, 52 feature-dataset sources requiring catalog uniqueness verification, 2 layer objects without sources, 4 unsupported layer types, and 14 eligible standalone tables. The plan builder is pure; it does not call RustGIS or load data. Its sanitized summary exposes counts only.

Native source inspection corrects the earlier overly conservative feature-dataset rule. In v0.11.0 crates/data/src/filegdb.rs, filegdb::layers lists every catalog dataset name, and filegdb::read with a layer filter iterates all catalog tables and keeps every entry whose bare name equals the requested name (case-insensitively). Therefore:
- A single bare-name match in a complete catalog is safe for the native selector even if the APRX source records a feature-dataset parent.
- More than one bare-name match is ambiguous because the native selector would load every match; skip it.
- If the catalog reports leftOut/truncation, uniqueness cannot be proved; leave it unverified.
- A qualified path alone is not a native match because the selector compares bare names.

Unified PR #5 verifier has been updated to apply this rule and report dataset_feature_dataset_unique_name_match_count. Its exact current head 4b8fabccf5ed7a080e028914a03d3571343b64cb is under cross-platform CI run 50455727258. The change is not accepted until Windows/Linux/macOS tests pass and the refreshed artifact is inspected.

## 2Z. Selective APRX inspection without full FileGDB extraction — 2026-12-19

The user-reported failure occurred in the **Inspect ArcGIS Project Package** workflow while the adapter was calling the full `extract_package` routine into a temporary directory. That workflow does not need the contents of every FileGDB member: APRX parsing reads the embedded project archive, while package-membership resolution only needs to know whether the exact referenced FileGDB root exists inside the package.

The unified adapter now separates inspection from extraction:

1. Reuse the package inventory and full archive-member preflight; traversal, absolute/drive paths, collisions, symlinks/special members, entry counts, and declared size limits remain checked before selected members are read.
2. Materialize only the embedded APRX project files into a temporary inspection workspace, using the APRX reader's archive-size limit.
3. Create empty placeholder directories for the exact FileGDB roots identified by the package inventory. The APRX graph resolver can then classify an exact in-package workspace path without decompressing its component files.
4. Run the existing license-free APRX parser, graph analyzer, and conservative import-plan summarizer against that workspace.
5. Report the limitation explicitly: the placeholders establish package membership only; FileGDB components are not extracted, opened, or dataset-verified by Inspect.

The explicit **Extract** operation remains a separate full-extraction workflow and continues to use the bounded 7-Zip writer. This inspection change does not claim that full extraction of either private fixture has passed.

A synthetic regression test verifies that Inspect does not call the full extraction routine, that an embedded APRX is materialized, that the exact FileGDB root is represented by an empty directory, and that a nested FileGDB component is not extracted. A privacy-preserving real-fixture test discovers PPKX files without hardcoding private fixture names and verifies APRX parsing, graph analysis, and report redaction. It runs only when the unified repository's `ARCGIS_FIXTURES_TOKEN` Actions secret is configured; a skipped test is not acceptance. The secret must be a least-privilege credential with read-only Contents access to `kraroed/rustgis-arcgis-test-fixtures`; configure it as a repository Actions secret in `kraroed/rustgis-arcgis-import`. The CI workflow uses it only for fixture-credential detection and the private checkout. Never commit or paste the token into workflow source or chat.

Archive preflight was additionally corrected so symlink/junction directory entries and special members are rejected before the directory-entry fast path. Synthetic regression tests cover both directory-link types.

Exact PR-head CI [50511679413](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50511679413) passed Windows/Linux/macOS on head `34698a4c1647d9ee9b7171017e8fb6f2185995fb`. The synthetic selective-inspection and archive-safety tests passed; the private real-fixture inspection test was skipped on all platforms because `ARCGIS_FIXTURES_TOKEN` is not configured. Windows artifact `17319865062` was inspected: outer SHA-256 `7267208e50eb27320923715b6391b774c7b2bca96674fe25393a6bd94fdadd12`; inner `.rgplugin` SHA-256 `fb877856b3144bedbc91c524d5e4be8e03a0bdb9338917053b4b32e727dd20c8`; 20 entries; 15 Python files compile. Configure the secret with read-only access to the private fixture repository before claiming real-fixture acceptance.

**Acceptance boundary:** this change targets the reported Inspect failure. The explicit Extract workflow, actual FileGDB dataset existence/catalog verification, project reconstruction, and RustGIS desktop behavior remain separate gates.
