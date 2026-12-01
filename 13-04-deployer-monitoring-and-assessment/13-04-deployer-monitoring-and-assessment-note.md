# Lesson 13.4 · Monitoring and periodic assessment from the deployer's seat

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Monitor stage, in the deployer's seat, from Month 8. Larkfield Financial (a fictional lender and
insurer) runs three systems built on other companies' models: the hiring screener (Sievewell), the identity check at
sign-up (Mirelle) and the customer assistant (on Aldermoor's model). It also runs the credit model it built itself.

**The idea.** A vendor watches its model across every client. Only the deployer can see what that model does to its
own people. So the deployer splits the watching with the vendor, gives each system a measure, an action level and an
owner, treats every vendor update as a change to test, and brings its assessments back on a date and on every
trigger.

## Two seats, one system

| | Provider (across every client) | Deployer (its own use) |
|---|---|---|
| Whose data | Pooled across all its clients | Its own population |
| Outcomes | The model's performance overall | Its own outcomes, by group |
| Behavior in use | Reports from its deployers | Its users' overrides, and uses nobody planned |
| Change | Its own updates, tested before release | Drift in its own world |
| EU duty for a high-risk system | Post-market monitoring under a written plan (AI Act Art. 72) | Monitor on the basis of the instructions for use, and inform the provider (Art. 26(5)) |

Why the deployer's half can't be handed over: a figure pooled across many clients can average away one deployer's
gap. If one client's older applicants are selected far less often, the vendor's overall figure can still look fine.

**What the law says (EU, as of November 2026).**
- **Art. 26(5)**: a deployer of a high-risk AI system monitors its operation on the basis of the instructions for use
  and, where relevant, informs the provider in line with Art. 72. Where it has reason to think the use presents a risk,
  it informs the provider (or distributor) and the market surveillance authority without undue delay and suspends use.
  For deployers that are financial institutions under EU financial-services governance rules, this monitoring duty is
  treated as met by complying with those rules.
- **Art. 72**: the provider runs post-market monitoring under a plan that is part of its technical documentation; the
  data it collects may come from deployers.
- **When**: for the Annex III high-risk uses, such as recruitment tools and credit scoring, these duties apply from
  2 December 2027 (Art. 113(c)). Larkfield's story runs after that date.

## Larkfield's own watching, per system (from Month 8, fictional)

| System · vendor | Measure | Action level | Owner |
|---|---|---|---|
| Hiring screener · Sievewell | Selection-rate ratios by group, each quarter | Below 80% (0.80) | Odette Marchand, HR Director |
| Identity check · Mirelle | Genuine customers the check fails to match, by age group | A rise over the 1.9% baseline | Priya Venkataraman, product owner, onboarding |
| Customer assistant · Aldermoor's model | Sampled chats, read for wrong answers | One wrong answer goes to triage | Callum Reyes, product owner |

An **action level** is set in writing before it is needed, and it names who acts. A measure with no owner is a number
nobody reads.

## A silent update: INC-002 (Month 8, fictional)

- **Day 2.** Mirelle switched the identity check to a new matching model without telling anyone: its contract had no
  change-notice term. Genuine customers failing the match rose from 1.9% to 3.4%, and to 7.9% for customers aged 70
  and over.
- **Day 9.** Larkfield's own monitoring caught it, because it watched failure rates by age group. Cases sent to manual
  review had grown, and the median review wait had climbed from 9 hours to 26, past the 24-hour target.
- **Day 20.** Mirelle rolled back after negotiation: the contract gave no right to demand it.
- **Month 10.** At renewal, Mirelle's contract gained a change notice, test access and a rollback right.

**What any change gets, including a vendor's update:** notice (logged, with an owner), a test on your own cases and
groups inside the notice period, a sign-off by a named approver before go-live, and a way back. In Month 17 the
internal audit found vendor change notices tracked nowhere central. A notice nobody tracks is a silent update with
paperwork, so log every vendor notice in one place, with an owner and a test date.

## Assess again: monitoring versus periodic assessment

**Monitoring** watches measures while the system runs. A **periodic assessment** asks whether the assessment itself
still holds: the system's use, the people it affects and their risks.

**What the law says (as of November 2026).**
- **GDPR Art. 35(11)**: the controller reviews the data protection impact assessment where necessary, at least when
  the risk represented by the processing changes.
- **EU AI Act Art. 27(2)**: a deployer that must carry out a fundamental rights impact assessment updates it when any
  of its elements has changed or is no longer up to date (the elements include the categories of people likely to be
  affected, Art. 27(1)(c)). In similar cases it may rely on earlier assessments, or on existing ones carried out by the
  provider.

**Larkfield's screener (fictional).** Its impact assessment (Month 5) names three review triggers: a Sievewell change
notice (30 days ahead under the contract), a new market or use, and a quarterly check with a ratio under 0.80. In
Month 14 the quarterly check fired: women applying for technology roles were selected at a ratio of 0.71, and CVs with
a gap of more than a year scored 11 points lower on average (INC-008). Sievewell's pooled results had looked clean;
only Larkfield's own applicants could show the gap. The assessment reopened (Lesson 13.8 follows the switch that came
after). The reverse also happened: in Month 17 the audit found the identity check's risk entries untouched since
Month 8.

## Schedule every change

The deployer keeps one calendar:
- **Its own checks**, on a rhythm the risk sets (the screener quarterly, the identity check's failure rates
  continuously, the assistant's sampling).
- **Assessments**, back on a date and on every trigger.
- **Vendor updates and maintenance**, as the instructions for use say. Under the AI Act the instructions for a
  high-risk system must set out the maintenance and care it needs and how often, software updates included (Art.
  13(3)(e)).
- **Retraining**, which is a change too, never routine upkeep. On the credit model Larkfield holds both seats: its
  monthly check caught drift in Month 10, and version 4.1 went into use in Month 16 only after Ilse Vermeulen's
  validation team tested it against version 4's release thresholds. In Month 17, Sievewell's fix to the screener
  failed validation, with women in technology roles at 0.78.

**Frameworks (voluntary).**
- NIST AI RMF 1.0: plan ongoing monitoring and periodic review, with roles and how often (GOVERN 1.5); have policies
  for third-party AI risks and contingency plans if a third-party system fails (GOVERN 6.1, 6.2); monitor the system
  in production (MEASURE 2.4) and track emerging risks (MEASURE 3.1); monitor risks from third-party resources
  (MANAGE 3.1); implement post-deployment monitoring plans, including user input, overrides and change management
  (MANAGE 4.1), and build improvements into updates (MANAGE 4.2). Its Appendix B notes that drift can call for more
  frequent maintenance and triggers for corrective maintenance.
- ISO/IEC 42001:2023: the clauses on monitoring, measurement, analysis and evaluation (9.1), internal audit (9.2) and
  AI system impact assessment (8.4) are where a management system holds this work. (Clause titles only; the standard
  is sold by ISO.)
- United States, Colorado (SB 26-189, from 1 January 2027): a developer must give each deployer instructions for
  appropriate use, monitoring and meaningful human review, and a notice of material updates within a reasonable time.

## The four traps

- **Monitoring left entirely to the vendor.** Fix: watch your own people's outcomes, by group, and tell the vendor
  what you find.
- **A vendor's update accepted silently.** Fix: notice, a test on your own groups, a sign-off before go-live, a way
  back.
- **An assessment done once, at purchase.** Fix: review it on a date and on named triggers (a change notice, a new
  market or use, a crossed action level).
- **Retraining treated as routine.** Fix: validate and sign off each new version like any other change.

## Key terms

- **Post-market monitoring**: the provider's systematic collection and review of data on a system's performance after
  it is on the market, to detect problems and take corrective action. Each deployer monitors its own use (Art. 26(5)).
- **Change notice**: a contract term requiring a vendor to tell the customer in advance about changes to its product,
  model, service or terms, so the customer can assess, test or leave before the change applies.
- **Action level**: the value of a monitored measure at which a named owner must act, set in writing in advance.
- **Periodic assessment**: a planned review, on a set date and on named triggers, of whether a system's impact and
  risk assessments still describe its use, the people it affects and their risks.

## Questions

**Question 1 (the opening question).** A Danish recruitment agency ranks job candidates with a vendor's high-risk
screening tool. Under the contract, the vendor monitors the tool's performance and fairness across all its clients and
sends each client a yearly report. Eight months after go-live, a candidate complains that older applicants never reach
interviews. The agency's operations head says monitoring is the vendor's job. What is the BEST response?

- A. Forward the complaint to the vendor and act on whatever its next yearly report finds
- B. Check the agency's own selection rates by age group and report them to the vendor
- C. Ask the vendor to retrain the model on the agency's own past placement data
- D. Commission an independent audit of the vendor's model across all its clients

**Key: B.**
- A: Forwarding the complaint and waiting treats the vendor's pooled yearly report as the agency's own monitoring.
  That is blind reliance: a figure pooled across every client can't show how this agency's older applicants fare,
  and a year is long for candidates who never reach an interview.
- B (correct): Only the deployer can see its own applicants and outcomes, so the agency checks its selection rates by
  age group now and passes what it finds to the vendor. As of November 2026, the EU AI Act asks a high-risk deployer
  to monitor on the basis of the instructions for use and to inform the provider, for hiring tools from 2 December
  2027.
- C: Retraining is the vendor's decision on the vendor's model, outside the agency's power, and nothing has been
  measured yet: the agency doesn't know whether a gap exists, how large it is or where it comes from.
- D: An audit across all the vendor's clients answers the wrong question. Other clients' applicants won't show this
  agency's gap, and a wide audit delays the one check only the agency can run on its own data.

*The pattern:* a complaint about one deployer's people, and someone saying the vendor monitors. BEST measures the
deployer's own outcomes, then informs the provider. (Art. 26(5) applies to Annex III high-risk systems, recruitment
among them, from 2 December 2027.)

**Question 2.** A Slovenian bank scores consumer loan applicants with a vendor's high-risk credit-scoring system under
the EU AI Act. Before first use, the bank completed a fundamental rights impact assessment and a data protection
impact assessment. A year later, the bank starts scoring self-employed applicants, a group neither assessment
considered. What is the bank's BEST course now?

- A. Take no action: both assessments covered first use and hold until the model changes
- B. Rely on the vendor to update its own impact assessment in place of the bank's
- C. Log the change and revisit both assessments at the bank's next annual review
- D. Update both assessments now: the people affected and the risks to them have changed

**Key: D.**
- A: Assessments made before first use describe the people and risks foreseen then. Scoring a group neither
  assessment considered changes who is affected and how, so waiting for a model change misses a trigger that has
  already fired.
- B: This is blind reliance. A deployer may lean on a provider's earlier assessment only in similar cases, and these
  assessments are the bank's own duties (the AI Act's from 2 December 2027 for credit scoring); the vendor's documents
  don't cover this bank's new group of applicants.
- C: Logging the change is right, but the yearly review comes too late. The change of people is itself the trigger.
- D (correct): The people affected and the risks to them have changed, so the bank reviews its data protection impact
  assessment (GDPR Art. 35(11)) and updates its fundamental rights impact assessment (AI Act Art. 27(2)) now. The
  AI Act's update duty applies to credit scoring from 2 December 2027; until then the update is good practice.

*The pattern:* an assessment done before first use, then a change in who is scored or how. The yearly review stays on
the calendar, but a trigger doesn't wait for it. (As of November 2026; Art. 27 applies to Annex III systems, credit
scoring among them, from 2 December 2027, Art. 113(c).)

**Question 3 (Larkfield, a hypothetical).** Suppose that in Month 11, under its renewed contract, Mirelle gives
Larkfield advance notice that it will move the identity check to a retrained matching model, and offers test access.
An onboarding manager wants the new model switched on as soon as it arrives, because the contract now includes a
rollback right. What is the BEST response?

- A. Switch it on when it arrives, and use the rollback right if any problems appear
- B. Ask Mirelle to confirm in writing that the retrained model is more accurate overall
- C. Test it in the notice period, checking failure rates by age group, then sign off
- D. Refuse every model change from Mirelle until the contract comes up for renewal again

**Key: C.**
- A: The rollback right limits harm only after customers have met the new model. In Month 8 a silent switch raised
  failed matches most for customers aged 70 and over; switching on untested repeats that risk, with a way back added.
- B: Written assurance of better overall accuracy is blind reliance. An overall figure can hide a gap by age, as in
  Month 8. The test that matters runs on Larkfield's own groups.
- C (correct): The vendor's update is a change to Larkfield's system, so it gets what any change gets: a test in the
  notice period on Larkfield's own groups, then a sign-off by a named approver before go-live, with the rollback right
  kept as the way back.
- D: Refusing every change is an extreme. Updates can fix defects as well as add risk, and the renewed contract gives
  notice and test access so that changes can be tested and accepted safely.

*The pattern:* a notice arrives and someone wants it live at once because a rollback exists. BEST tests on your own
groups inside the notice window and signs off before go-live.

## Sources (links to the originals; nothing is copied)

- EU AI Act, Regulation (EU) 2024/1689: Arts. 13(3)(e), 26(5), 27(1)–(2), 72, 113(c) and Annex III points 4(a)
  and 5(b), consolidated text of 27 July 2026,
  <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727> (checked 28 Nov 2026).
- GDPR, Regulation (EU) 2016/679: Art. 35(11), <https://eur-lex.europa.eu/eli/reg/2016/679/oj> (checked 28 Nov 2026).
- NIST AI 100-1, AI Risk Management Framework 1.0: GOVERN 1.5 (p. 23), GOVERN 6.1–6.2 (p. 24), MEASURE 2.4 (p. 29),
  MEASURE 3.1 (p. 30), MANAGE 3.1 (p. 32), MANAGE 4.1–4.2 (p. 33), Appendix B (p. 38),
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf> (checked 28 Nov 2026).
- Colorado SB 26-189 (session law), section 6-1-1702(1)(d) and (2)(a), <https://leg.colorado.gov/bills/sb26-189>
  (checked 28 Nov 2026).
- ISO/IEC 42001:2023, catalogue page, <https://www.iso.org/standard/42001> (paid standard; clause titles only).

*Indicator numbers are this course's. This lesson: Domain IV, competency IV.C, performance indicators IV.C.2 and
IV.C.3.*
