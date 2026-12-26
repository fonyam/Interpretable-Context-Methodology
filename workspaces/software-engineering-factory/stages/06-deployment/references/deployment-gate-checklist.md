# Deployment Gate Checklist

Run every item before deploying. Record pass or fail with evidence in the deployment record. Stop on any fail.

## 1. Stage Condition and Gate

| Condition | Required Evidence |
|-----------|-------------------|
| `IS_PROTOTYPE` true, Deployment not opted in | Stop. Do not deploy. |
| `IS_PROTOTYPE` true, Deployment opted in | Smoke check plan and recorded smoke check after deploy |
| `IS_PROTOTYPE` false | Stage 05 test report exists, frontmatter status is `pass`, and overall result is `PASS` |

## 2. Tool and Access Check

- [ ] Deployment CLI or CI/CD credentials are available and point at the correct environment.
- [ ] Container or build tool versions match the release.
- [ ] Access to logs, health endpoints, and dashboards for verification.
- [ ] No secret values printed in terminal output or logs.

## 3. Release Preparation

- [ ] Version follows SemVer and matches the tag or release metadata.
- [ ] Changelog entries link to task or incident IDs.
- [ ] Release commit is the tested commit from the test report.
- [ ] Required environment variables and secrets exist in the target environment.
- [ ] Database migrations, if any, are reviewed with a rollback path.

## 4. Approval

- [ ] For production: explicit human approval is recorded with name and timestamp before deploy.
- [ ] For non-production: the responsible human has approved the deploy event.
- [ ] Approval applies only to this deployment event.

## 5. Rollback and Observability

- [ ] Rollback method is documented and previously verified or obviously practical.
- [ ] Health checks and alerts are active for the deployed service.
- [ ] Logs and errors are reachable by the operator.
- [ ] Backup or snapshot exists when data changes are part of the release.

## 6. Smoke Check Plan

- [ ] Named checks cover health, critical path, auth, and key integrations.
- [ ] Expected results are written down before deploy.
- [ ] A person or agent is assigned to run and record the smoke check.

## Stop Conditions

Stop and escalate when any gate fails, production approval is missing, a secret is exposed, the tested commit cannot be matched, or rollback is impossible.
