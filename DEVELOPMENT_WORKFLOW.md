# DEVELOPMENT_WORKFLOW.md
# RustGIS ArcGIS Interoperability Suite

## Purpose

Use a CI-first, parallel-work workflow so development does not stall while required automated checks are running, without allowing dependent work to proceed on unverified code.

This workflow applies to the unified ArcGIS Import plugin, its converter modules, and any explicitly approved RustGIS core changes or companion repositories.

## Session start and documentation completion gates

- Before any project-specific status claim, recommendation, code edit, test request, or release action in a new conversation, complete the **Session-start gate** in `TASK_CHECKLIST.md` under the authority of `AGENTS.md`. Produce the evidence-based startup report; do not substitute memory or stale notes.
- Apply **No undocumented progress** to every meaningful milestone. Update module documentation and the applicable master records in the same work cycle; documentation is part of the task's completion criteria, not deferred cleanup.

## Conversation handoff and continuity

**Standing response rule:** At the end of every assistant response during active suite work, include one complete, copy-ready handoff prompt—even if the conversation is continuing and no new conversation is being recommended. Start with a suggested title in the format `RustGIS ArcGIS Importer — ...`, followed by a first-message prompt beginning `Refresh memory —`. Preserve the exact active task, repositories, branch/PR and head SHA, verified progress, latest CI/artifact state, unresolved issue, mandatory constraints, documentation obligations, and next acceptance criterion. The user should not need to reconstruct any of these details. State that ChatGPT can suggest a title but cannot directly rename the conversation.

When a long project conversation approaches a point where continuity may be at risk, proactively suggest a fresh conversation with a complete handoff. Include (1) a suggested conversation title and (2) one copy-ready first message beginning with `Refresh memory —` that names the exact active work path, repositories/branch/PR, unresolved issue, and next acceptance criterion. The user should only need to copy the prompt and apply the suggested title if the ChatGPT interface does not set it automatically. Do not imply that the assistant can rename the conversation directly or monitor the exact context-window threshold.

## Standard milestone loop

At each meaningful implementation milestone:

1. **Review the change and its test obligations.** Identify affected repositories, platforms, build targets, test suites, packaging checks, and any RustGIS-version-specific validation.
2. **Inspect existing CI before triggering anything.** Check whether a suitable workflow run already exists for the exact commit and required checks. Do not create redundant runs.
3. **Trigger all required checks as early as practical.** Push the milestone commit and start the necessary CI workflows. Where multiple independent repositories or workflows are affected, start their checks without waiting for unrelated work to finish.
4. **Record pending checks.** Track repository, branch/PR, commit SHA, workflow/run link, status, conclusion, required approval, and the specific checks that have or have not executed.
5. **Switch to independent work while CI runs.** Choose a useful task that does not depend on the unverified result. Keep its edits isolated where practical. Do not modify the tested commit or its inputs in a way that invalidates the pending run.
6. **Revisit pending runs.** Check outstanding runs at natural development checkpoints and before starting work that depends on them. Do not make the user wait unnecessarily or repeatedly ask the user to perform checks that can be inspected through available repository tools.
7. **Handle failures promptly.** Diagnose the failing job, make a focused correction, run relevant local checks, push the correction, and start a new required CI run. Keep working on independent tasks while the rerun is pending.
8. **Resume dependent work only after the required checks pass.** Use the exact tested commit or a clearly identified descendant that has had its own required checks. Re-run checks when changes invalidate prior evidence.
9. **Close the loop.** Record final run links and results, update scope/progress and module documentation, and distinguish automated CI success from actual application installation and user acceptance testing.

## CI status interpretation

- **Success:** Required jobs completed successfully for the exact relevant commit.
- **In progress / queued:** Checks are not complete; dependent work remains blocked.
- **Failure / cancelled / timed out:** The relevant gate has not passed. Diagnose and rerun as appropriate.
- **Action required / approval required:** Not a pass. Identify the required repository maintainer approval or other action. Do not claim tests passed when jobs have not actually run.
- **Skipped / not run:** Confirm whether the skipped job is optional or required. Missing required coverage blocks the gate.
- **Partial success:** Report precisely which jobs passed and which remain outstanding. Do not summarize the workflow as fully green.

Never infer CI success from a PR being mergeable, a workflow being created, a package being built locally, or a previous commit's successful run.

## Parallel-work selection and isolation

Suitable parallel tasks include documentation, architecture review, test-fixture planning, issue triage, independent modules, and code changes in separate repositories or branches that do not consume the pending result.

Do not use parallel work to bypass a failed or pending gate. Avoid changing:
- the exact commit under test;
- shared interfaces or schemas consumed by the pending change;
- generated artifacts or dependency pins whose correctness is the subject of the pending run;
- downstream code that assumes the unverified capability is already available.

If an independent task must touch shared code, first assess whether it invalidates the pending checks. If it does, finish or isolate that task before relying on the earlier CI result, then rerun the affected checks.

## Pending CI register

Maintain a concise live register in progress updates and project notes. For every outstanding gate include:

| Repository / PR | Commit | Run | State | Blocker / next action |
|---|---|---|---|---|
| Standalone PPKX Importer PR #1 | `ef864db3cc3a04a669672c001580128e867087e6` | [50451389253](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451389253) | Passed | Exact latest head passed: **28 tests**, both private PPKX packages extracted, all four APRX compatibility files inspected by the independent license-free CIM XML/JSON reader, and sanitized artifact `17293969411` downloaded and verified. Exact-root CIMPATH classification: fixture 1 = 64 CIM-part refs, 22 package-resource refs, 2 missing, 2 invalid; fixture 2 = 237 CIM-part refs, 80 package-resource refs, 0 missing, 4 invalid. No ArcGIS Pro/ArcPy/Esri runtime required. Structural inspection only; graph analysis and RustGIS desktop acceptance are separate gates. PR stays draft. |
| Standalone PPKX Importer PR #3 — APRX graph inventory | `d94127f4faaa0ee965bf5d697b5982fb6fe5b691` | [50451576640](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451576640) | Passed | **35 tests passed**; both private PPKX fixtures extracted; all four APRX variants graph-analyzed; sanitized artifact `17294802863` downloaded and verified. Fixture 1: 4 FileGDB workspaces resolved inside package; fixture 2: 84 FileGDB workspaces resolved inside and 2 other/unknown connections classified. Structural graph only; dataset-level verification and RustGIS desktop acceptance remain open. PR stays draft. |
| Unified ArcGIS Import PR #5 — license-free APRX structure inspection | `f6aeab20f648edd235d02afef27100e3691159fe` | [50453948232](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453948232) | Passed | Current head adds provenance documentation after code head `e5eb62cc114fd285bc2288405438a8728e1a273e`, which passed Windows/Linux/macOS. Verified Windows artifact 17295628539 contains `aprx_reader.py`, `aprx_graph.py`, and duplicate-safe batch-enabled `verify-extracted-data`; inner `.rgplugin` SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`; all 12 packaged Python files compile. The command reuses RustGIS v0.11.0 `info.fileLayers`; host responses remain mocked in CI. Actual desktop invocation against extracted real FileGDBs, dataset-level results, full project reconstruction, conversion, and fidelity acceptance remain open. Keep draft. |
| RustGIS core PR #4910 | Latest head 4f280b139d0606fea22a1dcafd7f9183b8f5d621 | [50231896550](https://github.com/opengeos/RustGIS/actions/runs/50231896550) | Action required | Previous run [50223255956](https://github.com/opengeos/RustGIS/actions/runs/50223255956): preflight, Clippy, and WASM passed; schema check failed due one manually inserted capability string's indentation; Ubuntu tests ran 12,747 tests (12,744 passed, 3 failed). The failures were old expectations that style import discards a layer's stacked fills/strokes; tests and schema formatting are corrected on the latest head. The latest status lookup still reports `completed` / `action_required`; the jobs endpoint returns 404 because no jobs have executed for this approval-gated attempt. Maintainer approval is still required. Do not treat the core capability as validated until corrected-head checks pass. |
| Style Importer PR #2 | `86589b8fca9e349f0978d663d995c6609427e201` | [50220467183](https://github.com/kraroed/rustgis-arcgis-style-importer/actions/runs/50220467183) | Passed | Linux, macOS, and Windows CI passed; PR remains draft pending RustGIS capability and real Windows Watercolor verification. |
| Unified ArcGIS Import PR #1 | `1031a2407d3629a02d983ece84cefed081d7a0d8` | [50233914503](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50233914503) | Passed | Windows, Linux, and macOS all passed on the exact latest head. The run includes the new ZIP/7-Zip non-empty-destination regression tests, preserved package importer tests, unified plugin tests, and platform package builds. Destination isolation is now enforced before extraction. The PR remains draft pending importer-driven inspection/extraction of both supplied real-world packages and RustGIS UI acceptance. Both fixtures are now verified at repository root on `main` in private [rustgis-arcgis-test-fixtures](https://github.com/kraroed/rustgis-arcgis-test-fixtures): `Fixture B` (7,912,361 bytes) and `Fixture A` (1,532,063 bytes). GitHub confirmed exact paths/sizes; no member inventory has yet been generated. APRX inspection must remain license-free; the standalone importer now has a real-fixture-validated CIM XML/JSON structural reader prototype. Full project graph resolution and conversion remain outstanding. |
| Standalone Layout Importer main | `b4e189294d6e3e7b4fa984918f0b06224c9264e9` | [50203670829](https://github.com/kraroed/rustgis-arcgis-layout-importer/actions/runs/50203670829) | Passed | Cross-platform build/tests passed. The first-pass PAGX helper is included in unified ArcGIS Import. Desktop Windows import/render acceptance remains pending; APRX/MXD bridge path remains separate and unvalidated. |
| Layout Importer PR #1 | `1e78ec8b65f47ca88947fe24fd526c064c51ca1d` | [50238956238](https://github.com/kraroed/rustgis-arcgis-layout-importer/actions/runs/50238956238) | Passed | Expanded PAGX regression suite passed on Windows, macOS, Linux, and packaging. Covers oversized and malformed input, unsupported units, external pictures, unsupported graphics, and warning accuracy. Draft PR remains open; no desktop acceptance is implied. |
| Unified ArcGIS Import PR #3 | `2aedbb0301c37ae4480c768efdbdb49063ff8ab0` | [50239299445](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50239299445) | Passed | Combined PPKX extraction-hardening chain. ZIP actual-byte limits passed in prerequisite run 50238031648; current head adds py7zr 1.1.4 WriterFactory runtime byte limits, path revalidation, junction/socket rejection, and partial-output cleanup. Windows, macOS, and Linux helper-protocol jobs all passed on this exact head. Draft remains pending real fixture and RustGIS desktop acceptance. |
| Unified ArcGIS Import PR #4 | `20958c90b50b148ce4273c0e5050d68d7672c944` | [50346137610](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50346137610) | Passed | Windows, Linux, and macOS helper-protocol jobs passed on the exact head, including synthetic ZIP and 7-Zip unified-entry regression tests and platform packaging. Replacement Windows artifact `arcgis-import-windows` (ID `17249121508`) was downloaded and verified; inner `.rgplugin` SHA-256 `a3072fcee041ac8fb27f2cca31834dac0917b2ca568bec685013a9837a82f260`. Keep PR draft pending unified-plugin execution against both private fixtures, real extraction verification, RustGIS installation, and desktop acceptance. |

| Unified ArcGIS Import PR #5 — nested FileGDB extraction regression coverage | `e358c1c31bab8e2842f7bd77256449f1cec871c4` | [50510095346](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50510095346) | Partial — fixture gate skipped | Windows/Linux/macOS passed; synthetic nested FileGDB test passed. Each platform reported 57 passed, 2 skipped, 1 warning. The two private-fixture tests were skipped because `ARCGIS_FIXTURES_TOKEN` is not configured in this repository. Windows artifact `17318627195` was inspected (outer SHA-256 `180b0a06241fb02fd1f49f3d31b3c7fb37b7f6f4d439e44cfdffd9deb2d701b7`; inner `.rgplugin` SHA-256 `dcb07854cd9ac6183e22bb156f3442a20572c74d798c30f598e311c66fd863de`; 20 entries; 15 Python files compile). Configure the secret and rerun real-fixture extraction tests; no fix or desktop acceptance is claimed. |

| Unified ArcGIS Import PR #5 — selective APRX inspection and directory-link preflight hardening | `34698a4c1647d9ee9b7171017e8fb6f2185995fb` | [50511679413](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50511679413) | Partial — private fixture gate skipped | Windows/Linux/macOS passed. Synthetic selective-inspection and directory symlink/junction preflight regressions passed; preserved package suite reported 58 passed, 1 warning per platform. Private real-fixture inspection was skipped because `ARCGIS_FIXTURES_TOKEN` is not configured. Windows artifact `17319865062` inspected (outer SHA-256 `7267208e50eb27320923715b6391b774c7b2bca96674fe25393a6bd94fdadd12`; inner `.rgplugin` SHA-256 `fb877856b3144bedbc91c524d5e4be8e03a0bdb9338917053b4b32e727dd20c8`; 20 entries; 15 Python files compile). Configure the secret and rerun real-fixture inspection; user desktop retest and explicit Extract remain open. |

| Unified ArcGIS Import PR #5 — documentation/provenance synchronization | `95f8c192228a7beeea8d179d5e6aa2e5b4f37726` | [50512211782](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50512211782) | In progress | Documentation-only follow-up to the code head `34698a4c1647d9ee9b7171017e8fb6f2185995fb`, which passed run 50511679413. No implementation files changed after that tested code head. Await exact PR-head CI before closing the documentation gate. |

| Unified ArcGIS Import PR #5 — user desktop acceptance of selective PPKX Inspect | `95f8c192228a7beeea8d179d5e6aa2e5b4f37726` | [50512211782](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50512211782) | Inspect passed on real fixture | User installed the supplied Windows test artifact 17319865062 (inner `.rgplugin` SHA-256 `fb877856b3144bedbc91c524d5e4be8e03a0bdb9338917053b4b32e727dd20c8`) and reported `Completed — Inspected Make_a_layout.ppkx: 113 resource file(s) found.` Latest branch CI passed all three platforms. This closes the Inspect desktop gate only; explicit Extract, dataset verification, and reconstruction remain separate. Private-fixture CI is still skipped pending `ARCGIS_FIXTURES_TOKEN`. |

Update or remove entries when their status changes. A passed companion-repository run does not satisfy a separate core or end-to-end acceptance gate. The superseded PPKX inventory run [50227546572](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50227546572) is not evidence for the current head.



## RustGIS upstream source review — 2026-12-19

- Latest published release rechecked: `v0.11.0`, published 2026-12-14, tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`. This remains the plugin compatibility target.
- Upstream `main` rechecked: `b3c2ea2714e2089480b1a934187e299b8635d570` (2026-12-19). The latest commit changes only `crates/ui-egui/src/table.rs` for attribute-table Shift-click row selection; no APRX parser or plugin API change was identified in that commit.
- Relevant native package capability remains [commit 1cc17f86](https://github.com/opengeos/RustGIS/commit/1cc17f86c0a61be33a49fd99f837f063463b3039), which adds native desktop Add Data for ArcGIS package types with safe 7-Zip unpacking and contained dataset addition. It is not in published v0.11.0 and does not reconstruct APRX project maps/layers/layouts or resolve project dependencies.
- Impact: keep the plugin's own safe package path for the v0.11.0 target. Reassess and reuse native package unpack/data-add behavior when a published RustGIS release includes it; do not duplicate native functionality. The license-free APRX CIM XML/JSON parser remains a plugin responsibility.
- Evidence is source inspection only. No build from upstream main, newer release installation, or runtime package test was performed.
- Style capability PR #4910 remains draft and its latest workflow [50231896550](https://github.com/opengeos/RustGIS/actions/runs/50231896550) is `action_required`; no corrected-head Rust test jobs have run.

## RustGIS and plugin acceptance remain separate

CI is necessary but not sufficient. Preserve the project's mandatory phase acceptance gate:
- install the plugin in the target RustGIS release;
- launch and exercise the workflow in the actual desktop application;
- convert a representative real-world source;
- open and inspect the output against the source;
- verify warnings, unsupported content, and regression behavior;
- record the RustGIS version, OS, plugin commit, fixture, and actual outcome.

Do not state that the user installed or tested a build unless the user confirms it. Do not release or retire standalone plugins merely because CI passes.

## Reporting expectations

For each milestone update, state:
- what changed and in which repository/branch/commit;
- required CI runs and direct links;
- exact status and any approval/action required;
- what independent work is proceeding while checks are pending;
- which dependent work remains blocked;
- whether actual RustGIS UI and real-world acceptance has occurred.

Keep statements evidence-based. A pending or approval-blocked workflow must remain visibly pending.

## Background monitoring limitation

This is the agreed development practice, not an always-on monitoring service. Do not imply that CI is watched continuously or checked in the background between conversations. Check runs when actively working, at natural checkpoints, and whenever the user asks for a status update.


| PPKX project model | Embedded .aprx file(s) are the authoritative project definitions; standalone .lyrx and .mapx files are optional extras and are not expected for every layer/map. Inventory every APRX compatibility variant; do not flag absent standalone files as missing. Full dependency parsing must target APRX CIM XML/JSON and project relationships through the bounded license-free parser, not undocumented SQLite tables. |


## Mandatory governance preflight

Before every meaningful task, follow the suite-root [AGENTS.md](AGENTS.md) and complete the applicable [TASK_CHECKLIST.md](TASK_CHECKLIST.md) pre-work gate. These are required, not optional reminders. The master `PROJECT_SCOPE.md` remains authoritative. The preflight must include current RustGIS release/API review and a task-relevant native capability audit before implementation. After work, complete the checklist and update master/module records with evidence. The governance CI check only verifies that required documents and key controls remain present; it does not certify that task steps were actually followed.


| Unified ArcGIS Import PR #4 — 7-Zip dispatch correction | `8ef4d55fb18d7182291ba98f030bf358ae9cf650` (test commit; preceding fix `9ad1c3b544d4749e4f874c412a1ac3766e7fb73b`) | Not yet confirmed | Pending | User installed the prior Windows test artifact and reproduced the ZIP-only rejection. Root cause: unified `main.py` ZIP-only preflight blocked the preserved ZIP/7-Zip importer. Fixed the wrapper and added a unified-handler 7-Zip regression test. The previous passing run 50239657442 predates the fix. Confirm new PR CI, then build and verify a replacement Windows `.rgplugin`; only then resume private fixture testing. No scope change. |

| Unified ArcGIS Import PR #4 — 7-Zip dispatch fix | `7d75ddeba3dce35f1cff3643aa05fa7468bbda51` (contains the fix and regression test; current PR head `309a85681c2d7eae201fcc7da254363828069749` adds documentation only) | [50345934273](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50345934273) | In progress / partial | Windows and Linux jobs were in progress; macOS job was cancelled in the observed snapshot. A second run [50345987826](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50345987826) was triggered by the base-branch workflow update. The initial missing run was traced to PR #4 targeting the stacked hardening branch while the base-branch workflow filtered only `main`. CI trigger filtering has been updated on both base and PR branches. Recheck exact run and require all three platforms to pass before building a replacement `.rgplugin`. |


| Unified ArcGIS Import PR #4 — corrected PPKX ZIP/7-Zip dispatch | `20958c90b50b148ce4273c0e5050d68d7672c944` | [50346137610](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50346137610) | Passed | Windows, Linux, and macOS helper-protocol jobs all passed on the exact head, including package importer tests, unified handler regression tests for synthetic ZIP and 7-Zip packages, and platform packaging. Downloaded Windows artifact `arcgis-import-windows` (ID `17249121508`); verified inner `.rgplugin` archive, required manifest/entrypoint/package adapter files and Windows helper binaries. SHA-256 `a3072fcee041ac8fb27f2cca31834dac0917b2ca568bec685013a9837a82f260`. Replacement is ready for user installation. Real PPKX fixture and RustGIS desktop acceptance remain pending.

| Standalone PPKX Importer PR #1 | `2bacedf815462c725e10753389dceb90e3d7ecda` | [50447923042](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447923042) | Passed | Private fixture checkout succeeded; **12 pytest tests passed**. Both real PPKX fixtures were extracted into isolated temporary directories and every extracted file's relative path and byte size matched the production inspection inventory. Total file count/uncompressed bytes, symlink rejection, and root containment were checked. Non-empty and non-directory destination rejection tests passed. Sanitized inventories were regenerated and uploaded; artifact `sanitized-ppkx-inventories` (ID `17293766180`, 1,108 bytes) was downloaded and verified to contain exactly two JSON files with no member paths or raw package data. Fixture 1: 113 files / 2,932,356 expanded bytes / 2 APRX / 106 geodatabase member files. Fixture 2: 518 files / 51,218,368 expanded bytes / 2 APRX / 511 geodatabase member files. Linux CI only; Windows extraction, APRX interpretation, unified plugin execution, and RustGIS desktop acceptance remain outstanding. PR #1 remains draft. |


## Standalone real-fixture inventory artifact — 2026-12-18 local

Draft [standalone importer PR #1](https://github.com/kraroed/rustgis-arcgis-project-importer/pull/1), head `dd7e48f0018ffa36588ce4184104d5ff06ee014f`, passed [CI run 50447588391](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447588391). The private fixture checkout succeeded, all **8 pytest tests passed**, both sanitized JSON reports were generated, artifact upload succeeded, and the plugin manifest JSON validation passed. Artifact ID `17292694634` was downloaded and inspected; it contains exactly two sanitized JSON files and no raw PPKX files or member paths. The PR remains draft. This is archive-inventory evidence only; extraction, APRX interpretation, unified plugin runtime, and RustGIS desktop acceptance are still separate gates.


## Real PPKX extraction gate — 2026-12-18 local

Draft standalone importer PR #1 implementation head `2bacedf815462c725e10753389dceb90e3d7ecda` passed [CI run 50447923042](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447923042). All 12 tests passed, private fixture checkout succeeded, both real packages were extracted and compared file-by-file against the archive inventory, and the sanitized inventory artifact was uploaded and independently inspected. The later README-only PR head `6492a3d6492d03e6185ff5d0dee3c2a1aa846d1a` also passed exact-head [CI run 50447957850](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50447957850); private fixture checkout, all test/build/report/artifact steps, and manifest validation succeeded. The master governance workflow [50447671972](https://github.com/kraroed/rustgis-arcgis-interoperability-suite/actions/runs/50447671972) completed successfully.


## License-free ArcGIS interoperability gate

The suite's mandatory product constraint is that APRX/PPKX inspection and conversion must not require ArcGIS Pro, ArcPy, an Esri SDK runtime, or an Esri license. This is essential to the project's purpose of serving users who cannot afford or access Esri software. Before approving a parser, adapter, dependency, or test plan, verify that the primary workflow runs on a clean RustGIS-supported environment without Esri software. Optional maintainer-side comparisons may be used as supplemental evidence only; they cannot be required for user acceptance. Prefer a bounded native parser for APRX CIM XML/JSON and project relationships, with explicit format/version coverage and honest unsupported-content reporting. Do not use undocumented SQLite table queries as the project parser.


## CIMPATH resolver implementation — 2026-12-19

- Standalone importer draft [PR #2](https://github.com/kraroed/rustgis-arcgis-project-importer/pull/2), branch feature/cimpath-target-classification, adds exact archive-root CIMPATH target classification and safety regression tests. Its latest source commits are 2ac27f54504c2c00f4f0e029f72b169894b585fa (reader), 19ff7c635261b184afb81782277fddde0d608b34 (tests), and 56b488fea4ef3531a3a71f6ff8048caea3a69a8a (README; current PR head). CI run has not yet been observed for this PR head. Require CI and sanitized real-fixture target counts before accepting the resolver. Keep draft.
- Unified ArcGIS Import PR #5 is now at head 70a518c82b3a285d81055adf3f0dfdf7de486e62; the prior run 50449648751 tested d48ff09515899595ca5bcaaf5f69d260852eb5d0 and is incomplete because its Windows job was cancelled. A new exact-head run [50449891868](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50449891868) is in progress on Windows, macOS, and Linux. No artifacts were available at the latest check. This run must pass all three platforms and produce the Windows .rgplugin before the integrated reader is ready for user installation.
- Compatibility recheck: latest published RustGIS release is still v0.11.0, tag 277d8b3f0a659a79931e0eb1a58276c92b3691a7 (2026-12-14). Upstream-main native ArcGIS package Add Data remains separate and does not parse/reconstruct APRX CIM projects. No Esri runtime is permitted in the primary workflow.


## Updated APRX resolver and unified plugin CI — 2026-12-18 local

- Standalone importer PR #2 run [50450014577](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450014577) passed on commit `56b488fea4ef3531a3a71f6ff8048caea3a69a8a`: 20 tests passed, private fixture checkout succeeded, both PPKX files were extracted, all four APRX files inspected, and sanitized artifact `17294610490` was downloaded and checked. Exact archive-root matching reported 4 unresolved CIMPATH references per fixture. The current PR head `a23824630cb637b79552f0dbcec44060e7119c24` adds category totals to the sanitized inventory generator; that last reporting change is not covered by the passing run. Keep PR #2 draft.
- Unified ArcGIS Import PR #5 current head remains `70a518c82b3a285d81055adf3f0dfdf7de486e62`. Run [50449648751](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50449648751) is incomplete: Linux/macOS passed, Windows was cancelled before the helper, package-importer, unified-plugin tests and package build. Exact-head rerun [50449891868](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50449891868) initially cancelled Windows again while macOS/Linux were progressing; the Windows job was explicitly queued for rerun through GitHub Actions. At the latest check, the rerun was pending and no artifacts were available. Do not provide an installable PR #5 package until Windows, macOS, Linux and artifact checks pass.
- The master governance workflow last passed before these latest documentation commits. A new governance run for the newest master SHA has not yet been observed; this remains a documentation-CI follow-up, not evidence that governance CI passed on the latest docs.


## Latest RustGIS source-head recheck — 2026-12-18 local

The latest published release remains v0.11.0 (tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`, published 2026-12-14). Upstream `main` has advanced to `501b20aa2c1bbc6ff5d05c1ad0de61213141ed5a` (commit timestamp 2026-12-19T05:07:03Z, local evening 2026-12-18). Its change adds a structured `RowNotFound` diagnostic and related attribute-edit handling; it does not alter the plugin SDK, package reader, APRX/CIM APIs, or native ArcGIS package behavior. The previously audited native ArcGIS package Add Data capability remains upstream-main-only and outside the v0.11.0 published baseline. The license-free APRX parser remains necessary for project structure inspection and must not rely on ArcGIS Pro/ArcPy.


## CIMPATH resolver exact-head result — 2026-12-18 local

Standalone importer PR #2 current head `a23824630cb637b79552f0dbcec44060e7119c24` passed [run 50450098879](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50450098879). The single Linux test job completed successfully: **28 tests passed**, private fixture checkout succeeded, both PPKX fixtures extracted, all four APRX files inspected, sanitized reports generated/uploaded, and manifest validation passed. Artifact `17294331712` was downloaded and inspected. Aggregate target counts are fixture 1: 64 CIM parts, 22 other resources, 2 missing, 2 invalid; fixture 2: 237 CIM parts, 80 other resources, 0 missing, 4 invalid. The parser/resolver gate is passed for this exact standalone commit; project graph reconstruction and unified integration remain open.

Unified ArcGIS Import PR #5 exact-head CI remains separate. Run `50449891868` was rerun at the job level; at the latest check Windows was still running, while Linux and macOS were cancelled in that rerun attempt. No `.rgplugin` artifacts were available. Do not use the prior `50449648751` Linux/macOS success as a substitute for a complete same-run cross-platform pass. A clean full rerun or all required jobs passing on one exact tested head is still required before user installation.


## Unified resolver integration — current gate (2026-12-18 local)

Unified ArcGIS Import PR #5 current head `eecdc0edfd6463d14c10764ebb50dacb529d0f7f` ports the exact CIMPATH resolver from standalone importer PR #2. It removes basename fallback, distinguishes CIM-part/resource/missing/invalid targets, and adds a unified regression test for a non-CIM binary resource reference. Exact-head cross-platform CI [run 50450370734](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450370734) is pending at the latest check. Prior PR #5 runs 50449648751, 50449891868, and 50450211839 are incomplete/cancelled and do not satisfy this gate. Require all three platform jobs and inspect the Windows `.rgplugin` artifact before user installation. No RustGIS installation or desktop conversion has been performed.


## Latest unified PR #5 CI attempt — 2026-12-18 local

The workflow branch filters were updated so feature and stacked development branches receive CI. This produced a fresh exact-head run for unified PR #5 head `08a96b1bbfa5210dee9acbd02e2d9a305b9df5b0`: [run 50450405594](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450405594). Windows, Linux, and macOS jobs are now all active. This is the first current run that covers the exact resolver port plus the corrected branch filters. Require all three jobs and package artifacts to complete successfully; do not infer success from the earlier cancelled runs. The PR remains draft and no installation is claimed.


## Latest unified APRX integration and native project audit — 2026-12-19

- Unified PR #5 head before the adapter fix failed in [run 50450405594](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450405594): Linux and macOS both failed two `MainDispatchTests` with `KeyError: 'archive_member_count'`; Windows was cancelled before package tests. The failure was a report-schema mismatch between `inspect_extracted_aprx` and the new standalone resolver. The unified APRX reader now emits `archive_member_count`, and a reader regression asserts the count. Do not treat run 50450405594 as a pass.
- Latest PR #5 head `d80e27f9ab151b84fb202d2638480c7113a3ecf7`; exact-head cross-platform CI [run 50450806336](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450806336) is in progress. An earlier exact-head run `50450780629` on `bb2069b2a78bcc7b767bff4694876df741250d0e` is also active/queued but predates the workflow concurrency-group correction. Prefer the newest run on the exact current head. No `.rgplugin` artifact exists yet.
- RustGIS source compatibility rechecked at `main` commit `507819d5c7eface0b07ef919a7d20544ba0e15d8` (2026-12-17T01:28:42Z). The user's previously confirmed installed baseline remains v0.11.0; GitHub Releases API for this repository currently returns an empty list, so do not claim a newer published release. Source audit finds native Project JSON, Map/Layer/Dataset, FileGDB/data reader, and Layout/Element schemas plus `project.openText`; the bridge permission path is pending. Detailed evidence is in `NATIVE_CAPABILITY_AUDIT.md` §1.4.


## Unified APRX integration: CI pass, artifact packaging defect — 2026-12-19

- Unified PR #5 code commit `bb2069b2a78bcc7b767bff4694876df741250d0e` passed Windows, Linux, and macOS in [run 50450780629](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50450780629). Each platform passed converter builds/tests, helper protocol tests, preserved package importer tests, unified foundation tests, package build, and artifact upload. Windows artifact `17294478052` was downloaded and inspected.
- Artifact inspection found a packaging defect that CI did not catch: the generated `.rgplugin` contained `arcgis_import/package_import.py` but omitted `source/package/plugin/aprx_reader.py`, which the adapter loads at runtime. The artifact therefore was not installable for APRX inspection despite all code tests passing. Inner Windows `.rgplugin` SHA-256: `d462b64cbc5b9fb0fb79f88a941e55aea786024795eec211de17d8aca0593bdc`; it is retained only as defective test evidence, not for user installation.
- Fixed `prototype/package_plugin.py` in commit `67a9c0bb24a410048582c984b2f206ba692d3319` by making the APRX reader a required packaged runtime file. A fresh exact-head three-platform CI and artifact inspection are now required. Do not ask the user to install the earlier artifact.
- The PR remains draft. No RustGIS installation, desktop launch, real-world conversion, or output fidelity validation has occurred.


## APRX graph milestone and unified port — 2026-12-19

- Standalone project importer PR #3 head `b198c2b089a6aca9f5983d513b26afaf20de27e3` passed exact-head cross-platform-independent Python CI in [run 50451491020](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451491020): compile, test suite, private fixture checkout, graph analysis for both PPKX samples, sanitized inventory artifact upload, and manifest validation all passed. Artifact ID `17295106695`, SHA-256 `a9972dfb1ac0c119dc87265165157a3dbbe4a188ed90f39b2a6a95d7ee792aef`; downloaded and checked for name/path/connection-string leakage. Two reports show 4 APRX projects total, 119 CIM parts, 6 maps, 2 layouts, 89 layer objects, 14 standalone tables, 90 data connections, and 301 CIM-part edges, plus 102 package-resource edges. Workspace directory resolution found 88 FileGDB folders in the package. This is aggregate inventory only, not dataset validation or conversion.
- Unified ArcGIS Import PR #5 now includes the graph analyzer, test snapshot, aggregate adapter report, and required package entry. The exact current head is `0bd02e21689c6b4aa7365f51a464470242f54e4c`; PR run `50451713024` is pending. Earlier run `50451674190` is on the previous head and must not be counted. Verify all Windows/Linux/macOS jobs and inspect the Windows `.rgplugin` to confirm both `aprx_reader.py` and `aprx_graph.py` are packaged.
- The previous unified PR #5 exact-head run `50451153571` passed all three platform jobs and produced Windows/Linux/macOS artifacts after fixing the missing reader packaging entry. The Windows artifact was downloaded; it contains 16 entries and `aprx_reader.py`, but not `aprx_graph.py` (which was added afterward). It is not the final graph-enabled artifact.
- Latest published RustGIS release remains v0.11.0 (2026-12-14, tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`), and the user fork `kraroed/RustGIS` main is `507819d5c7eface0b07ef919a7d20544ba0e15d8`. Latest upstream main source reviewed: `opengeos/RustGIS` `95b0b15d517cde16bebb15961b2f10b88a2be331` (2026-12-19). Upstream main adds unreleased native package Add Data support through `crates/engine/src/cmd/packages.rs`; it is absent from v0.11.0 and is not a current plugin dependency. Native project/map/layout/FileGDB models remain the intended target, but plugin docs prohibit replacing the active project; `project.openText` has `Effect::Replaces` and is not a valid plugin host handoff. See `NATIVE_CAPABILITY_AUDIT.md` §1.5 and the 2026-12-19 source-review note.


### Unified PR #5 graph integration exact-head CI refresh — 2026-12-19 06:02Z

The latest unified ArcGIS Import PR #5 head is `41d4a84671edf5639c4f9e9c4980968c90292dcb`. This head includes both APRX runtime modules in the package list, adapter graph-summary integration, graph tests, and corrected source provenance pins. Exact-head cross-platform run [50452014533](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452014533) is queued on Windows, Linux, and macOS. Prior run 50451891115 on head `993977d8174f16bf18c5e9d049d46a2f1a948795` is in progress but predates the latest provenance correction; earlier runs 50451713024 and 50451674190 were cancelled and are not passes. Require all three jobs to complete successfully and inspect the Windows `.rgplugin` for both `aprx_reader.py` and `aprx_graph.py` before offering an install.


### Standalone APRX graph latest exact-head validation — 2026-12-19 06:00Z

Standalone importer PR #3 latest head `ed389ec8fbdcc995d3e135af64634483492a993b` passed exact-head CI in [run 50451778433](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451778433): compilation, all Python tests, private fixture checkout, both real PPKX inspections, graph inventory generation, sanitized artifact upload, and manifest validation. Artifact `17294508854`, SHA-256 `83f66ed699bb7ec00a817133badc53c7bf1a6853ccc0e7c7e1a6c768ca368aef`, was downloaded and checked for project names, fixture filenames, connection strings, local paths, and dataset names; the leak scan passed. New reachability counts: Fixture A has 22/24 CIM parts reachable from 2 CIMGISProject roots (2 unreferenced); Stormwater has 93/95 reachable from 2 roots (2 unreferenced). Both fixture reports show all APRX projects analyzed. These remain structural graph results, not conversion.


### Native FileGDB verification command added to unified PR #5 — 2026-12-19

Unified PR #5 adds a `verify-extracted-data` process-plugin command with a folder picker in the Projects & Data ribbon group. It builds APRX data-source references from the local graph and calls `info.fileLayers` for each distinct in-package FileGDB workspace using the existing `files` permission. The command reports aggregate found/not-found/unverified counts only. It does not add data to the current map. It does not claim actual dataset readability, and feature-dataset references are not marked found from a bare dataset name because the native catalog command does not expose parent paths. It accounts for catalog truncation and non-FileGDB connections.

Latest PR #5 head `9037e35747df1b3b46d99eeaf0469d4fdd060475`; exact-head CI [50452468983](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452468983) is in progress across Windows/Linux/macOS. The added tests mock `host.run`; after CI passes, a real RustGIS v0.11.0 desktop test must still validate the command, actual FileGDB catalog reads, report privacy, and command responsiveness. Do not call the workflow desktop-verified or installation-ready until the final packaged artifact is inspected and tested.


## Native FileGDB verification command — 2026-12-19

Unified ArcGIS Import PR #5 now adds the folder-picker command `verify-extracted-data`, using process-plugin `host.run("info.fileLayers", {"path": ...})` to inspect the FileGDB catalog through RustGIS. It deduplicates workspace/dataset references, uses exact matching, and requires qualified names for feature-dataset references to avoid false positives. The command is exposed in the Projects & Data ribbon group. Synthetic tests cover found, missing, false-positive and qualified feature-dataset cases. Exact current PR head: `9037e35747df1b3b46d99eeaf0469d4fdd060475`; all-platform run [50452468983](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452468983) is in progress. Do not install until exact-head CI passes and a new Windows `.rgplugin` is downloaded and inspected. Desktop command execution, real FileGDB catalog verification, map-layer addition, and project fidelity remain unverified.


## APRX graph and native FileGDB verification — 2026-12-19

- Standalone importer draft PR #3 graph code at d94127f4faaa0ee965bf5d697b5982fb6fe5b691 passed 35 tests in push run 50451573613 and PR run 50451576640. Real private fixtures were extracted, all four APRX files graph-analyzed, and sanitized artifact 17294746972 was downloaded and verified.
- Unified ArcGIS Import PR #5 now vendors aprx_graph.py, adds aggregate graph inventory to Inspect/Extract, and adds verify-extracted-data. That command calls the published RustGIS v0.11.0 info.fileLayers host command, whose FileGDB branch returns native catalog names through rustgis_data::filegdb::list; it does not modify the project. It uses exact dataset names and leaves feature-dataset context unverified when the native catalog exposes only bare table names.
- Current unified PR #5 head is 9037e35747df1b3b46d99eeaf0469d4fdd060475; cross-platform CI run 50452468983 is in progress. Earlier successful package run 50451153571 predates graph/verification additions and is not acceptance evidence for the current head. Require Windows/Linux/macOS success and inspect the Windows .rgplugin for both aprx_reader.py and aprx_graph.py, plus the verification command manifest, before installation.
- No RustGIS installation, live info.fileLayers desktop run, project reconstruction, or conversion acceptance has occurred.


### Corrected unified PR #5 validation head — 2026-12-19

The prior PR head `9037e35747df1b3b46d99eeaf0469d4fdd060475` reached the macOS `Test unified plugin foundation` stage and found one failing assertion in `test_inspect_ppkx_includes_aprx_object_graph_and_filegdb_inventory`: the test incorrectly expected the entire local package inventory report to omit a FileGDB member path. The local package inventory intentionally lists package member paths; only the APRX graph summary/CI sanitized inventory must omit them. The test now scopes redaction assertions to `aprx_inspection` and checks its privacy flags. Corrected current PR #5 head is `bedfc95a02f1a6240076195cf72bc0f6cec1fd60`; exact-head cross-platform run [50452638261](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452638261) is in progress. The earlier failed run is not a passing acceptance result. Continue to require all three platform jobs and inspect the newly produced Windows `.rgplugin` before installation.


### Next reconstruction milestone: per-map native project append — 2026-12-19

The native reconstruction route is now grounded in upstream source: use `schema/fixtures/empty.rgis` as the minimal native project template; generate one map skeleton per CIMMap; invoke `map.import` to append it and make it active; then call `layer.addData` with the exact extracted `.gdb` directory as `path` and the exact dataset name as `layer`. The native package reader can reuse an already-extracted folder and add several datasets in one command/undo step. This is preferable to trying to replace the active project or duplicating FileGDB readers. Before implementation, define/test CIMMap-to-layer reference ordering, feature-dataset path encoding, standalone-table handling, map CRS/camera and visibility transfer, and rollback behavior if a per-map layer batch fails. Source review only; no `.rgis` skeleton or desktop handoff has been tested yet.


### Bounded native FileGDB verification command — latest unified head 2026-12-19

Unified PR #5 adds a phone-friendly `verify-extracted-data` command with an extracted-folder picker, surfaced in Projects & Data. It uses `host.run("info.fileLayers")` for distinct in-package FileGDB workspaces, checks dataset catalog names without modifying the active project, avoids false positives for feature-dataset references, and reports paths/names only as aggregate counts. The command caps catalog calls at 64 per run; remaining workspaces are explicitly reported as skipped/unverified so the 120-second desktop command limit cannot be consumed by an unbounded number of FileGDBs. Tests cover exact feature-dataset matches, ambiguous bare-name matches, missing datasets, report redaction, and the 64-workspace cap.

Latest unified PR #5 head `ba16550fcaf2045caa7709d58d9e277b5fb59c99`; exact-head cross-platform CI [50452872861](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452872861) is in progress. Earlier runs were cancelled during rapid iteration and do not count as passes. After CI passes, inspect the Windows `.rgplugin` for both APRX runtime modules and the verification command, then perform a RustGIS v0.11.0 desktop test. No desktop test has been run yet.


## Unified APRX graph and data-source verification package — 2026-12-19

Unified ArcGIS Import PR #5 exact head ba16550fcaf2045caa7709d58d9e277b5fb59c99 passed all three platform jobs in run 50452878790. The Windows artifact 17295516504 was downloaded and verified: inner .rgplugin SHA-256 15611e05b58db0fc1205316e12adfdbbec70924f8a52c7245fd03647319a847f; 1,653,245 bytes; 17 entries. It contains the APRX reader, graph analyzer, package adapter, top-level command handler, and plugin manifest with support-summary and verify-extracted-data commands. All 12 packaged Python files compile. The manifest requires RustGIS 0.11.0 and only files permission.

This exact run covers the graph and source-verification additions; earlier package run 50451153571 predates them. The verification command is read-only and uses the published v0.11.0 info.fileLayers API. Its CI host is mocked; live desktop catalog matches remain unverified. No RustGIS installation or conversion acceptance has occurred. Keep PR #5 draft.


### FileGDB verification paging and native addData path correction — 2026-12-19

Unified PR #5 now supports 64-workspace verification batches: the command accepts `workspace_offset`, reports `workspace_catalog_next_offset`, and marks unselected workspaces unverified. Each run's counts are batch-local. Current PR head `e483df3ccc7c365ea4ec3999a67153bd8fef0065` is queued/in progress in exact-head all-platform CI [50453176801](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453176801). The preceding code head `ba16550fcaf2045caa7709d58d9e277b5fb59c99` passed Windows/Linux/macOS in [50452878790](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452878790); its Windows artifact was verified but does not include the newer paging change.

Corrected native handoff semantics: use `layer.addData` with the extracted `.gdb` directory and exact dataset name in `layer` to route through `filegdb::read_dir(path, layer)`. The package branch expects the original `.ppkx` and RustGIS's own Packages folder, not an arbitrary plugin-extracted folder. Current FileGDB selection is by bare dataset name, not feature-dataset parent; duplicate names under different feature datasets cannot be safely distinguished. See `NATIVE_CAPABILITY_AUDIT.md` §1.7 correction.


### Final graph-enabled unified plugin artifact — CI passed (2026-12-19)

Unified ArcGIS Import code head `ba16550fcaf2045caa7709d58d9e277b5fb59c99` passed Windows, Linux, and macOS in [run 50452878790](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50452878790). Windows artifact `17295516504` was downloaded and inspected. Inner `.rgplugin` SHA-256: `15611e05b58db0fc1205316e12adfdbbec70924f8a52c7245fd03647319a847f`; 17 archive entries. Verified both `aprx_reader.py` and `aprx_graph.py`, adapter, Windows style/layout binaries, manifest `verify-extracted-data` command and folder form, and `files`-only permission. All 12 packaged Python sources compile. No ArcPy/Esri imports. This is a test build, not a release. No RustGIS desktop installation or real catalog validation has been performed.


## FileGDB verification batching — 2026-12-19

Unified ArcGIS Import PR #5 adds an optional workspace_offset command parameter. The native catalog verification command now processes at most 64 distinct workspaces per run and returns workspace_catalog_next_offset so the user can run later batches without repeatedly checking only the first 64. It reports the number of workspaces not checked in the current invocation and explicitly states that reports are independent. Regression tests cover offset 0, offset 64, and invalid offsets.

- Current PR #5 head: 0d4f1f696bcad04c060cad8cb3e40c53c5f9b91c.
- Exact-head PR CI: [run 50453286837](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453286837), in progress at documentation time.
- Previous head ba16550fcaf2045caa7709d58d9e277b5fb59c99 passed Windows/Linux/macOS in run 50452878790; Windows artifact 17295516504 was downloaded and inspected. This evidence does not cover the batching changes.
- Await current exact-head all-platform pass and inspect new Windows artifact. No desktop installation or real catalog read is claimed.


### Standalone APRX graph artifact latest PR-run verification — 2026-12-19

The latest standalone graph code head `d94127f4faaa0ee965bf5d697b5982fb6fe5b691` passed 35 tests and real-fixture graph inventory in [PR run 50451576640](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50451576640). Artifact `17294802863`, SHA-256 `d2766cdf25877cf321361a87fb3736087a84a72c21acee7e91fbe5c904062faa`, was downloaded and inspected. It contains exactly two sanitized JSON files (`fixture_1.inventory.json`, `fixture_2.inventory.json`) and the privacy scan found no fixture/project names, workspace paths, connection strings, dataset names, raw CIM, or local paths. Aggregate graph results match the previously recorded counts: 22/24 and 93/95 parts reachable from the two CIMGISProject roots in each package respectively. This remains structural/dependency inventory, not project conversion.


## Batched FileGDB verification CI gate — 2026-12-19

Unified ArcGIS Import PR #5 now supports deterministic 64-workspace verification batches using workspace_offset and workspace_catalog_next_offset. Regression tests cover the initial batch, a subsequent batch, and malformed offsets. README and PROTOTYPE_STATUS describe the repeat-run workflow and the fact that batch reports are independent. Exact PR head 42a6c5d999b1d5707a2e708931e77c39391ef920 is running [CI 50453347326](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453347326): Linux helper protocol passed; Windows and macOS helper protocol jobs were still in progress at the time of this update. Previous successful artifact ba16550fcaf2045caa7709d58d9e277b5fb59c99 does not contain the batching change. Do not install or offer it as the updated build. Require exact-head all-platform success and inspect the Windows artifact before installation.


### Documentation-aligned exact PR head — 2026-12-19

Unified ArcGIS Import PR #5 code head `42a6c5d999b1d5707a2e708931e77c39391ef920` passed all three platforms in [run 50453347326](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453347326). Its Windows artifact `17295712420` was downloaded and inspected: inner `.rgplugin` SHA-256 `cd8b013ef75c779078fa5047d208a87219d5652ee8626f73f37200d356c80a8e`, 17 entries, both APRX modules, batch-offset command form, and 12 packaged Python files compile. README, PROTOTYPE_STATUS, and SOURCE_PROVENANCE were then updated in PR head `a7012f95d0f7efbcdde378cb280ed35bef89e5a5` (documentation only). Exact-head CI is rerunning in [50453736831](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453736831). The inspected 42a6 artifact includes the same code as the documentation-only successor; nevertheless, wait for the exact latest-head gate before treating the PR as ready. No desktop install or live catalog query is claimed.


### Standalone APRX map-layer reference milestone — 2026-12-19

Standalone importer PR #3 head `2d7b772332326836f90c68cbf8265fef0d884207` passed exact-head CI [50453795254](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50453795254). It now emits ordered top-level CIMMap layer references with unique resolved layer-object pointers and data-source indexes. Sanitized artifact `17296370022`, SHA-256 `dda2a6df95fa36489eeaf85d96b3b36e55076ccf3ef950a50a414d6fe51f5c32`, was downloaded and checked for name/path leakage. Real-fixture aggregate: 12/12 map-layer refs resolved in fixture 1; 26/26 in fixture 2. This does not yet map nested group-layer children or standalone tables to maps. Port this helper and aggregate counts to unified PR #5 before project reconstruction.


### Duplicate-safe batched verification exact code-head result — 2026-12-19

Unified PR #5 code head `e5eb62cc114fd285bc2288405438a8728e1a273e` passed all three platforms in [run 50453948232](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453948232). Windows artifact `17295628539` was downloaded and inspected: inner `.rgplugin` SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`, 17 entries, both APRX modules, batch-offset command, all 12 packaged Python sources compile. The verification command now reports batch-local results and classifies duplicate dataset names as ambiguous/unverified. PR head `30aa17622ae485c24df0f3b28611b22f128788f4` contains documentation/provenance updates only; exact-head CI rerun is pending. No RustGIS desktop install or live catalog execution is claimed.


### Ambiguity-aware verifier test build — 2026-12-19

Unified ArcGIS Import PR #5 code head `e5eb62cc114fd285bc2288405438a8728e1a273e` passed exact-head [run 50453948232](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50453948232), with Windows/Linux/macOS success; each platform ran 13 helper tests and 24 unified plugin tests. Windows artifact `17295628539` was downloaded and inspected. Outer ZIP SHA-256 `540a4de47e0a818839a6c409d330a514d2d78f6b58a3fb7849c90b35601288cb`; inner `.rgplugin` SHA-256 `b70635c2942dc8ed1712a295a190d45ed0aec357ffd8f1746df2242d7bf12489`. It has 17 entries, both APRX modules, adapter, batch/ambiguity-aware verifier, manifest command, and 12/12 Python sources compile. Latest branch head `4f3eefbbfeae8291a3d5388ddbc3be4f6ee8a5ee` contains documentation-only updates and is undergoing exact-head PR run 50454291853; the tested code is unchanged. No RustGIS installation or live FileGDB catalog call has occurred.


### Unified APRX map/layer/table graph port — 2026-12-19

Ported the standalone graph implementation from `kraroed/rustgis-arcgis-project-importer` PR #3 head `107b0348cb6551d024c2d2c5ebed7104a3486227` into unified ArcGIS Import PR #5. Code commit `a0756e8b11d5529c6d43a87393d91124458727ba`; regression-test commit `b5e134fc3bc151b83a5cd180c9b7ff7828c95df4`. The port adds ordered CIMMap layer references, nested CIMGroupLayer/CIMSubtypeGroupLayer child resolution, inline child objects, parent/order paths, source-index links, and owning-map standalone-table references. Sanitized aggregate summaries include counts/statuses only.

Exact unified PR CI run `50454347341` on head `b5e134fc3bc151b83a5cd180c9b7ff7828c95df4` was queued/in progress at documentation time. Require Windows/Linux/macOS pass, then inspect Windows artifact for both APRX modules and verify all packaged Python sources compile. The previous batch-enabled artifact is not this graph-port build. No RustGIS desktop test or conversion acceptance has occurred.


### Nested map-layer graph coverage — 2026-12-19 (supersedes earlier reference counts)

Standalone importer PR #3 now includes nested group/subtype layer relationships and ordered layer paths. Exact head `fb1dbf2cda618a0748cbb2bad09ae5037414166c` passed [PR run 50454373679](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454373679): 37 tests passed. Sanitized artifact `17296226378` was downloaded and inspected (SHA-256 `77756ad2604f6012c16adfc92718345988e2e1fc09ebefeb08d94ddf5e9cd6d1`); it contains only the two aggregate JSON reports and privacy flags confirm no project/item names, member/workspace paths, connection strings, dataset names or raw CIM.

Updated map-layer reference totals include nested group members and therefore supersede the earlier direct-only counts: fixture 1 has 12 resolved map-layer references; fixture 2 has 72 resolved map-layer references (including nested group/subtype members). Both have zero unresolved map-layer references. Fixture 2 still has 14 standalone table objects, but no map-table references were observed in the sanitized summary. This is graph resolution only; data loading and conversion remain unverified.


### Standalone-table reference resolution corrected — 2026-12-19

A cross-platform regression exposed a case-sensitive property-path mismatch in `CIMMap.standaloneTables`. The analyzer now selects the exact property spelling present in the CIM object and uses that same spelling when looking up its indexed CIMPATH edge. This corrected the earlier aggregate result: fixture 2 does contain **14 map standalone-table references, all 14 resolved** to their corresponding `CIMStandaloneTable` objects; fixture 1 has none. Fixture 2 also has 72/72 resolved map-layer references, including 46 nested group/subtype references; fixture 1 has 12/12 direct references. The prior statement that no map-table references were observed is superseded.

Standalone importer PR #3 exact head `e62338a6cd7eb084f8f94b773737ec7babf2a8fd` passed 37 tests in [run 50454650630](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454650630). Sanitized artifact `17295928050` was downloaded and inspected (SHA-256 `961672ffeee5ecb530ca656164d4dd8687d27047cfe983fa57d6c40a153d3cfc`); it contains only the two aggregate JSON reports and privacy flags are all false for names/paths/connections/raw CIM. The unified plugin has the same property-path correction on its current PR #5 head; exact-head cross-platform CI is pending. This remains relationship analysis, not successful table loading or project conversion.


### Standalone-table pointer regression and correction — 2026-12-19

Unified graph-port run `50454347341` exposed a test failure on Linux and macOS: 49 passed, 1 failed in `test_graph_resolves_nested_group_layers_and_map_standalone_tables`. Root cause: the map table collection's source-object key spelling and generated object path were not guaranteed to match. The code now selects the existing `standaloneTables` or lowercase property key and uses that same key in the pointer path. Standalone importer test run `50454565627` passed (7 tests). Unified PR #5 head `a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27` is running exact-head CI `50454637261`; all three platforms were still in the converter-build step at this update. Await all platform results and inspect the Windows artifact. Do not treat failed run `50454347341` as a pass.

## APRX nested layer/table graph — latest evidence (2026-12-19)

Standalone importer PR #3 exact head e62338a6cd7eb084f8f94b773737ec7babf2a8fd passed run 50454656435: 37 tests passed; artifact 17296625445 was downloaded and privacy-checked. Fixture 1 has 12 resolved map-layer references (all top-level) and 0 map-owned tables. Fixture 2 has 72 resolved map-layer references (26 top-level, 46 nested) and 14 resolved map-owned standalone-table references. All map references are reachable from project roots. This supersedes the earlier direct-only layer counts and the previous zero map-table observation.

Unified PR #5 has ported the nested layer/table graph. Current head a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27 is under cross-platform CI run 50454637261; Windows/Linux/macOS are active. Prior run 50454347341 was cancelled and does not count. Await the exact current run and inspect the Windows .rgplugin before installation. No desktop catalog call, data loading, map reconstruction, or conversion fidelity is claimed.


### Nested map-layer and standalone-table graph milestone — 2026-12-19

Standalone importer PR #3 code head `e62338a6cd7eb084f8f94b773737ec7babf2a8fd` passed [CI run 50454656435](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50454656435). Sanitized artifact `17296625445`, SHA-256 `31766f8de9b889f28f03d6a3362c05c4ab35fdbe8f2d86fec6e6ce2544403808`, was downloaded and inspected. Fixture 2 now has 72/72 resolved map-layer references (26 top-level + 46 nested) and 14/14 resolved standalone-table references. Fixture 1 has 12/12 resolved map-layer references. Unified PR #5 has ported graph/tests; its synthetic standalone-table test found a property-path casing issue, now patched at unified head `a1d9b5146104ab3b5282e80ff3ddb8faf3d77d27`. Exact-head all-platform CI [50454637261](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454637261) is in progress; do not count it as a pass yet.


### Nested APRX map-layer and standalone-table relationship graph — 2026-12-19

Standalone importer draft PR #3 now resolves ordered top-level and nested CIMGroupLayer/CIMSubtypeGroupLayer references, parent/depth/order paths, per-layer data-source indexes, and map-owned standalone-table references. Exact PR head e62338a6cd7eb084f8f94b773737ec7babf2a8fd passed 37 tests in run 50454656435. Sanitized artifact 17296625445 was downloaded and inspected; it contains only two aggregate JSON inventories and no project/item names, member/workspace paths, connection strings, dataset names, or raw CIM.

Real-fixture results: fixture 1 has 12 top-level map-layer references, all resolved and reachable, with no standalone tables. Fixture 2 has 26 top-level plus 46 nested map-layer references (72 total), all resolved and reachable, plus 14 standalone-table references, all resolved and reachable. Fixture 2 has 75 layer objects; three are not represented in the resolved map-layer reference tree and are not assumed unused. This proves structural membership only; it does not verify feature data loading, geometry/fields, rendering, or project fidelity. The unified plugin port and aggregate report integration remain separate acceptance gates.


### Unified plugin CIM relationship fix — exact-head cross-platform build verified (2026-12-19)

The unified ArcGIS Import plugin now uses the exact CIM `standaloneTables` property spelling when constructing its graph reference path, matching the standalone source fix. This resolves the earlier false-unresolved table reference case. Unified PR #5 head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed Windows/Linux/macOS in [run 50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672); each platform ran 13 helper tests and 24 unified tests. Windows artifact `17296630917` was downloaded and inspected: outer ZIP SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`. It contains 17 entries, both APRX modules, the graph adapter, batch/ambiguity-aware verifier, and the `verify-extracted-data` command with `files`-only permission; all 12 Python files compile. The build is ready for manual RustGIS v0.11.0 installation testing. No desktop installation, live catalog call, map/table loading, project reconstruction, or conversion fidelity is claimed.


## Ordered APRX graph and unified test artifact — 2026-12-19

- Unified PR #5 current head `ef5d179f9521dcab5500ecb3f079deba8d74024e` passed Windows, Linux, and macOS in [run 50454866672](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50454866672). Each platform ran 13 helper protocol tests and 24 unified plugin tests; all three package artifacts uploaded.
- Windows artifact `17296630917` downloaded and inspected. Outer ZIP SHA-256 `567157c35a72c95806b63fc349c64a9c85d1c9af9362908ef0b9f0c0d6397508`; inner `.rgplugin` SHA-256 `a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1`. It contains 17 entries, including both APRX runtime modules, package adapter, `main.py`, `plugin.json`, and both Windows converter binaries. All 12 packaged Python files compile. This does not prove desktop installation or live data validation.
- The ordered graph and `CIMMap.standaloneTables` spelling correction are in the current branch. Real private fixture results: 12/12 and 72/72 map-layer references, plus 14/14 standalone-table references in fixture 2.
- Re-audited latest RustGIS main `507819d5c7eface0b07ef919a7d20544ba0e15d8` against published v0.11.0. Native `map.new`, `map.remove`, `map.save`, `map.import`, `layer.addData`, `style.import`, and `layout.import` remain available. Upstream FileGDB catalog listing is now capped at 512 entries and reports `leftOut`; the current plugin verifier recognizes `leftOut` and returns unverified rather than false missing results. No runtime API change to the command names used by the plugin was found in this review.
- Next: manual installation on RustGIS v0.11.0, then real native FileGDB catalog verification, then implement the isolated temporary-map reconstruction workflow. Keep PR #5 draft; no merge or release without user approval.

## Unified APRX nested graph port — exact-head pass (2026-12-19)

Unified ArcGIS Import PR #5 code head ef5d179f9521dcab5500ecb3f079deba8d74024e passed all Windows, Linux, and macOS jobs in run 50454866672. All platforms completed 13 helper protocol tests and 24 unified plugin tests, built their packages, and uploaded artifacts. Windows artifact 17296630917 was downloaded and inspected; inner .rgplugin SHA-256 a4199d8112c845486d41aa4767edacc476c2d4ecfe9acd6b3d1d9461db98ebf1, 1,656,462 bytes. It contains both APRX modules, the graph adapter, batch/ambiguity-aware verifier, and manifest; all 12 packaged Python files compile. Manifest minimum RustGIS version is 0.11.0 and it requests only files permission. Current PR head c9cff64e is a documentation-only continuation after the tested code head. Keep draft; no merge/release.

The unified package adapter now exposes top-level/nested map-layer counts, map-owned standalone-table counts, reachability, and resolved/unresolved status counts in Inspect/Extract reports. Standalone source evidence: fixture 1 has 12/12 resolved map-layer refs and 0 map-table refs; fixture 2 has 72/72 resolved map-layer refs (26 top-level + 46 nested) and 14/14 resolved map-owned table refs. No RustGIS desktop installation, live catalog verification, map creation, or data loading has been performed.


### Unified aggregate APRX relationship report — 2026-12-19

Unified ArcGIS Import PR #5 now exposes aggregate map/layer/table relationship results in the Inspect/Extract report. The adapter publishes top-level/nested map-layer counts, map-owned standalone-table counts, reachability, and resolved/unresolved status counts. The raw graph, object names, dataset names, member/workspace paths, connection strings and raw CIM remain internal. It marks inspection partial when map-layer or table references are unresolved.

Code head 4254d297cfe9a11ad614e7e5129122da17edf733 passed Windows/Linux/macOS in run 50455195467; each platform passed 13 helper-protocol tests and 25 unified plugin tests. Windows artifact 17296348265 was downloaded and inspected: outer ZIP SHA-256 471d1a813fab2c9210f5f93580a10864d60baa8b9d6e30fbfafd1b4d277ef67a; inner .rgplugin SHA-256 b47941817bb73bca3da6b3c3ef31f39e01916e6263fdedc8d04228e3254809aa. It contains both APRX modules, the aggregate adapter, batch/ambiguity-aware verifier, and Windows converter binaries; all packaged Python files compile. This is an installable test artifact, not a release.

The next milestone is native map/layer/table reconstruction using RustGIS v0.11.0 append-only APIs. No RustGIS desktop installation, live native catalog read, feature loading, project reconstruction, or conversion fidelity has yet been validated. Keep PRs draft; do not merge or release without explicit approval.

## APRX import-plan and FileGDB selector audit — 2026-12-19

Standalone importer PR #3 exact head 72213ccf273ccfc1e20cad4e6bc4b5aeb851db8f passed [run 50455758875](https://github.com/kraroed/rustgis-arcgis-project-importer/actions/runs/50455758875): 41 tests passed; private fixtures checked out; all four APRX variants graph-analyzed and import-planned; sanitized artifact 17296521913 downloaded and privacy-checked. Fixture 1: 4 eligible feature layers and 8 layer objects without supported sources. Fixture 2: 72 layer-tree nodes (12 groups), 2 immediately eligible feature layers, 52 catalog-verification-required feature-dataset sources, 2 no-source nodes, 4 unsupported layer types, and 14 eligible standalone tables.

Native source audit of v0.11.0 crates/data/src/filegdb.rs: filegdb::layers lists bare names from the full catalog; filegdb::read filters by bare name and loads every matching entry. The safe policy is unique bare-name match + complete catalog = found, duplicate names = ambiguous/unverified, leftOut/truncated catalog = unverified, qualified-only name = not found for the native selector. Unified PR #5 implements this policy at current head 4b8fabccf5ed7a080e028914a03d3571343b64cb; exact-head cross-platform CI run 50455727258 is active. Previous exact-code pass ef5d179f in run 50454866672 remains the latest accepted unified build until this newer verifier head passes.


### Exact-head PR #5 CI and session-start evidence refresh — 2026-12-19

Unified ArcGIS Import PR #5 head `79773a130ff450fa97ae93e280067d8a2be6f866` passed [run 50514430193](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50514430193): Windows, macOS, and Linux jobs completed successfully, including converter builds, helper protocol tests, preserved package importer tests, unified plugin tests, and platform `.rgplugin` packaging. Windows artifact `17320142519`, macOS artifact `17320730473`, and Linux artifact `17319914675` were uploaded. The private fixture checkout was skipped on all three platforms because `ARCGIS_FIXTURES_TOKEN` is not configured; no real-fixture CI acceptance is claimed. This run validates the exact branch head and packaging pipeline, not RustGIS installation, explicit full Extract, dataset readability, project reconstruction, or visual fidelity. PR #5 remains draft.

Master governance validations for the documentation commits all passed: [50514452178](https://github.com/kraroed/rustgis-arcgis-interoperability-suite/actions/runs/50514452178) on `d22356744505dd5afa516fb32496e32f975b27c3`, [50514456508](https://github.com/kraroed/rustgis-arcgis-interoperability-suite/actions/runs/50514456508) on `289fee7b10012e83e12aca2cbedb9875fb991ee6`, and [50514460643](https://github.com/kraroed/rustgis-arcgis-interoperability-suite/actions/runs/50514460643) on `62b79fd37f6f05b232e63a02896c144b2b850d02`. The three recorded validations passed. A subsequent source-compatibility documentation refresh advanced master `main` to `10fbd91a3ac58440308428d21d912b4e624d0ec9`; its governance validation [50515003196](https://github.com/kraroed/rustgis-arcgis-interoperability-suite/actions/runs/50515003196) was queued at the latest check.

## Real-package Import workflow extraction failure — 2026-12-19

The user tested the two-input **Import ArcGIS Project Package** workflow with `Make_a_layout.ppkx` and an empty destination. It failed with `Package path escapes destination: p20/make_a_layout.gdb/a00000001.gdbindexes`. This is the full import/extraction workflow, not the previously accepted Inspect action. The user's UI exposes two required fields (PPKX path and empty destination); do not ask them to find a separate Extract action.

Unified importer fix commits: `719d9c804c043e1d0134775060c9f7676f9517ba` updates destination containment checks to use resolved paths with platform-native `normcase/commonpath`; `2449ff35ac8d984334800952d9380fec571e8127` adds a synthetic 7-Zip nested FileGDB `.gdbindexes` regression. This preserves fail-closed behavior for different roots/drives and does not weaken archive traversal, symlink, junction, collision, special-member, or size protections. The precise platform-specific cause of the false rejection is not yet proven. Exact-head cross-platform CI, Windows artifact inspection, and a user retest remain pending. Private-fixture CI remains unavailable until `ARCGIS_FIXTURES_TOKEN` is configured.

Inspect desktop acceptance remains passed for `Make_a_layout.ppkx` (113 resource files reported). It does not imply extraction, dataset readability, native project reconstruction, or fidelity acceptance.

### Nested FileGDB extraction containment fix — exact-head verification — 2026-12-19

Unified importer PR #5 exact head `fc978eb8122a2d78876aed71a17e05439e3591ed` passed Windows, Linux, and macOS in [run 50515653750](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50515653750). Preserved package importer tests: 59 passed per platform with one expected duplicate-member warning. Unified plugin foundation: 50 passed and one private-fixture inspection test skipped per platform. Helper protocol: 13 tests per platform; Windows passed all, Linux/macOS each skipped five platform-specific fixtures. Private fixture checkout was skipped because `ARCGIS_FIXTURES_TOKEN` is not configured, so this is not private real-package CI acceptance.

Windows artifact `17320737246` was downloaded and inspected: outer and inner ZIP integrity passed; 20 plugin entries; `plugin.json`, requirements, 15 Python modules, and both Windows converter binaries present; all 15 Python modules compile. Inner `.rgplugin` SHA-256 `8902df451b25cded04c95fe3e6a551a23e206bab0bad6143382a15779a00af3e`. Manifest targets RustGIS `0.11.0` and requests `files` permission only. The artifact is structurally verified but not desktop-installed or real-fixture-tested.

The Windows artifact is ready for the user's retest of the same two-input **Import ArcGIS Project Package** workflow with `Make_a_layout.ppkx` and a newly empty destination. Inspect acceptance remains distinct and already passed (113 resource files reported). Successful extraction must be followed by a destination-content check and separate dataset-readability verification. PR #5 remains draft; no full project reconstruction or fidelity acceptance is claimed.


### Follow-up PPKX thumbnail containment correction — 2026-12-19

The user's desktop retest failed on the valid relative package member `esriinfo/thumbnail/thumbnail.png`. Source review found a residual `Path.parents` check after 7-Zip parent-directory creation; the earlier change had migrated only the pre-creation containment check. Commit `17b42f3ade195a97167f5932f98a9851fcbbbcd1` replaces that remaining comparison with the resolved `normcase/commonpath` helper. The ZIP writer now also rechecks resolved containment after creating parent directories. Regression tests for the exact thumbnail member were added in `7dbdfdc79088bc186fdb8ffe6a82094b511541a3`, covering both ZIP and 7-Zip. Existing archive preflight and safety limits remain unchanged.

| Repository / PR | Commit | Run | State | Blocker / next action |
|---|---|---|---|---|
| Unified ArcGIS Import PR #5 | `7dbdfdc79088bc186fdb8ffe6a82094b511541a3` | [50516608253](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50516608253), [50516605595](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50516605595) | Queued at documentation update | Await exact-head Windows/Linux/macOS results; inspect fresh Windows artifact; then user repeats the same two-input Import workflow. PR remains draft. Private fixture CI still requires `ARCGIS_FIXTURES_TOKEN`. |


### Follow-up PPKX containment fix — CI and Windows artifact verified — 2026-12-19

Regression-test commit `7dbdfdc79088bc186fdb8ffe6a82094b511541a3` passed Windows/Linux/macOS in [run 50516605595](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50516605595). Windows preserved package importer: 61 passed, one expected duplicate-member warning. Windows plugin foundation: 50 passed, one skipped private fixture inspection. Windows helper protocol: 13 tests, five POSIX-only skips; Windows process-tree tests passed. Converter builds and packaging passed on all three platforms. Private fixture checkout remains skipped because `ARCGIS_FIXTURES_TOKEN` is unset.

Windows artifact `17320853753` was downloaded and inspected. Outer ZIP SHA-256 `ed31c6470cc48416d7ceaf2853693896b17eb891bc842a59a9eee8c48230636e`; inner `.rgplugin` SHA-256 `d1126d0029c48cbdddc09948b290823ccaebe88770949e12d61a49254474e93b`. Both integrity checks passed; inner archive contains 20 entries and all 15 Python modules compile. The manifest targets RustGIS 0.11.0, process ABI 1, and only the `files` permission.

| Gate | Evidence | State | Next action |
|---|---|---|---|
| Regression-test code CI | [50516605595](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50516605595) | Passed Windows/Linux/macOS | Preserve result |
| Windows artifact | ID `17320853753`, hashes recorded above | Downloaded and integrity/structure checked | User desktop install and retest |
| Private real-fixture CI | `ARCGIS_FIXTURES_TOKEN` absent | Skipped, not accepted | Configure secret and run |
| Desktop PPKX extraction | User's prior failure was on `esriinfo/thumbnail/thumbnail.png` | Pending | Retest same two-input Import action with fresh empty destination |
| FileGDB dataset verification | Not yet run on successful extraction | Pending | Run **Verify Extracted Project Data** after extraction |
| Native project reconstruction/fidelity | Not implemented/accepted | Pending | Separate later milestones |

PR #5 remains draft. Do not claim that the artifact's structural checks prove real PPKX extraction, dataset readability, or native project reconstruction.


## PPKX extraction retest update — 2026-12-19

The user installed the corrected Windows `.rgplugin` and repeated the two-input Import ArcGIS Project Package workflow with `Make_a_layout.ppkx`. The attempt progressed beyond the earlier `esriinfo/thumbnail/thumbnail.png` failure but failed at `p20/make_a_layout.gdb/a00000001.TablesByName.atx` with `Package path escapes destination`. This remains a real-package extraction failure. Synthetic Windows tests for the thumbnail and nested FileGDB member paths are not sufficient evidence for this package. The next engineering gate is to isolate the exact containment check and reproduce the real 7-Zip/FileGDB path behavior while retaining all archive safety checks. PR #5 stays draft; no extraction or project-import acceptance is claimed.


### PPKX 7-Zip writer concurrency diagnostic — 2026-12-19

py7zr 1.1.4's WriterFactory API may invoke create on worker threads. The importer now serializes path containment validation, parent-directory creation, file opening, and bookkeeping under a dedicated path lock; byte-budget accounting remains under its separate lock. A concurrent nested FileGDB writer regression covers multiple members sharing a parent. Containment errors now report the phase (before or after directory creation) without exposing absolute destination paths.

This closes a documented thread-safety gap but does not prove it caused the real-package Windows failure. Exact-head cross-platform CI is running for cdcc3536bfce9091f83af81c55f76d4e455576e6; the Windows artifact is not yet inspected and the private real-fixture workflow remains skipped without ARCGIS_FIXTURES_TOKEN. Do not send a new artifact for desktop retest until exact-head CI and artifact integrity/manifest checks pass. If the phase-specific error persists on the real package, investigate Windows path canonicalization/reparse-point behavior and the precise py7zr member path before any further containment change.


### PPKX validation gate results — 2026-12-19

Exact-head CI [50518091190](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50518091190) passed on Windows, Linux, and macOS at `3c59723b92c1eec156c28cff59bf055990335ab8`. Package importer tests report 62 passed and one warning on each platform; unified plugin foundation suites completed successfully. The private real-PPKX test was skipped because the fixture token is unavailable and remains unaccepted. Windows artifact `17321648351` was downloaded and inspected: outer SHA-256 matches GitHub's digest, inner `.rgplugin` ZIP integrity passes, 20 entries are present, all 15 Python modules compile, and the manifest reports ArcGIS Import 0.1.0, minimum RustGIS 0.11.0, process ABI 1, and file-only permissions. This closes only the CI and artifact gates. The next acceptance criterion is a user desktop retest of the same two-input Import ArcGIS Project Package action with `Make_a_layout.ppkx` and a newly empty destination. If it fails, capture the new pre-/post-parent-creation containment diagnostic. If it succeeds, inspect extracted resources and separately verify FileGDB readability. Keep PR #5 draft; do not claim native project reconstruction or fidelity.


### Successful real-package PPKX extraction retest — 2026-12-19

The user confirmed that the Windows artifact built from code commit `3c59723b92c1eec156c28cff59bf055990335ab8` successfully completed the same two-input **Import ArcGIS Project Package** workflow with `Make_a_layout.ppkx` and a newly empty destination. Exact user-reported result: `Completed — Extracted 113 resource file(s)`. This closes the real-package extraction desktop gate for this fixture. The absolute local destination path is intentionally omitted from repository documentation.

The next gate is **Verify Extracted Project Data** in RustGIS v0.11.0 against the extracted resource tree. Record the exact aggregate verifier result, workspace batches checked/remaining, and any ambiguous, missing, or unreadable datasets. Extraction does not prove feature-row/geometry validity, native project reconstruction, or visual fidelity.

Docs-only PR run [50520990949](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50520990949) completed successfully at head `e7725661680439deed058199c9ccb0f4ba3685e6`; Windows, Linux, and macOS helper-protocol jobs passed and artifacts were produced. The user's successful extraction used the separately inspected Windows artifact from code commit `3c59723b92c1eec156c28cff59bf055990335ab8`; later commits were documentation-only. Private-fixture CI remains skipped because `ARCGIS_FIXTURES_TOKEN` is unavailable. PR #5 remains draft.


### PPKX FileGDB catalogue verification accepted — 2026-12-19

Following the successful real-package extraction (113 resource files), the user ran **Verify Extracted Project Data**. The reported result was `status: verified`: both embedded APRX documents readable (2/2); both FileGDB workspace catalogues read (2/2); all four package dataset references resolved and found (4/4); zero unsupported APRX documents, skipped/remaining/failed/truncated workspaces, unresolved FileGDB connections, missing/unverified/ambiguous datasets, or non-FileGDB connections. The check used RustGIS `info.fileLayers` (native FileGDB reader with supported GDAL fallback), batch offset 0 and limit 64. The privacy summary confirmed that project names, workspace paths, dataset names, connection strings, and raw CIM were excluded.

This closes the package's read-only **catalog-name verification** gate. It does not load data into map layers or validate feature rows, geometry, fields, reconstructed project structure, or visual fidelity. Next milestone: implement and test non-destructive native data loading and project reconstruction against published RustGIS v0.11.0 capabilities. Ambiguous or unsupported references must be reported, never guessed. PR #5 remains draft; do not conflate successful extraction/catalogue verification with full import acceptance.


## APRX reconstruction design work — 2026-12-19

The design-only artifact `NATIVE_APRX_RECONSTRUCTION_DESIGN.md` was added to the unified importer branch. It does not alter the runtime code tested by the preceding code-head CI, but a new documentation commit may trigger a new workflow and must be checked before relying on current PR-tip status.

| Repository / PR | Commit at review | Run | State | Blocker / next action |
|---|---|---|---|---|
| Unified ArcGIS Import PR #5 | `ebf4e3754c3beed6fff8a99634da0cabb10f3bf7` | [50555410372](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50555410372) | In progress at review | Check all Windows/Linux/macOS jobs and artifact packaging. Private fixture checkout was skipped because `ARCGIS_FIXTURES_TOKEN` was unavailable; this is not real-fixture CI coverage. The documentation-only design commit that follows requires its own exact-head check if CI is triggered. |
| Unified ArcGIS Import PR #5 — preceding docs run | `678f811accfe503e92abb0bb74bdfe5f914017da` | [50555205852](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50555205852) | Cancelled | Platform jobs had completed successfully before cancellation; do not describe the overall run as passed. Private fixture checkout was skipped. Prefer the newer exact-head run. |

The next implementation work is independent of the pending documentation CI: strengthen the pure plan/schedule contract, then build a fake-host adapter with deterministic fault injection. Do not enable real `host.run` mutations until those tests pass. Keep PR #5 draft.


### Latest APRX design documentation head — 2026-12-19

PR #5 remains open/draft at `55794cf0a6280c67ec64ae83d540da848e953f0f`. This latest commit updates the importer README only. No workflow run for this exact head was visible at the last query. Run [50555603527](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50555603527) is queued for the preceding head `741bfc4ec70c10e89565bd41d80cbaebc54cf7a9`; it must not be labelled exact-head verification of `55794cf`. Runs 50555410372 and 50555573758 were cancelled as newer workflow runs superseded them. Recheck Actions before relying on the pending run; if the exact latest head remains without a run, arrange a fresh CI trigger through GitHub.


**Final documentation tip at this review:** The latest observed PR #5 head after synchronizing the status and provenance notes is `1988564e9593deeec0b0d0bb6d6601b0332ef610`. No Actions run for this exact SHA was visible. The latest queued run remains [50555603527](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50555603527) on its earlier head `741bfc4ec70c10e89565bd41d80cbaebc54cf7a9`. Do not infer that queued run verifies the final PR tip.


### Pure APRX transaction-plan implementation — 2026-12-19

Unified importer PR #5 now adds stable per-map transaction metadata to the planner and version-2 execution schedule. Transaction keys derive from CIM map identities, not display names. Each schedule record includes a planned state, operation range, proposed `map.import` commit point, staging-map-only cleanup scope, and non-atomic partial-commit semantics. The executor remains non-executing (`execution_enabled: false`).

Synthetic tests cover duplicate display names with distinct stable transaction identities and per-map operation ranges. Exact-head CI run [50555941557](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50555941557) was pending at review. Run [50555926402](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50555926402) was superseded/cancelled. Do not claim CI success until the latest head's Windows/Linux/macOS jobs finish. No private-fixture CI acceptance is implied.


### Standalone table scheduling correction — 2026-12-19

The unified APRX planner/scheduler now treats resolved map-owned standalone-table references as deferred inventory, not executable work. The explicit reason is that a supported native table-add workflow has not been verified against published RustGIS v0.11.0. No table `layer.addData` operations are emitted, and deferred items are excluded from per-map operation ranges. Unresolved/unverified references remain blocked. The schedule is still disabled and does not mutate the host. The updated regression suite and exact-head cross-platform CI remain pending; do not infer a pass from earlier runs. The next gate is validation of operation-range integrity, then fake-host fault injection before any real host mutation.


The follow-up regression now covers both layers of the contract: the planner labels a resolved standalone table as deferred with the explicit unsupported-capability reason, and the scheduler retains it in deferred inventory without emitting a native command. This is synthetic contract coverage only; exact-head cross-platform CI remains the validation gate.


### CI failure correction and transaction validation — 2026-12-19

Exact-head run 50556317616 exposed a stale scheduler test fixture that still declared standalone tables as executable `add_table` operations. Linux and macOS failed on that fixture; Windows passed. The private fixture checkout was skipped, not passed. The fixture now declares explicit deferred tables, and the scheduler rejects supplied transaction keys that do not match the stable CIM map key or metadata that contradicts single-map/non-atomic semantics. New regression tests cover the invalid cases. Await a new exact-head cross-platform run before acceptance; no runtime host commands are enabled.


### Per-map operation-range integrity guard — 2026-12-19

The pure schedule builder now checks that map transaction operation ranges are contiguous, bounded, and cover every planned command exactly once. Commands in each range must identify the owning map and belong to the explicit supported planned-command set; global/deferred work cannot leak into a map range. Regression coverage checks range boundaries and the absence of standalone-table operations. This remains a schedule-only contract; runtime mutation is still disabled. Exact-head cross-platform CI is pending.


### Unified APRX scheduler fixture correction — 2026-12-20

PR #5 exact head `4de84649a3a30deb5e16ff33026dab984c6234f8` was checked in run [50556859280](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50556859280). Linux and macOS failed in the unified plugin foundation tests because the second map in the standalone-table scheduler fixture still declared the old `add_table` action. The scheduler correctly rejects that unsupported action; accepting it would weaken the explicit standalone-table deferral boundary. The first map's fixture had been corrected earlier, but the second map was missed. Windows remained in progress at review. Private fixture checkout was skipped. The Windows job produced artifact `17337292440`, but Linux/macOS failed and the artifact has not been inspected; it is not an accepted cross-platform build and must not be offered for installation.

Commit `5455cb64657b330a5e513b04b42a00d4b6932108` updates the second fixture entry to `defer_table_import` with `native_table_add_semantics_not_verified`. A fresh exact-head cross-platform run is required. Do not treat the failed run as a code regression in the production scheduler, and do not claim acceptance until the new run and artifact inspection complete. Private-fixture CI remains a separate gate.

### APRX exact-head CI and artifact integrity — 2026-12-20

PR #5 exact head `063a5fe044514cc9cd203f6eac7db1` passed all three Windows/Linux/macOS jobs in [run 50557275481](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50557275481). The unified plugin foundation suite ran 54 tests per platform. Private real-PPKX inspection was skipped on all platforms because `ARCGIS_FIXTURES_TOKEN` was not configured; this is not a pass.

All three exact-run artifacts were downloaded and inspected. Outer and inner ZIP integrity passed; each `.rgplugin` has 20 unique safe entries, no symlinks or duplicate paths, valid manifest, expected commands, and platform-specific helper binaries. The helpers identify as Windows PE32+ x86-64, macOS Mach-O arm64, and Linux ELF64 x86-64. Windows CRLF versus Unix LF explains the initially observed size differences: after line-ending normalization, every non-binary package entry is identical across platforms. Full SHA-256 values are recorded in importer `PROTOTYPE_STATUS.md`.

This closes exact-head cross-platform CI and package-integrity inspection only. It does not establish RustGIS installation/runtime, private fixture coverage, dataset loading, native map reconstruction, or visual fidelity. PR #5 remains draft and the executor remains planning-only. Next step is fake-host lifecycle/fault-injection coverage before any real host mutation.
### APRX published host contract and fake-host foundation — 2026-12-20

The published RustGIS v0.11.0 command surface was rechecked at tag commit `277d8b3f0a659a79931e0eb1a58276c92b3691a7`. `map.new` returns a unique name rather than a map ID; `info.project` lists all map names but only the active map's layer/group IDs; layer and group mutations return IDs; `map.save`/`map.import` use file paths and import may rename a collision. These facts require exact returned-name ownership, active-map inventory sweeps with restoration, and verification against the actual imported name. Detailed evidence links and constraints are in importer `NATIVE_APRX_RECONSTRUCTION_DESIGN.md`.

A test-only fake-host model and initial contract tests now exist outside the shipped plugin tree. They model the published command shapes and deterministic before/after mutation faults. They are synthetic only; no real host is called and no runtime importer path is enabled. The test-only transaction lifecycle runner now exists and passed 11 tests on each platform in exact-head run 50558922544. It covers append-only single-/multi-map commit, rollback ownership, partial-commit preservation, lost post-mutation responses, cleanup failures, and normal active-map restoration. The expanded before/after fault matrix now passes in exact-head run 50559454781: 22 lifecycle tests and 87 unified tests per platform. It covers all planned fake-host map/layer/group mutation points, malformed/lost responses, post-import verification, simulated timeout/termination, cleanup/rollback failure, and active-map restoration failure. This remains simulation only; the remaining gates are separate `edit` permission approval and disposable-project desktop validation.
### APRX process-plugin permission boundary — 2026-12-20

Current manifest permission is `files` only and shipped commands are read-only. Published RustGIS process-plugin rules require `edit` for project-changing commands and adding layers. Future native reconstruction must separately review a `files` + `edit` permission request and explain append-only effects to users. Do not add the permission or wire mutation commands until the fake-host and disposable-project gates pass.
### Fake-host transaction lifecycle CI and artifact acceptance — 2026-12-20

Importer PR #5 exact head `57bc67f7014afa5b72ba0950e84e3bec4c31428e` passed [run 50558922544](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50558922544) on Windows, Linux, and macOS. The test-only transaction runner ran 11 tests per platform; the unified suite ran 76 tests per platform with one private-PPKX fixture test skipped. Preserved package importer tests ran 62 passed with one expected duplicate-member warning; style and layout converter tests ran 5 and 4 passed. Platform-specific helper tests skipped only where their OS fixture did not apply.

All three exact-head artifacts were downloaded and checked. Outer and inner ZIP integrity passed; each package had 20 unique safe entries; manifests were valid (ArcGIS Import 0.1.0, process ABI 1, minimum RustGIS 0.11.0, `files` permission only); converter binaries were PE32+ x86-64, Mach-O arm64, and ELF64 x86-64; normalized non-binary package paths/content matched across platforms. Full hashes and artifact IDs are recorded in importer `PROTOTYPE_STATUS.md`.

This completes the first fake-host lifecycle test milestone and package-integrity gate, not the full fault matrix. Before any runtime mutation, add before/after group/layer/map command faults, malformed host responses, timeout/process termination, post-import verification failure, temp-file cleanup failure, and active-map restoration failure. Private PPKX checkout remains skipped due missing Actions fixture token. Keep PR #5 draft and current plugin manifest `files`-only; do not add `edit` or enable host mutation before separate permission approval and disposable-project desktop validation.

### Permission and desktop acceptance proposal — 2026-12-20

The importer now has a review-ready `NATIVE_APRX_PERMISSION_AND_DESKTOP_TEST_PLAN.md`. It proposes only `edit` + `files`, no `network`, and explicitly describes that a process plugin is not sandboxed even though host requests are permission-gated. It lists the proposed native commands, install-prompt wording, and a disposable-project desktop test plan.

This proposal is not approval. Keep the manifest `files`-only, PR #5 draft, and all production host mutation disabled until the user approves the permission delta and desktop plan. Before implementation, verify the full multi-request permission/undo behavior against the pinned RustGIS v0.11.0 host implementation.


The permission-plan documentation itself passed exact-head CI at PR #5 head `b4449c10278e6f2501ec2ab12659889c68fc93e9` (run 50560050931), and all three artifacts were re-inspected. The plan is review-ready but not approved. The importer branch has since received a documentation-only hash/status commit, which requires a new exact-head CI check. Do not change the manifest or enable host mutations.


### RustGIS plugin-command transaction semantics

The v0.11.0 source audit establishes that a mutating plugin command (manifest edit permission) is one outer guarded project snapshot and one undo step; nested host commands are shared steps. A handled per-map failure can be compensated and returned in a successful summary, preserving earlier successful maps within that one undo step. An unhandled error/panic/process timeout rolls back the entire command. Session-plugin host requests between commands are separate undo steps, not one atomic multi-request transaction.

The fake-host suite now models both handled partial success and fatal process rollback, including an external temp file left behind by process termination. The design recommends one integrated package-level undo transaction, but the required user architecture decision remains open if independent per-map durability is needed. Implement stale-temp recovery before real mutation. Do not change manifest permissions or run desktop mutation tests without explicit approval.


### Confirmed importer architecture and stale temporary-file recovery

On 2026-12-19 the user approved one integrated plugin command with one package-level RustGIS undo step. Handled per-map failures are reported while earlier completed maps remain; fatal process error/timeout rolls back the whole invocation. Independent per-map durability/session-plugin behavior is out of scope. This approval does not authorize the edit permission escalation or desktop mutations.

The importer test-only runner now models unique plugin-owned temp run directories and strict stale-file ownership manifests. It recovers only stale runs with exact owner, run ID, namespace, strict file allowlist, and actual inventory match; fresh, foreign, malformed, escaping, and unlisted records are preserved. Production filesystem recovery still needs canonical containment, symlink/reparse-point rejection, race-safe validation, and published temp API review. Current exact-head tests are pending; no runtime mutation is enabled.


### Exact-head stale temporary recovery validation

Importer head c56fcc46ae46080b69382040245210494dd1a068 passed Windows/macOS/Linux CI in [run 50562152880](https://github.com/kraroed/rustgis-arcgis-import). The 27 transaction lifecycle test methods are included in the 92-test unified suite, passed on all platforms with one private fixture test skipped per platform. Separate helper/binary protocol suite: 13 tests per platform with expected platform-specific skips. All platform artifacts passed archive/manifest/path/binary/cross-platform consistency inspection; hashes and checks are recorded in importer PROTOTYPE_STATUS.md. The fake recovery remains a simulation, not real filesystem or desktop validation.


### Published RustGIS v0.11.0 desktop process-plugin time limit

The desktop process-plugin command is capped at 120 seconds even if a longer timeout is declared. Host requests already running on the window thread cannot be interrupted; fatal timeout rolls back the whole package-level undo transaction. Plugin tools run off-thread on models/copies and are not a substitute for current-project mutation. The approved one-command architecture therefore requires an internal deadline with cleanup margin, preflight workload estimation, and performance acceptance against realistic/largest-supported datasets. No runtime timing is yet measured; 90 seconds is only a proposed internal target.

### APRX execution-budget prototype — 2026-12-19

The importer now has a test-only execution-budget estimator and monotonic deadline guard. The model requires measured command upper bounds and defensible per-layer byte estimates; missing values fail closed. It accounts for existing-map snapshots, per-map lifecycle host calls, data-add throughput, and temporary cleanup. Eleven focused tests passed locally. Exact-head cross-platform CI remains pending. The helper is not packaged or connected to a real RustGIS host. Next gates are CI, fake-host proof of pre-mutation refusal, and approved disposable-desktop calibration. Do not infer measured performance from the proposed 90-second deadline/15-second cleanup reserve, and do not enable host mutation or add `edit` permission.

### APRX budget preflight integration — 2026-12-19

The fake-host lifecycle runner now optionally checks the conservative workload estimate after one read-only map inventory request and before map activation or any project mutation. Regression tests cover over-budget refusal and missing source-size refusal with unchanged project snapshots, plus the within-budget path. Exact-head cross-platform CI remains pending. The per-call deadline guard still needs integration around fake-host requests. Do not treat proposed 90s/15s values as measured performance or enable real host mutation.

### APRX budget prototype exact-head validation — 2026-12-19

The execution-budget estimator and pre-mutation fake-host guard passed exact-head Windows/Linux/macOS CI in run 50563622046. The unified suite ran 106 tests per platform (one private PPKX fixture test skipped); all three packages passed archive/manifest/path-safety and cross-platform content inspection. The next work is per-call deadline integration, a defensible workspace-size upper-bound derivation (native `info.fileLayers` supplies names/count only), and real disposable-project calibration. Keep host mutation disabled and permissions unchanged.

### APRX workspace-byte upper bound — 2026-12-19

The test-only estimator now derives conservative per-layer input bounds from the full matched FileGDB workspace size in the package file inventory. This deliberately overcounts when several selected layers share one workspace; it is not a per-dataset measurement. The fake-host runner derives the mapping before its read-only map-count call and rejects unsafe/missing inventory. Six mapping tests and two runner integration tests were added; exact-head cross-platform CI is pending. The per-call deadline guard and real desktop calibration remain open.

### APRX per-request deadline guard — 2026-12-19

The test-only transaction runner now guards every fake-host request with a monotonic deadline, calibrated per-command upper bounds, and a workspace-byte throughput allowance for layer additions. Normal calls preserve a shared cleanup pool; rollback/restoration calls consume it. The model rejects undersized cleanup reserves and detects commands that exceed their measured upper bounds after dispatch. Tests cover refusal between operations and cleanup reserve exhaustion. Exact-head cross-platform CI is pending; actual disposable-project calibration remains required before any runtime execution. Do not enable project mutation or expand permissions.

### APRX workspace inventory provenance checks — 2026-12-19

The test-only byte-bound mapper now requires layer/source workspace agreement, unique selected node keys, and FileGDB-component classification on every counted package inventory member. It rejects mismatched paths and unrelated resources rather than manufacturing a size estimate. The budget suite has 23 tests and the fake-host runner suite has 36; exact-head cross-platform CI remains pending.

### RustGIS source-head compatibility refresh — 2026-12-20

The latest published upstream release remains RustGIS `v0.11.0` (2026-12-14; tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`). Upstream main is `dc0e4ed05df23cb7f6810e356d76301b2c83e7e6` (2026-12-20T01:50:12Z), but its package multi-dataset Add Data and enhanced FileGDB catalog listing are unreleased. The v0.11.0 `info.fileLayers` contract still supplies names/count, not per-dataset byte sizes or feature counts. Keep the importer compatibility target on v0.11.0 and derive only conservative workspace-level byte bounds from package inventory until a newer release is published and audited.

### APRX workspace traversal regression follow-up — 2026-12-20

Run 50570761595 failed the same single workspace-path test on macOS and Linux: the fixture's layer/source paths disagreed, so the identity guard fired before the intended traversal check. The fixture was corrected without changing production code in commit `23b9389ea84d8310e8147b9c75b87bbfbd48eaf9`; exact-head cross-platform CI remains pending. Windows was still running when the failure was diagnosed. Do not label the previous run a pass.

### APRX deadline/workspace prototype CI acceptance — 2026-12-20

Corrected exact PR #5 head `8567d5504014df2388f8fb25b1ff86cd4f7a6720` passed Windows/macOS/Linux in run 50570988332. Unified plugin tests: 124 per platform with one private fixture test skipped; preserved package importer: 62 per platform with one expected warning; helper protocol: 13 per platform with expected platform skips. All three artifacts passed archive, manifest, path-safety, binary-format, and cross-platform non-binary-content inspection. The next test-only lifecycle gate is per-add full `info.project` inventory diffing, especially project-global tables. Real host timing and desktop mutation remain disabled pending separate approval.


### Pending exact-head CI — APRX inventory recovery reporting — 2026-12-20

Importer PR #5 received test-only changes on `feature/license-free-aprx-inspection`:
- Runner commit `4bde3e9900d31b46e289b6470558078dd3f15024`.
- Budget assertion commit `b64dd0460f07ed7ea55a5295c9d14f736e7a0378`.
- Regression commit / code head `0c055e2d82264693b8233701089bdd0a6e729e49`.

The prior PR-head run [50571624699](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50571624699) passed Windows but failed the unified foundation test on Linux and macOS for two stale assertions: expected inventory call count 15 versus actual 17, and expected malformed-layer diagnostic text versus the newer combined inventory mismatch. Both are corrected at the current code head. Exact-head cross-platform CI and artifact verification are pending. Do not reuse run 50570988332 as validation for these later commits.

The new fake-host report distinguishes successful staging-map cleanup from unresolved project-global table side effects. It records added/removed/changed table IDs and requires manual review; it does not attempt destructive repair. No live RustGIS host mutation, permission escalation, or desktop acceptance is enabled.


### Exact-ID project-table cleanup and failed-add recovery — pending CI — 2026-12-20

The previous manual-recovery-only table report was superseded after auditing the published RustGIS v0.11.0 source. The native `table.remove` command accepts an exact standalone-table ID, is undoable, and requires `edit` permission. The fake-host runner now removes at most one newly added table by its exact observed ID and verifies the full table inventory. It also inspects table inventory when `layer.addData` fails after a possible mutation, and verifies a lost table-removal response by a fresh inventory read. Multiple additions and changed/removed pre-existing tables remain fail-closed manual-recovery cases.

Budget accounting now reserves one `table.remove` and the additional inventory checks. Eight new runner regressions cover exact cleanup, failed add after mutation, lost removal response, refused removal, multiple additions, changed/removed pre-existing tables, and unexpected map-inventory changes during cleanup. The runner test count is now 44; the budget suite remains 23.

Importer PR #5 remains draft. Exact PR head `c3ef677ef006deae192ebdab179edd42b25f96e1` is running in [CI run run 50573632648](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50573167538). The run was pending at documentation update time; inspect all three OS jobs and artifacts before acceptance. The importer manifest remains `files`-only; no live host mutation, `edit` permission, or desktop acceptance is enabled.


### CI assertion correction — 2026-12-20

Exact-head run [50573396291](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50573396291) ran 132 unified tests per platform. Windows passed; Linux and macOS failed the same two assertions, not the implementation paths: the over-budget test's 4-second cleanup reserve was now below the new 5-second minimum, and the lost-table-removal-response test expected different diagnostic wording. The test calibration now uses a 6-second reserve so it reaches the intended workload-over-budget assertion, and the diagnostic assertion matches the actual inventory-verified message.

Fix commits: `9f7ee99ad0893a778557bb0bc9212026d746644d` and `c3ef677ef006deae192ebdab179edd42b25f96e1`. Current importer head: `c3ef677ef006deae192ebdab179edd42b25f96e1`. A new exact-head Windows/Linux/macOS CI run is pending; the previous run is not an acceptance pass.


Current exact-head run [50573632648](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50573632648) is running for importer head `c3ef677ef006deae192ebdab179edd42b25f96e1`. It supersedes run 50573396291. Inspect all OS jobs and generated artifacts before acceptance.


### Next source-audited transaction step — map import identity

RustGIS v0.11.0 `map.import` adds only map objects: when reading a project/package it takes `project.maps`, not `project.tables`; it renews the map instance ID but does not renew contained layer IDs. The runner currently checks imported layer/group counts only. Next, strengthen post-import verification to exact layer/group ID sets and an unchanged project-global table inventory, including the failed/response-lost import path. Unexpected table changes during map import must be reported as imported/unverified, not guessed away.


### Exact-ID table cleanup CI and artifact acceptance — 2026-12-20

Implementation code head `c3ef677ef006deae192ebdab179edd42b25f96e1` passed all three OS jobs in [run 50573632648](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50573632648):
- Unified plugin foundation: 132 passed per OS, 1 private PPKX fixture skipped.
- Preserved package importer: 62 passed per OS, 1 warning.
- Helper protocol: 13 tests per OS (Windows 5 platform skips; macOS/Linux 2 each).

All three artifacts were downloaded and inspected:
- Linux artifact 17344816163: outer SHA-256 `f3fd7dd3c3d2ca8b0601b1821d4973c7e536db60869ccffd7614f63e6e7874ed`; inner plugin `e37a3f908baecf2ceecafa582d659f717ab620574f483640aaecc9b9561531a1`.
- macOS artifact 17344786045: outer SHA-256 `8e12ae42cf0f96b3db43a68fc220774ad417b093cf72897397ca2424672b927b`; inner plugin `ecef00e60d90280b2bcdbd199dbeb17f46526340e619f7aea7399233aa597279`.
- Windows artifact 17343888875: outer SHA-256 `848c58fe8b7be499026d0b010f8edda0a7a7e28d64d6e70374c994d53609883d`; inner plugin `8b497404aceab60a478a54352c1ec6f2a8de53e679680ef89a465e82d0c62d8f`.

All packages contain 20 safe unique entries, no symlinks/path traversal/case collisions/development files, and 18 common non-binary members that match after CRLF/LF normalization. Manifest metadata is consistent: process runtime, ABI 1, RustGIS 0.11.0 minimum, `files`-only permission, and no live APRX execution command. Platform binaries are Linux ELF64 x86-64, macOS Mach-O arm64, and Windows PE32+ x86-64.

The importer status-document update is now at PR head `6899f2ef49bfdbeac2529e5331a1bf5b1ce9e075`; docs-inclusive exact-head CI run [50574073157](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50574073157) is running. The implementation code itself is unchanged from the fully validated code head above. Keep PR #5 draft.


### Map-import identity and standalone-table verification — implementation in progress

Importer PR #5 has advanced to code head `c219bf8f7abeb61132df3eea0d7df2a0c8ac4d8e`; exact-head CI run [50574407321](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50574407321) is pending. The runner now compares exact staged/imported layer and group ID sets, verifies project-global table inventory across map import, and records table side effects on response-loss/failure paths. It also rejects boolean group IDs and relies on the staged inventory to validate returned numeric group IDs. Regressions were added for ID mismatch and table add/remove/change during import. Do not accept until all platform jobs pass and artifacts are inspected.


### Map-import verification current head — 2026-12-20

The implementation advanced beyond head `c219bf8f7abeb61132df3eea0d7df2a0c8ac4d8e` to `b16263fefcaa12f86e07a739f2b358481c185dd1`. It now compares exact staged/imported layer and group ID sets, verifies standalone table inventory after map import and activation, and re-inspects full map/table inventory on failure or response loss. Added regressions cover layer/group ID mismatch, project-table addition/removal/change during import, response loss after import, and malformed group IDs. The runner has 52 test methods and the budget suite has 25; the unified suite is expected to contain 141 tests. Exact-head CI [50574716468](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50574716468) is pending; inspect all three OS jobs and artifacts before acceptance.


The superseded run 50574485636 failed one Linux assertion in the wrong-numeric-group-ID fixture: the fixture also ran `group.setParent`, which correctly rejected the intentionally wrong ID before the final staged-inventory check. The fixture now ends after `group.add`, so it tests the intended exact-ID inventory gate. Windows and macOS jobs in that superseded run were cancelled. Current head `b16263fefcaa12f86e07a739f2b358481c185dd1` is under exact-head run 50574716468.


### Map-import identity acceptance — 2026-12-20

Implementation code head `b16263fefcaa12f86e07a739f2b358481c185dd1` passed [Windows/macOS/Linux run 50574716468](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50574716468). The unified foundation ran 141 tests per OS (1 private PPKX fixture skip); the preserved importer ran 62 tests with one warning; helper protocol ran 13 tests per OS (Windows 5 platform skips, macOS/Linux 2 each). All three artifacts were inspected: 20 safe entries each, 18 common non-binary files matched after line-ending normalization, manifest remained `files`-only, and platform binaries matched expected formats. Artifact IDs and SHA-256 values are recorded in importer `PROTOTYPE_STATUS.md`.

The implementation now verifies exact staged/imported layer/group ID sets, unchanged project tables across map import/activation, failure/response-loss table diffs, and strict group ID types. The status/design docs are refreshed at PR head `cacfe2c370e5d72c1793687c8b35f464991801d9`; docs-inclusive exact-head CI run [50575063179](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50575063179) is queued.

Next: audit map-name collision/response mismatch handling, temporary-file cleanup on lost save/import responses, and remaining native map/group transaction failure paths.


### Map-name mismatch and temporary-file cleanup audit — implementation in progress

Importer PR #5 is at code head `78d60c7f2503fe1ba30a53b8d8be4c0cf1ea7162`; exact-head CI [50575241799](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50575241799) is in progress. RustGIS v0.11.0 resolves map-name collisions case-insensitively and returns the actual unique name. The runner now recovers the actual name from the inventory diff if the response is inconsistent or lost, with a regression test. Existing fake-host coverage verifies map.save response-loss cleanup, map.import failure cleanup, process-termination temp retention, and stale-manifest recovery.

Important security qualification: RustGIS `process` plugins are not sandboxed. `files`-only is not an OS-level filesystem boundary. `map.import` and `table.remove` require `edit`; keep it disabled pending explicit user approval and disposable Desktop acceptance. This is now recorded in the native capability audit.


### Map-name response recovery and process-runtime security documentation — 2026-12-20

Implementation code head `78d60c7f2503fe1ba30a53b8d8be4c0cf1ea7162` passed [Windows/macOS/Linux run 50575241799](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50575241799): 142 unified tests per OS (1 private fixture skipped), 62 preserved importer tests (1 warning), and 13 helper protocol tests (Windows 5 skips; macOS/Linux 2 each). All three artifacts were downloaded and inspected; 18 common non-binary files match after line-ending normalization, packages have 20 safe entries, manifests remain `files`-only, and platform binaries are correct. Artifact hashes are recorded in importer `PROTOTYPE_STATUS.md`.

The runner now recovers the actual map name from the inventory when the `map.import` response is inconsistent or lost, and the fake-host suite covers temporary-file cleanup after save/import failure and stale-run recovery. Security documentation now explicitly states that RustGIS process plugins are unsandboxed, `files`-only is not an OS filesystem sandbox, and `map.import`/`table.remove` require `edit`. Do not enable `edit` without explicit user approval.

The status/design security-document refresh is at PR head `9d60500c0e703c8390ad21a926fd5890fa571c48`; docs-inclusive exact-head CI [50575620613](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50575620613) is pending.


### Group structure verification — implementation in progress

RustGIS v0.11.0 `info.project` exposes group ID, direct child layer IDs, and parent group ID. The runner now derives expected parent/direct-child relationships from `group.add` and `group.setParent` operations and verifies them before save and after import, rejecting malformed boolean/non-numeric IDs. New fake-host regressions cover stage/import parent and membership changes. Mixed layer/group outline order and sibling placement remain unverified because the public inventory does not expose the full outline. Exact-head CI for PR head `b5a192fe1109ce43c88b784af32aeacc89656e35`, run 50575894395, is pending; the runner has 58 test methods and the budget module 25 (expected unified suite 147).


### Group parent/direct membership acceptance — 2026-12-20

Implementation code head `b5a192fe1109ce43c88b784af32aeacc89656e35` passed [Windows/macOS/Linux run 50575894395](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50575894395): 147 unified tests per OS (1 private fixture skipped), 62 preserved importer tests (1 warning), and 13 helper protocol tests (Windows 5 skips; macOS/Linux 2 each). All three artifacts were inspected: 20 safe entries each, 18 common non-binary files matched after line-ending normalization, manifest remained `files`-only, and platform binaries matched expected formats. Artifact hashes are recorded in importer `PROTOTYPE_STATUS.md`.

The runner verifies group parent IDs, direct child layer membership, and group names both before save and after import. The exact-head group-name regression initially failed because its assertion inspected the restored original active map; the test was corrected to inspect the imported map by the committed name. The corrected code head `9db0a7c16e42e4522d3c7bdf18ab4877d44364e9` passed [Windows/macOS/Linux run 50576595301](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50576591251): 150 unified tests per OS (1 private fixture skipped), 62 preserved package-importer tests (1 expected duplicate-member warning), and 13 helper protocol tests with platform-specific skips. All three exact-head artifacts were inspected; 20 safe entries per package, 18 matching normalized non-binary files, `files`-only manifest, and expected platform binaries. PR #5 remains draft; do not enable `edit`.


### Group-name verification — exact-head acceptance

The runner verifies expected group names against `info.project` before save and after import. Expected names use RustGIS v0.11.0 `group.add` trimming behavior; the fake host mirrors non-empty text validation and whitespace trimming. Regressions cover stage/import name corruption and whitespace normalization. Corrected code head `9db0a7c16e42e4522d3c7bdf18ab4877d44364e9` passed exact-head Windows/macOS/Linux CI [run 50576595301](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50576595301); the 61-method runner module and 25-method budget module are included in the 150-test unified suite.


### Mixed layer/group outline reconstruction — next implementation

A deeper v0.11.0 source audit corrected the earlier limitation: `info.project` does not return an `outline` array, but its ordered layer IDs and group `id`/`layers`/`parent` fields are sufficient to port `Map::outline`. The importer schedule already contains `order_path` and `before_node_key`. Next, port the exact outline algorithm, compare the host inventory tree against the planned tree, and model `place_group` ordering in the fake host. Also fix the executor's empty-group edge case: empty groups appear at the end of their level, so an empty group cannot precede a later sibling even if the later sibling is non-empty.


The corrected group-name run `50576591251` completed successfully on Windows, macOS, and Linux at exact code head `9db0a7c16e42e4522d3c7bdf18ab4877d44364e9`. The initial test failure was test-only and did not indicate a production behavior defect.


### Group-name verification acceptance — 2026-12-20

Implementation code head `9db0a7c16e42e4522d3c7bdf18ab4877d44364e9` passed [Windows/macOS/Linux run 50576595301](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50576595301): 150 unified tests per OS (1 private fixture skipped), 62 preserved importer tests (1 warning), and 13 helper protocol tests (Windows 5 skips; macOS/Linux 2 each). All three artifacts were inspected: 20 safe entries each, 18 common non-binary files matched after line-ending normalization, manifest remained `files`-only, and platform binaries matched expected formats. Artifact hashes are recorded in importer `PROTOTYPE_STATUS.md`.

The runner verifies group names before save and after import, including host trimming behavior. A deeper source audit found `info.project` provides enough component data to reconstruct RustGIS `Map::outline`; this corrects the earlier assumption that mixed order could not be verified. The status/design docs are refreshed at PR head `646a702774e712465ae339338f65a28baf057d20`; docs-inclusive CI [50576941258](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50576941258) is queued.


### APRX mixed-outline direction audit — 2026-12-20

The live importer branch has advanced through empty-group plan validation and a shared map-local layer/group ID allocator; the current head at this refresh is `a38a9bd5ca3b34742b2211b78fa7ed177f0e3af6`. Its exact-head push and PR CI runs are 50577261200 and 50577265297 and were still running at this documentation update. Do not treat these changes as accepted until both runs and artifacts are inspected.

A source-level ordering check exposed another required normalization step. RustGIS `Map::outline` is top-first, and `layer.addData` delegates to `Map::add_dataset`, which inserts a new layer at the top of the map layer vector. The fake host still needs to model this prepend behavior. Esri documents `CIMMap` as an ordered layer list where each layer draws on top of preceding layers, and `CIMGroupLayer` as an ordered collection; the parser currently stores serialized array positions directly in `order_path`. Do not assume those raw paths already have RustGIS's top-first direction.

Before implementing the outline comparator, establish and document the direction of both map-level and nested group child arrays, normalize them to RustGIS top-first order, and only then derive group anchors and empty-group placement rules. Test loose layers and nested groups independently. Keep the fake host strictly test-only and keep PR #5 draft, `files`-only, and without live mutation.

Source references: [Esri CIMMap](https://pro.arcgis.com/en/pro-app/3.5/sdk/api-reference/topic2824.html), [Esri CIMGroupLayer](https://pro.arcgis.com/en/pro-app/3.5/sdk/api-reference/topic1991.html), [RustGIS Map::outline](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3277-L3312), [RustGIS layer insertion](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L3763-L3767), and [RustGIS add_dataset](https://github.com/opengeos/RustGIS/blob/v0.11.0/crates/map/src/lib.rs#L4045-L4050).


### Ordering-direction correction — source audit

Esri's published `CIMMap` contract establishes its ordered layer list as bottom-to-top (each later layer draws above the preceding one). RustGIS v0.11.0 inserts each added dataset on top and presents its layer outline top-first. Therefore ascending CIM `order_path` additions correctly produce descending/top-first RustGIS layer order. The group placement logic uses the previous sibling in ascending CIM order as the `before` anchor (not the next sibling). RustGIS appends empty groups at the end of each top-first level, so empty groups must be a leading block in ascending CIM order; group-vector creation order among them must be descending `order_path`, and empty groups should not receive redundant `group.setParent` calls. The initial suffix-based implementation was superseded by this corrected leading-block rule.


### Mixed-outline reconstruction implementation — exact-head CI accepted

The importer now ports RustGIS v0.11.0 `Map::outline` from `info.project` layer order plus group IDs/direct children/parents. It derives the expected top-first tree from descending CIM `order_path` and compares it before saving and after import. The fake host now inserts layers on top, allocates shared per-map layer/group IDs, and models `place_group` parent/before movement. The executor was corrected: CIM order is bottom-to-top, so `group.setParent` uses the previous sibling; empty groups must be a leading block in ascending CIM order, are added in reverse order_path, and skip redundant placement calls. New tests cover group above/below layer and stage/import outline corruption; executor tests cover leading/middle/trailing empty-group constraints.

The corrected mixed-outline implementation passed exact-head Windows/macOS/Linux push CI [50578353994](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50578353994) and PR CI [50578356998](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50578356998) at code head `10c9177025c3f63250f4ca66b8d17a19a9487894`. The unified foundation passed 158 tests per platform (one private PPKX fixture skipped); transaction runner 65, executor 17, execution budget 24, fake host 11; preserved package importer 62 per platform; helper protocol 13 per platform with platform-specific skips. All three PR artifacts were downloaded and inspected for safe entries, files-only permissions, cross-platform non-binary parity, and expected binary formats. Exact hashes are in importer `PROTOTYPE_STATUS.md`.

The importer documentation was then refreshed at PR head `767680b157f734a2b950b1441447fe1cdab87d1c`. Docs-inclusive push CI [50578767571](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50578767571) and PR CI [50578773693](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50578773693) both passed on Windows/macOS/Linux. The `**/*.md` workflow path filter is confirmed; future importer documentation updates will run the full CI pipeline. Keep PR #5 draft.

The public Esri CIMMap contract establishes bottom-to-top serialized order, and the RustGIS test model now compares a top-first mixed outline. The public `CIMGroupLayer.Layers` property only explicitly states that it is an ordered collection; its direction remains unverified against a representative PPKX because the private fixture test was skipped. Do not claim nested-group order fidelity until that evidence exists. Live RustGIS Desktop behavior remains unverified.

RustGIS v0.11.0 defines `MAX_GROUP_DEPTH = 8`. Next safety gates: reject over-depth group trees and empty/duplicate/parent-inconsistent `order_path` values in the read-only plan builder before any host call; make the fake host and outline port mirror the same eight-level limit; add deeper nested-group and multiple-empty-group regressions.


### APRX partial-plan acceptance

For unified importer PR #5, partial planning is acceptable only when verified content can be isolated without guessing and every deferred resource has a stable identity, classification, and reason. No deferred resource may enter the native command schedule; descendants of deferred groups remain deferred. Require exact-head cross-platform CI and artifact inspection. This is not permission to enable runtime execution or broaden the plugin trust boundary.


### APRX partial-plan/deferred-resource milestone — 2026-12-20

The unified importer PR #5 implements deterministic deferred-resource inventory and partial-map scheduling. Verified layers may be scheduled independently; ambiguous, missing, unverified, unsupported, unresolved, unreachable, and standalone-table resources remain deferred and never produce host commands. Deferred parent groups keep their descendants deferred. Exact implementation head `6d26a539047de62a1402212a3860e9afef3e1076` passed Windows/macOS/Linux push CI [50640627080](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50640627080) and PR CI [50640630081](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50640630081): 168 unified tests passed per platform, with one private real-PPKX inspection test skipped. All three push artifacts were inspected; IDs and hashes are recorded in importer `PROTOTYPE_STATUS.md`.

The workflow's `ARCGIS_FIXTURES_TOKEN` was absent, so the private fixture checkout and real PPKX inspection test were skipped on all platforms. The credential is now scoped to the detection/checkout steps, and the workflow emits an explicit warning when unavailable. Do not count a skipped fixture test as real-world PPKX acceptance. Configure the secret with read-only access to `kraroed/rustgis-arcgis-test-fixtures` and rerun CI. Nested `CIMGroupLayer.Layers` order also remains unverified against representative PPKX data.

The importer documentation/workflow refresh at head `a5ce65529e57764705cec814e412998c1938359d` passed exact-head push CI [50641230742](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50641230742) and PR CI [50641234780](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50641234780) on Windows/macOS/Linux. PR-run artifacts were downloaded and inspected: Windows `17371809325` (outer SHA-256 `4531eed0178a5874607cab0c3b4a659e28fc4c41db88117e6a13e4b25a7b253b`, inner SHA-256 `6b20b775d8ca2bd973789193ede0f461749b96ede120986d71c64ed1ee1fe843`); Linux `17372421147` (outer `9ac86c5d53df578c7ac3a42ef1a81668808453d4912d1aba4a9480feab7d0d02`, inner `538131ee22c4b22ce74f82b954ae4c22e3ec6af352711f4bd96e9bc2d8e30c9d`); macOS `17372063566` (outer `a6c0bf1a46093fd8319783f6bb45cf5b299fd85f1d806f4c5e497f59ed6a4c09`, inner `422e3ec9a5b485caaca789b81d38de5b677cf6cdea68fe02c037d65ec642713d`). All packages have 20 safe entries, required APRX modules, files-only permissions, correct PE32+/ELF64/Mach-O binaries, and 18 normalized non-binary files match across platforms. Each platform ran 168 unified tests with one private fixture skip, 62 preserved package-importer tests, 5 style tests, 4 layout tests, and 13 helper tests with expected OS-specific skips. The explicit workflow warning confirmed `ARCGIS_FIXTURES_TOKEN` remains absent; real private PPKX inspection is still untested. Keep PR #5 draft, manifest permissions files-only, and `execution_enabled=false`.

### Next: deterministic process-termination fault matrix

The fake-host suite already covers command failures before/after mutation, lost responses, cleanup failure, stale-temp recovery, and per-map commit semantics. Expand process-termination injection to before/after each primary mutation command (`map.new`, `layer.addData`, `group.add`, `group.setParent`, `map.save`, `map.import`). Assert outer-command rollback restores maps, active map, and project-global tables; temporary files remain precisely manifest-owned and recoverable; and no cleanup path deletes resources whose ownership cannot be proven. Keep all tests fake-host only and retain the files-only/disabled-execution boundary.


### Transaction process-termination matrix — 2026-12-20

The fake-host transaction model now covers 20 process-termination cases before/after primary mutations and cleanup commands: map creation, layer/group operations, map save/import, map activation during snapshot/import/final restoration, staging-map removal, and exact-ID table removal. Every case verifies outer-command rollback of the original map inventory, active map, and pre-existing project-global tables. The stale-temp model allows a manifest-predeclared file that was never written before termination, but refuses unsafe paths and any actual file not listed in the manifest.

Exact code head `89cfa6e499721177523b12192c90d579daf5d534` passed Windows/macOS/Linux push CI [50641945685](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50641945685) and PR CI [50641949417](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50641949417): 169 unified tests per platform, with one private PPKX test skipped. All three PR artifacts were inspected; IDs and hashes are recorded in importer `PROTOTYPE_STATUS.md`. Keep this fake-host-only; do not enable runtime execution.

The docs refresh at importer head `619643cc0a90ce9898feb7396255f9dacb669fcd` is awaiting exact-head docs-inclusive push/PR CI. The private fixture secret remains unavailable; do not treat the skipped real-PPKX test as passed.

### Next: group-depth and mixed-outline edge cases

Enforce the RustGIS v0.11.0 eight-level group ceiling in the read-only planner before host calls, reject empty/duplicate/parent-inconsistent order paths before staging, and add nested-group/multiple-empty-group regressions. Keep nested `CIMGroupLayer.Layers` direction explicitly unverified until real PPKX fixture evidence exists.


### Group-depth and order-path preflight — implementation accepted, documentation CI pending

At importer code head `b317d87fb2f5e262010170c334e2c8c36eca2bd5`, the read-only plan builder enforces RustGIS v0.11.0 `MAX_GROUP_DEPTH = 8` and validates the complete per-map layer/group structure before schedule construction. It rejects empty/malformed order paths, duplicate sibling paths, missing/non-group parents, parent-inconsistent paths, inconsistent declared depth, and cyclic group parentage. The executor independently checks the full structural inventory—including deferred groups—and imports the same shared limit used by the fake host and outline reconstruction.

Exact code-head push CI [50643747079](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50643747079) and PR CI [50643752370](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50643752370) passed Windows/macOS/Linux: 178 unified tests ran per platform; 177 passed and one private real-PPKX test was skipped. The new regressions cover the eight-level boundary, deferred over-depth groups, nested multiple-layer groups, and multiple empty groups at root/nested levels. All three PR artifacts were inspected for ZIP integrity, 20 safe entries, Python syntax, files-only permissions, RustGIS 0.11.0 minimum, platform binaries, and normalized cross-platform source parity; hashes are recorded in importer `PROTOTYPE_STATUS.md`.

The docs refresh at importer head `68afcc3321f871eb9562ccd00945eb65748a3fe7` passed exact-head docs-inclusive push CI [50644348355](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644348355) and PR CI [50644353193](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644353193) on Windows/macOS/Linux. The `**/*.md` path filter is confirmed. Private real-PPKX validation remains skipped because `ARCGIS_FIXTURES_TOKEN` is absent. Nested `CIMGroupLayer.Layers` direction, duplicate/missing identity edge cases, and live Desktop behavior remain open. Keep the plugin non-executing, files-only, and PR #5 draft.


### Native ID and outline-inventory integrity — implementation accepted, docs CI pending

At importer code head `d604cf7bb0e8c54e7bce859f5725550a2750604a`, the fake-host transaction runner requires non-negative numeric IDs in the `info.project` layer/group/table inventories and rejects missing, boolean, string, negative, or duplicate IDs. The RustGIS outline port rejects duplicate layer-order IDs, malformed group IDs, missing group-child layer references, and duplicate group-child membership.

Exact code-head push CI [50644993168](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644993168) and PR CI [50644997113](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50644997113) passed Windows/macOS/Linux: 183 unified tests ran per platform; 182 passed and one private real-PPKX test was skipped. APRX test modules: transaction runner 73, executor 27, plan builder 18, execution budget 24, fake host 12. All three PR artifacts were inspected for ZIP integrity, safe 20-entry packages, Python syntax, files-only permissions, RustGIS 0.11.0 minimum, expected platform binaries, and normalized source parity; hashes are in importer `PROTOTYPE_STATUS.md`.

The importer documentation refresh at head `68123f79bcabb9a9dc5f5e48a713da23a31dc556` passed docs-inclusive push CI [50645527833](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50645527833) on Windows/macOS/Linux. Docs-inclusive PR CI [50645532979](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50645532979) passed Windows/Linux/macOS; all three jobs completed successfully. The `**/*.md` path filter is confirmed. The private real-PPKX test remains skipped; nested group-array direction and live Desktop behavior remain unverified.


### Importer docs-inclusive CI reconciliation — 2026-12-20

Unified ArcGIS Import PR #5 documentation head `68123f79bcabb9a9dc5f5e48a713da23a31dc556` passed exact-head docs-inclusive push CI [50645527833](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50645527833) and PR CI [50645532979](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50645532979) on Windows, Linux, and macOS. Each platform ran 183 unified tests, with 182 passed and the private real-PPKX test skipped because the fixture token is unavailable. The three PR artifacts (Windows `17374007177`, Linux `17373882615`, macOS `17374302149`) were downloaded and inspected: outer/inner ZIP integrity, 20 safe entries, 15 compiling Python files, required APRX modules, RustGIS 0.11.0 minimum, process runtime, files-only permissions, three non-mutating commands, and normalized non-binary cross-platform parity all verified. Artifact hashes are in importer `PROTOTYPE_STATUS.md`.

The user separately reported a read-only RustGIS desktop verification run against an extracted PPKX: two APRX projects were readable and both FileGDB workspaces were catalog-read in the first 64-workspace batch, with overall `status=verified`. This is not nested-group-order, map-reconstruction, or visual-fidelity acceptance. The private CI fixture test remains skipped. The outstanding next evidence gate is validation of nested `CIMGroupLayer.Layers` direction against representative real PPKX data; do not infer direction from the fact that the property is ordered. Keep PR #5 draft, manifest files-only, and runtime execution disabled.


### Nested CIM group-order evidence remains inconclusive — 2026-12-20

A fresh review of Esri's current ArcGIS Pro 3.7 API and CIM v3 schema confirms only that `CIMGroupLayer` is an ordered collection and its `Layers` property is an array of layer URIs; neither source specifies top-first versus bottom-first direction. The `CIMMap` API does explicitly describe map-level draw order, but that rule cannot be assumed to govern nested group arrays without serialized PPKX evidence. Keep the nested-group direction assumption unverified. Sources: [CIMGroupLayer](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic1991.html), [CIMGroupLayer.Layers](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic2001.html), [Esri CIM v3 layer schema](https://github.com/Esri/cim-spec/blob/main/docs/v3/CIMLayer.md#L529-L594), [CIMMap](https://pro.arcgis.com/en/pro-app/3.5/sdk/api-reference/topic2824.html). The private fixture test remains skipped until the read-only Actions secret is configured.


### Latest importer docs-head CI and artifacts — 2026-12-20

Importer documentation head `f01fba19c53c35d3e07608faaf9738dad2b0839b` passed exact-head push CI [50653740511](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50653740511) and PR CI [50653745863](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50653745863) on Windows, Linux, and macOS. All six jobs completed successfully. Each platform ran 183 unified tests, with the private real-PPKX test skipped because the fixture token is unavailable; style converter tests (5), layout converter tests (4), and helper protocol tests (13 per platform, with expected platform skips) passed. PR artifacts Linux `17376474111`, Windows `17377023455`, and macOS `17377446589` were downloaded and inspected: outer/inner ZIP integrity, 20 unique entries, 15 compiling Python files, 18 normalized common non-binary entries, identical manifests, files-only permissions, RustGIS 0.11.0 minimum, and expected ELF/PE/Mach-O binaries verified. Hashes are recorded in importer `PROTOTYPE_STATUS.md`.

The private fixture repository is confirmed private and lists `Make_a_layout.ppkx` and `Stormwater_Utility_Network.ppkx`; no contents are inferred because the CI token is not configured. The importer design now explicitly distinguishes documented `CIMMap.layers` order from the unresolved direction of nested `CIMGroupLayer.Layers`. The current nested-array assumption remains provisional until compared with a known original Contents-pane order from a real PPKX. Keep PR #5 draft, execution disabled, and permissions files-only.


### Nested-group order disclosure in the read-only preview — 2026-12-20

The importer now reports map-level `CIMMap.layers` semantics separately from nested `CIMGroupLayer.Layers` semantics in `preview-aprx-import-plan`. If groups are present, nested order is explicitly `unverified`, the current bottom-to-top interpretation is labelled provisional, and a limitation warns that nested-group order fidelity has not been established. If no group exists, nested ordering is `not_applicable`. The change is reporting-only; it does not alter planner ordering, enable execution, or substitute for real PPKX/Contents-pane comparison. Regression coverage includes flat and nested previews with privacy checks. Exact-head CI/artifact acceptance is pending.


### Nested-group order preview — exact-head CI and artifact verification — 2026-12-20

Unified ArcGIS Import PR #5 implementation head `ba850c13e8f751a53e2534af690a0af96dd3e042` passed exact-head PR CI [50654532148](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50654532148) on Windows, macOS, and Linux. All three artifacts were downloaded and inspected: Windows `17377403653`, Linux `17376858929`, and macOS `17378085144`. Each outer/inner ZIP passed integrity checks; each package has 20 entries and 15 Python files that parse; the manifests match, require RustGIS 0.11.0, retain process ABI 1 and files-only permissions, and expose the same three non-mutating commands. The 18 common non-binary entries match after CRLF/LF normalization. Hashes are recorded in importer `PROTOTYPE_STATUS.md`.

The private fixture checkout step was skipped on all platforms because `ARCGIS_FIXTURES_TOKEN` is unavailable. The read-only preview now labels nested group-array direction unverified and its current interpretation provisional; this warning does not resolve the direction. The next gate is a real serialized nested-group sequence compared with a known original Contents-pane order. Keep PR #5 draft, execution disabled, and permissions files-only.


### RustGIS release/source refresh — 2026-12-20

The latest published RustGIS GitHub release remains `v0.11.0` (2026-12-14; tag `277d8b3f0a659a79931e0eb1a58276c92b3691a7`). Current upstream `main` is `bb5df31ecaf8a62400de52f9fed3a29a1a2d7426`; its latest commit is QGIS style-export work and is not a published release. Current-main package unpack, Add Data, FileGDB catalog, and plugin documentation sources were rechecked; no new v0.11.0 capability conclusion was established. See `NATIVE_CAPABILITY_AUDIT.md` for exact source blob SHAs and the compatibility boundary. Continue targeting published v0.11.0 until a newer release is published and audited; do not rely on current-main-only behavior as an installed runtime contract.
### Documentation-inclusive PR #5 CI and artifact verification — 2026-12-20

Importer documentation head `85e1e85fa3200df362a1ecd2d2d98c3359108d0f` passed exact-head PR CI [50676594795](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50676594795) on Windows, Linux, and macOS. Each platform ran 184 unified foundation tests (183 passed, one private real-PPKX test skipped because `ARCGIS_FIXTURES_TOKEN` was not configured); style converter tests 5 passed, layout converter tests 4 passed, and helper protocol ran 13 tests per platform with expected OS-specific skips. All three platform jobs completed successfully.

The PR artifacts were downloaded and inspected: Linux `17386566309`, Windows `17386057828`, and macOS `17385929271`. All outer and inner ZIP archives passed integrity checks; each inner plugin has 20 unique entries and 15 Python files that parse. Manifests are semantically identical (ABI 1, RustGIS minimum 0.11.0, process runtime, files-only permissions, three non-mutating commands), and all 18 common non-binary entries match after CRLF/LF normalization. Exact outer/inner hashes are recorded in importer `PROTOTYPE_STATUS.md`.

The implementation code remains at `ba850c13e8f751a53e2534af690a0af96dd3e042`; the later commits through documentation head `85e1e85fa3200df362a1ecd2d2d98c3359108d0f` are documentation-only. This closes CI and artifact verification for the disclosure. It does not close the private real-PPKX test or the nested-group ordering evidence gate. Require a serialized nested `CIMGroupLayer.Layers` sequence compared with a known original Contents-pane order; do not infer direction from the property being described as ordered. Keep PR #5 draft, execution disabled, and manifest files-only.
### Follow-up docs-head CI verification — 2026-12-20

After recording the previous documentation-head evidence, importer documentation-only head `74fec29f158dfb7c8d3427122814f04233c06320` passed both exact-head push CI [50677230673](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50677230673) and PR CI [50677234952](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50677234952). All Windows, Linux, and macOS jobs passed in both runs. The PR artifacts Linux `17386489236`, macOS `17386427883`, and Windows `17386158429` were downloaded and inspected: valid outer/inner ZIPs, 20 unique entries, 15 parseable Python files, ABI 1, RustGIS 0.11.0 minimum, process runtime, files-only permissions, three non-mutating commands, and normalized parity for all 18 common non-binary files.

This run verifies the documentation-only head and package reproducibility; it does not execute the private PPKX test or establish nested group-array direction. The implementation code remains at `ba850c13e8f751a53e2534af690a0af96dd3e042`. Keep the real-fixture/Contents-pane comparison as the next gate.


### Nested-group ordering documentation review — 2026-12-20

A focused Esri documentation review was recorded in importer design/status documents and the suite task checklist. Esri documents the visible Contents-pane drawing order as top-down and says group sublayers may be arranged in any order. The CIMGroupLayer `Layers` property is described as an ordered collection, but its serialized direction is not specified. This is useful semantic context, not proof of the serialized direction.

No code or tests changed. Keep the provisional nested-array interpretation unverified; synthetic fixtures only prove index preservation. The next fidelity-evidence gate remains a real serialized nested-group sequence compared with a known expected Contents-pane sequence. This is a maintainer evidence gate for a fidelity claim, not an ArcGIS Pro runtime requirement or a user prerequisite for the license-free workflow. PR #5 remains draft, execution disabled, and the manifest files-only. Exact-head CI for the documentation update is pending.

 
### Private-fixture CI credential configured — 2026-12-21

The user confirmed that the unified importer repository's read-only `ARCGIS_FIXTURES_TOKEN` Actions secret is configured. Importer PR #5 now has a sanitized aggregate-output test/documentation commit at `402848a066c572de64aeb3abf0237030ae291438`. Fresh push and PR workflow runs are expected from this commit; record their run IDs and platform results after querying GitHub. Earlier runs [50818672941](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50818672941) and [50818664227](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50818664227) were created before secret configuration and explicitly skipped private checkout. Do not reuse those results as fixture validation.

The new test prints only a fixed aggregate schema and checks privacy flags. Inspect job-step status to verify checkout actually ran; then inspect only the sanitized aggregate log lines. Keep the private fixture contents out of reports and artifacts. A fixture structural result does not establish nested order direction or desktop fidelity.

 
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


### Ordinary CIMGroupLayer evidence boundary — 2026-12-21

Current Esri documentation for group layers describes the Contents pane and explicitly allows sublayers to be in any order, but it does not specify the serialization direction of `CIMGroupLayer.Layers` relative to the visible pane. This is not sufficient evidence to infer array reversal. The Madrid Solar tutorial's ordinary group is created during a live tutorial workflow; a matching saved APRX/PPKX at the same initial state was not found, so it cannot serve as a same-map oracle. Keep ordinary group ordering provisional and production logic unchanged until a downloadable saved project and independently documented initial Contents-pane sequence are paired.

Exact importer head `5b79045af3ad9eaa36fb972dfa66a79673497aad`: push Linux/Windows and PR Linux/Windows passed; macOS is queued in both runs. The four completed jobs ran the subtype visual oracle, 13 package-inspection tests, and 185 unified foundation tests with private fixtures checked out. See runs 50834256605 and 50834267245.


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


### Exact-head CI and artifact inspection update — 2026-12-21

For importer head `3452d8902fb067f02905dc7cb7711f1ddae9aa45`, push run `50839301021` and PR run `50839313619` both completed successfully on Windows, Linux, and macOS. The ordinary-group order regression passed in all six jobs, and all six checked out the private fixture repository. All three PR-run platform artifacts were downloaded and inspected (Linux `17455171260`, macOS `17454293916`, Windows `17454194601`). Each archive contains the expected single platform `.rgplugin`, 20 package entries, expected APRX reader/graph/import-plan modules, platform-specific binaries, and 15 Python files that parse successfully. All manifests specify RustGIS minimum `0.11.0` and exactly the `files` permission. Targeted scans found no known private fixture identifiers or token-shaped credentials in packaged text/configuration. Windows text files use CRLF; Linux/macOS use LF. This is structural artifact and targeted privacy verification only, not a complete security audit or runtime validation. Desktop install, live native catalog read, real-world conversion, and visual/fidelity acceptance remain pending. Keep PR #5 open/draft/unmerged and permissions files-only.


## Exact-head ordering regression CI and release check — 2026-12-21

Importer PR #5 exact head 07a968198745f5644c4872a2a5fbdb51762096fb passed PR run [50922309140](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50922309140) on Windows, macOS, and Linux. Each platform checked out the private fixture repository, ran the unified plugin test suite (186 tests), and passed test_ordinary_group_layer_children_follow_serialized_array_order. Sanitized aggregate summaries were emitted for the private fixture inputs.

All three PR-run artifacts were downloaded and inspected:
- Windows 17488734051: outer SHA-256 c64fac4741503352b122006dc9c32d0aa356a8a5066f8ef0d7b5fcd92da8f7f8; inner .rgplugin SHA-256 ffd9f00da6518d811edaaf5acf8a5ac6770dbc9bf8569a25876f1b8f86f6bf82.
- macOS 17489419589: outer SHA-256 74e2c8bbbd106b4621f4d79e92cc25212d2857d873a49238fc34b3b17dbd3335; inner .rgplugin SHA-256 fd67633e01e9cbb7b87311c8839aff26b06760e9b8f3d5c802b2d6de154808ec.
- Linux 17490098857: outer SHA-256 6886d75cca3e30a1a72e8a12d1e4e2f0c6e22af066d01ab31661946e02da4794; inner .rgplugin SHA-256 ee09fe15df53dd43d9f28d4eb46656e99809e6573df1fc50bfe6dbb66e5fa5f5.

Each outer ZIP and inner package passed CRC/integrity checks. Each inner package has 20 entries and all 15 Python sources parse. The manifest is version 0.1.0, minimum RustGIS 0.11.0, and requests only files. This is structural package verification, not installation/runtime acceptance.

The separate push run [50922304586](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50922304586) remains queued at the macOS job (ID 157193799203); Windows and Linux passed and uploaded artifacts. Keep the push workflow pending until that job completes. The successful PR run is independent exact-head evidence and must not be conflated with the incomplete push run.

The latest published RustGIS release is now v0.12.0 (2026-12-21). Its native Add Data path opens ArcGIS packages and adds contained datasets, while the released implementation still reports project-document resources such as APRX/map/layout/layer files as dropped. Keep PR #5's v0.11.0 target unchanged pending a deliberate compatibility review; release publication does not establish that the user installed v0.12.0 or that the importer runs on it. See the v0.12.0 entry in NATIVE_CAPABILITY_AUDIT.md.

PR #5 remains open, draft, and unmerged. Host execution remains disabled; manifest permission remains files-only. No project reconstruction or visual-fidelity acceptance is claimed.


## Push workflow cancellation follow-up closed — 2026-12-22

The push workflow [50922304586](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50922304586) at importer head `07a968198745f5644c4872a2a5fbdb51762096fb` has completed successfully. Only the previously cancelled macOS job was rerun; it passed as job `157203519592`. Windows job `157203521684` and Linux job `157203602409` are successful in the latest attempt. The exact-head PR workflow `50922309140` had already passed all three platforms, with its platform artifacts downloaded and structurally inspected.

The earlier note that the push macOS job remained queued is historical and superseded by this completion record. No code changes were made for the rerun. Keep PR #5 open/draft/unmerged, host execution disabled, and manifest permissions files-only. Desktop/runtime, project reconstruction, conversion, and visual-fidelity acceptance remain separate gates.


## RustGIS v0.12.0 compatibility review and exact-head validation — 2026-12-22

The v0.12.0 source-level compatibility comparison is complete. The plugin ABI remains version 1, the permission model remains unchanged, and the reconstruction command subset used by the importer design is present in both v0.11.0 and v0.12.0. RustGIS v0.12.0 adds native package-aware Add Data, but v0.11.0 refuses Esri package files and v0.12.0's package workflow drops project-document resources. Keep the current PR #5 target at v0.11.0 and do not conflate native package dataset addition with APRX project reconstruction. Details are recorded in `NATIVE_CAPABILITY_AUDIT.md` and importer `PROTOTYPE_STATUS.md`.

The importer exact head `7f79fde826438594d7be380ee50b6bea36b64ebe` passed both push run [51077145160](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51077145160) and PR run [51077161432](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51077161432) on Windows, Linux, and macOS. The PR run's latest attempt 5 jobs were macOS `157822480392`, Windows `157822483740`, and Linux `157822579718`, all successful. PR #5 remains open, draft, and unmerged.

The planning-only schema version 1, schedule builder, and fake-host transaction runner already exist; tests cover empty reachable maps, staging/save/import, stable IDs, nested groups, mixed outline ordering, failure injection, rollback, and budget preflight. These remain test-only and do not constitute a production host adapter. The next user gate is explicit approval of the proposed `edit` + `files` permission, install-prompt explanation, and disposable-project desktop test plan. Until then, keep the manifest files-only, execution disabled, and PR #5 draft. Desktop/runtime, actual conversion, and visual-fidelity acceptance remain separate and unclaimed.


## APRX reconstruction command permission review — 2026-12-22

The v0.11.0 source audit confirms that `map.activate` and `info.project` are view-only, `map.save` is view-only with a file effect, and the required project/layer/group creation and append commands are mutating. `layer.addData` and `map.import` require both edit and files; `map.save` requires files; group and map mutations require edit. Detailed command-by-command source references are recorded in the importer permission/test plan and suite `NATIVE_CAPABILITY_AUDIT.md`.

This resolves command classification but does not approve the proposed permission change. The current plugin remains files-only and execution-disabled until the user explicitly approves edit+files, the not-sandboxed process-plugin explanation, and the disposable-project desktop test plan.


## Nested group ordering investigation — 2026-12-22

A second same-package visual-oracle test was added for the nested `Water Utility Network` → `Dirty Areas` hierarchy shown in Esri's Utility Network tutorial. Its first ordinary-only filter found zero candidates; that failure did not prove an order mismatch. The revised test at importer commit `b63134cae05e7b6aee41c7c9379899d91d5153d5` records sanitized type buckets for the parent and target group before comparing the five direct children against the published Contents-pane sequence.

This candidate remains unaccepted until exact-head push and PR CI pass on all three platforms with the private fixture checkout. Keep production ordering unchanged until that evidence is complete; do not generalize the earlier ordinary direct-child or subtype-group oracle results to nested ordinary groups.


The initial broadened nested-group diagnostic still found no target or parent label matches. Importer commit `0522129b53f13fe6fe33cb52e4db5b4168962f08` now normalizes candidate labels and emits only aggregate target/parent match counts. Await exact-head CI before claiming the tutorial hierarchy has been mapped to the serialized CIM graph; no nested order result is established.


The Dirty Areas screenshot candidate was dropped because its visible label did not resolve to any map-layer reference in the fixture's sanitized graph. The replacement oracle is the tutorial's initial-state Water Distribution Editor group, which visibly contains eight direct children including the nested Structure Line group. Importer commit `14300636327776d16cbb52dc4e0185c9c2d778cf` adds a sanitized test to compare that parent group order and confirm the nested group child. Await exact-head three-platform push/PR CI before accepting it; no production ordering change is included.


The first nested-parent oracle matcher failed to find the assumed visible parent label in the parsed CIM graph. The revised test at importer commit `ef459d6dd997f0db10ac1ad475b2e7685e5cf207` resolves the parent by following the parent-reference fields of the independently verified Structure Line subtype group, then checks the eight direct children and screenshot order. Await exact-head three-platform CI; do not infer order from the previous candidate failure.


## Nested APRX group-order investigation — 2026-12-22

The prior importer exact-head runs [push 51148137554](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51148137554) and [PR 51148150916](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51148150916) at `d906f4442e4390c4316d1693551c06f747217379` did not pass the nested-parent oracle. Linux failed with sanitized counts `nested_child_candidates=2`, `candidate_parents=0`, `candidate_child_sets=0`; the completed push Windows job showed the same result. The ordinary-group synthetic regression and independent subtype oracle passed. This was a parent-candidate resolution failure, not an ordering mismatch.

The graph source was inspected and the test's parent-reference field names match the graph schema. The test was refined at importer commit `d60ddce49a91aa3d625f076f787ee3ec2adcd068` to locate a candidate parent by its complete eight-child direct-child signature across group-layer instances. It continues to require resolved children, a nested group child, and a single consistent serialized signature. Exact-head importer workflows are now registered: push [51149000819](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51149000819) and PR [51149011040](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51149011040), both testing final importer head `341ad75d2de2117ce665527417f285eb99e8cd08`. At this update, Linux and Windows jobs are in progress and macOS jobs are queued in both runs; no oracle result is available yet. The corrected suite checklist head `6d6dcd0135d64522fb64bef7e95233a9961ddbfb` passed governance run [51149137902](https://github.com/kraroed/rustgis-arcgis-interoperability-suite/actions/runs/51149137902). Do not treat the prior importer runs as validation of this revision. Next gate: confirm push and PR CI on Windows/Linux/macOS with private fixtures checked out, inspect sanitized oracle output, and only then decide whether this specific parent-group order is established. No production ordering change is authorized by current evidence.


## Nested APRX parent-group oracle CI update — 2026-12-22

Importer branch `feature/license-free-aprx-inspection`, PR #5, was at head `cab5181e10351a0d40dc7a042a2d808242f7b4a8`. Exact-head push run [51151353469](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51151353469) and PR run [51151371750](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51151371750) checked out the private fixture. Linux failed the nested-parent oracle; Windows passed; macOS jobs were queued at the last poll. Linux logs showed two fully resolved eight-child candidates, 16/16 child names present, eight unique names per candidate, all candidate children typed `CIMFeatureLayer`, zero matches for the expected eight screenshot labels, and no Structure Line child recognized as a group layer. This is a candidate identity/name-mapping failure, not an ordering mismatch. No production ordering code changed.

A diagnostic-only refinement was committed to the importer at `ebc8e7822d881d9e78ce6a69be3a512b74fe5af0`. It adds aggregate-only map-name/parent-label and CIM property-presence counters; exact-head CI for this commit must be checked before further conclusions. Do not expose private fixture values or raw CIM. Do not accept nested ordering or change production behavior until the tutorial's actual group and child set are resolved and the ordered signature matches the initial screenshot. PR #5 remains draft/open/unmerged; host execution disabled; manifest files-only.


## Nested APRX parent-group map identity follow-up — 2026-12-22

At importer head `ebc8e7822d881d9e78ce6a69be3a512b74fe5af0`, exact-head Linux push run [51153384769](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51153384769) and PR run [51153397423](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51153397423) failed the nested-parent visual oracle. Both checked out the private fixture. Sanitized output showed two map names but zero matches for the assumed `Utility Network Display` map name; zero of 14 group candidates were associated with that assumed name. Two fully resolved eight-child candidates each had eight unique child names, but zero expected screenshot labels matched. All 16 children were `CIMFeatureLayer`; no Structure Line group child was identified. The current candidates are not proven to be the tutorial's parent group, so this is not evidence of an ordering mismatch.

Importer commit `5ac74d34ae4438a568f78babf61a61865220c2e6` adds aggregate-only CIMMap/group field-presence counts and child label comparisons against `name`, `description`, and `uri`. Exact-head CI is pending. Do not expose fixture values or raw CIM, change production ordering, or relax the screenshot sequence until the target map and group are established.

### Nested APRX label search across all CIM nodes — 2026-12-22

At importer head `70c1769dfedf0a40b3af63e76b58712337417776`, push run [51154242991](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51154242991) and PR run [51154253953](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51154253953) both checked out the private fixture. Windows passed; Linux failed the nested-parent candidate-identification assertion with the same sanitized diagnostics in both runs; macOS was queued at the last poll. There are 14 group candidates and two fully resolved eight-child candidates, but neither candidate matches the screenshot labels or the assumed map identity. No ordering mismatch is established.

Importer commit `fe4542be1ccaba5f3d517410a9b43401ecd00730` expands only test diagnostics: all parsed CIM nodes are checked for exact/substring matches to the eight screenshot labels across selected textual fields, with aggregate counts grouped by CIM type and field. The purpose is to determine whether the visible labels are represented in related CIM document/definition objects. No private values or raw CIM are logged; production graph/order code is unchanged. The new exact-head push and PR runs must be inspected before proceeding. Keep the visual oracle provisional and do not weaken its expected order.

### Mixed-type nested APRX labels — 2026-12-22

At importer head `30b8c639a157ae52c346fedad6edc59299d14362`, sanitized Linux push/PR and macOS push diagnostics confirmed all eight screenshot labels are present in the parsed CIM graph, but represented by heterogeneous types: `CIMVectorTileLayer`, `CIMUtilityNetworkLayer`, `CIMSubtypeGroupLayer`, and `CIMGroupLayer`. Windows passed; Linux and macOS push failed the candidate-identification assertion; PR macOS was still in progress at last poll. This explains why the earlier candidate child sets built from feature layers did not match. It does not establish common parentage or order.

Importer test commit `cad6211ea85edfa780cc2427321862afaa2deca1` adds sanitized counts over map-layer references: expected-label matches by layer type, parent presence, and order-path depth. The next step is to inspect exact-head CI after docs updates and use these relationships to identify the screenshot parent. Do not alter production traversal or order semantics until that evidence exists.


### Nested APRX parent oracle — map-reference relationship findings — 2026-12-22

At importer documentation head 59cda1571bfc66709eb0062c51272a7e47a13568, Linux push job 157999197859 and Linux/macOS PR jobs 157999177013/157999176972 failed the candidate assertion; PR Windows job 157999176289 passed, and push macOS job 157999198562 was queued at the last poll. The failure remains candidate identification: 14 group references, two unrelated fully resolved eight-child groups, and no matching eight-label candidate. The map-reference diagnostic shows all eight screenshot labels occur twice across the captured maps, distributed across CIMVectorTileLayer, CIMUtilityNetworkLayer, CIMSubtypeGroupLayer, and CIMGroupLayer. Aggregate graph counts are 22 map-root references and 108 with parents, with order-path depths 1 and 2. These counts do not establish common parentage or an order mismatch.

Importer test-only commit 215012c2b0ab9bee2f7983002fa2a2b71850da71 adds parent type, direct-child count, and per-parent expected-label coverage counters. No production traversal or ordering code changed. Push CI 51161185529 was queued when recorded; no PR event was yet associated with this commit. Inspect exact-head CI after the test and documentation commits, then decide whether the parent graph representation needs a narrowly evidenced extension. Preserve the screenshot oracle and keep nested order provisional.


**Exact-head CI refresh — 2026-12-22:** PR #5 head 7f297bb361bb04a9683edf1b2c45ca6929a139ee (base c8051710226c304f7da41c01767eb552f5ffcbd6) has push run [51161286937](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51161286937) and PR run [51161296953](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51161296953). At last poll, push Windows/Linux were in progress and macOS queued; PR Windows/Linux/macOS were all in progress. This run includes the parent-type/direct-child-count/coverage diagnostic added in commit 215012c2b0ab9bee2f7983002fa2a2b71850da71. Await completion, inspect sanitized output, and only then decide whether a graph traversal change is warranted. No production graph/order changes are included.


### Per-label parent-presence refinement — 2026-12-22

At importer head 7f297bb361bb04a9683edf1b2c45ca6929a139ee, exact-head Linux output showed zero expected labels with resolved parent type/child count, while map-reference totals showed 108 references with parents. The diagnostic's grouping therefore failed to connect the expected labels to those parents; it did not prove that the expected labels themselves were map-root references. Test-only commit d45aaeb8f47887b1ee1bee70568e6622f85e95cc adds per-label parent-presence and order-depth counters. Push run 51162209568 and PR run 51162220337 were still running when documented. Inspect those outputs before changing the graph model. No production graph or order code has changed.


| Unified ArcGIS Import PR #5 — nested APRX parent investigation | `b20ec796c098c17c976ceb35385d8e03b80a4a43` | [51162446356](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51162446356) push / [51162457091](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51162457091) PR | Partial / in progress at 2026-12-22 checkpoint | Linux push job failed the nested-parent oracle: every screenshot label has 0 parented and 2 root references at depth 1; Windows was in progress, macOS queued; PR Linux and Windows were in progress, macOS queued. This is a parent relationship discovery failure, not an ordering mismatch. Test-only follow-up `50626c42a0cda7a079fcff58cbf252a18af9d803` adds recursive sanitized parent-label search; inspect its exact-head CI. No production ordering changes. |



### Nested APRX parent-label search checkpoint — 2026-12-22

At importer head `20ed5d8a83bd65128e4dd8174c5cbefed9b7926e`, push run [51163249077](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51163249077) and PR run [51163260558](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51163260558) both completed their Linux job with a failure in the current nested-parent oracle. The recursive sanitized label search found two `CIMMap.name` matches; per-label reference evidence still shows all eight expected children as map-root references at depth 1, and no group reference name matches the visible parent label. The likely explanation is that the visible heading identifies the map, not a group layer, but this requires confirmation against the tutorial UI and a direct ordered root-reference diagnostic. Windows was still running and macOS queued at the checkpoint; no three-platform pass is claimed.

| Unified ArcGIS Import PR #5 — parent label / root-order investigation | `20ed5d8a83bd65128e4dd8174c5cbefed9b7926e` | [51163249077](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51163249077) push / [51163260558](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51163260558) PR | Linux failed current nested-parent assertion; Windows in progress and macOS queued at checkpoint | Test-only recursive label search points to a map-name interpretation. Next: confirm screenshot semantics and inspect a sanitized per-map ordered root signature. No production ordering change. |


### APRX map-root parent identity and ordered sibling oracle — 2026-12-22

Importer follow-up commit [558948d617923a668b8d6934952ef0006254c552](https://github.com/kraroed/rustgis-arcgis-import/commit/558948d617923a668b8d6934952ef0006254c552) replaces the failed nested-group assumption with a test-only map-root oracle. It requires an exact normalized `CIMMap.name` match for the visible heading, all eight tutorial labels exactly once per matching map, resolved depth-1/root references, and the expected serialized sibling sequence. The production APRX graph and ordering code are unchanged.

The prior exact-head runs 51163249077 (push) and 51163260558 (PR) found two CIMMap-name substring matches and all eight labels as map-root references twice each. Linux failed the old group-candidate assertion. Windows' raw log also contained the same failing unittest, but the job was reported successful because PowerShell did not propagate the test process's nonzero exit code; the unified test step now uses Bash on Windows. macOS was cancelled. The new exact-head push/PR CI is the acceptance gate; do not claim the map-root interpretation or ordering until the new oracle passes on all three platforms.

Keep Temporal Resolution ordinary CIMGroupLayer ordering and Structure Line subtype ordering as independent evidence. Keep PR #5 open/draft/unmerged, host execution disabled, and the importer manifest files-only.


#### Exact-head CI started for map-root oracle — 2026-12-22

Importer head `558948d617923a668b8d6934952ef0006254c552` has exact-head push run [51164809426](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51164809426) (pending) and PR run [51164821016](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51164821016) (queued; Linux and Windows jobs running, macOS queued at latest poll). The test step uses Bash to ensure Windows propagates unittest failures. Do not mark the map-root relationship or serialized order accepted until the new sanitized oracle passes on all three platforms.


### APRX tutorial map-root ordering — completed CI checkpoint — 2026-12-22

Importer PR #5 head `558948d617923a668b8d6934952ef0006254c552` replaces the incorrect nested-group assumption with a test-only map-root oracle. The official Esri tutorial Contents-pane screenshot shows **Water Distribution Editor** as the map heading (map icon), with layer rows beneath it. The oracle requires exact normalized `CIMMap.name` identity, the eight expected labels exactly once per matching map, resolved root/depth-1 references, and the expected serialized order.

Exact-head results:
- Push [51164809426](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51164809426): Linux, Windows, and macOS successful.
- PR [51164821016](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51164821016): Linux, Windows, and macOS successful.
- Linux PR job ran 187 tests successfully. Its sanitized oracle output reported two matching map names, 65 map-layer references per map, all eight expected labels twice total, and both maps complete, root-resolved, and in expected serialized order.

The earlier nested-group oracle failure is resolved as an incorrect parent-type assumption, not a production order defect. No production graph/order code changed. Keep Temporal Resolution ordinary-group and Structure Line subtype order as separate evidence tracks. PR #5 remains open/draft/unmerged; host execution disabled; manifest permissions files-only; RustGIS target v0.11.0. No desktop installation, native reconstruction, real-world conversion, or visual-fidelity acceptance is established.


### Importer CIMMap drawing-order correction — exact-head CI pending — 2026-12-22

Importer PR #5 head `596e8b5fc7bccf416e6f0587276d673d8ead43af` updates the map-root visual-oracle test to compare ascending serialized `CIMMap.layers` indices in reverse against the top-to-bottom Contents-pane sequence, as required by Esri's CIMMap drawing-order contract. No production parser, graph, planner, or execution behavior changed.

- Push run [51196940899](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51196940899): Linux, Windows, and macOS jobs were in progress at the latest inspection.
- PR run [51196951831](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51196951831): Linux and Windows jobs were in progress; macOS was queued at the latest inspection.
- Do not accept the corrected map-root visual-order oracle until exact-head push and PR runs pass on all three platforms and the sanitized oracle confirms both matching maps satisfy the reverse-order comparison.
- Keep ordinary Temporal Resolution `CIMGroupLayer` and Structure Line subtype-group evidence independent. PR #5 remains open/draft/unmerged; host execution disabled; manifest permissions files-only; RustGIS minimum target v0.11.0.


### CIMMap serialized-order direction — superseding follow-up — 2026-12-22

Importer head `596e8b5fc7bccf416e6f0587276d673d8ead43af` briefly changed the map-root oracle to reverse ascending serialized indices based on an interpretation of the `CIMMap` class remarks. That interpretation was not sufficiently supported: the `CIMMap.Layers` property page only defines an array of layer repository paths and does not explicitly map serialized index direction to the Contents-pane sequence. The interim reverse-order change is superseded by importer head `5dfd110e5208c8ce50d71ba3bcd36fd01ad92e6a`.

The current preview reports `serialized_order_preserved` and `map_layer_array_visual_direction: unverified`. The exact Utility Network Display fixture test retains the observed ascending serialized sequence match with explicit fixture-only scope. No production parser, graph traversal, planner ordering, or execution behavior changed.

Push run [51197350800](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197350800) had Linux/Windows in progress and macOS queued; PR run [51197359753](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197359753) had all three platform jobs in progress at the latest inspection. The preceding reverse-order attempt run [51196940899](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51196940899) is not acceptance evidence for the current head. Await exact-head PR Linux/Windows/macOS results before accepting the preview contract. Do not claim a push run for the corrected head unless one is observed.



### Latest exact-head CI — conservative CIMMap direction update — 2026-12-22

Importer head `07358025a4043e395a1b4013ea6fa27d24cb7678` includes the preview direction disclosure and current design/status corrections. PR #5 remains open, draft, and unmerged; base is `c8051710226c304f7da41c01767eb552f5ffcbd6`.

- Push run [51197754407](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197754407): Linux, Windows, and macOS jobs were in progress at the latest inspection. Linux and macOS were checking out private fixtures; Windows was still at repository checkout.
- PR run [51197764551](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197764551): all three platform jobs were queued at the latest inspection.
- No test result or artifact from this head is accepted yet. The preceding `596e8b5` reversal attempt and `5dfd110` intermediate head are superseded; only exact-head runs for `07358025` can validate the current source and docs.
- The next gate is exact-head push and PR CI on all three platforms, including execution of the fixture-specific map-root oracle and the new preview-contract regression. The arbitrary-project map-array visual direction remains `unverified`.



### Exact-head APRX map-root oracle and package verification — 2026-12-23

Importer head `07358025a4043e395a1b4013ea6fa27d24cb7678` passed push CI on Linux, Windows, and macOS in [run 51197754407](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197754407). The sanitized map-root oracle was identical across platforms: two exact map-name matches; 65 references per map; each of the eight tutorial labels occurs exactly once in each matching map; all eight are resolved map-root/depth-1 references; and both maps match the ascending serialized sequence observed in this fixture.

PR run [51197764551](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/51197764551) passed Linux and Windows. The original macOS job was cancelled before completing; retry job `159219187094` is queued. Do not call PR CI complete until that retry finishes successfully.

All three push artifacts were downloaded and inspected. Each platform package has 20 entries, including 15 Python files that compile; each manifest retains ABI 1, RustGIS 0.11.0 minimum, process runtime, and files-only permissions. The 18 common non-binary entries match across packages after line-ending normalization, and no fixture-specific strings were found in package contents.

**Oracle scope correction:** the earlier candidate test that treated `Water Distribution Editor` as a nested group is superseded. The later exact map-root oracle establishes it as the map heading, with the eight tutorial entries at map root. Do not continue the nested-parent candidate matcher or cite it as an acceptance gate. Retain the separate Temporal Resolution ordinary-group and Structure Line subtype-group evidence. Generic map-array direction and generic ordinary nested-group direction remain unverified.

