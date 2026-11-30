# Lesson 11.4 · Managing and documenting incidents, issues and risks

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Monitor stage, still in the developer's seat (Domain III). The team that built a system keeps
answering for it after release: it watches it, handles its incidents and reports them. Lesson 11.2 covered monitoring,
11.3 the periodic assessments that can also find a problem; 11.5 asks why incidents arise and who must be in the room;
11.6 covers what the provider discloses; 13.5 and 13.7 take the deployer's records and external communication.

**The idea.** Run an incident on a timeline, from the first alert to the lessons learned, and change the risk register
at every step that changes the facts. Containment stops the harm; only corrective action removes the cause; closure
waits for proof.

## One incident, seven steps: Larkfield's INC-003 (fictional; credit model v4, Months 9 and 10)

| Step | What it means | At Larkfield |
|---|---|---|
| 1 Detect | The clock starts when someone notices: monitoring, complaints, staff, an audit | Month 9, day 13: the German decline rate jumps 6 points and complaints climb. The cause began on day 3, when the open-banking supplier changed its transaction categories and salaries were read as irregular income (1,900 German applicants) |
| 2 Triage | How severe is it, and is the harm still happening? Log it and name an owner | Logged as INC-003, severity high (Tier 1 system). The register's data-feed risk is re-rated the same day |
| 3 Contain | Stop or limit harm now, before the analysis, without destroying the evidence | Day 14: German automatic declines routed to an underwriter; logs and the input snapshot kept |
| 4 Notify | Who is told, inside and outside, and by when (below) | First report to the market surveillance authority on day 16, inside the 15-day limit (day 28) |
| 5 Investigate | Find the affected cases and the root cause | The decision engine's logs (every score with its inputs and model version) identify about 410 wrongful declines. Root cause: the supplier's category change, which reached the model unchecked (lesson 11.5) |
| 6 Correct | Remove the cause and put people right | Category mapping fixed and tested; the 410 applications decided again and loans offered; a daily decline-rate check per market with an alert level and a named owner |
| 7 Close and learn | Close only against a test; record what changes | Month 10, after a month of clean daily checks: closed by the AI Governance Committee. Lesson learned: ten days passed before the jump was seen, so detection now runs daily |

**The governance order and its one exception.** The course's order is assess, involve, document, then act. When harm
is happening now, containment comes first (pause, route to a person, roll back, switch to a fallback, within your
role), and the order then resumes with assessing.

## What kind of event is it?

| Event in Larkfield's log | AI incident? | Serious incident (EU AI Act)? | Personal data breach (GDPR)? |
|---|---|---|---|
| Salaries misread, Month 9 (INC-003) | Yes | Likely: wrongful automated declines built on misread personal data likely infringe EU law protecting fundamental rights | No: the records arrived intact and nobody saw what they should not; the reasons are written down |
| Drift, Month 10 | No: an **issue** (no harm yet), kept on the monitoring log | No | No |
| Injection attempt stopped at staff approval, Month 12 (INC-005) | A **near miss**, logged as an incident in the course's sense; the OECD calls it an AI hazard | No | No |
| Sessions mixed, Month 13 (INC-006) | Yes | No: the customer assistant is not a high-risk system | Yes: the authority was told within 72 hours and the customers told directly |

One event can fall under both laws, either, or neither. Decide each label on its own test and write down the reasons.

## Who is told, by when (as of November 2026)

| Duty | Trigger | Who reports, to whom | Clock |
|---|---|---|---|
| EU AI Act serious incident (Art. 73) | An incident of a **high-risk** system leading to a death or serious harm to health, serious and irreversible disruption of critical infrastructure, an infringement of EU law protecting fundamental rights, or serious harm to property or the environment (Art. 3(49)) | The **provider**, to the market surveillance authority of the member state where it occurred (for financial institutions, the financial supervisor: Art. 74(6)) | Immediately once a causal link is established or likely; at the latest 15 days after awareness; 2 days if widespread or for critical infrastructure; 10 days after a death. An incomplete first report is allowed (Art. 73(5)); afterwards the provider investigates without altering the system in a way that would affect that evaluation before informing the authorities (Art. 73(6)) |
| Deployer of a high-risk system (Art. 26(5)) | The deployer identifies a serious incident | The deployer tells the **provider first**, immediately, then the importer or distributor and the authority; if it cannot reach the provider, it reports itself | Immediately |
| General-purpose AI model with systemic risk (Art. 55(1)(c)) | Serious incidents involving the model | Its provider, to the AI Office and, as appropriate, national authorities | Without undue delay |
| GDPR personal data breach (Arts. 33–34) | A breach of security leading to the destruction, loss, alteration, unauthorized disclosure of or access to personal data (Art. 4(12)) | The **controller**, to the data protection authority; to the people affected when the risk to them is likely to be high | Without undue delay and, where feasible, within 72 hours of awareness; every breach is documented, notified or not |

Larkfield is both provider and deployer of its credit model, so its credit teams tell its own data science team at
once, and Larkfield as provider makes the report. Under Art. 73(9), Annex III systems whose providers have equivalent
reporting duties under other EU law report only fundamental-rights incidents; INC-003 is one, so it is reported either
way. The EU AI Act's high-risk rules apply to Annex III uses such as credit scoring from 2 December 2027 (as amended by
Regulation (EU) 2026/1744); Larkfield's story is set after that date.

Beyond the EU: the NIST AI Risk Management Framework asks that incidents and errors are communicated to the relevant AI
actors, including affected communities, and that tracking, response and recovery are followed and documented
(MANAGE 4.3), on top of post-deployment monitoring plans that include incident response and recovery (MANAGE 4.1) and
practices that enable the identification of incidents (GOVERN 4.3). Some laws set their own clocks for other systems:
California's SB 53 (critical safety incidents of frontier models, 15 days, or 24 hours when there is imminent danger)
and New York's RAISE Act (72 hours, from 1 January 2027); South Korea's AI Basic Act asks the operators of the most
powerful systems for an incident-response risk management system. None of these binds Larkfield's credit model.

## The register entry, step by step (Larkfield's data-feed risk, R-03; likelihood × severity)

| When | Change | Why |
|---|---|---|
| Before Month 9 | Residual 2 × 4, owner Yuki Tanabe-Ross (Head of Data Science) | The rating from the design stage (lesson 9.6) |
| Month 9, day 13 (triage) | Likelihood 2 → 3; status "realized in INC-003"; review brought forward | The risk happened, so the old likelihood was wrong. Severity stays 4: a wrongful decline still shuts a person out of credit |
| Month 9 (correct) | Controls added: tested category mapping; daily decline-rate check per market with an alert level and a named owner | Corrective actions become controls on the entry |
| Month 10 (close) | Likelihood 3 → 2; residual 2 × 4 accepted again by the Executive Risk Committee | A month of clean checks; Tier 1 residual risk is accepted by that committee on the AI Governance Committee's advice |

A register is a maintained record: an incident, a near miss, an audit finding or a change triggers a review of the
entry it touches, on top of any scheduled cycle.

## The record that makes it auditable

The incident log entry holds: what happened and when; who was affected; the classification **with its reasons**
(including why it is not a breach); every notification with its time; the root cause; the actions; the owner; who
closed it and when. Auditors and authorities read the same record.

## The trap

Four traps repeat on the exam: closing an incident when the symptom stops, before the cause is confirmed; mixing up
the clocks (72 hours for a personal data breach against 15 days at the latest for a serious incident); a deployer
assuming the provider will report; and a risk register updated only at the annual review.

## Key terms

- **AI incident** · An event in which the development or use of an AI system causes, or nearly causes, harm (the
  course's working sense, near misses included; the OECD counts a near miss as an **AI hazard**).
- **Issue** · A problem or weakness in an AI system or its governance that has caused no harm yet but needs action,
  tracked until it is resolved.
- **Near miss** · An event that could have caused harm but was stopped before it did; logged as an incident in the
  course's sense, an AI hazard in the OECD's.
- **Serious incident** · Under the EU AI Act, an incident or malfunction of an AI system that leads to death or serious
  harm to health, serious and irreversible disruption of critical infrastructure, a breach of fundamental-rights
  obligations, or serious harm to property or the environment.
- **Containment** · The immediate step that stops or limits harm already happening, taken before the cause is known.
- **Root cause** · The underlying reason an incident or issue happened; removing it prevents a repeat, where fixing a
  symptom does not.
- **Corrective action** · Action that removes the cause of an incident, issue or nonconformity so that it does not
  happen again.
- **Risk register** · A maintained record of identified risks with their ratings, owners, controls and status.

## The three questions, with every option explained

**1. (Opening question.)** A Spanish insurer's in-house claims-triage model starts flagging far more claims for fraud
review after a car-parts supplier changes its price codes. The team maps the old codes back in, and within a day the
flag rate returns to normal. Claims flagged in the meantime are still waiting. The claims director asks to close the
incident at this week's meeting. What should the AI governance officer recommend as the BEST response?

- A. Close it, since the flag rate is back to normal and the codes are mapped again. *Wrong.* A normal flag rate
  shows only that the symptom stopped. Nobody has confirmed the cause, verified that the fix holds, or reviewed the
  claims flagged in the meantime.
- **B. Keep it open until the cause is confirmed, the fix verified and claims reviewed. *Right.*** An incident closes
  against a test: the root cause confirmed and removed, the fix verified over time, the people affected put right, and
  the record and the register updated. Mapping the codes back contained the harm; it did not close the incident.
- C. Close it now and add the supplier's code change to next year's risk review. *Wrong.* A yearly review keeps a
  known failure unexamined for months and the register out of date.
- D. Keep it open only until the supplier signs a clause on notice of future changes. *Wrong.* A sensible later
  control, yet it neither confirms this cause nor reviews the delayed claims.

**2.** A company in Belgium provides a high-risk AI system that ranks job candidates for employers in Belgium, and the
EU AI Act's high-risk rules apply to it. A faulty update likely ranked about 300 older candidates unfairly low,
infringing EU equal-treatment law that protects their fundamental rights. No personal data was lost or disclosed. The
compliance lead plans to notify only the data protection authority, within 72 hours. What should the AI governance
officer advise as the BEST course?

- A. Notify only the data protection authority within 72 hours, as for a data breach. *Wrong.* The 72 hours are for
  a personal data breach, a breach of security; nothing was lost or disclosed. The harm is to rights, caused by a
  high-risk AI system.
- B. Leave reporting to the employers using the system, since they made the decisions. *Wrong.* The provider reports
  serious incidents (Art. 73(1)); deployers inform the provider and the authority (Art. 26(5)), which adds to the
  provider's report and never replaces it.
- C. Report to the authorities once the investigation is complete, however long it takes. *Wrong.* An incomplete first
  report is allowed precisely so that an investigation never delays reporting; the 15-day limit still runs.
- **D. Report a serious incident to the market surveillance authority, at most in 15 days. *Right.*** An
  infringement of EU law protecting fundamental rights caused by a high-risk system is a serious incident
  (Art. 3(49)(c)); the provider reports it where it occurred, immediately once a link is likely and no later than
  15 days after awareness (as of November 2026).

**3.** A logistics company's in-house routing model sent delivery vans onto closed roads for three weeks after a map
supplier changed its road data. The incident is now closed, and its review showed the related risk had been rated too
unlikely. The risk team plans to re-rate that risk at the annual risk review, eight months away. What should the AI
governance officer recommend as the BEST next step?

- **A. Update the register entry now with the new rating, controls, owner and review date. *Right.*** A closed
  incident is fresh evidence about the risk behind it; a register is kept current by events as well as by the
  calendar.
- B. Keep the current rating until the annual review, when all risks are rated together. *Wrong.* For eight months the
  register would show a rating the incident has already disproved.
- C. Close the risk entry, since the incident is closed and its cause was removed. *Wrong.* The supplier can change its
  data again; the risk stays on the register with its residual rating and controls.
- D. Raise every risk in the register to the top rating until the annual review. *Wrong.* An extreme response that
  buries the one risk that changed.

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689, Arts. 3(49), 3(61), 20, 26(5), 55(1)(c), 73, 74(6) and 113, consolidated
  version of 27 July 2026: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- European Commission, draft guidance and reporting template for serious incidents under Article 73 (consultation page):
  https://digital-strategy.ec.europa.eu/en/consultations/ai-act-commission-issues-draft-guidance-and-reporting-template-serious-ai-incidents-and-seeks
- GDPR, Regulation (EU) 2016/679, Arts. 4(12), 33 and 34: http://data.europa.eu/eli/reg/2016/679/oj
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), GOVERN 4.3, MANAGE 4.1, MANAGE 4.3:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- OECD, AI incidents and hazards (definitions, 2024), AI Incidents and Hazards Monitor methodology:
  https://oecd.ai/en/incidents-methodology

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's.*
