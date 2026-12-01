# Lesson 11.9 · Clinic: two Domain III case-study sets

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Facts checked 28 November 2026.*

**The idea.** Two case-study sets written for this course, nine exam-style questions in all, closing Domain III: the
developer's work from design to monitoring. Case one follows a food delivery platform building a model to rank its own
couriers, from design to testing (questions 1 to 4). Case two follows a software company whose system checks
documents for housing-benefit agencies, from its release into its sixth month of use (questions 5 to 9). Both
organizations are invented for this note. The exam sets questions like these: one longer story, then several questions
on it, each turning on a fact in the story. Every option, right or wrong, is explained below. Legal facts are stated as
of November 2026.

## How to work a case set

**Read the story once, before the first question.** Mark the facts a question could turn on: who is paid how, what a
measure is measured against, what changed and when, who checks what, who decides. Notice the details that decide
nothing (a new color scheme, an office move): case studies carry them on purpose. Then give each question the four
moves.

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Stage | Which month or event does the question point to, and so where is the system on the life cycle? | A step that belongs to an earlier or a later stage |
| 2 · Seat | Who acts, on whose system? Here it is always the developer (the provider, in EU AI Act terms), which keeps its system in view after release | Duties pinned on the wrong party, such as an explanation the deployer owes, demanded of the provider |
| 3 · Qualifier | Which capitalized word decides: MOST serious, MAIN, MOST directly, BEST, NOT, MOST likely, Select 3? | Real concerns ranked too high; true statements that answer a different question |
| 4 · Eliminate | Which fact in the story rules each option out? | Each wrong option, one misconception at a time |

## Where each question sits

| Question | Stage | Competency point | The pattern |
|---|---|---|---|
| 1 · The outcome the model will learn | Design | Design and build (III.A.3) | Check what an outcome measures before training on it |
| 2 · The impact assessment's main gap | Design | Impact assessment (III.A.2) | Rate a harm from where the affected person stands |
| 3 · The delivery records | Data | Data governance (III.B.1) | May we use it, then does it fit? Fit includes what each record means |
| 4 · The couriers' question | Test | Training and testing, explainability (III.B.3) | Match the explanation to the question people ask |
| 5 · The release gate | Release | Readiness and release (III.C.1) | Release as far as the evidence goes |
| 6 · A new kind of input | Monitor | Monitoring and maintenance (III.C.2) | A change upstream is a trigger for a check now |
| 7 · No harm done | Monitor | Incidents (III.C.4) | Log a near miss; find the cause before the fix |
| 8 · One receipt, two scans | Monitor | Why incidents arise (III.C.5) | One input with two answers points at weak robustness |
| 9 · Reasons for every claimant | Monitor | Public disclosures (III.C.6) | Equip the deployer, which decides, to explain |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop, route to people or roll back,
within your role, keeping the evidence), and then the order resumes with assessing. Several wrong options in these sets
act before assessing: listing untested inputs as supported in the instructions for use (question 6),
retraining before the cause of a failure is known (question 7). None of the nine stories has harm running at that moment, so none calls for
containment first.

## Key terms

- **Validity:** confirmation, backed by objective evidence, that a system meets the requirements of its specific
  intended use. An outcome that mixes in factors the person ranked does not control cannot be valid for ranking them.
- **AI impact assessment:** an assessment of an AI system's possible positive and negative effects on individuals,
  groups, the organization and society, with the measures to address them.
- **Residual risk:** the risk that remains after mitigation measures are applied, accepted by whoever the
  organization's own rules name.
- **Fit for purpose (data) · data integrity:** data relevant, representative and of sufficient quality and quantity for
  the purpose and population a model will serve; data staying complete, consistent and unchanged from its source,
  except through recorded, authorized processing.
- **Global explanation · feature attribution · counterfactual explanation:** an explanation of a model's behavior
  across all its inputs; an estimate of how much each input contributed to one output; a local explanation that states
  the smallest change to an input that would have produced a different output (NIST IR 8312, section 6.2.1).
- **Release criteria · conditional release:** measurable conditions a system must meet to be released, fixed before
  testing; a go decision with limits, each with an owner, a deadline and a consequence, which never replaces a failed
  or untested criterion.
- **Post-market monitoring:** the provider's systematic collection and review of data on a system's performance after
  it is on the market, to detect problems and take corrective action.
- **Near miss:** an event that could have caused harm but was stopped before it did; logged as an incident.
- **Robustness · brittleness:** a system's ability to keep performing acceptably when inputs or conditions differ from
  those it was trained on; a model's tendency to perform well on inputs like its training data and to fail sharply on
  inputs just outside them.
- **Instructions for use:** the information a provider gives deployers about a high-risk system's intended purpose,
  performance, limits, oversight measures and maintenance.

## The trap

Most wrong options in these sets are true statements aimed at the wrong target: a real concern that can be fixed later
(questions 1 and 3), a section that is sound (question 2), a useful explanation that answers a different question
(question 4), a safeguard that already exists (question 5), a step outside the actor's role (question 9). Each one
falls to a fact in the story. That is why the reading comes first: the qualifier tells you what to look for, and the
story tells you which option the facts support.

## Case study 1 · A delivery platform (questions 1 to 4)

A food delivery platform in Italy pays its 9,000 self-employed couriers per delivery. Couriers book the next week's
shifts every Monday. Evening shifts carry most orders and are usually full within 20 minutes.

February. The head of operations proposes a model that ranks couriers each week, so that the top fifth can book an
hour before everyone else. It will learn each courier's share of late deliveries, those arriving more than ten minutes
after the time the app showed at checkout, worked out from the restaurant's usual preparation time and the distance.

March. Before any training, the team drafts the impact assessment. It names couriers, customers and restaurants as
affected and records a meeting with a couriers' association. It rates the harm of a low rank as minor, since every
courier can still book any shift that is left. The risk committee will accept the residual risk, and the assessment
is reviewed at each stage gate, after any incident or material change, and every six months.

April. The team gathers 12 months of delivery records, which the courier contract and the privacy notice both name for
this ranking. In January, a new app version moved the moment a delivery counts as complete from the customer's
confirmation in the app to the courier's tap on arrival. It also gave the app a new color scheme.

June. During validation, couriers learn they will see their rank with a short reason. In the association's survey, the
question they asked most was what they would have to do differently to reach the top fifth.

**The facts that matter:** paid per delivery; evening shifts full in 20 minutes; lateness measured against a time the
app works out; a low rank rated minor; the January change to when a delivery counts as complete; the couriers'
question in June. The new color scheme decides nothing.

**Question 1** (III.A.3 · hard · case set · Design, developer)

In the February proposal, the model will learn to predict each courier's share of late deliveries. Which concern about
that outcome is MOST serious?

- **A.** A delivery ten minutes late counts the same as one that is an hour late
- **B.** Part of a delay can start in the kitchen or in the app's own estimate
- **C.** Couriers who make few deliveries will have late shares that swing widely
- **D.** It leaves out customer complaints, a fuller sign of how well couriers work

**Answer: B.**

- **A:** A real loss of detail, since a slightly late delivery counts like a very late one, and a weighting can refine
  it later. It leaves the deeper fault in place: every late count can still include delays the courier never caused.
- **B:** The key. The promised time is an estimate from the restaurant's usual preparation time and the distance, so a
  slow kitchen or a poor estimate makes a delivery late whatever the courier does. The outcome then measures
  restaurants and the app as much as couriers. Check what an outcome really measures before training on it (NIST AI
  RMF MAP 2.3, construct validation).
- **C:** True for new or part-time couriers, whose shares rest on few deliveries, and a minimum count can handle it. It
  touches a few couriers, while a flaw in what lateness measures touches every courier's rank.
- **D:** Complaints carry the same problem, since customers also complain about cold or wrong food that the courier
  never cooked or packed. A richer outcome is no fix when it still measures what the courier does not control.

*The pattern:* Before training, ask what the outcome a model learns really measures, and for whom. An outcome that
mixes in factors the affected person does not control turns a ranking of couriers into a ranking of their restaurants,
routes and the app's own estimates, however accurate the model becomes. NIST's framework lists construct validation
among the integrity checks to document at design (MAP 2.3). The qualifier MOST serious ranks real concerns: noise for a
few couriers and a coarse measure can be fixed later, while an outcome that measures the wrong thing spoils every
rank. Lesson 9.4.

**Question 2** (III.A.2 · hard · case set · Design, developer reviewing its own assessment)

Reviewing the March impact assessment, what is its MAIN gap?

- **A.** Its consultation, held with a couriers' association, not with each courier
- **B.** Its sign-off, given to the platform's risk committee instead of the board
- **C.** Its review plan, which mixes set events with a schedule every six months
- **D.** Its harm rating, which calls a low rank minor for every courier

**Answer: D.**

- **A:** No gap. An impact assessment hears affected people or their representatives, and a meeting with the
  couriers' association is on record. Consulting each of 9,000 couriers one by one is not what the method asks.
- **B:** No gap. Residual risk is accepted at the level the organization's own rules set, and nothing in the case
  suggests the risk committee has a stake in the launch. Boards do not sign off every system.
- **C:** No gap. Stage gates, incidents, material changes and a regular schedule are what a review plan needs, and
  combining named triggers with a schedule is good practice.
- **D:** The key. Couriers are paid per delivery, and the evening shifts that carry most orders fill within 20
  minutes, so a courier outside the top fifth loses most of the paid work. Calling that minor understates its
  magnitude, and every mitigation and the sign-off rest on that rating (NIST AI RMF MAP 5.1).

*The pattern:* Review an impact assessment section by section against the facts: who was heard, how each harm is
rated, who accepts the residual risk, and what sends it back for review. Here three sections hold, and one fails on
facts the assessment itself sets aside: a low rank shuts couriers out of the shifts that carry most of their paid work.
NIST's framework asks that the likelihood and magnitude of each impact be identified and documented, drawing on
feedback from outside the team (MAP 5.1). The qualifier MAIN asks for the one section the facts show to be wrong.
Lesson 9.3.

**Question 3** (III.B.1 · medium · case set · Data, developer)

In April, what is the MAIN problem with the delivery records for training this model?

- **A.** The records time a delivery's end in two ways, before January and after it
- **B.** Older records need converting to the format the new app version stores
- **C.** The records need a fresh lawful basis, since they were collected to pay couriers
- **D.** Twelve months hold too few deliveries for couriers who joined in recent weeks

**Answer: A.**

- **A:** The key. Before January a delivery ended when the customer confirmed it, after January when the courier
  tapped on arrival, so the same trip can be late in one half and on time in the other. Late shares are inconsistent
  across the year, an integrity problem to fix or narrow before training, and to document (NIST AI RMF MAP 2.3).
- **B:** Converting the format is routine engineering, and it would still leave the records meaning different things
  on either side of January. The difficulty lies in what a field means, which no conversion repairs.
- **C:** The courier contract and the privacy notice both name this ranking as a use of the records, so the right to
  use is settled in the case. Lawful data can still be unfit for its purpose, which is the problem here.
- **D:** Recent joiners have few deliveries, which needs a rule for thin records, yet it touches a small group. The
  changed definition touches every courier who worked on both sides of January.

*The pattern:* Data governance asks two questions in order: may we use the data, and is it fit for the purpose? Here
the right to use is settled, so fitness decides, and integrity is part of fitness. A system change that alters what a
field means splits the data into two halves that do not compare, and a model would learn the app update as if it were
couriers' behavior. Make the records consistent, or train on one definition only, and document the decision and its
reason. The cue is a change to how or when a value is recorded, partway through the data. Lesson 10.1.

**Question 4** (III.B.3 · medium · case set · Test, developer)

In June, which explanation answers the couriers' most frequent question MOST directly?

- **A.** A global explanation of the inputs that weigh most across all couriers
- **B.** A feature attribution of the inputs that pulled each courier's rank down
- **C.** A counterfactual explanation generated for each courier's own weekly rank
- **D.** A model card listing the model's purpose, its inputs and its known limits

**Answer: C.**

- **A:** Useful to validators and auditors, since it shows which inputs matter most across all couriers. It describes
  the model as a whole and tells no single courier what to change in their own record.
- **B:** The tempting one: it tells each courier which inputs lowered their rank. It still answers why the rank is
  low, without saying how much would have to change to reach the top fifth.
- **C:** The key. A counterfactual names an input as close as possible to the courier's own that would change the
  result, which is the question couriers asked. NIST describes counterfactuals as local explanations of this kind
  (NIST IR 8312, section 6.2.1), and the framework asks that outputs be explained and interpreted in their context
  (MEASURE 2.9).
- **D:** A model card serves the people who rely on the model, with its purpose, inputs and limits. It reads the same
  for every courier and answers no single courier's question.

*The pattern:* Choose the explanation by the question it has to answer. A global explanation describes the model as a
whole; a feature attribution says which inputs moved one result; a counterfactual says what change would have produced
a different result for that person. Couriers asking what they would have to do differently are asking for a
counterfactual, and validators test that it is accurate for the model actually in use before couriers rely on it.
Lesson 10.4.

**Case one, the patterns:** check what an outcome measures; rate a harm from where the person stands; test what each
record means; match the explanation to the question. Each came from a fact on the page.

## Case study 2 · A document check (questions 5 to 9)

A software company in Slovenia provides housing-benefit agencies in four EU countries with an AI system that flags
rent receipts and payslips that may have been altered. A flagged claim is not paid until a caseworker has checked the
document, which can take ten working days. Caseworkers see each flag with a confidence score. The system is high-risk
under the EU AI Act, whose high-risk rules apply.

Month 1. At the release gate, the system meets every release criterion on documents scanned through the agencies'
portals. From Month 2, the Slovak agency's app will let claimants send phone photos. No phone photo was in the tests.

Month 3. The Croatian agency now takes payslips straight from employers as digital files, and the system checks those
too. The monitoring plan reviews each agency's results every quarter, next in Month 6.

Month 4. A Maltese caseworker sees every receipt from one large landlord flagged since its office began using a new
stamp. She clears them the same day, before any payment is late. The company's support desk closes her report as no
harm done.

Month 5. A claimant in Luxembourg uploads the same receipt twice, one scan slightly lighter. Only the lighter copy is
flagged, and engineers find the same flip on other lighter scans. That landlord's receipts are common in the training
data, and the agency's scanners have not changed.

Month 6. A claimants' association asks the company to send every flagged claimant the reasons for the flag. The
company moves its office to Maribor that month.

**The facts that matter:** a flagged claim is not paid until a caseworker checks it; caseworkers see only a flag and a
score; the system is high-risk. As of November 2026, the EU AI Act's high-risk rules apply to systems listed in Annex
III, such as one used by public authorities to evaluate eligibility for public assistance benefits (Annex III point
5(a)), from 2 December 2027 (Art. 113(c)(i)), so the story is set after that date. The office move decides nothing.

**Question 5** (III.C.1 · hard · case set · Release, developer)

At the Month 1 release gate, what is the BEST decision?

- **A.** Release to all four agencies, as the test results meet each release criterion
- **B.** Release to all four, and have caseworkers check each flag raised on a photo
- **C.** Release for portal scans, and test phone photos before the Slovak app sends any
- **D.** Delay the release for all four agencies until phone photos have been tested

**Answer: C.**

- **A:** The results meet each criterion, but only for documents scanned through the agencies' portals. Phone photos
  were never tested, so for that channel the criteria are met on paper only, and a criterion without evidence is not
  met.
- **B:** The trap. Caseworkers already check every flag before a claim is paid, so the condition adds nothing. The harm
  of a false flag is the payment held while the check runs, and an altered photo the system misses is never checked
  at all.
- **C:** The key. The evidence covers portal scans, so a release limited to them is supported, with the limit stated
  in the instructions for use. Phone photos are tested against the same criteria before the Slovak app sends any (NIST
  AI RMF MEASURE 2.3, MANAGE 1.1).
- **D:** Holding back all four agencies ignores evidence that covers their portal scans, which is more than the facts
  call for. Only the photo channel lacks evidence, so only that channel waits.

*The pattern:* A release decision goes as far as the evidence goes. When the criteria are met for the main conditions
of use and one separate condition is untested, a go with conditions fits: release for the tested setting, state the
limit in the instructions for use, and test the rest against the same criteria before it is used. When the untested
condition runs through the whole use, the decision is to hold. A condition never replaces a missing test. NIST's
framework asks that performance be shown for conditions like the deployment setting and that the limits of
generalization be documented (MEASURE 2.3, 2.5), and the EU AI Act puts the intended purpose and the circumstances
that affect accuracy into the instructions for use (Art. 13(3)(b)). Lesson 11.1.

**Question 6** (III.C.2 · medium · case set · select three · Monitor, developer)

After the Croatian agency's Month 3 change, which THREE should go into the company's response? Select 3.

- **A.** Ask the agency what its caseworkers have found on flagged payslips since then
- **B.** Test the system on the new digital payslips against its release thresholds
- **C.** Record the change and what the checks found in its post-market monitoring
- **D.** Update the instructions for use now, listing digital payslips as a supported input
- **E.** Leave the new files to the Croatian agency, which controls its own input data

**Answer: A, B and C.**

- **A:** Must be in. The caseworkers' findings on flagged payslips since the change show whether the new files produce
  false flags, and post-market monitoring draws on data that deployers provide (EU AI Act Art. 72(2)).
- **B:** Must be in. The release tests in Month 1 ran on portal scans, so digital files from employers are a kind of
  input the system was never tested on. The company checks performance on them against the thresholds it released on,
  now and before the next review.
- **C:** Must be in. Post-market monitoring collects, documents and analyses performance data (Art. 72(1)–(2)), so the
  change, the test and what the checks found go on record for the Month 6 review and any auditor.
- **D:** Tempting, because the instructions for use specify the input data (Art. 13(3)(b)(vi)) and the agency already
  sends these files. Yet the Month 1 tests ran on portal scans, and the instructions state the accuracy the system was
  tested to (Art. 13(3)(b)(ii)). Listing the files as supported now promises a performance nobody has measured.
- **E:** The agency does have to keep the input data it controls relevant and representative (Art. 26(4)), which makes
  this tempting. That duty sits beside the provider's own: post-market monitoring of the system's performance
  throughout its lifetime stays with the company (Art. 72(1)–(2)).

*The pattern:* A monitoring plan has a schedule and triggers. A change upstream, such as a deployer changing the
documents that reach the system, is a trigger: the developer finds out what the change is doing, tests the system on
the new inputs against the thresholds it was released on, and documents it, without waiting for the next scheduled
review. Two lures. The first needs two parts of the case together: the release tests in Month 1 ran on portal scans,
so the new files have no tested performance yet, and the instructions for use, which must be correct and state the
accuracy the system was tested to, cannot list them as supported until the tests are done. The second: a deployer's
duty for its own input data does not lift the provider's monitoring duty. NIST's framework asks that risks be tracked in deployed contexts (MEASURE 3.1) and that monitoring plans
include change management (MANAGE 4.1); the EU AI Act asks providers to collect and analyse data from deployers across
the system's lifetime (Art. 72). With no partial credit, test each option on its own. Lesson 11.2.

**Question 7** (III.C.4 · medium · case set · negative stem · Monitor, developer)

After the support desk closes the Month 4 report, which response is NOT appropriate?

- **A.** Reopen the report and record the event as a near miss in the incident log
- **B.** Check whether other landlords' new stamps or layouts are being flagged too
- **C.** Look at whether the tests covered receipts whose stamp or layout changed
- **D.** Retrain the system this week on that landlord's receipts, marked genuine

**Answer: D.**

- **A:** Appropriate. A wrong output that a person caught before it harmed anyone is a near miss, and a near miss is
  logged and investigated like an incident, because next time nobody may catch it.
- **B:** Appropriate. If one new stamp sets off flags, other changed stamps or layouts may too, so the company checks
  how far the problem reaches before it decides on a fix.
- **C:** Appropriate. Whether the tests ever covered a changed stamp or layout tells the company whether a testing gap
  let this through, which shapes the fix and the next test plan.
- **D:** The key, as the step that does not belong. Retraining this week acts before the cause is known, marks a whole
  landlord's receipts genuine without checking each one, and would put a changed system in use untested, adding risk
  instead of removing it.

*The pattern:* No harm done does not mean no incident. An error a person caught before it harmed anyone is a near miss:
it is recorded, investigated for its cause and its extent, and used to improve tests and controls, because the same
error may not be caught next time. NIST's framework asks that incidents and errors be tracked, responded to and
documented, and communicated to relevant AI actors (MANAGE 4.3), with change management in the monitoring plan
(MANAGE 4.1). With a negative stem, find the three that belong first, then the one that does not. Lesson 11.4.

**Question 8** (III.C.5 · medium · case set · Monitor, developer)

Given the Month 5 finding, what is the MOST likely root cause?

- **A.** Brittleness, so the fix starts with adding receipt types it has never seen
- **B.** Weak robustness, so the fix starts with testing on varied copies of receipts
- **C.** Poor data, so the fix starts with correcting the scans agencies send it
- **D.** Drift, so the fix starts with retraining on the latest months of receipts

**Answer: B.**

- **A:** Brittleness shows as errors on inputs unlike the training data, and receipts from this landlord are common in
  that data. The failure happened on a familiar document, so this root does not fit the evidence.
- **B:** The key. The same receipt, scanned a shade lighter, gets a different answer, and the engineers find the same
  on other receipts. A small change that flips the output on familiar inputs is the mark of weak robustness, so the
  fix starts by testing on varied copies (NIST AI 100-1, section 3.1; EU AI Act Art. 15(1) and (4)).
- **C:** Poor data means wrong or missing inputs, so correcting the input corrects the answer. Both scans show the same
  genuine receipt, and a slightly lighter scan is ordinary variation, not an error to correct.
- **D:** Drift builds slowly across a population over months. This difference appears between two copies of one
  receipt on the same day, with the scanners unchanged, so drift does not explain it.

*The pattern:* Each root leaves its own evidence. Brittleness: errors on inputs unlike the training data. Weak
robustness: a slight change to a familiar input flips the output. Poor data: a wrong input, and the right input gives
the right answer. Thin testing: a case no test covered. Drift: a trend across a population over months. Here one
genuine receipt, scanned a shade lighter, changes the flag on documents the model knows well, so robustness is the
root. NIST's framework defines robustness as keeping performance under a variety of circumstances (section 3.1), and
the EU AI Act asks high-risk systems to perform consistently and to be as resilient as possible to errors and
inconsistencies (Art. 15(1), (4)). Cue: one input, two answers. Lesson 11.5.

**Question 9** (III.C.6 · hard · case set · Monitor, developer)

How should the company BEST answer the claimants' association in Month 6?

- **A.** Show caseworkers why each document was flagged, so agencies can explain
- **B.** Send each flagged claimant the reasons found in their own documents
- **C.** Refer the association to the agencies, which decide on every claim
- **D.** Publish its technical documentation, so anyone can see how flags arise

**Answer: A.**

- **A:** The key. Caseworkers see only a flag and a confidence score, so the agencies cannot explain a flag today. The
  provider makes its output interpretable to deployers and gives them what they need in the instructions for use; each
  agency, which decides on the claim, explains it to the claimant (EU AI Act Arts. 13(1), 13(3)(b)(iv) and (vii),
  86(1)).
- **B:** The company does not decide on claims and has no relationship with the claimants, so writing to them goes
  beyond its role. An explanation of a decision comes from the deployer that took it.
- **C:** The tempting one, and half of the answer: the agencies decide and owe claimants the explanation. Referring the
  association there changes nothing while caseworkers see only a score, because nobody can then explain a flag.
- **D:** The technical documentation is evidence that the provider keeps for the authorities and shows on request.
  Publishing it would show anyone how to get altered documents past the system, and it would still not explain any one
  claimant's flag.

*The pattern:* Each reader gets its own document. The provider makes the system's output interpretable to deployers
and puts what they need in the instructions for use; the deployer, which decides, tells people that a high-risk system
is used on them and explains its decisions; the authorities see the technical documentation on request. Under the EU
AI Act, deployers of Annex III systems that help decide about people tell them so (Art. 26(11)), and an affected
person can obtain an explanation from the deployer (Art. 86(1)); as of November 2026, the high-risk rules apply to
Annex III systems from 2 December 2027. Lesson 11.6.

**Case two, the patterns:** release as far as the evidence goes; treat a change upstream as a trigger; log a near
miss; read one input with two answers as weak robustness; equip the deployer to explain.

## Video chapters

- `0:00` Opening
- `0:31` Where we are and the method
- `1:01` Case 1: A delivery platform
- `1:30` Case question 1: What lateness measures
- `2:21` Case question 2: The harm rating
- `3:10` Case question 3: Two endings in one year
- `3:57` Case question 4: Matching the explanation
- `4:37` Case 1: Patterns so far
- `4:54` Case 2: A document check
- `5:43` Case question 5: Release gate
- `6:47` Case question 6: Upstream change (Select 3)
- `7:42` Case question 7: Near miss (NOT)
- `8:18` Case question 8: Weak robustness
- `9:08` Case question 9: Equipping deployers
- `9:48` Case 2: Patterns and the order
- `10:16` Summary and Domain III recap

## Primary sources

- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), section 3.1 and Tables 1 to 4
  (GOVERN 5.1; MAP 2.3, 5.1; MEASURE 2.3, 2.5, 2.9, 3.1; MANAGE 1.1, 4.1, 4.3),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST IR 8312, Four Principles of Explainable Artificial Intelligence (September 2021), section 6.2,
  https://nvlpubs.nist.gov/nistpubs/ir/2021/NIST.IR.8312.pdf
- Regulation (EU) 2024/1689 (EU AI Act), Arts. 13(1), (2) and (3)(b), 15(1) and (4), 26(4) and (11), 72(1)–(3), 86(1) and
  113(c)(i), and Annex III point 5(a), consolidated text of 27 July 2026,
  http://publications.europa.eu/resource/celex/02024R1689-20260727

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
