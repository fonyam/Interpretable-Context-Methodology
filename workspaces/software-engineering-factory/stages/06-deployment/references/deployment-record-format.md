# Deployment Record Format

Every Stage 06 output file follows this structure. Save as `output/[slug]-deployment-record.md`.

## Frontmatter

```yaml
---
id: [project-slug]-deployment
stage: 06-deployment
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [TEST IDs from the gating test report]
downstream: []
source: [test report path, repository tag or commit]
external:
  ci: [run URL, optional]
  other: [dashboard or release URLs]
---
```

Status values: `draft`, `in-review`, `deployed`, `failed`, `rolled-back`.

## Body Sections

### 1. Release Summary

State version, commit, release notes link, and target environments. Note whether this is a prototype deployment or a non-prototype deployment.

### 2. Gate Evidence

Record the checklist outcome with evidence. Cite the Stage 05 report ID, overall result `PASS`, and frontmatter status `pass` for non-prototype runs, or the smoke check plan for prototype runs. Note any stop-condition check.

### 3. Approvals

| Environment | Approver | Timestamp | Scope |
|-------------|----------|-----------|-------|
| production | [human name] | [ISO timestamp] | [DEP ID or release] |

Production approval is required before deploy. Approval for non-production is recorded as well.

### 4. Deployments

| DEP | Environment | Version | Commit | Deployed At | Status | Location |
|-----|-------------|---------|--------|-------------|--------|----------|
| DEP-001 | [env] | [semver] | [hash] | [ISO timestamp] | deployed | [URL or target] |

### 5. Smoke Check

Include the completed smoke check block from `references/smoke-check-template.md` for each deployed environment. Write "not applicable" only when the stage condition skipped deployment.

### 6. Rollback Plan

State the exact rollback command or procedure, the previous known-good version, and who can run it. Record any rollback executed with timestamp and result.

### 7. Post-Deploy Verification

Record checks run after the smoke window: health, logs, alerts, and monitoring dashboards. Note any follow-up incident IDs.

### 8. Traceability

Link each `DEP` ID to the `TEST` IDs that gated it and the `TASK` IDs included in the release.

## Rules

- Do not record a deployment as `deployed` before the smoke check passes.
- Record actual timestamps and version identifiers. Do not use relative dates.
- Never record secrets or full connection strings. Reference the secret name only.
- The deployment record is canonical for deployment state and `DEP` IDs. Stage 07 reads it as its primary input.
