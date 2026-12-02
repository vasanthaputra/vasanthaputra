# Shiva Domala: GRC and AI governance

I have 19 years in information security and GRC. I was most recently a VP at Wells Fargo, leading the enterprise GRC platform and a 30+ person team. Before that I worked at Infosys, Deloitte and Wipro, including on the Operational Control Framework for Bank of America under OCC mandates. Certifications: CISSP, CISM (exam passed), ISO 27001 Lead Implementer.

Since April 2026 I've built GRC tools with AI coding agents. I design the controls, rules and pass criteria and check the results. The agents write the code. Every rule cites a published source, and AI accuracy is measured, not claimed.

📧 sdomalas@gmail.com · [linkedin.com/in/shivadomala](https://linkedin.com/in/shivadomala)

---

## GRC work

### 🛡️ [tprm-assurance](https://github.com/vasanthaputra/tprm-assurance): third-party risk and SOC 2 reliance *(public)*

This tool answers the two questions a vendor risk team faces: is our vendor inventory complete, and can we rely on this vendor's SOC 2 report? **Live showcase:** [domaskai.com/projects/tprm](https://domaskai.com/projects/tprm)

- **Vendor register:** checks the inventory against accounts payable, reassessment timing by tier, data processing agreements, and SOC 2 report type, age and bridge letters. Rules cite the 2023 interagency TPRM guidance and GDPR Article 28.
- **Risk acceptance (exceptions):** checks approver authority, a named owner, an expiry date, maximum duration by risk rating, and ageing.
- **SOC 2 reliance review:** reads the period, opinion, scope, carved-out subservice providers, customer controls (CUECs) and test exceptions, each with its page number. Rules propose findings, and **a person approves or rejects each one**. Every decision is logged and tied to the exact report version.
- **Measured accuracy:** on two real SOC 2 reports, Claude matched 25–26 of 27 hand-checked facts with **0 factual errors**. It found the same 13 findings as the answer key, at $0.18–$0.36 per report. The reports are kept private and only anonymized results are published.
- **Disagreement queue:** when two readings of a report differ, a person resolves each difference before anything is approved, and the merge is blocked until they do.

### 🗺️ FedRAMP 20x Control Map: a common control framework in miniature *(private; walkthrough on request)*

- 10 common controls. Each states its intent, the evidence it needs and a pass/fail rule, and is mapped to NIST SP 800-53, ISO 27001 Annex A and SOC 2.
- All 46 FedRAMP 20x Key Security Indicators are read from fedramp.gov and linked to the controls. The gaps are listed rather than hidden: 12 match directly, 16 share an underlying control, and 18 aren't yet covered.
- **Continuous control monitoring:** read-only checks test the pass rules against my own GitHub repositories, such as branch protection, secret scanning, dependency alerts and code review.

### At a glance

| Area | Experience |
|---|---|
| Control frameworks | Bank of America OCC framework; common controls mapped across SOC 2, ISO 27001, NIST 800-53 and FedRAMP 20x |
| Policy and exceptions | Avon vendor and policy exception programs; risk-acceptance rules tied to NIST 800-53 |
| Third-party risk | 40+ onsite vendor assessments for Citibank; SOC 2 reliance tooling |
| Audit and regulators | OCC, Federal Reserve and internal audit evidence at Wells Fargo |
| AI governance | Wells Fargo GenAI tool intake and risk review, aligned with NIST AI RMF and ISO/IEC 42001 |
| GRC platforms | RSA Archer (expert), ServiceNow GRC/IRM, IBM OpenPages |

---

## Other products I build with AI

The product repositories are private because they hold commercial or user data. I'm happy to walk through any of them on a call.

- **[Pnlytics](https://pnlytics.io)** *(live)*: performance analytics SaaS for futures traders. It runs on FastAPI and Postgres, keeps each customer's data separate, has 340+ automated tests and gets recurring security audits with tracked fixes. Two sanitized postmortems are public: [database egress storm](https://github.com/vasanthaputra/ai-portfolio/blob/main/postmortems/2026-07-database-egress-storm.md) and [health check killing live workers](https://github.com/vasanthaputra/ai-portfolio/blob/main/postmortems/2026-07-worker-healthcheck-kills.md).
- <img src="assets/smarana-icon.png" width="18" alt="Smarana app icon"> **Smaraṇa** *(iOS and Android)*: a Sanskrit chant-learning app with speech recognition that runs on the device, so no audio leaves the phone.
- <img src="assets/wordglow-icon.png" width="18" alt="WordGlow app icon"> **WordGlow** *(iOS/iPadOS)*: speech practice for neurodivergent children. It runs entirely on the device, with no accounts and no telemetry.
- [renko-strategy-optimizer](https://github.com/vasanthaputra/renko-strategy-optimizer) *(public)*: a backtester and optimizer for trading strategies.

## How I work with AI

Building these taught me AI risk from the builder's side: prompt injection in agent workflows, keeping secrets safe when an agent can run commands, and checking code I didn't type. I apply the same discipline to GRC. AI proposes, a person decides, every decision is logged, and accuracy is measured before anyone relies on it.
