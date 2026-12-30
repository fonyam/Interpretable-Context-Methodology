# Industry Playbook: Insurance

Status: researched (2026-12-30)
Last reviewed: 2026-12-30
Source tags: [P] primary, [S] secondary. See research-sources.md.

## Adoption Barriers

- **Legacy IT and weak data foundations.** Adacta's 2026 survey of 110 European insurance decision-makers found 53% cite legacy IT as the biggest barrier to scaling claims automation; the Geneva Association reports legacy IT and weak data foundations rank among the top barriers to scaling agentic AI.
- **Workflow redesign and organisational change.** The Geneva Association's 2026 survey of 53 insurers found 60% cite difficulty redesigning workflows as a barrier to scaling agentic AI.
- **Talent gaps.** The same survey found 40% cite talent gaps, with hybrid insurance-domain and AI skills the hardest profile to hire.
- **Data privacy, cybersecurity, and compliance risk.** Among insurers adopting agentic AI, 93% rate data privacy and cybersecurity as high or critical concerns and 70% cite regulatory non-compliance.
- **State-by-state regulatory fragmentation.** As of December 3, 2026, the NAIC map lists 28 states, the District of Columbia, and Puerto Rico as adopting the AI model bulletin, while California, Colorado, and New York have their own rules and 19 states are not listed.

## Root Causes

- Core policy, claims, and underwriting systems are old and siloed, so integrating AI requires costly architectural work before models can reach production workflows.
- Governance relies heavily on manual human checkpoints; the Geneva Association reports automated guardrails, real-time monitoring, and incident reporting are still emerging.
- A 50-state patchwork of bulletins, unfair trade practice laws, and examination expectations raises the documentation, testing, and vendor-oversight burden for multi-state carriers.
- Hybrid insurance and AI talent is scarce, and task-level automation limits returns unless carriers redesign end-to-end workflows and decision rights.

## Intervention Patterns

- **Claims triage and straight-through processing.** Blits reports a median automation rate of 45.5% across four documented claims triage deployments; the Geneva Association reports 53% of insurers pursuing end-to-end claims processing see moderate or high value, with human adjudicators signing off.
- **Photo-based damage assessment.** Blits documents 13 insurance organizations with public deployments of photo-based damage assessment, making it one of the most common claims use cases.
- **Underwriting submission triage and document extraction.** The Geneva Association reports 50% of insurers pursuing underwriting submission triage see moderate or high value; Accenture cites automated document triage at 81% to 95% accuracy and quotation turnaround falling from hours or days to minutes.
- **Customer service and multi-agent workflows with human oversight.** The Geneva Association reports 44% of insurers see moderate or high value in customer service resolution, and 71% of agentic AI adopters go no further than semi-autonomous systems requiring human approval at checkpoints.

## Regulatory and Compliance Constraints

Regulated industry: yes. Insurance is regulated primarily by state insurance departments, with market conduct, rate, and claims oversight.

- **NAIC Model Bulletin on AI.** Adopted December 4, 2023, it expects insurers to maintain a written AI Systems Program covering governance, risk management, internal controls, internal audit, and third-party AI, and to ensure AI-supported decisions are not inaccurate, arbitrary, capricious, or unfairly discriminatory.
- **Unfair trade practices and claims laws.** NAIC Model 880 (Unfair Trade Practices Act), Model 900 (Unfair Claims Settlement Practices Act), and Model 902 (Unfair Property/Casualty Claims Settlement Practices Model Regulation) set standards that apply regardless of whether AI is used.
- **HIPAA where applicable.** Health insurers and health plans handling protected health information must use business associate agreements with AI vendors; a BAA must authorize any model training or other uses of PHI, and de-identified data falls outside HIPAA.
- **GDPR, CCPA/CPRA, and EU AI Act.** GDPR Article 22 restricts solely automated decisions with legal or similarly significant effects; CCPA/CPRA exempts GLBA-covered data at the data level but not the breach private right of action; the EU AI Act lists AI for risk assessment and pricing of natural persons in life and health insurance as high-risk under Annex III.
- **Vendor assurance.** NAIC expectations include third-party due diligence and audit rights or audit reports for AI vendors; SOC 2 is commonly used as evidence but is not itself a regulation.

## Benchmarks and Metrics

- **NAIC line-of-business surveys (as of 2026; earlier survey years noted in source).** 84% of 93 surveyed health insurers currently use AI or machine learning, and 92% use, plan to use, or plan to explore it; earlier surveys found 88% of auto, 70% of homeowners, and 58% of life insurers use, plan to use, or plan to explore AI (different years and definitions).
- **Geneva Association (as of 2026-12).** About 60% of 53 surveyed insurers have implemented agentic AI in production or are scaling it; two-thirds of adopters report positive returns, and 71% keep systems at or below semi-autonomous human-approved checkpoints.
- **Sapiens North American Insurance AI Maturity Index (as of 2026).** 47% of North American insurers have AI in production across core business processes; 84% consider agentic AI important, but only 16% have adopted it.
- **U.S. Census BTOS and Adacta (as of 2026-12).** 33.3% of U.S. insurance carriers and agencies used AI, versus 24.7% of all businesses; in Europe, only 17% of insurers report high or very high claims automation and 26% use or pilot generative AI in claims.

## Sources

- [P] NAIC Model Bulletin: Use of Artificial Intelligence Systems by Insurers, National Association of Insurance Commissioners, https://content.naic.org/sites/default/files/inline-files/2023-12-4%20Model%20Bulletin_Adopted_0.pdf (accessed 2026-12-30)
- [P] NAIC Members Approve Model Bulletin on Use of AI by Insurers, National Association of Insurance Commissioners, https://content.naic.org/article/naic-members-approve-model-bulletin-use-ai-insurers (accessed 2026-12-30)
- [P] Implementation of NAIC Model Bulletin: Use of Artificial Intelligence Systems by Insurers, National Association of Insurance Commissioners, https://content.naic.org/sites/default/files/legal-adoption-map-ai-model-bulletin.pdf (accessed 2026-12-30)
- [P] Artificial Intelligence topic page, National Association of Insurance Commissioners, https://content.naic.org/cipr-topics/artificial-intelligence (accessed 2026-12-30)
- [P] NAIC Survey Reveals Majority of Health Insurers Embrace AI, National Association of Insurance Commissioners, https://content.naic.org/article/naic-survey-reveals-majority-health-insurers-embrace-ai (accessed 2026-12-30)
- [P] Navigating Agentic AI Adoption in Insurance, Geneva Association, https://www.genevaassociation.org/publication/digital-ai-transformation/navigating-agentic-ai-adoption-insurance (accessed 2026-12-30)
- [P] State of Claims Automation 2026, Adacta, https://resources.adacta-fintech.com/state-of-claims-automation-market-study-2026 (accessed 2026-12-30)
- [P] Sapiens Unveils 2026 North American Insurance AI Maturity Index, Sapiens, https://sapiens.com/newsroom/sapiens-unveils-2026-north-american-insurance-ai-maturity-index-revealing-gaps-in-adoption-and-governance (accessed 2026-12-30)
- [P] State of AI in insurance, Blits, https://www.blits.ai/ai-use-cases/state-of-ai-use-cases/insurance (accessed 2026-12-30)
- [S] How insurers drive revenue by deploying AI with intent, Accenture, https://www.accenture.com/content/dam/accenture/final/accenture-com/document-fy26/q4/An-AI-Future-For-Insurance-FY26-TL-Report.pdf (accessed 2026-12-30)
- [P] Business Associates, U.S. Department of Health and Human Services, https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html (accessed 2026-12-30)
- [P] AI Act Annex III, EU AI Act Service Desk, https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3 (accessed 2026-12-30)
- [P] Are there restrictions on the use of automated decision-making?, European Commission, https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/dealing-requests-individuals/are-there-restrictions-use-automated-decision-making_en (accessed 2026-12-30)
- [P] Business Trends and Outlook Survey, U.S. Census Bureau, https://www.census.gov/hfp/btos/data_downloads (accessed 2026-12-30)
