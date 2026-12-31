# Industry Playbook Research Sources and Method

Last reviewed: 2026-12-30
Maintenance cadence: quarterly (next review 2027-03-31), plus an ad hoc review when a cited regulation or major benchmark changes.

## Research Method

1. Use seed materials when supplied: research pack README with methodology and sources, adoption data CSV files, chart exports (svg, pdf, png), companion HTML page, build scripts, and session notes with barrier and intervention notes.
2. Run desk research with `../../skills/research/SKILL.md`, preferring primary sources: regulator and government rules, guidance, and statistics, peer-reviewed studies, and named industry surveys and reports. Use vendor case studies only for reported deployment examples and label them as such.
3. Populate each industry file's five sections: Adoption Barriers, Root Causes, Intervention Patterns, Regulatory and Compliance Constraints, and Benchmarks and Metrics. Companion references use a scoped structure, link shared baseline facts to the parent industry file, and are not selectable industry files.
4. Record every cited source in the file's Sources list with publisher, title, date when available, URL, and access date.
5. Label unverified sections as stubs and record gaps in the engagement output instead of presenting them as researched facts.
6. Set and update the file's `Last reviewed` date only after rechecking its links and key claims.

## Source Classification

- `[P]` primary: regulator, court, or standards-body text; official statistics; peer-reviewed research; or an original survey or report published by the organization that conducted it.
- `[S]` secondary: vendor case studies or customer stories, third-party case study summaries, commentary, or analyses that interpret someone else's data.
- Use primary sources for regulatory constraints and benchmarks. Use secondary sources only for reported deployment examples and label them as reported examples.
- Record benchmark dates in the `as of YYYY-MM-DD`, `as of YYYY-MM`, or `as of YYYY` format so comparisons show when the measurement applies.

## Seed Materials and Engagement Intake

Ask the consultant for the research pack and session notes at engagement start, or use copies placed in the per-client workspace `engagement-intake/materials/` folder. Keep source materials outside the pristine template and do not hardcode local machine paths in workspace files.

If no seed materials are available, rely on the research skill and primary sources.

## Verification Log (2026-12-30)

- Link check: 110 URL references (102 unique) across the eight industry files. 68 returned HTTP 200 or 202; 40 were blocked by anti-bot or rate-limit controls or timed out (403, 429, 000); 2 FTC pages returned 404 to command-line checks but loaded through browser-equivalent fetch. No dead links found. Recheck blocked links in a browser during the next review.
- Spot-check against primary sources: verified representative claims in all eight files, including Federal Reserve SR 26-2 (April 17, 2026), FINRA 2026 GenAI oversight report, FDA January 2025 draft AI credibility guidance, FTC Operation AI Comply and Consumer Reviews Rule Q&A, AMA 2026 physician survey, NAIC Model Bulletin and Geneva Association 2026 insurance survey, McKinsey and EuroCommerce 2026 retail report, BCG and Alpega 2026 logistics survey, WEF Global Lighthouse Network 2025, Manufacturing Leadership Council 2026 survey, Thomson Reuters Future of Professionals 2026, ABA Formal Opinion 512, FCC 24-17, and U.S. Census BTOS May 2026. Spot-checked claims matched their cited sources; no corrections were required.
- Distribution addendum (2026-12-30): added `distribution-wholesale.md` and the companion `references/technology-distribution-avnet.md`. The library now has 136 URL references (119 unique) across nine industry files plus the companion; the two new files cite 26 references (21 unique URLs). Of the 21 unique URLs cited in the new files, 17 returned HTTP 200 or 202; two McKinsey URLs timed out from the command line (000), one FTC URL returned 404 to command-line checks but loaded through browser-equivalent fetch, and the SEC filing returned 403 to a generic client but 200 with a SEC-compliant user agent. No dead links found.
- Distribution spot-check: verified representative claims against the NAW/Infor 2026 AI Adoption Index, NAW/Descartes change-management report, Distribution Strategy Group AI and technology surveys, U.S. Census BTOS AI Supplement, ECIA distributor reports, McKinsey distribution article excerpts, BIS red-flag guidance, OFAC compliance framework, EU GPSR summary, DOJ RealPage settlement, the Avnet FY2026 Form 10-K and fact sheet, and the CIO interview with Avnet's CIO. Spot-checked claims matched their cited sources; no corrections were required.
- Source and date check: every source is tagged `[P]` or `[S]`, and every benchmark data bullet carries an `as of` date (metrics-to-track lines are guidance, not data).

## Maintenance Cadence

1. Quarterly: run a link check across all industry files and companion references and fix or replace dead URLs.
2. Quarterly: reopen primary sources for regulatory and benchmark claims and update changed figures, dates, or rules.
3. Quarterly: spot-check at least two claims per industry file and companion reference, verify source tags and benchmark `as of` dates, and record the review date in that file's `Last reviewed` line.
4. Ad hoc: update immediately when a cited regulation, guidance document, or major benchmark changes.
5. Record new sources in the same format: publisher, title, date, URL, access date, and `[P]` or `[S]` tag.
