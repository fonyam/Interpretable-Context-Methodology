# Support

Monitor, maintain, and optimize the live workflow for retained clients. Run only when the client retains ongoing support.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 06 | `../06-hand-off/output/client-ai-workflow-playbook-handoff-pack.md` | Full file | Ownership, runbooks, maintenance calendar, improvement backlog |
| Client operations | Live operational metrics and data | Ongoing | Monitor health and optimize the live workflow |
| Reference | `references/dashboard-monitoring-spec.md` | Full file | Define health metrics, sources, thresholds |
| Reference | `references/incident-response-sop-template.md` | Full file | Maintain incident response procedures |
| Reference | `references/severity-escalation-definitions.md` | Full file | Classify severity and response SLAs |
| Reference | `../../shared/reusable-templates/dashboard-spec-template.md` | Full file | Dashboard structure |
| Reference | `../../shared/reusable-templates/quarterly-optimization-review-template.md` | Full file | Review structure |
| Reference | `../../shared/reusable-templates/sop-template.md` | Full file | SOP structure |
| Tool setup | `../../shared/setup-guides/python-setup.md` | Full file | Health metric scripts and analysis |

## Process

1. Instrument automated health dashboards using the dashboard and monitoring spec.
2. Maintain incident-response SOPs with severity levels and escalation paths.
3. Run quarterly optimization reviews comparing performance to targets and the improvement backlog.
4. Record next-quarter plans, run the audit, then write all outputs to `output/`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 3 | Draft quarterly optimization review and next-quarter plan | Confirm performance findings, backlog changes, and next-quarter priorities |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Dashboard coverage | Every health metric has a data source, threshold, and alerting view |
| Severity mapping | Every incident type maps to a severity level and response SLA |
| Review evidence | Quarterly review compares actuals to targets and updates the improvement backlog |
| Next plan stated | Review ends with a next-quarter plan |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Health dashboards | `output/health-dashboards.md` | Markdown: health metrics, data sources, thresholds, alerting views |
| Incident-response SOPs | `output/incident-response-sops.md` | Markdown: severity levels, escalation paths, response steps |
| Quarterly optimization reviews | `output/quarterly-optimization-reviews.md` | Markdown: performance review, improvement backlog, next-quarter plan |
