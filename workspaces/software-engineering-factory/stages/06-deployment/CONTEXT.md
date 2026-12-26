# Stage 06: Deployment

Deploy a tested release through the required gates, run a smoke check, and produce a deployment record.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Repository | Tested revision on the release branch or tag | Current code state | Release candidate |
| Stage 05 | `../05-testing/output/[slug]-test-report.md` | Status and "Release Recommendation" | Deployment gate for non-prototype runs |
| Run flags | `../../shared/run-flags.md` | "Run Flags", "Stage Conditions", "Gates and Loops" | `IS_PROTOTYPE` and `IS_DEPLOYED` rules |
| Reference | `../../shared/repo-conventions.md` | "SemVer and Changelog", "Repository Hygiene" | Version and release notes |
| Reference | `../../shared/security-baseline.md` | "Secrets", "Deployment Security" | Safe deployment controls |
| Reference | `../../shared/agent-escalation-policy.md` | "Production Approval Gate" | Required human approval before production |
| Reference | `../../shared/traceability-conventions.md` | "ID Scheme", "Frontmatter" | `DEP` IDs and links |
| Reference | `references/deployment-gate-checklist.md` | Full file | All gates to verify before deploying |
| Reference | `references/smoke-check-template.md` | Full file | Required smoke check and record |
| Reference | `references/deployment-record-format.md` | Full file | Required output structure |
| Tool guides | `../../shared/tool-setup/CONTEXT.md` and `../01-requirements/output/tool-setup/` | Guides for cloud CLI, CI/CD, containers, smoke-check tools | Verify tools and access |
| Skills | `../../skills/playwright-skill/SKILL.md`, `../../skills/appmap-review/SKILL.md` | `SKILL.md` and needed rules | Post-deploy smoke checks and behavior review |

## Process

1. Check the stage condition. If `IS_PROTOTYPE` is true and Deployment was not opted into, skip this stage by default. For a non-prototype run, require a Stage 05 report with overall result `PASS` (frontmatter status `pass`). For a prototype that opts into Deployment, plan a smoke check. Stop if the gate is not met.
2. Verify required tools and access. Read the release candidate, test report, and gate checklist.
3. Prepare the release version and changelog per repo conventions. For production, obtain explicit human approval before deploying and record the approver and time.
4. Deploy to the configured environments. Run the smoke check and record the result. A prototype deploy must record its smoke check.
5. Assign `DEP` IDs. Record environment, version, commit, timestamps, approvals, smoke check result, and rollback path.
6. **[Checkpoint]** Present the deployment result for approve, revise, or skip. Production approval is separate and cannot be skipped.
7. Run the audit. If any check fails, revise before saving.
8. Save `output/[slug]-deployment-record.md`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Deployment record with gate evidence, smoke check, and status | Approve, request revisions, or skip the next optional stage |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Gate evidence | Non-prototype cites a Stage 05 report with overall result `PASS` (frontmatter status `pass`); prototype cites the smoke check plan |
| Production approval | Production deploy records explicit human approval name and timestamp before deploy |
| Smoke check | Smoke check has a result and evidence; prototype deploy records it |
| Release hygiene | Version, changelog, and commit reference follow repo conventions |
| Traceability | `DEP` IDs link to upstream `TEST` IDs and record environment and status |
| Rollback | Rollback method is documented and practical |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Deployed system | Configured deploy environments | Running release per environment |
| Deployment record | `output/[slug]-deployment-record.md` | Per `references/deployment-record-format.md`, with `DEP` IDs and smoke check |
