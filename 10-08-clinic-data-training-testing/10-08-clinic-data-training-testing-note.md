# Lesson 10.8 · Clinic: data, training and testing scenarios

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Eight exam-style questions written for this course, on Section 10: governing the data, training and
testing of an AI system from the developer's seat (Domain III, competency III.B). The questions run along the life
cycle, from the Data stage (may we use this data at all?), through Build (the test plan, a model that retrains on its
own choices) into Test (a score that is too good, a suspected overlap, an attack route, a new version's report). Two
are set at Larkfield Financial, the course's fictional company; the others at organizations invented for this note.
Each is worked with the same four moves, and every option, right or wrong, is explained below. Legal facts are stated
as of November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Stage | What is the story's newest event, and so where is the system on the life cycle? | A step that belongs to an earlier or a later stage |
| 2 · Seat | Who acts, on whose system? Here it is always the developer, the team that collects the data, trains and tests | Duties pinned on deployers, users or the wrong person inside the developer |
| 3 · Qualifier | Which capitalized word decides: FIRST, BEST, MOST likely, MOST directly, EXCEPT, Select 3? | Good steps in the wrong order; real records that answer a different question |
| 4 · Eliminate | Does the option trust something nobody checked: a label, a license, a promise, one clean result? | Each wrong option, one unchecked assumption at a time |

## Where each question sits

| Question | Stage | Competency point | The pattern |
|---|---|---|---|
| 1 · Delivery company, phone counts | Data | Right to use (III.B.1) | A floor that was applied or a license settles nothing: first assess whether anyone can still be identified, because the lawful basis and the fitness check both wait on that answer |
| 2 · Larkfield, the broker's warranty | Data | Right to use (III.B.1) | A promise isn't proof: source, notice and terms, or no use |
| 3 · Dental clinics, the test plan | Build | Planning tests (III.B.3) | Pass marks, every kind of test and independent signers are fixed before training |
| 4 · City council, inspections | Build | Bias amplification (III.B.4) | A model that picks its own data can widen its own gap; bring in data it didn't choose |
| 5 · Austrian bank, a score too good | Test | Leakage (III.B.4) | Too good everywhere is leakage; overfitting leaves a gap |
| 6 · Larkfield, a suspected overlap | Test | Lineage (III.B.2) | Lineage shows where each record went; provenance shows where it came from |
| 7 · Marketplace, the red team | Test | Security testing (III.B.3) | Test the route the attacker will use: data that trains the model is a door too |
| 8 · Energy retailer, a retrained model | Test | Documenting tests (III.B.5) | Every model version gets its own tests and its own dated, signed report |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop or roll back, within your role),
and then the order resumes with assessing. Nothing in this clinic was harming anyone yet, so the order held in every
question: data and test problems caught before release are the cheapest to fix, because nobody has been affected.

## Key terms

- **Right to use (data):** an organization's lawful and contractual permission to use a data set for a specific
  purpose, established before the data is used or tested; for personal data, a lawful basis and a purpose compatible
  with the original one.
- **Personal data:** any information relating to an identified or identifiable living person. Data from which a
  person can still be singled out is not anonymous, whatever it is called.
- **Data sheet:** the record kept for each data set: its source and terms, the lawful basis and original purpose, its
  contents, the checks run and their results, known limits, and the decision to use it.
- **Data lineage:** the record of data's path through a system: where it moved, how it was transformed and combined,
  and which models and outputs used it.
- **Data provenance:** the record of data's origin: where and from whom it came, how and when it was collected, and
  the rights and conditions attached to it.
- **Test plan:** the document, written before a model is trained, that sets what will be tested, on which data,
  against which pass marks, and who signs each result.
- **Integration test:** a test of components working together, such as the data pipeline, the model and the
  application around it, confirming that data and results pass between them correctly.
- **Data poisoning:** an attack that corrupts training data so that the trained model behaves as the attacker wants;
  altered labels are one way in.
- **Evasion attack:** an attack on a model in use that feeds it inputs crafted so that it gives the output the
  attacker wants.
- **Overfitting:** a model learning its training data so closely, noise included, that it performs well on that data
  and poorly on new data.
- **Data leakage:** information that would not be available when the model is used getting into training, for
  example test records in the training set, which makes test results look better than real performance.
- **Feedback loop · bias amplification:** a cycle in which a system's outputs shape the data it later learns from;
  a gap already in the data can then come out wider with each retraining.
- **Test report:** the dated, signed record of a model's tests: which model, code and data versions were tested, the
  method, the results against pass marks set before testing, and every failure with its cause.
- **Qualifier, negative stem, select-N item:** the word that decides between defensible options (FIRST, BEST, MOST);
  a stem that asks for the option that does not fit (EXCEPT); a question that states how many options to choose and
  gives no partial credit.

## The trap

Most wrong options in this clinic trust something nobody checked: a floor of five that was applied, a license between two
companies, a signed warranty, a quick check of a retrained model, a red-team pass on one kind of attack, a score that
is high everywhere. Ask what the option relies on and whether anyone has shown it, and the option falls.

## The questions

**Question 1** (III.B.1 · hard · scenario · Data, developer)

A delivery company in Germany buys a data set from a data broker to train a model that forecasts parcel demand street
by street. Each record gives the number of phones seen on one street in one hour over the past year, and any count
below five is dropped. The purchase contract grants a license to train models. What should the company's governance
team do FIRST?

- **A.** Verify that no count below five remains for any street and hour in the data set
- **B.** Decide which lawful basis the company will rely on to train the model on the counts
- **C.** Assess whether anyone could be identified from the counts, given how they were made
- **D.** Check that the counts cover every district and season the model will forecast

**Answer: C.**

- **A:** A real check that a careful team might start with, yet it shows only that the floor was applied, not that it
  works. A floor of five makes it harder to single out one phone within a count, but a year of hourly counts can still
  allow linking or inference, such as the same few phones on a quiet street every night (WP29 Opinion 05/2014,
  pp. 16-17).
- **B:** The trap. Law does come before convenience, and a license cannot supply a lawful basis. But a lawful basis is
  needed only for personal data, so choosing one now assumes the answer to the open question; whether the counts are
  personal data decides whether a basis is needed at all.
- **C:** The key. Counts made from phone locations may or may not still be personal data. A floor of five makes
  identification harder, but whether anyone can still be identified by means reasonably likely to be used, singling
  out included, depends on the method and on what can be combined with it (GDPR recital 26, as of November 2026). The
  answer decides which steps follow.
- **D:** A real fitness check, and it comes second. Counts can look like plain statistics, yet the right to use stays
  open until their status, and with it the GDPR's role, is settled; representativeness is judged only for data the
  company may use.

*The pattern:* Data governance tests a data set twice, in order: may we use it, then does it fit. Here "may we use it"
turns on whether the data is personal. As of November 2026, the GDPR covers information on a person who can be
identified, directly or indirectly, by means reasonably likely to be used, singling out included, and not anonymous
information (Art. 4(1), recital 26); a change to the definition of personal data is pending in the EU's Digital
Omnibus and has not been adopted. The cue is data drawn from phones, reshaped by a method that lowers the risk without
ruling it out: assess what the method leaves, because confirming that it was applied does not show that it worked (WP29
Opinion 05/2014). FIRST picks the step the others depend on: a lawful basis (Art. 6(1)) is needed only for personal
data, and fitness is judged only for data the company may use. A license
settles the broker's permission, never the rights of the people in the data. For high-risk systems the EU AI Act asks
data governance to cover the origin of data and, for personal data, the original purpose of collection
(Art. 10(2)(b)); NIST asks for the legal risks of third-party data to be mapped (MAP 4.1). Lesson 10.1.

**Question 2** (III.B.1 · medium · scenario · Data, developer · Larkfield, a hypothetical)

Suppose that in Month 4, after Larkfield Financial rejected a data broker's phone-payment histories as training data
for version 4 of its credit model, the broker offers a signed warranty that every record was lawfully collected and
may be used to train credit models. A data scientist on Yuki Tanabe-Ross's team asks for the rejection to be
reversed, since the histories would help applicants with thin credit files. What is the BEST response?

- **A.** Keep the rejection until the broker shows each record's source, notice and terms
- **B.** Reverse the rejection, since the warranty moves the legal risk onto the broker
- **C.** Train a trial model on the histories, and decide once the accuracy gain is known
- **D.** Accept the histories on condition that names and phone numbers are coded first

**Answer: A.**

- **A:** The key. The rejection rested on missing evidence: where each record came from, what people were told and
  whether the terms cover training a credit model. A warranty restates the conclusion without that evidence, so the
  data sheet's decision stands until the evidence itself arrives, and the request and its answer are recorded.
- **B:** A warranty is a contract promise between two companies. It may let Larkfield recover money from the broker
  later, yet it shows nothing about the records' origin or the notice people were given, and Larkfield's own duties
  stay with Larkfield. Relying on an assurance is blind reliance.
- **C:** A trial model already uses the data, so it acts before the right to use is shown. How much the histories
  would help is a fitness question, and fitness never gets a hearing while the rights cannot be shown.
- **D:** Coding names and numbers is a sound safeguard, yet coded data stays personal data for whoever holds the key,
  and coding supplies neither a lawful basis nor a known source. It treats a rights gap as a security measure.

*The pattern:* A data set's right to use is shown by evidence about its source, the notice given to the people in it
and the terms of collection; a supplier's promise is not that evidence. The cue is a new document that sounds like an
answer (a warranty, a certificate, an assurance) while carrying none of the facts the rejection lacked. As of November
2026, the EU AI Act asks a high-risk provider's data governance to cover the origin of data and, for personal data,
the original purpose of collection (Art. 10(2)(b)), for credit scoring from 2 December 2027 (Art. 113(c)(i)); NIST
asks for the legal risks of third-party data to be mapped and documented (MAP 4.1). Lesson 10.1.

**Question 3** (III.B.3 · hard · scenario, select 3 · Build, developer)

A chain of dental clinics in Portugal is about to train a model that predicts which patients will miss their
appointments, so that staff can call them in advance. The model will take its inputs from each clinic's booking
system. A reviewer reads the draft test plan and notes five findings. Which THREE findings must be fixed before
training starts? Select 3.

- **A.** Pass marks will be agreed once the first training run shows what the model can reach
- **B.** It contains no measured error rates by age group for the model it will test
- **C.** The data scientists building the model will sign its validation and test results
- **D.** It tests each feature alone, then the model on held-out records, and nothing else
- **E.** It opens the test set only once, at the end, so a weak model is found late

**Answer: A, C and D.**

- **A:** Must be fixed. A pass mark chosen after the first results only describes them. The plan fixes each pass mark
  from the use case before training, so that a result is able to fail.
- **B:** Can wait. Measured error rates by group exist only once a model is trained and tested. Before training, the
  plan names the groups and the bias test; the Test stage produces the results, so their absence is no defect yet.
- **C:** Must be fixed. Validation asks whether the model does the job it is meant for; done by its builders, it
  repeats their choices instead of challenging them. NIST asks for internal experts who were not front-line
  developers, or independent assessors, to take part.
- **D:** Must be fixed. Unit tests check parts alone and the held-out test checks the model on clean records; neither
  reaches the seam where each booking system's data enters the model. The inputs come from those systems, so an
  integration test is missing.
- **E:** No defect. Opening the test set once, at the end, is the design: a set consulted during tuning stops
  measuring performance on new data. Weak versions are found earlier, on the validation data.

*The pattern:* Review a test plan before training on three questions: are the pass marks fixed in advance, does every
kind of test have its place (unit, integration, validation, performance), and are the signers independent of the
builders. Two findings sound like gaps and are not: results by group need a trained model, and a sealed test set
opened once is the design. No partial credit, so judge each finding on its own. NIST AI 100-1 asks for test sets,
metrics and tools to be documented (MEASURE 2.1) and for internal experts who were not front-line developers, or
independent assessors, to take part in assessments (MEASURE 1.3), and places test planning as early as design
(Appendix A). Lesson 10.3.

**Question 4** (III.B.4 · hard · scenario, negative stem · Build, developer)

A city council in Belgium is training a model that chooses which rental buildings its housing inspectors visit, using
the findings of past inspections. For years, inspectors visited some districts far more often than others. Each year,
the model will be retrained on the findings from the visits it chose. Each step below helps stop the model from
repeating and widening that pattern EXCEPT:

- **A.** Sending a share of each year's visits to buildings drawn at random in every district
- **B.** Comparing the model's choices by district against what those random visits find
- **C.** Judging each district by its findings per visit, not by its total count of findings
- **D.** Retraining every month instead of every year, so the newest findings count sooner

**Answer: D.**

- **A:** Belongs. Random visits produce findings in districts the model would not have chosen, so the training data
  stops coming only from where it already looked. It breaks the loop at its source.
- **B:** Belongs. The random visits give a baseline the model did not choose. Comparing its choices with what they find
  shows whether it sends too many or too few inspectors to a district, before the next retraining relies on it.
- **C:** Belongs. A district visited twice as often yields more findings even at the same rate of problems. Judging by
  findings per visit removes the effect of where inspectors were sent, which is the skew the model inherited.
- **D:** The exception. Retraining more often feeds the model its own choices faster: each month's findings come
  mostly from districts it already favors, so the gap compounds twelve times a year instead of once. Fresher data
  helps against drift; inside a feedback loop it speeds the amplification.

*The pattern:* In a feedback loop a system's outputs decide where new data is collected, and that data trains the next
version, so a gap in the past data can grow with each retraining. The cue is a model retrained on outcomes it chose
itself (inspections, approvals, recommendations). Steps that help bring in data the model did not choose, compare its
choices against that data, or measure rates instead of counts. NIST SP 1270 warns that feedback loops can amplify
disparities (section 3.1.1); for high-risk systems the EU AI Act asks providers to examine data for biases especially
where outputs influence inputs for future operations (Art. 10(2)(f)) and to address feedback loops in systems that
keep learning (Art. 15(4)). Lesson 10.5.

**Question 5** (III.B.4 · hard · scenario · Test, developer)

A bank in Austria trains a model to predict which small-business loans will default. Its scores on the training,
validation and test sets sit close together, far above the bank's current scorecard. In a shadow run the following
month on new applications, the model does no better than the scorecard. Each training record held the loan's full
file as it stood on the day the data was extracted. What MOST likely explains these results?

- **A.** Overfitting: the model fitted noise in its training data that new loans do not share
- **B.** Leakage: the files held information recorded after each loan had been decided
- **C.** Drift: business conditions moved between the data extract and the shadow run
- **D.** Thin data: the test set held too few defaults to measure performance reliably

**Answer: B.**

- **A:** Overfitting leaves a gap: strong on training data, weaker on validation and test data. Here the three scores
  sit close together, so the model did as well on records it never trained on, which overfitting would not allow.
- **B:** The key. A loan's file as it stood on the day of extraction holds what happened after the decision: missed
  payments, restructuring notes, collection steps. Those fields carry the outcome into every set alike, so all three
  scores rise together and no gap shows; for new applications the fields are empty, and the advantage disappears.
- **C:** Drift is a change in the world after training. A month is a short time for conditions to move that far, and
  drift cannot explain why the model looked far better than the scorecard on its own held-out data in the first
  place.
- **D:** Too few defaults would make the test score noisy, up or down, on the test set alone. It cannot explain
  training and validation scores that agree with it, or a uniform fall on new applications.

*The pattern:* Overfitting shows a gap between training data and new data; leakage lifts training, validation and test
scores alike, so the warning is a result that is too good everywhere and fails only where the leaked information is
missing. The decisive fact is when each field is recorded. The response is to record when each feature becomes
available, rebuild the training data as of each decision date, then retrain and retest. NIST asks that performance be
shown for conditions similar to deployment (MEASURE 2.3) and that the limits of generalization be documented
(MEASURE 2.5). Lesson 10.5.

**Question 6** (III.B.2 · medium · scenario · Test, developer · Larkfield, a hypothetical)

Suppose that in Month 6, Ilse Vermeulen's model validation team at Larkfield Financial suspects that when the data
pipeline was rerun in Month 5, some loans from the out-of-time months were also copied into the training set of
version 4 of the credit model. The validators need to confirm which loans, if any, ended up in both the training data
and the test data. Which record answers this MOST directly?

- **A.** The data sheet for the loan records, with their source, checks and conditions
- **B.** The lineage of each pipeline run, linking every record to the sets it reached
- **C.** The provenance record for the loan records, with their origin and terms
- **D.** The test report, which names the snapshot of test data each result used

**Answer: B.**

- **A:** The data sheet records the decision to use the loan records: source, terms, checks, conditions and approver.
  It describes the data set as accepted, not where each record went on a given run.
- **B:** The key. Lineage is written by the pipeline on each run: which records moved, through which steps, into which
  sets. Comparing the Month 5 run's training and test outputs record by record shows any loan that reached both.
- **C:** Provenance says where the loans came from and on what terms. Every record in both sets has the same origin,
  Larkfield's own loans, so provenance cannot tell an overlap from a clean split.
- **D:** The tempting one. The report pins which test-data snapshot each result used, so a test can be rerun; it does
  not show which training records came from the same loans. Only the path each record took answers that.

*The pattern:* Provenance says where data came from and on what terms; lineage says where it went and what happened
to it on the way. A question about the path of individual records between sets on a given run is a lineage question.
An overlap between training and test data is a form of leakage, so this check comes before the test results can be
trusted. For high-risk systems the EU AI Act asks data governance to cover data-preparation operations (Art. 10(2)(c))
and the technical documentation to describe how the data was obtained and selected (Annex IV point 2(d)); NIST ties
keeping the provenance of training data to transparency and accountability (AI RMF section 3.4). Lesson 10.2.

**Question 7** (III.B.3 · hard · scenario · Test, developer)

A second-hand marketplace in the Netherlands is testing a model that hides listings it judges to be fraudulent. Once
released, the model will be retrained every week on the listings that buyers report as fraud. Before release, a
red-team exercise tried hundreds of crafted listings against it and found no weakness, so the team proposes to record
security testing as complete. What is the BEST response?

- **A.** Record it as complete, since the red team found no weakness in the model as built
- **B.** Stop the weekly retraining, so only the version the red team tested ever runs
- **C.** Check each week's reports before they train the model, and rerun the attack tests
- **D.** Track the share of listings the model hides each week, and keep the red-team result

**Answer: C.**

- **A:** One clean test is not proof. The red team tried evasion: crafted listings fed to the model in use. Nobody
  tested the route by which buyers' reports become training labels, and a pass on one attack says nothing about
  another.
- **B:** It closes the route, yet it freezes a model that fraudsters will learn to evade and stops a retraining the
  business chose for a reason. Proportionate over extreme: the risk can be controlled without that.
- **C:** The key. Buyers' reports become the labels of next week's training data, so a ring of sellers can report
  honest rivals' listings and teach the model to hide them: data poisoning by flipped labels. Checking reports before
  they train the model tests that route, and rerunning the attack tests after each retraining keeps the result
  current.
- **D:** Tracking the hide rate may catch a large shift, yet a targeted poisoning that hides a few rivals barely moves
  it, and the one-off evasion result still stands in for all security testing. It watches the wrong signal for this
  route.

*The pattern:* Security testing matches each attack to its route into the model. Evasion reaches a model in use
through crafted inputs; poisoning reaches it through training data, here the reports buyers send, which become labels
each week. A model retrained on data outsiders control opens a poisoning route at every retraining. Test what will
train the model, and rerun the attack tests after each change, because defenses are fallible. NIST AI 100-2 E2025
classes poisoning as a training-stage attack and names label flipping among its methods (section 2.3); NIST AI 100-1
asks for security and resilience to be evaluated and documented (MEASURE 2.7). Lesson 10.4.

**Question 8** (III.B.5 · medium · scenario · Test, developer)

Shortly before release, an energy retailer in Sweden retrains its model that predicts which customers will miss
payments, adding three months of new data and keeping the same code and settings. A quick check gives almost the same
score as before, so the team files the previous version's signed test report with the new version's release papers.
What is the BEST response?

- **A.** Accept it, since the code and settings that produced the report have not changed
- **B.** Add a dated note to the old report that records the three months of extra data
- **C.** Have the validators sign the old report again, this time for the new version
- **D.** Run the planned tests on the new version, and issue its own dated, signed report

**Answer: D.**

- **A:** Retraining on new data produces a new model whatever the code: its parameters, errors and results by group
  can all differ. A report describes the version it tested, so it cannot vouch for another.
- **B:** A note records the change without testing it. The report would still show results for a model that is no
  longer the one being released, so nobody could check the new version's numbers.
- **C:** A signature attests to the results above it. Signing old results for a new version attests to tests that
  were never run on that version.
- **D:** The key. Each model version needs its own tests against the pass marks fixed beforehand, with the model, code
  and data versions pinned, and its own dated, signed report; a quick check is not that record. The old report stays
  on file for the old version.

*The pattern:* A test report describes one model version: the versions tested, the results against the plan's pass
marks, every failure with its cause and retest, the limits, and who signed. Retraining makes a new version even when
the code is unchanged, so it gets new tests and a new report. The cue is "same code and settings" offered as a reason
to skip testing. For high-risk systems the EU AI Act asks the technical documentation to include all test reports,
dated and signed by the responsible persons (Annex IV point 2(g)); NIST asks for test sets, metrics and tools to be
documented (MEASURE 2.1). Lesson 10.6.

## Video chapters

| Time | Chapter |
|---|---|
| 0:00 | Opening |
| 0:31 | Where we are and four moves |
| 1:01 | Question 1: Phone counts from a broker |
| 1:56 | Question 2: A warranty from the broker |
| 2:57 | Question 3: Test plan before training (Select 3) |
| 3:51 | Question 4: Inspections and feedback loops (EXCEPT) |
| 4:40 | Four questions in: patterns so far |
| 5:03 | Question 5: Too good everywhere (Leakage) |
| 6:08 | Question 6: Did the loans cross over? (Lineage) |
| 6:57 | Question 7: Security testing and poisoning |
| 7:59 | Question 8: Retrained model test report |
| 8:49 | All eight patterns and the order |
| 9:25 | Summary and Section 10 recap |

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 10(2)(b), (c), (f), (g), 15(4), 113(c)(i), and Annex IV points 2(d) and
  2(g), as amended by Regulation (EU) 2026/1744, http://data.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2016/679 (GDPR), Arts. 4(1), 6(1) and recital 26, http://data.europa.eu/eli/reg/2016/679/oj
- Article 29 Working Party, Opinion 05/2014 on Anonymisation Techniques (WP216), p. 4 and section 3.2.1,
  https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf
- Digital Omnibus proposal COM(2025) 837, procedure 2025/0360(COD), European Parliament Legislative Observatory (not
  adopted as of 28 November 2026), https://oeil.secure.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD)
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), section 3.4, Appendix A and Tables 2
  and 3 (MAP 4.1, MEASURE 1.3, 2.1, 2.3, 2.5, 2.7), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 100-2 E2025, Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations, sections
  2.1 and 2.3, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf
- NIST SP 1270, Towards a Standard for Identifying and Managing Bias in Artificial Intelligence, section 3.1.1,
  https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1270.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
