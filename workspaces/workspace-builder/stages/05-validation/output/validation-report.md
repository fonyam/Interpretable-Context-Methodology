# Validation Report: AI Adoption Playbook

- **Workspace validated:** `stages/03-scaffolding/output/ai-adoption-playbook/`
- **Questionnaire validated:** `stages/04-questionnaire-design/output/questionnaire.md`
- **Rules:** `_core/CONVENTIONS.md`, `_core/placeholder-syntax.md`
- **Result:** 13 of 13 checks pass after fixes

## Check Results

| # | Check | Result | Notes |
|---|-------|--------|-------|
| 1 | Cross-reference integrity | Pass (after fixes) | All static paths in CONTEXT.md Inputs tables resolve to real workspace files and quoted section names match target headings. Runtime stage output paths do not exist yet by design and match upstream Outputs tables. |
| 2 | No circular dependencies | Pass | Dependency graph is a directed acyclic graph. All stage edges flow forward: 01 -> 02, 04, 06; 02 -> 03, 04, 06; 03 -> 04, 05, 06; 04 -> 05, 06; 05 -> 06; 06 -> 07. Shared resources point outward only. |
| 3 | Placeholder coverage | Pass | 9 placeholders found, 9 questions (Q1-Q9), exact file-list match in both directions. No orphaned placeholders or questions. `setup/questionnaire.md` is excluded from hydration targets. |
| 4 | Conditional section validity | Pass | No `{{?SECTION}}` blocks exist in the workspace; no inline conditional wrapping. |
| 5 | Stage handoff chain | Pass | 01 outputs -> 02 inputs; 02 output -> 03 and 04 inputs; 03 output -> 04, 05, 06 inputs; 04 output -> 05, 06 inputs; 05 output -> 06 input; 06 output -> 07 input. No gaps. |
| 6 | CONTEXT.md purity | Pass (after fixes) | Every CONTEXT.md has only title, description, and allowed sections (Inputs, Process, Checkpoints, Audit, Outputs). Removed the extra `## Files` section from the industry playbook CONTEXT. |
| 7 | Checkpoints in creative stages | Pass (after fixes) | Stages 01, 02, 03, 05, 06, 07 have at least one checkpoint with valid step numbers. Stage 04 Test is a linear validation stage and may skip checkpoints. |
| 8 | Audits in creative/build stages | Pass (after fixes) | All 7 stages have Audit tables with specific pass conditions. All 7 process sections now explicitly run the audit before writing to `output/`. |
| 9 | Contract purity in spec stages | Pass | Stage 02 Design Spec template and references define WHAT and WHY only. No component names, frame numbers, prop definitions, spring configs, or pixel details. |
| 10 | Line count check | Pass | Longest CONTEXT.md is 50 lines (limit 80). Longest non-skill reference file is 54 lines (limit 200). |
| 11 | Naming conventions | Pass | Workspace-authored folders and files use lowercase-with-hyphens. `CLAUDE.md` and `CONTEXT.md` are canonical exceptions. Every `output/` folder has `.gitkeep`. |
| 12 | Tool prerequisites | Pass (after fixes) | `shared/setup-guides/CONTEXT.md` lists all 7 tools; each has a setup guide with install and verify steps. Questionnaire Q5 asks which optional tools are in use or needed; Q10 handles the optional support stage. |
| 13 | Quality scan | Pass (after fixes) | 0 em dashes in workspace-authored files. Expanded RAG and SLA jargon. No machine-specific absolute paths remain in workspace-authored files. No trailing whitespace or markdown formatting issues found. |

## Issues Found and Fixes Applied

| # | Issue | Location | Fix Applied |
|---|-------|----------|-------------|
| 1 | `setup/` contained only `.gitkeep`; `setup/questionnaire.md` referenced by CLAUDE.md and client-context did not exist | `setup/` | Copied the Stage 04 questionnaire to `setup/questionnaire.md` and removed the `.gitkeep`. |
| 2 | Inputs path resolved relative to `client-context/` was wrong | `client-context/CONTEXT.md` | Changed `setup/questionnaire.md` to `../setup/questionnaire.md` in Inputs and Process. Changed output glob to `*.md`. |
| 3 | Inputs table and 8 industry playbook stubs pointed to external machine paths `/home/fonyam/ai-adoption-chart/` and `~/.local/share/opencode/`, which are not workspace files | `shared/industry-playbook/CONTEXT.md`, `shared/industry-playbook/*.md`, `shared/industry-playbook/research-sources.md` | Created `shared/industry-playbook/research-sources.md` describing the expected seed materials in portable terms, pointed the Inputs table and all 8 industry stubs to it, and removed all machine-specific absolute paths from the workspace. |
| 4 | Extra `## Files` section violated CONTEXT.md purity | `shared/industry-playbook/CONTEXT.md` | Merged the 8 industry file rows into the Inputs table and removed the Files section. |
| 5 | Wildcard path `*-template.md` in Inputs table did not point to a real file | `shared/methodology-quality-standards/CONTEXT.md` | Replaced with 5 explicit template rows. |
| 6 | Quoted section names did not match target headings | `stages/01-assess/CONTEXT.md`, `stages/02-design/CONTEXT.md`, `stages/04-test/CONTEXT.md` | Updated to "Regulatory and Compliance Constraints" and "Success and Acceptance Metrics" to match source headings. |
| 7 | Stage 03 Inputs routed to the tool catalog CONTEXT.md "Selection criteria section", which does not exist there | `stages/03-build/CONTEXT.md` | Pointed to `../../shared/tool-model-catalog/selection-criteria.md`, Full file. |
| 8 | Stages 03-07 process steps wrote output without an explicit audit-before-write instruction | `stages/03-build/CONTEXT.md` through `stages/07-support/CONTEXT.md` | Added "run the audit, then write..." to the final process step of each stage. |
| 9 | Stage 07 Support had no checkpoint | `stages/07-support/CONTEXT.md` | Added a checkpoint after step 3 for the quarterly optimization review and next-quarter plan. |
| 10 | Questionnaire optional-tool note was vague; stage 07 removal instructions omitted CLAUDE.md folder map and What to Load entries | `stages/04-questionnaire-design/output/questionnaire.md` and `setup/questionnaire.md` | Clarified Q5 note to list optional tools in use or needed; expanded Q10 and After Onboarding removal instructions to cover folder map, Routing row, and What to Load row. |
| 11 | Jargon used without explanation | `stages/02-design/references/workflow-architecture-patterns.md`, `stages/07-support/references/severity-escalation-definitions.md` | Expanded RAG as retrieval-augmented generation; added SLA definition. |

## Exceptions Noted

- **Bundled skills:** Files under `skills/` keep upstream names (`SKILL.md`, `README.md`, `LICENSE`, `SKILL-MECHANICS.md`) and upstream em dashes because they are copied verbatim from external skill repositories. Naming and em dash checks apply to workspace-authored files only.
- **Runtime output paths:** Stage Inputs tables reference earlier stage outputs such as `../01-assess/output/adoption-gap-readiness-report.md`. These files do not exist in the scaffolded workspace because stages create them at runtime; each path was checked against the producing stage's Outputs table and matches.

## Re-Validation

After applying the fixes, all failed checks were re-run:

- Cross-reference script: 0 missing paths, 0 section name mismatches.
- Placeholder mapping script: 9 placeholders, 9 questions, 0 orphans, exact file-list match.
- Line counts: no CONTEXT.md over 80 lines; no non-skill reference over 200 lines.
- Em dash scan: 0 in workspace-authored files.
- Absolute path scan: 0 machine-specific absolute paths in workspace-authored files (only a generic `~/.claude/skills/` install example remains inside a bundled skill).
- `.gitkeep` check: every `output/` folder has `.gitkeep`.
- Questionnaire copy check: `setup/questionnaire.md` is identical to `stages/04-questionnaire-design/output/questionnaire.md`.
- Audit wording check: all 7 stage process sections mention the audit before writing output.

## Post-Promotion Changes

This report validates the workspace at its builder output path and pre-research state. After validation, the workspace was promoted to `workspaces/ai-adoption-playbook/` and its questionnaire to `workspaces/ai-adoption-playbook/setup/questionnaire.md`. The eight industry playbook files under `shared/industry-playbook/` were then populated with source-backed research (see `shared/industry-playbook/research-sources.md`), and the workspace was registered in the root `CLAUDE.md` and `README.md`. Later post-promotion edits added the per-client engagement pattern and `engagement-intake/` folder with a concrete Stage 01 intake prompt, wired the value framework and final delivery review gates into the stage contracts, added explicit industry playbook mapping and fallback, recorded link-check and claim spot-check results, and added an operating guide, client data-handling rules, source-type tags with benchmark `as of` dates, and benefits-realization checkpoints. Paths in the check results above refer to the pre-promotion builder locations.

## Post-Promotion Re-Validation (2026-12-30)

Re-ran the checks after the post-promotion edits and completed an end-to-end dry run:

- Cross-reference script: all static Inputs paths resolve; all quoted section headings match target headings; runtime input paths resolve after the dry run produced them.
- Placeholder mapping: 10 placeholders, 10 questions (Q1-Q10), exact file-list match in both directions; no orphaned placeholders or questions.
- Line counts: no CONTEXT.md over 80 lines; no non-skill reference over 200 lines.
- Em dash, trailing whitespace, absolute path, naming, and `.gitkeep` scans: clean. Every stage `output/` folder contains only `.gitkeep`.
- Stage contracts: checkpoint step numbers valid; all process sections mention running the audit before writing output. Fixed Stage 01 partial mode so the Preliminary Adoption Snapshot also runs the audit before writing.
- Multi-client flow: copied the template to an ignored `engagements/northwind-logistics/` path, hydrated all 10 placeholders across 11 files, verified the template retained all 10 placeholders, verified Q10 recorded `Ongoing support retained: No` while keeping `stages/07-support/`, and confirmed client copies, intake materials, and `.env` were gitignored.
- End-to-end dry run: ran setup, intake, and Stages 01 through 07 in a scratch client copy with `Ongoing support retained: Yes`. All seven stages produced their declared outputs; every next-stage input resolved; Stage 03 build manifest matched every package file and Stage 06 transfer register listed every build asset ID; the support gate allowed Stage 07. The only missing declared output was the conditional partial-mode snapshot, as expected in full mode. Scratch copies were removed after verification.
