# Onboarding Questionnaire: Software Engineering Factory

Read this file when the user types "setup". Ask ALL questions below in a single conversational pass. The user should be able to answer everything in one message. These configure the production system -- your persistent defaults, tools, and personal settings -- not a specific project. Project details (project name, description, tech stack overrides, run flags) are collected at the start of each pipeline run by Stage 01.

---

Ask these questions all at once. The user should be able to answer everything in one message.

### Q1: What name should the agent use when addressing you?
- Placeholder: `{{DEVELOPER_NAME}}`
- Files: `defaults/person.md`
- Type: free text
- Default: "the developer"
- Example: "Fonyam"

### Q2: Who should receive escalations when the agent needs a human decision?
- Placeholder: `{{HUMAN_ESCALATION_CONTACT}}`
- Files: `defaults/person.md`
- Type: free text
- Default: Same as Q1 (the developer)
- Example: "Fonyam (fonyam@example.com)" or "Tech lead -- see repo CONTRIBUTING.md"

### Q3: How should AI involvement be disclosed in commits, PRs, and implementation records?
- Placeholder: `{{DEFAULT_AI_DISCLOSURE_STYLE}}`
- Files: `defaults/person.md`
- Type: selection
- Options:
  - **Trailer** -- add a commit trailer such as `Co-authored-by: opencode <agent@example.com>` or `Generated-with: OpenCode`, and repeat the same line in the PR description and implementation record
  - **Sentence** -- add a short AI disclosure sentence to the commit body, PR description, and implementation record
  - **Both** -- use both a commit trailer and a sentence in the PR description and implementation record
  - **None** -- no automatic AI disclosure (not recommended; never claim human authorship or review that did not happen)
- Default: Trailer

### Q4: What is your default programming language?
- Placeholder: `{{DEFAULT_LANGUAGE}}`
- Files: `defaults/stack.md`
- Type: free text
- Default: TypeScript
- Example: "Python", "Go", "Rust", "Ruby"

### Q5: What is your default framework (if any)?
- Placeholder: `{{DEFAULT_FRAMEWORK}}`
- Files: `defaults/stack.md`
- Type: free text
- Default: None (standard library / plain language)
- Example: "Next.js", "FastAPI", "Rails", "Django"

### Q6: What is your default package manager?
- Placeholder: `{{DEFAULT_PACKAGE_MANAGER}}`
- Files: `defaults/stack.md`
- Type: free text
- Default: npm
- Example: "pnpm", "uv", "go modules", "bundler"

### Q7: What is your default database?
- Placeholder: `{{DEFAULT_DATABASE}}`
- Files: `defaults/stack.md`
- Type: free text
- Default: PostgreSQL
- Example: "SQLite", "MySQL", "MongoDB", "None -- file-based storage"

### Q8: What is your default test framework?
- Placeholder: `{{DEFAULT_TEST_FRAMEWORK}}`
- Files: `defaults/stack.md`
- Type: free text
- Default: Vitest
- Example: "pytest", "Jest", "Go test", "RSpec"

### Q9: What is your default linter and formatter?
- Placeholder: `{{DEFAULT_LINTER_FORMATTER}}`
- Files: `defaults/stack.md`
- Type: free text
- Default: ESLint + Prettier
- Example: "Ruff + Black", "golangci-lint + gofmt", "RuboCop"

### Q10: What is your default architecture style?
- Placeholder: `{{DEFAULT_ARCHITECTURE_STYLE}}`
- Files: `defaults/stack.md`
- Type: selection
- Options:
  - **Modular monolith** -- one deployable with clear internal module boundaries
  - **Layered** -- presentation, business logic, data access layers
  - **Hexagonal / ports and adapters** -- domain core isolated from external adapters
  - **Microservices** -- independently deployable services
- Default: Modular monolith

### Q11: What is your default base branch name?
- Placeholder: `{{DEFAULT_BASE_BRANCH}}`
- Files: `defaults/stack.md`
- Type: free text
- Default: main
- Example: "master", "develop"

### Q12: What container runtime do you use (if any)?
- Placeholder: `{{DEFAULT_CONTAINER_RUNTIME}}`
- Files: `defaults/stack.md`
- Type: selection
- Options: Docker, Podman, None
- Default: Docker
- Note: If Docker is selected, the agent loads `shared/tool-setup/docker-setup.md`. If Podman is selected, the agent loads `shared/tool-setup/podman-setup.md`. If None is selected, no container runtime guide is expected during project setup.

### Q13: Where do you host your git repositories?
- Placeholder: `{{DEFAULT_GIT_HOST}}`
- Files: `defaults/workflow.md`
- Type: selection
- Options: GitHub, GitLab, Bitbucket, Local only
- Default: GitHub
- Note: This host must work with the Q14 task tracker and Q18 CI/CD platform. Recommended combinations: GitHub + GitHub Issues + GitHub Actions; GitLab + GitLab Issues + GitLab CI; Local only + Local markdown only + None -- manual deploys. For any other combination, confirm each service can access the repository.

### Q14: What task tracker do you use?
- Placeholder: `{{DEFAULT_TASK_TRACKER}}`
- Files: `defaults/workflow.md`
- Type: selection
- Options: GitHub Issues, GitLab Issues, Linear, Jira, Local markdown only
- Default: GitHub Issues
- Note: If the tracker is not native to the Q13 host, confirm the user can access it. Otherwise choose a compatible tracker or Local markdown only.

### Q15: What observability tool do you use (if any)?
- Placeholder: `{{DEFAULT_OBSERVABILITY_TOOL}}`
- Files: `defaults/workflow.md`
- Type: free text
- Default: None -- logs only
- Example: "Sentry", "Grafana + Prometheus", "Datadog", "OpenTelemetry collector"
- Note: If "None -- logs only" is selected, Stage 07 uses application logs, CI output, deployment checks, and user reports, and records any missing signals as a monitoring gap.

### Q16: How do you manage secrets?
- Placeholder: `{{DEFAULT_SECRET_MANAGER}}`
- Files: `defaults/workflow.md`
- Type: free text
- Default: `.env` files locally (gitignored) plus CI provider secrets
- Example: "1Password CLI", "AWS Secrets Manager", "HashiCorp Vault", "Doppler"

### Q17: What cloud provider or hosting platform do you default to?
- Placeholder: `{{DEFAULT_CLOUD_PROVIDER}}`
- Files: `defaults/workflow.md`
- Type: free text
- Default: None (no default)
- Example: "AWS", "Fly.io", "Vercel", "Railway", "Self-hosted VPS"

### Q18: What CI/CD platform do you default to?
- Placeholder: `{{DEFAULT_CI_CD_PLATFORM}}`
- Files: `defaults/workflow.md`
- Type: free text
- Default: GitHub Actions
- Example: "GitLab CI", "CircleCI", "Jenkins", "None -- manual deploys"
- Note: GitHub Actions requires GitHub; GitLab CI requires GitLab. For another host, choose None -- manual deploys or a CI service the user confirms can access the repository. Local only usually uses None -- manual deploys.

### Q19: What deployment environments do you normally use?
- Placeholder: `{{DEFAULT_DEPLOY_ENVIRONMENTS}}`
- Files: `defaults/workflow.md`
- Type: free text
- Default: staging, production
- Example: "dev, staging, production" or "production only"

---

## After Onboarding

Replace all placeholders in `defaults/person.md`, `defaults/stack.md`, and `defaults/workflow.md`. Then verify that no unresolved placeholder remains in those three files.

Do not scan for placeholder syntax in `setup/questionnaire.md` or bundled code under `skills/`. The questionnaire lists the placeholder names as questions, and scripts can use double braces as ordinary code syntax.

Tell the user:

"You are set up. Here is your factory config:

- **Developer:** [Q1 name], escalation contact: [Q2 contact or Q1]
- **AI disclosure:** [Q3 style]
- **Stack defaults:** [Q4 language] / [Q5 framework], [Q6 package manager], [Q7 database], tests: [Q8 test framework], lint/format: [Q9 linter], architecture: [Q10 style], base branch: [Q11 branch], runtime: [Q12 runtime]
- **Workflow defaults:** [Q13 git host], tracker: [Q14 tracker], observability: [Q15 tool], secrets: [Q16 manager], hosting: [Q17 provider], CI/CD: [Q18 platform], environments: [Q19 environments]

These are defaults for every new project; Stage 01 confirms or overrides them per project. Per-run details (project name, requirements, and run flags) are collected when you start Stage 01."

Note: Every default is a starting proposal only. Stage 01 records each project's final values in its requirements document and never edits the defaults files during a project run.
