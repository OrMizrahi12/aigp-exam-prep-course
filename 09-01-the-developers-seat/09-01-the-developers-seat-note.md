# Lesson 9.1 · The developer's seat, and how to tell the stage from a scenario

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Domain III of the exam governs AI development: what a developer does to its own system, from the first
plan to release and the watch that continues after it. Before you read any option, read the scenario three times:
**who acts, on whose system** (the seat), **is the system in use yet** (which side of Release), and **what happened
last** (the stage). Then ask what governance owes at that stage, from that seat: the right option is usually that duty.

## Domain III on the track

| Stretch of the life cycle | Course section | Competency (our numbering) | What governance owes there, in the developer's seat |
|---|---|---|---|
| Plan, Design | Section 9 | III.A, design and build | A defined use case; an impact assessment that covers every market and group; requirements, oversight, metrics and thresholds; all before any training |
| Data, Build, Test | Section 10 | III.B, data, training and testing | The right to use the data and data fit for the purpose; a training and test plan; accuracy, bias, security and interpretability tests; records of all of it |
| Release | Section 11 | III.C, release, monitoring and maintenance | A release gate; a model card; conformity where the law requires it; instructions for use for deployers |
| Monitor (the developer's own line) | Section 11 | III.C | Watching the system across all its users, a schedule and triggers for retraining, incidents, public disclosures |

Domain III carries 21 to 25 of the exam's scored questions (Body of Knowledge, version 2.1).

**What changes in the developer's seat.**
1. **You make the choices everyone downstream inherits**: the purpose, the data, the model and its tests. Governance
   therefore works before anyone is affected, through assessments, requirements and test plans.
2. **You cannot decide how each deployer will use the system.** Your levers are documenting, instructing and warning:
   the intended purpose, the known limits, the instructions for use.
3. **The seat outlasts Release.** The developer keeps watching its system across all its customers (under the EU AI
   Act, a provider's post-market monitoring), and a retraining sends the system back to the Data stage.
4. **One organization can hold both seats.** Larkfield builds its credit model (developer) and uses it (deployer), so
   the seat always comes from who acts, on whose system.

## The three reads

| Read | The question | Clues in a stem | What it settles |
|---|---|---|---|
| 1 | Who acts, on whose system? | "built", "trains", "its own model", "changes the model" (developer) · "bought", "a vendor's", "uses it in its work", "procures" (deployer) | The seat, and so which half of the track the answer can come from |
| 2 | Is the system in use yet? | "before any training", "before launch", "not yet released" (ahead of Release) · "has run for a year", "after go-live", "since launch" (beyond it) | Which side of Release |
| 3 | What happened last? | The newest event in the story | The stage. A loud word elsewhere (test, pilot, review, release) can be a decoy |
| Then | What is owed here? | The duty of that stage, for that seat | The shape of the right option |

The three reads open up the first two of the four moves used in the clinics (idea and stage, seat, qualifier,
eliminate). Take the seat first: it rules out half the track before you have seen an option.

## Cue words for every stage

| Stage | Seat | Cue words in a scenario |
|---|---|---|
| Plan | Developer | "is considering", "business case", "whether to use AI", "use-case intake", "proposal" |
| Design | Developer | "requirements", "architecture", "choosing a model", "decides how people will review", "sets a threshold", "impact assessment before training" |
| Data | Developer | "collects", "buys a data set", "labels", "scrapes", "consent for this use", "where the records came from" |
| Build | Developer | "trains", "fine-tunes its own model", "features", "tuning" |
| Test | Developer | "validation set", "held-out data", "bias testing", "before release", "red team before launch" |
| Release | Developer | "ready to ship", "model card", "release criteria", "conformity", "instructions for deployers", "places on the market" |
| Decide | Deployer | "is evaluating a vendor", "procurement", "contract", "pilot to decide", "before buying" |
| Deploy | Deployer | "rolls out", "integrates", "trains staff", "first weeks", "tells customers" |
| Monitor | **Both** | "after six months", "drift", "complaints", "incident", "audit", "retraining schedule", "vendor update" |
| Retire | Deployer (a provider's own withdrawal or recall is Monitor) | "switch off", "suspend use", "stop using it after a recall", "roll back", "restrict to one region", "replace", "decommission" |

## Larkfield on the track (fictional company)

| Story | Read 1: seat | Read 2: in use? | Read 3: last event | Stage | What is owed |
|---|---|---|---|---|---|
| Month 4: the first impact assessment for version 4 misses Korea, the appeal route and older applicants; the governance team repairs it | Larkfield's own teams, its own model: developer | No, nothing is trained yet | The assessment | **Design** | A review that covers every market and group |
| Month 6: tests find a leaking feature and older applicants approved far less often; the product owner wants to release first | Same builders: developer | No, nothing is released | A test result | **Test** | A fix before the release gate ("release" was only the loud word) |
| Month 8: the identity check's vendor switches to a new matching model without telling Larkfield; Larkfield's monitoring flags it on day 9 | The vendor's system: Larkfield is the deployer | Yes | A monitoring flag | **Monitor** (deployer) | A deployer's moves: watch its own use, press the vendor, log the incident |
| Opening question: the data science team compares predicted and observed defaults every month | The builders: developer | Yes | A monthly check | **Monitor** (developer) | Watching across every market, with a retraining schedule |
| Pause and answer: version 4 trained and tested, nobody relies on it yet | The builders: developer | No | Tests passed | **Release** | The release gate, a model card, instructions for use |

## The trap

Exam stems name a team ("the data science team", "the vendor", "the credit operations team"), never a seat, and one
organization often holds both seats. Many wrong options rest on one idea: **once a system is in use, it belongs to the
deployer.** A developer keeps governing the system it released: monitoring it, retraining it, handling its incidents.

## Key terms

- **Developer**: the organization that designs, builds, trains or substantially changes an AI model or system.
- **Seat**: the course's word for the role an organization plays in a scenario: the developer's seat covers Plan to
  Release (Domain III), the deployer's seat Decide to Retire (Domain IV); Monitor is examined from both, and one
  organization can hold both seats.
- **Post-market monitoring**: the provider's systematic collection and review of data on a system's performance after
  it is on the market, to detect problems and take corrective action.
- **Instructions for use**: the information a provider gives deployers about a high-risk system's intended purpose,
  performance, limits, oversight measures and maintenance.
- **Stage cue**: a word or fact in a scenario that places it on a life-cycle stage without naming the stage.

## Questions

### Question 1 (the opening question)

Larkfield Financial's credit model, version 4, now scores loan applications in the EU, the US and Korea. Every month,
the data science team that built it compares the defaults the model predicted with those observed in each market, and
checks the results against its written retraining schedule. Which stage and seat BEST describe the data science
team's work?

- A. Test, in the developer's seat: predictions are being checked against outcomes
- B. Deploy, in the deployer's seat: the model is still in its first months of use
- C. Monitor, in the deployer's seat: the model is now in use in three markets
- D. Monitor, in the developer's seat: its builders watch it in every market

**Answer: D.**
- A: Comparing predictions with outcomes sounds like testing, and the seat is right, but Test ends at Release. This
  model already scores real applications, so the check happens in use; the qualifier BEST rules out a stage the system
  has already left.
- B: Deploy is the rollout: integration, staff training and notices in the first weeks of use, and it is a deployer's
  stage. Nothing here is a rollout, and the team acting is the one that built the model, so neither the stage nor the
  seat fits.
- C: The model is in use, which is why Monitor tempts, but the seat comes from who acts on whose system. The data
  science team built the model and is watching it; the credit teams that use it are not the actors in this story.
- D: Correct. The builders are watching their own model in operation, in every market and against a retraining
  schedule. That is Monitor in the developer's seat: the developer keeps watching its system across all its users
  after Release.

*Why:* Monitor is examined from both seats. A developer keeps watching what it released, and a retraining it triggers
sends the system back to the Data stage. NIST's framework expects post-deployment monitoring plans and monitoring in
production. Under the EU AI Act, a provider of a high-risk system runs post-market monitoring based on a plan in its
technical documentation (Art. 72); as of November 2026, the high-risk rules for Annex III systems such as credit
scoring apply from 2 December 2027. Lesson 11.2 goes deeper.

### Question 2 (pause and answer)

Larkfield's data science team has trained version 4 of the credit model, and its tests on held-out data have passed.
Larkfield's underwriters and its US and Korean credit teams will start relying on the model soon; none of them has used
it yet. What should the data science team do NEXT?

- A. Repeat the bias tests on fresh held-out data before anyone may sign off
- B. Pass the release gate, with a model card and instructions for use
- C. Ask each credit team to decide, under its market's rules, whether to adopt it
- D. Compare predicted and observed defaults in each market against the retraining plan

**Answer: B.**
- A: The tests have already passed, so repeating them sends the model back a stage for no reason the facts give. The
  qualifier NEXT asks for the step that follows testing, which is the release decision.
- B: Correct. Trained, tested and not yet in use puts the model at Release. The developer's step is the release gate,
  with the documents the people relying on it need: a model card and instructions for use for each team.
- C: Whether to adopt the model in a market is each credit team's decision, in the deployer's seat at the Decide
  stage. It depends on what the developer hands over first, so it cannot be the data science team's next step.
- D: Comparing predicted and observed defaults is the developer's monitoring, but it needs a model in use. Nobody
  relies on version 4 yet, so monitoring cannot come next.

*Why:* the wrong options are right actions at the wrong stage (repeating tests, monitoring) or for the wrong seat
(adopting the model). Under the EU AI Act, a high-risk system must come with instructions for use for deployers
(Art. 13); as of November 2026, that requirement applies to Annex III systems such as credit scoring from 2 December
2027. Lesson 11.1 goes deeper.

## Primary sources

- IAPP, AIGP Body of Knowledge, version 2.1 (effective 2 February 2026), Domain III (read it on the IAPP's site; this
  note describes it in its own words): https://iapp.org/certify/aigp/
- EU AI Act, Regulation (EU) 2024/1689, consolidated text: Art. 3(3) and 3(4) (provider, deployer), Art. 13
  (transparency and instructions for use), Art. 72 (post-market monitoring), Art. 113 (dates of application),
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), MEASURE 2.4 (p. 29), MANAGE 1.1 (p. 32) and
  MANAGE 4.1 (p. 33), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
