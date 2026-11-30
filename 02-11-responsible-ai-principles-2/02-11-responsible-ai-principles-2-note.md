# Lesson 2.11 · Responsible AI principles, part 2: transparency and explainability, accountability, human-centricity

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The course groups the frameworks' many words into six responsible AI principles: fairness, safety and
reliability, privacy and security (lesson 2.10), and transparency and explainability, accountability and
human-centricity (this lesson). They form one wheel, and they do not always pull the same way. When two collide, no
principle wins by rank: you assess, involve, document, then act.

## The wheel

| # | Principle | The question it asks | At Larkfield (fictional company) |
|---|---|---|---|
| 1 | Fairness | Does any group lose out without good reason? | Approval-rate ratio by group (lesson 2.10) |
| 2 | Safety and reliability | Does it work as intended, and harm no one? | Calibration in every segment (lesson 2.10) |
| 3 | Privacy and security | Is personal data used only as its purpose needs, and is the system protected? | Merchant categories blocked; extraction test (lesson 2.10) |
| 4 | Transparency and explainability | Are people told AI is in use, and can they get a reason for their outcome? | The assistant says it is an AI; decline letters name the main factors |
| 5 | Accountability | Who answers for the outcomes, and can they correct them? | The model card names an owner and a validator; validation can refuse a release; every automatic decline carries the right to ask for a human review |
| 6 | Human-centricity | Who is the system for, and does it respect people's rights, dignity and autonomy? | Applicants in the middle band go to an underwriter, a person |

## Three words the exam blurs

| Word | What it gives people | Larkfield's credit model and assistant |
|---|---|---|
| **Transparency** | Knowing, in a meaningful way, that an AI system is in use, how it is used, what it does and where its limits are | The customer assistant says it is an AI before its first answer |
| **Explainability** | An understandable reason for one specific output or decision | A decline letter naming the main factors behind this applicant's score, taken from a method that ranks how much each input pushed it |
| **Interpretability** | An understanding of how the model works inside: how its inputs turn into outputs | Version 1 was a points scorecard anyone could add up; version 4 is hundreds of small decision trees nobody can follow by eye |

A model that is hard to interpret can still have each decision explained, one applicant at a time. Telling people
that AI is in use explains nothing about their own outcome: it is transparency.

**Watch the wording.** The frameworks pair these words differently. The OECD AI Principles keep **transparency and
explainability** together as one principle (1.3), which asks for plain information on the factors and logic behind an
output so that people affected can understand it and, if harmed, challenge it. NIST's AI Risk Management Framework has
two separate characteristics, **accountable and transparent** and **explainable and interpretable**. NIST also words
the last pair its own way: explainability as a representation of the mechanisms behind a system's operation (the
"how"), interpretability as the meaning of an output in the context of its purpose (the "why"). This course follows the
OECD principle and the EU AI Act's right to explanation, where an explanation gives a person the main reasons for their
own outcome. If a question quotes NIST's own words, match the option to NIST's wording.

## Accountability and human-centricity

- **Accountability** has two halves: identified people or organizations answer for the outcomes, and they have the
  means to oversee and correct the system. A name on a chart with no power to stop the model answers for nothing.
  NIST notes that accountability presupposes transparency.
- **Human-centricity** asks who the system is for: AI serves human well-being and respects human rights, dignity and
  autonomy. The EU AI Act names "human-centric and trustworthy" AI as its purpose (Art. 1(1)), and the 2019 ethics
  guidelines it points back to (recital 27) list human agency and oversight first; the OECD's first principle is
  inclusive growth, sustainable development and well-being.

## When two principles collide

NIST's framework expects trade-offs between its characteristics and says they should be resolved in a way that is
transparent and justifiable. Larkfield met one while designing credit model version 4:

| Step | What happened |
|---|---|
| The pull | Fairness testing needs each applicant's age (it compares older and younger applicants). The data protection officer pointed out that the loan itself needs one fact, whether the person is 18 or over, so strict minimization would keep a yes or no and drop the date of birth. Data science and model validation pushed back: without age, the test in lesson 2.10 could never have found the ratio of 0.76 for applicants aged 60 and over |
| Assess | What does the test need? Age, kept for two named purposes (the age check and fairness testing), stored apart, never a model input |
| Involve | The data protection officer, model validation and data science, at the AI Governance Committee |
| Document | The trade-off and its reasons, in the impact assessment |
| Act | Only then is the data used |

Naming fairness testing as a purpose turns the conflict into privacy's own rule: personal data used for a stated
purpose, and no more than that purpose needs. EU law takes the same route for the most sensitive data: as of November
2026, the EU AI Act (Art. 4a, inserted in 2026) allows special categories of personal data to be used to detect and
correct bias only where strictly necessary, with strict safeguards (no effective alternative such as synthetic or
anonymized data, pseudonymization, limited access, no transfer to others), and deletion once the bias is corrected or
the retention period ends.

## Key terms

- **Transparency:** the principle that people are told, in a meaningful way, that an AI system is in use and how it is
  used, what it does and what its limits are.
- **Explainability:** the ability to give a person an understandable reason for a specific output or decision of a
  system.
- **Interpretability:** the degree to which a person can understand how a model works internally, that is, how its
  inputs relate to its outputs.
- **Accountability:** the principle that identified people or organizations answer for an AI system's outcomes and
  have the means to oversee and correct it.
- **Human-centricity:** the principle that AI serves human well-being and respects human rights, dignity and autonomy.

## The trap

The options are neighbors, and each wrong one is the right answer to a different principle. The most tempting mistake
is to treat "describe how the model works" as the fullest explanation: that is interpretability, and it tells a
person nothing about their own outcome. In a conflict between principles, the wrong options pick a winner by rule
(privacy every time, or fairness every time) or fall back on a clean list of inputs; the keyed answer assesses what is
needed, involves the right people and documents the decision before acting.

## The question from the lesson

**Question 1.** Larkfield's credit model has declined a loan applicant automatically, and she writes in to ask why. The
customer team's draft reply says an automated credit model made the decision and that she can ask for a human review.
Which addition BEST meets the explainability principle?

- A. A statement that an AI system, not a person, decided on her application.
- B. The main factors in her application that pushed her score toward a decline.
- C. A description of how the model's decision trees combine inputs into a score.
- D. The names of the managers who answer for the credit model's decisions.

**Answer: B.** Correct. Explainability is the ability to give a person an understandable reason for a specific output.
The main factors that pushed this applicant's score toward a decline are that reason, the kind of explanation the OECD
principle and the EU AI Act's right to explanation describe.
- **A:** The reply already tells her that an automated model decided, and saying so again serves transparency: people
  learn that AI is in use. It still gives her no reason for this decision, which is what explainability asks for.
- **C:** How the model's trees combine inputs is a question of interpretability: understanding how the model works
  inside. It tempts because it sounds the most complete, yet it tells her nothing about why her own application was
  declined.
- **D:** Naming who answers for the model serves accountability. That matters, and the offer of a human review already
  gives her a route to a person, but it does not explain her decision.

## Pause and answer

**Question 2.** A university uses a model to flag students who may drop out, so that advisers can contact them early.
Its equity team wants to test whether the flags fall more often on some ethnic groups. The university does not collect
students' ethnicity for this purpose, and its privacy office objects to collecting it. What should the university's AI
governance team do FIRST?

- A. Drop the test, since privacy law shields ethnic data more than any fairness goal.
- B. Gather each student's ethnicity now, as fairness testing outranks data minimization.
- C. Confirm that ethnicity is not a model input, so the flags must treat groups alike.
- D. Assess with both teams what the test needs and how to limit it, then document.

**Answer: D.** Correct. When two principles pull against each other, the governance response is to assess what is
truly needed and the least intrusive way to get it, involve both functions, and document the decision and its reasons
before acting. FIRST points to this step.
- **A:** This treats privacy as automatically outranking fairness. No framework ranks the principles, and dropping the
  test leaves the university unable to see whether its flags disadvantage a group, so the conflict is avoided instead
  of resolved.
- **B:** This treats fairness as automatically outranking privacy and acts before anyone has assessed what the test
  needs. Collecting sensitive data from every student may be more than the purpose requires, and the privacy office
  has not been involved.
- **C:** Leaving ethnicity out of the inputs does not show fair outcomes, because other features can stand in for it.
  Fairness is judged on outcomes by group, which is exactly what the equity team wants to measure.

**Question 3** (in this note only). A lender's model card names an owner and a validator for its credit model. The
owner has the authority to pause the model, and every decision is logged so that errors can be traced and corrected.
Which principle do these measures MOST directly serve?

- A. Accountability, because named people answer for the outcomes and have the means to correct them
- B. Transparency, because the model card makes information about the model available to others
- C. Human-centricity, because people instead of the model keep the final say over each decision
- D. Explainability, because the logs let the lender give each applicant a reason for a decision

**Answer: A.** Correct. Accountability means identified people or organizations answer for a system's outcomes and
have the means to oversee and correct it. Named owners, the power to pause, and traceable logs are those means.
- **B:** Model cards are transparency tools, and accountability relies on that information. The measures in the stem
  go further: they name who answers and give them the power to pause and correct, which is accountability.
- **C:** The stem never says that people make each decision; the model still decides. Human-centricity asks whether
  the system serves people's well-being, rights, dignity and autonomy, which these measures do not address directly.
- **D:** Logs help trace and correct errors, yet a log entry is not an understandable reason given to an applicant.
  Explainability would need the main factors behind each decision to be communicated to that person.

## Primary sources

- OECD, Recommendation of the Council on Artificial Intelligence, OECD/LEGAL/0449 (adopted 2019, amended 2023 and
  2024), principles 1.1, 1.3 and 1.5, https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449 ; principle
  1.3 on OECD.AI, https://oecd.ai/en/dashboards/ai-principles/P7
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Section 3 (trade-offs), 3.4 (accountable and
  transparent) and 3.5 (explainable and interpretable), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- EU AI Act, Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744, Art. 1, Art. 4a, Art. 86 and recital
  27, on the Commission's AI Act Service Desk, https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-1 ,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4a ,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-27 ; consolidated text on EUR-Lex,
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
