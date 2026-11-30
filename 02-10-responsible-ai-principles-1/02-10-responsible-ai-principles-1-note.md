# Lesson 2.10 · Responsible AI principles, part 1: fairness, safety and reliability, privacy and security

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** A principle only counts once you can test it: turn it into a question you can put to a real system and
answer with evidence. This course groups the frameworks' many words into six principles. This lesson covers the first
three; lesson 2.11 covers transparency and explainability, accountability and human-centricity.

## The definitions

| Principle | Definition | Neighbor it is confused with |
|---|---|---|
| **Fairness** | An AI system's outcomes must not unjustly favor or disadvantage individuals or groups. "Unjustly" is the working word: a gap between groups needs a good reason behind it | Accuracy (a reliability question); "no protected inputs" (a design choice, not an outcome) |
| **Safety** | An AI system must not endanger human life, health, property or the environment, under expected conditions or foreseeable misuse | Security |
| **Reliability** | The system keeps performing as intended, without failure, over time and under the conditions it is meant for | Safety (a reliable system can reliably do something dangerous) |
| **Robustness** | The system keeps performing acceptably when inputs or conditions differ from those it was trained on, including deliberate attempts to make it fail. The stress version of reliability | Security (an attack can engage both) |
| **Privacy** | Personal data is used lawfully, only for its stated purpose and only as much as that purpose needs, with nothing inferred about people that they would not expect | Security (encryption does not settle privacy) |
| **Security** | The system, its model and its data are protected from unauthorized access, use, change or disruption, keeping their confidentiality, integrity and availability, including against AI-specific attacks | Privacy; safety |

**The neighbors rule.** Safety protects people from the system. Security protects the system and its data from
people. Privacy asks whether the personal data belongs in the system at all, however well it is guarded. Fairness is
judged on outcomes for people and groups.

## Each principle as a test on Larkfield's credit model (fictional company, version 4)

| Principle | The question it asks | The test | Result |
|---|---|---|---|
| Fairness | Does any group lose out without good reason? | Approval-rate ratio between groups; below 0.80 triggers an investigation (Larkfield's own policy) | Applicants aged 60 and over: 0.76 in Month 6, with no age input, because pension income was treated as unstable; 0.88 after the fix, before release |
| Safety and reliability | Does it work as intended, and harm no one? | Calibration: predicted default against observed default, within 20 percent in every segment | Every segment within tolerance at release |
| Privacy | Is personal data used only as its purpose needs? | Minimization of the 12 months of open-banking transactions | Merchant categories that can reveal health, religion, politics or union activity blocked at ingestion, before training |
| Security | Can anyone steal, change or break it? | Extraction attack: many applications spread across every range, to see whether a working copy of the model can be rebuilt from its decisions | Run before release, in Month 6 |

Why block the categories at ingestion: a model cannot learn from data it never sees, and deleting data after training
does not take back what the model already learned.

## How the frameworks name and group them

| This course | OECD AI Principles (2019, amended 2024) | NIST AI RMF 1.0 (trustworthy characteristics) | EU: the AI Act and its expert group |
|---|---|---|---|
| Fairness | 1.2 Respect for the rule of law, human rights and democratic values, including fairness and privacy | Fair, with harmful bias managed | Diversity, non-discrimination and fairness |
| Safety and reliability | 1.4 Robustness, security and safety | Valid and reliable (the base of the others); Safe | Technical robustness and safety; for high-risk systems, a duty of accuracy and robustness (Art. 15) |
| Privacy and security | Privacy sits in 1.2; security sits in 1.4 with robustness and safety | Privacy-enhanced; Secure and resilient | Privacy and data governance; for high-risk systems, a duty of cybersecurity (Art. 15) |

- **OECD:** the principles are meant to be read together, as a whole. An OECD question may group security with
  safety and privacy with fairness, differently from this course.
- **NIST** (as of November 2026: version 1.0 is current and NIST says it is being revised): seven characteristics,
  with valid and reliable as the base; trade-offs between them are expected, and a system whose harmful bias is
  mitigated is not automatically fair.
- **EU:** the AI Act's recitals point back to seven non-binding ethical principles set out in 2019 by an independent
  expert group appointed by the Commission; the Act then sets binding duties for high-risk systems, among them
  accuracy, robustness and cybersecurity (Art. 15, which names attacks such as data poisoning, adversarial examples and
  confidentiality attacks) and training data examined for possible bias (Art. 10).

## Key terms

- **Fairness:** the principle that an AI system's outcomes must not unjustly favor or disadvantage individuals or
  groups.
- **Safety:** the principle that an AI system must not endanger human life, health, property or the environment
  under expected conditions or foreseeable misuse.
- **Reliability:** a system's ability to keep performing as intended, without failure, over time and under the
  conditions it is meant for.
- **Robustness:** a system's ability to keep performing acceptably when inputs or conditions differ from those it was
  trained on, including deliberate attempts to make it fail.
- **Privacy (principle):** personal data used lawfully, only for its stated purpose and only as much as needed, with
  no inferences people would not expect.
- **Security (principle):** the system, its model and its data protected from unauthorized access, use, change or
  disruption.
- **Calibration:** how closely the probabilities a model predicts match the outcomes actually observed.
- **Model extraction:** an attack that rebuilds a working copy of a model from its answers to many inputs.

## The trap

The options in a principles question are neighbors, and each wrong one is the right definition of another principle.
Two misconceptions recur: that leaving protected characteristics out of the inputs makes a model fair (other features
can carry them back in, as pension income carried age), and that strong security (encryption, access logs) settles a
privacy question. Test each option against its definition, then let the qualifier pick the one that matches the
principle the stem names.

## The question from the lesson

**Question 1.** In Month 6, Larkfield's credit model version 4 is being tested before release. The head of data
science says it is fair: sex, age and nationality are not inputs, and it is more accurate than the version in use. The
head of model validation still wants a fairness test. Which test BEST applies the fairness principle?

- A. Confirm again that no protected characteristic, or a copy of one, is a model input.
- B. Compare how often each group is approved, such as older against younger applicants.
- C. Check that predicted and observed default agree across the whole loan portfolio.
- D. Show that the new version is more accurate than the old one on held-out data.

**Answer: B.** Correct. The fairness principle asks whether outcomes unjustly favor or disadvantage individuals or
groups, so the test measures outcomes by group, here approval rates compared between groups, and any gap is then
investigated for a good reason.
- **A:** Leaving protected characteristics out is a design choice, and it does not show fair outcomes: other
  features, such as how pension income is treated, can carry age into the decisions. Fairness is judged on what
  happens to people and groups, so the inputs alone cannot settle it.
- **C:** This is a real test, of reliability: whether predicted default matches what happens. Run over the whole
  portfolio, it can look perfect while one group is treated worse, so it answers a different principle.
- **D:** Higher accuracy is evidence of validity, and it says nothing about how the remaining errors and refusals fall
  between groups. Accuracy can rise while one group is still disadvantaged, which is why accuracy does not stand in
  for a fairness test.

## Pause and answer

**Question 2.** A regional hospital plans to train a model that predicts which patients will miss appointments, using
patients' full medical records. The security team confirms the records will be encrypted, access will be logged, and
the data will stay on the hospital's own servers. The privacy officer still objects. Which concern BEST reflects the
privacy principle?

- A. An attacker could still get past the encryption and copy the stored patient records.
- B. The model may predict less accurately for patients who rarely visit the hospital.
- C. The full records hold clinical details the prediction has not been shown to need.
- D. Staff may trust the predictions and stop checking with the patients themselves.

**Answer: C.** Correct. Privacy asks whether personal data is used only for a stated purpose and only as much as that
purpose needs. Training on full records, with diagnoses and treatment the prediction has not been shown to need, fails
minimization however well the data is guarded.
- **A:** Break-ins are a security concern: protecting the system and its data from unauthorized access. The hospital
  has already addressed it, and even a perfect defense would leave the privacy question open, because privacy asks
  whether the data should be used at all.
- **B:** Weaker predictions for one group of patients raise reliability and possibly fairness. They do not touch
  whether the hospital should use this personal data for this purpose.
- **D:** Over-reliance on a system's output is automation bias, a question of human oversight. It matters once the
  model is in use, and it says nothing about which personal data the model should be trained on.

**Extra question (this note only).** Which statement BEST defines the safety principle as it applies to an AI system?

- A. It must not endanger human life, health, property or the environment, even under foreseeable misuse.
- B. It and its data must be protected against unauthorized access, use, change or disruption.
- C. It must keep performing as intended, without failure, under the conditions it is meant for.
- D. Its outcomes must not unjustly favor or disadvantage any individual or group of people.

**Answer: A.** Correct. Safety is about harm the system can cause in the world: it must not lead to a state in which
human life, health, property or the environment is endangered, and foreseeable misuse is part of the test.
- **B:** This defines security, which protects the system and its data from people who would attack or misuse them.
  Safety runs the other way: it protects people and the world from the system.
- **C:** This defines reliability: performing as required, without failure, over time and under the expected
  conditions. Even a reliable system can still be unsafe if what it reliably does endangers people.
- **D:** This defines fairness, which looks at whether outcomes unjustly favor or disadvantage people or groups, not at
  whether the system endangers life, health, property or the environment.

## Primary sources

- OECD, Recommendation of the Council on Artificial Intelligence, OECD/LEGAL/0449 (adopted 2019, amended 2023 and
  2024), principles 1.2 and 1.4, https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Section 3 (characteristics of trustworthy AI),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf ; status page,
  https://www.nist.gov/itl/ai-risk-management-framework
- EU AI Act, Regulation (EU) 2024/1689, recital 27, Art. 10 and Art. 15, on the Commission's AI Act Service Desk,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-27 ,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-10 ,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-15

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
