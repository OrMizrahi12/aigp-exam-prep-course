# Lesson 14.9 · Rapid review: Domain IV on one map

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Exam blueprint and NIST facts checked 28 November 2026.*

The questions below are original exam-style questions written for this course. Larkfield Financial, Aldermoor Labs,
Sievewell and Mirelle are the course's fictional companies.

## Domain IV on one map

Domain IV, governing AI deployment and use, carries 21–25 of the exam's scored questions: IV.A 6–8, IV.B 5–7,
IV.C 9–11 (Body of Knowledge v2.1, effective 2 February 2026, checked 28 November 2026). Everything on this map
happens in the deployer's seat, from the Decide stage to Retire; Monitor is examined from both seats. IV.C, the largest
competency, takes two columns. Read the map column by column. If a line below feels shaky, go back to the lesson in the
last column.

**Column 1 · IV.A Decide what to use**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| IV.A.1 | Context of the use case | Before you sign, weigh five lines: the business objective and how it is measured, the performance required on your own cases, the data and your right to use it, the ethics (who could be harmed, who must be told), and workforce readiness | Month 4: the customer assistant's go or no-go sheet ends in a go with five conditions (a DPIA, the contract, a pilot as accurate as Larkfield's own agents, the AI notice, trained agents) | 12.2 |
| IV.A.2 | Model types | Four pairs: classic or generative, proprietary or open, small or large, text-only or multimodal. Each brings its own duties, and only a test on your own task shows which fits | Month 4: Larkfield picks a large generative model, Aldermoor 5, because answering questions nobody listed needs breadth | 12.3 |
| IV.A.3 | Deployment options | Where the model runs (cloud, on premises, edge), how it is adapted (as it comes, fine-tuned, with retrieval) and whether it acts (agentic tools). Each choice moves who controls what | Month 4: the assistant runs on Aldermoor's model in its EU cloud region and answers from Larkfield's approved documents through retrieval; tools follow in Month 11 | 12.4–12.6 |

**Column 2 · IV.B Assess before use**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| IV.B.1 | Impact assessment on the selected system | Reuse the provider's papers where they fit, check them against your own facts, and test again on your own people. The people step is the deployer's alone | Month 5: before the hiring screener is used, it ranks Larkfield's recent applicants in a test run, beside Sievewell's documents | 12.7 |
| IV.B.2 | Vendor and licensing agreements | A vendor owes only what it signs: read use of your data, intellectual property, warranties, liability, audit, incident notice, change notice and exit, and how they work together | Month 5: Aldermoor signs audits through an independent auditor and 30 days' notice of a material model update, with a window to test it | 12.8 |
| IV.B.3 | Deploying your own proprietary model | Build it and both seats are yours: every provider duty and more potential liability, in exchange for control of the data, the design and the timing of change | Month 4: Larkfield turns down a vendor's ready-made credit score it could neither explain nor test on its own markets and groups, and builds version 4 itself | 12.9 |

**Column 3 · IV.C Run and watch** (first half of the largest competency)

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| IV.C.1 | Policies, procedures and ethics applied in deployment | Each policy becomes a routine with an owner, a rhythm and a record: data governance, risk management, issue management, user training, human oversight and acceptable use | Month 9: conversation sampling catches a wrong answer about payment protection on day 22, and triage first asks who was hurt (INC-004) | 13.1–13.3 |
| IV.C.2 | Monitoring, maintenance, updates and retraining | The provider watches its system across its clients; you watch your own people's outcomes and test every update before it reaches them. So Monitor sits in both seats | Month 8: Larkfield's own monitoring by age group catches Mirelle's unannounced model switch on day 9 (INC-002) | 13.4 |
| IV.C.3 | Periodic assessment | On a set date and on named triggers, check that the assessment still holds, with audits, red teaming, threat modeling and security testing. A dashboard sees only what you chose to measure | Month 17: the internal audit finds vendor change notices tracked nowhere central | 13.4 |

**Column 4 · IV.C When use goes wrong** (second half of the largest competency)

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| IV.C.4 | Documenting incidents, issues, risks and post-market monitoring plans | One file kept as events happen: the incident and issue log, the risk register, the breach record, the logs, reports to providers, and your part in the provider's post-market monitoring | Month 13: Larkfield answers a regulator's letter from records it already kept | 13.5 |
| IV.C.5 | Secondary uses and downstream harms | Forecast how the system, its outputs or its data could be turned beyond its purpose, and reduce the harm: write the not-for list, limit access, put the permitted use in the contract | Month 13: HR's restructuring team uses the hiring screener to rank 120 employees for redeployment, and the use is stopped (INC-007) | 13.6 |
| IV.C.6 | External communication plans | A plan written before anything breaks: audiences, triggers, owners and approvers, channels, templates and timing, with one set of facts for everyone | Month 13: after the session mix-up (INC-006), the lead authority is told at 61 hours and the 37 customers directly | 13.7 |
| IV.C.7 | Deactivating or localizing a system | Triggers, who decides and who acts, a fallback ready, the ways to switch off (all of it, a rollback, one feature, one region) and a way back only on evidence | Month 15: the screener's ranking is switched off everywhere, and recruiters keep hiring without a score | 13.8 |

**Read across the pins.** The left half falls in Months 4 and 5, at the Decide stage; the right half runs from
Month 8 to Month 17, at Monitor and Retire. With one evening left, spend it on the right half: those two columns are one
competency, IV.C, with 9–11 of the 21–25 questions.

**The two seats at Retire.** Retire is examined from the deployer's seat only. When a provider withdraws or recalls
its system, that is the provider's Monitor work; each deployer that must stop using it is at Retire, in its own seat.

## The trap, and how to beat it

A stem rarely names its indicator. **Place the stem on the map first, then use that part's one line.** The wrong
options are often true lines from a neighboring part of the map, which is why every option can sound right: in
question 1 below, a green dashboard is true and still answers the wrong question.

The order assess, involve, document, then act has one exception: when harm is happening now, contain it first (within
your role), then assess.

## Key terms

| Term | Definition |
|---|---|
| Deployer | An organization or person that uses an AI system under its own authority in a professional capacity; purely personal use does not make someone a deployer |
| Context of use | The setting in which an organization will use an AI system: its purpose there, the people who use it and are affected by it, the data it meets and the conditions it runs under |
| Periodic assessment | A planned review, on a set date and on named triggers, of whether a system's impact and risk assessments still describe its use, the people it affects and their risks |

## The lesson's three questions

### Question 1 · the opening question (scenario, qualifier BEST) · IV.C.3

A regional airline has used a vendor's chat assistant for a year to answer questions about bookings and baggage. Every
measure on its monitoring dashboard, from wrong answers to complaints, has stayed within its action level. In the
spring, the assistant was given tools to rebook flights and issue travel vouchers, which went live after the vendor's
own security review. The board now asks how the airline will know that the assistant stays reliable and safe against
misuse. Which proposal BEST answers the board?

- **A.** Keep the monthly dashboard as it is, since every measure has stayed within its level
- **B.** Plan periodic assessments: an audit, threat modeling and red-team tests of the tools
- **C.** Rely on the vendor's security review, which tested the tools before launch
- **D.** Add an audit right to the contract, so the airline can inspect the vendor's model

**Key: B.**

- **A** (not keyed): Monitoring is a real duty and the figures are reassuring, yet a dashboard watches only the measures someone chose, such as wrong answers and complaints. Misuse of new tools that can rebook flights and issue vouchers will not show there until it has already happened, so this is a true line from the wrong part of the domain.
- **B** (keyed): Correct. The board asks whether the assistant stays reliable and safe against misuse, which is the work of periodic assessment: planned audits and adversarial testing, such as threat modeling and red teaming, aimed at the new tools. NIST's framework asks for security and resilience to be evaluated and for independent assessors in regular assessments.
- **C** (not keyed): The vendor's review is useful evidence, but it tested the vendor's product once, before launch, and not the airline's own tools, settings and customers over time. Leaning on one clean test by the vendor is blind reliance; the deployer still owes its own checks.
- **D** (not keyed): An audit right is a vendor-agreement term, settled before signing. It lets the airline check the vendor's practices, yet it tests nothing about how the airline's own assistant and its new tools hold up against misuse today.

*The pattern:* monitoring asks whether the chosen measures stay in range; periodic assessment asks whether the system
still holds up, especially after a new capability. Lesson 13.4.

### Question 2 · pause and answer (scenario, qualifier FIRST) · IV.A.1

A regional newspaper wants to use a vendor's generative model to write first drafts of local sports reports from match
data. The editor-in-chief's proposal says only that the paper must keep up with its rivals. The IT team has already
shortlisted two models and asked both vendors for draft contracts. What should the governance review settle FIRST?

- **A.** Which of the two shortlisted models suits a sports newsroom better
- **B.** Which terms the contract needs on the paper's match data and the drafts
- **C.** What the drafts must achieve, and how to measure that against today's reporting
- **D.** How editors will check published reports for errors once the drafts are in use

**Key: C.**

- **A** (not keyed): Choosing a model is the next step of the decision, model types. With no stated objective there is nothing to test the two candidates against, so the comparison would rest on the vendors' demos instead of what the paper needs.
- **B** (not keyed): Terms on data use and on the drafts matter, but they belong to the vendor agreement, once the paper has decided that this use is worth pursuing and on what conditions.
- **C** (keyed): Correct. The context of the use case starts with the business objective and how success will be measured against today's way of working. Keeping up with rivals is not a measure, so nothing else in the decision, from the model to the contract, can yet be judged.
- **D** (not keyed): Editorial checks on published reports are a real control, but they belong to operation, after the decision. They also need a goal to check the drafts against, which the proposal still lacks.

*The pattern:* the domain's story starts with the use case; a step from a later part is a true line from the wrong part.
Lesson 12.2.

### Question 3 · pause and answer (scenario at Larkfield, qualifier BEST) · IV.B.2

In Month 5, Larkfield Financial is marking up Aldermoor Labs' draft contract for the general-purpose model behind its
customer assistant. The draft caps all of Aldermoor's liability at 12 months of fees and places Aldermoor's indemnity
against claims that the assistant's outputs infringe intellectual property inside that cap. What should Larkfield BEST
ask for?

- **A.** Carve the indemnity, data protection and confidentiality breaches out of the cap
- **B.** Remove every limit on liability, so that Aldermoor pays any loss in full
- **C.** Drop the indemnity, since copyright may protect none of the assistant's answers
- **D.** Accept the cap, since the indemnity already moves the copyright risk to Aldermoor

**Key: A.**

- **A** (keyed): Correct. With the indemnity inside a cap of 12 months of fees, one large infringement claim could use up the whole cover. Carving the indemnity, data protection and confidentiality breaches out of the cap keeps the cover where the largest losses lie, and it is what Aldermoor signed in Month 5.
- **B** (not keyed): Unlimited liability is an extreme that vendors do not sign, and asking for it can stall a contract the assistant's pilot depends on. A cap is normal; the governance question is which claims sit outside it.
- **C** (not keyed): Whether copyright protects the assistant's answers is a question about Larkfield's own rights in them. The indemnity covers a different risk, claims that the answers infringe someone else's work, so dropping it gives up real protection.
- **D** (not keyed): The indemnity moves the risk only up to the cap: inside it, Aldermoor pays at most 12 months of fees, whatever the claim. Accepting the draft relies on a promise that may not cover one large claim.

*The pattern:* read how the terms work together; keep the cap and carve out the claims where losses could be largest.
Lesson 12.8.

## Video chapters

- `00:00` The result and overview
- `00:29` A question to start
- `01:05` The map, part by part
- `01:22` IV.A · Decide what to use
- `02:20` IV.B · Assess before use
- `03:10` IV.C · Run and watch
- `04:04` IV.C · When use goes wrong
- `05:22` Read across the pins
- `05:40` Put the map to work
- `07:16` Summary and key terms

## Where to practise next

This is the last of the four rapid reviews (lessons 14.6 to 14.9): you now have a map for every domain. The mock exams
put all four maps to work: lesson 14.10 plans your exam day, then mock exam 1 (100 questions, 2 h 45 min) and its
debrief in lesson 14.11, then mock exam 2 and lesson 14.12. The Domain IV checkpoint (25 questions, after Section 13)
and the clinics 12.10, 13.10 and 13.11 drill every indicator on this map.

## Sources (checked 28 November 2026)

- IAPP, AIGP Body of Knowledge and Exam Blueprint, version 2.1 (effective 2 February 2026), the Domain IV competencies,
  performance indicators and item ranges: https://iapp.org/certify/body-of-knowledge-aigp
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1): GOVERN 1.5 (p. 23), GOVERN 6.1 (p. 24), MAP 1.3 and MAP 1.4
  (p. 26), MAP 3.1 (p. 27), MEASURE 1.3 (p. 29), MEASURE 2.7 (p. 30):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions 1–3 test IV.C.3, IV.A.1 and IV.B.2.*
