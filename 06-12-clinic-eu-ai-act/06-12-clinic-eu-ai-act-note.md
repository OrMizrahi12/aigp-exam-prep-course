# Lesson 6.12 · Clinic: an EU AI Act case-study set

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Nine exam-style questions written for this course, on Section 6: the EU AI Act (Domain II, competency
II.C). Four are single questions set at four different organizations, across the whole Act. The other five share one
story, Larkfield Financial's Months 4 to 11, which is the course's fictional company: a case-study set. Each question
is worked with the same four moves, and every option, right or wrong, is explained below. Legal facts are stated as
of November 2026, under the AI Act as amended by Regulation (EU) 2026/1744.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Idea and stage | Which part of the Act is being tested (scope, roles, prohibited practices, classification, the high-risk file, assessments, transparency, model duties, enforcement)? Where is the system, if the story places it? | Options that answer from a different part of the Act |
| 2 · Seat | Who is acting: provider, deployer, model provider or another actor? | The right duty on the wrong actor |
| 3 · Qualifier | Which capitalized word decides between good options: BEST, MOST, HIGHEST, EXCEPT, Select 3? | True statements that do not answer the question asked |
| 4 · Eliminate | Which misconception is each wrong option built on? | Each wrong option, one reason at a time |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (suspend, stop or roll back within your role,
as a deployer suspends a system that poses a risk), and then the order resumes with assessing.

## The patterns this clinic practises

| Pattern | Questions |
|---|---|
| A way out needs paperwork: a provider that takes a listed system off the list documents its assessment and registers | 1 |
| Read the area first: critical infrastructure needs no fundamental rights impact assessment, public deployer or not | 2 |
| Tier, then cap: find the duty broken, then the size of the company | 3 |
| Compute before license: above 10^25 FLOP the open-source break is gone | 4 |
| Name the loop: outcomes that exist only for approved applicants are a bias to examine | Case 1 |
| The right duty on the wrong actor: some deployer duties bind only public bodies or certain uses | Case 2 |
| Reuse what exists, keep what the Act adds: a financial institution's governance counts, minus three parts | Case 3 |
| Use decides the class: neither an internal tier nor the model underneath | Case 4 |
| Who built what: the AI Office takes a system whose provider also made the model | Case 5 |
| Turn a negative stem around: find the options that belong, and the one left over is the answer | 2 |

## Key terms

| Term | Meaning |
|---|---|
| Qualifier | The word in a stem that decides which defensible option is the answer |
| Negative stem | A stem that asks for the option that does not fit (NOT, EXCEPT, LEAST) |
| Select-N item | A question that states how many options to choose; credit only for exactly the right set |
| Case-study set | A group of questions sharing one longer scenario, each testing a different point |

## The four single questions

### Question 1 · Classification · medium

A software company in Denmark sells employers a tool that turns job applications in any format into the same
structured record: contact details, work history and qualifications. It does not score, rank or filter anyone, and
recruiters read every record before deciding. The company concludes that the tool only performs a narrow procedural
task, and it plans to launch the tool in 2028. Which statement BEST describes what the company must do before
placing the tool on the EU market?

- A. Meet every high-risk requirement, since recruitment tools are listed in Annex III
- B. Document its assessment and register itself and the tool in the EU database
- C. Take no step under the Act, since a tool that is not high-risk owes no duties
- D. Have a notified body confirm that the exception applies before any sale

**Answer: B.**

- **A.** Recruitment is a listed area, but Article 6(3) takes a listed system off the list when it performs a narrow
  procedural task and does not shape the outcome. Turning unstructured applications into structured records is the
  Act's own example of such a task (recital 53).
- **B. Correct.** A provider that relies on the Article 6(3) exception documents its assessment before the tool is
  placed on the market, registers itself and the tool in the EU database, and hands the assessment over on request
  (Art. 6(4), Art. 49(2)).
- **C.** Leaving the list does not end every duty. The provider still owes the documented assessment and the
  registration, so reading "not high-risk" as "nothing to do" is the trap.
- **D.** No third party approves the exception. The provider makes and documents the assessment itself, and national
  authorities can ask to see it later.

**Why.** A system in an Annex III area escapes the high-risk class only through Article 6(3): no significant risk of
harm, one of four conditions (a narrow procedural task, improving finished human work, flagging patterns without
replacing the human assessment, or preparatory work), and no profiling of people. Taking the exception is a
documented, registered decision. The Annex III rules apply from 2 December 2027, hence the 2028 launch. Had the tool scored or ranked applicants, the profiling rule would have closed the
exception. Lesson 6.5.

### Question 2 · Fundamental rights impact assessment · hard · negative stem

In 2028, four organizations in the EU are about to start using high-risk AI systems listed in Annex III of the EU AI
Act. Each must carry out a fundamental rights impact assessment before first use EXCEPT:

- A. A city's welfare office using a system that assesses eligibility for housing benefit
- B. A private online lender using a system that scores applicants' creditworthiness
- C. A public water utility using a system as a safety component of its supply network
- D. A private company that runs state-funded schools using a system to grade exams

**Answer: C.**

- **A.** A body governed by public law that deploys a listed system owes the assessment, and evaluating eligibility
  for public assistance benefits is a listed use (Annex III, point 5(a)), so this office makes one before first use.
- **B.** Credit scoring is one of the two uses whose deployers owe the assessment whoever they are (Annex III, points
  5(b) and 5(c)), so a private lender is caught.
- **C. Correct.** Article 27 leaves out every system in the critical-infrastructure area (Annex III, point 2), even
  when the deployer is a public body. The utility still owes its other deployer duties.
- **D.** A private body providing a public service, education among them, owes the assessment, and grading exams is a
  listed education use (Annex III, point 3(b)).

**Why.** The assessment binds three kinds of deployers of listed high-risk systems: bodies governed by public law,
private entities providing public services, and any deployer of credit scoring or of life and health insurance
pricing. One area is carved out for all of them: critical infrastructure. Turn the negative stem around by finding
the three that belong first; the word "public" on the water utility tempts, yet the area decides. The duty applies
with the Annex III rules, from 2 December 2027. Lesson 6.8.

### Question 3 · Penalties · hard

A start-up in Portugal with 40 staff and a worldwide annual turnover of EUR 6 million sells employers a tool that
infers call-center agents' frustration and boredom from their voices, so that managers can rank the agents for
performance pay. As of November 2026, what is the HIGHEST fine the start-up risks under the EU AI Act?

- A. EUR 180,000: 3% of its turnover, the middle tier's share
- B. EUR 420,000: 7% of its turnover, the top tier's share
- C. EUR 15 million: the fixed amount of the middle tier
- D. EUR 35 million: the fixed amount of the top tier

**Answer: B.**

- **A.** Inferring emotions at work is a prohibited practice, so the breach sits in the top tier. Three percent
  belongs to the middle tier, which covers emotion recognition only where it is lawful, outside work and education.
- **B. Correct.** Inferring workers' emotions is prohibited (Art. 5(1)(f)), so the top tier applies: EUR 35 million
  or 7% of turnover. For an SME, start-ups included, each fine is capped at the lower of the two, here EUR 420,000
  (Art. 99(3), (6)).
- **C.** The middle tier covers other duties, transparency among them, while this practice is banned outright. And
  for a start-up the fixed amount would give way to the lower percentage anyway.
- **D.** The tier is right, but EUR 35 million is the higher of its two caps, the one that applies to larger
  companies. An SME or start-up is capped at the lower one.

**Why.** A fines question takes two steps. First the tier: find the duty broken. An emotion-recognition tool aimed at
workers is a prohibited practice, because the setting is the workplace and no medical or safety reason applies.
Second the cap: for a company the higher of the fixed amount and the share of turnover applies; for an SME or
start-up, the lower. With 40 staff and EUR 6 million of turnover, the start-up is an SME. Lesson 6.11, with the ban
from lesson 6.4.

### Question 4 · General-purpose AI models · medium

An AI company in France finished training a general-purpose AI model last week, using about 3 × 10^25 FLOP of
training compute. It plans to release the model in the EU in four months under a free and open-source license, with
its weights, architecture and usage information public. Which statement BEST describes the obligations that will
apply to it under the EU AI Act?

- A. None until the Commission designates the model as one with systemic risk
- B. Only the copyright policy and the training summary, as for open-source models
- C. The systemic-risk duties, with the open-source break kept on documentation
- D. Every model duty in both tiers, since the open-source break ends at systemic risk

**Answer: D.**

- **A.** No designation is needed. Above 10^25 FLOP a model is presumed to have high-impact capabilities, and its
  provider must notify the Commission within two weeks of meeting that threshold (Art. 51(2), Art. 52(1)).
- **B.** That is the open-source break for a model without systemic risk. It stops at systemic risk, so the
  documentation duties and the systemic-risk duties apply here as well.
- **C.** The break does not survive in part. Article 53(2) withdraws it entirely for a model with systemic risk, the
  documentation duties included.
- **D. Correct.** Above 10^25 FLOP the model is presumed to have systemic risk, and the open-source break does not
  apply to such a model (Art. 53(2)). It owes every baseline duty plus evaluation, risk mitigation, incident reporting
  and cybersecurity (Art. 55).

**Why.** General-purpose model duties come in two tiers. An open-source release with public weights removes the two
documentation duties and, for a non-EU provider, the authorized representative, but only for a model without
systemic risk. Above the compute threshold, or once the Commission designates it, the model owes both tiers in full.
As of November 2026 the threshold is 10^25 FLOP, which the Commission can update. Lesson 6.10.

## The case-study set: Larkfield Financial, Months 4–11

Read the story once, then answer the five questions.

> Larkfield Financial (fictional) is a lender and insurer based in Dublin, with 1,380 staff and customers in the EU,
> the United States and South Korea. Its story is set after the EU AI Act's high-risk rules apply.
>
> Month 4. Yuki Tanabe-Ross's data science team designs the training data for credit model v4, which Larkfield
> builds and uses itself. Repayment outcomes exist only for applicants Larkfield approved in the past.
>
> Month 5. Sievewell, a London company with an authorized representative in the EU, provides the hiring screener. It
> goes into use for Larkfield's EU roles at the end of the month, and recruiters will see every applicant ranked by
> score.
>
> Month 7. Before the credit model's release gate, Adaeze Nwankwo, the Chief Risk Officer, proposes that the internal
> governance EU banking law already requires of Larkfield serve as the model's quality management system.
>
> Month 11. The customer assistant, which Larkfield built on Aldermoor 5, a general-purpose model with systemic risk
> from Aldermoor Labs, gains four tools: read the customer's account summary, update contact details, prepare a
> payment-holiday request for a staff member to approve, and open a draft insurance claim. Larkfield raises the
> assistant to its internal Tier 1. Its chat logs are still kept for 90 days.

Five facts carry the questions: outcomes only for approved applicants, the screener going into use, the proposal to
reuse the bank's governance, the assistant's four tools, and the model underneath. The 90 days of chat logs decide
nothing here.

### Case question 1 · Data governance · medium

In Month 4, v4's training data is being designed, and repayment outcomes exist only for applicants Larkfield
approved. Which step does the EU AI Act MOST directly require of Larkfield because of that?

- A. Examine the data for bias that its past approvals feed back, and correct it
- B. Make the training data free of errors and complete before any training begins
- C. Collect applicants' ethnicity under the bias-data article to measure the effect
- D. Record where each data set came from and why the personal data was collected

**Answer: A.**

- **A. Correct.** Article 10 asks the provider to examine its data for possible bias, especially where outputs
  influence inputs for future operations, and to detect, prevent and mitigate it. Outcomes that exist only for
  approved applicants are that loop.
- **B.** The Act asks for data free of errors and complete to the best extent possible, a standard no real data set
  meets in full. Perfection is not the duty, and it would not touch the loop.
- **C.** The bias-data article allows special-category data only when nothing else, synthetic or anonymized data
  included, can detect the bias. The loop here comes from who was approved, which ethnicity data would not reveal.
- **D.** Origin and the original purpose of collection are real Article 10 duties, so this is true. It records where
  the data came from without examining the bias the approval history builds in, and the qualifier MOST directly rules
  it out.

**Why.** One of Article 10's data governance practices is written for exactly this pattern: examine the data for
possible bias where the system's outputs shape its future inputs, then detect, prevent and mitigate it. A lender that
learns only from the loans it approved is the textbook case. Lesson 6.6.

### Case question 2 · Deployer obligations · hard · select three

In Month 5, the hiring screener is about to go into use for Larkfield's EU roles. Which THREE does the EU AI Act
require of Larkfield as its deployer? Select 3.

- A. Assign oversight of the rankings to recruiters with training and authority to act
- B. Carry out a fundamental rights impact assessment before the first ranking
- C. Tell applicants that a high-risk AI system will help decide on their applications
- D. Register its own use of the screener in the EU database before the first ranking
- E. Use the screener as its instructions for use describe, for the purpose they set

**Answer: A, C and E.**

- **A. Required.** A deployer gives human oversight to people with the competence, training and authority to do it
  (Art. 26(2)), and the recruiters who see every ranked applicant are those people.
- **B. Not required here.** The assessment binds public bodies, private bodies providing public services and
  deployers of credit scoring or life and health insurance pricing; a private employer screening job applicants is
  none of these.
- **C. Required.** A deployer of a listed system that makes or helps make decisions about people must tell them they
  are subject to it (Art. 26(11)), so applicants are told before they are ranked.
- **D. Not required here.** Only deployers that are public authorities register their use (Art. 49(3)); Sievewell, as
  provider, registers itself and the screener (Art. 49(1)).
- **E. Required.** The first deployer duty is to use the system according to its instructions for use (Art. 26(1)),
  which keeps the screener inside the purpose its provider tested.

**Why.** Every deployer of a high-risk system follows the instructions for use, assigns trained human oversight,
checks the input data it controls, monitors, keeps logs and, for a listed system that decides about people, tells
them; an employer also informs workers' representatives. Some duties bind only certain deployers: the fundamental
rights impact assessment and registration of use. With no partial credit, test each option on its own. Lesson 6.3,
with lessons 6.7 and 6.8.

### Case question 3 · Quality management system · medium

In Month 7, Adaeze proposes the bank's existing governance as the credit model's quality management system. How
should Noor Haddad's team BEST respond?

- A. Accept it, except for risk management, post-market monitoring and incident reporting
- B. Accept it in full, since a bank's governance counts as the whole system
- C. Reject it, since the Act needs a separate system certified to ISO/IEC 42001
- D. Reject it, since only a system built on the cited harmonized standard counts

**Answer: A.**

- **A. Correct.** For a financial institution, complying with the internal-governance rules of EU financial services
  law counts as the quality management system, except three parts the Act keeps: the risk management system,
  post-market monitoring and serious-incident reporting (Art. 17(4)).
- **B.** The deeming rule has three exceptions. The risk management system, post-market monitoring and the
  serious-incident procedures must still meet the Act, so accepting the proposal in full leaves those gaps.
- **C.** The Act asks for no certificate. ISO/IEC 42001 can support a quality system, but certification to it is
  neither required nor enough by itself.
- **D.** As of November 2026, one harmonized standard for quality management has been cited, and following it gives a
  presumption of conformity. It is one way to show compliance, never the only one, and the bank route exists beside
  it.

**Why.** Article 17 asks every provider of a high-risk system for a quality management system. Banks and other
financial institutions already run governance that EU financial law requires, so the Act counts it, minus three parts
that are the Act's own machinery. Lesson 6.7.

### Case question 4 · Classification · hard

With the four tools of Month 11 added, how is the customer assistant BEST classified under the EU AI Act?

- A. High-risk, since its new internal Tier 1 rating brings the Act's high-risk duties
- B. Not high-risk, since a system built on a general-purpose model is never high-risk
- C. High-risk, since opening insurance claims puts it among the listed insurance uses
- D. Not high-risk, since no tool scores creditworthiness or prices life or health cover

**Answer: D.**

- **A.** Larkfield's tiers are its own, set stricter than any one law. Tier 1 brings Larkfield's own controls, while
  the Act's class follows the system's intended use.
- **B.** The model underneath fixes no class. A system built on a general-purpose model is high-risk when its use is
  listed; a tool that scored creditworthiness would have made the assistant high-risk.
- **C.** The listed insurance use is risk assessment and pricing for life and health insurance. Opening a draft
  insurance claim for a staff member to handle is neither, and the assistant decides nothing on it.
- **D. Correct.** The tools read data, update details and prepare requests that people decide, so no tool falls in a
  listed use: none evaluates creditworthiness or sets a credit score (Annex III, point 5(b)), and none assesses risk or
  sets prices for life or health insurance (point 5(c)). The assistant keeps its transparency duties, such as telling
  customers they are chatting with an AI.

**Why.** Classification follows the intended use, walked in order: prohibited practice, product route, listed use
with its exception, then transparency. Walk the path again whenever a change, such as a new tool, could change what
the system is for. When the options share two verdicts, the reason decides. Lesson 6.5.

### Case question 5 · Enforcement · hard

The customer assistant runs on Aldermoor 5. Suppose Aldermoor Labs also sold its own chat app, built on the same
model, to consumers in the EU. Which statement BEST describes who supervises each system under the EU AI Act?

- A. The AI Office for both, since both are built on a model with systemic risk
- B. National authorities for both, since the AI Office supervises only models
- C. The AI Office for Aldermoor's app, national authorities for Larkfield's assistant
- D. National authorities for Aldermoor's app, the AI Office for Larkfield's assistant

**Answer: C.**

- **A.** Systemic risk puts the model under the AI Office, not every system built on it. A system comes under the AI
  Office when the same provider made both the model and the system.
- **B.** The AI Office supervises more than models. Since the 2026 amendment it is exclusively competent for a system
  whose provider also made the model underneath, which is Aldermoor's own app.
- **C. Correct.** As of November 2026, the AI Office is exclusively competent for a system built on a general-purpose
  model by that model's own provider (Art. 75(1)(a)). Larkfield built its assistant on another company's model, so
  national market surveillance authorities supervise it.
- **D.** This reverses the rule. The AI Office's competence follows one provider for model and system, which is
  Aldermoor's app; Larkfield's assistant has two different providers, so it stays national.

**Why.** Since the 2026 amendment, supervision splits by who built what. The AI Office supervises general-purpose
models, and also systems built on a model by that model's provider or its group, with exceptions such as financial
institutions' uses, critical infrastructure and Annex I products. Every other system answers to national market
surveillance authorities, even when the model underneath has systemic risk. Lesson 6.11.

## Section 6 on the course map

Domain II now holds the whole EU AI Act: scope and dates, who owes what, prohibited practices, classification, the
high-risk file, the assessments, transparency, the model duties and enforcement.

## Primary sources

- Regulation (EU) 2024/1689 (Artificial Intelligence Act), consolidated text of 27 July 2026, Publications Office of
  the European Union: Arts. 3(14a), 4a(1)(a), 5(1)(f), 6(2)–(4), 10(2)–(3), 17(1) and (4), 26(1), (2), (7) and (11),
  27(1), 40(1), 49(1)–(3), 50(1), 51(1)–(2), 52(1), 53(1)–(2), 54(6), 55(1), 75(1), 88(1), 99(3), (4) and (6),
  113, Annex III, http://publications.europa.eu/resource/celex/02024R1689-20260727
- Regulation (EU) 2024/1689, Official Journal text, recitals 53 and 96, http://data.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2026/1744 (amending Regulation (EU) 2024/1689), Official Journal text, Art. 1(31),
  http://data.europa.eu/eli/reg/2026/1744/oj
- Commission Implementing Decision (EU) 2026/2274 (harmonized standard EN 18286:2026 for quality management
  systems), https://eur-lex.europa.eu/eli/dec_impl/2026/2274/oj/eng
- European Commission, SME definition (Recommendation 2003/361/EC),
  https://single-market-economy.ec.europa.eu/smes/sme-fundamentals/sme-definition_en

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
