# Lesson 14.1 · The examiner's mindset: why the ideal answer is keyed

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** Section 14, Exam mastery, sits over the whole course map: all four domains and every life-cycle
stage from Plan to Retire. From here on the question is how the exam itself thinks.

**The idea.** When several options are defensible, the exam keys the one every other step depends on. Governance
follows an order: assess, involve the right people, document, then act within your own role. Check the stem for what
is already done; the key is usually the first rung still missing. Two situations bend the order: harm happening now,
and a legal clock already running.

## Why the exam rewards one order

The IAPP's Candidate Handbook says its exams are not a test of recalling the preparation materials, and that
candidates may be asked to apply what they know to situations those materials do not describe. A question about a new
situation still needs one answer that is right in any well-run organization, even when every option is a sensible
step. The order decides which sensible step is the key.

## The four rungs

| Rung | What it means | What the question looks like when this rung is missing |
|---|---|---|
| **1. Assess** | Establish the facts, the impact on people and the law that applies | Nobody has yet looked at what the system does, to whom, or under which rules |
| **2. Involve** | Bring in the right people: legal, privacy, the business owner, the people affected or their representatives, the body that decides | One team has a finding or a fix that only it has shaped |
| **3. Document** | Record the decision and its reasons | A decision has been taken, but nothing records what was decided and why |
| **4. Act** | Do it, within your own role | Everything above is done; the step left is the action itself |

Each rung needs the one before it. An action taken before the assessment may be the wrong action. A record written
before the right people speak holds a decision nobody shaped.

## Larkfield climbs it (fictional)

In Month 4, while the data for credit model v4 was being designed, Larkfield Financial faced two real duties pulling
apart. Elif Demirci, the data protection officer, asked whether the date of birth could be cut down to a yes-or-no
"18 or over" flag (data minimization). Data science and validation objected: fairness testing compares older and
younger applicants and needs age.

| Rung | What Larkfield did |
|---|---|
| Assess | Weighed minimization against the need to test for age bias |
| Involve | The AI Governance Committee decided, with privacy, data science and validation at the table |
| Document | The trade-off and its reasons went into the impact assessment and the data protection impact assessment (DPIA) |
| Act | The date of birth kept for two named purposes only (the age check and fairness testing), stored apart from the model's inputs, never an input |

It paid off in Month 6: the fairness test by age found the gap for applicants aged 60 and over (a ratio of 0.76
against the 0.80 trigger). A fairness test that cannot see age cannot protect older applicants.

## Four ways a good step loses

Wrong options are usually real steps. They lose for one of four reasons.

| Mistake | What it looks like | In the opening question |
|---|---|---|
| **Too early** | The right step at the wrong time | (in Question 2: writing the cap down before anyone has weighed it) |
| **Wrong owner** | Someone else's job, or relying on someone else's word | Relying on the vendor's warranty instead of Larkfield's own assessment |
| **Too narrow** | One team, one risk or one check where the whole picture is needed | A security review alone, then signing |
| **Before the facts** | Acting before anyone has assessed | Signing now with an exit clause |

In Month 4 the go or no-go sheet for the customer assistant was not finished and the chief executive wanted the
vendor's contract signed to hold the launch date. Larkfield finished the sheet with the AI Governance Committee
first: a go with five conditions, a contract in Month 5 that kept customers' chats out of the vendor's training, and
the EU launch still in Month 7. The sheet decided what the contract had to say.

## When acting first is right

| Situation | What comes first | Then |
|---|---|---|
| **Harm happening now** | Contain it, within your role: stop or limit the harm before the cause is known | The order resumes: assess, involve, document |
| **A legal clock already running** | Meet the deadline with what is known | Finish the assessment afterwards; when a law sets the time, the time sets the order |

Larkfield, Month 13 (fictional): a change to Larkfield's own caching code let 37 customers see part of each other's
loan details through the customer assistant. The assistant's tools were switched off and the change rolled back
first; then the incident was assessed. Larkfield reported the breach to its lead supervisory authority 61 hours after
it became aware.

The legal clock in that case: as of November 2026, the GDPR asks a controller to notify a personal data breach to the
supervisory authority without undue delay and, where feasible, within 72 hours of becoming aware of it, unless the
breach is unlikely to result in a risk to people; information it cannot yet give may follow in phases (Art. 33(1)
and (4)). An EU proposal to change these rules (the Digital Omnibus, procedure 2025/0360(COD)) was still awaiting a
committee decision on that date and is not law.

## Three habits

- **Answer as the role in the stem.** The seat sets what you can do: a deployer cannot retrain a vendor's model; a
  processor cannot report for the controller.
- **Answer by this course's order,** whatever your own company does.
- **No "it depends."** Use the facts in the stem, and nothing beyond them.

## The trap

The tempting wrong option is often a good step on the wrong rung: documenting a decision nobody accountable has
shaped, or acting (signing, launching) because a deadline presses. Ask which option every other option depends on.

## Questions

**Question 1 (the opening question).** In Month 4, Larkfield Financial plans to launch a customer assistant built on
Aldermoor Labs' general-purpose model. The go or no-go sheet for the assistant is not yet complete, and the AI
Governance Committee has not decided. The chief executive wants Aldermoor's contract signed this month to hold the
launch date. What should Larkfield's Head of AI Governance do FIRST?

- A. Sign this month with an exit clause, in case the sheet later shows a problem
- B. Complete the go or no-go sheet with the committee, and let it shape the contract
- C. Have the security team review Aldermoor's data handling, then sign if it passes
- D. Get Aldermoor's warranty that the model is accurate and private, then sign

**Key: B.**
- A: This acts before the facts are known. An exit clause makes a premature commitment easier to undo, but the
  contract would still be written before anyone knows what it must require, such as keeping customers' chats out of
  the vendor's training. FIRST rules out committing now and repairing later.
- B (correct): The go or no-go sheet is the deployer's structured check of the use: its objective, performance, data,
  ethics and workforce. Completed with the committee, it decides whether to go and what the contract must require, so
  every other step depends on it. Assess and involve come before the act of signing.
- C: A security review is a real part of the assessment, but it covers one function and one risk. Signing once it
  passes skips the rest of the sheet (performance, data protection, the people affected) and the committee's
  decision, so it is too narrow to come FIRST.
- D: A warranty is the vendor's word. It may help Larkfield claim against the vendor after harm, but it cannot replace
  Larkfield's own assessment of how it will use the assistant; relying on it hands the deployer's job to someone
  else.

**Question 2 (pause and answer).** A city bus company in South Korea bought a tool that builds its drivers' monthly
shift rosters. Before using it, the company finished an impact assessment, which found that drivers with childcare
duties would be given more night shifts than other drivers. The data team proposes to cap those drivers' night
shifts, write the cap into the assessment and launch next month. What should the company's AI governance team do
NEXT?

- A. Run the impact assessment again to confirm the night-shift finding before any change
- B. Write the proposed cap and its reasons into the impact assessment before the launch
- C. Have drivers' representatives, HR and legal weigh the cap before it is chosen
- D. Launch with the cap in place, and review the night-shift pattern every month

**Key: C.**
- A: Assess is the rung already done. Repeating it delays the decision without adding what is missing, the people who
  must weigh the fix; a new assessment answers new facts or a changed system, and the stem gives neither.
- B: Documenting is the right rung once a decision is made. Writing the cap in now records a fix that only the data
  team has shaped: the drivers it affects, HR and legal have not weighed it, so the record would hold a decision
  nobody accountable has taken. NEXT asks for involve first.
- C (correct): The assessment is finished, so the first rung still missing is involve: the people affected, through
  their representatives, and the functions that own rosters and the law weigh the fix before it is chosen. Their view
  may change the fix itself, and the decision and its reasons are then recorded.
- D: Launching acts before the fix has been weighed or recorded. Monitoring is a real duty once the tool is in use, but
  here it is the right step too early, and the drivers would carry the risk of a fix nobody accountable agreed.

**Question 3 (pause and answer).** An online pharmacy in Spain uses a vendor's chat assistant to answer its
customers. For two hours, a fault let the assistant show some customers other customers' prescription histories, and
the pharmacy switched it off as soon as it learned of it. 40 hours have now passed since it became aware. Its data
protection officer judges the breach likely to result in a risk to the customers, and the team wants to finish its
root-cause investigation, about a week away, before telling anyone. Under the GDPR, as of November 2026, what should
the data protection officer do NEXT?

- A. Notify the supervisory authority now, and send more details in phases as found
- B. Finish the root-cause investigation first, so the authority gets a full report
- C. Ask the assistant's vendor to notify the authority, as its system showed the data
- D. Log the breach as contained, and decide on notice at next week's privacy committee

**Key: A.**
- A (correct): As of November 2026, the GDPR asks the controller to notify the supervisory authority without undue
  delay and, where feasible, within 72 hours of becoming aware of a breach likely to result in a risk; details it
  cannot give yet may follow in phases (Art. 33(1), (4)). The legal clock sets when the report goes.
- B: Assessing before acting is the usual order, but here a legal deadline is already running. A complete report a
  week from now would pass the 72 hours, and the GDPR lets the information follow in phases, so waiting for a
  complete report fails NEXT.
- C: Notification is the controller's duty, and the pharmacy decides why and how its customers' data is processed
  through the assistant. A vendor acting as processor must tell the controller without undue delay (Art. 33(2)); it
  cannot take over the controller's report.
- D: Switching the assistant off stopped the exposure; it did not stop the clock, which runs from the moment the
  pharmacy became aware. Recording the breach is required too (Art. 33(5)), but leaving the decision to next week's
  committee would pass the 72 hours.

## Key terms

- **Governance-ideal answer:** the option an exam keys when several are defensible: the one that follows the
  governance order (assess, involve the right people, document, then act) within the actor's role, unless harm is
  happening now and must first be contained.
- **Qualifier:** the word in a question stem, such as FIRST, NEXT, BEST or MOST, that decides which defensible option
  is the answer.
- **Containment:** the immediate step that stops or limits harm already happening, taken before the cause is known.
- **Go or no-go decision:** the recorded decision, taken by the body that policy names, on whether a proposed AI use
  goes ahead, goes ahead with conditions or stops.

## What comes next in Section 14

Lesson 14.2 reads the stem (qualifiers, seats, the stage); 14.3 drills the life-cycle stage of a scenario; 14.4 takes
apart the pairs of terms most often confused; 14.5 works through case-study sets; the mock exams follow.

## Primary sources (links only)

- IAPP Candidate Handbook (version 5.3.2), "Exam preparation":
  https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blteb8b5d531fd78971/IAPP-Certification_Handbook.pdf
- Regulation (EU) 2016/679 (GDPR), Art. 33(1), (2), (4) and (5): https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Digital Omnibus proposal, procedure 2025/0360(COD), European Parliament Legislative Observatory:
  https://oeil.secure.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD)
- NIST AI 100-1, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, January 2023: GOVERN 5.1 and 6.1
  (p. 24), MAP 1.1 and 1.2 (p. 26), MAP 5.2 (p. 28), MANAGE 1.1 and 1.3 (p. 32):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. This lesson serves every domain; its three questions practice IV.A.1, IV.B.1
and II.A.3.*
