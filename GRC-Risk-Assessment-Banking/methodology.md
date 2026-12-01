# Risk Assessment Methodology

## Assessment basis

This exercise follows the simple risk-assessment approach described in the Google Cybersecurity Professional Certificate activity. It uses the supplied fictional bank scenario, the five listed risks and the completed course exemplar.

The assessment considers the operating environment, the described vulnerability and the potential consequences to the bank.

## Scoring model

**Likelihood × Severity = Priority**

Likelihood and severity are each scored from 1 to 3.

### Likelihood scale

| Score | Rating | Meaning |
|---:|---|---|
| 1 | Low / Rare | The event has a low chance of occurring. |
| 2 | Moderate | The event has a moderate chance of occurring. |
| 3 | High / Certain | The event has a high chance of occurring. |

### Severity scale

| Score | Rating | Meaning |
|---:|---|---|
| 1 | Low | Limited business impact. |
| 2 | Moderate | Meaningful but more contained business impact. |
| 3 | High / Catastrophic | Significant impact to finances, customers, operations, compliance or reputation. |

### Priority matrix

| Likelihood \ Severity | 1 — Low | 2 — Moderate | 3 — High |
|---|---:|---:|---:|
| 3 — High / Certain | 3 | 6 | 9 |
| 2 — Moderate / Likely | 2 | 4 | 6 |
| 1 — Low / Rare | 1 | 2 | 3 |

The priority score ranges from 1 to 9. A higher score indicates that the risk should generally receive greater attention in this simplified model.

## Important interpretation points

- Likelihood is an estimate of the chance of the event occurring; it is not a mathematically established probability.
- Severity reflects the potential consequences if the event occurs.
- Priority is the product of the two scores and is used to compare risks in this exercise.
- Two risks can have the same priority score but different likelihood and severity profiles. The underlying scores should therefore remain visible.
- A low likelihood score does not mean that a risk can be ignored, especially where the potential impact is high.
- A score should be revisited when new evidence, incidents, controls or changes in the operating environment become available.

## Limitations and real-world application

The exercise does not provide verified incident frequency, control-testing results, asset criticality ratings, quantified financial impacts or a formal risk appetite statement. Consequently, the scores are illustrative and follow the course exemplar.

A real GRC assessment would normally document the risk owner, affected assets, threat source, vulnerability, existing controls, evidence, inherent risk, treatment plan, residual risk, review date and approval status. The analyst would validate assumptions with system owners, business stakeholders and authorised risk decision-makers.

This simple 3 × 3 matrix is a learning tool. It should not be represented as a complete implementation of the NIST Cybersecurity Framework or as a substitute for an organisation's approved risk methodology.
