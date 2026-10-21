---
name: lgpd-compliance
description: Use when designing or reviewing a system, feature or data model that handles personal data under Brazil's LGPD: classifies data, assigns legal bases, retention and data subject rights, and derives technical controls.
---

# LGPD Compliance

Applies the LGPD (Lei nº 13.709/2018) to a system, feature or domain model, from the engineering side: what data exists, why it is processed, on which legal basis, for how long, who can access it, and which technical controls follow.

This is **compliance by design**, not legal advice. Every output ends with the points that must be validated by the Data Protection Officer (Encarregado) or legal counsel.

## Conventions

- Legal terms as pt-br followed by en-us: Titular (Data Subject), Controlador (Controller), Operador (Processor), Encarregado (DPO), Tratamento (Processing), Base Legal (Legal Basis), Dado Pessoal Sensível (Sensitive Personal Data), Anonimização (Anonymization), Pseudonimização (Pseudonymization), RIPD (Data Protection Impact Assessment), ANPD (National Data Protection Authority).
- Cite LGPD articles when stating an obligation, so it can be verified.
- Do not invent legal bases or retention periods. Unknown items go to **Open questions**.
- ANPD regulations change. When a deadline or procedure depends on ANPD regulation, flag it for verification against the current text.

## Core principle

Compliance starts with **purpose**. Every piece of personal data must answer: for what, on which basis, for how long. Data that cannot answer is data that should not be collected (necessity principle, Art. 6, III).

## Process

### 1. Inventory the data
List every personal data element the system collects, derives or receives from other systems. Include the non-obvious: IP addresses, device IDs, logs, geolocation, free-text fields, file uploads, data inside events and queues, backups.

### 2. Classify each element
| Class | Definition | Article |
|---|---|---|
| Personal data | Identifies or can identify a natural person. | Art. 5, I |
| Sensitive personal data | Racial/ethnic origin, religious belief, political opinion, union or religious/philosophical/political organization membership, health or sex life, genetic or biometric data. | Art. 5, II |
| Children's and adolescents' data | Requires processing in their best interest; children's data under specific rules. | Art. 14 |
| Anonymized data | Cannot be re-identified by reasonable means. Out of scope while it stays anonymous. | Art. 5, III; Art. 12 |
| Pseudonymized data | Still personal data: re-identification is possible with the separate key. | Art. 13, §4 |

### 3. Map processing to purpose and legal basis
For each purpose (not each field), state the purpose in one sentence, the data used, and the legal basis.

- **Personal data** (Art. 7): consent; legal or regulatory obligation; public administration; research by a research body; performance of a contract; regular exercise of rights; protection of life; health protection by health professionals or services; legitimate interest; credit protection.
- **Sensitive data** (Art. 11): narrower list. Legitimate interest, contract performance and credit protection are **not** available. Health protection, legal/regulatory obligation, protection of life, regular exercise of rights and fraud prevention/data subject security are the usual candidates.
- **Consent** must be free, informed, unambiguous and for a specific purpose, and can be revoked (Art. 8). Prefer another basis when one genuinely applies; a system built on consent must support revocation.
- **Legitimate interest** requires a balancing test and only the strictly necessary data (Art. 10).

### 4. Define retention and end of processing
For each purpose: how long the data is kept, what triggers the end (Art. 15), and what happens after: deletion, anonymization, or retention under an Art. 16 exception (e.g., legal obligation). A legal retention period must be named, not assumed.

### 5. Support data subject rights (Art. 18)
For each right, state how the system serves it or why it does not apply:
confirmation of processing; access; correction; anonymization, blocking or deletion of unnecessary or excessive data; portability; deletion of data processed by consent; information about sharing; information about not consenting; revocation of consent. Also review of automated decisions (Art. 20) when the system makes them.

Engineering consequence: personal data must be findable per data subject across tables, files, events and backups. If it cannot be found, it cannot be returned or deleted.

### 6. Map sharing and transfers
List every recipient: processors (cloud, e-mail, analytics, AI providers), other controllers, public bodies. For transfers outside Brazil, identify the Art. 33 mechanism. Processors act on the controller's instructions (Art. 39).

### 7. Derive technical controls (Art. 46)
Choose proportionally to risk:
- **Minimization**: do not collect what has no purpose; avoid free-text fields that attract sensitive data.
- **Segregation**: sensitive data in its own tables or schema, with restricted access.
- **Encryption**: in transit always; at rest for sensitive data (column-level or application-level when database-level is not enough).
- **Pseudonymization**: for analytics, BI and replicas that do not need identity.
- **Access control**: least privilege, by role and by purpose; row-level security where one table serves several contexts.
- **Audit trail**: append-only record of who accessed or changed personal data, when and why. Required in practice to answer rights and incidents.
- **Logs and observability**: no personal data in logs, traces, metrics labels or error messages. Mask by default.
- **Deletion for real**: soft delete is not deletion. Define how deletion or anonymization reaches replicas, caches, search indexes, queues and backups.
- **Non-production environments**: no real personal data in development or test without anonymization.

### 8. Assess the need for an impact assessment
Recommend an RIPD (Art. 38) when processing involves sensitive data at scale, large-scale processing, systematic monitoring, new technologies, automated decisions with significant effect, or legitimate interest as the basis for high-risk processing.

### 9. Prepare for incidents
State how a security incident would be detected and scoped (which data subjects, which data). Communication to the ANPD and data subjects is required when the incident may cause relevant risk or damage (Art. 48); check the deadline in the current ANPD regulation.

## Output format

```
## Data inventory
| Data | Class | Source | Where stored | Purposes |

## Processing map
| Purpose | Data | Legal basis (article) | Retention / end trigger | Recipients |

## Data subject rights
| Right | How it is served | Gaps |

## Technical controls
- <control> — applies to <data/flow> — reason

## Impact assessment
<needed / not needed, and why>

## Open questions
- <legal basis, retention period, contracts, transfers to validate with the DPO/legal>
```

## Avoid

- Treating consent as the default basis for everything.
- Assuming pseudonymized data is outside the LGPD.
- Retaining data "just in case" with no purpose or period.
- Personal data in logs, URLs, analytics events or test fixtures.
- Soft delete presented as deletion.
- Presenting conclusions as legal advice.
