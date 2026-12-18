# TASK_CHECKLIST.md
# RustGIS ArcGIS Interoperability — task gate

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
- [ ] Audit relevant native RustGIS functionality and record source evidence in `NATIVE_CAPABILITY_AUDIT.md`.
- [ ] Identify existing converter code/tests to preserve and reuse.
- [ ] Define acceptance criteria, affected platforms, tests, fixtures, and manual RustGIS checks.
- [ ] Check for secrets/private data and ensure they will not be exposed or committed.

## Implementation gate

- [ ] Keep the change within approved scope and repository boundaries.
- [ ] Reuse native RustGIS functionality; avoid duplicate capabilities.
- [ ] Preserve source files and protect against destructive overwrite.
- [ ] Report unsupported/approximated/skipped content; do not silently lose information.
- [ ] Add or update focused automated tests and regression tests.
- [ ] Keep changes isolated from unrelated pending CI work.

## Post-work gate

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
- [ ] Plugin installs in the target RustGIS version (recorded separately).
- [ ] User launches and exercises the workflow in the actual RustGIS desktop application (recorded separately).
- [ ] A representative real-world source is converted (recorded separately).
- [ ] Output is opened and inspected against the source (recorded separately).
- [ ] Unsupported content, approximations, warnings, and regressions are reviewed.
- [ ] All applicable phase acceptance criteria in `PROJECT_SCOPE.md` are met.

A task may be useful and complete as an implementation step while acceptance remains pending. In that case, explicitly record the outstanding gates and do not mark the milestone accepted.
