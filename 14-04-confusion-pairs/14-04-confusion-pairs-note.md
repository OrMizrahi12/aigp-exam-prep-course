# Lesson 14.4 · The pairs people confuse

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**The idea.** Exam options are often built from two terms that look alike, so a wrong option is often the right word
for another question. Name the pair before you read the options, then put the pair's one question to the stem.
Larkfield Financial is the course's fictional lender and insurer.

## The pair board

| # | The pair | Ask this | Taught in |
|---|---|---|---|
| 01 | Provider · deployer | Whose name is it under, and who uses it? | 3.5, 12.9 |
| 02 | Conformity assessment · FRIA · DPIA · AI impact assessment | Prove the product or weigh the use? Who owes it? | 6.8 (with 4.4, 8.6, 9.3) |
| 03 | Data drift · model drift | What moved: the inputs or the performance? | 11.2 |
| 04 | Transparency · explainability · interpretability | Told it's AI, given a reason, or shown how it works? | 2.11 |
| 05 | Audit · red team · penetration test | Meets criteria, made to misbehave, or broken into? | 11.3 |
| 06 | Anonymized · pseudonymized | Is there still a way back to the person? | 4.3 |

## Each pair: a Larkfield example on each side, and the trap

**01 · Provider and deployer.** Larkfield's customer assistant runs under Larkfield's name, so Larkfield is its
provider; Larkfield also uses it in its own business, so it is its deployer too. Aldermoor provides the
general-purpose model underneath. As provider, Larkfield must design the assistant so customers are told they are
dealing with an AI system (EU AI Act Art. 50(1)).
*Trap:* in-house use taken as "deployer only" (putting a system into service for your own use is still providing it,
Art. 3(11)); and a user, the person at the screen, mistaken for the deployer, which is the organization.

**02 · Four assessments.**

| Assessment | Who owes it | What it weighs | Set by |
|---|---|---|---|
| Conformity assessment | The provider, before the market | The product, against the Act's requirements | EU AI Act Art. 43 |
| Fundamental rights impact assessment (FRIA) | Certain deployers of high-risk systems, before first use | This use's effects on people's rights | EU AI Act Art. 27 |
| Data protection impact assessment (DPIA) | A controller, before high-risk processing | High risk to people from processing personal data | GDPR Art. 35 |
| AI impact assessment | Any organization, as good practice | A system's effects on people | Practice; ISO/IEC 42005 (guidance) |

At Larkfield, in Month 7, the credit model needed both of the Act's assessments, because Larkfield holds both seats:
as provider it assessed conformity by internal control, and as deployer it made the rights assessment and sent its
results to the financial supervisor.
*Trap:* one assessment standing in for another: a vendor's conformity assessment taken as the buyer's own, or a DPIA
taken as covering every right. Since the AI Omnibus, a FRIA may reuse (cross-refer to or include) the relevant DPIA
parts (Art. 27(4)); both are still owed.
*As of November 2026:* the high-risk rules for Annex III uses such as credit scoring apply from 2 December 2027 (Art.
113(c)). Larkfield's story is set after that date.

**03 · Data drift and model drift.** In Month 10, the mix of income types reaching the credit model passed its action
level as self-employed applicants grew (data drift); for them, defaults then ran at 6.2% against 3.9% predicted (model
drift). Concept drift is the third word: the same inputs come to mean a different outcome, so the inputs look as
before.
*Trap:* one taken as proof of the other. Inputs can move while performance holds.

**04 · Transparency, explainability, interpretability.** The assistant opens by telling people it is an AI system
(transparency). A declined applicant gets the main factors behind their score (explainability). Version four's
hundreds of small decision trees can't be followed by eye, so the model is hard to interpret, though each decision can
be explained (interpretability).
*Trap:* a "why" question answered with a notice that AI is used.
*Wording note:* this course uses these words as most exam material does. NIST AI 100-1 (section 3.5) splits the
second pair the other way: explainability as the mechanisms behind a system's operation ("how"), interpretability as
the meaning of an output in context ("why"). Read a stem's own wording; the course keys no question on the difference.

**05 · Audit, red team, penetration test.** Larkfield's Month 17 internal audit examined its AI governance program
against its criteria and found stale risk entries. Larkfield red-teamed the assistant before its tools went live in
Month 11 and again after the prompt-injection attempt in Month 12. Penetration tests sit with the security team. A
vulnerability scan is narrower still: an automated check for known weaknesses.
*Trap:* a red-team report offered as assurance. It shows what broke; it measures nothing against criteria.

**06 · Pseudonymized and anonymized.** Version four trains on coded records: names and account numbers became codes,
and data science never receives the key. The records are still personal data, because Larkfield holds the key.
Anonymizing them was never an option, since each loan must stay linked to its repayment.
*Trap:* judging by one team. The question is whether the organization (or anyone with means reasonably likely to be
used) can get back to the person.
*As of November 2026:* the GDPR's definition of personal data is unchanged, and pseudonymized data stay personal data
for anyone who holds or can reach the key (GDPR Art. 4(5), recital 26). The EU Court of Justice's *EDPS v SRB*
judgment (C-413/23 P, 4 September 2025) looked at coded data from the side of a recipient who cannot reach the key.
A proposal to reword the definition of personal data (the Digital Omnibus, procedure 2025/0360(COD)) is pending.

## Three more that trip people

| Pair | One side | The other side | Taught in |
|---|---|---|---|
| Data leakage | In training: information unavailable at prediction time gets into training, so test results look too good | In operation: personal or confidential data reach someone not meant to see them | 10.5, 13.3 |
| Model extraction · evasion | Extraction: many wide queries, whose outputs are used to build a working copy of the model | Evasion: one input altered just enough to cross the line, such as gaming stated income | 10.4 |
| Data provenance · data lineage | Provenance: where the data came from, from whom, and with what rights | Lineage: the path it took through the system, how it was transformed and where it was used | 10.2 |

## Quick drill

| Clue | The side |
|---|---|
| A clinic's records carry codes, and another team holds the key | Pseudonymized (still personal data for whoever can reach the key) |
| A firm sells, under its own brand, a model another firm built | Provider |
| A customer asks why their claim was refused | Explainability |
| Test scores look too good to be true | Data leakage in training |

## Key terms

- **Data drift**: a change in the distribution of the input data a system receives compared with the data it was
  trained on.
- **Model drift**: a decline in a model's performance over time, usually caused by data drift or concept drift.
- **Pseudonymization**: replacing direct identifiers with codes so that data cannot be linked to a person without
  additional information kept separately; pseudonymized data is still personal data.
- **Anonymization**: processing data so that the people it relates to can no longer be identified by any means
  reasonably likely to be used; truly anonymous data falls outside privacy law.

## Questions

**Question 1 (the opening question).** A delivery platform in Belgium uses its own model to predict how long each
order will take to arrive. Since the platform began serving three new suburbs, the stability index on the model's
inputs has passed its watch level. The platform's daily measure of prediction errors stays within tolerance in every
area, the new suburbs included. The head of analytics calls this model drift and wants the model retrained now. What
is the BEST reading of the situation?

- A. Model drift: the inputs shifted, so retrain the model on recent orders right away
- B. Data drift without model drift: inputs moved, so watch the new suburbs' errors
- C. Concept drift: the same inputs now point to different delivery times than learned
- D. Data leakage: training used information the model lacks when it predicts

**Key: B.**
- A: Model drift is a fall in performance, and the daily errors here stay within tolerance everywhere, the new suburbs
  included. A shift in the inputs is data drift. It can lead to model drift without proving it, so retraining now acts
  on a decline that has not happened.
- B (correct): The stability index measures the inputs, and it shows them moving away from the training data: data
  drift. Model drift is a fall in performance, and the errors have held in every area. So this is data drift without
  model drift so far, and the errors in the new suburbs are watched in case performance follows.
- C: Concept drift changes what the same inputs mean for the outcome, so the inputs look as before and an input check
  stays quiet. Here the stability index moved, which is the sign of data drift.
- D: Data leakage is a training and testing flaw that makes test results look too good. It does not explain inputs
  shifting in use, and these errors are within tolerance, not suspiciously low.

*The pattern:* ask what moved. An input index past its level while measured errors hold is data drift without model
drift so far.

**Question 2.** Once the EU AI Act's high-risk rules apply, a city council in Finland will use a vendor's AI system to
help decide which residents are eligible for housing benefits. The system scores applicants on their income, household
and health details. The vendor, as the system's provider, has completed its conformity assessment. Which TWO
assessments must the city itself carry out before first use? Select 2.

- A. A fundamental rights impact assessment of this use's effects on applicants
- B. A new conformity assessment of the system, carried out by the city as its deployer
- C. An ISO/IEC 42005 AI system impact assessment, to meet the Act's assessment duty
- D. A data protection impact assessment of the scoring of applicants' personal data
- E. An independent bias audit of the system's scores, published before first use

**Key: A and D.**
- A (correct): Deployers that are bodies governed by public law must assess the impact on fundamental rights before
  the first use of a listed high-risk system, and judging eligibility for public assistance benefits is listed in
  Annex III (point 5(a)). A city council is such a body.
- B: The conformity assessment is the provider's duty, carried out before the system is placed on the market or put
  into service, and the vendor has done it. A deployer does not repeat it.
- C: ISO/IEC 42005 gives voluntary guidance on assessing an AI system's impact. It can help structure the work, yet
  the EU AI Act does not require it.
- D (correct): The city is the controller of the applicants' personal data, and the GDPR requires a data protection
  impact assessment before processing likely to result in a high risk, such as scoring people by automated means to
  decide on something with legal effects, here using health data as well.
- E: An independent bias audit is required by some US local laws for hiring tools, such as New York City's. No EU
  rule requires one before this use, and it would not stand in for either impact assessment.

*The pattern:* ask who owes it and what it weighs. A public body deploying a listed high-risk system owes the FRIA;
the controller of high-risk processing owes the DPIA; the FRIA may reuse DPIA parts, and both are still owed.

**Question 3.** An online travel agency in Italy has used its own chat assistant, built on a vendor's language model,
for six months, and will soon let it handle refund requests. Before that change goes ahead, its product head wants to
learn whether determined customers can talk the assistant into promising refunds that the agency's policy forbids, or
into rude or misleading replies. Which activity BEST serves this goal?

- A. An internal audit of the assistant's launch file against the agency's own AI policy
- B. A penetration test in which testers try to break into the assistant's servers
- C. A red-team exercise in which testers set out to make the assistant misbehave
- D. An evaluation of the assistant's replies to a fixed set of typical refund questions

**Key: C.**
- A: An audit examines evidence against defined criteria, such as an AI policy. It suits a question about whether the
  assistant was launched as the rules require, and does not test whether customers can make it misbehave.
- B: A penetration test is an authorized, simulated attack that tries to break into the systems around the assistant.
  It answers whether someone can get in, not whether the assistant itself can be made to misbehave.
- C (correct): Red teaming is a structured exercise in which testers deliberately try to make a system fail,
  misbehave or cause harm, here by pushing it toward refunds the policy forbids and rude or misleading replies before
  customers find those weaknesses.
- D: An evaluation on a fixed set of typical questions measures how well the assistant answers ordinary customers,
  which is worth knowing. Determined customers do not ask typical questions, though, so it cannot show what they can
  push the assistant into; that needs testers who attack on purpose.

*The pattern:* ask which question each check answers: meets criteria (audit), made to misbehave (red team), broken
into (penetration test), ordinary performance (an evaluation on typical questions). The cue here is the word
determined.

## Sources (links to the originals; nothing is copied)

- EU AI Act, Regulation (EU) 2024/1689: Arts. 3(3), 3(4), 3(11), 27(1), 27(3), 27(4), 43(2), 50(1), 113(c) and Annex
  III points 5(a) and 5(b), consolidated text of 27 July 2026,
  <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727> (checked 28 Nov 2026).
- GDPR, Regulation (EU) 2016/679: Arts. 4(1), 4(5), 35 and recital 26, <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
  (checked 28 Nov 2026).
- Digital Omnibus on data, privacy and cybersecurity, procedure 2025/0360(COD), Legislative Observatory,
  <https://oeil.secure.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD)> (status checked 28 Nov
  2026: pending).
- Court of Justice, *EDPS v SRB*, case C-413/23 P, judgment of 4 September 2025, <https://curia.europa.eu/>.
- NIST AI 100-1, AI Risk Management Framework 1.0: section 3.5 and Appendix B (p. 38),
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf> (checked 28 Nov 2026).
- NIST AI 100-2 E2025, Adversarial Machine Learning: Glossary, "red teaming", and section 2.1,
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf> (checked 28 Nov 2026).
- ISO/IEC 42005:2025, catalogue page, <https://www.iso.org/standard/42005> (paid standard; title only).

*Indicator numbers are this course's. This lesson's questions: Domain III, indicator III.C.2 (question 1); Domain
II, indicator II.C.2 (question 2); Domain III, indicator III.C.3 (question 3).*
