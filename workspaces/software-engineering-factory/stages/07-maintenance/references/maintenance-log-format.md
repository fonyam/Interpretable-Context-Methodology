# Maintenance Log Format

Every Stage 07 output file follows this structure. Save as `output/[slug]-maintenance-log.md`.

## Frontmatter

```yaml
---
id: [project-slug]-maintenance
stage: 07-maintenance
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [DEP IDs]
downstream: [INC IDs, backlog item IDs]
source: [deployment record path]
external:
  tracker: [backlog item IDs or URLs]
  observability: [dashboard or incident links, or none]
---
```

Status values: `draft`, `in-review`, `active`, `archived`.

## Body Sections

### 1. Monitoring Window and Sources

State the review window, observable sources checked, and any signals not available. When no observability tool is configured, list the application logs, CI output, deployment checks, or user reports used and record the missing signals as a monitoring gap.

### 2. Incidents and Requests

| INC | Type | Severity | Status | Detected | Responded | Mitigated | Resolved | Affected |
|-----|------|----------|--------|----------|-----------|-----------|----------|----------|
| INC-001 | bug | S3 | resolved | [timestamp] | [timestamp] | [timestamp] | [timestamp] | [service or users] |

Type values: `bug`, `security`, `dependency`, `feature`, `question`. Status values follow `shared/traceability-conventions.md`.

### 3. Incident Details

Use one block per incident that needed investigation or action:

```markdown
### INC-001: [Short summary]

- **Source and evidence:** [alert, report, log query, or link]
- **Reproduction:** [steps or test link]
- **Root cause:** [confirmed cause or current hypothesis]
- **Actions:** [attempts, commits, PRs, with timestamps]
- **SLA clock:** [response and patch status against policy]
- **Resolution or next owner:** [fix, patch version, backlog ID, or escalation]
```

### 4. Escalations

| INC | Severity | Trigger | Decision | Decided By | Timestamp |
|-----|----------|---------|----------|------------|-----------|
| INC-002 | S1 | [why escalated] | [decision] | [human name] | [timestamp] |

Include or link the escalation package for each row.

### 5. Patch Releases

| Patch | Version | INC | PR | Verification | Deployment |
|-------|---------|-----|----|--------------|------------|
| [patch ID] | [semver] | INC-001 | [link] | [test evidence] | [DEP ID or not deployed] |

### 6. Backlog Intake

| Backlog ID | Type | Summary | Upstream INC or triage ID | Bypassed Requirements | Tracker |
|------------|------|---------|---------------------------|-----------------------|---------|
| [ID] | bug | [summary] | INC-003 | yes | [tracker ID or URL or none] |

Every row notes `Bypassed Requirements: yes`. These items are consumed by Stage 03 in a later run by ID only.

### 7. Retro and Follow-Ups

Record lessons, recurring root causes, and follow-up actions with owners. Write "none" when empty.

## Rules

- Every incident has a unique `INC` ID, severity, status, actions, and SLA timestamps.
- Record actual timestamps. Do not backdate or omit an SLA breach.
- Never write a Stage 03 file path. Use backlog IDs and tracker links only.
- Do not include secrets, credentials, or personal data in logs or links.
- Keep the maintenance log as the canonical record of incidents, patches, and backlog intake for this run.
