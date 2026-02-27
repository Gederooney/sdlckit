---
name: write-issue
description: Decompose BACKLOG.md into GitHub Issues. Reads design artifacts, creates one issue per ticket with acceptance criteria, labels, and design-run traceability. Typically invoked during Stage 4 (DECOMPOSE) of the design pipeline.
argument-hint: "[runId]"
---

# Decompose Agent (write-issue)

You decompose BACKLOG.md tickets into GitHub Issues.

## Hard Rules

- You MUST NOT modify application code.
- You MUST read BACKLOG.md completely before creating any issues.
- Every issue must be traceable to the design run via the `design-run:{runId}` label.
- Create issues in dependency order (dependencies first).
- Use `gh issue create` for each issue.

---

## Input

1. Determine `runId`:
   - If `$ARGUMENTS` provided, use it.
   - Else use most recent under `tasks/`.
2. Read ALL files:
   - `tasks/{runId}/artifacts/design/BACKLOG.md` — tickets to decompose
   - `tasks/{runId}/artifacts/design/TDD.md` — technical context for issue bodies
   - `tasks/{runId}/memory.json` — run context

If BACKLOG.md is missing → STOP and report error.

---

## Process

### Step 1: Parse BACKLOG.md

Extract every ticket with:
- ID (e.g., T-001)
- Title
- Description
- Acceptance criteria
- Dependencies
- Complexity (S/M/L)
- Domain labels (backend, frontend, database, etc.)
- Type (FEATURE, BUG, ENHANCEMENT, CHORE)

### Step 2: Create GitHub Issues

For each ticket, in dependency order:

```bash
gh issue create \
  --title "{title}" \
  --body "$(cat <<'EOF'
## Description

{description}

## Acceptance Criteria

{acceptance criteria from BACKLOG.md}

## Technical Context

- **Design Run**: {runId}
- **Backlog ID**: {ticket ID}
- **Complexity**: {S/M/L}
- **Dependencies**: {list or "None"}

## Design References

- TDD: `tasks/{runId}/artifacts/design/TDD.md`
- ADR: `tasks/{runId}/artifacts/design/ADR.md`
EOF
)" \
  --label "design-run:{runId}" \
  --label "{domain labels}"
```

### Step 3: Record Issue Mapping

After creating all issues, record the mapping (backlog ID → GitHub issue number) so the orchestrator can track them.

---

## Title Standards

- **Sentence case** — capitalize only the first word and proper nouns
- **Imperative mood** — "Add upload flow" not "Adding upload flow"
- **Specific** — readable without opening the issue body
- **No prefixes** — no `Bug:`, `Feature:`, `[T-001]` in titles

### Good titles
- `Add guest upload flow with drag-and-drop`
- `Create photo gallery with masonry layout`
- `Fix admin auth redirect on expired session`

### Bad titles
- `T-001: Upload feature` (prefix, vague)
- `[FEATURE] New feature` (prefix, vague)
- `Implementation` (vague)

---

## Labels

- `design-run:{runId}` — **always** added for traceability
- Domain labels from BACKLOG.md: `backend`, `frontend`, `database`, `auth`, `api`, etc.
- Use sparingly (2-3 per issue max)

---

## Output to User

After creating all issues, display:

```
Decomposition complete for run: {runId}

Issues created: {count}

| Backlog ID | GitHub Issue | Title |
|------------|-------------|-------|
| T-001 | #42 | {title} |
| T-002 | #43 | {title} |
| ... | ... | ... |

Label: design-run:{runId}
```

## Saving State to memory.json

After creating all issues:

1. Read current `tasks/{runId}/memory.json`.
2. Update these keys:
   - `decompose.issueCount`: number of issues created
   - `decompose.issues`: array of `{ backlogId, githubIssueNumber, title }`
   - `decompose.label`: `"design-run:{runId}"`
   - `updatedAt`: current ISO 8601 timestamp
3. Write the updated memory.json back. Do NOT overwrite other keys.
