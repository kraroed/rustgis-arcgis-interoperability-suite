# ArcGIS Import — Unified Plugin Architecture

**Status:** Unified plugin skeleton and manifest created; all source/helper tests pass cross-platform; integrated .rgplugin build and RustGIS installation validation are in progress.  
**Target RustGIS baseline:** 0.11.0  
**Product:** One installable process plugin, one plugin identity, one user-facing ArcGIS Import tab.

## 1. Recommended packaging approach

Use a Python process plugin as the single top-level entry point, with the existing Rust converter executables bundled as platform-specific helper programs.

Why this approach:
- The existing .ppkx importer is already Python and uses RustGIS's managed Python 3.12 environment.
- The style and layout converters are already Rust executables and should remain the conversion engines.
- All three current programs speak compatible line-oriented JSON request/response protocols.
- The current Rust helpers do not make RustGIS host calls; they read the request, run a conversion, and emit one result. The Python orchestrator can dispatch by tool id and relay the helper result.
- RustGIS process-plugin manifests support platform-specific executable paths and Python-managed environments.
- This avoids rewriting the tested CIM symbol/layout conversion algorithms and avoids porting the package ZIP safety logic before it is necessary.

This recommendation passed the actual-binary request-forwarding, successful-output, response-bound, pipe-cleanup, and process-tree tests on Windows, macOS, and Linux. The unified plugin skeleton has now been created on that validated foundation.

## 2. Proposed package layout

```text
arcgis-import/
├── plugin.json
├── main.py                    # Single process entry point and dispatcher
├── rustgis_plugin.py          # Existing Python process protocol helper
├── requirements.txt           # Only required Python dependencies
├── arcgis_import/
│   ├── orchestration.py       # Tool dispatch and shared lifecycle
│   ├── reports.py             # Normalized report model and serialization
│   ├── validation.py          # Source preflight and destination checks
│   ├── history.py             # Import history persistence adapter
│   ├── package_import/
│   │   ├── inspect.py         # Reused .ppkx inspection logic
│   │   └── extract.py         # Reused safe extraction logic
│   └── helpers.py             # Rust helper process invocation/response handling
├── bin/
│   ├── windows/
│   │   ├── style-converter.exe
│   │   └── layout-converter.exe
│   ├── macos/
│   │   ├── style-converter
│   │   └── layout-converter
│   └── linux/
│       ├── style-converter
│       └── layout-converter
├── tests/
│   ├── test_dispatch.py
│   ├── test_reports.py
│   ├── test_package_import.py
│   └── test_helper_protocol.py
└── fixtures/
    └── small synthetic fixtures only
```

The current implementation uses the same separation with a compact package adapter: arcgis_import/helpers.py, reports.py, validation.py, and package_import.py; the preserved package source remains under source/package/plugin/main.py. The platform helper binaries are staged under bin/ and assembled into platform-specific .rgplugin archives by CI. Persistent history is intentionally deferred until its durable storage location is defined.

## 3. Single-tab manifest design

One plugin manifest owns:
- One plugin id/name/version.
- One process runtime and Python environment.
- One tab labelled **ArcGIS Import**.
- Tools grouped using the RustGIS manifest toolbox hierarchy.

Proposed tool groups:

| Toolbox group | Tool ids / purpose |
|---|---|
| Projects & Data | Inspect ArcGIS Project Package; Import ArcGIS Project Package |
| Layouts | Import ArcGIS Layout |
| Styles & Symbols | Import ArcGIS Style Library |
| Conversion Utilities | Conversion Support Summary (current); persistent report browser and import history (planned) |

The initial implementation may expose inspection and extraction as stages within the dedicated package workflow. It must not present extraction alone as successful project import.

## 4. Request dispatch

The RustGIS request arrives at main.py. The dispatcher routes by tool id:

- Package tools execute the preserved Python package inspection/extraction functions.
- Style import invokes the platform's style-converter helper.
- Layout import invokes the platform's layout-converter helper.
- Shared validation runs before dispatch, and shared report normalization runs after dispatch.

The helper adapter must:
1. Resolve only the expected helper executable inside the installed plugin directory.
2. Send exactly one JSON request line to the helper.
3. Capture stdout/stderr separately.
4. Parse and validate the final protocol response.
5. Relay progress/log messages without corrupting protocol output.
6. Apply a bounded execution policy and surface a clear error if the helper fails, exits early, or returns malformed JSON.
7. Never mark a conversion successful merely because the helper process exited with code zero; validate its structured response and expected output file.

The prototype now enforces a request cap before launch, streams stdout under a response cap, drains stderr separately, applies a timeout, and validates the returned JSON object. CI successfully exercised both real converter binaries and inspected generated native output files on Windows, macOS, and Linux. Pipe cleanup was subsequently verified without ResourceWarnings in CI run [50212560295](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50212560295). Windows process-tree cleanup is now simulated in CI: `taskkill /T /F` terminates a helper's descendant both on timeout and when the Python host is terminated. Unix helpers inherit the RustGIS-managed process group, verified by CI. Actual cancellation through the RustGIS desktop UI remains an in-app acceptance test.

Current helpers do not make host requests. If that changes, the adapter must support bidirectional host-call forwarding or the converter must be changed to avoid such calls.

## 5. Shared conversion report

All workflows should produce a common report envelope while preserving converter-specific detail:

- Tool and source format.
- Source path/name and source size where available.
- Destination path(s).
- Start/end time and duration.
- Overall status: completed, completed-with-warnings, partial, failed, cancelled.
- Counts: discovered, converted, skipped, approximated, failed.
- Per-resource results with original name/path and destination.
- Warnings with severity, source item, unsupported property, fallback, and impact.
- Errors with stage and actionable message.
- Converter-specific detail payload.

Package import reports include package-level inventory and item-level results. The package report must distinguish extracted original resources from resources actually converted into RustGIS-native resources.

## 6. Native RustGIS output contracts

- Style conversion writes .rgisstyle; then use/validate the native RustGIS style import path.
- Layout conversion writes .rgislayout; then use/validate the native RustGIS layout import path.
- Data conversion should use RustGIS native readers/writers or supported import commands, not a second competing data engine.
- Package import preserves the original package extraction and maps supported contained resources to the appropriate converter/data path.
- Project reconstruction must be an explicit phase after extraction, not inferred from the presence of an .aprx file.

- APRX inspection must not query undocumented SQLite tables. A documented `arcpy.mp`/CIM bridge is a candidate optional enhancement only: the base package workflow must not require ArcGIS Pro/ArcPy, install or redistribute it, or fail when it is absent. If later approved and validated, the bridge should emit a sanitized, versioned neutral project manifest (maps, nested layers/groups, tables, layouts, reports, broken sources, and data-source references). CIM V2/V3 selection must follow the detected ArcGIS Pro major version. This bridge would provide inspection input, not automatic RustGIS project reconstruction. See [PPKX dependency analysis](PPKX_DEPENDENCY_ANALYSIS.md).

## 7. Compatibility and release packaging

- The Python host uses RustGIS-managed Python 3.12 and a minimal requirements file.
- Bundle helper executables per operating system. Prefer separate Windows/macOS/Linux .rgplugin release assets if that materially reduces download size; confirm the registry's platform-package behavior in the release prototype.
- The package manifest's minRustgisVersion must reflect the first version whose process-plugin features the implementation actually requires.
- Process plugins are not sandboxed and are desktop/CLI only; disclose this accurately in plugin metadata and documentation.
- Test Windows first against the user's RustGIS desktop workflow, then supported macOS/Linux builds through CI and available test environments.

## 8. Consolidation safeguards

- Treat the three source repositories as read-only references during the first consolidation phase.
- Copy/adapt source modules into the unified repository only after the helper harness passes.
- Preserve existing converter test cases and add them to unified CI.
- Keep source repo commit/tag references in a provenance file.
- Do not delete, archive, or repurpose source repositories as part of initial consolidation.
- Keep .ppkx as a distinct package-aware workflow even though its contents may call the layout, style, and data modules.

## 9. Current validation and remaining product decisions

- The actual-binary helper protocol, successful output-file validation, streamed response cap, and pipe cleanup passed cross-platform CI.
- Windows helper timeout and simulated host termination both killed spawned descendants; Unix helper process-group inheritance was verified. Repeat cancellation checks in the actual RustGIS desktop app after packaging.
- The pinned `.ppkx` importer snapshot and its inventory/path-safety tests also pass in cross-platform CI.
- Next: define and validate the unified manifest, shared report contract, platform helper bundle layout, and `.rgplugin` packaging; then test native RustGIS importability and visual rendering.
- Determine the correct persistent location and retention policy for import history; do not store durable history in a directory that plugin updates replace.
- Determine whether a conversion report is saved beside each output, shown in RustGIS, or both.
- Confirm whether package inspection and extraction should be separate user actions or stages within one Import Package workflow.
- Source revisions are pinned and recorded; the package importer snapshot is vendored and its tests pass on all three platforms.
