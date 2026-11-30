# Lesson 9.8 · Clinic: design and build scenarios

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Eight exam-style questions written for this course, on Section 9: governing an AI system's design and
build from the developer's seat (Domain III, competency III.A). The questions run along the life cycle, from the
use-case sheet at Plan, through the Design choices (impact assessment, oversight, change rules, risk treatment), into
Build and Test, to the record that proves it all at Release. Two are set at Larkfield Financial, the course's fictional
company; the others at organizations invented for this note. Each is worked with the same four moves, and every
option, right or wrong, is explained below. Legal facts are stated as of November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Stage | What is the story's newest event, and so where is the system on the life cycle? | A step that belongs to an earlier or a later stage |
| 2 · Seat | Who acts, on whose system? Here it is always the developer, the team that designs or builds | Duties pinned on users, deployers or the wrong person inside the developer |
| 3 · Qualifier | Which capitalized word decides: FIRST, BEST, EXCEPT, Select 3? | Good steps in the wrong order; real measures that answer a different question |
| 4 · Eliminate | Is the option a good action at the wrong moment, or in the wrong hands? | Each wrong option, one misplaced action at a time |

## Where each question sits

| Question | Stage | Competency point | The pattern |
|---|---|---|---|
| 1 · Parcel company | Plan | Use case (III.A.1) | The purpose names the decision the output feeds, not just a score |
| 2 · Health insurer | Design | Impact assessment (III.A.2) | An assessment is judged by who it hears, who signs it and what reopens it |
| 3 · Employment agency | Design | Human oversight (III.A.3) | Oversight follows the harm: few, serious, hard-to-undo cases put a person in the loop |
| 4 · Larkfield, self-retraining | Design | Operational controls (III.A.3) | Later changes are planned in design, within bounds, or go back through the gate |
| 5 · Korean lender | Design | Risk treatment (III.A.4) | Transfer moves the cost; the harm to people stays |
| 6 · Larkfield, a new input | Build | Impact assessment (III.A.2) | A change after the assessment sends it back before the change is used |
| 7 · University | Test | Residual risk (III.A.4) | Residual risk is still a risk: accepted on purpose, at the right level, and watched |
| 8 · Software company | Release | Documentation (III.A.5) | Only a record written at the time proves when and why |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop or roll back, within your role),
and then the order resumes with assessing. Nothing in this clinic was harming anyone yet, so the order held in every
question: design is where the cheapest fixes live, because nobody has been affected.

## Key terms

- **Use case:** a specific business purpose for which an AI system is or would be used, in a defined context and with
  defined users and affected people.
- **Intended purpose:** the use for which the provider designs an AI system, including its context and conditions, as
  stated in its instructions, documentation and promotional material.
- **Human in the loop:** an oversight design in which a person must review or approve each output before it takes
  effect.
- **Risk mitigation hierarchy:** an ordered set of responses to risk, preferring to avoid a risk, then to reduce it,
  then to transfer or share it, and only then to accept what remains.
- **Residual risk:** the risk that remains after mitigation measures are applied.
- **Design record:** the developer's running account of an AI system's design and build: each decision with its
  reasons and assumptions, the options rejected, and who decided and when, written as the decision is made and kept
  current by a named keeper.
- **Change plan:** the part of a system's design and technical documentation that sets in advance which changes the
  system may undergo after release (a recalibration within set bounds, for example), how each is validated and logged,
  and what sends any other change back through the release gate.
- **Qualifier, negative stem, select-N item:** the word that decides between defensible options (FIRST, BEST); a stem
  that asks for the option that does not fit (EXCEPT); a question that states how many options to choose and gives
  credit only for exactly the right set.

## The trap

Most wrong options in this clinic are good actions in the wrong place: a legal check before anyone knows what the data
is for, a bias test asked to do an assessment's job, an appeal standing in for a person in the loop, an indemnity
standing in for a control, a signature from the person whose launch depends on it, a statement written after the fact.
Ask when the action belongs and whose it is, and the option falls.

## The questions

**Question 1** (III.A.1 · hard · scenario · Plan, developer)

A parcel delivery company wants a model that predicts which of its 6,000 drivers will resign within 90 days. Its draft
use-case sheet lists the problem (driver turnover costing EUR 9 million a year), the intended purpose (score each
driver's chance of resigning), the users (depot managers), the success measure (85% accuracy) and why AI is needed
(nobody can review 6,000 drivers by hand). No data has been collected yet. Which gap in the sheet should the AI
governance lead close FIRST?

- **A.** Confirm that drivers' HR records may lawfully be used to predict resignations
- **B.** State what a manager does with a high score, and which drivers it affects
- **C.** Swap the accuracy target for a measure with a baseline taken from today's data
- **D.** Scope an impact assessment of the scores on drivers before training is planned

**Answer: B.**

- **A:** A real check, but it comes second. Whether the HR records may be used depends on the purpose they will serve,
  and the sheet's purpose names only a score. There is nothing yet to test the use against; once the decision the
  score feeds is stated, the legal check can be run on it.
- **B:** The key. The intended purpose stops at the output. Until the sheet says what a manager does with a high score
  (a retention offer, a schedule change, a dismissal) and which drivers that reaches, the legal check, the success
  measure and the impact assessment have nothing to be judged against. FIRST picks the gap the others depend on.
- **C:** A real gap: 85% accuracy has no baseline, and it measures the prediction rather than the result the business
  wants. The right measure (fewer resignations, say) depends on what the score is used for, so it can be set only
  after the decision is stated.
- **D:** An impact assessment belongs at Design, and its harms depend on the use: a score that triggers a retention
  offer and one that feeds a dismissal touch drivers very differently. Scoping it before the use is stated would
  assess a guess.

*The pattern:* A use-case sheet is filled in at the Plan stage, before any data or model, by the business with the team
that will build the system. Its intended purpose has to name the decision the output feeds and the people it reaches,
because every later step is judged against it: whether the data may be used, what counts as success, which impacts to
assess. A purpose that names only a prediction or a ranking is the gap to close first. Under FIRST, several real gaps
compete; pick the one the others depend on. NIST's AI Risk Management Framework asks for a system's intended purposes,
users and potential impacts to be understood and documented (MAP 1.1). Lesson 9.2.

**Question 2** (III.A.2 · hard · scenario · select 3 · Design, developer)

A health insurer is designing a model that flags claims for fraud review before payment, and training starts next
month. A reviewer goes through the draft AI impact assessment, written by the claims product team, and notes five
findings. Which THREE findings must be fixed before training starts? Select 3.

- **A.** It names one affected group, 'policyholders', and nobody consulted outside the team
- **B.** It reports no accuracy or error rates by group for the model it describes
- **C.** It has the residual risk accepted by the product manager who owns the launch date
- **D.** It was drafted by the insurer's own staff rather than by an outside assessor
- **E.** It treats the assessment as final once the model passes its release tests

**Answer: A, C and E.**

- **A:** Must be fixed. Policyholders are not one group: people with chronic illnesses, older customers and people who
  claim through a relative can be hit differently by a fraud flag, and nobody outside the team has been heard. The
  harms list stays a guess until the groups are named and heard, or represented.
- **B:** Can wait. Error rates by group can exist only once a model is trained. Before training, the assessment names
  the groups and the tests to run; the Test stage produces the results, and the assessment is then updated with them.
  Holding training for results that need training is circular.
- **C:** Must be fixed. Accepting residual risk decides how much harm the insurer will carry, so it sits with an owner
  senior enough and independent of the launch, at the level the insurer's risk rules set. A product manager whose date
  depends on the signature is the wrong person to give it.
- **D:** Can stay. An impact assessment is the organization's own work. ISO/IEC 42005 offers guidance on assessing an
  AI system's impacts on individuals, groups and society; what makes an assessment sound is who was heard, who reviews
  it and who signs, so drafting by the product team is no defect in itself.
- **E:** Must be fixed. An assessment with no trigger to reopen it goes stale as soon as the model, its data or its use
  changes. It needs named triggers (each stage gate, a material change such as a retraining, an incident, a monitoring
  threshold crossed), so passing release tests cannot end it.

*The pattern:* Review an impact assessment the way it will be relied on: who it covers and hears, who accepts what
remains, and what sends it back. Three findings break those tests (one undivided group with nobody heard; residual
risk accepted by the person whose launch depends on it; no trigger to reassess), so they block training. Two findings
sound like gaps and are not: results by group come from testing, after training, and nothing requires an outside
author. A select-N item gives no partial credit, so judge each finding on its own. NIST's AI Risk Management Framework
asks for each impact's likelihood and magnitude to be documented using feedback from outside the team (MAP 5.1) and
for executive leadership to take responsibility for decisions about AI risks (GOVERN 2.3). Lesson 9.3.

**Question 3** (III.A.3 · medium · scenario · Design, developer)

A public employment agency is designing a model that decides when a jobseeker's benefit is paused for missed
appointments. It expects about 40 pauses a week. Each pause takes effect the same day, and a missed payment can mean
missed rent before any appeal is heard. The draft oversight plan has a monthly committee that reviews pause statistics
and can switch the model off. Which change to the oversight design is BEST?

- **A.** A caseworker who can overrule the model approves each pause before it takes effect
- **B.** The committee reviews the pause statistics every week instead of every month
- **C.** Each paused jobseeker gets a notice with a fast route to appeal the pause
- **D.** An alert warns staff whenever the weekly pause rate rises above its usual range

**Answer: A.**

- **A:** The key. Few cases, serious harm and effects that are hard to undo call for a person in the loop: someone with
  the authority, time and information to overrule each pause before it applies. Forty a week is a volume people can
  review properly, so the check can be real rather than a rubber stamp.
- **B:** A weekly review is still oversight over the loop, looking at totals. It can spot a pattern sooner, yet each
  wrongful pause has already cut someone's benefit by the time the committee meets; it changes how often the aggregate
  is checked, and nobody checks the individual case.
- **C:** A notice and an appeal route are needed anyway, but they act after the pause has taken effect. Review on
  request suits many reversible decisions; here the harm, missed rent, can land before any appeal is heard, so it
  cannot be the main safeguard.
- **D:** An alert on the weekly rate puts a person on the loop, watching an aggregate. It can catch a broken model, but
  it says nothing about whether one jobseeker's pause is wrong, and that pause has already applied.

*The pattern:* Match the form of oversight to the decision's impact, volume and reversibility. A person in the loop
approves each output before it takes effect: right for few, serious, hard-to-undo decisions. A person on the loop
watches and can step in: right for many reversible ones, usually with a review on request. Someone always sits over
the loop, setting the rules and able to switch the system off. Here the committee is already over the loop, and an
alert or a weekly review would sit on it; each pause bites the same day, so a caseworker with real power to overrule
belongs in the loop. The EU AI Act asks that oversight measures be commensurate with the risks, level of autonomy and
context of use (Art. 14(3)), and NIST's framework asks for human oversight processes to be defined, assessed and
documented (MAP 3.5). Lesson 9.5.

**Question 4** (III.A.3 · hard · scenario · Design, developer · Larkfield, Month 4)

Suppose that in Month 4, Yuki Tanabe-Ross's data science team proposes that version 4 of Larkfield Financial's credit
model retrain itself each month after release, on newly observed repayments, so that it never drifts. Larkfield will
put the model into service in the EU as its provider. What is the BEST response from the design review?

- **A.** Approve it, since retraining keeps it current and monitoring will catch problems
- **B.** Reject it, and fix version 4's parameters at release until the annual model review
- **C.** Allow only changes set now in a change plan, with bounds, validation and logging
- **D.** Approve it, provided each credit team is told about every update after it is made

**Answer: C.**

- **A:** Monitoring finds drift after it has happened, and a model that retrains itself on repayments from the people
  it approved can deepen its own feedback loop between checks. An unplanned change can also leave the system's
  conformity assessment behind. Automatic retraining needs limits set in design before anyone relies on a later check.
- **B:** Freezing the model ignores that applicants and markets move: Larkfield's design ties drift to triggers that
  send the model back to the Data stage. Changes are expected; the design's job is to say which ones are allowed and
  how each is checked.
- **C:** The key. How a system may change after release is a design decision: write down now which changes are allowed
  (a recalibration within set bounds, say), how each is validated and logged, and send anything else back through the
  release gate. Under the EU AI Act, a change pre-determined at the initial conformity assessment is not a substantial
  modification.
- **D:** Telling the credit teams is information after the fact; it neither limits what changes nor checks it.
  Larkfield is the provider, so the change rules are its own design duty, and users who only hear about an update
  cannot validate it.

*The pattern:* How a system may change after release is settled at Design, by the developer, and written into its
documentation before the first release. As of November 2026, the EU AI Act's high-risk rules apply to credit scoring
from 2 December 2027, and Larkfield's story is set after that date. Changes the provider pre-determines at the initial
conformity assessment and describes in the technical documentation (Annex IV point 2(f)) are not a substantial
modification (Art. 43(4)); an unplanned change that affects compliance is one (Art. 3(23)) and needs a new conformity
assessment. A system that keeps learning must also be built to reduce biased feedback loops (Art. 15(4)). So the best
response defines the allowed changes, their bounds and their checks now, as an operational control. Lesson 9.5.

**Question 5** (III.A.4 · medium · scenario · negative stem · Design, developer)

An online lender in South Korea is designing a credit model that uses a telecom company's bill-payment records. If the
supplier changes its data format without warning, applicants could be wrongly declined. The team plans four treatments
for this risk. Each treatment below lowers the harm to applicants EXCEPT:

- **A.** A contract term requiring 30 days' notice before the supplier changes its data
- **B.** Monitoring of incoming data, with an action level that pauses automatic declines
- **C.** A simpler fallback model, kept ready, that scores applicants without that data
- **D.** An indemnity making the supplier repay the lender's losses from a bad change

**Answer: D.**

- **A:** Belongs: notice before a change lets the lender adjust its pipeline first, so it lowers the likelihood that
  changed data reaches a decision unnoticed. A contract term can reduce a risk as well as move its cost.
- **B:** Belongs: monitoring with an action level catches changed data and stops automatic declines while it is fixed,
  so fewer applicants are harmed, and for less time. It lowers the severity of the harm.
- **C:** Belongs: a fallback model that does not need the supplier's data keeps decisions running in a safe state when
  that data goes bad, so it lowers how badly applicants are affected.
- **D:** The exception. An indemnity moves the lender's financial loss to the supplier, which is risk transfer: the
  wrongly declined applicants are still declined. Transfer changes who pays, while the harm to people and the lender's
  own duties stay where they were.

*The pattern:* The risk mitigation hierarchy treats a risk in order: avoid it, reduce its likelihood or severity,
transfer or share it, and accept what remains on purpose. A negative stem asks for the one that does not belong, so
find the three that do first: notice of changes, monitoring with an action level and a fallback model each lower the
harm to applicants. An indemnity is a useful clause, yet it only moves the lender's cost. NIST's framework lists
mitigating, transferring, avoiding and accepting as risk responses (MANAGE 1.3), and the EU AI Act asks high-risk
providers to design risks out first, then add mitigation and control measures, then inform deployers (Art. 9(5)).
Lesson 9.6.

**Question 6** (III.A.2 · hard · scenario · Build, developer · Larkfield, Month 5)

Suppose that in Month 5, while version 4 of Larkfield Financial's credit model is being trained, Yuki Tanabe-Ross's
team adds an input computed from the open-banking data: whether an applicant's rent left the connected account on
time each month. The team says nothing more is needed, because the Month 4 impact assessment, whose residual risk the
Executive Risk Committee accepted, already covers the open-banking data. The next stage gate is the release gate in
Month 7. What should happen FIRST?

- **A.** Reassess what the new input changes for applicants, before training relies on it
- **B.** Log the input in the design record, as the assessment already covers that data
- **C.** Take the input to the Executive Risk Committee for a new residual-risk sign-off
- **D.** Let the Month 6 bias test check the input for age effects, then update the assessment

**Answer: A.**

- **A:** The key. The assessment covered the open-banking data as a source; an input built from it changes what the
  model learns and whom it can mark down, since only applicants who connect an account have it and rent payments can
  stand in for traits such as age. That is a material change, one of Larkfield's reassessment triggers, so the
  sections it touches are reassessed before training relies on it.
- **B:** Recording the input is needed, and the team's reasoning tempts: the data source was assessed. But an
  assessment judges what the system does with data, not only where the data comes from. A new input from the same
  data can shift who is scored lower, so logging it alone lets a material change through unassessed.
- **C:** The Executive Risk Committee is the right body for a Tier 1 residual risk, which is why this tempts. But it
  needs an updated assessment to decide on: signing first would accept a risk nobody has yet described. The sign-off
  follows the reassessment; it does not replace it.
- **D:** The Month 6 bias test is a real check, but it measures results after the input has shaped the model, and
  only for age. Testing comes after assessing: the assessment decides whether the input belongs at all, and which
  tests it needs.

*The pattern:* An impact assessment is kept current by named triggers: each stage gate, a material change, an
incident, a monitoring threshold crossed. Whether a change is material depends on what it does to the system, not on
whether its data source was assessed before: a new input changes what the model learns and whom it can affect, so the
assessment goes back before the change is relied on. The cue is the team's own claim that the source is already
covered. This is the Build stage, in the developer's seat. Under FIRST, order decides among steps a good team would
take: reassess first; the tests it calls for and the sign-off at the tier's level follow from it, and neither can
stand in for it; logging alone skips the assessment. NIST's framework
says Map is applied again as context, capabilities, risks and potential impacts evolve (section 5.2), and asks for
each impact's likelihood and magnitude to be documented (MAP 5.1). Lesson 9.3.

**Question 7** (III.A.4 · medium · scenario · Test, developer)

A university's data team is building a model that ranks applications for a scholarship. Testing found that applicants
from rural schools ranked lower, and reweighting the training data brought the gap back inside the threshold set at
design. The team now proposes taking the entry off the risk register, because the risk is fixed. What is the BEST
response?

- **A.** Agree, since the gap now sits inside the threshold the design set for it
- **B.** Keep what remains on the register, accepted at the right level, with retest triggers
- **C.** Keep the entry, and let the data team accept what remains, since it built the fix
- **D.** Hold the release until another round of reweighting removes the gap altogether

**Answer: B.**

- **A:** Inside the threshold means smaller, and a smaller risk is still a risk: it can come back after the next
  retraining or as applicants change. Taking the entry off loses its owner and its review, which is the trap of
  treating residual risk as gone.
- **B:** The key. What remains after treatment stays on the register with its residual rating and an owner, is
  accepted on purpose by the level the university's risk rules name, and carries triggers to test again, such as each
  retraining or a change in who applies.
- **C:** The team that built the fix is the wrong one to accept what is left: acceptance decides how much harm the
  institution will carry, so it sits with an owner senior enough and independent of the work.
- **D:** Waiting for a gap of zero is an extreme no reweighting or test can promise, and the design already set the
  level at which a gap is acceptable. Proportionate treatment accepts the residual on purpose and keeps watching it.

*The pattern:* Treatment moves a risk down; it seldom removes it. The residual risk is documented, accepted on purpose
by someone with the authority to carry it, and reviewed when something changes. Watch for options that delete a risk
because a test passed, that let the builders sign for their own work, or that wait for perfection. NIST's framework
asks for negative residual risks to be documented (MANAGE 1.4), and the EU AI Act asks a high-risk provider to keep
each residual risk at a level judged acceptable, inside a risk management process that is run and reviewed across the
life cycle (Art. 9(1), (2) and (5)). Lesson 9.6.

**Question 8** (III.A.5 · hard · scenario · Release, developer)

A software company is about to release a tenant-screening model that it sells to letting agents. An auditor asks how
and when the team decided to drop applicants' postcodes as an input, and on what grounds. Which evidence BEST answers
the auditor?

- **A.** The model card, which lists the released model's inputs and its known limits
- **B.** The pipeline's run settings, showing postcodes absent from the first training run
- **C.** A statement signed now by the team lead, setting out why postcodes were dropped
- **D.** The design record's dated entry for that choice, its reasons and the alternatives

**Answer: D.**

- **A:** The model card summarizes what shipped for the people who use the model: its inputs, performance and limits.
  It shows that postcodes are not an input, yet says nothing about when or why that was decided.
- **B:** Pipeline settings and run logs prove when postcodes left the data, which answers half the question. They hold
  no reasons, so the auditor still cannot see the grounds for the choice.
- **C:** A statement written now gives reasons from memory, after the fact; a signature dates the statement, and the
  decision stays undated. It cannot show that the reasons came before the choice.
- **D:** The key. An entry written as the decision was made gives the date, who decided, the reasons and the options
  set aside, which answers how and when, and on what grounds. Only a record kept at the time can prove both the timing
  and the reasons.

*The pattern:* A design record exists so that later readers (validators, auditors, authorities, the next team to
retrain) can see what was decided, why, what was rejected, and who decided when, written at the time. Each other record
answers part of an auditor's question: the model card shows the result, run logs prove timing, and a statement written
later supplies reasons nobody can date. For a high-risk system in the EU, the technical documentation must describe
the key design choices with their rationale and assumptions (Annex IV point 2(b)), and NIST's framework asks teams to
document the risks and potential impacts of the AI they design and develop (GOVERN 4.2). Lesson 9.7.

## Video chapters

| Time | Chapter |
|---|---|
| 0:00 | Opening |
| 0:38 | Where we are and four moves |
| 1:10 | Question 1: Use-case sheet gap |
| 2:11 | Question 2: Draft impact assessment (Select 3) |
| 3:10 | Question 3: Human oversight design |
| 4:09 | Question 4: Self-retraining and change plan |
| 5:23 | Four questions in: patterns so far |
| 5:41 | Question 5: Risk treatment (EXCEPT) |
| 6:30 | Question 6: New input during training |
| 7:33 | Question 7: Residual risk after reweighting |
| 8:29 | Question 8: Design record evidence |
| 9:18 | All eight patterns and the order |
| 9:48 | Summary and Section 9 recap |

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(23), 9(1), (2) and (5), 14(1)-(4), 15(4), 43(4), 113(c), and Annex IV
  points 2(b) and 2(f), as amended by Regulation (EU) 2026/1744, http://data.europa.eu/eli/reg/2024/1689/oj
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), section 5.2 and Tables 1-4 (GOVERN
  2.3, GOVERN 4.2, MAP 1.1, MAP 3.5, MAP 5.1, MAP 5.2, MANAGE 1.3, MANAGE 1.4),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- ISO/IEC 42005:2025, Information technology, Artificial intelligence, AI system impact assessment (catalogue page),
  https://www.iso.org/standard/42005

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
