# Lesson 11.7 · Case build: Larkfield ships the credit model

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The developer's seat (Domain III), from Plan to Release, with the developer's line running on under
Monitor, for version 4 of Larkfield Financial's in-house credit model (Larkfield is fictional). Nothing in this lesson
is new: it assembles the whole development file from the parts Sections 9 to 11 taught, names who owns each part and
what it proves, then opens the file the way an auditor would. It closes the developer's story; Section 12 takes the
deployer's seat.

## The file, part by part

Each stage leaves a document with a named keeper, and nothing ships without its file. The left half was built in
Months 4 to 6; the right half was shipped in Months 7 and 8.

| Part | Stage · month | Owner or keeper | What it proves | Taught in |
|---|---|---|---|---|
| Use case UC-005 | Plan · Month 4 | Luca Benedetti, lending (the model's business owner) | The purpose and the pass marks were set first, before any data | 9.2 |
| Design record | Design · Month 4 on | Yuki Tanabe-Ross's data science team | Why each choice was made, what was rejected, who decided and when; it links the repaired impact assessment and the DPIA | 9.7 |
| Data sheets (one per data set) | Data · Month 4 | Prepared by data science; decided by Luca after privacy and model validation are consulted | The right to use was settled before the fit | 10.1, 10.7 |
| Build log | Build · Month 5 | Kept under the build rules, beside the data sheets | Every version's code, data and settings can be traced | 10.5 |
| Test plan | Test · Month 5 | Written by data science, signed by Ilse Vermeulen's model validation team before training | The pass marks came first | 10.3, 10.7 |
| Test report | Test · Month 6 | Model validation (which also keeps the signed plan) | What the tests found, both failures included; the people whose work it judges never hold the pen | 10.6 |
| Technical documentation | Release · before the Month 7 gate | Larkfield, as provider | That version 4 meets the EU AI Act's requirements; it holds the change plan under which version 4.1 later needs no new assessment | 6.6, 9.8 |
| Model card, version 4 | Release · Month 7 | Drafted by data science, from the test report | The same figures and limits the report found | 3.7, 11.1 |
| Instructions for use | Release · Month 7 | Drafted by data science, for the credit teams | What the people who use the model were told | 6.7, 11.6 |
| Release-gate record | Release · Month 7 | The Executive Risk Committee decides, on the AI Governance Committee's recommendation | Who decided, and on what evidence: conformity by internal control, the declaration of conformity, the digital CE marking and the EU database registration came first | 11.1 |
| Post-market monitoring plan | Release, for Monitor · from Month 8 | Yuki's team | That life after release was planned before release: monthly, per segment and per market, against written triggers | 11.2, 11.6 |

**The written triggers in the plan** (from the model card's monitoring section): a stability index per input (watch at
0.10, act at 0.25); observed defaults within 20 percent of predicted in every segment; approval-rate ratios checked
monthly against 0.80. Crossing the action level or leaving the tolerance sends the model back to the Data stage; a
ratio under 0.80 opens an investigation under the fairness rule. Each alarm names its next step and has a named owner.

## Opened by an auditor

1. **Start with the gate record** (my suggestion, not a rule). It names the decision, who took it and the evidence it
   rested on, so every other document hangs from it.
2. **Then the proof that the controls ran: dates and signatures.** The data sheets approved and the residual risk
   signed off in Month 4; the test plan signed before training in Month 5; both failures kept in the Month 6 report;
   the gate in Month 7, then a four-week shadow run before full use. A complete file with the wrong dates proves
   nothing.
3. **A regulator** sees the file only on a reasoned request. It then asks what Larkfield asked itself under internal
   control: does the file show that the system meets each requirement, and are the design and development process and
   the post-market monitoring that really ran consistent with the file?

## After release, the file keeps growing

- **Month 8:** the monthly check starts (Yuki's team, every segment and market).
- **Month 9:** the income incident (INC-003) was first flagged by credit operations' weekly decline-rate report per
  market. That report is the deployer's own monitoring, not part of the provider's plan. The incident log holds the
  incident from the first alert to its closing (lesson 11.4).
- **Month 10:** the monthly check crossed a written trigger (a stability index of 0.27, past the 0.25 action level;
  self-employed applicants defaulting at 6.2 percent against 3.9 percent predicted), so the model went back to the
  Data stage (lesson 11.2).
- **Month 16:** version 4.1, validated by model validation against version 4's thresholds, with its own test report,
  its card and its technical documentation updated. It fell within the change plan, so no new conformity assessment
  was needed.

## What goes to the deployer

The instructions for use, the same for all three credit teams (Larkfield's own credit operations, Larkfield US and
Larkfield Korea), with notice of planned changes. The technical documentation, with its monitoring plan, stays inside,
with the provider. The credit teams then monitor their own use on the basis of those instructions: that is where the
deployer's seat begins, in Section 12.

## Why the law and the frameworks ask for this file (checked 27 November 2026)

| Source | What it asks |
|---|---|
| EU AI Act, Art. 11(1) and Annex IV | Technical documentation drawn up before a high-risk system is placed on the market or put into service, and kept up to date. Annex IV point 2(f) covers the changes set in advance (the change plan); point 9 holds the post-market monitoring plan |
| EU AI Act, Art. 13(3) | Instructions for use that give, at least, the system's characteristics, capabilities and limits of performance, and the changes the provider set in advance at the initial conformity assessment |
| EU AI Act, Art. 17(4) | For a financial institution, the quality management system is deemed met by its internal-governance rules, except for three points (risk management, post-market monitoring and serious-incident reporting) |
| EU AI Act, Art. 18(1) and (3) | Documentation kept for ten years after the system is placed on the market or put into service; a financial institution keeps it within its financial-services documentation |
| EU AI Act, Art. 21(1) | On a reasoned request, a provider gives an authority the information and documentation that show conformity |
| EU AI Act, Arts. 43(2), 47, 48, 49(1) and Annex VI | For credit scoring, conformity by internal control (no notified body): the provider checks its quality management system, examines the technical documentation against the requirements, and verifies that the design and development process and the post-market monitoring are consistent with it; then the declaration of conformity, the CE marking and registration in the EU database |
| EU AI Act, Arts. 3(23) and 43(4) | A change foreseen at the initial conformity assessment is not a substantial modification, so it needs no new assessment |
| EU AI Act, Art. 26(5) | Deployers monitor the operation of a high-risk system on the basis of its instructions for use |
| EU AI Act, Art. 72 | A post-market monitoring system and plan, part of the technical documentation; the Commission's guidance and template are due by 2 September 2027 |
| EU AI Act, dates | As of November 2026, the high-risk rules apply to credit scoring (an Annex III use) from 2 December 2027 (Art. 113, point (c), as amended in 2026). Larkfield's story is set after that date |
| NIST AI RMF 1.0 (voluntary, United States) | GOVERN 1.4: the risk management process and its outcomes are set through transparent policies, procedures and other controls. GOVERN 2.1: roles and responsibilities are documented and clear. MEASURE 1.3: assessments involve internal experts who were not front-line developers, or independent assessors. MANAGE 4.1: post-deployment monitoring plans are put in place, including input from users and change management |

## The traps

1. **A complete file taken as proof.** Every document is there; nothing shows the controls ran. Look for dated
   sign-offs before the steps they govern.
2. **A part nobody owns.** A document without a named keeper is a document nobody keeps current.
3. **A monitoring plan left until later.** The post-market monitoring plan is part of the technical documentation, so
   it is in the file before release.

## Key terms

- **Technical documentation**: the documents a provider draws up before a high-risk system is placed on the market to
  show how it meets the requirements, kept up to date.
- **Instructions for use**: the information a provider gives deployers about a high-risk system's intended purpose,
  performance, limits, oversight measures and maintenance.
- **Post-market monitoring plan**: the provider's documented plan for collecting and analyzing data on a system's
  performance once it is in use, part of its technical documentation.
- **Release gate**: the point where a body named in policy decides, on evidence, whether a system is released; it ends
  in go, no-go or go with conditions.

## Questions

### Question 1 (the opening case)

An online retailer in Poland is about to release its own credit-limit model. Before the release gate, every document
its AI policy lists is in the development file: data sheets, a test plan, a signed test report and a model card. The
head of data science says that a complete file proves the controls were followed. Which check would BEST show that
each control ran at the point the AI policy requires?

- A. Check that every sign-off is dated before the step it governs, such as training
- B. Check that every document follows the headings of the retailer's own templates
- C. Ask the head of data science to confirm in writing that every step was followed
- D. Rerun the final tests on the sealed test set and match the report's figures

**Key: A.**

- A (right): a control that ran leaves a trace in time: a data sheet approved before the fit, a test plan signed
  before training, a gate record dated before release. Checking that each sign-off comes before the step it governs
  separates controls that ran from documents written afterward to fill the file.
- B (wrong): matching headings shows the file is complete and tidy, which is what the head of data science already
  claims. A file can follow every template and still have been written after the fact, so this check says nothing
  about when anything ran.
- C (wrong): a written confirmation from the person whose team built the model is self-report, the evidence an
  auditor trusts least. It adds a signature, but not a date that shows the control came before the step it governs.
- D (wrong): rerunning the tests tempts, because matching figures look like strong proof. Yet they show only that the
  model scores the same today; they cannot show that the pass marks were fixed before training or that the plan was
  signed before anyone saw the results.

*The pattern:* a file proves that the controls ran when the policy requires only through its dates and signatures.
Completeness, templates and the builders' own word all describe the file, and a rerun shows the results can be
repeated today; only the order of the sign-offs shows the process.

### Question 2 (pause and answer)

Suppose that in Month 7, while Larkfield Financial assembles the development file for version 4 of its in-house
credit model, a project manager proposes that the data science team that built the model keep the whole file, the
test report included, so that one team answers for every document. What is the MAIN problem with the proposal?

- A. Data science will be too busy retraining to keep the documents current after release
- B. The EU AI Act requires every document in the file to have a different named keeper
- C. The team whose work the report judges would then hold the record of its own failures
- D. Internal audit should keep the file, as the one function independent of every team

**Key: C.**

- A (wrong): workload is a fair concern, but a side issue. Even a team with time to spare should not hold the record
  that judges its own work, so freeing up data science would leave the real flaw in place.
- B (wrong): no such rule exists. The EU AI Act asks the provider to draw up the technical documentation and keep it
  up to date (Art. 11(1)); it does not give each document a different keeper. Who keeps which part is the
  organization's own decision, set in its policy.
- C (right): the test report is the validators' verdict on the model, failures included. If the team that built the
  model kept it, the people the report judges would hold the pen on it, and the report would lose the independence
  that makes it evidence. At Larkfield, model validation keeps the report and the signed plan; data science keeps the
  design record.
- D (wrong): internal audit tempts, because it is independent of every team. Yet an audit function that kept the file
  would then be checking its own records, and would lose the independence it needs to audit them. Audit reads the
  file; the named owners keep their parts current.

*The pattern:* every part of a file has a named keeper, chosen so that no team holds the record that judges its own
work. The qualifier MAIN points to the decisive flaw. (This proposal is a hypothetical; Larkfield is fictional.)

### Question 3 (pause and answer)

A software company in Portugal provides a high-risk credit-scoring model to several small consumer lenders, which
deploy it, and the EU AI Act's high-risk rules apply. It recalibrates the model within the change plan written into
its technical documentation, a change
foreseen at its initial conformity assessment, so no new assessment is needed. It updates its technical documentation
but plans to tell the lenders nothing, since nothing substantial has changed. What is the BEST response?

- A. Agree, since a change foreseen in the change plan needs no notice to anyone
- B. Update the instructions for use and tell the lenders before they rely on it
- C. Run a new conformity assessment first, so the lenders can rely on the change
- D. Notify the market surveillance authority of the change before the lenders rely on it

**Key: B.**

- A (wrong): agreeing tempts, because the change needs no new conformity assessment. Yet that settles only the
  assessment. The lenders still run the model on the instructions they were given, which now describe a version that
  is gone, so they would rely on figures that are out of date.
- B (right): the instructions for use describe the system's performance and the changes the provider set in advance
  at the initial conformity assessment (Art. 13(3)(b)–(c)). After a recalibration, the provider updates them and
  tells the lenders before they rely on the new version, so each lender can use and monitor it on accurate
  instructions (Art. 26(5)).
- C (wrong): a change foreseen at the initial conformity assessment is not a substantial modification (Art. 3(23); for
  a system that keeps learning, Art. 43(4)), so no new assessment is due. Running one anyway costs time and still
  leaves the lenders' instructions out of date.
- D (wrong): telling the authority tempts, because it feels like the careful route. Yet a foreseen change is not a
  substantial modification, so there is nothing new for an authority to assess; it sees the documentation on a
  reasoned request (Art. 21(1)). The lenders, who use the model, would still work from out-of-date instructions.

*The pattern:* the conformity question and the information duty are separate. A planned change may need no new
assessment and still has to reach the deployers through the instructions for use. The question says the high-risk
rules apply; as of November 2026 they reach Annex III systems such as credit scoring from 2 December 2027 (Art. 113).

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689, Arts. 3(23), 11, 13, 17(4), 18, 21, 26(5), 43, 47, 48, 49, 72 and 113 and
  Annexes IV and VI, consolidated version of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), GOVERN 1.4, GOVERN 2.1, MEASURE 1.3 and MANAGE 4.1:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*The template that comes with this note gives the whole development file as a checklist. Larkfield Financial is a
fictional company used throughout this course. Indicator numbers are this course's.*
