# Stage 05: Testing

Verify the implementation against tasks and requirements, review runtime behavior, and produce a test report with a clear PASS or FAIL result.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Repository | Working repository | Tested branch or commit | System under test |
| Stage 03 | `../03-tasks/output/[slug]-tasks.md` | Full file | Task scope and done criteria to verify |
| Stage 04 | `../04-implementation/output/[slug]-implementation-record.md` | Full file | What changed and what to test first |
| Run flags | `../../shared/run-flags.md` | "Run Flags", "Stage Conditions", "Gates and Loops" | `IS_PROTOTYPE` condition and test failure loop |
| Reference | `../../shared/coding-standards.md` | "Testing Conventions" | Test design rules |
| Reference | `../../shared/security-baseline.md` | "OWASP Baseline", "Dependency Hygiene", "Static Analysis and SAST" | Security checks to run |
| Reference | `../../shared/agent-escalation-policy.md` | Full file | Severity, autonomous fix criteria, loop limits, escalation |
| Reference | `../../shared/traceability-conventions.md` | "ID Scheme", "Frontmatter" | `TEST` IDs and links |
| Reference | `references/test-report-format.md` | Full file | Required report structure |
| Tool guides | `../../shared/tool-setup/CONTEXT.md` and `../01-requirements/output/tool-setup/` | Guides for test runner, browser automation, AppMap tools | Verify tools and access |
| Skills | `../../skills/tdd/SKILL.md`, `../../skills/diagnosing-bugs/SKILL.md`, `../../skills/triage/SKILL.md`, `../../skills/playwright-skill/SKILL.md` | `SKILL.md` and needed rules | Test design, browser checks, debugging |
| Skills (AppMap) | `../../skills/appmap-setup/SKILL.md`, `../../skills/appmap-config/SKILL.md`, `../../skills/appmap-record/SKILL.md`, `../../skills/appmap-gold-traces/SKILL.md`, `../../skills/appmap-review/SKILL.md`, `../../skills/appmap-setup-review/SKILL.md` | `SKILL.md` and needed rules | Runtime behavior recording, gold traces, behavior and risk review |

## Process

1. Check `IS_PROTOTYPE`. If true and the run did not opt into Testing, skip this stage by default.
2. Verify required tools and access. Read the task list and implementation record.
3. Derive tests from task done criteria, requirements, and the changes. Assign `TEST` IDs. Run unit, integration, end-to-end, and security checks as applicable. Use AppMap skills to record runtime behavior, compare gold traces, and review behavior, security, SQL, and HTTP risks and coverage gaps.
4. On failure: low severity or complexity means fix the issue and rerun tests within this stage's loop, respecting loop limits. High severity or complexity means escalate with the escalation package. Record fixes, attempts, and escalations.
5. Set the overall result to `PASS` or `FAIL` and frontmatter status to `pass` or `fail`. Any unresolved failure means `FAIL` and frontmatter status `fail`. A non-prototype cannot deploy without `PASS` (frontmatter status `pass`).
6. **[Checkpoint]** Present the test report for approve, revise, or skip.
7. Run the audit. If any check fails, revise before saving.
8. Save `output/[slug]-test-report.md`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Test report with results, coverage, behavior findings, and status | Approve, request revisions, or skip the next optional stage |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Task coverage | Every `TASK` has at least one linked `TEST` or a documented reason it needs no test |
| Traceability | Every `TEST` has an ID, task or requirement link, result, and evidence |
| Failure handling | Every failure is resolved, linked to a fix, or escalated with an escalation package |
| Status accuracy | Overall result is `PASS` (frontmatter status `pass`) only when all required tests pass and no S1 or S2 issue remains unresolved |
| Behavior review | AppMap or equivalent runtime review findings and coverage gaps are recorded, or marked not applicable with a reason |
| Evidence hygiene | No secrets, credentials, or personal data appear in evidence or attachments |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Test report | `output/[slug]-test-report.md` | Per `references/test-report-format.md`, with `TEST` IDs, coverage, findings, overall `PASS` or `FAIL` result, and lowercase frontmatter status |
