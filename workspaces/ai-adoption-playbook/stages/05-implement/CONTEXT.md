# Implement

Deploy the validated workflow into the client's environment and enable the team.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 04 | `../04-test/output/validation-qa-report.md` | Full file | Validate sign-off and known limitations |
| Stage 03 | `../03-build/output/workflow-build-package/` | Deployable assets and build manifest | Assets to deploy into the client environment |
| Stage 01 | `../01-assess/output/adoption-gap-readiness-report.md` | "Adoption Baseline and Metrics" section | Source baseline for post-launch comparison |
| Reference | `references/rollout-change-management.md` | Full file | Plan phased rollout and adoption |
| Reference | `references/training-templates.md` | Full file | Deliver team training |
| Reference | `references/deployment-access-checklist.md` | Full file | Configure environment, access, go-live |
| Reference | `references/baseline-update-guide.md` | Full file | Measure post-launch baseline |
| Reference | `../../shared/methodology-quality-standards/deployment-enablement-pack-template.md` | Full file | Pack structure |
| Reference | `../../shared/reusable-templates/sop-template.md` | Full file | Update client SOPs |
| Tool setup | `../../shared/setup-guides/zapier-sdk-setup.md` | Full file (when Zapier is used) | Confirm Zapier deployment |

## Process

1. Confirm the Validation & QA Report sign-off recommendation and note known limitations.
2. Deploy the validated Workflow Build Package into the client environment using the deployment and access checklist.
3. Enable the team: deliver training, update SOPs, and record access and configuration details.
4. Using `references/baseline-update-guide.md`, measure the same Stage 01 baseline metrics over the agreed window, record values and sources, and explain variances against targets.
5. Run the audit, then write the Deployment & Enablement Pack to `output/`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 2 | Deployment checklist results and go-live status | Approve go-live and rollout pace |
| 4 | Post-launch baseline compared with Stage 01 metrics, targets, measurement window, and variances | Confirm benefits-realization result and corrective actions before handoff |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Sign-off respected | Deployment follows the QA recommendation; known limitations are addressed or accepted |
| Deployment record | Checklist records environment, permissions, credentials location, and go-live status |
| Enablement evidence | Training session records and updated SOPs are included |
| Baseline comparability | Post-launch metrics use the same definitions, sources, and measurement window as Stage 01; variances and targets are stated |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Deployment & Enablement Pack | `output/deployment-enablement-pack.md` | Markdown: rollout checklist and deployment record, access/config notes, training materials, updated SOPs, post-launch baseline measurement |
