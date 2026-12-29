# Stage 07: Maintenance and Support

Monitor a deployed system, triage incidents, apply allowed patches, escalate the rest, and route bugs and feature requests to the backlog.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 06 | `../06-deployment/output/[slug]-deployment-record.md` | Full file | What is deployed and where |
| Observability tool | Configured observability service, or local logs, CI output, deployment checks, and user reports when no tool is configured | Logs, metrics, alerts, and incident records | Real runtime signals |
| Repository | Working repository | Current code and patch surface | Applying and verifying fixes |
| Run flags | `../../shared/run-flags.md` | "Run Flags", "Stage Conditions", "Gates and Loops" | `IS_DEPLOYED` condition and maintenance rules |
| Reference | `../../shared/agent-escalation-policy.md` | Full file | Severity, patch SLAs, autonomous fix criteria, escalation, loop limits |
| Reference | `../../shared/security-baseline.md` | "Secrets", "Dependency Hygiene", "Patch SLAs" | Security patching and controls |
| Reference | `../../shared/repo-conventions.md` | "Branching", "SemVer and Changelog" | Patch branches and releases |
| Reference | `../../shared/traceability-conventions.md` | "ID Scheme", "Frontmatter", "Link Chain" | `INC` IDs and links |
| Reference | `references/incident-intake.md` | Full file | Intake, triage, and backlog routing process |
| Reference | `references/maintenance-log-format.md` | Full file | Required output structure |
| Tool guides | `../../shared/tool-setup/CONTEXT.md` and `../01-requirements/output/tool-setup/` | Guides for observability, secret manager, cloud CLI | Verify tools and access |
| Skills | `../../skills/diagnosing-bugs/SKILL.md`, `../../skills/triage/SKILL.md`, `../../skills/retro/SKILL.md`, `../../skills/handoff/SKILL.md`, `../../skills/improve-codebase-architecture/SKILL.md` | `SKILL.md` and needed rules | Diagnose, triage, review, and hand off |
| Skills (AppMap) | `../../skills/appmap-review/SKILL.md`, `../../skills/appmap-record/SKILL.md`, `../../skills/appmap-gold-traces/SKILL.md` | `SKILL.md` and needed rules | Behavior review and regression evidence |

## Process

1. Confirm `IS_DEPLOYED` is true and read the deployment record. If false, do not run this stage.
2. Verify observability access. Review logs, metrics, alerts, reported issues, and security or dependency findings. If no observability tool is configured, use available application logs, CI output, deployment checks, and user reports, and record the missing signals as a monitoring gap.
3. Collect each incident or request, assign an `INC` ID, and triage it using the fixed severity and patch SLAs in the escalation policy. Record response, mitigation, and resolution timestamps.
4. Fix autonomously only when the criteria are met and within loop limits. Otherwise escalate with the escalation package. Apply patches on branches following repository conventions and record verification evidence.
5. Route bugs and feature requests to the backlog: create tracker items or list their IDs in the maintenance log. Record the upstream incident or triage ID and note that maintenance-sourced tasks bypass Requirements. Reference Stage 03 only by ID from the backlog side; never write Stage 03 file paths here.
6. **[Checkpoint]** Present the maintenance log for approve, revise, or skip.
7. Run the audit. If any check fails, revise before saving.
8. Save `output/[slug]-maintenance-log.md` and confirm any backlog entries.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Maintenance log with incidents, escalations, patches, and backlog items | Approve, request revisions, or skip the next optional stage |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Incident records | Every incident has an `INC` ID, severity, status, actions, and SLA timestamps |
| Signal coverage | Monitoring window lists available sources and records any missing signals as a gap |
| Escalations | Every S1 or S2 incident, escalation trigger, and loop-limit breach has an escalation package and decision recorded |
| Patch hygiene | Every patch follows branching and commit conventions and has verification evidence |
| Backlog intake | Every bug or feature routed to the backlog records its tracker or log ID and the bypass-requirements note |
| One-way links | No Stage 03 file path is referenced; backlog and task links use IDs only |
| Traceability | Frontmatter and ID links are complete per `shared/traceability-conventions.md` |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Observability data | Configured observability tool, or local logs, CI output, deployment checks, and user reports when no tool is configured | Logs, metrics, alerts, and incident records |
| Maintenance log | `output/[slug]-maintenance-log.md` | Per `references/maintenance-log-format.md`, with `INC` IDs and backlog item IDs |
| Backlog entries | Configured tracker or IDs listed in the maintenance log | Bug and feature-request items consumed by Stage 03 in a later run |
