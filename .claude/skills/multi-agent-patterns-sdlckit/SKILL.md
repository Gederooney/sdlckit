---
name: multi-agent-patterns
description: Use when designing multi-agent systems, supervisor patterns, swarms, context isolation, agent handoffs, sub-agents, or parallel execution. This version is optimized for sdlckit.ai SDLC automation using Claude Code + Skills + filesystem as coordination.
---

# Multi-Agent Architecture Patterns (sdlckit.ai edition)

This skill focuses on **making multi-agent architectures executable** for an automated SDLC pipeline. The main benefit is **context isolation**, and the main coordination mechanism is the **filesystem** (shared artifacts) to avoid supervisor context bloat and "telephone game" paraphrasing.

---

## Activation Triggers

Activate when:

- SDLC pipeline uses **sub-agents** (QA/Review/Audit) for independence
- Tasks can run in parallel (dev + docs + QA plan + review prep)
- You need objective gates (PASS/BLOCK) before continuing

---

## Core Principle: Filesystem as Shared State

All agents MUST coordinate via deterministic artifacts:

### Canonical locations

- `specs/<feature>/` : spec artifacts (spec/plan/tasks)
- `reports/<feature>/` : independent reviews, audits, QA reports
- `reports/<feature>/state.json` : pipeline state snapshot (optional)

Agents must **read inputs from** `specs/<feature>/` and **write outputs to** `reports/<feature>/`.

This prevents:

- supervisor context overload
- paraphrase loss
- hidden assumptions

---

## Standard Roles (do not anthropomorphize)

These are context partitions:

1. **Lead (Supervisor)**  
   Owns state machine, calls skills, spawns sub-agents.
2. **Dev (Execution)**  
   Implements tasks, runs tests, commits.
3. **QA (Validation)**  
   Generates QA plan, adds edge/negative tests, runs suites.
4. **Reviewer (Quality/Security)**  
   Reviews diffs, flags must-fix, checks standards.
5. **Spec Auditor (Compliance)**  
   Checks acceptance criteria vs code/tests.

---

## Handoff Protocol (MANDATORY)

### Each sub-agent output MUST include:

**Header**

- `status: PASS | BLOCK | NEEDS_INFO`
- `blockers: []` (empty if PASS)
- `must_fix: []` (empty if PASS)
- `evidence:` links to files/commands run (e.g. test commands)

**Body**

- Findings + recommended changes
- Exact file paths + suggested edits

### Output filenames (fixed)

- `reports/<feature>/spec-review.md`
- `reports/<feature>/architecture-review.md`
- `reports/<feature>/qa-report.md`
- `reports/<feature>/review.md`
- `reports/<feature>/spec-audit.md`
- `reports/<feature>/executive-summary.md`

---

## Supervisor Pattern (SDLC State Machine)

The Lead MUST run the pipeline as a deterministic sequence of gates:

1. **Spec generation** (speckit)
2. **Spec clarify** (speckit)
3. **Spec review** (sub-agent) → gate
4. **Plan** (speckit)
5. **Architecture review** (sub-agent) → gate
6. **Tasks** (speckit)
7. **Cross-analyze** (speckit) → gate if blockers
8. **Dev implement** (sub-agent or speckit implement)
9. **QA validate** (sub-agent) → gate
10. **Code review** (sub-agent) → gate
11. **Spec audit** (sub-agent) → gate
12. **Executive summary** (Lead) → final output to user

### Gate logic

- If any report has `status: BLOCK` → return to the phase that produced the defect.
- If `NEEDS_INFO` → stop and ask the user only the minimal missing info.

---

## Anti “Telephone Game” (File-based)

To avoid losing fidelity:

- Sub-agents write their full verdict into `reports/<feature>/*.md`
- Lead MUST reference those artifacts directly.
- Lead SHOULD NOT paraphrase critical blockers; copy the bullet points and file paths verbatim (≤ 25 words per quote if needed).

---

## Parallelization Rules

Use parallel agents ONLY when:

- tasks are independent
- files touched do not overlap heavily

Recommended parallel bundles:

- Dev implements while QA drafts `qa-plan` (based on spec)
- Reviewer prepares review checklist while Dev codes
- Auditor prepares acceptance criteria checklist while QA runs tests

---

## Consensus / Conflict Resolution

If agents disagree:

1. Prefer evidence-based rules:
   - tests output
   - reproducible commands
   - spec acceptance criteria
2. Use an adversarial mini-debate:
   - Reviewer critiques Dev
   - QA critiques both
3. Lead decides based on:
   - compliance with spec
   - test results
   - risk profile

No majority voting without evidence.

---

## Failure Modes (SDLC oriented)

### Supervisor bottleneck

Mitigation: Lead reads only:

- latest spec/plan/tasks
- reports summaries (headers + blockers)
  Not full diffs unless necessary.

### Divergence

Mitigation: every agent must start by restating:

- its scope
- its expected output file
- its gate criteria

### Error propagation

Mitigation: never proceed if:

- QA status != PASS
- Spec audit status != PASS

---

## Implementation Notes (Claude Code + Skills)

- Lead spawns sub-agents and assigns **skills** explicitly:
  - QA: `webapp-testing`, `error-handling-patterns`
  - Reviewer: `code-review-excellence`, `coding-standards`
  - Architect: `senior-architect`, `architecture-decision-records`
  - Dev: `senior-backend`/`frontend-dev` etc.
- All agents MUST write artifacts to filesystem and stop.

---

## Definition of Done (DoD)

Pipeline is done ONLY if:

- All gates PASS
- Reports exist
- Executive summary includes:
  - how to run tests
  - risks
  - migration notes (if any)
  - manual test checklist

---
