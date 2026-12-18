# DEVELOPMENT_WORKFLOW.md
# RustGIS ArcGIS Interoperability Suite

## Purpose

Use a CI-first, parallel-work workflow so development does not stall while required automated checks are running, without allowing dependent work to proceed on unverified code.

This workflow applies to the unified ArcGIS Import plugin, its converter modules, and any explicitly approved RustGIS core changes or companion repositories.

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
| RustGIS core PR #4910 | Latest head `88ce03319bab378ce58cb66e736b4f8d3cfa684a` | [50223255956](https://github.com/opengeos/RustGIS/actions/runs/50223255956) | Action required | The previous approved attempt exposed a stale generated schema and a rustfmt import-order change; both were corrected. The updated fork commit now needs maintainer approval before its new CI run executes. |
| Style Importer PR #2 | `86589b8fca9e349f0978d663d995c6609427e201` | [50220467183](https://github.com/kraroed/rustgis-arcgis-style-importer/actions/runs/50220467183) | Passed | Linux, macOS, and Windows CI passed; PR remains draft pending RustGIS capability and real Windows Watercolor verification. |
| Unified ArcGIS Import PR #1 | Latest head `133d97a37f6bd83041ac0870b8154becbd906e67` | [50228426101](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50228426101) | Pending | Adds `.aprx` p20/p30 compatibility-folder identification, SQLite signature-only detection, correct separation of project definitions from `.mapx`, and an explicitly unresolved dependency-inventory placeholder with packaged resource candidates. The previous archive-safety/resource-grouping head `2620e290aac38985bab847b0e788a129b86b9075` passed all platforms in [run 50227598374](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50227598374). Current head needs its own CI. PR remains draft pending CI, review, and real-world `.ppkx` extraction acceptance. |

Update or remove entries when their status changes. A passed companion-repository run does not satisfy a separate core or end-to-end acceptance gate. The superseded PPKX inventory run [50227546572](https://github.com/kraroed/rustgis-arcgis-import/actions/runs/50227546572) is not evidence for the current head.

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
