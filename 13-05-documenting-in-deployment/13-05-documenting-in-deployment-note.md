# Lesson 13.5 · Documenting incidents, issues, risks and post-market monitoring plans

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Monitor stage, in the deployer's seat (Domain IV). Lesson 11.4 ran an incident from the
developer's seat and set the provider's reporting clocks; 11.6 showed what a provider hands over, its post-market
monitoring plan included; 4.5 taught the GDPR's breach rules and the record of processing; 13.3 and 13.4 covered the
failures and the monitoring that feed this file. This lesson keeps the deployer's records and reports. Lesson 13.7
plans who is told what as a communication plan; 13.8 covers switching a system off.

**The idea.** An authority asks for a deployer's records all at once, so keep them as one connected file, written
while things happen. When a letter arrives, the answer comes from records that already exist.

## The deployer's file: six records

| Record | What it holds | The rule behind it (as of November 2026) |
|---|---|---|
| Incident and issue log | Every incident (harm, or nearly) and every issue (a weakness, no harm yet): what happened, who was affected, the classification and its reasons, each notice with its time, the root cause, the actions, the owner, the check that the fix holds, who closed it | Governance practice; NIST AI RMF MANAGE 4.3 asks that incident tracking, response and recovery be followed and documented |
| Risk register | Each risk with its rating, owner, controls, residual risk and review date, changed by events as well as by the calendar | Governance practice (lesson 11.4) |
| Breach record | **Every** personal data breach, notified or not: the facts, the effects, the remedial action | GDPR Art. 33(5): the documentation lets the authority verify compliance |
| System logs | The logs a high-risk system writes automatically, as far as they are under the deployer's control | EU AI Act Art. 26(6): at least six months unless other law says otherwise; financial institutions keep them with their financial-services documentation |
| Reports to providers | Each report with its date, its figures and the provider's reply | EU AI Act Art. 26(5); the contract; the deployer's own incident standard |
| Part in post-market monitoring | What the deployer's own monitoring finds, passed to the provider | The provider owns the plan (Art. 72(3): part of its technical documentation); its monitoring collects data that deployers may provide (Art. 72(2)); the deployer monitors its use on the basis of the instructions for use and informs the provider (Art. 26(5)) |

Why one file: one event touches several records (a data leak is an incident, a breach and a risk-register entry at
once), and the GDPR's accountability principle asks a controller to be able to show that it complies (Art. 5(2)).
The record of processing (Art. 30) and the DPIA (Art. 35) sit beside the file; the record of processing is made
available to the supervisory authority on request (Art. 30(4)). Fine print: for deployers that are financial
institutions under EU financial-services law, the Art. 26(5) monitoring duty is deemed met by complying with their
internal-governance rules (second subparagraph). The AI Act's deployer duties apply to Annex III systems such as credit
scoring and hiring tools from 2 December 2027 (Art. 113, as amended by Regulation (EU) 2026/1744). Beyond the EU:
Colorado's SB 26-189 has a deployer of covered automated decision-making technology keep the records reasonably
necessary to show compliance for at least three years after each consequential decision (C.R.S. 6-1-1703, for
decisions from 1 January 2027).

## Larkfield's file (fictional; Months 1 to 16)

| Record | At Larkfield |
|---|---|
| Incident and issue log | Eight incidents, INC-001 to INC-008; the Month 10 drift logged as an issue, not an incident |
| Breach record | Two breaches: Month 1, customer data pasted into a public chat tool, judged unlikely to put the customer at risk, documented and not notified; Month 13, a session mix-up in the customer assistant (Larkfield's own code) showed 37 customers another customer's data: the lead data protection authority (in Ireland) was notified 61 hours after Larkfield became aware (inside 72), and with the risk judged high the 37 were told directly |
| Reports to providers | To Mirelle, Month 8, after its unannounced model update: failed matches by age group, and the rollback it agreed on day 20; to Sievewell, after the Month 14 check of the hiring screener: women in technology roles at a ratio of 0.71 and CVs with a gap of over a year 11 points lower |
| Logs | The credit model's decision engine logs every score with its inputs, model version, result and top reasons |

## The letter, answered from records already kept

In Month 12 Ireland's lead data protection authority wrote about the credit model's automatic declines, with 28 days
to reply. Larkfield replied in Month 13; in Month 16 the authority closed its inquiry with recommendations (better
reasons, better human review) and no fine.

| The letter asked about | Answered from |
|---|---|
| Safeguards on automatic declines | The impact assessments repaired in Month 4 (human review on request for every automatic decline) |
| Reasons given to applicants | The decision logs, which keep each score's top reasons |
| The data protection impact assessment | The DPIA, updated in Month 4, sent as kept |
| The income misreading of Month 9 (INC-003) | Its incident log entry: classification, notices, cause, fix, check, closure |
| The record of processing | The record, sent as kept |

The narrator's choice: send the records as they stand, weak spots included (such as the generic reason Johanna Brehm
was given), because a file tidied up after the letter arrives cannot be trusted. A supervisory authority can order
any information it needs (GDPR Art. 58(1)(a)), and the controller cooperates on request (Art. 31).

## The deployer's reporting map (as of November 2026)

| Event | Tell whom | When | Rule |
|---|---|---|---|
| What monitoring finds | The provider | Where relevant | AI Act Art. 26(5) |
| Reason to consider the system presents a risk | The provider or distributor and the market surveillance authority, and suspend use | Without undue delay | AI Act Art. 26(5) |
| A serious incident | The provider first, then the importer or distributor and the market surveillance authorities; if the provider cannot be reached, the deployer reports as Art. 73 sets out | Immediately | AI Act Art. 26(5) |
| A personal data breach | The data protection authority; the people affected too when their risk is likely to be high | Without undue delay and, where feasible, within 72 hours of awareness, unless the breach is unlikely to result in a risk | GDPR Arts. 33–34 |
| Every breach and incident, told or not | The deployer's own file | Always | GDPR Art. 33(5); good practice |

The provider's own report of a serious incident is due at the latest 15 days after awareness (2 days for a widespread
infringement or critical infrastructure, 10 after a death); lesson 11.4. The Commission's guidance and reporting
template for high-risk serious incidents are still drafts (published for consultation on 26 September 2025). Larkfield
is both provider and deployer of its credit model, so it made that model's serious-incident report itself (lesson
11.4). In the United States, NIST's AI RMF asks that incidents and errors be communicated to the relevant AI actors,
affected communities included, and that their handling be followed and documented (MANAGE 4.3), within
post-deployment monitoring plans that include incident response and recovery (MANAGE 4.1).

## The trap

| Wrong belief | Why it fails |
|---|---|
| Only reported breaches need a record | Every breach is documented, notified or not (GDPR Art. 33(5)) |
| Post-market monitoring is entirely the provider's job | The provider owns the plan; the deployer monitors its own use and feeds what it finds to the provider (Arts. 26(5), 72(2)) |
| An incident is closed once the symptom stops | The entry records the root cause and the check that the fix holds before it is closed |
| Records can be put together when a regulator asks | Records kept as events happen are the evidence; an account written for the letter is late and hard to trust |

## Key terms

- **Incident log** · The maintained record of every AI incident and issue: what happened, who was affected, how it was
  classified and why, each notice with its time, the root cause, the actions, the owner and who closed it.
- **Risk register** · A maintained record of identified risks with their ratings, owners, controls and status.
- **Personal data breach** · A breach of security leading to the accidental or unlawful destruction, loss, alteration
  or unauthorized disclosure of, or access to, personal data.
- **Post-market monitoring** · The provider's systematic collection and review of data on a system's performance after
  it is on the market, to detect problems and take corrective action. The provider monitors the system wherever it is
  used; each deployer monitors its own use and informs the provider.
- **Record of processing activities** · The written record a controller keeps of the processing under its
  responsibility; the supervisory authority can ask to see it.

## The two questions, with every option explained

**1. (Opening question.)** A health insurer in Greece prices its policies with a vendor's high-risk AI system. After a
vendor update, the insurer's own monthly check found quotes for customers over 65 rising sharply for three weeks, so
it paused the system until the vendor rolled the update back. Prices are back to normal. The operations head calls the
episode over and proposes writing it up only if a regulator ever asks. What should the AI governance lead do NEXT?

- A. Keep the emails about the episode, and write an account if a regulator asks for one. *Wrong.* By then the facts,
  times and people affected are scattered across emails and memory, and the insurer cannot show what it knew and did
  when it acted. An account written to answer a letter is weaker evidence than a record kept at the time.
- B. Close the episode as resolved, since prices are normal again and the update is gone. *Wrong.* Normal prices show
  only that the symptom stopped. Nothing would record the root cause, a check that the rollback holds, or the customers
  quoted too much, so the episode could repeat and nobody affected would be traced.
- **C. Log it as an incident: customers affected, cause, actions, and a check the fix holds. *Right.*** With the harm
  contained, the next step is to document it while the facts are fresh. The record lets the insurer put people right,
  update its risk register, tell the vendor what its check found and answer any authority later.
- D. Leave the record to the vendor, whose post-market monitoring covers every client. *Wrong.* A deployer of a
  high-risk system monitors its own use and informs the provider (EU AI Act Art. 26(5); for health-insurance pricing
  from 2 December 2027), and its incident records stay its own. The vendor cannot see which of this insurer's
  customers were quoted too much.

**2.** Suppose that in Month 14, the lead data protection authority asks Larkfield for its documentation of every
personal data breach since Month 1. Larkfield's breach record holds two: INC-001 (Month 1), judged unlikely to put the
customer at risk and not notified, and INC-006 (Month 13), notified at 61 hours. A manager proposes sending only
INC-006's file, the one breach Larkfield notified. What is the BEST reply to the authority?

- A. Send INC-006's file only, since an unnotified breach needs no documentation. *Wrong.* Every breach is documented,
  notified or not (GDPR Art. 33(5)); INC-001's entry is what lets the authority check the decision not to notify it.
- **B. Send both entries, INC-001 too, each with its facts, effects and remedial action. *Right.*** The documentation
  exists so that the supervisory authority can verify compliance, each decision not to notify included. Both entries,
  in full, answer the request from records already kept.
- C. Send a list naming both breaches, and keep their facts and effects inside Larkfield. *Wrong.* The GDPR asks for
  the facts, the effects and the remedial action of each breach; holding them back defeats the purpose of the record.
- D. Ask Aldermoor for breach records, since INC-006 happened in the assistant on its model. *Wrong.* INC-006 came from
  Larkfield's own session code, and INC-001 had nothing to do with Aldermoor. As controller, Larkfield keeps the breach
  documentation; a processor's records cannot stand in for it.

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744, Arts. 26(5)–(6), 72, 73 and 113,
  consolidated version of 27 July 2026: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- European Commission, draft guidance and reporting template for serious incidents (consultation page):
  https://digital-strategy.ec.europa.eu/en/consultations/ai-act-commission-issues-draft-guidance-and-reporting-template-serious-ai-incidents-and-seeks
- GDPR, Regulation (EU) 2016/679, Arts. 5(2), 30, 31, 33, 34, 35 and 58: http://data.europa.eu/eli/reg/2016/679/oj
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), MANAGE 4.1 and 4.3:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Colorado SB 26-189 (Session Laws 2026, chapter 131), C.R.S. 6-1-1703:
  https://leg.colorado.gov/laws/session-laws/SB26-189/131/download

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's.*
