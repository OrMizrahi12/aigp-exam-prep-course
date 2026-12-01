# Lesson 14.3 · Drill: fifteen scenarios, name the stage and the actor

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**The idea.** Fifteen exam-style questions written for this course, each a short scenario to place on the life cycle:
which stage is it at, and whose duty is it? Eight follow Larkfield Financial, the fictional lender that runs through
the course; seven are set at organizations invented for this note. Work each one the same way: find the newest event
in the story, which names the stage, then ask who acts, on whose system, which names the seat. Every option, right or
wrong, is explained below. Legal facts are stated as of November 2026.

## The drill on one screen

The ten stages, the cue that places a story on each, and the seat whose work mainly sits there.

| Stage | The cue | Seat |
|---|---|---|
| Plan | Whether to build at all: a use case, a business case, whether AI is the right tool | Developer |
| Design | How to build: requirements, architecture, the choice of model, before any training | Developer |
| Data | The data to train on: gathering, labels, fitness, and the right to use it | Developer |
| Build | Training and tuning, including settings chosen on validation data | Developer |
| Test | An independent check of a model or a new version before anyone relies on it | Developer |
| Release | The handover: the release gate, its documents and, for an EU high-risk system, the provider's duties before first use | Developer |
| Decide | A deployer's go or no-go on a system someone else built, including a new use, a new place of use or an announced update | Deployer |
| Deploy | Rollout under the approved plan: integration, training the people who use it, telling those it affects, however long it takes | Deployer |
| Monitor | Watching a system in use. The deployer watches its own use; the provider watches its system across every customer and acts on what it finds, withdrawal or recall included | Both |
| Retire | Switching off, suspending, rolling back or restricting to some places, even while a fix may bring the system back | Deployer |

**Who acts, on whose system, names the seat.** An organization that builds a system, even only for its own use, sits in
the developer's seat and, under the EU AI Act, is its provider. An organization that uses a system someone else built
sits in the deployer's seat, until it makes an unforeseen change that affects a high-risk system's compliance: then it
becomes that system's provider.

## The boundaries the drill tests

| Boundary | How to tell | Questions |
|---|---|---|
| Plan or Design | Is the use case still open (Plan), or accepted and the question is how to build (Design)? | 1, 2 |
| Data or Decide | Buying data to train on is Data, in the developer's seat; buying a system to use is Decide, in the deployer's | 4 |
| Build or Test | Tuning on validation data is training; Test begins with the locked test set | 3, 5 |
| Test or Release | Release reviews the test results and adds the handover documents | 6 |
| Deployer or provider | An unforeseen change to a high-risk system makes the deployer its provider | 7 |
| Decide or Monitor | An audit or review before a new use, or before an announced update arrives, is Decide | 8, 12 |
| Deploy or Monitor | Rollout the approved plan covers stays Deploy, however many weeks in | 9 |
| Monitor, deployer or provider | Checking its own use is the deployer's; pooling results across customers is the provider's | 10, 13 |
| A vendor's update | Announced before it takes effect: back to Decide. Unannounced and already affecting people: an incident at Monitor | 11, 12 |
| Withdrawal: Monitor or Retire | A provider that withdraws, disables or recalls its own system is at Monitor; a deployer that stops using a system, for any reason, is at Retire | 14, 15 |

## After the stage, the action

Once a story is placed, the exam tends to key the governance-ideal answer: **assess, involve, document, then act**,
within the actor's role. It has one exception: **when harm is happening now, contain it first**, and then the order
resumes with assessing. Question 11 is a reminder: customers were already affected, so the deployer handles the change
as an incident.

## Key terms

- **Stage cue**: a word or fact in a scenario that places it on a life-cycle stage without naming the stage, such as
  "before any training" (ahead of Release) or "after six months in use" (Monitor); the newest event in the story
  decides, and a loud word elsewhere (test, pilot, review, release) can be a decoy.
- **Seat** (developer's seat, deployer's seat): the course's word for the role an organization plays in a scenario:
  the developer's seat covers Plan to Release, the deployer's seat Decide to Retire; Monitor is examined from both, and
  one organization can hold both seats.
- **Provider**: under the EU AI Act, the party that develops an AI system or general-purpose AI model, or has one
  developed, and places it on the EU market or puts it into service under its own name or trademark, whether for
  payment or free of charge.
- **Deployer**: an organization or person that uses an AI system under its own authority in a professional capacity.
- **Putting into service**: supplying an AI system for first use directly to the deployer, or using it for one's own
  purposes, in the EU, for its intended purpose. So an organization that builds a system and uses it only in house is
  its provider as well as its deployer.
- **Substantial modification**: a change to an AI system after it is placed on the market or put into service that was
  not foreseen by the provider's conformity assessment and that affects its compliance or changes its intended
  purpose.
- **Post-market monitoring**: the provider's systematic collection and review of data on a system's performance after
  it is on the market, to detect problems and take corrective action. Each deployer monitors its own use.
- **Bias audit**: an independent evaluation of an automated tool's selection or scoring rates across demographic
  groups, required by some US local laws for tools used in hiring or promotion.
- **Decommissioning**: taking an AI system permanently out of use, safely, and settling what it leaves behind: its
  data, models and logs, its contracts, and the people and processes that relied on it, with the records kept.

## The trap

Most wrong options borrow a stage from a loud word that is not the newest event: a model already in use (Monitor) when
the work is on a version nobody relies on yet; "validation" (Test) when the validation data tunes the model; "audit"
(Monitor) when the audit is a condition of a use that has not started; a vendor's offer (Decide) when the organization
will build; six weeks of use (Monitor) when the work is approved rollout; a deadline (Decide) when today's act switches
the system off. Ask what happened last, and who did it, on whose system.

## The questions

**Question 1** (III.A.1 · medium · scenario · Plan, developer)

A hospital group in Finland is considering building its own machine learning model to predict which patients will miss
outpatient appointments. Nothing has been bought, no data has been gathered and no requirements are written. Its AI
governance head first asks the outpatient team for a business case, and whether automated text reminders alone would
solve the problem. Which life-cycle stage and actor BEST describe the governance head's request?

- **A.** Plan, with the hospital as developer, asking whether AI is the right tool
- **B.** Design, with the hospital as developer, setting requirements for the model it will build
- **C.** Data, with the hospital as developer, checking whether its records support the prediction
- **D.** Decide, with the hospital as deployer, weighing whether to adopt a system before use

**Answer: A.**

- **A:** The key. The hospital would build the model itself, so it acts as developer, and the first question is whether
  the problem needs AI and has a business case. That is the Plan stage: the use case, its objectives and whether AI is
  the right tool.
- **B:** Design sets requirements, architecture and thresholds once a use case is accepted. Here the use case is still
  open: the reminder alternative has not been ruled out, and no requirements are written.
- **C:** Data work gathers, labels and checks records and the right to use them. The stem says no data has been
  gathered, and the request is about whether to go ahead at all.
- **D:** Decide is a deployer's go or no-go on a system another party built. Nothing is being bought: the hospital is
  weighing whether to build its own model, which would make it the developer.

*The pattern:* Place a scenario by its newest event and by who acts, on whose system. Is considering, business case and
whether to use AI at all are Plan cues. The trap is Decide, which also asks whether to go ahead, but from the
deployer's seat, about a system that someone else built. Here the hospital would build the model, so the question sits
at Plan, in the developer's seat. The NIST AI Risk Management Framework begins risk management with planning and design
in the application context, and its MAP function asks first that intended purposes, context and expected benefits be
understood.

**Question 2** (III.A.3 · hard · scenario · Design, developer)

In Month 4, the proposal to retrain Larkfield Financial's in-house credit model on two more years of loan data has been
approved, and no training of version 4 has begun. Larkfield will also use the model in its own lending, and legal
requires a specific reason behind every automatic decline. The data science team weighs gradient-boosted trees against
a points scorecard and keeps the trees, provided their reasons pass a check by the validation team before release.
Which life-cycle stage and actor BEST describe the data science team's work?

- **A.** Plan, with Larkfield as developer, deciding whether the retraining should go ahead at all
- **B.** Design, with Larkfield as developer, choosing the kind of model it will build and train
- **C.** Data, with Larkfield as developer, judging which loan records the model may learn from
- **D.** Decide, with Larkfield as deployer, choosing the model that its own lending will rely on

**Answer: B.**

- **A:** Plan asks whether a use case should go ahead. The retraining proposal was already approved, so that question
  is settled; the work now is how to meet it.
- **B:** The key. Before any training, the team sets what the model must deliver, a specific reason behind every
  automatic decline as a pass mark, and chooses the kind of model that can meet it. Requirements and model choice for a
  system Larkfield builds itself are Design work in the developer's seat.
- **C:** Data work concerns the records and the right to use them. The team's choice here is between two kinds of
  model, judged against a legal requirement for reasons, which is a question about the model rather than the records.
- **D:** Larkfield will use the model in its own lending, which pulls toward Decide, yet Decide is a deployer's go on a
  finished system. Here Larkfield is choosing how to build the model, before any training, so it acts as developer.

*The pattern:* One organization can sit in both seats, so ask who acts, on whose system, at which moment. Larkfield
builds its own credit model and will also use it. Before any training, its data science team sets a requirement (a
specific reason behind every automatic decline, checked before release) and chooses the kind of model that can meet
it. Requirements, architecture and model choice are Design, in the developer's seat. The cue before any training
places the work ahead of Build, and the approval already given rules out Plan. The trap is Decide, the deployer's go
on a finished system, which Larkfield reaches only after release. The NIST AI Risk Management Framework describes
design tasks as setting out a system's concept, objectives, assumptions and requirements, and its Map function asks
for the methods a system will use, such as classifiers, to be defined.

**Question 3** (III.B.3 · medium · scenario · Build, developer)

In Month 5, the first draft of version 4 of Larkfield Financial's credit model scores far higher on its training data
than on its validation data. The data science team caps the depth of the model's trees, stops training once validation
results stop improving, chooses every setting on the validation data and keeps the test set locked for the final
check. Which life-cycle stage and actor BEST describe the team's work?

- **A.** Design, with Larkfield as developer, setting the model's architecture and its thresholds
- **B.** Data, with Larkfield as developer, reshaping the records the model learns from
- **C.** Build, with Larkfield as developer, training the model and tuning its settings
- **D.** Test, with Larkfield as developer, validating the model before it is released

**Answer: C.**

- **A:** Capping tree depth touches the model's structure, which sounds like design, yet it is a setting tuned during
  training against validation results. The design choices were made before training began.
- **B:** The records are unchanged: the team changes the model's depth, its stopping point and its settings. Reshaping
  or relabeling records would be Data work.
- **C:** The key. Fitting the model and tuning its settings, including on validation data, is training. The EU AI Act
  defines validation data as data that evaluates the trained system and tunes its non-learnable parameters, for
  example to prevent overfitting; the locked test set waits for Test.
- **D:** The word validation tempts, yet the validation data here tunes the model, and the test set stays locked, so the
  independent check of the Test stage has not begun.

*The pattern:* Words such as validation and testing can describe different stages. Tuning a model's settings on
validation data, capping its depth and stopping training early are part of building it, which is why the test set
stays locked until the final check at Test. The EU AI Act separates training data, which fits the learnable
parameters, validation data, which evaluates the trained system and tunes its non-learnable parameters, and testing
data, which gives an independent evaluation before the system is placed on the market or put into service.

**Question 4** (III.B.1 · hard · scenario · Data, developer)

A food processor in Spain wants automated inspection on its packing lines. A vendor offers either its ready-made
inspection system or, for a lower fee, the 40,000 labeled photos behind it. The processor's procurement team takes the
photos, because the processor's engineers will train their own model. Before signing, the team checks that the license
allows the photos to be used for training and that the labels match the processor's own defect types. Which
life-cycle stage and actor BEST describe this check?

- **A.** Data, with the processor as developer, checking the photos' license and their fit
- **B.** Build, with the processor as developer, preparing the training material for its model
- **C.** Test, with the processor as developer, checking whether the labels are accurate enough
- **D.** Decide, with the processor as deployer, evaluating a vendor's offer before buying it

**Answer: A.**

- **A:** The key. The processor will build its own model, so it is the developer, and checking that the license covers
  training and that the labels fit its defects is data governance: the right to use the data and its fitness for
  purpose, settled before training.
- **B:** Build is training and tuning the model. No training has started; whether the photos may be used, and whether
  they fit the processor's defects, is settled first, at Data.
- **C:** Testing checks a trained model's performance. No model exists yet, and matching labels to the processor's
  defect types is a question about the data's fitness before training.
- **D:** Procurement and a vendor point at Decide, yet Decide is a deployer's go on a system it will use. The processor
  is buying data to train its own model, which makes it a developer.

*The pattern:* Buying belongs to more than one stage. Buying a system you will use is Decide, in the deployer's seat;
buying data you will train on is Data, in the developer's seat. The cue is what is bought and who will build. The NIST
AI Risk Management Framework places gathering and cleaning data, and documenting a data set's characteristics, among
the tasks that come before model building.

**Question 5** (III.C.2 · medium · scenario · Test, developer)

In Month 16, version 4 of Larkfield Financial's credit model has been scoring loan applications for months. Larkfield
recalibrates it as the change plan in its technical documentation allows, so no new conformity assessment is needed.
The recalibrated version has not been used on any live application yet. Larkfield's model validation team runs it on
past applications held out from the recalibration and compares the results with version 4's release thresholds. Which
life-cycle stage and actor BEST describe the validation team's work?

- **A.** Build, with Larkfield as developer, recalibrating the model under its change plan
- **B.** Test, with Larkfield as developer, checking a new version before it goes into use
- **C.** Release, with Larkfield as developer, approving the version at the original release gate
- **D.** Monitor, with Larkfield as deployer, checking a model that has been in use for months

**Answer: B.**

- **A:** The recalibration itself is Build work, and it is done. The stem asks about the validation team's check of the
  result, which comes next.
- **B:** The key. The recalibrated version has not been used live yet, so measuring it on held-out applications against
  the release thresholds before use is Test, done by Larkfield's own validators on a model that Larkfield builds and
  provides.
- **C:** The release thresholds are the yardstick, yet the work described is measuring the new version on held-out
  applications. Any sign-off for use follows that check.
- **D:** Version 4 is in use, which makes Monitor tempting, yet the work is on a version nobody relies on yet.
  Monitoring watches a system in use; this check comes before use.

*The pattern:* A system in use can send one of its versions back to an earlier stage. Monitoring of version 4 led to a
recalibration, and the recalibrated version goes back through Test before anyone relies on it, even though no new
conformity assessment is needed because the change plan foresaw it. The cues are the held-out applications and a new
version not yet used live: the newest event is a check of something not yet in use. The trap is Monitor, chosen because the older version is
in use. The NIST AI Risk Management Framework treats test, evaluation, verification and validation as running
throughout the life cycle, and the EU AI Act treats a change foreseen in the initial conformity assessment, such as a
pre-determined change described in the technical documentation, as no substantial modification.

**Question 6** (III.C.1 · medium · scenario · Release, developer)

In Month 7, version 4 of Larkfield Financial's in-house credit model passes its release gate. The file holds the model
card, a conformity assessment by internal control, the EU declaration of conformity, CE marking, registration in the EU
database and instructions for use. Larkfield will use the model only for its own lending. Assume the EU AI Act's
high-risk rules apply. Which life-cycle stage and actor BEST describe this work?

- **A.** Test, with Larkfield as provider, showing that the model meets its accuracy requirements
- **B.** Release, with Larkfield as provider, completing the duties owed before the first use
- **C.** Decide, with Larkfield as deployer, judging whether to rely on the model in its lending
- **D.** Deploy, with Larkfield as deployer, putting the model to work in its lending decisions

**Answer: B.**

- **A:** Conformity assessment sounds like testing, yet the tests ended before the gate. The gate reviews their results
  and adds the documents and marks the law asks for before use.
- **B:** The key. Larkfield develops the system and puts it into service for its own use, so under the EU AI Act it is
  the provider, and the conformity assessment, declaration, CE marking, registration and instructions for use are
  provider duties before first use.
- **C:** Larkfield also uses the model, yet the documents listed are the provider's: proof that the product meets the
  requirements, and information for deployers. A deployer's own checks are a separate duty.
- **D:** Deployment is the rollout after the gate, here a shadow run and then use in lending. Passing the gate comes
  first, and it sits at Release.

*The pattern:* Release is the developer's handover: the gate, the model card and, for a high-risk system under the EU AI
Act, the conformity assessment, the EU declaration of conformity, CE marking, registration in the EU database and
instructions for use. An organization that builds a system and uses it only itself puts it into service, so it is the
provider as well as the deployer. As of November 2026, the Act's high-risk rules apply to credit scoring from
2 December 2027; Larkfield's story is set after that date.

**Question 7** (II.C.6 · hard · scenario · Build, developer)

A logistics firm in Poland has used a vendor's high-risk CV screener for a year, running it on its own servers under
license. Its engineers now retrain the screener's model on the firm's own hiring records. The change alters how the
system ranks applicants, was never foreseen in the vendor's conformity assessment, and leaves the vendor's evidence of
compliance no longer covering it. Assume the EU AI Act's high-risk rules apply. Which life-cycle stage and actor BEST
describe the retraining?

- **A.** Build, with the firm now the provider of the modified screener and its duties
- **B.** Decide, with the firm as deployer, choosing again whether to rely on a changed tool
- **C.** Deploy, with the firm as deployer, adapting the vendor's tool to its own hiring
- **D.** Monitor, with the vendor still its provider, maintaining a tool in use for a year

**Answer: A.**

- **A:** The key. Retraining a model is Build work, and an unforeseen change that affects a high-risk system's
  compliance is a substantial modification. Under the EU AI Act, a deployer that makes one becomes the provider of the
  modified system, with the provider's duties.
- **B:** An update announced by a vendor sends a deployer back to Decide. Here the firm changes the model itself, and
  its own change moves it into the provider's seat.
- **C:** Adapting a tool sounds like rollout, yet retraining the model changes the system itself. Deploy covers
  integration, staff training and telling people, with the system as supplied.
- **D:** A year of use pulls toward Monitor, yet the newest event is a retraining, which is building. Once the firm makes
  a substantial modification, the vendor is no longer the provider of that system.

*The pattern:* Two facts decide this item: what the firm is doing, retraining a model, which is Build, and whose system
it now is. Under the EU AI Act, a deployer that makes a substantial modification to a high-risk system is considered
its provider with the provider's duties, and the original provider is no longer the provider of that system. This
route carries no contractual opt-out, unlike the rebranding route. A CV screener used for recruitment is high-risk; as
of November 2026, those rules apply from 2 December 2027. The trap is to keep calling the firm a deployer because it
began as one.

**Question 8** (IV.B.1 · hard · scenario · Decide, deployer)

In Month 6, Larkfield Financial's screener from Sievewell has ranked candidates for EU jobs since the end of Month 5,
and HR asks to extend it to New York City hiring from Month 7. Larkfield's governance team turns down Sievewell's own
fairness summary as a substitute for the audit the city requires, and commissions an independent bias audit so that the
city's conditions are met before any New York City candidate is screened. Which life-cycle stage and actor BEST
describe the governance team's step?

- **A.** Test, with Sievewell as developer, proving the tool's fairness before the next release
- **B.** Release, with Sievewell as provider, handing over its own fairness test summary
- **C.** Decide, with Larkfield as deployer, meeting a condition for a new use
- **D.** Monitor, with Larkfield as deployer, auditing a tool already ranking EU applicants

**Answer: C.**

- **A:** Bias testing before release is the developer's work, and Sievewell offered its own summary. The city's rule
  puts the audit on the employer that uses the tool, and Larkfield commissions it.
- **B:** Sievewell's summary is the provider's handover, yet the governance team turned it down. The step in the stem
  is Larkfield's own audit, commissioned before the new use.
- **C:** The key. Under New York City's rule, an employer may use an automated employment decision tool only if it had
  an independent bias audit within one year of the use. Commissioning that audit before the first candidate is
  screened is part of Larkfield's go decision for the new use.
- **D:** The tool is in use for EU roles, and audit is a Monitor cue, yet this audit is a precondition for a use that
  has not started. Monitoring watches a use already under way.

*The pattern:* The same system can stand at different stages for different uses. New York City is a new place of use,
and the city's rule makes an independent bias audit within one year of use a condition of using the tool there,
together with a public summary of the results and notice to candidates. So the audit belongs to Decide, the deployer's
go, for that use. The cue word audit usually signals Monitor; here the timing, before any New York City candidate is
screened, decides. As of November 2026, the city has enforced the rule since 5 July 2023.

**Question 9** (IV.C.1 · medium · scenario · Deploy, deployer)

A hospital in Ireland rolled out a vendor's sepsis alert system on its first ward six weeks ago. Its rollout plan,
approved before go-live, adds one ward at a time with the same use. This week the hospital's IT team connects the
system to a second ward's patient records and trains that ward's nurses on how to respond to an alert, as the plan
sets out. Which life-cycle stage and actor BEST describe this week's work?

- **A.** Test, with the vendor as developer, checking the system works with the new ward's records
- **B.** Decide, with the hospital as deployer, approving a new ward as a new context of use
- **C.** Deploy, with the hospital as deployer, integrating the system and training the ward's nurses
- **D.** Monitor, with the hospital as deployer, operating a system that has run for six weeks

**Answer: C.**

- **A:** Checking that the system works with a ward's records is part of integration, and the hospital's own IT team,
  the deployer, does it. The vendor's testing came before release.
- **B:** The approved plan already covered adding wards one at a time with the same use, so the go decision was taken
  before go-live. Nothing about the use or its context changes.
- **C:** The key. Connecting the system to a ward's records and training the staff who use it are rollout work, done by
  the hospital as deployer under the approved plan. That is Deploy, however many weeks the rollout takes.
- **D:** Six weeks of use pull toward Monitor, yet the newest event is integration and training for a new ward, which is
  rollout. Monitoring watches results and incidents while the system runs.

*The pattern:* Deploy covers rollout: integrating the system, training the people who use it and telling those it
affects. It has no fixed length in weeks; a phased rollout stays at Deploy for each new site that the approved plan
covers. Decide would come back only if the use or its context changed beyond what was approved. The NIST AI Risk
Management Framework lists piloting, checking compatibility with legacy systems and managing organizational change
among deployment tasks.

**Question 10** (IV.C.3 · medium · scenario · Monitor, deployer)

In Month 14, Larkfield Financial runs its quarterly adverse-impact check of the hiring screener it bought from
Sievewell. Women applying for technology roles score at a ratio of 0.71, under Larkfield's 0.80 trigger, and CVs with a
gap of more than 12 months score 11 points lower on average. Larkfield logs the finding and sends both results to
Sievewell, asking for its analysis. Assume the EU AI Act's high-risk rules apply. Which life-cycle stage and actor BEST
describe Larkfield's work?

- **A.** Build, with Sievewell as developer, reworking the tool in light of the findings
- **B.** Test, with Sievewell as developer, measuring the tool's bias before its next release
- **C.** Decide, with Larkfield as deployer, choosing again whether to keep the tool at all
- **D.** Monitor, with Larkfield as deployer, checking its own use and informing the provider

**Answer: D.**

- **A:** A rework may follow, and it would be Sievewell's job, yet the stem asks about Larkfield's work: the check and
  the report to the provider.
- **B:** A bias check sounds like Test, yet this one runs on Larkfield's own use of a system already ranking applicants,
  and Larkfield runs it. Sievewell's testing before release is a separate duty.
- **C:** A finding can later lead to a new decision, yet the work described is the check and the report. Choosing again
  whether to keep the tool is not under way.
- **D:** The key. Larkfield, the deployer, monitors its own use of the screener and tells the provider what it found.
  Under the EU AI Act, deployers monitor operation on the basis of the instructions for use and, where relevant, inform
  the provider.

*The pattern:* A periodic check of a system in use is Monitor, even when it measures bias, a word that also belongs to
Test. The deployer monitors its own use and informs the provider, whose post-market monitoring then takes in what
deployers report; fixing the model stays the provider's job. As of November 2026, the EU duties for hiring systems
apply from 2 December 2027, and Larkfield's story is set after that date.

**Question 11** (IV.C.2 · hard · scenario · Monitor, deployer)

On day 2 of Month 8, Mirelle, the vendor of Larkfield Financial's face-match identity check, switches to a new matching
model without telling Larkfield. Failed matches of genuine customers rise from 1.9 percent to 3.4 percent overall and to
7.9 percent for customers aged 70 and over, so manual reviews and waiting times grow. Larkfield's monitoring flags the
change on day 9. Which life-cycle stage and actor BEST describe where Larkfield now stands?

- **A.** Decide, with Larkfield as deployer, reassessing the check because the vendor updated it
- **B.** Deploy, with Larkfield as deployer, adjusting its manual review team to the new model
- **C.** Monitor, with Larkfield as deployer, handling an issue its own monitoring has found
- **D.** Retire, with Larkfield as deployer, rolling the identity check back to the old model

**Answer: C.**

- **A:** An update announced in advance sends a deployer back to Decide before the switch. This one arrived without
  notice and was already affecting customers when found, so Larkfield deals with it as an issue in operation.
- **B:** Adjusting staff to a new model sounds like rollout, yet Larkfield rolled nothing out: the vendor changed the
  model inside a system already in use.
- **C:** The key. The identity check is in use, the change surfaced through Larkfield's own monitoring, and customers
  were already affected, so Larkfield works it as an incident at Monitor, as the deployer, and reports its figures to
  Mirelle.
- **D:** A rollback is Retire work, yet only Mirelle could roll back its own model, and it did so later, after
  negotiation. Larkfield has only just found the problem.

*The pattern:* The rule that a vendor's model update sends the deployer back to Decide applies when the deployer learns
of the update before it takes effect. When a vendor changes a model silently and the deployer finds it through its own
monitoring, people are already affected, and the deployer stands at Monitor: it handles the issue as an incident and
tells the provider what it found. The cue is the order of events: the change first, the discovery a week later. A
change-notice term in the contract is what would move the next update to Decide.

**Question 12** (IV.B.2 · hard · scenario · Decide, deployer)

A rail operator in Austria uses a vendor's model to route passenger complaints to the right team. As their contract
requires, the vendor gives 60 days' notice that a retrained model will replace the current one, and it sends new test
results with the notice. The operator schedules a review of the new model on a sample of its own complaints before the
switch date. Which life-cycle stage and actor BEST describe the operator's review?

- **A.** Release, with the vendor as developer, handing the retrained model to its customers
- **B.** Decide, with the operator as deployer, choosing whether to rely on the new model
- **C.** Deploy, with the operator as deployer, preparing its staff for the switch date
- **D.** Monitor, with the operator as deployer, watching a system it already uses every day

**Answer: B.**

- **A:** The notice and the test results are the vendor's handover, yet the stem asks about the operator's own review,
  which comes after the handover and before the switch.
- **B:** The key. A notified model change sends the deployer back to Decide: before the switch, the operator checks the
  vendor's results against its own complaints and chooses whether to rely on the new model.
- **C:** Preparing staff for the switch would be rollout, after a go. The review in the stem decides whether there will
  be a go for the new model at all.
- **D:** The current system is in use, and a vendor update is a Monitor cue, yet the new model has not arrived. The
  review decides whether to rely on it, which is a deployer's go.

*The pattern:* A vendor's model update is one of the clearest ways back to Decide: for the deployer, a changed model is a
new system to accept or refuse. Notice in the contract is what makes that possible, because the review can happen
before the switch. The cue is timing: the change has been announced and not yet made. Compare question 11, a silent
update found in monitoring, which is handled at Monitor because people are already affected.

**Question 13** (III.C.2 · medium · scenario · Monitor, developer)

A software company in Estonia sells a credit-scoring system to 40 credit unions across the EU, which use it to decide
on consumer loans. Each month the company pools the repayment outcomes the credit unions send back and compares them
with its predictions. It finds defaults running well above its predictions at three of them. Assume the EU AI Act's
high-risk rules apply. Which life-cycle stage and actor BEST describe the company's monthly work?

- **A.** Build, with the company as provider, preparing to retrain the system on new outcomes
- **B.** Test, with the company as provider, validating the system against held-out outcomes
- **C.** Deploy, with the credit unions as deployers, sending outcomes from their own use
- **D.** Monitor, with the company as provider, watching its system across all its customers

**Answer: D.**

- **A:** A retraining may follow, yet none has started. The work described is the monthly pooling and comparison of
  outcomes.
- **B:** Comparing predictions with outcomes resembles validation, yet these are outcomes from a system in use at 40
  customers, collected after release, which is monitoring.
- **C:** The credit unions send the data, yet the stem asks about the company's work. Sending outcomes from their use is
  part of their own monitoring, and their rollout is long past.
- **D:** The key. The company is the provider, and collecting and analyzing performance data that deployers provide,
  over the system's lifetime, is post-market monitoring: the developer's side of Monitor.

*The pattern:* Monitor is examined from both seats. The deployer monitors its own use; the provider monitors its system
across every customer, which the EU AI Act requires of providers of high-risk systems as post-market monitoring, using
data that deployers may provide. The cue is who pools the data: one company looking across 40 customers is the
provider. As of November 2026, the EU's high-risk rules for credit scoring apply from 2 December 2027.

**Question 14** (IV.C.7 · medium · scenario · Retire, deployer)

In Month 15, after its quarterly check found the hiring screener scoring women for technology roles well below
Larkfield Financial's fairness trigger, Larkfield's Executive Risk Committee switches the screener's ranking off at
every location and keeps only the tool's knock-out questions. Sievewell gets 90 days to fix the ranking, which may
return in the EU and the other US cities once Larkfield validates and approves the fix. For New York City roles,
Larkfield ends the ranking's use with no return planned. Which life-cycle stage and actor BEST describe ending the New
York City use?

- **A.** Monitor, with Sievewell in the developer's seat
- **B.** Decide, with Larkfield in the deployer's seat
- **C.** Monitor, with Larkfield in the deployer's seat
- **D.** Retire, with Larkfield in the deployer's seat

**Answer: D.**

- **A:** Sievewell, as provider, must answer the finding with a fix, and a provider acting on what monitoring found does
  Monitor work in the developer's seat. Yet Sievewell ends nothing here: Larkfield ends its own use of the ranking for
  New York City roles, so the act sits in the deployer's seat.
- **B:** The committee's choice and the 90-day deadline pull toward Decide, and a return in the other cities would need a
  fresh go after the fix. Yet Decide is the deployer's go or no-go before it relies on a system or a new use; the
  ranking already ran for New York City roles, and this act ends that use with no return planned.
- **C:** Larkfield's own check found the shortfall, and the EU AI Act places a deployer's duty to suspend a risky use in
  its paragraph on monitoring, so Monitor is tempting. Yet nothing is being watched or paused here: the New York City
  use ends with no return planned, and taking a system out of use is Retire.
- **D:** The key. Larkfield ends its own use of Sievewell's ranking for New York City roles, with no return planned.
  Taking a system out of use, everywhere or only in some places, is Retire, and a deployer acting on its own use sits in
  the deployer's seat.

*The pattern:* Retire is the deployer's stage for taking a system out of use: deactivating, suspending, rolling back,
restricting it to some places or ending it. Ending a use with no return planned is the plainest case, and the course's
rule reaches further: switching a system off is Retire even when a fix may bring it back, so the ranking paused in the
other cities while Sievewell works on its fix sits at Retire too. Two questions place the act: who acts, on whose
system, and what the act does. Larkfield acts on its own use of Sievewell's tool, so the seat is the deployer's; the act
ends that use, so the stage is Retire. The traps are Monitor, because the finding came from Larkfield's own check; the
provider's seat, because Sievewell must fix the tool; and Decide, because a committee chooses and a deadline is set. The
NIST AI Risk Management Framework asks for mechanisms to supersede, disengage or deactivate systems whose outcomes are
inconsistent with intended use.

**Question 15** (II.C.6 · hard · scenario · Monitor, developer)

A software vendor in Belgium sells an exam proctoring system to universities across the EU; it watches students during
online exams and flags suspected cheating, a high-risk use. Reviewing the flag data the universities send back each
term, the vendor finds that the system does not meet one of the EU AI Act's requirements. It withdraws the system from
the EU market until its engineers have fixed it, and tells every university using it what is wrong and when the
corrected version is due. Assume the Act's high-risk rules apply. Which life-cycle stage and actor BEST describe the
withdrawal?

- **A.** Build, with the vendor as provider, reworking the system to meet the requirement
- **B.** Release, with the vendor as provider, correcting a system it placed on the market
- **C.** Monitor, with the vendor as provider, taking corrective action on a system it has released
- **D.** Retire, with the vendor as provider, ending the system's working life for all its customers

**Answer: C.**

- **A:** The engineers' fix is rework the vendor still owes, yet the question asks about the withdrawal, which acts on
  the system as released while that fix is made.
- **B:** Placing on the market happened at Release. Withdrawing a system already on the market is work after the
  handover, not the handover itself.
- **C:** The key. A provider that considers a high-risk system it has placed on the market out of conformity must
  immediately bring it into conformity, withdraw, disable or recall it, and inform distributors and, where applicable,
  deployers. Found in the data its customers send back, and lasting while a fix is made, this is the developer's
  post-market work at Monitor.
- **D:** Withdraw sounds like Retire, yet the system's life is not ending: a corrected version is due, and the step
  answers what the vendor's own post-market data showed. Retire is the deployer's stage, reached by each university
  that stops using the system.

*The pattern:* Monitor is the one stage examined from both seats, and a provider's work on a system it has released
sits there, corrective action included. Under the EU AI Act, a provider's post-market monitoring collects and analyzes
data that deployers may provide, to check that the system keeps complying; a provider that considers its high-risk
system non-conforming must immediately take the necessary corrective action, which may be bringing it into conformity,
withdrawal, disabling or recall, and inform distributors and, where applicable, deployers, the authorized
representative and importers. The cues here: the finding came from data the universities send back, and the
withdrawal lasts while the system is fixed. Proctoring that detects prohibited behavior of students during tests is
high-risk under Annex III point 3(d); as of November 2026, those rules apply from 2 December 2027. One event, two
stages: Monitor for the provider, Retire for each university that stops using the system.

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), consolidated text of 27 July 2026, as amended by Regulation (EU) 2026/1744:
  Arts. 3(3), 3(11), 3(23), 3(29), 3(30), 3(32), 16, 20(1), 25(1)(b) and 25(2), 26(5), 43(4), 72(1) and (2), 113;
  Annex III points 3, 4 and 5; Annex IV point 2(f), https://publications.europa.eu/resource/celex/02024R1689-20260727
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0): Section 2 and Figure 2, Appendix A,
  MAP 1.1, MAP 2.1, MEASURE 2.4, MANAGE 2.4, 3.1 and 4.1, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- New York City Department of Consumer and Worker Protection, Automated Employment Decision Tools (Local Law 144 of
  2021), https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page

*Indicator numbers are this course's. Questions are original exam-style questions written for this course; Larkfield
Financial, Sievewell and Mirelle are fictional.*
