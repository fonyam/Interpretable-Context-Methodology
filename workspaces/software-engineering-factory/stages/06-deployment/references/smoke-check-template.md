# Smoke Check Template

A smoke check proves the deployed system starts, serves its critical path, and shows no immediate errors. Record results in the deployment record. A prototype deployment must record this check.

## Check Block

```markdown
## Smoke Check: [DEP-ID] [Environment]

- **Performed by:** [name or agent]
- **Timestamp:** [ISO timestamp]
- **Deployed version:** [version and commit]
- **URL or endpoint:** [location]

| Check | Expected | Observed | Result | Evidence |
|-------|----------|----------|--------|----------|
| Health endpoint | 200 and healthy status | [observed] | pass/fail | [command or link] |
| Critical user path | [primary action works] | [observed] | pass/fail | [screenshot or log] |
| Authentication | Login or token check works | [observed] | pass/fail | [evidence] |
| Data read and write | [key data operation] | [observed] | pass/fail | [evidence] |
| Key integration | [external service] | [observed] | pass/fail | [evidence] |
| Error scan | No new errors or stack traces | [observed] | pass/fail | [log query] |

**Overall result:** pass / fail
**Follow-up:** [fix, rollback, or none]
```

## Minimum Checks

- Service starts and reports healthy.
- The single most important user path works end to end.
- Authentication or access control behaves as expected.
- A basic data read or write works, when the system stores data.
- Logs show no new unhandled errors in the check window.

## Rules

- Run the smoke check immediately after deployment and again after any rollback.
- A failed smoke check means the deployment is not complete. Escalate or roll back per the escalation policy.
- Record evidence links or command output. Do not write pass without an observation.
- Never capture real user data or secrets in screenshots or logs.
