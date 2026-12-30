# Industry Playbook: Manufacturing

Status: researched (2026-12-30)
Last reviewed: 2026-12-30
Source tags: [P] primary, [S] secondary. See research-sources.md.

## Adoption Barriers

- **Data quality and contextualization.** In the 2026 Manufacturing Leadership Council survey, about 63% cited data issues as a top challenge, more than 20 points above the next barrier; 62.3% specifically cited poor-quality data.
- **Skills and staffing.** 36% of mechanical and plant engineering firms lack personnel resources and 30% lack qualified personnel; 40.2% of manufacturers cite lack of appropriate skills as a top AI challenge.
- **Legacy integration and reliability.** 50% of manufacturers cite integration with legacy or existing systems as a scaling obstacle; 39% cite cost or unclear ROI and 33% cite accuracy or reliability concerns.
- **Weak business case and pilot purgatory.** 41.5% cite understanding the business case and 29.8% implementation costs; only 17% are expanding AI across multiple functions, while 38% remain in pilots or small-scale projects.
- **Strategy and ROI ambiguity.** 32% lack a mature digitalisation, data, or AI strategy and 31% see unclear benefits or ROI.

## Root Causes

- Legacy OT/IT silos and inconsistent plant data: 63% of manufacturers needed data cleanup and mapping before AI pilots, 30% named data quality as their top pain, and 21% said inconsistent formatting across plants was the biggest barrier.
- Capability and operating-model gaps: only 41% have an AI centre of excellence or core team, and 45% rely only on compulsory basic AI training.
- Portfolio and value discipline: most initiatives remain isolated proofs of concept, with weak business-case ownership and few cross-functional deployments.
- AI bolted on rather than built into work: 30% of failed or limited-success pilots cite adoption resistance and 43% cite integration challenges.

## Intervention Patterns

- **Predictive maintenance.** WEF Lighthouse GlobalFoundries used ML predictive maintenance, remote support, and ML quality control, lifting labour productivity 40% and cutting new-product prototyping time 30%; BlueScope reported about 2,000 hours of avoided unplanned downtime over three years with Siemens Senseye.
- **Machine-vision quality inspection.** WEF reports Tongwei Solar used mostly AI across 50+ use cases to cut defect rates 41% and conversion costs 37%; Beijing Shougang's 67 use cases, 61% AI-enabled, cut defects 35% and customer complaints 55%.
- **Digital twins and advanced process control.** WEF Lighthouse cases report process digital twins for batch manufacturing cutting batch cycle time 17% and mathematical optimization for scheduling raising productivity 26%.
- **Domain-led AI centre of excellence plus frontline capability.** Sites mature in at least three core processes (quality, maintenance, workforce) were twice as likely to scale pilots, with median productivity gains of 18% versus 9%.

## Regulatory and Compliance Constraints

Partially regulated and sector-specific.

- **ISO 9001 and ISO/IEC 42001.** ISO 9001 quality-management requirements apply to AI-enabled processes; ISO/TC 176 guidance directs auditors to identify AI systems in scope. ISO/IEC 42001 is a voluntary AI management-system standard.
- **Automotive quality.** IATF 16949:2016 applies to automotive suppliers, including production and embedded software; November 2025 sanctioned interpretations remain in force.
- **Product safety and EU machinery.** Safety components with fully or partially self-evolving ML behavior are listed in Machinery Regulation (EU) 2023/1230 Annex I Part A and require third-party conformity assessment from 2027. The 2026 Digital Omnibus moved machinery into AI Act Annex I Section B, with AI requirements to be added by delegated acts intended to apply by August 2, 2028.
- **EU AI Act.** Under Article 6(1), AI is high-risk when it is a safety component of an Annex I product requiring third-party conformity assessment; Annex III also covers employment and worker-management uses. Non-safety quality-control AI is not automatically high-risk.
- **OSHA, export controls, and IP.** General duty, machine-guarding, and safety obligations still apply. U.S. EAR/ITAR and EU dual-use rules may reach controlled software, technical data, and cross-border model access. Protect process data and model weights as trade secrets and contractually limit vendor training on plant data.

## Benchmarks and Metrics

- **Frontier-site gains - WEF Global Lighthouse Network (as of 2025-09):** WEF's 2025 Lighthouse cohort averaged 40% higher labour productivity, 48% shorter lead time, 41% fewer product defects, and 44% shorter cycle time; AI and generative AI enabled up to 50% of top use cases.
- **Mainstream adoption - Deloitte (as of 2025):** Deloitte's 2025 survey found 29% using AI/ML at facility or network level and 23% piloting AI/ML; 24% had deployed generative AI and 38% were piloting it.
- **Scaling gap (as of 2026-10):** 94% of manufacturers were exploring or had implemented AI in October 2026, but only 17% were expanding across multiple functions and 38% were running pilots or small-scale projects.
- **Maturity payoff - WEF Global Lighthouse Network (as of 2025):** Lighthouses mature in quality, maintenance, and workforce practices were twice as likely to scale, with 18% median productivity gains versus 9% for less mature sites.

## Sources

- [P] Survey: GenAI Adoption Surges In Manufacturing, Manufacturing Leadership Council, https://manufacturingleadershipcouncil.com/survey-genai-adoption-surges-as-manufacturers-continue-to-grapple-with-data-skills-issues (accessed 2026-12-30)
- [P] Manufacturing Industry Pulse Report, Sikich, https://go.sikich.com/rs/345-ICF-683/images/Sikich%20Manufacturing%20Industry%20Pulse%20Report.pdf?version=0 (accessed 2026-12-30)
- [P] Results of the VDMA survey Artificial Intelligence and Machine Learning in Mechanical and Plant Engineering, VDMA, https://www.vdma.eu/documents/d/group-34568/2026-10-20-vdma-sud-ki-umf-2026-v07-3o-en (accessed 2026-12-30)
- [P] The Great Acceleration, Manufacturers Alliance, https://www.manufacturersalliance.org/sites/default/files/2026-05/AI2026-Report-F.pdf (accessed 2026-12-30)
- [P] 2025 Smart manufacturing survey, Deloitte, https://www.deloitte.com/global/en/insights/industry/manufacturing-industrial-products/2025-smart-manufacturing-survey.html (accessed 2026-12-30)
- [P] Global Lighthouse Network 2025, World Economic Forum, https://www.weforum.org/press/2025/09/global-lighthouse-network-2025-world-economic-forum-recognizes-12-new-sites-driving-holistic-transformation-in-manufacturing (accessed 2026-12-30)
- [P] The Mindset Shifts Driving Impact and Scale in Digital Transformation, World Economic Forum, https://reports.weforum.org/docs/WEF_Global_Lighthouse_Network_2025.pdf (accessed 2026-12-30)
- [P] Why some industrial transformations succeed and scale?, World Economic Forum, https://www.weforum.org/stories/2025/10/takeaways-from-the-world-largest-dataset-industrial-transformation (accessed 2026-12-30)
- [S] BlueScope saves ~2,000 hours with predictive maintenance, Siemens, https://news.siemens.com/en-us/bluescope-predictive-maintenance (accessed 2026-12-30)
- [S] Here's what AI for manufacturers looks like in 2026, RSM US, https://www.rsmus.com/insights/industries/manufacturing/manufacturers-using-ai-2026 (accessed 2026-12-30)
- [P] ISO/IEC 42001 explained, ISO, https://www.iso.org/insights/iso-42001-explained (accessed 2026-12-30)
- [P] Auditing a Quality Management System that uses Artificial Intelligence (AI) systems, ISO/TC 176 Auditing Practices Group, https://committee.iso.org/files/live/sites/tc176/files/2026%20APG%20Papers/Auditing%20a%20QMS%20using%20AI.pdf (accessed 2026-12-30)
- [P] IATF 16949:2016 - Sanctioned Interpretations (November 2025), International Automotive Task Force, https://www.iatfglobaloversight.org/wp/wp-content/uploads/2025/11/IATF-16949-SIs-Nov-2025.pdf (accessed 2026-12-30)
- [P] Regulation (EU) 2023/1230 (Machinery Regulation), EUR-Lex, https://eur-lex.europa.eu/eli/reg/2023/1230/2026-07-27/eng (accessed 2026-12-30)
- [P] Regulation (EU) 2026/1744 (Digital Omnibus on AI), EUR-Lex, https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng (accessed 2026-12-30)
- [P] Article 6 - Classification rules for high-risk AI systems, EU AI Act Service Desk, https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6 (accessed 2026-12-30)
