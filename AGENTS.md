# AGENTS.md
# Mandatory instructions for AI-assisted work in the RustGIS ArcGIS Interoperability Suite

These instructions apply to every task in this repository and every related ArcGIS converter, the unified ArcGIS Import plugin, and any explicitly approved RustGIS core work. They are mandatory. Do not rely on conversation memory as a substitute.

## 1. Authority and required pre-work

- `PROJECT_SCOPE.md` is the authoritative source for approved scope, architecture, milestones, acceptance gates, compatibility policy, and scope-change control.
- This repository is the suite-wide governance source of truth. Individual converter repositories are implementation histories/source references; the unified `kraroed/rustgis-arcgis-import` repository is the intended installable product.
- Before every meaningful task, read `PROJECT_SCOPE.md`, this file, `TASK_CHECKLIST.md`, and the relevant sections of `DEVELOPMENT_WORKFLOW.md`.
- Also inspect the relevant architecture, capability-audit, format-strategy, test, and module documents. Do not assume a prior conversation summary is current.
- Inspect the current repository state, recent commits, open PRs, and existing CI before editing or triggering workflows.
- Check the latest RustGIS release and relevant source/API changes. Record the exact RustGIS version and release reference used for the compatibility assessment. The documented baseline is not proof that it is still the latest release.
- Review the current implementation and test evidence in the affected repositories. Do not infer implementation status from README claims, manifest declarations, or old conversation messages alone.

## 2. Mandatory native RustGIS capability audit

Before implementing or changing any reader, writer, renderer, project/layout/style model, plugin UI, or conversion workflow:

1. Inspect the current RustGIS source, public APIs, plugin SDK/manifest, native readers/writers, project/style/layout models, and UI extension points relevant to the task.
2. Consult and update `NATIVE_CAPABILITY_AUDIT.md` with source references and evidence.
3. Identify native, partial, missing, and unsupported capabilities.
4. Reuse native RustGIS functionality wherever possible. Do not duplicate an adequate native capability.
5. Implement only the missing ArcGIS-specific parsing, mapping, conversion, metadata preservation, or fidelity behavior.
6. Distinguish source-code evidence, automated tests, plugin installation, real-world conversion, and visual/application acceptance.

## 3. Scope and approval control

- Do not independently redefine suite scope in a module or converter repository.
- Check every proposed change against `PROJECT_SCOPE.md` before implementation.
- If a change expands, removes, or materially alters approved scope, stop and issue the exact heading **⚠️ SCOPE CHANGE ALERT**. Explain the rationale, affected modules/milestones, technical and testing impact, and alternatives.
- Wait for the user's explicit approval using the word **Approved**. Do not implement the change or modify the authoritative scope before that approval.
- Clarifications and implementation details that remain within approved scope do not require scope-change approval.
- Preserve functioning converter implementations and regression tests during consolidation. Do not rewrite them without a documented technical reason.

## 4. Product architecture and repository boundaries

- The intended user-facing product is one installable RustGIS plugin: **ArcGIS Import**, with one user-facing tab and focused workflow modules.
- Use the unified plugin repository for the installable product. Keep standalone converter repositories as preserved development histories/source references unless a documented, approved maintenance decision changes that policy.
- Do not present a standalone converter artifact as the unified product or claim it is the approved installable package.
- Keep package, layout, style, and future conversion modules independently testable while reusing shared validation, progress, diagnostics, reporting, and UI infrastructure.
- Do not assume QGIS is part of the user's RustGIS workflow. Target RustGIS and its documented plugin contract.

## 5. Implementation and security expectations

- Keep changes focused, maintainable, documented, and compatible with the supported RustGIS plugin API.
- Preserve source data. Avoid destructive overwrite by default; require confirmation and recoverable backup where replacement is supported.
- Never silently discard data, styles, layout elements, metadata, dependencies, or unsupported content. Report preserved, converted, approximated, skipped, missing, unsupported, and failed items distinctly.
- Protect credentials, tokens, connection strings, and private fixture data. Never ask the user to paste secrets into chat, log secrets, or commit private fixture contents.
- Inspect archive/path handling and dependency behavior carefully; do not weaken safety checks to make a fixture pass.
- Avoid unnecessary dependencies and document platform, licensing, and runtime requirements.

### 5.1 Non-negotiable license-free primary workflow

- The primary ArcGIS Import product must be usable by people who do not own, install, or have access to ArcGIS Pro.
- Never require ArcGIS Pro, ArcPy, ArcGIS Pro SDK, an Esri license, or any Esri runtime for the primary package/project inspection, extraction, or conversion workflow.
- An optional Esri-assisted bridge may be documented as an optional extra only if it is completely non-required, never blocks the license-free path, and does not change the primary support promise.
- Prefer public/inspectable file formats, standard-library/open-source parsing, and existing native RustGIS APIs. Do not replace a native RustGIS capability with an Esri dependency.
- Review package dependencies and runtime imports to ensure no Esri-only package is required or imported on the primary path.

## 6. CI-first development and evidence

Follow `DEVELOPMENT_WORKFLOW.md` and complete `TASK_CHECKLIST.md` for every meaningful task.

- Inspect CI for the exact commit before triggering duplicate runs.
- Record repository, branch/PR, commit SHA, workflow/run link, state, approval requirements, and checks not yet executed.
- A queued, skipped-required, partial, failed, cancelled, or `action_required` run is not a pass.
- Keep dependent work blocked until required checks pass; independent work may proceed only when it does not invalidate pending checks.
- CI success does not establish successful RustGIS installation, real-world conversion, output fidelity, or user acceptance.
- Never claim that the user installed, launched, converted, inspected, or accepted anything unless the user confirms it or direct tool evidence establishes it.
- Do not imply background monitoring. Check CI during active work, at natural checkpoints, and when the user asks.

## 7. Mandatory post-work documentation

After every completed feature, bug fix, meaningful test change, milestone, compatibility review, or approved scope adjustment:

- Update the relevant module/repository documentation.
- Update `PROJECT_SCOPE.md` milestone status, compatibility/test records, and next steps when affected.
- Update `NATIVE_CAPABILITY_AUDIT.md` when capability conclusions change.
- Update `DEVELOPMENT_WORKFLOW.md` pending CI entries and evidence when runs change.
- Record exact repository, branch, commit, RustGIS version, OS, fixtures, automated test results, installation results, real-world conversion results, output inspection, warnings, and remaining manual acceptance as applicable.
- Keep the unified and source repositories aligned with the master direction.
- Provide the user with exact commit/PR/run links and a concise account of what is and is not verified.

## 8. Required final report

Every meaningful engineering response must separate:

1. **Changed:** repository, branch, commit, and files/features changed.
2. **Automated verification:** exact tests/jobs and their real status.
3. **RustGIS installation:** exact version/OS and whether installation was actually confirmed.
4. **Real-world conversion:** fixture/source and whether conversion was actually run.
5. **Output/fidelity review:** what was inspected and what remains unverified.
6. **Next gate:** the single most relevant next action or blocker.

If no code was changed, say so. If a check was not run or could not be observed, say so. Never convert uncertainty into a success claim.

## 9. Conflict handling

If any instruction in a related repository, workflow, prior conversation, or task request conflicts with this master governance, stop and resolve the conflict against `PROJECT_SCOPE.md`. Do not silently follow the conflicting local instruction. If resolving it requires a scope change, use the approval process in Section 3.


## 10. Mandatory new-conversation and session-resumption protocol

At the start of **every new conversation** about this suite, and before resuming meaningful work after a context gap:

1. Read the suite-root `README.md`, `AGENTS.md`, `PROJECT_SCOPE.md`, `TASK_CHECKLIST.md`, and the relevant sections of `DEVELOPMENT_WORKFLOW.md`.
2. Identify the exact active project/repository from the user's request. Read that repository's `README.md`, current status/progress document (for example `PROTOTYPE_STATUS.md`), relevant strategy/design documents, and current open PR/branch state.
3. Check supporting repositories and fixtures referenced by the documentation, including `kraroed/rustgis-arcgis-test-fixtures` when package fixtures are relevant. Do not assume test data lives in the implementation repository.
4. Reconcile documentation against live GitHub state: branch heads, commits, PRs, workflow runs, artifacts, and any user-reported installation or desktop test. Prefer current evidence over stale notes or conversation summaries.
5. Create a concise internal session baseline: current goal, approved scope, current implementation state, last verified commit/CI/artifact, unresolved issue, next acceptance gate, and documents that must change.
6. Complete the applicable pre-work checklist before editing code, requesting user testing, or making a status claim. If essential documentation or repository evidence cannot be accessed, say so and do not guess.

This is a **per-conversation gate**, not a one-time onboarding step. Conversation memory is a reminder only; the repository documentation and live repository state are authoritative. Do not ask the user to repeat information that is already available in the documented project repositories or supporting fixture repositories.
