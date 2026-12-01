# Lesson 13.6 · Secondary uses and downstream harms

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Monitor stage, in the deployer's seat, in Month 13: Larkfield's hiring screener has ranked job
applicants since Month 5. The forecasting this lesson teaches belongs earlier, at the Decide stage, before first use.

**The idea.** A tool approved for one job is approved for that job only. Everything is measured from the intended
purpose: forecast the uses beyond it before anyone tries them, control them so they are hard to start and easy to
see, send any new use back through intake, and when one happens anyway, contain it first.

## The path from purpose to response (Larkfield, fictional)

| Station | The question | The hiring screener |
|---|---|---|
| **Purpose** | What was it built and tested for? | Ranking applicants for open jobs; tested on job applicants |
| **Forecast** | Which uses beyond it are foreseeable, and what harm would they do? | HR ranking its own staff, on people the model was never tested on |
| **Control** | What makes a new use hard to start and easy to see? | Prevent: a not-for list, access limits, the permitted use in the contract. Detect: use logging, trained users and AI champions |
| **Reassess** | Has anyone proposed a new use? | Intake for any new use; classify again and assess again for the new people |
| **Respond** | It happened anyway: what now? | Stop the use, tell the people affected, have people remake the decisions; then assess, involve, document |

## Forecasting a secondary use: four questions

Ask them before first use, at the Decide stage, and again whenever the setting changes.

| Question | What it looks for | The screener's answer |
|---|---|---|
| **Purpose** | What the system was built, tested and approved for, so that "outside" has an edge | Rank applicants for open jobs |
| **Reach** | Who can open it, and who sits close enough to borrow it | It is owned by HR, so every HR team sits nearby |
| **Data** | What it holds, and about whom | A score from 0 to 100 on everyone it ranks |
| **Incentives** | Who gains from a shortcut, and when | A restructuring that wants a fast list |

Forecast: HR uses the screener to rank its own staff. The harm: decisions about people's jobs (ranking staff for
redeployment is itself a listed high-risk employment use under the EU AI Act), made with a model never tested on
people who are not applying for a job. That is **downstream harm**: it lands on people the original assessment never
looked at.

The provider has its own version of this duty. Under the EU AI Act, the provider's risk management must estimate the
risks of **reasonably foreseeable misuse** (Art. 9(2)(b)), and its instructions for use must state the known or
foreseeable circumstances, including such misuse, that may lead to risks (Art. 13(3)(b)(iii)). The deployer forecasts
what its own setting invites, which the provider cannot see. The NIST AI Risk Management Framework asks organizations
to anticipate the risks of using AI systems beyond their intended use (AI RMF 1.0, section 5.2) and to document
intended purposes, context and expected impacts (MAP 1.1, MAP 5.1).

## Controls that reduce the harm

The lesson's recommendation: write the not-for list first, because every other control points at it.

| Control | Kind | What it does |
|---|---|---|
| **A written not-for list** | Prevent | Names the uses that are out of bounds (for the screener: current staff, promotion, performance), so nobody can say they did not know |
| **Access limits** | Prevent | Only the people the intended purpose needs can run it (for the screener: its recruiters and hiring managers) |
| **Contract terms** | Prevent | The permitted use is written into the vendor contract, and a new use needs both parties' agreement |
| **Use logging** | Detect | Every run records who started it, on which list, for what; a ranking of people who never applied stands out |
| **Training and AI champions** | Detect | Users and the champions in each business line know what a new purpose looks like and whom to tell |
| **Intake for any new use** | Gate | No new purpose without the use-case intake (lesson 3.6): it catches a new use before anyone is affected |

Intake catches a new use before it starts; logs and champions catch one that is already running.

## What a new purpose triggers

- **Back to Decide.** A new purpose sends the system back to the Decide stage: classify it again, and run a new or
  updated impact assessment for the people the new use will touch (lesson 12.7 for the deployer's assessment).
- **EU AI Act, as of November 2026.** The *intended purpose* is the use the provider intends, including its context and
  conditions, as stated in its instructions for use, promotional material and technical documentation (Art. 3(12)).
  A deployer can become the provider of a high-risk system, with every provider duty:
  - by changing the intended purpose of a system that was **not** high-risk (a general-purpose system included) so that
    it becomes high-risk (Art. 25(1)(c));
  - by making a **substantial modification** to a high-risk system that stays high-risk (Art. 25(1)(b)); a substantial
    modification includes a change to the intended purpose the system was assessed for (Art. 3(23)), and recital 128
    treats a system whose intended purpose changes as a new system needing a new conformity assessment. The
    Commission's guidance on substantial modification is still being prepared, so this is the likely reading, not a
    settled rule (lesson 6.3).

  Whatever the answer on that point, a deployer of a high-risk system must use it according to its instructions for
  use (Art. 26(1)). These rules apply to Annex III systems, hiring tools included, from **2 December 2027** (moved from
  2 August 2026 by Regulation (EU) 2026/1744). Larkfield's story is set after that date.
- **A vendor's not-for clause is not a control by itself.** Under the Act, the original provider must cooperate with a
  party that becomes the new provider, unless it clearly said the system must not be turned into a high-risk system
  (Art. 25(2), as amended). Such a statement changes who must help; it does not stop anyone from misusing the system.
- **Privacy law.** Personal data collected for one purpose may not be further processed in a way incompatible with it
  (GDPR Art. 5(1)(b), purpose limitation). Whether a new purpose is compatible is weighed on the link between the
  purposes, the context and people's expectations, the nature of the data, the consequences and the safeguards (Art.
  6(4)); lesson 4.2.

## Larkfield's two secondary uses

| | UC-007, Month 8 | INC-007, Month 13 |
|---|---|---|
| **What** | A proposal to price a new life and income cover with loan and open-banking data | HR's restructuring team used the screener to rank 120 collections employees for redeployment |
| **Route** | Came through intake | Never came through intake |
| **Why it was a problem** | A new purpose for the data (it fails the compatibility test, lesson 4.2), a listed high-risk use (life insurance pricing), and a product Larkfield does not sell | A purpose the screener was never tested for, on people it was never tested on; ranking employees for redeployment is itself a listed high-risk employment use |
| **Caught by** | Intake, which turned it away before anyone was affected | An AI champion, after it had begun |
| **Response** | Rejected, with reasons | Use stopped; the 120 employees told; the decisions remade by people without the scores |

**The response to INC-007, step by step.** Harm was still happening, so containing it came first: that is the one
exception to the order "assess, involve, document, then act". Once the use had stopped, the order resumed: the 120
employees were told, people remade the decisions, and risk R-07 (use beyond the intended purpose, on the risk register
since Month 5) went back for review after the incident. Who else is told is lesson 13.7's; switching a system off or
restricting it is lesson 13.8's.

## The four traps

- **"The tool is already approved."** Approval covers one purpose and the people it was assessed on, never every use.
- **A new purpose filed as a minor configuration change.** The file, the setting or the button is never the risk; the
  purpose and the people are. A new purpose goes through intake.
- **Harm assessed only for the original population.** A new use reaches new people; assess them.
- **A vendor's not-for clause relied on with no internal control.** Back it with access limits, use logging and
  intake.

## Questions

**Question 1 (the opening question).** An Austrian insurer bought a vendor's model that flags motor-insurance claims
for fraud review. The motor use was assessed and approved. The home-insurance team now wants the same model to score
home-insurance claims from next week, arguing that the tool is already approved and only the input file changes. What
should the AI governance team do FIRST?

- A. Allow the home-claims use, and review its fraud flags monthly for one quarter
- B. Treat home claims as a new use: intake, then an assessment for home customers
- C. Ask the vendor to confirm in writing that the model works as well on home claims
- D. Log it as a configuration change and test that the new input file loads cleanly

**Key: B.**
- A: Approval attaches to the use that was assessed: motor claims and motor customers. Watching home claims after
  launch is useful later, but it observes harm instead of checking the new use before anyone is scored, so the
  qualifier FIRST rules it out.
- B (correct): Home claims are a new purpose with a new population, so the use goes back through intake, is classified
  again and is assessed for home-insurance customers before the model scores any claim. NIST asks organizations to
  anticipate the risks of use beyond the intended use and to map context again as uses change.
- C: A vendor's written assurance is a useful input to the assessment, but relying on it alone is blind reliance: the
  insurer, as the organization using the model, still has to assess the new use in its own context and for its own
  customers.
- D: Treating a new purpose as a configuration change is the trap. Whether the file loads is a technical test; the
  risk lies in a model built and tested on motor claims now judging a different kind of claim and different people.

**Question 2 (pause and answer).** An American warehouse operator bought a vendor's driver-safety scores to coach its
forklift drivers. Shift managers have begun using the weekly scores to decide which drivers lose shifts, and 40
drivers lost shifts last month. The governance team learns of it today. What should the governance team do FIRST?

- A. Assess the shift use as a new use case before deciding whether it may continue
- B. Tell the 40 drivers that the scores were used in setting their shifts
- C. Stop using the scores for shifts and keep a record of the decisions they drove
- D. Ask the vendor to test whether the scores predict how well drivers work shifts

**Key: C.**
- A: Assessing before acting is the usual governance order, which is why it tempts. Here the scores are deciding
  shifts now, so the harm continues while the assessment runs; when harm is ongoing, containment comes first and the
  assessment follows.
- B: The 40 drivers should be told, but telling them first leaves the scores deciding next week's shifts. Notice
  follows containment, together with a review of the decisions already made.
- C (correct): The scores are being used for a purpose they were not bought or assessed for, and drivers are losing
  shifts now. Stopping that use contains the harm, and keeping the record of which decisions the scores drove lets
  people review and remake them. Assessment and notice follow.
- D: Validating the scores for shift decisions could be part of a later assessment, but it treats the new use as a
  performance question while drivers keep losing shifts, and it leaves to the vendor a decision that belongs to the
  company.

## Key terms

- **Intended purpose:** the use for which the provider designs an AI system, including its context and conditions, as
  stated in its instructions, documentation and promotional material (EU AI Act Art. 3(12)).
- **Secondary use:** using an AI system, its outputs or its data for a purpose other than the one for which it was
  designed, assessed or authorized.
- **Function creep:** the gradual widening of a system's or its data's use beyond the purpose it was introduced for,
  in small steps that nobody reviews.
- **Reasonably foreseeable misuse:** use of an AI system that is not in line with its intended purpose but may result
  from reasonably foreseeable human behavior or from its interaction with other systems, other AI systems included (EU
  AI Act Art. 3(13)).
- **Downstream harm:** harm that occurs later in the chain of use, often to people or in contexts the developer or
  deployer did not consider.
- **Purpose limitation:** the rule that personal data is collected for specified, explicit and legitimate purposes and
  not further used in a way incompatible with them (GDPR Art. 5(1)(b)).

## Primary sources (links only)

- Regulation (EU) 2024/1689 (EU AI Act), as amended by Regulation (EU) 2026/1744: Arts. 3(12), 3(13), 3(23), 9(2)(b),
  13(3)(b)(iii), 25(1)–(2), 26(1), Annex III points 4 and 5(c), recital 128:
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2016/679 (GDPR), Arts. 5(1)(b) and 6(4): https://eur-lex.europa.eu/eli/reg/2016/679/oj
- NIST AI 100-1, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, January 2023: section 5.2 (p. 25),
  MAP 1.1 (p. 26), MAP 5.1 (p. 27), MANAGE 2.4 (p. 32): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's: this lesson teaches IV.C.5.*
