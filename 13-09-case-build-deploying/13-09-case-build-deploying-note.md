# Lesson 13.9 · Case build: Larkfield deploys the assistant and the hiring screener

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The deployer's seat (Domain IV), from Decide to Retire, Month 4 to Month 18, for two of Larkfield
Financial's systems (Larkfield, Aldermoor Labs and Sievewell are fictional): the customer assistant Larkfield built on
Aldermoor's general-purpose model, and the hiring screener it bought whole from Sievewell. Nothing in this lesson is
new: it lays the two deployment files side by side, from the first decision to the day each system stops, using the
parts Sections 12 and 13 taught. It closes the deployer's story; clinics 13.10 and 13.11 come next.

## The two files, side by side

| Stage | Customer assistant · built on Aldermoor's model | Hiring screener · bought whole from Sievewell | Taught in |
|---|---|---|---|
| Decide | Month 4: a go or no-go sheet, decided as a go with five conditions (a DPIA, the contract, a pilot as accurate as Larkfield's own agents, the AI notice, trained agents) | Month 5: Larkfield's own assessment in six steps, beside Sievewell's documents, with a test run | 12.2, 12.7 |
| Contract | Month 5: audit right, 30 days' notice of model changes; at exit, 60 days' notice before Aldermoor retires a model, data and logs back, then a certified deletion | Month 5: audit right, 30 days' notice of model changes; at exit, a deletion certificate, Larkfield's records kept | 12.8 |
| Deploy | EU launch Month 7, US Month 9, Korea Month 10, answering from approved documents; four tools in Month 11, which made it Tier 1 | EU roles from the end of Month 5, US roles from Month 7 | 12.4–12.6 |
| Who decides | The Executive Risk Committee, once the tools made the assistant Tier 1 | The Executive Risk Committee | 12.6 |
| Monitor | Months 9, 12 and 13: a table the index missed, a hidden instruction in an upload, sessions mixed by a caching change. Each entered through a part Larkfield owns | Month 13: HR used it to rank 120 employees, a purpose it was never tested for, and Larkfield stopped that use. Month 14: the quarterly check found a ratio of 71 percent for women in technology roles, under the 80 percent trigger, from a fault inside Sievewell's ranking model | 13.3–13.6 |
| Switch | Month 13: one switch turned every tool off; the tools came back in Month 14, only after the fix and testing | Month 15: the ranking off at all five locations; the knock-out questions and an unscored review kept hiring going; Sievewell given 90 days to fix it | 13.8 |
| Retire | Not yet: the start of a plan sits in Aldermoor's contract | Month 17: Sievewell's fix tested by model validation on Larkfield's recent applicants, failed at 78 percent. Month 18: retired; the contract ended, Sievewell sent a deletion certificate, Larkfield kept its records | 13.8, 13.9 |

## What differs, and what stays the same

**What differs: the seat, and so who can fix what.**

- The assistant is Larkfield's own system running on Aldermoor's model through an interface. That makes Larkfield
  its **provider** (a downstream provider) as well as its deployer: it owes the AI notice on the first screen, and
  it owns every part except the model (the input filters, the index, the checks on answers, the tools, the session
  layer). Every one of the assistant's failures entered through one of those parts, so Larkfield fixed each one
  itself, where it entered.
- The screener is Sievewell's product: Sievewell is its provider, and Larkfield is its **deployer**. Larkfield's
  duties come from using it: as Sievewell instructs, with trained recruiters overseeing it, and with workers'
  representatives and applicants told. When the fault sat inside the ranking model, only Sievewell could fix it.
  Larkfield used what a deployer holds: switch off its own use, report what it found, and test the vendor's fix on
  its own applicants before any return.
- A failure changes nobody's role. A deployer becomes the provider of a high-risk system only by putting its name on
  it or by making a substantial modification, such as turning it to a purpose it was not assessed for.

**What stays the same.**

- Both are Tier 1 systems under the same committee, both contracts carry an audit right and notice of model changes,
  and Larkfield keeps both files.
- Both files used the same switch shape: switch first, with a fallback ready, and back on only on evidence.
- Both will need the same last page: what is kept, what is deleted and certified, who is told, and who answers the
  people who relied on the system on the day it stops.

**Where one file can teach the other.** The case does not record a step where one file changed the other; the lesson
draws the parallels. The switch shape is the same in both. And the screener's last page is the one the assistant's
file is missing: see "My suggestion" below.

## Decommissioning: what retiring the screener settled

**Decommissioning** takes a system out of use for good and settles what it leaves behind: its data, models and logs,
its contracts, and the people and processes that relied on it, with the records kept. It is not the same as
**deactivation**: the ranking was switched off in Month 15 and could have come back on evidence, while Sievewell's
service went on collecting applications and asking the knock-out questions. The screener was decommissioned only in
Month 18.

| Item | Month 18 | Whose |
|---|---|---|
| The contract | Ended | Larkfield's record |
| Data held by Sievewell | Deleted, with a deletion certificate | Larkfield's record |
| Larkfield's records | Kept | Larkfield's record |
| People who relied on it | Recruiters, hiring managers and applicants told; workers' representatives informed | Larkfield's record |
| The AI inventory entry | Marked retired, with the date and the reason | Larkfield's record |
| The open incident | Closed with the retirement, the records kept with it | Larkfield's record |
| The hiring process | The knock-out questions move to Larkfield's own application form; unscored review carries on as the way Larkfield hires | Larkfield's record |

Every row is in Larkfield's record for Month 18: a complete checklist.

**The order matters.** Decide what must be kept and take it back first: records, logs and anything a late complaint
or an authority might need. Only then let the vendor delete the rest, and ask for proof that it did.
Larkfield's exit ran in this order.

## My suggestion: write the assistant's retirement plan now

The assistant has not been retired, yet its file already holds the start of a plan, in Aldermoor's contract. I'd copy
the screener's last page into it now, because Aldermoor can retire its model on 60 days' notice, and 60 days is short
for a system that answers customers in three regions. The page would say:

1. What Larkfield keeps (its records and the logs it needs), and what Aldermoor returns.
2. What is deleted and certified, and by whom.
3. Who is told: customers, the agents, the teams that own each part.
4. Who answers customers on the day the assistant stops.

This is a suggestion, not a rule, and not a step in Larkfield's story.

## What the law and the frameworks say (checked 28 November 2026)

- **EU AI Act.** As of November 2026, the deployer duties for high-risk systems listed in Annex III, hiring tools
  among them, apply from 2 December 2027 (Art. 113, third paragraph, point (c)(i), as amended in 2026); Larkfield's
  story is set after that date. A deployer uses a high-risk system in line with its instructions for use (Art. 26(1)),
  assigns human oversight to people with the competence and authority for it (Art. 26(2)), monitors it, and where it
  has reason to consider that the system presents a risk, suspends use and informs the provider and the market
  surveillance authority (Art. 26(5)). It keeps the logs under its control for at least six months (Art. 26(6)) and
  informs workers' representatives and the affected workers before using such a system at work (Art. 26(7)). A
  provider that integrates an AI model into its own system is a downstream provider (Art. 3(68)); a deployer becomes a
  provider only through Art. 25(1). People must be told when they interact with an AI system, unless it is obvious
  (Art. 50(1)). Withdrawing or recalling a product is the provider's corrective action (Art. 20(1)).
- **GDPR.** When the service ends, a processor deletes or returns the personal data, at the controller's choice
  (Art. 28(3)(g)), and personal data is kept no longer than its purpose needs (Art. 5(1)(e)).
- **NIST AI RMF 1.0.** Processes to decommission and phase out AI systems safely, without increasing risk (GOVERN
  1.7); mechanisms to supersede, disengage or deactivate a system (MANAGE 2.4); post-deployment monitoring plans that
  include decommissioning (MANAGE 4.1).

## The traps

1. **Built on a model, left to the vendor.** A system built on a vendor's model is treated as the vendor's problem.
   Whoever built the system owns the parts it built.
2. **Switched off, taken for retired.** Deactivation can be reversed; decommissioning ends use and settles what the
   system leaves behind.
3. **Contract canceled, records lost.** A retirement that cancels first lets a deletion clause erase the records and
   logs still needed.

## Key terms

- **Downstream provider**: a provider of an AI system that integrates an AI model, whether its own or one supplied by
  another company.
- **Deployer**: an organization or person that uses an AI system under its own authority in a professional capacity.
- **Deactivation**: switching an AI system off, or suspending a function, under a pre-agreed policy and procedure.
- **Decommissioning**: taking an AI system permanently out of use, safely, and settling what it leaves behind: its
  data, models and logs, its contracts, and the people and processes that relied on it, with the records kept.

## Questions

### Question 1 (the opening case)

A Croatian online retailer is retiring a vendor's hiring tool after the vendor's fix for a fairness problem failed the
retailer's own test. The vendor's cloud still holds applicants' CVs and scores and the tool's logs. HR proposes
canceling the subscription at month end and letting the contract's standard deletion clause erase everything. What
should the governance team do FIRST?

- A. Cancel at month end, then let the deletion clause erase everything the vendor holds
- B. Get back records and logs it must keep, then have the rest deleted and certified
- C. Ask the vendor to retrain the tool on its own applicants until it passes the test
- D. Keep paying for the switched-off tool until every complaint period has run out

**Key: B.**

- A (wrong): canceling first lets the deletion clause run before anyone has decided what must be kept. The vendor
  would erase the records and logs the retailer may need to answer a late complaint or an authority, and a standard
  clause may not even prove that the deletion happened. FIRST rules it out: it comes after the records are back.
- B (right): decommissioning settles what a system leaves behind before it ends. The retailer decides which records
  and logs it must keep and takes them back; only then does the vendor delete the rest and certify it. Under the GDPR
  the processor returns or deletes the personal data at the controller's choice when the service ends.
- C (wrong): retraining is the vendor's work and belongs to an earlier stage: the tool is being retired because a fix
  already failed the retailer's own test. A deployer cannot retrain a vendor's model, and another attempt settles
  nothing about the data and records the exit leaves behind.
- D (wrong): paying to keep a switched-off tool leaves applicants' personal data at the vendor with no purpose, which
  the GDPR's storage limitation rules out, and it still never decides which records the retailer needs. Those records
  belong in the retailer's own hands, kept for a stated period.

*The pattern:* a contract about to end while a vendor still holds data. FIRST asks for the step every other step
depends on: decide what must be kept and get it back before anything is erased (GDPR Art. 28(3)(g); NIST GOVERN 1.7).
As of November 2026, once the EU AI Act's high-risk rules reach hiring tools on 2 December 2027, a deployer also
keeps the logs under its control for at least six months (Art. 26(6)).

### Question 2 (pause and answer)

Suppose that in Month 16, a manager comparing Larkfield Financial's two deployment files argues that a failure in the
customer assistant, which Larkfield built on Aldermoor's general-purpose model, and a failure in the hiring screener,
bought whole from Sievewell, should be handled the same way, since Larkfield is the deployer of both. Which statement
BEST describes the difference?

- A. Both: Larkfield reports the failure to the vendor and waits for the vendor's fix
- B. Screener: a fault makes Larkfield its provider, so Larkfield must fix the model
- C. Assistant: Larkfield fixes its own parts; screener: it stops, reports and tests
- D. Assistant: Aldermoor answers for every failure, as the provider of the model

**Key: C.**

- A (wrong): this treats a system built on a vendor's model as the vendor's problem. Larkfield provides the assistant
  and owns every part except Aldermoor's model, and its failures in Months 9, 12 and 13 entered through those parts
  (the index, the input filters, the session code), so reporting and waiting would leave them unfixed.
- B (wrong): a fault found in use changes nobody's role. A deployer becomes a high-risk system's provider by putting
  its name on it or by making a substantial modification, such as turning it to a purpose it was not assessed for; a
  failure does neither, and Larkfield cannot retrain Sievewell's model in any case.
- C (right): on the assistant Larkfield is the downstream provider and owns the filters, the index, the checks, the
  tools and the session layer, so it fixes failures there itself. On the screener it can only stop its own use,
  report to Sievewell (and, on a risk, to the authority) and test any fix on its own applicants before use resumes.
- D (wrong): Aldermoor provides the general-purpose model, yet Larkfield provides the assistant built on it and runs
  every other part. A table missing from the index or a caching change in Larkfield's own code is Larkfield's to fix,
  whoever made the model underneath.

*The pattern:* how a system was obtained decides who can fix it. Built on a vendor's model: the builder is the
system's provider and fixes its own parts. Bought whole: the deployer suspends its own use, informs the provider (and
the authority on a risk) and tests any fix before use resumes (EU AI Act Arts. 3(68), 25(1), 26(5); applying to
hiring tools from 2 December 2027, as of November 2026).

### Question 3 (pause and answer)

Suppose that in Month 15, on the day Larkfield Financial switches off its hiring screener's ranking at all five
locations, keeping only the knock-out questions, a recruiter asks whether the screener has now been decommissioned.
Which answer is MOST accurate?

- A. Yes: with the ranking off everywhere, the screener's use has ended for good
- B. Yes: Sievewell has 90 days to fix it, and then the contract simply ends
- C. No: only Sievewell, as the provider, can decommission a system it put on the market
- D. No: it is deactivated; decommissioning ends use and settles its data and contract

**Key: D.**

- A (wrong): this takes deactivation for decommissioning. In Month 15 Sievewell's service still collected
  applications and asked the knock-out questions, the use outside New York City was suspended with a defined way back,
  and nothing about the screener's data, contract or records had been settled.
- B (wrong): the 90 days were Sievewell's deadline to deliver a fix, not a term that ends the contract. The contract
  ended only in Month 18, when Larkfield retired the screener, with a deletion certificate from Sievewell and
  Larkfield's own records kept.
- C (wrong): a provider's withdrawal or recall of its product is a different act. A deployer retires its own use of a
  system, as Larkfield did in Month 18, and NIST expects every organization to have processes for decommissioning and
  phasing out its AI systems safely.
- D (right): switching the ranking off is deactivation: it can be reversed on evidence, and Sievewell's service stayed
  in use for the knock-out questions. Decommissioning ends a system's use for good and settles its data, contract and
  records, which for the screener came in Month 18.

*The pattern:* a stem that asks whether something switched off is now gone. Deactivation can be undone on evidence;
decommissioning ends use and settles what the system leaves behind (NIST MANAGE 2.4 and GOVERN 1.7; EU AI Act Art.
26(5) for the deployer, Art. 20 for the provider's withdrawal or recall).

## Next

Clinics 13.10 and 13.11 drill Domain IV in the exam's shape: questions on deciding, deploying, monitoring and
retiring, each wrong option explained.

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689, Arts. 3(68), 20, 25, 26, 50 and 113, consolidated version of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- GDPR, Regulation (EU) 2016/679, Arts. 5(1)(e) and 28(3)(g): https://eur-lex.europa.eu/eli/reg/2016/679/oj
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), GOVERN 1.7, MANAGE 2.4 and MANAGE 4.1:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Larkfield Financial, Aldermoor Labs and Sievewell are fictional companies used throughout this course. Indicator
numbers are this course's.*
