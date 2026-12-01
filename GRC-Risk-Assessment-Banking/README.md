# Banking Operational Risk Assessment

**Portfolio project | Governance, Risk & Compliance (GRC)**  
**Source activity:** Google Cybersecurity Professional Certificate — Risk Register / Risk Assessment exercise  
**Assessment type:** Simulated educational exercise  
**Status:** Completed portfolio demonstration

## Project overview

This project demonstrates a structured cybersecurity risk assessment for a fictional commercial bank. It applies a simple likelihood-and-severity scoring model to five risks affecting the bank's funds, information and operations, then uses the resulting scores to support prioritisation.

The assessment is based on the operating environment and completed exemplar supplied in the Coursera activity. The original exemplar scores are retained for traceability. Additional explanations and proposed treatments are presented as portfolio analysis, not as findings from a real bank.

## Scenario

The bank operates in a coastal area with low reported crime rates. Its operating environment includes:

- 100 employees working on-premises and 20 remote employees.
- 2,000 individual customer accounts and 200 commercial accounts.
- Third-party marketing relationships with a professional sports team and ten local businesses.
- Strict financial and regulatory obligations, including maintaining sufficient cash availability to meet daily requirements.

The bank's use of employees, remote access, information systems and third-party relationships creates several potential pathways for security events. Its coastal location also introduces environmental and business-continuity considerations.

## Assessment objectives

1. Identify the five risks specified in the learning activity.
2. Assess the likelihood and potential severity of each risk using the supplied 1–3 scale.
3. Calculate a priority score for each risk.
4. Explain the resulting prioritisation and suggest proportionate risk treatments.

## Risk register summary

The priority score is calculated as:

**Likelihood × Severity = Priority**

| ID | Risk | Vulnerability / scenario | Likelihood | Severity | Priority |
|---|---|---|---:|---:|---:|
| R-01 | Business email compromise | An employee is tricked into sharing confidential information. | 2 | 2 | **4** |
| R-02 | Compromised user database | Customer data is poorly encrypted. | 2 | 3 | **6** |
| R-03 | Financial records leak | A database server containing backed-up data is publicly accessible. | 3 | 3 | **9** |
| R-04 | Theft | The bank's safe is left unlocked. | 1 | 3 | **3** |
| R-05 | Supply chain disruption | Deliveries are delayed due to natural disasters. | 1 | 2 | **2** |

The highest-scoring risk is the potential exposure of financial records through a publicly accessible database server (R-03). It receives a priority score of 9 because the scenario is assessed as both highly likely and potentially catastrophic.

## Operating-environment notes

The bank's employees, remote workers, customer accounts and third-party business relationships create multiple channels through which information or funds could be exposed. Poor access controls, social engineering, insecure data storage or supplier disruption could affect confidentiality, financial resources and service availability. Although the bank is in a low-crime area, that factor does not remove cyber or environmental risks.

## Key observations

- **R-03 — Financial records leak (9):** Highest priority. A publicly accessible backup database could expose sensitive financial information at scale, creating financial, regulatory and reputational consequences.
- **R-02 — Compromised user database (6):** High potential impact because customer information is involved. Encryption weaknesses increase the consequences of unauthorised access.
- **R-01 — Business email compromise (4):** Employee-targeted deception is plausible in an organisation with many people handling data. It could lead to disclosure or fraudulent instructions.
- **R-04 — Theft (3):** The potential impact is high, but the exemplar assigns low likelihood because the bank operates in an area with low crime rates. Physical security weaknesses should still be addressed.
- **R-05 — Supply chain disruption (2):** The coastal location creates exposure to natural hazards, but the exemplar treats a major delivery disruption as relatively unlikely. Delays could nevertheless affect cash availability and continuity.

## Recommended next steps

1. Restrict database and backup-system access to authorised users and trusted network paths; disable public access unless explicitly required and approved.
2. Review encryption of customer data at rest and in transit, and verify key-management arrangements.
3. Introduce email security controls, multi-factor authentication, staff awareness training and a process for verifying payment or account-change requests.
4. Maintain physical access controls and safe-locking procedures, supported by documented checks.
5. Identify critical suppliers, assess their continuity arrangements and document alternative delivery and contingency procedures.
6. Assign each treatment to an accountable owner, set target dates and retain evidence of completion.
7. Reassess residual risk after controls have been implemented and their effectiveness verified.

## Scope, assumptions and limitations

This is a simulated learning exercise using the facts and scores in the supplied Coursera exemplar. No actual bank, systems, employees, customers, control evidence or incident records were examined. The likelihood and severity scores are illustrative judgements, not measured probabilities or verified control assessments. The priority score is a simple comparative tool and should not be interpreted as a complete enterprise risk rating.

In a real assessment, a GRC analyst would validate the asset inventory, threat information, existing controls, incident history, business impact, regulatory obligations and risk appetite with relevant stakeholders. Risk owners and authorised management would approve treatment decisions and any risk acceptance.

## Files in this repository

- [`risk-register.csv`](risk-register.csv) — spreadsheet-friendly risk register.
- [`risk-assessment.md`](risk-assessment.md) — detailed rationale for the scores.
- [`methodology.md`](methodology.md) — scoring approach and limitations.
- [`recommendations.md`](recommendations.md) — proposed treatment actions.

## Learning outcomes demonstrated

- Understanding of cybersecurity risk and the operating environment.
- Identification of vulnerabilities and potential business consequences.
- Basic risk scoring and prioritisation.
- Clear documentation of assessment assumptions.
- Translation of identified risks into proposed treatment actions.

---

**Disclaimer:** This portfolio project is an independent educational demonstration based on Google Cybersecurity Certification course-provided fictional scenario. It does not represent an audit, certification, compliance opinion or assessment of an actual financial institution.
