# Lesson 13.8 · Deactivating or localizing a system

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Retire stage, in the deployer's seat, Months 13 to 17 of the story. Retiring a system does not
always mean ending it: it can mean pausing it, rolling it back or narrowing where it runs. Larkfield Financial (a
fictional lender and insurer) does all three with two of its systems: the customer assistant, built on Aldermoor's
model, and the hiring screener bought from Sievewell.

**The idea.** An off switch is only as good as the plan behind it. The deactivation policy is written before anyone
needs it, so that on the day the switch can be used at once, the work goes on, the right people hear in the right
order, the evidence survives, and the system comes back only on the deployer's own evidence.

## The deactivation policy in five parts

| Part | What it says | Example |
|---|---|---|
| 1 · Triggers | When the switch is considered: an action level crossed, an incident hurting people, a law the system no longer meets | Larkfield's 0.80 trigger on the screener's quarterly check |
| 2 · Who decides, who acts | The body that approved the system decides; named people may use the **kill switch** at once in an emergency and report straight after | Larkfield: the Executive Risk Committee for Tier 1 systems, on the AI Governance Committee's recommendation; its incident standard (Month 3) names the people who may switch a system off at once |
| 3 · True before the day | Four things, made true in advance (below) | The credit model's fallback scorecard (lesson 9.5) |
| 4 · Ways to switch off | Switch the whole system off · roll back to the last version known to work · restrict one feature · restrict a region (localization) | Month 13: the assistant's tools off and a change rolled back; Month 15: the screener's ranking off everywhere the same day, stopped in New York City and suspended elsewhere |
| 5 · The way back | The deployer's own evidence: a test on its own people against the same action level, signed off by whoever switched it off, then closer watching | Month 17: Sievewell's fix tested at 0.78, so the ranking stayed off |

**The off switch: four things true before the day.**
1. **A fallback is ready**, so the work goes on without the system (a manual process, an earlier version, a simpler
   model kept ready). Without one, nobody dares to use the switch.
2. **The people to tell are listed**: the system's users, the people affected, the authorities, each with its clock
   (lesson 13.7 plans the messages).
3. **The logs are set to survive the switch**, because an investigation and the records need them (lesson 13.5). For
   a high-risk system, the EU AI Act asks the deployer to keep the logs under its control for at least six months
   (Art. 26(6)).
4. **The vendor is reachable** under the contract: a named contact, a notice clock, the exit and change clauses of
   lesson 12.8.

**Quick check.** When harm is happening now, you switch first and then tell, in the order already written. This is the
one exception to the course's order (assess, involve, document, then act): when harm is occurring now, containing it
comes first, within your role, and the order then resumes with assessing.

## What the law says (as of November 2026)

**EU AI Act, high-risk systems** (for Annex III uses such as recruitment tools and credit scoring, these rules apply
from 2 December 2027, Art. 113(c); Larkfield's story runs after that date):

| Duty | Provider | Deployer |
|---|---|---|
| A stop button | Designs the system so the people overseeing it can intervene or interrupt it through a "stop" button or a similar procedure that brings it to a halt in a safe state (Art. 14(4)(e)) | Its overseers can use it |
| A risk appears | Is told without undue delay; investigates the causes with the reporting deployer and informs the market surveillance authority (Art. 20(2)) | With reason to consider that use may make the system present a risk, informs the provider or distributor and the market surveillance authority without undue delay, and **suspends use** (Art. 26(5)) |
| Fix, withdraw, disable or recall the product | **Yes**: a provider that considers its system non-conforming takes the corrective action at once and informs its deployers (Art. 20(1)) | No: the deployer suspends its own use |

**New York City, Local Law 144.** An employer or employment agency may use an automated employment decision tool for
NYC candidates only if the tool has had an independent bias audit within the year before use, the audit's results are
publicly available, and candidates get notice. That is why New York City has the sharpest rule in Larkfield's story.

**NIST AI RMF 1.0 (voluntary, United States).** MANAGE 2.4: mechanisms are in place and applied, with
responsibilities assigned and understood, to supersede, disengage or deactivate AI systems whose performance or
outcomes are inconsistent with intended use. MANAGE 4.1: post-deployment monitoring plans include appeal and override,
decommissioning, incident response, recovery and change management. GOVERN 1.7: processes exist to decommission and
phase out AI systems safely.

*Context only, not exam law:* for financial entities, the EU's DORA asks for exit strategies for ICT services that
support critical or important functions, so a provider can be left without disrupting the business (Art. 28(8)); the
EU Data Act sets switching rules for data processing services, such as a maximum transition period and data
retrieval (Arts. 23, 25).

## Larkfield's switches (fictional)

**The customer assistant, Month 13 (INC-006).** On day 4, a caching change in Larkfield's own session code (not the
model) showed 37 customers another customer's payment-holiday status and part of their loan details, for 6 hours and
10 minutes, until a customer reported it in chat. One switch turned every tool off (**restrict a feature**: the
switch lesson 12.6 designed) and the change was **rolled back**. The tools returned in Month 14, after the fix and
testing.

**The hiring screener, Months 14 to 17 (INC-008).**
- **Month 14.** Larkfield's own quarterly check found women applying for technology roles at a selection-rate ratio of
  0.71 (71%), under the 0.80 trigger; CVs with a gap of over a year scored 11 points lower on average.
- **Month 15.** The Executive Risk Committee, on the AI Governance Committee's recommendation, switched the ranking
  off everywhere. New York City use stopped the same day; use in the EU (Dublin, Amsterdam) and in the other US cities
  (Denver, Chicago) was suspended. Only the two knock-out questions (right to work, minimum age) remained, so recruiters
  went on hiring without a score. Sievewell was given 90 days to fix the ranking.

| Region | Month 15 |
|---|---|
| New York City | Stopped, the same day |
| Denver, Chicago | Suspended |
| Dublin, Amsterdam | Suspended |

- **Why not New York City alone?** Its law sets the sharpest rule, but the fault sat in the ranking that every region
  used, so stopping one city would have left it working everywhere else. Localization fits a problem that is local (a
  law, a market); it does not fix a defect in the system itself.
- **Month 17.** Sievewell's fix failed validation: women in technology roles at 0.78, still under 0.80. The ranking
  stayed off. Its retirement in Month 18 is lesson 13.9's.

**The reasoned decision.** I'd write the restart test into the policy on day one, because a vendor will always believe
in its own fix, and only the deployer's own applicants can show whether it works for them.

## The five traps

- **A switch with no fallback**, so the business cannot stop. Fix: a process ready, so the work goes on.
- **A switch only the vendor can reach.** Fix: your own named people hold the switch.
- **Switching off and losing the logs.** Fix: evidence kept for the investigation and the records.
- **Restarting because the vendor says it is fixed.** Fix: your own test on your own people, then the same sign-off.
- **One region's stop taken for the whole fix.** Fix: find where the fault sits first.

## Key terms

- **Deactivation**: switching an AI system off, or suspending a function, under a pre-agreed policy and procedure.
- **Kill switch**: a pre-agreed control that stops a system, or all of its tools, at once, so that harm can be
  contained before it is investigated. The kill switch is the means; deactivation is the decision to use it.
- **Rollback**: returning a system to an earlier version known to work, undoing the change that caused a problem.
- **Localization (of a system)**: restricting where a system operates, for example disabling it in a jurisdiction whose
  law it does not meet.
- **Fallback system**: a simpler, governed alternative kept ready to take over when an AI system has to be stopped, so
  that the service continues in a safe state while the fault is fixed.

## Questions

**Question 1 (the opening question).** A Swedish insurer will use a vendor's AI tool to triage motor-insurance claims
from next month and is drafting the tool's deactivation policy. So far the draft says only that the insurer's AI
committee may switch the tool off when monitoring shows a measure crossing its action level. Which addition would MOST
improve the draft?

- A. A manual triage process that staff can run the same day the tool is switched off
- B. A clause letting the vendor disable the tool remotely as soon as it finds a defect
- C. A rule that the tool returns once the vendor confirms in writing that it is fixed
- D. A duty for the vendor to retrain on the insurer's own claims before any restart

**Key: A.**
- A (correct): A switch is usable only if the work can go on without the tool. With a manual triage process ready, the
  people named in the policy can switch off as soon as a trigger fires, instead of weighing the harm against a stalled
  claims queue.
- B: A vendor's remote switch can be a useful extra, which is why it tempts, but it puts the decision with a party that
  cannot see the insurer's claims or the harm to its customers. The draft already names who decides; it lacks a way
  for the business to keep working once the switch is used.
- C: This writes a trap into the policy. A vendor's written assurance is an input, not evidence: the tool should
  return only after the insurer's own test on its own claims against the same action level, signed off by the body
  that switched it off.
- D: Retraining is the vendor's decision on the vendor's model, outside what the insurer controls, and it says nothing
  about how claims are triaged while the tool is off.

*The pattern:* a draft with a trigger and a decision-maker, and nothing that lets the business keep running. MOST asks
for the addition that makes the switch usable: the fallback.

**Question 2.** Larkfield Financial switched off its hiring screener's ranking in Month 15, after its own quarterly
check found a 71% selection-rate ratio for women applying for technology roles. Suppose that early in Month 17
Sievewell, the vendor, says its fix is ready and that its pooled test results look clean. HR wants the ranking back on
in Dublin and Amsterdam, with New York City staying off. What should the governance team do FIRST?

- A. Restart the ranking in Dublin and Amsterdam, since New York City stays switched off
- B. Test the fixed ranking on Larkfield's own applicants against the 80% trigger first
- C. Accept Sievewell's pooled test results and record them in the screener's risk entry
- D. Ask Sievewell to switch the ranking back on and take responsibility for results

**Key: B.**
- A: Restarting where New York City's stricter rule does not apply tempts, but the fault sat in the ranking that every
  region uses, so a regional restart sends Dublin and Amsterdam applicants through the same ranking. Localization
  limits where harm can happen; it is not a fix.
- B (correct): A system returns on the deployer's own evidence: the fixed ranking tested on Larkfield's own applicants
  against the 80% trigger that fired, then signed off by the body that switched it off. In the story the fix failed
  this kind of validation in Month 17, at 78%, so the ranking stayed off.
- C: Sievewell's pooled results looked clean before Month 14 too, while Larkfield's own applicants showed 71%. A figure
  pooled across many clients cannot show how Larkfield's applicants fare, so accepting it is blind reliance.
- D: The vendor cannot take over the deployer's decision or its duties. Larkfield, as deployer, decides whether the
  system returns to use, and it needs its own evidence before it does.

*The pattern:* a vendor says the fix is ready, and someone wants a restart in some regions. FIRST is the deployer's own
test, because every other step depends on knowing whether the fix works for its people. (This question is a
supposition: in the story, Sievewell's fix was tested in Month 17 and failed.)

## Video chapters

- `00:00` The result
- `00:31` Where we are
- `00:45` A case to start
- `01:06` The deactivation policy
- `03:29` Larkfield's switches
- `05:15` The exam angle
- `05:51` Pause and answer
- `06:26` Summary and key terms

## Sources (links to the originals; nothing is copied)

- EU AI Act, Regulation (EU) 2024/1689: Arts. 14(4)(e), 20, 26(5)–(6), 113(c) and Annex III point 4(a), consolidated
  text of 27 July 2026, <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727> (checked 28 Nov
  2026).
- New York City Local Law 144 of 2021, the Department of Consumer and Worker Protection's page,
  <https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page> (checked 28 Nov 2026).
- NIST AI 100-1, AI Risk Management Framework 1.0: GOVERN 1.7 (p. 23), MANAGE 2.4 (p. 32), MANAGE 4.1 (p. 33),
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf> (checked 28 Nov 2026).
- Context only: DORA, Regulation (EU) 2022/2554, Art. 28(8), <https://eur-lex.europa.eu/eli/reg/2022/2554/oj>; EU
  Data Act, Regulation (EU) 2023/2854, Arts. 23 and 25, <https://eur-lex.europa.eu/eli/reg/2023/2854/oj> (both
  checked 28 Nov 2026).

*Indicator numbers are this course's. This lesson: Domain IV, competency IV.C, performance indicator IV.C.7.*
