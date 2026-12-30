# Industry Playbook: Technology and Telecommunications

Status: researched (2026-12-30)
Last reviewed: 2026-12-30
Source tags: [P] primary, [S] secondary. See research-sources.md.

## Adoption Barriers

- **Legacy IT lock-in.** 88% of Americas telco CIOs say migrating from closed legacy systems is difficult, versus 73% globally; 81% acknowledge dependence on legacy vendors and systems integrators (TM Forum, 2026).
- **Governance is the top regional blocker.** 47% of Americas operators cite governance as the top barrier to AI adoption; skills lead globally at the same 47% level.
- **Data silos and OSS/BSS integration.** Operators report data silos, inconsistent data quality, and the need to integrate OSS/BSS for an end-to-end view; a programmable, less-siloed network architecture is a prerequisite for scaling AI.
- **Value is concentrated in cost reduction.** Only about 15% to 20% of operator AI deployments have an external revenue focus; most activity remains in customer care and internal network efficiency.
- **Adoption is uneven by sector.** Only 39.7% of Information-sector U.S. businesses used AI as of May 3, 2026, versus 19.8% nationally, showing headroom even in tech-heavy firms.

## Root Causes

- Legacy lock-in and silos stem from decades of closed, layered OSS/BSS and vendor dependencies; AI pilots inherit fragmented interfaces rather than a unified data model.
- Governance and skills bottlenecks persist because AI risk ownership is fragmented, with decisions not embedded in one accountable business and technology operating model.
- Cost-first business cases reflect incentives built for network efficiency; revenue-generating and customer-facing use cases remain a minority.
- Uneven adoption reflects different starting points across telecom, software, and IT services; sector-wide averages hide gaps between large platforms and smaller or legacy-heavy firms.

## Intervention Patterns

- **Modernize around open, composable interfaces first.** Use TM Forum Open Digital Architecture and Open APIs to expose data and services, reduce closed-system lock-in, and let AI agents call governed network and customer APIs.
- **Build a unified, governed data layer before scaling models.** Prioritize cross-domain data products, lineage, quality controls, and OSS/BSS integration; GSMA identifies unified data architecture as a prerequisite for telco-specific LLMs and end-to-end use cases.
- **Start with bounded assistive workflows.** Deploy customer-care agent assist and network-maintenance triage with human approval, clear escalation, and logs; these are the most AI-ready functions and the dominant early deployment pattern.
- **Run an AI governance gate for every use case.** Tier by risk, require data-protection review, vendor due diligence, human oversight, monitoring, and incident playbooks; governance is the top Americas barrier and NIS2 and the EU AI Act add board-level accountability.

## Regulatory and Compliance Constraints

Regulated industry, unevenly. Telecommunications is heavily regulated for network, consumer, and communications privacy; software and IT services face sector-specific and general data, competition, and security rules.

- **GDPR and CCPA/CPRA.** Customer, traffic, location, and employee data require lawful basis, purpose limitation, minimization, security, processor terms, transfer safeguards, and rights handling; CCPA/CPRA adds rights to know, delete, correct, opt out, and limit sensitive data.
- **FCC TCPA rules.** AI-generated voices count as artificial or prerecorded voice under the TCPA; outbound calls need prior express consent, caller identification, and opt-out mechanisms where applicable.
- **NIS2.** Providers of public electronic communications and digital infrastructure are in scope; required controls include cybersecurity risk management, supply-chain and incident handling, significant-incident notification, and management accountability.
- **EU AI Act.** Risk-based duties apply; high-risk systems face risk management, data quality, logging, documentation, human oversight, robustness, and cybersecurity obligations. Annex III high-risk rules apply from December 2, 2027; transparency and general-purpose AI rules apply earlier.
- **Export controls.** BIS requires licenses for advanced computing items to entities headquartered in Country Group D:5 or Macau, even when the entity is located elsewhere; AI Diffusion Rule requirements are not being enforced, but pre-existing license requirements remain.
- **IP and copyright.** Copyright Office reports address digital replicas, copyrightability of AI-assisted outputs, and generative AI training; controls should cover human-authorship review, training-data provenance, licensing, and output indemnity checks.

## Benchmarks and Metrics

- **U.S. AI adoption - U.S. Census Bureau BTOS (as of 2026-05-03):** 39.7% of Information-sector U.S. businesses used AI in any business function, versus 19.8% nationally.
- **Telco AI barriers - TM Forum (as of 2026; Americas n=31, directional):** 88% of Americas telco CIOs cite difficulty migrating from closed legacy systems; 47% cite governance as the top AI adoption barrier.
- **Telco AI monetisation - GSMA Intelligence (as of 2026; 700 operators):** 15% to 20% of operator AI deployments have an external revenue focus; the rest are primarily internal cost and efficiency plays.
- **Metrics to track:** AI-attributable revenue per deployment, time-to-market for new services, OSS/BSS integration cycle time, incident rate and mean time to resolve, and human-override rate on AI-assisted decisions.

## Sources

- [P] Innovate Americas 2026: Legacy IT is blocking Americas telcos from turning AI into growth, TM Forum, https://tmforum.org/news-insight/newsroom/legacy-it-is-blocking-americas-telcos-from-turning-ai-into-growth (accessed 2026-12-30)
- [P] Charting AI Monetisation: The Telco Landscape Report 2026, GSMA Intelligence, https://www.gsma.com/solutions-and-impact/connectivity-for-good/external-affairs/wp-content/uploads/2026/01/AI4I_AI_Monetisation_Models.pdf (accessed 2026-12-30)
- [P] Large Firms With at Least 20 Employees Biggest AI Users, U.S. Census Bureau, https://www.census.gov/library/stories/2026/05/ai-use-businesses.html (accessed 2026-12-30)
- [P] AI Act, European Commission, https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai (accessed 2026-12-30)
- [P] NIS2 Directive: securing network and information systems, European Commission, https://digital-strategy.ec.europa.eu/en/policies/nis2-directive (accessed 2026-12-30)
- [P] Declaratory Ruling, FCC 24-17, Federal Communications Commission, https://docs.fcc.gov/public/attachments/FCC-24-17A1.pdf (accessed 2026-12-30)
- [P] California Consumer Privacy Act (CCPA), California Attorney General, https://oag.ca.gov/privacy/ccpa (accessed 2026-12-30)
- [P] Guidance Regarding Enforcement of License Requirements for Advanced Computing Items, Bureau of Industry and Security, https://bis.gov/media/documents/bis-guidance-may-31-2026.pdf (accessed 2026-12-30)
- [P] Copyright and Artificial Intelligence, U.S. Copyright Office, https://www.copyright.gov/ai/ (accessed 2026-12-30)
- [P] Regulation (EU) 2016/679 (GDPR), European Commission / EUR-Lex, https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng (accessed 2026-12-30)
- [P] Open Digital Architecture (ODA), TM Forum, https://www.tmforum.org/oda/about-oda (accessed 2026-12-30)
