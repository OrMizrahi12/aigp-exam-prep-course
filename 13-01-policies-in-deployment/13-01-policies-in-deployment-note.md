# Lesson 13.1 · Putting policy to work in deployment

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Deploy stage, in the deployer's seat. Larkfield Financial (a fictional lender and insurer)
launched its customer assistant in the EU in Month 7: it answers customers from Larkfield's own approved documents
(retrieval), with no tools yet. Its policies were written in Month 3 (Lessons 3.3, 3.6 to 3.8).

**The idea.** A policy approved at launch is a promise. It protects people only once someone runs it, so in the first
weeks of use each policy has to become a **routine with an owner, a rhythm and a record**: someone who does it, how
often or on what trigger, and evidence that it ran.

## The first ninety days: four policies at work (Larkfield, Months 7 to 10, fictional)

| Policy (written in Month 3) | The routine in operation | The moment it was used |
|---|---|---|
| **Data governance** (Lesson 3.8) | Every chat is logged and redacted automatically, because customers sometimes mention an illness. Only people whose job needs the logs may open them (for example the conversation-sampling team, the agent handling that customer's handover or complaint, a security investigation), and every access is recorded. Logs are kept **90 days, then deleted**. | Around Month 10 the first chats reach 90 days and are deleted. In Month 9 the logs, still inside their 90 days, showed every customer who had received a wrong answer. |
| **Risk management** (Lesson 3.6) | The register entry R-08, "a made-up answer customers rely on", has an owner (Callum Reyes, the assistant's product owner), a residual rating of 2 × 3 (likelihood × severity) and a next review date (Month 10). | When the risk happened in Month 9, its review was brought forward: re-rated 3 × 3, two controls added, then back to 2 × 3 once the fix was shown to work. A register moves on events as well as on its date (Lesson 11.4). |
| **Issue and incident management** (Lessons 3.7, 11.4) | Conversation sampling looks for wrong answers; each finding goes through triage, an owner, a fix and a check. | Month 9: one wrong answer on probation cover, traced to 140 customers (below). |
| **Training and notice** (Lesson 3.3) | Before launch, the 220 contact-center agents learned what the assistant cannot see and when to step in. Customers see "This is an AI system" when the chat opens and an AI badge for the whole chat. | After the Month 9 incident, a refresher gave the agents the real exclusion and a way to flag a wrong answer. The US launch (Month 9) and the Korean launch (Month 10) each brought their own notice. |

## One issue, start to finish (Month 9 to Month 10)

1. **Flagged.** On day 22 of Month 9, the sampling team saw an answer telling a customer that payment protection cover
   pays out for job loss during a probation period. The policy wording excludes the first six months of a new job.
2. **Triage.** First question: has anyone been hurt? A search of the chat logs showed 140 customers had received that
   answer since day 6. A wrong answer about their cover had reached real people, so it was logged as an incident
   (INC-004, severity medium). An issue, in this course's terms, has caused no harm yet; once harm is found, the
   incident process applies too (Lessons 11.4, 13.3, 13.5).
3. **Owner.** Callum Reyes, who also owns the matching risk, R-08.
4. **Fix.** The cause: the exclusion sat in a table the retrieval index had never taken in. The index now takes in
   tables, every answer is checked against its sources before it goes out, and all 140 customers were contacted with
   the correct wording.
5. **Check.** Shipping the fix did not close it. The probation questions were asked again and answered correctly, and
   the next samples came back clean.
6. **Closed** in Month 10, with every step on record. NIST's AI Risk Management Framework asks for exactly this:
   processes for tracking, responding to and recovering from incidents and errors are followed and documented
   (MANAGE 4.3), and procedures are followed to respond to and recover from a newly identified risk (MANAGE 2.3).

## What the law asks of this assistant (EU, as of November 2026)

The assistant is **not a high-risk system** under the EU AI Act, so say plainly what binds it and what does not.

| Rule | Binds this assistant? | Why |
|---|---|---|
| **AI Act Art. 4, AI literacy** | Yes | Providers and deployers of **any** AI system take measures to support the AI literacy of their staff and others operating AI for them, fitted to their knowledge, the context of use and the people affected. It sets no required level for any individual. Applies since 2 February 2025; this wording since 27 July 2026 (Regulation (EU) 2026/1744). |
| **AI Act Art. 26, deployer duties** (use as instructed, oversight, monitoring, logs kept at least six months, Art. 26(6)) | No | Art. 26 covers deployers of **high-risk** systems only. For Annex III systems it applies from 2 December 2027. |
| **AI Act Art. 50(1), AI notice** | Yes | Larkfield built the assistant on another company's model, so it is the assistant's provider and must design it so people are told they are interacting with an AI, at the latest at the first interaction (Art. 50(5)). Applies since 2 August 2026. |
| **GDPR, storage limitation** (Art. 5(1)(e)) | Yes | Chat logs hold personal data, kept no longer than the purpose needs. With no high-risk log rule in play, the GDPR sets the retention period. |
| **GDPR, security** (Arts. 5(1)(f), 32) | Yes | Measures appropriate to the risk, such as access limited to those whose job needs it, and encryption. Security does not make keeping data longer lawful. |

**Frameworks.** NIST says the MANAGE function keeps being applied to deployed systems as contexts, risks and
expectations change (AI RMF 1.0, § 5.4), and asks that post-deployment monitoring plans be implemented, with ways to
capture input from users, incident response, recovery and change management (MANAGE 4.1). Training is GOVERN 2.2.
ISO/IEC 42001 covers the same ground in its clauses on competence (7.2), awareness (7.3) and nonconformity and
corrective action (10.2), as its published structure names them (the standard is paid; its text is not quoted here).

## The four traps

- **A policy approved at launch and never put into operation.** Fix: an owner and a routine for each rule, with a
  record that it ran.
- **Logs kept "just in case", with no retention rule.** Fix: a retention period tied to a purpose, then deletion. The
  AI Act's six-month minimum is a high-risk deployer duty, not a reason to keep everything.
- **Training given once, at launch.** Fix: refreshers when the system, the law or the risks change, such as after an
  incident.
- **An issue closed when the fix ships.** Fix: close it once the fix is shown to work (the failing cases rerun, real
  output watched), and record it.

## Key terms

- **Retention period**: the length of time a record, such as a chat log, is kept before it is deleted or anonymized,
  set in writing from the purpose it serves and any legal duty to keep it.
- **Risk register**: a maintained record of identified risks with their ratings, owners, controls and status.
- **Issue management**: the routine that takes each reported problem with an AI system through triage, a named owner
  and a fix, to a check that the fix works, and closes it only then, with a record of each step; when triage finds
  harm, the problem is also handled as an incident.
- **AI literacy**: the skills, knowledge and understanding that let people who build, use or are affected by AI make
  informed decisions about it and recognize its opportunities, risks and possible harms.
- **Storage limitation** (GDPR): personal data is kept in a form that identifies people for no longer than the purpose
  needs.

## Questions

**Question 1 (the opening question).** A Polish online travel agency launched a booking chatbot three months ago. Its
AI policy, approved at launch, says that chat logs are kept only as long as needed and that problem reports go to the
AI team. A review now finds the logs kept with no end date, problem reports that no one is assigned to handle, and
staff trained once, before launch. What is the BEST response?

- A. Rewrite the AI policy in stricter terms and have the board approve it again
- B. Delete the old logs, assign the open reports and train the staff again this month
- C. Give each rule an owner, a schedule and a record showing that it ran
- D. Commission an external audit of the chatbot before deciding on any change

**Key: C.**
- A: This option assumes the policy failed because of its wording. Its rules were sound; nobody turned them into work.
  A stricter text approved again by the board is a second promise, and the logs, the reports and the training stay
  exactly as the review found them.
- B: A one-off clean-up fixes what the review found, but only once. With nobody owning deletion, triage and training,
  new logs pile up past their period, new reports wait, and the training ages again. It treats the symptoms; the
  missing routines are the cause.
- C (correct): The rules failed because no one ran them, so each gets someone who runs it, a rhythm and a record: a
  retention period with scheduled deletion for the logs, a named owner who triages every report, and refresher
  training when the system, the law or the risks change. That is how a policy becomes an operating routine.
- D: An outside audit is a real tool, but the review has already found the gaps. Commissioning a second assessment
  before acting on known facts delays the fix; the best response acts on what the review found, inside the program the
  agency already has.

*The pattern:* rules on paper, practice that ignores them. BEST rules out rewriting the words, a one-off clean-up
that leaves no one running the rules, and a second assessment of facts already known.

**Question 2 (pause and answer).** A Belgian energy supplier's customer chatbot told customers a wrong deadline for
switching tariffs. The team traced the error to an outdated document in the retrieval index and replaced the document
on Tuesday morning. The product owner wants the ticket closed that afternoon. What is the BEST next step before closing
the ticket?

- A. Rerun the tariff questions on the fixed system and keep sampling the topic
- B. Close the ticket today, since the outdated document has been found and replaced
- C. Retrain the underlying model on the corrected tariff documents to prevent any repeat
- D. Add a line to every answer telling customers to confirm deadlines online

**Key: A.**
- A (correct): A fix is shown to work when the questions that failed are asked again and answered correctly, and when
  later samples of real answers on that topic stay clean. Closing then rests on evidence that the chatbot now gives the
  right deadline.
- B: Closing the day the fix ships is the trap. Replacing the document removes the likely cause, yet nobody has seen
  the chatbot give the right deadline; another outdated passage or a stored answer could still produce the wrong one.
- C: The model was not the cause: the wrong deadline came from an outdated document the system retrieved. Retraining
  the model aims at the wrong component and is out of proportion to a retrieval error that has already been corrected.
- D: A disclaimer moves the work onto customers and shows nothing about whether the fix worked. It also does nothing
  for the customers already given the wrong deadline.

*The pattern:* the cause was found and changed, and someone wants to close at once. Verify first, then close and record
it (NIST AI RMF, MANAGE 4.3).

**Question 3 (pause and answer).** In Month 8, Larkfield Financial's customer assistant, which is not high-risk under
the EU AI Act, keeps its chat logs, which hold personal data, for 90 days and then deletes them. An engineer proposes
keeping them for five years instead, in case a complaint or a regulator ever needs them. What is the BEST response?

- A. Agree, since the AI Act sets a minimum period for keeping logs anyway
- B. Keep the logs indefinitely but encrypted, so the privacy risk stays low
- C. Cut the period to seven days so the chats hold as little data as possible
- D. Keep 90 days unless a named purpose needs more, and record any new period

**Key: D.**
- A: The AI Act's minimum for logs, at least six months (Art. 26(6)), is written for deployers of high-risk systems,
  and this assistant is not one. Even where it applies, it is a floor tied to the system's purpose, never a reason to
  keep personal data for years just in case.
- B: Encryption is a security measure (GDPR Art. 32); it does not make keeping personal data lawful. Chats kept
  indefinitely break storage limitation however well they are protected.
- C: This is minimization pushed to an extreme. The logs serve real purposes, such as finding customers who got a
  wrong answer and handling complaints, and a period too short to serve them fails the purpose instead of fitting it.
- D (correct): Under the GDPR's storage limitation, personal data is kept no longer than its purpose needs. The 90-day
  rule stays unless a named purpose, such as a specific complaint or a legal duty, needs longer; any new period is
  decided, written down and then applied with deletion.

*The pattern:* more data, for longer, with no named purpose. BEST keeps the documented rule and changes it only for a
stated reason, recorded. (As of November 2026, Art. 26 applies to Annex III high-risk systems from 2 December 2027.)

## Sources (links to the originals; nothing is copied)

- EU AI Act, Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744: Arts. 4, 26, 50 and 113, consolidated
  text of 27 July 2026, <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727> (checked
  28 Nov 2026).
- GDPR, Regulation (EU) 2016/679: Arts. 5(1)(e)–(f) and 32, <https://eur-lex.europa.eu/eli/reg/2016/679/oj> (checked
  28 Nov 2026).
- NIST AI 100-1, AI Risk Management Framework 1.0: § 5.4 (p. 31), MANAGE 2.3 (p. 32), MANAGE 4.1 and 4.3 (p. 33),
  GOVERN 2.2, <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf> (checked 28 Nov 2026).
- ISO/IEC 42001:2023, catalogue page, <https://www.iso.org/standard/42001> (paid standard; clause titles only).

*Indicator numbers are this course's. This lesson: Domain IV, competency IV.C, performance indicator IV.C.1.*
