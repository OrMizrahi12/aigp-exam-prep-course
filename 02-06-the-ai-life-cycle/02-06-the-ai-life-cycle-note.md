# Lesson 2.6 · The AI life cycle: the map the exam hangs on

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Every AI system moves along one track of ten stages, and every exam scenario lands somewhere on it.
Exam stems rarely name the stage. Find it from two facts: **is the system already in use**, and **who is acting, on
whose system**. Once you know the stage and the seat, the right answer is much easier to find.

## The track: ten stages, two seats

| # | Stage | What happens there | Seat | Cue words in a scenario |
|---|---|---|---|---|
| 1 | **Plan** | A business problem is named; is AI the right tool at all? The use case enters the inventory | Developer | "is considering", "business case", "whether to use AI", "proposal" |
| 2 | **Design** | Requirements, architecture and model choice, how people will oversee it, metrics and thresholds, impact assessment | Developer | "requirements", "choosing a model", "sets a threshold", "before any training" |
| 3 | **Data** | Collecting, buying, labeling and cleaning data; the right to use it; quality, lineage, provenance | Developer | "collects", "buys a data set", "labels", "consent for this use", "where the records came from" |
| 4 | **Build** | Training a model, or fine-tuning an existing one, and assembling the system around it | Developer | "trains", "fine-tunes", "tuning", "the model is being developed" |
| 5 | **Test** | Validation on data the model has never seen; accuracy, bias, security and robustness tests before release | Developer | "held-out data", "bias testing", "before release", "red team before launch" |
| 6 | **Release** | The release gate: documentation finished, sign-off, instructions for deployers; the developer hands the system over | Developer | "ready to ship", "model card", "release criteria", "places on the market" |
| 7 | **Decide** | The deployer's go or no-go: the use-case context, options, its own impact assessment, the contract | Deployer | "is evaluating a vendor", "procurement", "pilot to decide", "before buying" |
| 8 | **Deploy** | Rollout and integration, training staff, telling the people affected, the first weeks in use | Deployer | "rolls out", "integrates", "trains staff", "first weeks", "tells customers" |
| 9 | **Monitor** | The system in use: drift, complaints, incidents, audits, maintenance and retraining schedules | **Both** | "after six months", "drift", "complaints", "incident", "audit", "vendor update" |
| 10 | **Retire** | Switching off, rolling back, restricting to a region, replacing; what happens to the data and the people who relied on it | Deployer (a provider's own withdrawal or recall is Monitor) | "switch off", "suspend use", "stop using it after a recall", "roll back", "restrict to one region", "decommission" |

- **Two seats.** Plan to Release is mainly the developer's work (exam Domain III); Decide to Retire is mainly the
  deployer's (Domain IV). Domains I and II apply at every stage.
- **The developer does not leave at Release.** It keeps watching its system across all its customers, so Monitor is
  examined from both seats: the developer watches the system everywhere, the deployer watches its own use.
- **One organization can sit in both seats** (it builds a model and uses it). The clue is who is acting, on whose
  system.
- **The track loops.** A retraining sends the system back to the Data stage; a vendor's model change sends the
  deployer back to Decide. A system can be retired at any point while it is in use.

## The frameworks' words

The exam uses the frameworks' wording, never this course's ten labels. How they line up:

| This course | OECD AI Recommendation (2024 wording) | NIST AI RMF 1.0 (life-cycle figure) | ISO/IEC 22989 (life-cycle stages) |
|---|---|---|---|
| Plan, Design | plan and design | Plan and Design | Inception; Design and development |
| Data | collect and process data | Collect and Process Data | inside Design and development |
| Build | build model(s) and/or adapt existing model(s) | Build and Use Model | inside Design and development |
| Test | test, evaluate, verify and validate | Verify and Validate | Verification and validation |
| Release, Deploy | make available for use/deploy | Deploy and Use | Deployment |
| Decide | not named | not named | not named (Inception, seen from a deployer) |
| Monitor | operate and monitor | Operate and Monitor | Operation and monitoring; Continuous validation; Re-evaluation |
| Retire | retire/decommission | no stage of its own (decommissioning sits under the Govern function) | Retirement |

- **OECD:** seven phases; they "often take place in an iterative manner and are not necessarily sequential", and a
  system may be retired at any point during operation and monitoring. Anyone who plays an active role in the life
  cycle is an **AI actor**.
- **NIST:** six stages drawn as a circle. Test, evaluation, verification and validation (**TEVV**) is described as a
  regular process **throughout** the life cycle, so a test can happen at any stage: the word "test" names an
  activity, not a stage.
- **ISO/IEC 22989:** eight stages, with no separate data stage and three stages after deployment. The stage names
  above are taken from the standard's table of contents (public preview); this note does not reproduce the standard's
  text. The standard is free: ISO's store lists it at CHF 0 (checked 27 November 2026), and you still order it
  through the store under ISO's license terms.
- **EU AI Act signposts:** placing a system on the market (making it available in the EU for the first time) or
  putting it into service (supplying it for first use, or using it for one's own purposes) marks Release (Regulation
  (EU) 2024/1689, Art. 3(9) and 3(11)).

## Larkfield Financial (fictional) at the start of Month 4

| System | Stage | Why |
|---|---|---|
| Credit model, the version in use | Monitor, both seats | Larkfield built it and uses it; it has scored applicants for over a year |
| Credit model, version 4 | Plan | The retraining on two more years of loan data has just been proposed |
| Hiring screener | Decide | Formal procurement is under way, after Human Resources had already run a trial with no decision |
| Customer assistant | Decide | Three model options are being compared before a go or no-go |
| Identity check | Monitor | In use for years; a bought system at Monitor is where a vendor's change lands first |

## Drill: which stage is this?

| Case (stage not named) | Stage and seat | The cue |
|---|---|---|
| A hospital team picks which scans to pull from five years of records and checks that patients' consent covers this use | Data · developer | "consent covers this use" |
| A software company's red team spends the week before launch trying to make its new screening model fail | Test · developer | "before launch" |
| An insurer's claims model has run for a year; a new law bars it in one country, so the insurer switches it off there | Retire (for that country) · deployer | "switches it off there" |
| A team is still choosing between two vendors' tools | Decide · deployer | "choosing between vendors" |

## Key terms

- **AI life cycle:** the stages an AI system passes through from planning to retirement; in this course Plan, Design,
  Data, Build, Test, Release, Decide, Deploy, Monitor and Retire. The stages repeat and loop.
- **Developer:** the organization that designs, builds, trains or substantially changes an AI model or system.
- **Deployer:** an organization or person that uses an AI system under its own authority in a professional capacity.
- **AI actor:** in the OECD's terms, anyone who plays an active role in an AI system's life cycle, including those
  who deploy or operate it.
- **TEVV:** test, evaluation, verification and validation: in the NIST framework, the checking tasks performed at
  every stage of the life cycle rather than at one.

## The trap

A scenario often carries a word that points at the wrong stage: **test**, **pilot**, **review**. Testing after months
in use is monitoring; a pilot to choose a vendor is Decide; a review after an incident is Monitor. Ignore the loud word
and read the two facts: is the system already in use, and who is acting, on whose system? Then the qualifier tells you
what that seat should do at that stage.

## The question from the lesson

**Question 1.** Brenmouth City Council has used a vendor's chatbot for eight months to answer residents' questions. After complaints rise, the council's team runs a fresh set of test questions through the chatbot and compares the answers with the results the vendor showed before the purchase. Which life-cycle stage BEST describes the team's work?

- A. Testing the system before it is released for use
- B. Deciding whether to use the system and on what terms
- C. Deploying the system and training the staff who use it
- D. Monitoring and assessing the system while it is in operation

**Answer: D.** Correct. The chatbot is in use, and the council, as deployer, is checking how it performs in its own service after complaints. Periodic testing during operation is monitoring; NIST places test, evaluation, verification and validation across the whole life cycle.
- **A:** The word test points here, but pre-release testing is the developer's work, here the vendor's, before the system is released. The chatbot has been in use for eight months, so that stage is long past; testing during operation is part of monitoring.
- **B:** The council decided to use the chatbot before the purchase. This check may later send it back to that decision, but the work described is checking a system that is already in use.
- **C:** Deployment is the rollout: integrating the system, training staff and telling residents in the first weeks. Eight months of use and a periodic check of the answers place the work later.

## Pause and answer

**Question 2.** In Month 10, monitoring of Larkfield's credit model shows that it predicts too few defaults for self-employed applicants, and the agreed retraining trigger is reached. The data science team's first task is gathering the latest repayment history and checking that it is complete and fit for training. Which life-cycle stage BEST describes where the credit model now is?

- A. Monitor, because the shift in defaults was detected during operation
- B. Data, because records are being gathered and checked before training
- C. Build, because the model is about to be retrained on newer outcomes
- D. Decide, because Larkfield must choose again whether to keep using it

**Answer: B.** Correct. Retraining sends the system back through the life cycle, starting at Data: the latest records are gathered and checked for completeness and fitness before any training. The cue is gathering and checking records before training.
- **A:** Monitoring is where the problem was found, and it continues for the version in use, but the work the stem describes is gathering and checking data for a retraining. Reaching a trigger at Monitor sends the system back to an earlier stage.
- **C:** Retraining happens at Build, but only once the data is ready. The stem describes the step before it, so this is the right stage at the wrong moment.
- **D:** Decide is a deployer's go or no-go on a system it is evaluating. Larkfield built this model and is not weighing options to buy or adopt; it is preparing data to retrain its own model.

**Extra question (this note only).** The NIST AI Risk Management Framework links most AI actor tasks to particular stages of the AI life cycle. Which group of tasks does it describe as performed throughout the life cycle rather than at one stage?

- A. Planning and designing the system's purpose and context
- B. Collecting, cleaning and documenting the training data
- C. Test, evaluation, verification and validation, known as TEVV
- D. Operating the system and monitoring its outputs

**Answer: C.** Correct. NIST says TEVV tasks are performed throughout the AI life cycle: in design, planning and data, in model building, in deployment and in operations.
- **A:** Plan and Design is the first stage on NIST's life-cycle figure, where risk management should ideally start. These tasks belong to that one stage.
- **B:** Collect and Process Data is a stage of its own on NIST's figure, and these tasks belong to it.
- **D:** Operate and Monitor is the last stage on NIST's circle. It runs for a long time, but it is still one stage, not a process across all of them.

## Primary sources

- OECD, Recommendation of the Council on Artificial Intelligence, OECD/LEGAL/0449 (amended 2024), Section I
  (definitions), https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Section 2, Figures 2 and 3, Appendix A,
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- ISO/IEC 22989:2022, Artificial intelligence concepts and terminology, clause 6 (catalog page; free of charge),
  https://www.iso.org/standard/74296.html
- EU AI Act, Regulation (EU) 2024/1689, Art. 3(9) and 3(11), on the Commission's AI Act Service Desk,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
