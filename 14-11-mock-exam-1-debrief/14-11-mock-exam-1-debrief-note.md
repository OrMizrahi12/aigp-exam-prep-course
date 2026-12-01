# Lesson 14.11 · Mock exam 1: the hardest questions and what they have in common

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Sit mock exam 1 first.** This note gives answers away. Take the mock (100 questions, 2 hours and 45 minutes, in one
sitting) before you read on.

**The idea.** Eight of the hardest questions of mock exam 1, two from each domain, worked with the course's four
moves. Every question in the mock and in this note is an original exam-style question written for this course. The
questions are named by their number in the mock. The platform may show the options in another order than the letters
below, so the lesson names each option by what it says; this note keeps the letters as written. Every organization in
these questions is invented. Legal facts are stated as of November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Domain and stage | What is the story's newest event, and so where is the system on the life cycle? | A policy, assessment or rule that belongs to an earlier or a later stage |
| 2 · Seat | Who acts, on whose system, and who holds the decision? | Duties handed to someone else, or a decision the actor does not hold |
| 3 · Qualifier | Which capitalized word sets the job: BEST, EXCEPT, Select 2? | Reading a negative stem as a positive one; picking one good statement where two are needed |
| 4 · Eliminate | Does the option survive every fact in the story? | Options right on one half and wrong on the other |

## Where each question sits

| Question | Domain · indicator | Stage, seat | The move it turns on | The pattern |
|---|---|---|---|---|
| 52 · Larkfield, drift past the action level | I · I.C.1 | Monitor, developer | 1 · Stage | A crossed threshold with no harm is drift, which the monitoring policy already plans for |
| 58 · Pension fund, a finished DPIA | III · III.A.2 | Design, developer | 1 · Stage | The AI impact assessment covers the system's harms, before training |
| 11 · Larkfield, salaries read as irregular income | III · III.C.4 | Monitor, developer | 2 · Seat | The harm sets the label; the harm came through Larkfield's system, so Larkfield runs the incident |
| 23 · Aldermoor Labs, a plan above the compute threshold | II · II.C.4 | Build, developer (provider) | 2 · Seat | The provider argues, the Commission decides; the approved plan starts the two weeks |
| 40 · Robot mower, who is not liable | II · II.B.4 | none | 3 · Qualifier | With EXCEPT, keep the false one; the fulfilment firm drops out once an EU importer exists |
| 22 · Buy-now-pay-later lender, its own model | IV · IV.B.3 | Decide, deployer | 3 · Qualifier | With Select 2, each statement passes or fails alone; the provider seat adds duties and removes none |
| 90 · Rail chatbot, a tribunal's ruling | I · I.A.2 | none | 4 · Eliminate | Sort a harm twice (who bears it, which risk caused it); check both halves |
| 70 · Energy supplier, plans nobody could keep | IV · IV.C.2 | Monitor, deployer | 4 · Eliminate | Set aside what every option shares, and compare what each one measures |

## What the hardest questions share

1. **The stage picks the rule.** Find the stage first, and the right policy, assessment or rule follows (52, 58).
2. **The seat picks who acts.** Ask whose system the harm came through, and who holds the decision (11, 23).
3. **The qualifier sets the job.** With EXCEPT, three statements are true and you keep the false one; with Select 2,
   test each statement alone, since there is no partial credit (40, 22).
4. **The half-right option is the trap.** The hardest wrong options get one half right: the right victim with the
   wrong cause, the right outcome averaged away. Check both halves, and set aside the feature every option shares
   (90, 70).

**The order under every answer.** The exam tends to key the governance-ideal answer: **assess, involve, document,
then act**, within the actor's role. It has one exception: **when harm is happening now, contain it first**, and then
the order resumes. Question 11 is that case: applicants were being refused loans every day, so it is an incident to
contain first, and the root cause is traced after.

## Key terms

- **Qualifier:** the word in a question stem that decides which defensible option is the answer, such as FIRST, BEST,
  MOST, PRIMARY or LEAST.
- **Negative stem:** a question whose stem asks for the option that does not fit, using a word such as NOT, EXCEPT or
  LEAST.
- **Select-N item:** a multiple-choice question that states how many options to choose (for example, "Select 2") and
  gives credit only when exactly the correct set is chosen.
- **AI incident:** an event in which the development or use of an AI system causes, or nearly causes, harm. The OECD
  keeps the name for events where harm actually occurred, and calls a plausible near miss an AI hazard.
- **Issue:** a problem or weakness in an AI system or its governance that has caused no harm yet but needs action,
  tracked until it is resolved.
- **Action level:** the value of a monitored measure at which a named owner must act, set in writing in advance.
- **AI impact assessment:** an assessment of an AI system's possible positive and negative effects on individuals,
  groups, the organization and society, with the measures to address them.
- **General-purpose AI model with systemic risk:** a general-purpose AI model whose high-impact capabilities could
  have a significant effect on the EU market or on health, safety, rights or society, presumed when its training
  compute exceeds the threshold the Act sets (10^25 floating-point operations, as of November 2026), or designated as
  such by the Commission.
- **Fulfilment service provider:** under the EU's revised Product Liability Directive, a business that offers at least
  two of warehousing, packaging, addressing and dispatching a product it does not own (postal, parcel and freight
  carriers excluded); liable only where no importer or authorized representative is established in the EU.
- **Misalignment:** a gap between what an AI system actually pursues or does and what its owners, or the people it
  serves, intend.

## The questions

Each question is shown as it appears in the mock, with its key and an explanation for every option.

**Question 52** (Domain I · I.C.1 · hard · scenario · Monitor, developer)

In Month 10, the stability index on the incoming data of Larkfield Financial's credit model reaches 0.27, above the
action level of 0.25, as more self-employed people apply. Defaults among them run at 6.2 percent against 3.9 percent
predicted. No applicant has complained, and nothing is down or breached. Which of Larkfield's Month 3 policies BEST
governs what happens next?

- **A.** Deployment and monitoring, whose thresholds have owners and a named next step
- **B.** Incident management, since a crossed action level means harm must be contained
- **C.** Data acquisition and use, since retraining will need newer repayment records
- **D.** Training and testing, since the model no longer matches the results it was released with

**Answer: A.**

- **A:** Correct. This policy sets the watch and action levels, names who acts, and states the next step: roll back,
  retrain or retire. Because it named the step, the crossed level sends the model back to the Data stage.
- **B:** Drift like this is an issue for the monitoring policy, which already says what a crossed action level leads
  to; it is not an incident. If harm appeared, the monitoring policy could hand the case to the incident process.
- **C:** The data acquisition and use policy will govern the newer records once the retraining is under way. It does
  not decide that a crossed level leads to retraining; it applies at the stage that decision sends the model to.
- **D:** Training and testing sets pass marks before release and will govern the retrained version's tests. It does
  not watch a model in use or decide what happens when drift is found.

*Why:* Each life-cycle policy locks onto a stage. The deployment and monitoring policy runs from rollout to
retirement: it sets the thresholds that watch a system in use, names an owner for each, and states the next step when
one is crossed, from rollback to retraining to retirement. The cue is a monitoring threshold crossed with no outage,
breach or complaint. Neighboring policies take over later (data rules once data is gathered, test rules once the new
version is tested) or govern a different event (incidents). NIST asks for mechanisms to supersede, disengage or
deactivate systems (MANAGE 2.4) and for post-deployment monitoring plans (MANAGE 4.1). Lesson 3.7.

**Question 58** (Domain III · III.A.2 · hard · scenario · Design, developer)

A pension fund in the Netherlands is working out the requirements for a model that will flag members' benefit claims
for a fraud check, which delays payment by up to six weeks. No model has been trained. Its data protection officer has
completed a data protection impact assessment, and the project lead proposes to file it as the model's AI impact
assessment too. What is the BEST response?

- **A.** Widen it to harms beyond data protection, such as delayed payments and unequal flag rates
- **B.** File it as proposed, since the data protection assessment is the one the law requires
- **C.** Replace it with a fundamental rights impact assessment, since benefits are a sensitive area
- **D.** Accept it for now and assess wider harms once release testing shows how the model behaves

**Answer: A.**

- **A:** Correct. A data protection impact assessment weighs the risks of processing personal data. An AI impact
  assessment asks what the system could do to individuals, groups, the organization and society, such as six-week
  delays and flag rates that differ by group. The fund can build on the first, but must cover those harms before
  training.
- **B:** The data protection assessment may well be required, but it answers a narrower question. It says little about
  harms that come from how the model decides, so it cannot stand in for the AI impact assessment.
- **C:** A fundamental rights impact assessment is an EU AI Act duty of certain deployers before first use, which the
  fund, using its own model, may also become. It can cross-refer to the data protection assessment rather than replace
  it, and it is not the design-stage assessment of the model's harms.
- **D:** An assessment done after testing describes choices already made. Its job is to shape the design, so it comes
  before training starts.

*Why:* Many assessments share one method but differ in scope, owner and timing. A data protection impact assessment is
the controller's, for processing likely to put people's rights and freedoms at high risk, and it centers on personal
data. The AI impact assessment is the umbrella practice: what the system could do to individuals, groups, the
organization and society, with a measure for each harm. A fundamental rights impact assessment falls on certain
deployers before first use, and it may cross-refer to an existing data protection assessment: it adds to the others
rather than replacing them. The cue is one assessment offered as another. BEST asks for the response that covers the
system's harms while reusing what already exists. Lesson 9.3.

**Question 11** (Domain III · III.C.4 · hard · scenario · Monitor, developer)

In Month 9, on day 13, monitoring flags a six-point jump in Larkfield Financial's German decline rate. Ten days
earlier the open-banking supplier had changed its transaction categories, so salaries were read as irregular income,
and the credit model scored those inputs as it was built to. A product manager argues that this is not an AI incident.
Which view is BEST?

- **A.** It is an AI incident, since the system wrongly declined applicants, whatever part failed
- **B.** It is an issue to log, since the model worked as built and the fault lay upstream
- **C.** It is the supplier's incident, since its change caused the problem, not Larkfield's model
- **D.** It is a personal data breach, since applicants' bank data was read the wrong way

**Answer: A.**

- **A:** Correct. In the OECD's terms, an AI incident is an event in which the use or malfunction of an AI system
  directly or indirectly leads to harm. Applicants were being wrongly declined, so harm had occurred, even though
  nothing crashed and the model behaved as designed. Classification follows the harm; the cause comes later.
- **B:** An issue is a problem that has not yet harmed anyone, such as drift caught early. Here people were being
  refused loans every day, so the harm had already happened.
- **C:** The supplier's change was the cause, but the harm came through Larkfield's system, and Larkfield, as its
  developer, runs the incident. Blaming the source does not change who answers for the system.
- **D:** A personal data breach needs a breach of security. Nothing was lost, disclosed or reached without permission;
  the categories were read wrongly, so the data protection officer records why it is not a breach.

*Why:* The OECD defines an AI incident as an event in which the development, use or malfunction of an AI system
directly or indirectly leads to harm, and calls an event that could plausibly lead to such harm an AI hazard. An issue
has not harmed anyone yet, and an organization's incident log usually records near misses too. Legal labels can sit on
top, such as the EU AI Act's serious incident or the GDPR's personal data breach, each with its own test and its own
clock. The cue is an argument from cause ('the model worked', 'the supplier did it') set against a harm that is
happening. Classification follows the harm; root-cause analysis then finds where it started. BEST asks for the view
that gets the classification right. Lesson 11.4.

**Question 23** (Domain II · II.C.4 · hard · scenario · Build, developer)

Suppose Aldermoor Labs approves a training plan for a successor to Aldermoor 5, to be offered in the EU. The plan puts
cumulative training compute above 10^25 floating-point operations, but Aldermoor's researchers expect the model to
trail today's leading models on every benchmark they track. Which course BEST fits the EU AI Act?

- **A.** Notify the Commission once training ends, and only if the model's evaluations then show high-impact
  capabilities
- **B.** Notify the Commission within two weeks, arguing in the notice that the model lacks systemic risk
- **C.** Skip the notice, since its own documented evaluations can rebut the presumption of high-impact capabilities
- **D.** Notify the Commission within two weeks, then ask it to reassess the classification after six months

**Answer: B.**

- **A:** Waiting for the end of training is too late. The two weeks run from when the provider knows the threshold
  will be met, which an approved training plan shows, and capability evaluations do not postpone the notice.
- **B:** Correct. A provider that knows its model will exceed the compute threshold must notify within two weeks. If
  it believes the model does not present systemic risk, it may make that case with substantiated arguments in the
  notification, and the Commission decides.
- **C:** The provider cannot rebut the compute presumption on its own view. The notice is owed in every case; the
  provider's evidence goes to the Commission, which accepts or rejects the arguments.
- **D:** The two-week timing is right, but a request for reassessment after six months is the route for models the
  Commission has designated on its own initiative or after an alert. A provider that thinks its model is the exception
  argues so in its notification.

*Why:* A general-purpose AI model is presumed to have high-impact capabilities, and so systemic risk, when its
cumulative training compute exceeds 10^25 floating-point operations. Two rules apply in order. First the timing: the
provider notifies the Commission without delay and within two weeks after the threshold is met or it becomes known
that it will be met, so an approved training plan starts the clock. Then the exception: a provider that believes its
model does not present systemic risk, because of its specific characteristics, presents substantiated arguments with
that notification, and the Commission decides; if it rejects them, the model is treated as having systemic risk. The
provider cannot skip the notice on its own view, and the six-month reassessment request belongs to models the
Commission designated. Lesson 6.10.

**Question 40** (Domain II · II.B.4 · hard · scenario, negative stem)

A robot lawn mower made in China is imported by a Dutch company and placed on the EU market in 2027. A Belgian
logistics firm, which never owns the mowers, stores, packs and ships the online orders to buyers. The mower's
navigation software comes from a German firm and is built into it as a component. A flaw in that software makes the
mower defective, and it injures a user in France. Under the EU Product Liability Directive, each of the following
could be held liable EXCEPT which party?

- **A.** The Belgian logistics firm that stored, packed and shipped the mowers to their buyers
- **B.** The Chinese manufacturer of the mower, which built the navigation software into its product
- **C.** The Dutch importer that brought the mower into the EU and placed it on the market
- **D.** The German firm that supplied the navigation software built into the mower as a component

**Answer: A.**

- **A:** Correct. A firm that stores, packs and ships products it does not own is a fulfilment service provider. It is
  liable only where no importer or authorised representative is established in the EU; here the Dutch importer is, so
  the firm drops out.
- **B:** The manufacturer of a defective product is liable, and software integrated into the product is part of it.
  Being outside the EU does not end its liability; it adds a liable party inside the EU.
- **C:** Where the manufacturer is established outside the EU, the importer can be held liable. That is how an injured
  person in the EU always has a defendant within reach.
- **D:** The maker of a defective component integrated into the product under the manufacturer's control can be liable
  too. Software counts as a product under the new Directive.

*Why:* The revised EU Product Liability Directive treats software, including AI, as a product and spreads no-fault
liability across the chain in an order. The manufacturer and the maker of a defective component answer first. Where
the manufacturer is outside the EU, the importer and the authorised representative answer too, and only where neither
of those is established in the EU does the fulfilment service provider. Distributors and online platforms answer only
if they fail to name a responsible operator in time. It applies to products placed on the market after 9 December
2026. Cue for this negative stem: a party lower in the order, whose liability depends on who else is present. Find the
EU importer first, and the fulfilment firm drops out. Lesson 5.4.

**Question 22** (Domain IV · IV.B.3 · hard · scenario, Select 2 · Decide, deployer)

Once the EU AI Act's high-risk rules apply, a buy-now-pay-later company in Finland will stop using a vendor's credit
score and score its customers with a model its own team builds and uses only in house. Which TWO statements about its
new position are accurate? Select 2.

- **A.** It must have a notified body assess the model's conformity before its first use
- **B.** It reports its model's serious incidents to the market surveillance authority itself
- **C.** Its deployer duties fall away, since its provider duties now cover its own use
- **D.** It keeps the model's technical documentation for ten years after it goes into use
- **E.** It may skip post-market monitoring, since it already monitors its own use as deployer

**Answer: B and D.**

- **A:** Not keyed. For credit scoring, listed in Annex III point 5, the provider follows the conformity assessment
  based on internal control (Art. 43(2)), with no notified body. The assessment still comes before first use.
- **B:** Keyed. The provider of a high-risk system reports serious incidents to the market surveillance authority of
  the member state where they occurred (Art. 73(1)), at the latest 15 days after becoming aware. With no vendor, that
  report is now the company's own.
- **C:** Not keyed. Holding the provider's seat adds duties and removes none of the deployer's, such as human oversight
  by trained staff, keeping logs and the fundamental rights impact assessment for credit scoring.
- **D:** Keyed. The provider keeps the technical documentation at the authorities' disposal for ten years after the
  system is put into service (Art. 18(1)), and own use counts as putting into service.
- **E:** Not keyed. A provider's post-market monitoring is a duty of its own, based on a plan in its technical
  documentation (Art. 72); the deployer's monitoring of its use does not replace it, even when one company holds both
  seats.

*Why:* Building a high-risk model for your own use adds every provider duty and leaves every deployer duty in place.
The provider's duties run on after release: post-market monitoring under its own plan, serious-incident reports to the
market surveillance authority (at the latest 15 days after becoming aware, sooner for the gravest cases) and the
technical documentation kept for ten years. Before first use comes the conformity assessment, which for credit scoring
is based on internal control, with no notified body. As of November 2026, the high-risk rules apply to credit scoring
from 2 December 2027; the stem assumes they apply. Cue: a company swapping a vendor's product for its own build. Sort
each statement by seat and by time: which duties arrive with the new seat, and which never left. Select 2: both keyed
statements are needed, with no partial credit. Lesson 12.9.

**Question 90** (Domain I · I.A.2 · hard · scenario)

A rail operator's website chatbot drafts its answers from the operator's own documents. It told a bereaved customer
that she could claim a fare refund within 90 days after travel, although the operator's published policy allows no
refunds once a journey is made. A tribunal later held the operator to the chatbot's answer and ordered it to pay her
costs. How is the harm from the tribunal's ruling BEST classified?

- **A.** A harm to the organization, from complexity and scale across many interacting parts
- **B.** A harm to an individual, from the chatbot's misalignment with the customer's interests
- **C.** A harm to society, from deception that damages public trust in rail travel as a whole
- **D.** A harm to the organization, from the chatbot's misalignment with the operator's own policy

**Answer: D.**

- **A:** The operator does bear this harm, so the level is right. But nothing here spread through linked parts or
  repeated across thousands of decisions; one answer contradicted the owner's own policy, which is misalignment.
- **B:** The customer was misled, but the ruling gave her the refund and her costs. The harm the ruling creates falls
  on the operator, and the gap was between the chatbot's answer and the operator's policy, not the customer's
  interests.
- **C:** Society means harm to something everyone shares. One customer's case decided by a tribunal does not damage a
  shared good, and nothing shows that the chatbot set out to deceive anyone.
- **D:** Correct. The operator is held to the answer and pays costs, a harm to the organization. Its cause is
  misalignment: the chatbot gave an answer that contradicts its owner's own policy, pursuing something other than what
  the operator intends.

*Why:* Sort every harm two ways: who bears it (an individual, a group, the organization or society) and which kind of
risk produced it (misalignment, ethics and bias, or complexity and scale). Here the bearer is the operator, held to its
system's answer, and the cause is an output that contradicts the owner's own policy, the classic sign of misalignment.
Each distractor gets one dimension right and the other wrong, which is why the question needs both. NIST's framework
likewise shows harm to an organization beside harm to people and to ecosystems (Figure 1). Lesson 2.8.

**Question 70** (Domain IV · IV.C.2 · hard · case set 2, question 5 of 5 · Monitor, deployer)

The case (mock exam 1, questions 66 to 70):

> A household energy supplier in Sweden with 900,000 customers plans a chat assistant built on a software vendor's
> general-purpose model. Annika Lund, head of customer care, owns the project; Jonas Ek is the data protection officer.
>
> January. The vendor offers two ways to build the assistant: fine-tuning its model on four years of recorded calls
> between customers and agents, or retrieval from the supplier's tariff sheets and billing rules. Tariffs change every
> month.
>
> February. The vendor's draft contract gives 30 days' notice of each material update to its model, with time to test
> the update first, but lets the supplier end the contract only at the yearly renewal. The same month, the supplier
> agrees to sponsor a local football club.
>
> April. The assistant goes live for billing questions and hands difficult chats to 180 agents.
>
> June. The assistant gains a tool that sets up repayment plans for customers in arrears. It proposes a monthly amount
> from the debt over a fixed 12-month term, the customer accepts in the chat, and the plan applies at once. The
> supplier's vulnerable-customer policy requires a person to confirm that repayments suit the income of any customer
> who receives housing support.
>
> August. A debt-advice charity tells the supplier that several of its clients on low incomes have missed payments on
> plans the assistant set. The supplier's records show 310 plans set by the assistant since June for customers
> receiving housing support. The call center moves to a new building in Umeå.

Which measure, added to the supplier's monitoring, would BEST reveal this kind of harm in future?

- **A.** Missed payments on the assistant's plans, split by customer group, with an action level and an owner
- **B.** Missed payments on all the assistant's plans taken together, with an action level and an owner
- **C.** The share of plan chats that checked whether the customer gets housing support, with an action level and an
  owner
- **D.** Complaints about the assistant's plans from customers and advice charities, with an action level and an owner

**Answer: A.**

- **A:** Correct. The harm shows in what happens after a plan is set, and it falls on one group. Missed payments on the
  assistant's plans, split by group such as customers on housing support, show whether plans are affordable for the
  people at risk; the action level and owner make someone act when they are not.
- **B:** This watches the right outcome but averages it. If customers on housing support are a small share of all
  plans, their missed payments can rise sharply while the overall rate barely moves, so the group the harm falls on
  stays hidden.
- **C:** This tracks a step in the process, whether vulnerable customers are identified, not what happens to them
  afterwards. Customers can be identified correctly and still be set plans they cannot keep, so the measure can stay
  green while the harm goes on.
- **D:** Complaints did bring this harm to light, through a charity, but they arrive late and only from people who
  complain or have an adviser; many customers in arrears simply miss a payment. A complaint count cannot show how many
  plans fail.

*Why:* Monitoring must be able to see the way the system harms people, in the deployer's own population. The failure
here lies in an outcome that appears weeks after the chat, plans that customers cannot keep up with, and it falls on
one group. Every option carries an action level and an owner, so what decides is what each one measures: the outcome
or a step in the process, the group at risk or everyone at once, as it happens or once someone complains. Only missed
payments split by group reach the harm itself, where it falls. NIST asks for a system's behavior to be monitored in
production and for risks to be tracked from actual performance in the deployed context (MEASURE 2.4, MEASURE 3.1).
Cue: harm that shows in outcomes after the interaction and falls on one group. BEST: the measure that sees that
outcome for that group; an average, a process check and a complaint count each watch something nearby. Lesson 13.4.

## Video chapters

- `0:00` Opening
- `0:33` Before we start and four moves
- `1:14` Question 52: Drift past the action level
- `2:15` Question 58: One assessment offered as another
- `3:15` Question 11: Nothing crashed
- `4:25` Question 23: A plan above the line
- `5:30` Two habits so far
- `5:41` Question 40: Who drops out (EXCEPT)
- `6:54` Question 22: Its own model (Select 2)
- `8:03` Question 90: A chatbot's promise
- `9:18` Question 70: Plans nobody could keep
- `10:26` What the hardest share and the order
- `11:17` Summary and study note

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act) as amended by Regulation (EU) 2026/1744, consolidated text of 27 July 2026:
  Arts. 3(11), 18(1), 27(1) and 27(4), 43(2), 51(1)–(2), 52(1)–(5), 72, 73(1)–(2), 113 and Annex III point 5(b),
  http://publications.europa.eu/resource/celex/02024R1689-20260727
- Regulation (EU) 2026/1744 (the Digital Omnibus on AI), http://publications.europa.eu/resource/celex/32026R1744
- Directive (EU) 2024/2853 (Product Liability Directive), Arts. 2(1), 4(1), 4(4), 4(13) and 8(1)(a)–(c), and recital
  37, http://data.europa.eu/eli/dir/2024/2853/oj
- Regulation (EU) 2016/679 (GDPR), Arts. 4(12) and 35(1), http://data.europa.eu/eli/reg/2016/679/oj
- OECD (2024), Defining AI incidents and related terms, as stated on the AI Incidents and Hazards Monitor
  methodology page, https://oecd.ai/en/incidents-methodology
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), section 1.1 and Figure 1, and
  Tables 1–4 (GOVERN 4.3; MAP 5.1; MEASURE 2.4, 3.1; MANAGE 2.4, 4.1, 4.3),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
