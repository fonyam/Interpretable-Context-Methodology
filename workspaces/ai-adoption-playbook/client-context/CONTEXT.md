# Client Context

Per-client facts that hydrate the workspace. Replace placeholders with the current engagement's details.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|---------------|---------------|-----|
| Onboarding | `../setup/questionnaire.md` | Client answers | Source of placeholder values |
| Current engagement | `client-profile.md` | Full file | Client identity, scope, tools, stakeholders |
| Current engagement | `compliance-profile.md` | Full file | Applicable regulatory regimes and controls |
| Current engagement | `metrics-and-goals.md` | Full file | Baseline figures and target outcomes |

## Process

1. Read `../setup/questionnaire.md` answers.
2. Fill every placeholder in this folder with the engagement's values.
3. Verify no double-brace SCREAMING_SNAKE_CASE placeholder remains before starting Stage 01.
4. Update these files when engagement scope, compliance, or metrics change.

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Hydrated client context | `*.md` | Markdown with client-specific values |
