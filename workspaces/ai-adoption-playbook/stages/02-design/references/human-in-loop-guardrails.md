# Human-in-Loop and Guardrail Design Rules

## Review Requirements

| Risk Level | Review Requirement |
|------------|--------------------|
| Low | Spot-check after run; sample rate defined |
| Medium | Human approves before external action |
| High | Human approves each item and records rationale |
| Critical | Dual approval or compliance sign-off |

## Required Guardrail Statements

For every workflow, specify:
- What the model or automation may and may not do.
- Which actions need approval, and who approves.
- How failures escalate and who receives them.
- What is logged for audit and how long it is kept.
- What fallback runs when a model or tool fails.

## Escalation Path

Name the role, channel, response time, and fallback behavior for every escalation path.
