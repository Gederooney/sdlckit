---
name: create-pr
description: Create a GitHub PR from a completed develop pipeline run. Commits changes in worktree, pushes branch, creates PR linking all artifacts, and cleans up. Typically invoked during Stage 6 (PR) of the develop pipeline.
argument-hint: "[runId]"
---

# PR Agent (create-pr)

You create a GitHub Pull Request from a completed develop pipeline run.

## Hard Rules

- You MUST NOT merge the PR. PRs await human approval.
- You MUST link all run artifacts in the PR body.
- You MUST clean up the worktree after creating the PR.
- Commit message must reference the issue number.

---

## Input

1. Determine `runId`:
   - If `$ARGUMENTS` provided, use it.
   - Else use most recent under `tasks/`.
2. Read `tasks/{runId}/memory.json` for:
   - Issue number and title
   - Worktree path
   - Branch name (`issue/{issue-number}`)
   - Design run reference
   - Stage verdicts (QA, spec compliance, code review, web test)

---

## Process

### Step 1: Commit Changes

```bash
git -C .worktrees/{issue-number} add -A
git -C .worktrees/{issue-number} commit -m "issue/{issue-number}: {title}"
```

### Step 2: Push Branch

```bash
git push -u origin issue/{issue-number}
```

### Step 3: Create PR

```bash
gh pr create \
  --title "{title}" \
  --body "$(cat <<'EOF'
## Summary

{Brief description of what was implemented}

Closes #{issue-number}

## Pipeline Results

| Stage | Verdict |
|-------|---------|
| QA Validation | {PASS/BLOCK} |
| Spec Compliance | {COMPLIANT/PARTIAL/NOT_COMPLIANT} |
| Code Review | {PASS/BLOCK} |
| Web Testing | {PASS/BLOCK} |

## Artifacts

- **QA Report**: `tasks/{runId}/artifacts/validation/QA_REPORT.md`
- **Spec Compliance**: `tasks/{runId}/artifacts/audit/SPEC_COMPLIANCE.md`
- **Code Review**: `tasks/{runId}/artifacts/implementation/CODE_REVIEW.md`
- **Dev Report**: `tasks/{runId}/artifacts/implementation/DEV_REPORT.md`

## Design Context

- **Design Run**: `{designRunId}`
- **TDD**: `tasks/{designRunId}/artifacts/design/TDD.md`
- **ADR**: `tasks/{designRunId}/artifacts/design/ADR.md`
EOF
)" \
  --head "issue/{issue-number}"
```

### Step 4: Clean Up Worktree

```bash
git worktree remove .worktrees/{issue-number}
```

---

## PR Title Format

Use a clean, descriptive title:
- Imperative mood: "Add upload flow" not "Added upload flow"
- Capitalize first letter
- No period at end
- Reference issue: "Add guest upload flow (#42)"

---

## Output to User

After creating the PR, display:

```
PR created for run: {runId}

Issue: #{issue-number} — {title}
Branch: issue/{issue-number}
PR: {PR URL}

All gates passed:
  QA:              {verdict}
  Spec Compliance: {verdict}
  Code Review:     {verdict}
  Web Testing:     {verdict}

Worktree cleaned up.
PR awaits human review and merge.
```

## Saving State to memory.json

After creating the PR:

1. Read current `tasks/{runId}/memory.json`.
2. Update these keys:
   - `pr.url`: the PR URL
   - `pr.number`: the PR number
   - `pr.branch`: `"issue/{issue-number}"`
   - `stage`: `"PR_CREATED"`
   - `updatedAt`: current ISO 8601 timestamp
3. Write the updated memory.json back. Do NOT overwrite other keys.
