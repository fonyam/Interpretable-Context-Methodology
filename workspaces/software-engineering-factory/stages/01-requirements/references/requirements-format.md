# Requirements Format

Every Stage 01 output file follows this structure. Save as `output/[slug]-requirements.md`.

## Frontmatter

```yaml
---
id: [project-slug]
stage: 01-requirements
status: draft
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
upstream: user request
downstream: []
source: [conversation summary or request link]
run-flags:
  IS_PROTOTYPE: [true or false]
  IS_TINY_CHANGE: [true or false]
  IS_LARGE_EFFORT: [true or false]
  IS_DEPLOYED: [true or false]
external: {}
---
```

Status values: `draft`, `in-review`, `approved`, `superseded`.

## Body Sections

### 1. Project Config

Capture every per-project variable. Start from the defaults and write the final project values.

| Group | Field | Value |
|-------|-------|-------|
| Identity | Project name | [name] |
| Identity | Project slug | [lowercase-with-hyphens] |
| Identity | Description | [one paragraph] |
| Identity | Domain | [domain] |
| Stack | Language | [value] |
| Stack | Framework | [value] |
| Stack | Package manager | [value] |
| Stack | Database | [value] |
| Stack | Test framework | [value] |
| Stack | Linter and formatter | [value] |
| Stack | Architecture style | [value] |
| Deployment | Cloud provider or hosting platform | [value] |
| Deployment | CI/CD platform | [value] |
| Deployment | Container runtime | [value] |
| Tooling | Git host | [value] |
| Tooling | Task tracker | [value or none] |
| Tooling | Observability tool | [value or none] |
| Tooling | Secret manager | [value or none] |
| Repo and process | Repo URL or path | [value] |
| Repo and process | Default branch | [value] |
| Repo and process | Deploy environments | [list] |
| Optional | Human escalation contact | [name and contact] |
| Optional | Developer name | [value] |
| Optional | AI disclosure style | [value] |

Every project value comes from the user or a confirmed default. Never leave a value blank. Write "none" when a tool is not used.

### 2. Run Flags

List each run flag with its boolean value and one sentence explaining why it is set. Enforce that `IS_TINY_CHANGE` and `IS_LARGE_EFFORT` are not both true.

### 3. Problem and Goals

State the problem in one paragraph. List goals and non-goals as separate bullet lists.

### 4. Requirements

| ID | Priority | Requirement | Acceptance Criteria | Security Notes |
|----|----------|-------------|---------------------|----------------|
| REQ-001 | must | [what the system does] | [how to verify it passes] | [control or n/a] |

Priority values: `must`, `should`, `could`, `wont`. Each requirement has one testable acceptance statement.

### 5. Quality Attributes and Tiny-Change Assessment

State the prioritized quality attributes and targets. If the user claims a tiny change, record the assessment against `shared/architecture-principles.md`. Otherwise write "Architecture stage required".

### 6. Open Questions

List unresolved questions with an owner. Write "none" when there are none.

### 7. Tool Setup Outputs

List each stack-specific guide written to `output/tool-setup/` and the baseline guides already referenced.

## Rules

- Do not use placeholders in the final output. Replace every bracket with a concrete value.
- Every `REQ` must be verifiable. Avoid vague words such as fast or user-friendly without a measurable criterion.
- Do not include implementation details that belong in architecture or tasks. Describe what and why.
- The requirements document is canonical for project config and `REQ` definitions for this run.
