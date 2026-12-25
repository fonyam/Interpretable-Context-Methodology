# Agent Escalation Policy

Fixed severity definitions, patch SLAs, autonomous fix limits, escalation triggers, loop limits, and the production approval gate. This file is the single owner of these values.

## Severity and Patch SLAs

| Severity | Definition | Response | Patch or Mitigation |
|----------|------------|----------|---------------------|
| S1 Critical | Outage, data loss, active security exploit, or core workflow fully blocked for all users | 15 minutes | 4 hours |
| S2 High | Major function broken for many users, high-severity security flaw, or no practical workaround | 1 hour | 1 business day |
| S3 Medium | Degraded non-critical function or limited-impact bug with a workaround | 1 business day | 5 business days |
| S4 Low | Cosmetic issue, minor inconvenience, or small improvement | 5 business days | Next planned release |

Clocks start when the item is detected or reported. Record response and patch timestamps in the maintenance log for every incident.

## Autonomous Fix Criteria

An agent may fix and verify an issue without asking first only when all of these are true:

- Severity is S3 or S4.
- The fix is localized and does not change a public API, data schema, authentication, authorization, cryptography, payments, or deployment topology.
- The issue reproduces in a test or script and the fix is covered by a test.
- The fix stays within the loop limits below.
- No production deployment is involved.

S1 and S2 issues always escalate to the human immediately with a proposed mitigation. The agent may gather evidence and prepare a patch for review, but a human approves any change.

## Escalation Triggers

Escalate to the human when any of these occur:

- Severity is S1 or S2.
- The root cause is unclear after reasonable diagnosis, or the issue cannot be reproduced.
- The fix would touch authentication, authorization, cryptography, payments, data deletion, production configuration, or public contracts.
- The agent exceeds a loop limit.
- Credentials, approvals, or access the agent does not have are required.
- Requirements or task scope are ambiguous and the wrong guess would be costly.
- Production deployment approval is needed. This always requires explicit human approval.

## Loop Limits

- Maximum three autonomous fix attempts per issue. After the third failed attempt, stop and escalate.
- Maximum two test-fix-rerun cycles for the same failure within Stage 05. A third failure escalates.
- Never repeat an attempt without changing the hypothesis or adding new evidence.
- Record each attempt and its result in the artifact or incident log.

## Escalation Package

Every escalation includes:

1. Summary and severity.
2. Evidence: logs, failing tests, reproduction steps, and affected versions or environments.
3. Attempts made and results, including links to commits or diffs.
4. Options with trade-offs and a recommendation.
5. Blast radius and affected users or data.
6. Rollback or mitigation plan.
7. The decision or access needed from the human.
8. Human escalation contact from `defaults/person.md`.

## Production Approval Gate

- A production deployment cannot proceed without explicit approval from a human. The agent cannot approve its own deployment.
- Record the approver name and timestamp in the deployment record before executing the deploy.
- Approval is per deployment event. A prior approval does not cover later deploys.
- If approval cannot be obtained, stop and leave the release staged but undeployed.

## Test Failure Handling

- Low severity or complexity: the agent fixes the issue and reruns tests within the Stage 05 loop, within the limits above.
- High severity or complexity: escalate to the human with the escalation package.
- A failing test cannot be deleted or weakened without a recorded task or incident ID and human approval.
