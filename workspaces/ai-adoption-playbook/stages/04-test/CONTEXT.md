# Test

Validate the build package against acceptance criteria, quality, safety, and compliance.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 03 | `../03-build/output/workflow-build-package/` | Full package | Subject under test |
| Stage 02 | `../02-design/output/ai-workflow-design-spec.md` | "Success and Acceptance Metrics" section | Acceptance criteria to validate against |
| Reference | `references/evaluation-rubric.md` | Full file | Scoring dimensions and thresholds |
| Reference | `references/test-case-templates.md` | Full file | Structure test cases and evaluation sets |
| Reference | `references/safety-compliance-checklist.md` | Full file | Run guardrail, privacy, regulatory checks |
| Reference | `references/acceptance-criteria-format.md` | Full file | Map results to design criteria |
| Reference | `../../shared/methodology-quality-standards/validation-qa-report-template.md` | Full file | Report structure |
| Tool setup | `../../shared/setup-guides/python-setup.md` | Full file | Run evaluation scripts |
| Tool setup | `../../shared/setup-guides/zapier-sdk-setup.md` | Full file (when Zapier is used) | Exercise Zapier workflows |

## Process

1. Extract acceptance criteria from the Design Spec and build test cases and evaluation sets.
2. Run quality, safety, compliance, and guardrail checks against the Build Package.
3. Map pass/fail results to each acceptance criterion and record known limitations.
4. Issue the sign-off recommendation, run the audit, then write the Validation & QA Report to `output/`.

## Audit

| Check | Pass Condition |
|-------|---------------|
| Criteria coverage | Every acceptance criterion has at least one test result |
| Safety checks | All guardrail, privacy, and regulatory checks are recorded with pass/fail |
| Limitations recorded | Every failed or skipped check has a stated limitation or remediation |
| Sign-off stated | Report ends with an explicit sign-off or hold recommendation |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Validation & QA Report | `output/validation-qa-report.md` | Markdown: test cases and evaluation sets, pass/fail results, guardrail checks, known limitations, sign-off recommendation |
