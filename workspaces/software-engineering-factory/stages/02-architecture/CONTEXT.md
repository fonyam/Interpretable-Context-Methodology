# Stage 02: Architecture

Turn requirements into an architecture document with diagrams and one ADR file per significant decision.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 01 | `../01-requirements/output/[slug]-requirements.md` | Full file | Requirements, quality attributes, and project config |
| Run flags | `../../shared/run-flags.md` | "Run Flags", "Stage Conditions" | `IS_TINY_CHANGE` and `IS_LARGE_EFFORT` rules |
| Reference | `../../shared/architecture-principles.md` | Full file | Boundaries, quality attributes, ADR rules, diagrams, observability |
| Reference | `../../shared/security-baseline.md` | "OWASP Baseline", "Encryption and Data Protection" | Architecture security constraints |
| Reference | `../../shared/traceability-conventions.md` | "ID Scheme", "Frontmatter", "Link Chain" | `ARCH` and `ADR` IDs and links |
| Reference | `references/architecture-format.md` | Full file | Required architecture document structure |
| Reference | `references/adr-template.md` | Full file | Required ADR file structure |
| Tool guides | `../../shared/tool-setup/CONTEXT.md` and `../01-requirements/output/tool-setup/` | Guides for tools this stage uses | Verify tools and access |
| Skills | `../../skills/codebase-design/SKILL.md`, `../../skills/improve-codebase-architecture/SKILL.md`, `../../skills/research/SKILL.md` | `SKILL.md` and needed rules | Design boundaries and evaluate options |
| Skill (optional track) | `../../skills/wayfinder/SKILL.md` | Only when `IS_LARGE_EFFORT` is true | Optional track for large efforts |

## Process

1. Check `IS_TINY_CHANGE`. If true, skip this stage and tell Stage 03 to link `REQ` directly to `TASK` with no `ARCH`.
2. Verify required tools and access. Read the requirements document, architecture principles, and security baseline.
3. Define components, boundaries, quality attributes, interfaces, data flows, and diagrams. Record each significant decision as its own ADR file with context, decision, trade-offs, and rejected options.
4. Assign `ARCH` and `ADR` IDs and upstream `REQ` links. Add an ADR index to the architecture document. If `IS_LARGE_EFFORT`, optionally run the Wayfinder track.
5. **[Checkpoint]** Present the architecture draft and ADR list for approve, revise, or skip.
6. Run the audit. If any check fails, revise before saving.
7. Save `output/[slug]-architecture.md` and each `output/[slug]-adr-[NNN]-[title-slug].md`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 5 | Architecture draft, diagrams, and ADR list | Approve, request revisions, or skip the next optional stage |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Requirement coverage | Every `REQ` is addressed by at least one `ARCH` or explicitly marked not architecture-relevant with a reason |
| ADR completeness | Every significant decision has its own ADR file with context, decision, trade-offs, and rejected options |
| ADR index | The index in the architecture document lists every ADR file with matching ID, title, status, and link |
| Diagrams | At least one diagram shows boundaries and labeled data flow |
| Traceability | Frontmatter and links are complete and IDs follow `shared/traceability-conventions.md` |
| Security | Architecture constraints from the security baseline are addressed or marked not applicable |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Architecture document | `output/[slug]-architecture.md` | Per `references/architecture-format.md`, including ADR index |
| ADR files | `output/[slug]-adr-[NNN]-[title-slug].md` | One decision per file, per `references/adr-template.md` |
