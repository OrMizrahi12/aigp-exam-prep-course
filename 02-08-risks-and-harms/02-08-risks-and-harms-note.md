# Lesson 2.8 · Risks and harms: to people, groups, organizations and society

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** A **risk** is the combination of how likely an adverse event is and how severe its consequences would
be; a **harm** is the damage once it happens. Exam scenarios pile up damage and then ask about one piece of it. Sort
each harm two ways: **who bears it** (an individual, a group, the organization, or society) and **which kind of risk
produced it** (misalignment, ethics and bias, or complexity and scale).

## The harms grid

| Who bears it | What gets damaged | Misalignment | Ethics and bias | Complexity and scale |
|---|---|---|---|---|
| **Individuals** | One person's rights, liberty, safety, money or chances | | Someone arrested after a face-recognition system matched the wrong face | A self-driving test car tracked a pedestrian without recognizing her; braking was left to a distracted safety driver |
| **Groups** | People who share a trait carry more of the harm; it shows only as a pattern | A health tool predicted spending as a stand-in for need, so equally sick Black patients were flagged for extra care less often | | |
| **Organizations** | Fines, lawsuits, lost customers, reputation, operations | A company's chatbot invented a refund rule, and a tribunal held the company to it | | |
| **Society** | Something everyone shares: trust in institutions, elections, access to essential services, the environment | | A deepfake of a candidate's voice phoned voters to tell them to skip a primary · A tax authority's fraud model counted a second nationality against parents | |

- **Real incident types, described as types.** Each sits where it hit hardest; most incidents reach more than one
  level. The tax authority's fraud model touched all four: thousands of parents wrongly flagged (individuals), dual
  nationals flagged more (a group), a fine from the privacy regulator (the organization), and lost public trust as the
  government resigned over the scandal (society).
- **The society test.** Society means harm to something nobody owns alone. A large number of people harmed does not
  by itself make a harm societal: many individual harms are still individual harms.
- **The NIST framework's picture of harm** (AI RMF 1.0, Figure 1) has the same levels: harm to people (individual,
  group or community, societal), harm to an organization, and a fifth box, harm to an **ecosystem** (interconnected
  systems such as the financial system and supply chains, natural resources and the environment). In this course's
  grid the ecosystem sits with society.

## The three kinds of risk

| Kind of risk | What it means | How to spot it in a scenario |
|---|---|---|
| **Misalignment** with objectives | The system pursues something other than what its owners, or the people it serves, actually want | A stand-in target (spending for need, minutes watched for learning); outputs that contradict the owner's own policy |
| **Ethics and bias** | Outcomes that are unfair, discriminatory or deceptive | A group treated worse; a protected trait or a proxy for one; deception or manipulation (lesson 2.9 covers bias in depth) |
| **Complexity and scale** | Many interacting parts whose failures nobody fully predicts; one flaw repeated across thousands of decisions at machine speed | A change in a linked part (a data supplier, a sensor) spreading into many outcomes; the same error everywhere at once (lesson 2.7's characteristics, seen as risks) |

## Larkfield Financial (fictional) on the grid

| Level | Larkfield's harm | Kind of risk |
|---|---|---|
| Individuals | Month 9: Johanna Brehm (Germany) is declined while a data supplier's change makes salaries look irregular, and gets only a generic reason | Complexity and scale |
| Groups | Month 6: testing of credit model version 4 finds applicants aged 60 and over approved at about three quarters the rate of others (fixed before release). Month 14: the hiring screener leaves women applying for technology roles well behind men | Ethics and bias |
| Organizations | Month 12: the lead data protection authority writes about the automatic declines. As of November 2026, a GDPR breach of people's rights can be fined up to EUR 20 million or 4% of worldwide annual turnover, whichever is higher: about EUR 24 million for Larkfield (turnover EUR 610 million) | Complexity and scale |
| Society | The credit model scores 950,000 applications a year and its model card names thin credit files as a weak spot; if lenders share that blind spot, people with thin files are shut out of credit everywhere | Complexity and scale |

**Which level to watch first?** Groups: a group harm hides inside a healthy average. Version 4 scored well overall
and would still have turned older applicants away.

## Key terms

- **Risk:** the combination of how likely an adverse event is and how severe its consequences would be.
- **Harm:** the damage that an AI system's development or use causes to a person, a group, an organization, society
  or the environment.
- **Group harm:** harm that falls more heavily on people who share a trait, visible as a pattern across many
  decisions rather than in any single one.
- **Societal harm:** harm to something everyone shares, such as trust in public institutions, democratic
  participation, access to essential services or the environment.
- **Misalignment:** a gap between what an AI system actually pursues or does and what its owners, or the people it
  serves, intend; often caused by a stand-in target.
- **Complexity and scale risk:** risk from many interacting parts whose failures are hard to predict or trace, and
  from one flaw repeated across many decisions at machine speed.

## The trap

**Size.** A scenario with a large number of victims tempts you to call the harm societal. Scale tells you how far a
harm spread, so it belongs to a column, never to a level. Sort each harm by what was damaged: a person, a pattern
across a group, the organization (a public body is an organization too), or something everyone shares.

## The question from the lesson

**Question 1.** A city's housing agency uses a model to check applications for social housing. An audit finds the model wrongly marked 4,000 applications as incomplete over two years, so those families waited months longer. Applicants with disabilities were three times as likely to be marked. The agency now faces legal claims, and a survey finds that residents across the city trust public services less and avoid applying for support they qualify for. Which harm is BEST classified as a harm to society?

- A. 4,000 families waited months longer for housing they qualified for
- B. Applicants with disabilities were three times as likely to be marked
- C. The agency faces legal claims and damage to its public reputation
- D. Residents across the city trust public services less and apply less

**Answer: D.** Correct. Lower trust in public services and people avoiding support they are entitled to damage something everyone shares: confidence in institutions and access to essential services. It reaches residents the model never scored, which marks a harm to society.
- **A:** Each family's delay is a harm to an individual. Large numbers spread the harm wider, but it stays with the people the model scored, so size alone does not make it a harm to society.
- **B:** This is a group harm: people who share a trait, here a disability, carry a larger share of the errors. It shows as a pattern across applicants, yet it falls on that group rather than on something everyone shares.
- **C:** Legal claims and a damaged reputation are harms to the organization, here the agency itself. Even a public body is an organization when it bears the cost of its own system.

## Pause and answer

**Question 2.** An online learning platform trains a model to recommend lessons to its students. The team sets minutes watched as the model's target, because it assumes that time on the platform means learning. A month after launch, the model favors long, easy videos, and course completion rates fall across the platform. Which type of AI risk does this BEST illustrate?

- A. Misalignment between the model's target and the platform's goal
- B. Bias that leaves one group of students worse off than the others
- C. Opacity that hides why the model recommends each single video
- D. Scale that repeats one faulty choice across every student at once

**Answer: A.** Correct. The model optimizes the target it was given, minutes watched, which the team chose as a stand-in for learning. Its behavior then drifts away from the platform's real objective: misalignment with objectives.
- **B:** Bias is a systematic skew for or against certain people or groups. Nothing in the scenario shows one group of students treated worse; completions fall across the whole platform.
- **C:** Opacity is the difficulty of explaining how a system reaches an output. Here the team can see what the model favors and why, since it maximizes minutes watched, so opacity is not the problem shown.
- **D:** Scale explains how far the effect reached, since every student gets the same kind of recommendations. It does not explain why the recommendations are wrong; the cause is the target the team chose.

**Extra question (this note only).** In Month 9, the open-banking aggregator that supplies transaction data to Larkfield's credit model changes how it categorizes transactions. For 11 days, the salaries of 1,900 German applicants are treated as irregular income, and about 410 of them are declined automatically. Nobody at Larkfield changed the model itself. Which type of AI risk does this incident illustrate MOST clearly?

- A. Misalignment, because the model was trained to predict something other than repayment
- B. Ethics and bias, because German applicants were singled out by the model's design
- C. Complexity and scale, because an outside change spread into many automatic decisions
- D. Security, because an outside party deliberately tampered with Larkfield's data feed

**Answer: C.** Correct. The credit model depends on a third party's data. One change outside Larkfield's control altered the inputs, and automatic decisions repeated the error for 11 days across many applicants: complexity and scale risk.
- **A:** Misalignment means a system pursues a target other than its owner's goal. The credit model still predicted default as intended; the problem entered through its input data, not through its objective.
- **B:** Bias is a systematic skew built into data, design or use. The errors hit German applicants because the aggregator's change affected that market's data, not because the model was designed to single them out.
- **D:** Security incidents involve an attack or unauthorized access. The aggregator made an ordinary change to its own categories; nothing in the scenario suggests anyone tampered with the feed.

## Primary sources

- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Section 1.1, Figure 1, Section 1.2.1 and
  Appendix B, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- GDPR, Regulation (EU) 2016/679, Art. 83(5), https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Obermeyer, Powers, Vogeli and Mullainathan, "Dissecting racial bias in an algorithm used to manage the health of
  populations", Science 366(6464):447–453 (2019), https://doi.org/10.1126/science.aax2342
- NIST IR 8280, Face Recognition Vendor Test Part 3: Demographic Effects (December 2019),
  https://nvlpubs.nist.gov/nistpubs/ir/2019/NIST.IR.8280.pdf
- US National Transportation Safety Board, report HAR-19/03 (collision of an automated test vehicle with a
  pedestrian, Tempe, Arizona, 2018), https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf
- US Federal Communications Commission, forfeiture action on robocalls that imitated a candidate's voice before a 2024 primary,
  https://www.fcc.gov/document/fcc-issues-6m-fine-election-interference-deepfake-robocalls

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
