# Incident Intake and Triage

How maintenance items enter, get classified, and move to a fix or the backlog. Severity definitions, SLAs, and escalation rules are owned by `shared/agent-escalation-policy.md`; do not restate them here.

## Intake Sources

- Observability alerts and dashboards
- User bug reports and feature requests
- Security findings and dependency advisories
- Failed deployments or smoke checks
- Human review notes and retro actions

## Steps

1. **Record the signal.** Capture the source, timestamp, affected environment, version, and evidence. Redact secrets and personal data.
2. **Assign an ID.** Give every incident or request a unique `INC` ID. Never reuse an ID.
3. **Reproduce and confirm.** Reproduce with a failing test, log query, or reproduction steps where practical. If it cannot be reproduced, record what was observed and mark confidence.
4. **Classify.** Assign severity and patch SLA using `shared/agent-escalation-policy.md`. Note whether the issue is a bug, security finding, feature request, or question.
5. **Choose the path.**
   - **Fix now:** only when autonomous fix criteria are met and the issue is S3 or S4. Work on a branch and verify with tests.
   - **Escalate:** when any escalation trigger applies. Send the escalation package and wait for the human decision before changing protected areas.
   - **Backlog:** when the issue is not urgent or needs scheduling. Create a tracker item or record its ID in the maintenance log.
6. **Record the backlog intake.** For every bug or feature sent to the backlog, record the `INC` or triage ID and note that maintenance-sourced tasks bypass Requirements.
7. **Verify and close.** Record fix PRs, test evidence, patch version, and deployment or release reference. Close only when verified or explicitly deferred.

## One-Way Rule

- Stage 07 references backlog items by ID only.
- Never write a Stage 03 file path in the maintenance log or a tracker item created here.
- Stage 03 reads these items in a later run as alternate input.

## Triage Meeting Notes

When several items compete, order by severity and SLA first, then by affected users and workaround availability. Record the ordering decision and who made it.

## Limits

- Respect the loop limits in the escalation policy. Repeated failed attempts escalate.
- Do not close an incident without a resolution note or a link to the task or backlog item that now owns it.
- Do not batch unrelated fixes into one incident or PR.
