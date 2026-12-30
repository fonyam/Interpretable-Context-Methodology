# Industry Playbook Library

One file per target industry: adoption barriers, root causes, intervention patterns, compliance controls, benchmarks.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|---------------|---------------|-----|
| Client context | `../../client-context/client-profile.md` | Industry field | Select the matching industry file |
| Research sources | `research-sources.md` | Full file | Research method, verification log, seed materials, and maintenance cadence |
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

1. Identify the client's industry from client context and map it to a file: technology & telecommunications -> `technology-telecommunications.md`; finance -> `finance.md`; healthcare & pharma -> `healthcare-pharma.md`; retail & e-commerce -> `retail-ecommerce.md`; insurance -> `insurance.md`; manufacturing -> `manufacturing.md`; logistics -> `logistics.md`; services -> `services.md`.
2. Load only the matching industry file.
3. If the industry is not one of the eight, use `services.md` as the generic baseline, run `../../skills/research/SKILL.md` for sector-specific barriers and compliance controls, and record the playbook gap in the Stage 01 output.
4. If a section is still a stub, run the research skill to populate it from the seed sources and primary research.
5. Keep one file per industry; no facts duplicated across industry files.
6. Review each file on the cadence in `research-sources.md`, recheck links and sources, verify `[P]` or `[S]` tags and benchmark `as of` dates, and update its `Last reviewed` date.

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Industry playbook file | `shared/industry-playbook/<industry>.md` | Markdown with five standard sections, `Last reviewed` date, benchmark `as of` dates, and tagged sources |
