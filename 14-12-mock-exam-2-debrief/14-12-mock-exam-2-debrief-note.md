# Lesson 14.12 · Mock exam 2: the hardest questions and what they have in common

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Sit Mock exam 2 first** (100 questions, 2 hours 45 minutes, in one sitting). This note gives away the answers to
eight of its questions.

**The idea.** Eight of Mock exam 2's hardest questions, two from each domain, worked with the course's four moves.
Each question is named by its number in the mock. The answer letters below are the mock's own; your practice-test
screen may show the options in a different order, so match each option by what it says. Every option, right or
wrong, is explained. Every question is an original exam-style question written for this course, and every
organization except Larkfield Financial (the course's fictional lender) is invented for the mock. Legal facts are
stated as of November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Domain and stage | Which domain is this, and what is the story's newest event on the life cycle? | A step that belongs to an earlier or a later stage |
| 2 · Seat | Who acts, on whose system, and whom can they bind? | A control placed in hands that cannot use it |
| 3 · Qualifier | Which capitalized word decides: BEST, FIRST, NEXT, MOST appropriate, EXCEPT, Select 2 or 3? | Sound steps in the wrong order; true facts that answer a different question |
| 4 · Eliminate | Is each wrong option struck for a reason you can say? | Options that are true, or sound, and still do not answer the stem |

## The three patterns

| Pattern | What to do | Move | Questions |
|---|---|---|---|
| **True isn't enough** | Several options are true of the case. Test each one against what the question names: harm to society, leakage | 4 · Eliminate | 57, 51 |
| **Sound isn't enough** | Every option is a real step. Find the one the others depend on: the design fix, the data rights, the evidence still missing | 3 · Qualifier, with 1 · Stage | 44, 93, 67 |
| **A real control in the wrong hands, on the wrong trigger or at the wrong scope** | Check who can act or be bound, what sets the control moving, and how much it covers | 2 · Seat | 72, 11, 84 |

## Where each question sits

| Question | Domain and indicator | Stage and seat | Form | The pattern |
|---|---|---|---|---|
| 57 · Lenders share one vendor's score | I · I.A.2 | none (harms) | BEST | True isn't enough: the society test is a shared good, not size |
| 51 · A churn model's five findings | III · III.B.4 | Test · developer | Select 3 | True isn't enough: overfitting and thin data are real, and another category |
| 44 · Larkfield's credit model, Month 6 | II · II.C.2 | Test · developer (provider) | FIRST | Sound isn't enough: design first, then control, then inform |
| 93 · A newspaper's licensed archive | IV · IV.A.1 | Decide · deployer | FIRST | Sound isn't enough: may we use it, before is it good |
| 67 · Fake reviews in bursts | III · III.C.5 | Monitor · developer | NEXT | Sound isn't enough: bring in whoever holds the missing evidence |
| 72 · A bank's chatbot, three companies deep | I · I.C.3 | Decide · deployer | Select 2 | Wrong hands (the model's maker) and wrong trigger (the calendar) |
| 11 · Seoul couriers' trip records | II · II.A.2 | Data · developer | MOST appropriate | Wrong scope: pseudonymize, and only the fields the study needs |
| 84 · An insurer builds for its own staff | IV · IV.B.3 | Decide · provider and deployer | EXCEPT | Own use empties neither seat |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
Question 93 shows it: the rights to the archive are settled before anything is built on it. It has one exception:
**when harm is happening now, contain it first** (pause, stop, route to people or roll back, within your role,
keeping the evidence), and then the order resumes with assessing.

## Key terms

- **Qualifier:** the word in a question stem that decides which defensible option is the answer, such as FIRST, BEST,
  MOST, PRIMARY or LEAST.
- **Negative stem:** a question whose stem asks for the option that does not fit, using a word such as NOT, EXCEPT or
  LEAST.
- **Select-N item:** a multiple-choice question that states how many options to choose (for example, "Select 3") and
  gives credit only when exactly the correct set is chosen.
- **Societal harm:** harm to something everyone shares rather than to particular people, such as trust in public
  institutions, democratic participation, access to essential services or the environment.
- **Data leakage:** information that would not be available when the model is used getting into training, for example
  test records in the training set, which makes test results look better than real performance.
- **Overfitting:** a model learning its training data so closely, noise included, that it performs well on that data
  and poorly on new data.
- **Pseudonymization:** replacing direct identifiers with codes so that data cannot be linked to a person without
  additional information kept separately; pseudonymized data is still personal data.
- **Putting into service:** supplying an AI system for first use directly to the deployer, or using it for one's own
  purposes, in the EU, for its intended purpose.
- **Instructions for use:** the information a provider gives deployers about a high-risk system's intended purpose,
  performance, limits, oversight measures and maintenance.

## The trap

The hardest questions of this mock offer no silly options. The wrong ones are true of the case (a large number of
refusals, a real gap between training and validation scores), sound steps in the wrong order (a quality check before
the rights, a mitigation before the design fix), or real controls aimed at the wrong party, trigger or scope (notice
from a model maker the bank has no contract with, a yearly review for a model that changes any month, every field
pseudonymized when the study needs only some). Strike each one for its reason, and the option left is the key.

## The questions

**Question 57** (I.A.2 · hard · scenario · no stage or seat: a question about harms)

Most small lenders in one country license the same vendor's credit score. The score is weak for people with thin
credit files, and each lender sees only a few hundred such declines a year, too few to notice. A study finds that
people with thin files are now refused by nearly every lender in the country. Which fact BEST explains why this is a
harm to society rather than only a harm to a group?

- **A.** One shared flaw closes off access to credit, an essential service, across the whole market
- **B.** The number of people refused runs into the tens of thousands across the country
- **C.** People with thin files share a trait and are refused far more often than other applicants
- **D.** Each lender faces complaints, and the vendor risks losing its clients to competitors

**Answer: A.**

- **A:** Correct. Society means harm to something everyone shares. Because every lender relies on the same flawed
  score, access to credit, an essential service, is closed off across the market, not only within one lender's
  decisions.
- **B:** Size is the trap. A large number of refusals shows how far a harm spread, but many individual or group harms
  are still individual or group harms.
- **C:** This describes the group harm: people who share a trait carry more of the refusals. It is real here, but it
  does not explain what lifts the case to the level of society.
- **D:** Complaints and lost clients are harms to organizations, the lenders and the vendor. They do not touch a good
  that everyone shares.

*The pattern (true isn't enough):* Sort each harm by what was damaged: a person, a pattern across a group, an
organization, or something everyone shares, such as trust in institutions or access to essential services. Size never
decides the level; it shows how far a harm spread. One event can harm several levels at once, and the society test
asks which shared good is damaged. Here the cue is one flaw repeated by every lender, a complexity and scale risk,
that turns many group-level refusals into a market closed to one kind of applicant. Lesson 2.8.

**Question 51** (III.B.4 · hard · select 3 · Test, developer)

A mobile network operator in Croatia is developing a model that predicts which business customers will cancel their
contracts within a year. Before release, its validators list five findings from the build. Which THREE point to
leakage? Select 3.

- **A.** A field that the retention team sets only after a customer gives notice is among the inputs
- **B.** The model scores far better on its training data than on its validation data
- **C.** Some business customers have rows in both the training set and the test set
- **D.** The model's error is much higher for customers with fewer than five phone lines
- **E.** Features were chosen by how well they tracked cancellations across all years, test years included

**Answer: A, C and E.**

- **A:** Keyed. A field written after the customer has decided to leave will not exist when a live customer is scored,
  so the model is reading the answer.
- **B:** Not keyed. A gap between training and validation scores is the signature of overfitting, a model fitting its
  training records too closely.
- **C:** Keyed. When the same customers sit on both sides of the split, the model is tested on people it has already
  seen, which inflates the test result.
- **D:** Not keyed. Weak results for a thin group point to too few records or poor coverage for that group, a data and
  fairness concern, not information leaking in.
- **E:** Keyed. Choosing features on all the data, test years included, lets the test set shape the model before the
  final check, so the test result is no longer independent.

*The pattern (true isn't enough):* Leakage means the model gets information while it is built that it will not have
when it scores someone new. It enters in three common ways: a field recorded after the outcome, the same records or
people on both sides of the split, and choices such as feature selection made on data that includes the test set. Its
typical symptom is a score that rises everywhere at once, so no gap shows. Overfitting shows a gap instead, and weak
results on a thin group point to data coverage. Select 3 asks for the members of one category. Lesson 10.5.

**Question 44** (II.C.2 · hard · scenario · Test, developer as provider · Larkfield Financial, fictional)

In Month 6, testing of Larkfield's credit model v4 showed an approval ratio of 0.76 for applicants aged 60 and over
against the best-served group, traced to a feature that treated pension income as unstable. One manager argues for
releasing on schedule and fixing the feature afterwards. As the provider applying the EU AI Act's risk management
requirements, what should Larkfield do FIRST?

- **A.** Release on schedule, routing every applicant aged 60 or over to an underwriter until the feature has been
  reworked
- **B.** Correct the pension-income feature in the model's design, then test the model again before any release
- **C.** Lower the approval threshold for applicants aged 60 and over until their approval ratio reaches the 0.8 bar
- **D.** Record the gap as a residual risk and warn deployers about it in the model's instructions for use

**Answer: B.**

- **A:** Routing a group to manual review is a mitigation for risk that cannot be designed out, and it would release a
  system with a known, fixable flaw. The Act's order puts elimination through design first, and testing before
  release.
- **B:** Correct. The Act's risk management order starts with eliminating or reducing risks as far as technically
  feasible through design and development. The cause is known and fixable, so it is fixed and the model is retested
  before it is placed on the market.
- **C:** Adjusting the threshold for one age group treats the symptom and leaves the faulty feature in place; it also
  builds age into the decision directly. The cause, not the ratio, is what design should remove.
- **D:** Information to deployers is the last step in the order, for risks that remain after design and mitigation. A
  fixable cause is not residual risk, and a warning leaves the harm in place.

*The pattern (sound isn't enough):* The AI Act sets an order for risk management measures in high-risk systems: first
eliminate or reduce risks as far as technically feasible through design and development; then mitigate and control
what cannot be eliminated; then inform and, where appropriate, train deployers (Art. 9(5), as of November 2026).
Testing comes before the system is placed on the market (Art. 9(8)). The cue is a test finding with a known, fixable
cause and pressure to release. FIRST points to the design fix, followed by a retest. Lesson 6.6.

**Question 93** (IV.A.1 · hard · scenario · Decide, deployer)

A newspaper publisher in Germany plans an assistant that answers readers' questions from its 40-year archive by
retrieval. About a third of the archive is articles licensed from news agencies on terms that forbid their use in AI
systems. Many older articles carry errors corrected only in later editions, and the editor wants readers to know when
an answer comes from the assistant. What should the publisher do FIRST?

- **A.** Settle the rights to the agency articles, or plan the index to leave them out
- **B.** Link each article that was later corrected to its correction before the archive is indexed
- **C.** Test the assistant's answers on a sample of real readers' questions about the archive
- **D.** Label every answer as written by the assistant and show the articles it drew on

**Answer: A.**

- **A:** Correct. The licenses decide which articles may enter the index at all, so the rights come first: clear them
  with the agencies or leave those articles out. Every other step works on an archive whose contents this decides.
- **B:** A sound data-quality step, but it comes after the rights question: linking corrections across articles that
  may have to stay out wastes the work, and better quality does not cure a use the license forbids.
- **C:** Testing answers needs a built index and comes later in the go or no-go work. Run now, the test would already
  put the agency articles through an AI system, the very use their licenses forbid.
- **D:** Telling readers that an answer comes from the assistant is a transparency step for launch. It settles how
  answers are presented, not what the assistant may draw on, and it does not cure a forbidden use.

*The pattern (sound isn't enough):* On the data line of a go or no-go sheet the questions come in order: may the
deployer use this data in this way, is the data there and fit for the task, and only then how the system performs and
how it is presented. For retrieval, the documents in the index are the data, and a license that forbids AI use takes
those articles out of scope until the rights are settled. The governance-ideal order applies: assess the rights,
involve the holders, document the decision, then build. FIRST picks the step the others depend on. Lesson 12.2.

**Question 67** (III.C.5 · hard · scenario · Monitor, developer)

An online marketplace in Austria built its own model that flags fake product reviews. During a two-week seasonal
sale, when many first-time buyers posted reviews, hundreds of fake reviews in one category got through, and shoppers
have complained. The root-cause review so far, run by data science, data engineering and model validation, finds that
the reviews reached the model intact and that each fake differs by a few words from a review the model flags. Most
were posted in bursts from accounts opened that week. Who should join the review NEXT?

- **A.** Compliance and legal, who decide what must be reported, and to whom
- **B.** Customer operations, who hear the complaints and look after misled shoppers
- **C.** The category's business owner, who knows how the sale changed who writes reviews
- **D.** Security, who can trace the new accounts and check for deliberate evasion

**Answer: D.**

- **A:** Compliance and legal belong in the review, to decide what must be reported, to whom, and what affected
  shoppers are owed. That decision rests on what happened, though, and NEXT asks for the team that holds the evidence
  still missing on how the fakes got through.
- **B:** Customer operations hears the complaints and looks after the people affected, which matters here. It holds no
  evidence that separates one root from another, though, and the open question is how the fakes got past the model.
- **C:** The sale did bring many new reviewers, and the business owner knows what changed in the market. But genuine
  first-time buyers do not post near-copies of flagged fakes, in bursts, from accounts a week old; a change in who
  writes reviews does not explain that pattern.
- **D:** Correct. Near-copies of flagged fakes, posted in bursts from new accounts, suggest someone writing just around
  the model. Whether the accounts are linked and the model was deliberately evaded is evidence security is placed to
  find, from account and access records the review has not yet examined.

*The pattern (sound isn't enough):* Each root of an incident leaves its evidence with a different team, so a
root-cause review brings in the team that holds the evidence still missing. Data science reruns the model, data
engineering traces the feed, model validation challenges the findings, and security rules out, or confirms, tampering
or an attack. NIST names inputs crafted to fool a model (adversarial examples) among the common security concerns.
The sale is a fair decoy: had the evidence pointed to a change in who writes reviews, the business owner would be
next. Lesson 11.5.

**Question 72** (I.C.3 · hard · select 2 · Decide, deployer)

A bank is about to sign a three-year contract for a customer-support chatbot from a software vendor. The vendor built
the chatbot on another company's general-purpose model, which that company revises from time to time, and runs it on
a third company's cloud. Which TWO measures BEST manage the supply-chain risk this creates? Select 2.

- **A.** Require the vendor to name its model and cloud suppliers and give notice before changing them
- **B.** Require the model's maker to give the bank notice before each new version of its model
- **C.** Reassess the chatbot and the vendor at each yearly anniversary of the three-year contract
- **D.** Reassess the chatbot whenever the vendor gives notice of a new upstream model or supplier
- **E.** Test the chatbot on the bank's own customer questions before it goes live for customers

**Answer: A and D.**

- **A:** Correct. The bank cannot manage what it cannot see. Naming the suppliers shows which upstream failures could
  reach the chatbot, and notice of changes is what lets the bank act when one happens.
- **B:** Notice of upstream change is the right aim, sought from the wrong party. The bank has no contract with the
  model's maker, whose information duties run to the vendor that builds on its model; the bank's lever is its own
  contract with the vendor.
- **C:** A yearly review is sound practice but the wrong trigger here. The model can be revised in any month and each
  revision can reach the chatbot at once, so a calendar review alone can leave the bank on an unassessed model for
  most of a year.
- **D:** Correct. A revision upstream can reach every product built on the model, so the bank reopens its assessment
  when the vendor reports one, as part of its regular monitoring of third-party components.
- **E:** Testing before go-live is real due diligence, but it answers a different question: how today's chatbot
  performs on today's model. It does not tell the bank when the model or the cloud changes underneath it.

*The pattern (wrong hands, wrong trigger):* Supply-chain risk is change and failure upstream: the vendor has
suppliers of its own, and a change anywhere among them can reach the buyer, often unseen. The controls run through the
buyer's own contract: the vendor names its suppliers and gives notice of changes, and each notified change triggers a
reassessment. Each near miss is a real control misapplied: notice sought from a model maker the bank has no contract
with (the wrong party), a yearly review when the model can change in any month (the wrong trigger), and a one-time
performance test before go-live (a different risk). Under the EU AI Act, a general-purpose model's provider documents
the model for the providers that build on it (Art. 53(1)(b)). Lesson 3.9.

**Question 11** (II.A.2 · hard · scenario · Data, developer)

A Seoul delivery platform wants its research team to study road safety using couriers' trip records. Each record
holds routes, speeds and times, plus the courier's name, phone number, bank account number and customer ratings. The
study will add couriers' accident reports as they arrive over the next year, so records must stay linkable to each
courier. The couriers' privacy notice did not mention research. Under Korea's Personal Information Protection Act,
which approach is MOST appropriate?

- **A.** Pseudonymize the records, drop the fields the study does not need, and use them without consent
- **B.** Anonymize the records fully, then use them for the road-safety study without consent
- **C.** Pseudonymize every field just as it stands, then use the records for the study without consent
- **D.** Collect fresh consent from every courier, since the original notice never mentioned any research

**Answer: A.**

- **A:** Correct. The study must keep linking records to each courier, so anonymization would defeat it and
  pseudonymization is the route the Act points to. Pseudonymized data may be used without consent for scientific
  research, but it is still personal information, so only the fields the study needs go in.
- **B:** Anonymization is preferred only where it still serves the purpose; here it would cut the link to each
  courier's later accident reports. The Act's consent-free research route is written for pseudonymized information,
  so anonymous data is not needed.
- **C:** Pseudonymized information stays personal information under the Act, so its principles still apply, including
  processing only what the purpose needs. Bank account numbers and customer ratings add nothing to a road-safety
  study.
- **D:** Consent is one route, but the Act lets pseudonymized information be used without consent for scientific
  research. Insisting on fresh consent ignores that route and could leave the study with gaps.

*The pattern (wrong scope):* As of November 2026, Korea's Personal Information Protection Act keeps pseudonymized
information inside the Act as personal information, and gives it a research route: it may be processed without
consent for statistics, scientific research and public-interest archiving (Art. 28-2). Two rules come before that
route. The controller should anonymize where that still serves the purpose and pseudonymize where it does not
(Art. 3(7)), so a study that must keep linking records to the same person calls for pseudonymization. And because the
data is still personal, the Act's principles still apply: process only what the purpose needs (Art. 3(1)). Lesson 4.3.

**Question 84** (IV.B.3 · hard · negative stem · Decide, provider and deployer)

A life insurer in Austria is developing a pricing model from its customers' policy records. Its own underwriters will
use it to set premiums, and the insurer will not sell or license it to anyone. Its data protection officer has
completed a data protection impact assessment for the model. Assume the EU AI Act's high-risk rules apply. Each
statement about the insurer's position is accurate EXCEPT:

- **A.** It need not draw up instructions for use, since its own underwriters are the only users
- **B.** It may draw on its data protection impact assessment when writing its fundamental rights impact assessment
- **C.** It must check whether training on the policy records fits the purpose they were collected for
- **D.** It must examine its training data for possible biases before the model is put into use

**Answer: A** (the statement that is not accurate).

- **A:** Not accurate, so this is the answer. Own use is putting into service (Art. 3(11)), so the insurer is the
  provider and its system must come with instructions for use (Arts. 13(2), 16(a)). As deployer, the insurer must use
  the model by them (Art. 26(1)), and its fundamental rights impact assessment describes oversight according to them
  (Art. 27(1)(e)).
- **B:** Accurate. As deployer of a life-insurance pricing system the insurer owes a fundamental rights impact
  assessment (Art. 27(1), Annex III point 5(c)), and it may cross-refer to or include parts of its data protection
  impact assessment where that already meets an obligation (Art. 27(4)).
- **C:** Accurate. Training a model is a new purpose for data collected to run policies; unless consent or a law
  covers it, the insurer must assess whether that purpose is compatible with the original one (GDPR Arts. 5(1)(b),
  6(4)).
- **D:** Accurate. As the model's provider, the insurer's data governance includes examining training data in view of
  possible biases (Art. 10(2)(f)), and the system must meet that requirement before it is put into service
  (Art. 16(a)).

*The pattern (own use empties neither seat):* Building a high-risk model for your own use puts one organization in
both seats, and neither seat's duties fall away because the model is never sold. Putting into service includes supply
for own use, so the in-house builder is the provider and owes the provider's requirements, among them data governance
that examines training data for bias and instructions for use. Those instructions are not a formality between
colleagues: the deployer side uses the system by them, and its fundamental rights impact assessment describes
oversight according to them. As of November 2026, the high-risk rules apply to life and health insurance pricing from
2 December 2027; the question assumes they apply. Lesson 12.9.

## Video chapters

- `0:00` Opening
- `0:34` Eight questions and four moves
- `1:16` Question 57: A score every lender shares
- `2:17` Question 51: Five findings (Select 3)
- `3:15` Question 44: Release now, fix later?
- `4:23` Question 93: An archive with licensed articles
- `5:09` Question 67: Fakes that got through
- `6:11` Five questions in: two patterns so far
- `6:29` Question 72: Three companies deep (Select 2)
- `7:42` Question 11: Records that must stay linked
- `8:50` Question 84: Built for its own staff (EXCEPT)
- `10:03` Three patterns and the course's order
- `10:45` Summary and study note

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(3), 3(11), 3(32), 9(2), 9(5), 9(8), 10(2)(f), 13(2), 16(a), 26(1),
  27(1) and (4), 53(1)(b), 113, and Annex III point 5(c), consolidated text of 27 July 2026,
  http://data.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2016/679 (GDPR), Arts. 5(1)(b) and 6(4), http://data.europa.eu/eli/reg/2016/679/oj
- Personal Information Protection Act (Republic of Korea), official English translation, Arts. 2, 3 and 28-2,
  https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=75275
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), sections 1.1 and 3.3, Appendix B and
  Tables 1–4 (GOVERN 1.4, 3.1, 6.1; MAP 1.1, 2.3, 4.1; MEASURE 1.3, 2.5, 2.7; MANAGE 3.1, 3.2),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 600-1, Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile,
  section 2.12, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
