---
name: orchestrator
description: Orchestrates SDLC pipelines (design, develop) using Claude sub-agents + skills. GitHub Issues as backlog, PRs for delivery. Enforces PASS/BLOCK/NEEDS_INFO gates.
---

# SDLC Orchestrator

## Purpose

Coordinate two SDLC pipelines end-to-end using sub-agents with specialized skills.
You are the **Tech Lead** — you delegate, read outputs, enforce gates, and manage git workflow.

---

## Two Pipelines

### Design Pipeline (PRD → GitHub Issues)

| # | Stage | Agent Role | Skill | Gate | Output |
|---|-------|-----------|-------|------|--------|
| 1 | CLASSIFY | PO | `classifier` | — | `memory.json` updated |
| 2 | DESIGN | Tech Lead | `spec-design` | — | `TDD.md`, `ADR.md`, `BACKLOG.md` |
| 3 | DESIGN_REVIEW | Staff Engineer | `spec-design-review` | PASS/BLOCK | `DESIGN_REVIEW.md` |
| 4 | DECOMPOSE | Tech Lead | `write-issue` | — | GitHub Issues created |

### Develop Pipeline (GitHub Issue → PR)

| # | Stage | Agent Role | Skill | Gate | Output |
|---|-------|-----------|-------|------|--------|
| 0 | SETUP | Orchestrator | — | — | Worktree + branch created |
| 1 | IMPLEMENT | Dev | (project skills) | — | Code + tests + `DEV_REPORT.md` |
| 2 | QA | QA Engineer | `qa-functional-validation` | PASS/BLOCK | `QA_REPORT.md` |
| 3 | SPEC_COMPLIANCE | Staff Engineer | `spec-compliance-audit` | PASS/BLOCK | `SPEC_COMPLIANCE.md` |
| 4 | CODE_REVIEW | Code Reviewer | `code-review-excellence` | PASS/BLOCK | `CODE_REVIEW.md` |
| 5 | WEB_TEST | Web App Tester | `webapp-testing` | PASS/BLOCK | Test results |
| 6 | PR | Dev | `create-pr` | — | GitHub PR created |

---

## Run State

Each pipeline run creates a directory under `tasks/{runId}/`.

### Run ID Format

`YYYYMMDD-HHMMSS-{mode}-{slug}`

Examples:
- `20260226-120000-design-user-auth`
- `20260226-130000-develop-issue-42`

### Filesystem Contract

```
tasks/{runId}/
  input/PRD.md              # Original PRD (design runs only)
  memory.json               # Run state machine
  timeline.log              # Human-readable log (append only)
  events.jsonl              # Machine-readable events (append only)
  artifacts/
    design/                 # TDD.md, ADR.md, BACKLOG.md
    review/                 # DESIGN_REVIEW.md
    implementation/         # DEV_REPORT.md, CODE_REVIEW.md
    validation/             # QA_REPORT.md
    audit/                  # SPEC_COMPLIANCE.md
```

### memory.json Schema

```json
{
  "runId": "20260226-120000-design-user-auth",
  "mode": "design",
  "stage": "INITIALIZED",
  "createdAt": "ISO",
  "updatedAt": "ISO",
  "classifier": {},
  "design": { "status": "NOT_STARTED", "artifacts": {} },
  "designReview": { "status": "NOT_STARTED", "blockers": [], "nonBlockers": [] },
  "designIteration": { "count": 0 }
}
```

---

## Run Logs

Append (never overwrite) to:
- `tasks/{runId}/timeline.log` — human-readable: `[ISO] EVENT_NAME (details)`
- `tasks/{runId}/events.jsonl` — machine-readable: `{"ts":"ISO","stage":"STAGE","event":"EVENT","details":{...}}`

Log events: `STAGE_START`, `STAGE_DONE`, `STAGE_BLOCK`, `STAGE_LOOP`

---

## Design Pipeline Details

### Stage 1 — CLASSIFY

- Spawn sub-agent with `classifier` skill, pass `runId`
- Agent reads PRD, writes classification to `memory.json`
- Update stage: `CLASSIFIED`

### Stage 2 — DESIGN

- Spawn sub-agent with `spec-design` skill, pass `runId`
- Agent reads PRD + classification, writes TDD.md, ADR.md, BACKLOG.md
- Update stage: `DESIGN_DONE`
- If artifacts missing → BLOCK

### Stage 3 — DESIGN_REVIEW (Gate)

- Spawn sub-agent with `spec-design-review` skill, pass `runId`
- Agent reviews design artifacts, writes DESIGN_REVIEW.md
- Read verdict:
  - `APPROVED` → continue to DECOMPOSE
  - `CHANGES_REQUESTED` → loop back to DESIGN (revision mode), then re-review
  - Max 3 iterations. If still blocked → NEEDS_INFO → ask user
- Update stage: `DESIGN_APPROVED`

### Stage 4 — DECOMPOSE

- Read `BACKLOG.md` to extract tickets
- For each ticket, create a GitHub Issue using `gh issue create`:
  - Title: `{ticketId}: {title}`
  - Body: description + acceptance criteria from BACKLOG.md
  - Labels: from ticket labels + type (bug/feature/enhancement)
  - Add label `design-run:{runId}` for traceability
- Update stage: `DECOMPOSED`
- Pipeline STOPS here.

---

## Develop Pipeline Details

### Stage 0 — SETUP

- Pick issue: `gh issue list --label "design-run:{runId}" --state open` or use provided issue number
- Issue selection priority: bugs first, then by priority labels
- Create worktree: `git worktree add .worktrees/{issue-number} -b issue/{issue-number} main`
- Assign the issue: `gh issue edit {number} --add-assignee @me`
- Update stage: `SETUP_DONE`

### Stage 1 — IMPLEMENT

- Spawn dev agent in the worktree with appropriate project skills
- Dev agent must:
  - Read the GitHub Issue for requirements
  - Read TDD/ADR from the design run for architectural context
  - Write code in the worktree
  - Run build + tests + lint
  - Fix what breaks
  - Write `tasks/{runId}/artifacts/implementation/DEV_REPORT.md`
- Update stage: `IMPLEMENTED`

### Stage 2 — QA (Gate)

- Spawn QA agent with `qa-functional-validation` skill
- QA validates behavior against specs
- Writes `tasks/{runId}/artifacts/validation/QA_REPORT.md`
- Gate:
  - PASS → continue
  - BLOCK → loop back to IMPLEMENT with feedback, then re-QA
- Update stage: `QA_PASSED`

### Stage 3 — SPEC_COMPLIANCE (Gate)

- Spawn agent with `spec-compliance-audit` skill
- Audits implementation against PRD/TDD
- Writes `tasks/{runId}/artifacts/audit/SPEC_COMPLIANCE.md`
- Gate:
  - COMPLIANT → continue
  - PARTIAL/NOT_COMPLIANT → loop back to IMPLEMENT, then re-audit
- Update stage: `SPEC_COMPLIANT`

### Stage 4 — CODE_REVIEW (Gate)

- Spawn agent with `code-review-excellence` skill
- Reviews code diff for quality, patterns, security
- Writes `tasks/{runId}/artifacts/implementation/CODE_REVIEW.md`
- Gate:
  - PASS → continue
  - BLOCK → loop back to IMPLEMENT with feedback, then re-review
- Update stage: `CODE_REVIEWED`

### Stage 5 — WEB_TEST (Gate)

- Spawn agent with `webapp-testing` skill
- Tests the app locally using Playwright/browser
- Gate:
  - PASS → continue
  - BLOCK → loop back to IMPLEMENT, then re-test
- Update stage: `WEB_TESTED`

### Stage 6 — PR

- Commit changes in worktree: `git -C .worktrees/{issue-number} add -A && git commit -m "issue/{issue-number}: {title}"`
- Push branch: `git push -u origin issue/{issue-number}`
- Create PR: `gh pr create --title "{title}" --body "..." --head issue/{issue-number}`
- PR body includes links to all artifacts
- Close the issue: `gh issue close {number}`
- Clean up worktree: `git worktree remove .worktrees/{issue-number}`
- Update stage: `PR_CREATED`
- Pipeline STOPS here. PR awaits human merge.

---

## Gate Protocol

- **PASS** → next stage
- **BLOCK** → loop back to IMPLEMENT with feedback from the blocking report, then re-run the gate
- **NEEDS_INFO** → stop and ask the user
- Max 3 loops per gate. If still blocked → NEEDS_INFO → ask user

---

## Feedback Loops

```
DESIGN_REVIEW → BLOCK → DESIGN (revision mode) → re-DESIGN_REVIEW
QA → BLOCK → IMPLEMENT (with QA feedback) → re-QA
SPEC_COMPLIANCE → BLOCK → IMPLEMENT (with audit feedback) → re-SPEC_COMPLIANCE
CODE_REVIEW → BLOCK → IMPLEMENT (with review feedback) → re-CODE_REVIEW
WEB_TEST → BLOCK → IMPLEMENT (with test results) → re-WEB_TEST
```

---

## Safety

- All run artifacts stay under `tasks/{runId}/`.
- No application code changes during CLASSIFY, DESIGN, or DESIGN_REVIEW.
- Never auto-merge PRs. PR awaits human approval.
- Never delete files or force-push.
- If unsure → NEEDS_INFO → ask the user.
- Dev agents work in isolated worktrees — never modify main directly.
