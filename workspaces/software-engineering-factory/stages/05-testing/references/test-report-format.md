# Test Report Format

Every Stage 05 output file follows this structure. Save as `output/[slug]-test-report.md`.

## Frontmatter

```yaml
---
id: [project-slug]-test-report
stage: 05-testing
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: [TASK IDs, TEST IDs, implementation record ID]
downstream: []
source: [implementation record path, repository commit]
external:
  ci: [run URLs, optional]
---
```

Status values: `draft`, `in-review`, `pass`, `fail`, `superseded`. Frontmatter status uses lowercase; the Summary uses uppercase `PASS` or `FAIL` for the overall result.

## Body Sections

### 1. Summary

State the tested scope, commit or branch, and overall result: `PASS` or `FAIL`. Add one paragraph on the main risks and evidence.

### 2. Environment

| Item | Value |
|------|-------|
| Commit or branch | [ref] |
| Runtime and version | [value] |
| Test database or services | [value] |
| Browser or device | [value or n/a] |
| Date run | [YYYY-MM-DD] |

### 3. Test Cases

| TEST | TASK | Type | Description | Result | Evidence |
|------|------|------|-------------|--------|----------|
| TEST-001 | TASK-001 | unit | [what is verified] | pass | [command or link] |

Type values include `unit`, `integration`, `e2e`, `security`, `manual`, and `appmap`. Result values: `pass`, `fail`, `skipped`, `blocked`. Explain every skipped or blocked test.

### 4. Coverage and Gaps

List what is covered and what is not. For every gap, state why it is acceptable or what must happen before release. Include coverage numbers when the stack reports them.

### 5. Failures, Fixes, and Escalations

| Failure | Severity | Attempts | Action | Result |
|---------|----------|----------|--------|--------|
| [TEST ID and summary] | [severity] | [count] | [fix, rerun, or escalation] | [resolved, open, escalated] |

For any escalation, include the escalation package content or a link to it: severity, evidence, attempts, options, blast radius, rollback, and decision needed.

### 6. Runtime Behavior Review

Record AppMap recordings, gold trace comparisons, behavior changes, security or SQL or HTTP risk findings, and coverage gaps. Link the reports. If AppMap is not applicable to the stack, write "not applicable" and give the reason. Include alternative runtime or integration checks used.

### 7. Release Recommendation

State `ready for deployment` or `not ready`. List blocking issues, required human decisions, and any conditions for deployment. A non-prototype run needs overall result `PASS` (frontmatter status `pass`) to pass the Stage 06 gate.

## Rules

- Do not mark the overall result `PASS` or set frontmatter status to `pass` while any required test fails or any S1 or S2 issue is open.
- Every `TEST` ID links to at least one `TASK` or `REQ`.
- Record actual commands and observed output. Do not claim a test ran if it did not.
- Do not include secrets, tokens, or personal data in evidence. Redact logs and screenshots.
- The test report is canonical for test results and the deployment gate status.
