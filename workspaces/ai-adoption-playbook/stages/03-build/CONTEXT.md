# Build

Produce deployable workflow assets from the design spec.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Stage 02 | `../02-design/output/ai-workflow-design-spec.md` | Full file | Build contract and acceptance criteria |
| Reference | `references/integration-guides.md` | Full file | Configure client integrations |
| Reference | `references/prompt-standards.md` | Full file | Write prompts and system prompts |
| Reference | `references/skills-pack-standards.md` | Full file | Package deployable skills packs |
| Reference | `references/asset-manifest-format.md` | Full file | Write build manifest |
| Reference | `references/security-data-handling.md` | Full file | Handle secrets and client data safely |
| Reference | `../../shared/tool-model-catalog/selection-criteria.md` | Full file | Choose approved tools and models |
| Skill | `../../skills/zapier-workflow-create/SKILL.md` | Full file (when Zapier is used) | Build Zapier workflows |
| Skill | `../../skills/n8n-v2-workflow-skill/SKILL.md` | Full file (when n8n is used) | Build n8n workflows |
| Skill | `../../skills/writing-for-agents/SKILL.md` | Full file (when authoring skills packs) | Write agent-facing assets |
| Tool setup | `../../shared/setup-guides/python-setup.md` | Full file | Scripting and data schemas |
| Tool setup | `../../shared/setup-guides/zapier-sdk-setup.md` | Full file (when Zapier is used) | Zapier build tooling |

## Process

1. Read the AI Workflow Design Spec.
2. Select tools and models using the tool and model catalog selection criteria.
3. Produce configured automations, prompt library and system prompts, agent and tool configs, data schemas, integration settings, and deployable skills packs.
4. Apply security and data-handling rules for secrets, client data, and access boundaries.
5. Run the audit, then write the build manifest and assemble the Workflow Build Package in `output/`.

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 2 | Tool and model selection plus asset build plan | Approve stack choices before building assets |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Spec coverage | Every workflow component in the Design Spec has a built asset or documented deferral |
| Security | No secret is hardcoded in any asset; data boundaries follow security rules |
| Manifest complete | Build manifest lists every asset with its type, version, and purpose |
| Packaged for deployment | Skills packs and configs follow packaging standards |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Workflow Build Package | `output/workflow-build-package/` | Directory: configured automations, prompt library, agent/tool configs, data schemas, integration settings, skills packs, `build-manifest.md` |
