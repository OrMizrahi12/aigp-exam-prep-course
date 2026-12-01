# Lesson 14.8 · Rapid review: Domain III on one map

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Exam blueprint, EU AI Act and NIST facts checked 28 November 2026.*

The questions below are original exam-style questions written for this course. Larkfield Financial is the course's
fictional company.

## Domain III on one map

Domain III, governing AI development, is the developer's seat. It carries 21–25 of the exam's scored questions:
III.A 6–8, III.B 6–8, III.C 8–10 (Body of Knowledge v2.1, effective 2 February 2026, checked 28 November 2026). Its
three columns follow the developer's stages of the life cycle, so a stem's stage tells you which column to read. If a
line below feels shaky, go back to the lesson in the last column.

**Column 1 · III.A Plan and Design**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| III.A.1 | Business context and use case | The problem, the people affected and the intended purpose, with success measured against a baseline: AI earns its place only by beating the simplest option | Month 4: the use-case sheet for version 4 of the credit model keeps a points scorecard as the bar to beat | 9.2 |
| III.A.2 | Impact assessment | Scope, people, harms, measures, residual risk accepted by the right owner, and triggers that send it back; written before the decision it informs | Month 4: the first draft misses Korea, the appeal route and older applicants, and is repaired | 9.3 |
| III.A.3 | Policy and ethics applied to design and build | Requirements before the model; then oversight that can really say no, and every metric with a threshold, an owner and an action, all set before training | Month 4: a specific reason for every decline becomes a pass mark for the model choice | 9.4, 9.5 |
| III.A.4 | Design and build risks | Rate each risk on likelihood and severity, then avoid, reduce, transfer, and accept only what is left, signed by the right owner | Month 4: features that could stand in for age or income are cut | 9.6 |
| III.A.5 | Documenting design and build | Each decision written as it is made, with its reasons, what was rejected and who decided, for readers who come later | Month 4: the model-choice entry says why the decision trees won and keeps the scorecard as the fallback | 9.7 |

**Column 2 · III.B Data, Build, Test**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| III.B.1 | Data governance | Two tests in order: may we use it (lawful basis, license, sensitive data), then does it fit the purpose (quality, quantity, integrity, representativeness) | Month 4: a data broker's payment histories are rejected, because nobody can show where the records came from or that the license covers training | 10.1 |
| III.B.2 | Data lineage and provenance | Provenance is where data came from and on what terms; lineage is every step it took since, into each model | Month 5: one application from Ireland is followed from its three sources into version 4's training set | 10.2 |
| III.B.3 | Training and testing | Pass marks set and a test set sealed before training; unit, integration, validation and performance tests in order, with security, bias and explanation tests; validated by people who did not build the model | Month 5: the test plan is signed by the model validation team before training starts | 10.3, 10.4 |
| III.B.4 | Issues and risks in training and testing | Read the symptom, find the cause, fix and retest: overfitting, leakage, memorization, amplified bias | Month 6: a score too good to be true exposes a collections flag set only after a loan went wrong; it is removed before release | 10.5 |
| III.B.5 | Documenting training and testing | Versions pinned so anyone can rerun the tests, results against the pass marks fixed beforehand, and every failure kept with its fix | Month 6: the test report keeps both failures (the leaking flag and an approval ratio of 76% for applicants aged 60 and over), with the retest at 88% | 10.6 |

**Column 3 · III.C Release and Monitor** (the largest share of Domain III)

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| III.C.1 | Readiness and release | Criteria fixed before testing, evidence for each, a model card with its limits and results by group, and the conformity steps; as of November 2026, credit scoring's route under the EU AI Act is internal control, with no notified body | Month 7: version 4 passes its release gate with its model card and conformity steps | 11.1 |
| III.C.2 | Monitoring, maintenance and retraining | Watch inputs before outcomes arrive, tell data drift from concept drift, and send a retrained model back through Test against the same thresholds | Month 10: a shift toward self-employed applicants fires the retraining trigger; version 4.1 follows in Month 16 | 11.2 |
| III.C.3 | Periodic assessments | An audit against criteria, red teaming, threat modeling before each change and security testing, each answering its own question | Month 17: internal audit finds underwriters overruling the model in about 2 referred cases in 100 | 11.3 |
| III.C.4 | Incidents, issues and risks | Contain while harm goes on, then classify; as of November 2026, a serious incident under the EU AI Act is reported within 15 days (two days if widespread); fix the cause, update the register, close only when the fix is verified | Month 9: about 410 German applicants are wrongly declined after a supplier changes its transaction categories | 11.4 |
| III.C.5 | Why incidents arise | Brittleness, weak robustness, poor data, thin testing or drift, each leaving its own evidence, so every team that holds some joins the review | Month 9: the same incident traces to poor data from upstream and to a change no test had covered | 11.5 |
| III.C.6 | Public disclosures | Instructions for use go to deployers; the technical documentation, with the post-market monitoring plan inside it, goes to an authority that asks | Month 7: the instructions for version 4 reach Larkfield's credit teams in all three markets | 11.6 |

Every pin sits on one system, the credit model Larkfield builds and uses, from Month 4 to Month 17: Domain III follows
one system from its use-case sheet to its audit. The third column stops at Monitor. A provider that withdraws or
recalls its own system is still doing Monitor work; switching a system off is the deployer's Retire stage, in Domain
IV, even when the deployer built the system itself.

## The trap, and how to beat it

A stem rarely names its indicator. **Find the stage first; the stage gives you the column, and the column gives you
the line.** The wrong options are often true lines from another column: in question 1 below, a sealed test set,
oversight instructions and drift thresholds are all good governance, at Test, Design and Monitor, while the stem sits
at Plan.

When harm is happening now, as in an incident, contain it first (within your role), then assess, involve, document and
act.

## Key terms

| Term | Definition |
|---|---|
| Post-market monitoring | The provider's systematic collection and review of data on a system's performance once it is on the market, to detect problems and take corrective action. The developer keeps watching wherever the system is used; each deployer watches its own use |
| Data lineage | The record of data's path through a system: where it moved, how it was transformed and combined, and which models and outputs used it |
| Brittleness | A model's tendency to perform well on inputs like its training data and to fail sharply on inputs just outside them. This course's working term for root-cause work; NIST treats robustness or generalizability as one characteristic |

## The lesson's three questions

### Question 1 · the opening question (scenario, qualifier MOST) · III.A.1 · Plan, developer

A city council's roads team wants to build its own model that predicts which streets will ice over each night, so
crews can plan gritting routes. Its draft use-case sheet names the problem, the intended purpose, the crews who will
use it and the residents affected, and sets one success measure: forecasts right 90% of the time. Today the crews
follow a fixed rule based on the weather forecast and each road's height. No data has been gathered yet. Before the go
or no-go decision, which change to the sheet matters MOST?

- **A.** Measure how often today's fixed rule is right, as the bar the model must beat
- **B.** Add a sealed test set, with its own pass mark for each district of the city
- **C.** Add instructions that tell the crews when and how they may overrule its forecasts
- **D.** Add drift thresholds, each with an owner, for after the model goes into use

**Key: A.**

- **A** (keyed): Correct. The sheet's one measure has no baseline, so nobody can say whether 90% beats what the crews already achieve with their fixed rule. AI earns its place only by outperforming the simplest option on the sheet's own measures, and that comparison is what the go or no-go decision needs now, at the Plan stage.
- **B** (not keyed): A sealed test set with pass marks is sound practice, but it belongs to the test plan written later, before training, and its pass marks are drawn from this sheet's measures. Nothing is built and no data exists yet, so it is not the change the go or no-go decision depends on.
- **C** (not keyed): Telling crews when they may overrule the model is human oversight, a design choice made after the go decision and carried to them in the instructions for use. It settles how the system will be used, not whether it should be built at all, which is the question the sheet must answer first.
- **D** (not keyed): Drift thresholds with owners belong to monitoring once the model is released and in use. They are good practice for a later stage, but at Plan nothing has been built, and the sheet still cannot show that a model would beat today's rule.

*The pattern:* at Plan, every success measure needs a baseline from the way the job is done today; NIST's framework
asks for baseline metrics when AI replaces human activity, weighs non-AI alternatives and ends its Map function with
an initial go or no-go decision. Options from later columns are true lines at the wrong stage. Lesson 9.2.

### Question 2 · pause and answer (scenario, qualifier MOST) · III.C.5 · Monitor, developer

A ski resort built its own model that forecasts the queue at each lift every hour, so staff can open extra lifts. It
was trained and tested on three winters of data and has run smoothly for two months. On the coldest morning on record,
colder than any day in its training data, its forecasts are far off all morning, though its temperature sensors worked
correctly. On every other day this season, including the day before, its errors stayed normal. Which root cause is
MOST likely behind that morning's failure?

- **A.** Drift: the resort's visitors have changed their habits over the season
- **B.** Weak robustness: a slight change in one input flipped its forecasts
- **C.** Poor data: its sensors fed it temperatures that were not the real ones
- **D.** Brittleness: that morning lay outside every condition it was trained on

**Key: D.**

- **A** (not keyed): Drift is real for any model in use, but it builds slowly across a population, so its evidence is a trend over months. Here the errors came on one morning and the day before was normal, which points to one input beyond the model's experience, not to visitors changing their habits.
- **B** (not keyed): Weak robustness shows when a slight change in an input flips the answer. A temperature colder than any in three winters of training data is no slight change; it is a case far outside what the model saw, so this reading mistakes the model's reach for its stability.
- **C** (not keyed): Poor data means the model received wrong inputs, and the fix would be to correct the input and score it again. The stem says the sensors worked correctly, so the model received the real temperature, and the failure lies in how it handles that value.
- **D** (keyed): Correct. The model did well on conditions like its training data and failed sharply on a morning colder than any it had seen: a failure to generalize just outside its training data, which this course calls brittleness. The response starts with documenting that limit, then widening the data or sending such mornings to people.

*The pattern:* each root leaves its own evidence. Errors just outside the training data point to brittleness, a flip
after a slight change to weak robustness, wrong inputs to poor data, an untested case to thin testing, a slow trend to
drift. NIST asks that the limits of a model's generalizability be documented. Lesson 11.5.

### Question 3 · pause and answer (scenario at Larkfield, qualifier MOST) · III.B.2 · Monitor, developer

In Month 9, on day 13, monitoring flags a jump of six points in the German decline rate of Larkfield Financial's
credit model, version 4. Data engineering must find which step between the open-banking aggregator's feed and the
model's inputs began reading salaries as irregular income. Which record answers this MOST directly?

- **A.** The provenance record of the aggregator's feed, with its supplier, date and terms
- **B.** The lineage record of the pipeline, with each transformation and its code version
- **C.** The test report of version 4, with its pinned data snapshot and results by group
- **D.** The model card of version 4, with its intended use, limits and results by group

**Key: B.**

- **A** (not keyed): The provenance record holds where the feed came from: its supplier, date and terms. It answers whether Larkfield may use the data, but it ends where the data arrived, so it cannot show which processing step changed how a payment was read.
- **B** (keyed): Correct. Lineage records the data's path after it arrived: every move, join and transformation, with its code version and run. It leads from the jump in declines back to the step where the aggregator's categories sorted salaries as irregular income, which is the question asked.
- **C** (not keyed): The test report pins the data snapshot and code used when version 4 was tested, so others can rerun those tests. It describes a past test, not the pipeline as it ran in Month 9, so it cannot show which step began misreading salaries.
- **D** (not keyed): The model card tells the people relying on version 4 what it is for, how it performs by group and where it is weak. It describes the model, not the path the data took through the pipeline, so it cannot locate the changed step.

*The pattern:* provenance answers where data came from and on what terms; lineage answers what has happened to it
since. Lineage traces a broken transformation; provenance catches an unlawful source. Lesson 10.2.

## Where to practise next

The clinics 9.8, 10.8, 11.8 and 11.9 and the Domain III checkpoint (25 questions, after Section 11) drill every
indicator on this map. The case builds 10.7 and 11.7 put the credit model's whole development file together. The
review of Domain IV, the deployer's seat, follows in lesson 14.9, on the same kind of map.

## Sources (checked 28 November 2026)

- IAPP, AIGP Body of Knowledge and Exam Blueprint, version 2.1 (effective 2 February 2026), item ranges per domain
  and competency: https://iapp.org/certify/body-of-knowledge-aigp
- Regulation (EU) 2024/1689 (EU AI Act), as amended by Regulation (EU) 2026/1744: Art. 43(2) (internal control for
  the systems in points 2 to 8 of Annex III, credit scoring among them), Art. 72(3) (the post-market monitoring plan
  is part of the technical documentation), Art. 73(2) and (3) (serious incidents: no later than 15 days, two days if
  widespread), Art. 113 (Annex III high-risk rules apply from 2 December 2027):
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1): section 1.2.1 (human baseline), section 3.1 (robustness or
  generalizability), section 3.4, section 5.2 (initial go/no-go decision), MAP 3.1, MEASURE 2.5, MANAGE 2.1:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST Privacy Framework, Version 1.0: Appendix A, CM.AW-P6, and Appendix B, "Lineage":
  https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.01162020.pdf

*Indicator numbers are this course's. Questions 1–3 test III.A.1, III.C.5 and III.B.2.*
