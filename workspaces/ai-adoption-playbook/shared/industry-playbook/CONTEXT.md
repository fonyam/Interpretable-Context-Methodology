# Industry Playbook Library

One file per target industry: adoption barriers, root causes, intervention patterns, compliance controls, benchmarks.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|---------------|---------------|-----|
| Client context | `../../client-context/client-profile.md` | Industry field | Select the matching industry file |
| Research sources | `research-sources.md` | Full file | Seed benchmarks and adoption figures |
| Skill | `../../skills/research/SKILL.md` | Full file | Fill research gaps with primary sources |
| Industry playbook | `technology-telecommunications.md` | Full file (matching industry only) | Technology and telecommunications barriers and controls |
| Industry playbook | `finance.md` | Full file (matching industry only) | Finance barriers and controls |
| Industry playbook | `healthcare-pharma.md` | Full file (matching industry only) | Healthcare and pharma barriers and controls |
| Industry playbook | `retail-ecommerce.md` | Full file (matching industry only) | Retail and e-commerce barriers and controls |
| Industry playbook | `insurance.md` | Full file (matching industry only) | Insurance barriers and controls |
| Industry playbook | `manufacturing.md` | Full file (matching industry only) | Manufacturing barriers and controls |
| Industry playbook | `logistics.md` | Full file (matching industry only) | Logistics barriers and controls |
| Industry playbook | `services.md` | Full file (matching industry only) | Services barriers and controls |

## Process

1. Identify the client's industry from client context.
2. Load only the matching industry file.
3. If a section is still a stub, run the research skill to populate it from the seed sources and primary research.
4. Keep one file per industry; no facts duplicated across industry files.

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Industry playbook file | `shared/industry-playbook/<industry>.md` | Markdown with five standard sections plus sources |
