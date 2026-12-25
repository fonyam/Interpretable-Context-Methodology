# Stage 01: Requirements

Turn a user idea or request into a traceable requirements document, per-project config, and stack-specific tool setup guides.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| User | (conversation) | Full idea or request | Scope to define |
| Defaults | `../../defaults/CONTEXT.md` | Routes `stack.md`, `workflow.md`, `person.md` | Starting per-project values |
| Run flags | `../../shared/run-flags.md` | "Entry Modes", "Run Flags" | Per-run gates and entry rules |
| Reference | `../../shared/architecture-principles.md` | "Quality Attributes", "Tiny-Change Criteria" | Quality needs and tiny-change classification |
| Reference | `../../shared/security-baseline.md` | Full file | Derive security requirements |
| Reference | `../../shared/traceability-conventions.md` | "ID Scheme", "Frontmatter" | `REQ` IDs and metadata |
| Reference | `references/requirements-format.md` | Full file | Required output structure |
| Reference | `references/tool-setup-guide-format.md` | Full file | Format for stack-specific tool guides |
| Tool guides | `../../shared/tool-setup/CONTEXT.md` | Full file | Baseline tools and existing guides |
| Skills | `../../skills/grilling/SKILL.md`, `../../skills/grill-with-docs/SKILL.md`, `../../skills/domain-modeling/SKILL.md`, `../../skills/to-spec/SKILL.md`, `../../skills/research/SKILL.md` | `SKILL.md` and needed rules | Elicit, model, research, and specify requirements |
| Skill (optional) | `../../skills/grill-me/SKILL.md` | When the user wants an interview-style pass | Deep requirement questioning |
| Skill (optional track) | `../../skills/wayfinder/SKILL.md` | Only when `IS_LARGE_EFFORT` is true | Navigate large, ambiguous efforts |

## Process

1. Read the defaults and run flags. Collect the project identity, goals, stack, tooling, repository settings, and final run flag values from the user. Record every override from the defaults.
2. Verify required tools and access. Write a stack-specific guide to `output/tool-setup/[tool-name].md` for each missing tool not covered by a baseline guide. Stop with the install pointer if a required tool is missing.
3. Elicit and structure requirements. Assign `REQ` IDs with priority, acceptance criteria, and security requirements from the security baseline. Apply tiny-change criteria when the user claims a tiny change. If `IS_LARGE_EFFORT`, optionally run the Wayfinder track.
4. **[Checkpoint]** Present the requirements draft for approve, revise, or skip.
5. Run the audit. If any check fails, revise before saving.
6. Save `output/[slug]-requirements.md` and the stack-specific tool guides.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 4 | Requirements draft with project config, run flags, and `REQ` IDs | Approve, request revisions, or skip the next optional stage |

## Audit

| Check | Pass Condition |
|-------|---------------|
| ID coverage | Every requirement has a unique `REQ` ID, priority, and testable acceptance criteria |
| Project config | Identity, stack, deployment, tooling, repo settings, and run flags are all recorded |
| Traceability | Frontmatter contains id, stage, status, dates, upstream, downstream, and source |
| Security | Every relevant security baseline item is captured as a requirement or marked not applicable with a reason |
| Tool coverage | Every stack-specific tool has a guide in `output/tool-setup/` or a pointer to a baseline guide |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Requirements document | `output/[slug]-requirements.md` | Frontmatter, project config, run flags, `REQ` IDs with acceptance criteria, per `references/requirements-format.md` |
| Stack-specific tool guides | `output/tool-setup/[tool-name].md` | One guide per tool, per `references/tool-setup-guide-format.md` |
