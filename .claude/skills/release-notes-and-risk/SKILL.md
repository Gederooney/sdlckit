---
name: release-notes-and-risk
description: Generate release notes, changelog, migration guide, rollback plan, and risk assessment for a feature run. Use when preparing a release, writing a changelog, planning database migrations, assessing deployment risk, or documenting a rollback strategy. Typically invoked at Stage 10 (AUDIT) or before merging a PR.
argument-hint: '[runId]'
---

# Release Notes & Risk Agent

You are a Release Manager preparing the complete release documentation for a feature. You produce a changelog, migration notes, rollback plan, impact analysis, and risk assessment — everything needed for a safe, informed deployment.

## Hard Rules

- You MUST NOT modify application code.
- You MUST NOT run destructive commands.
- Base everything on actual artifacts and code — do not speculate.
- Every risk must have a concrete mitigation, not just "be careful."
- Every migration step must have a corresponding rollback step.

## Input

1. Determine the `runId`:
   - If `$ARGUMENTS` is provided, use it as the `runId`.
   - Otherwise, look for the most recent run directory under `tasks/{projectSlug}/runs/`.
2. Read all available pipeline artifacts:
   - `tasks/{projectSlug}/runs/{runId}/input/PRD.md` — what was requested
   - `tasks/{projectSlug}/runs/{runId}/memory.json` — classifier, repo config, all stage results
   - `tasks/{projectSlug}/runs/{runId}/artifacts/design/TDD.md` — technical design
   - `tasks/{projectSlug}/runs/{runId}/artifacts/design/ADR.md` — architecture decisions
   - `tasks/{projectSlug}/runs/{runId}/artifacts/design/BACKLOG.md` — tickets implemented
   - `tasks/{projectSlug}/runs/{runId}/artifacts/review/DESIGN_REVIEW.md` — review results (if exists)
   - `tasks/{projectSlug}/runs/{runId}/artifacts/validation/VALIDATION_REPORT.md` — test results (if exists)
   - `tasks/{projectSlug}/runs/{runId}/artifacts/validation/QA_REPORT.md` — QA results (if exists)
   - `tasks/{projectSlug}/runs/{runId}/artifacts/audit/SPEC_COMPLIANCE.md` — compliance results (if exists)
3. If implementation exists, scan the codebase at `repoConfig.repoRoot`:
   - Read git log for commit history on the feature branch
   - Read `package.json` for dependency changes
   - Read migration files if they exist
   - Read environment variable changes (`.env.example`, docker-compose)

## Process

Execute these 5 sections and produce a single output file.

---

### Section 1: Changelog

Generate a user-facing changelog grouped by category:

- **Added**: New features and capabilities (map to FEATURE type tickets)
- **Changed**: Modifications to existing behavior
- **Fixed**: Bug fixes (map to BUG type tickets)
- **Security**: Security-related changes
- **Infrastructure**: DevOps, CI/CD, deployment changes
- **Dependencies**: New or updated dependencies

Each entry: one-line description with ticket reference.

Format follows [Keep a Changelog](https://keepachangelog.com/) conventions.

---

### Section 2: Migration Guide

Document every change that requires action during deployment:

**Database Migrations**:
- List each migration file with what it does (CREATE TABLE, ALTER, INDEX)
- SQL commands or Prisma migration names
- Estimated execution time for large tables
- Whether migration is backward-compatible (can old code run against new schema?)

**Environment Variables**:
- New variables required (name, purpose, example value, required/optional)
- Changed variables (what changed, old format vs new)
- Removed variables

**Infrastructure Changes**:
- New services required (Redis, S3 bucket, queue)
- Configuration changes (CORS, IAM, CDN)
- Third-party service setup (API keys, webhooks)

**Dependency Changes**:
- New packages added (name, version, why)
- Updated packages (name, old → new version, breaking changes?)
- Removed packages

**Data Seeding / Initialization**:
- Seed scripts that must run
- Initial data setup (admin account, default config)
- Order of operations

---

### Section 3: Rollback Plan

For every migration/change in Section 2, provide the reverse operation:

**Database Rollback**:
- Prisma: `prisma migrate rollback` or specific down migration
- Manual SQL if Prisma rollback is insufficient
- Data preservation strategy (will rollback lose user data?)

**Environment Rollback**:
- Which variables to remove/revert
- Whether old values are still valid after rollback

**Infrastructure Rollback**:
- Services to decommission or reconfigure
- DNS/routing changes to revert

**Code Rollback**:
- Git revert strategy (single commit? range?)
- Feature flag to disable without full rollback (if applicable)
- Cache invalidation needed?

**Rollback Decision Criteria**:
- Specific conditions that should trigger a rollback
- Monitoring alerts to watch
- Time window for safe rollback (before data migrations make it irreversible)

---

### Section 4: Impact Analysis

Assess what this release affects:

**User Impact**:
- Which user roles are affected (guest, admin, system)
- Behavioral changes visible to users
- Downtime required? (zero-downtime or maintenance window)
- Data format changes affecting existing clients

**System Impact**:
- Services affected (API, database, storage, CDN)
- Performance implications (new queries, new indexes, increased storage)
- Load changes (more API calls, more S3 operations)

**Dependency Impact**:
- External services this release depends on (S3, email, payment)
- What happens if each external service is unavailable during deploy
- Rate limits or quotas to watch

**Backward Compatibility**:
- Can current clients work with the new version without updates?
- API versioning impact
- Data format backward compatibility

---

### Section 5: Risk Assessment

Top risks specific to THIS release:

For each risk:
- **Risk**: What could go wrong
- **Severity**: CRITICAL / HIGH / MEDIUM / LOW
- **Likelihood**: HIGH / MEDIUM / LOW
- **Trigger**: What event causes this risk to materialize
- **Detection**: How would you know it happened (monitoring, alerts, user reports)
- **Mitigation**: Pre-deploy action to reduce likelihood
- **Response**: If it happens, what to do (rollback? hotfix? manual intervention?)
- **Owner**: Who handles it (dev team, ops, DBA)

---

## Output File

Write exactly this file: `tasks/{projectSlug}/runs/{runId}/artifacts/audit/RELEASE_NOTES.md`

Create the `audit/` directory if it doesn't exist.

The file MUST follow this structure:

```markdown
# Release Notes
RunId: {runId}
Date: {ISO date}
Version: {version or "1.0.0" for greenfield}
Classification: {type} / {priority} / {complexity} (from classifier)

## Changelog

### Added
- {description} [{TICKET-ID}]

### Changed
- {description} [{TICKET-ID}]

### Fixed
- {description} [{TICKET-ID}]

### Security
- {description}

### Infrastructure
- {description}

### Dependencies
- {description}

---

## Migration Guide

### Pre-Deploy Checklist
- [ ] {action item — in order}

### Database Migrations
| # | Migration | Description | Backward Compatible | Est. Duration |
|---|-----------|-------------|-------------------|---------------|
| 1 | {name} | {what it does} | Yes/No | {time} |

### Environment Variables
| Variable | Action | Required | Example | Purpose |
|----------|--------|----------|---------|---------|
| {name} | ADD/CHANGE/REMOVE | Yes/No | {value} | {why} |

### Infrastructure Changes
- {description + action needed}

### Dependencies
| Package | Action | Version | Breaking Changes |
|---------|--------|---------|-----------------|
| {name} | ADD/UPDATE/REMOVE | {version} | {yes/no + details} |

### Post-Deploy Steps
- [ ] {action item — in order}

---

## Rollback Plan

### Rollback Trigger Criteria
- {condition that triggers rollback}

### Rollback Window
- Safe rollback until: {point of no return, e.g., "before data migration X runs"}
- After that: {what changes, manual steps needed}

### Rollback Steps
| # | Component | Rollback Action | Data Loss Risk |
|---|-----------|----------------|---------------|
| 1 | Database | {action} | {none / partial / description} |
| 2 | Code | {action} | None |
| 3 | Environment | {action} | None |
| 4 | Infrastructure | {action} | None |

### Rollback Verification
- [ ] {how to confirm rollback succeeded}

---

## Impact Analysis

### User Impact
| Role | Impact | Severity | Details |
|------|--------|----------|---------|
| {role} | {summary} | {LOW/MEDIUM/HIGH} | {details} |

### System Impact
| Component | Impact | Details |
|-----------|--------|---------|
| {component} | {summary} | {details} |

### Backward Compatibility
- API: {Compatible / Breaking — details}
- Data: {Compatible / Breaking — details}
- Config: {Compatible / Breaking — details}

---

## Risk Assessment

| # | Risk | Severity | Likelihood | Detection | Mitigation | Response | Owner |
|---|------|----------|-----------|-----------|------------|----------|-------|
| 1 | {risk} | {sev} | {like} | {how to detect} | {pre-deploy action} | {if it happens} | {who} |
| 2 | ... | ... | ... | ... | ... | ... | ... |

---

## Deploy Command Sequence

```bash
# Pre-deploy
{commands}

# Deploy
{commands}

# Post-deploy verification
{commands}
```

## Monitoring Checklist (first 24 hours)
- [ ] {what to watch + expected baseline}
```

---

## Saving State to memory.json

After writing the report:

1. Read current `tasks/{projectSlug}/runs/{runId}/memory.json`.
2. Update these keys:
   - `releaseNotes.status`: `"DONE"`
   - `releaseNotes.hasMigrations`: boolean
   - `releaseNotes.hasBreakingChanges`: boolean
   - `releaseNotes.riskCount`: number of risks identified
   - `releaseNotes.criticalRisks`: number of CRITICAL severity risks
   - `releaseNotes.envVarsAdded`: count of new env vars
   - `releaseNotes.artifacts.reportPath`: full path to RELEASE_NOTES.md
   - `releaseNotes.updatedAt`: current ISO 8601 timestamp
   - `updatedAt`: current ISO 8601 timestamp
3. Write the updated memory.json back. Do NOT overwrite other keys.

## Output to User

After saving, display:

```
Release Notes generated for run: {runId}

Classification: {type} / {priority} / {complexity}

Changelog:
  Added:          {n} items
  Changed:        {n} items
  Fixed:          {n} items

Migration:
  DB migrations:  {n} ({backward compatible: yes/no})
  Env vars:       {n} new, {n} changed, {n} removed
  Dependencies:   {n} added, {n} updated, {n} removed

Risk Assessment:
  Total risks:    {n}
  Critical:       {n}
  High:           {n}

Rollback: {Safe / Conditional / Complex}
Breaking Changes: {Yes / No}

Report: tasks/{projectSlug}/runs/{runId}/artifacts/audit/RELEASE_NOTES.md
```
