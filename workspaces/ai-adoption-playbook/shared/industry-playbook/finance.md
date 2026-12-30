# Industry Playbook: Finance

Status: researched (2026-12-30)
Last reviewed: 2026-12-30
Source tags: [P] primary, [S] secondary. See research-sources.md.

## Adoption Barriers

- **Data quality and availability.** CCAF's 2026 survey reports 40% of industry respondents cite data availability and quality as a leading pain point, rising to 49% among traditional financial institutions; IIF-EY lists data quality, skilled staff, and limited data availability as the three most common barriers.
- **Legacy system integration.** The Hong Kong SFC 2026 survey of 20 large firms found 70% cite difficulty integrating AI with existing technology, and CCAF reports 46% of AI vendors cite legacy and siloed environments as a client challenge.
- **Security, privacy, and third-party risk.** The Bank of England and FCA 2026 survey found 40% cite information security or operational resilience as a major constraint on third-party AI adoption; 74% of CCAF respondents rate data privacy and protection as a top risk.
- **Regulatory uncertainty.** CCAF 2026 reports 69% of industry respondents rank clearer regulatory guidance as a top priority.
- **Talent and data literacy.** Gartner's 2025 survey reports data literacy and technical skills, plus inadequate data quality, remain the largest obstacles to AI adoption.

## Root Causes

- Fragmented data estates and legacy core systems make clean, permissioned data hard to assemble for training and retrieval.
- Control frameworks were built for traditional models; FINRA and the Federal Reserve now expect supervision, testing, monitoring, and documentation that many firms have not yet adapted for generative and agentic AI.
- Regulatory expectations are principles-based and jurisdiction-specific, leaving firms to translate broad duties into concrete testing and human-oversight controls.
- Hybrid domain and AI talent is scarce, and 55% of CCAF industry respondents find it difficult to measure AI's value, slowing the move from pilot to production.

## Intervention Patterns

- **Document extraction and KYC review.** Societe Generale's Instant-KYC checks a file in 1 to 2 seconds versus 30 to 60 minutes manually, with 60% of treated cases needing no human intervention; EY's commercial loan review of about 11,000 documents across 145 facilities cut review time from 6 to 8 hours to 15 to 30 minutes.
- **Compliance and regulatory review.** RAKBANK digitized and indexed 2 million documents and cut compliance case processing from 80 to 20 minutes, reporting 75% less time on regulatory review.
- **Summarization and information extraction.** FINRA's 2026 oversight report identifies summarization and information extraction as the top generative AI use case among member firms.
- **AI-assisted fraud and risk analytics.** CCAF reports fraud detection (58%) and credit risk modelling (54%) lead risk and compliance applications at pilot stage or beyond.

## Regulatory and Compliance Constraints

Regulated industry: yes. Financial services is subject to prudential, conduct, securities, and privacy supervision.

- **SEC and FINRA.** FINRA rules are technology-neutral and continue to apply to generative AI, including Rule 3110 supervision, communications, recordkeeping, and fair dealing; FINRA's 2026 report flags agent autonomy, scope and authority, and auditability as risks. The SEC withdrew its 2023 predictive data analytics proposal in June 2025 and has not finalized an AI-specific rule.
- **Model risk management.** Federal Reserve SR 26-2 (April 17, 2026) supersedes SR 11-7 and SR 21-8 and is most relevant to banking organizations over $30 billion in assets; generative and agentic AI fall outside its scope and remain subject to general risk governance.
- **EU AI Act.** AI systems used to evaluate creditworthiness of natural persons or establish credit scores are high-risk under Annex III, with an exception for financial fraud detection.
- **Privacy and data protection.** GDPR Article 22 restricts decisions based solely on automated processing that produce legal or similarly significant effects and requires meaningful human intervention; CCPA/CPRA exempts GLBA-covered data at the data level, except the breach private right of action.
- **SOC 2 and vendor assurance.** SOC 2 is a voluntary attestation, not a regulator-issued rule, but is commonly requested in vendor diligence alongside contractual audit rights and security monitoring.

## Benchmarks and Metrics

- **U.S. Census BTOS (as of 2026-12).** 36.5% of finance and insurance businesses used AI, up from 29.4% a year earlier and above the 24.7% all-business rate; securities and investment firms lead at 46.2%, insurers are 33.3%, and lenders are 25.5%.
- **NVIDIA State of AI in Financial Services (as of 2026).** 65% of respondents say their organization is actively using AI, up from 45% in 2024; 61% use or assess generative AI and 42% use or assess agentic AI.
- **CCAF Global AI in Financial Services (as of 2026).** 81% of surveyed financial services firms are adopting AI at some level, 40% report advanced adoption, and only 14% see AI as transformational to strategy and competitive advantage.
- **Bank of England and FCA (as of 2026).** 86% of UK financial services respondents report using AI, up from 75% in 2024; generative AI accounted for 56% of reported AI systems.

## Sources

- [P] 2026 Global AI in Financial Services Report, Cambridge Centre for Alternative Finance, https://www.jbs.cam.ac.uk/faculty-research/centres/alternative-finance/publications/2026-global-ai-in-financial-services-report (accessed 2026-12-30)
- [P] State of AI in Financial Services: 2026 Trends, NVIDIA, https://www.nvidia.com/en-us/industries/finance/ai-financial-services-report (accessed 2026-12-30)
- [P] Artificial intelligence in UK financial services - 2026, Bank of England, https://www.bankofengland.co.uk/report/2026/artificial-intelligence-in-uk-financial-services-2026 (accessed 2026-12-30)
- [P] Gartner Survey Shows Finance AI Adoption Remains Steady in 2025, Gartner, https://www.gartner.com/en/newsroom/press-releases/2025-11-18-gartner-survey-shows-finance-ai-adoption-remains-steady-in-2025 (accessed 2026-12-30)
- [P] IIF-EY Global Annual Survey Report on AI Use in Financial Services, Institute of International Finance and EY, https://www.iif.com/LinkClick.aspx?fileticket=VMyegdmOAIeYa1Qv6kZ5Ew%3D%3D&portalid=0 (accessed 2026-12-30)
- [P] Large Firm AI Readiness Survey, Securities and Futures Commission (Hong Kong), https://www.sfc.hk/-/media/EN/files/COM/Reports-and-surveys/SFC_LargeFirmAIReadinessSurvey_02112026_EN.pdf (accessed 2026-12-30)
- [P] GenAI: Continuing and Emerging Trends, 2026 FINRA Annual Regulatory Oversight Report, FINRA, https://www.finra.org/rules-guidance/guidance/reports/2026-finra-annual-regulatory-oversight-report/gen-ai (accessed 2026-12-30)
- [P] SR 26-2: Revised Guidance on Model Risk Management, Federal Reserve Board, https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm (accessed 2026-12-30)
- [P] Conflicts of Interest Associated with the Use of Predictive Data Analytics, U.S. Securities and Exchange Commission, https://www.sec.gov/rules-regulations/2025/06/s7-12-23 (accessed 2026-12-30)
- [P] Are there restrictions on the use of automated decision-making?, European Commission, https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/dealing-requests-individuals/are-there-restrictions-use-automated-decision-making_en (accessed 2026-12-30)
- [P] AI Act Annex III, EU AI Act Service Desk, https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3 (accessed 2026-12-30)
- [S] Case study: AI-powered commercial loan document review, EY, https://www.ey.com/en_us/insights/banking-capital-markets/case-study-ai-powered-commercial-loan-document-review (accessed 2026-12-30)
- [S] Societe Generale automates KYC document checks with AI, case-studies.ai, https://case-studies.ai/case-studies/process-automation/PA-209-kyc-document-checks-societe-generale (accessed 2026-12-30)
- [S] RAKBANK customer story, Microsoft, https://www.microsoft.com/en/customers/story/24080-rakbank-azure-open-ai-service (accessed 2026-12-30)
- [P] Business Trends and Outlook Survey, U.S. Census Bureau, https://www.census.gov/hfp/btos/data_downloads (accessed 2026-12-30)
- [S] How many finance and insurance firms use AI? 2026 numbers, BuildWithTrend, https://buildwithtrend.com/articles/ai-use-finance-insurance (accessed 2026-12-30)
