# Lesson 14.5 · Working a case-study set: the method, then two full sets

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Facts checked 28 November 2026.*

**The idea.** A case-study set gives you one longer story and four or five questions on it, from any domain and from
either seat. The real risk is time: going through the story again for every question, and still missing the one fact
that decides. This note gives a method in five moves, then two full sets written for this course, eight exam-style
questions across all four domains. Case one returns to Larkfield Financial, the course's fictional lender, from a
vendor's silent update to the closing of an incident (questions 1 to 4). Case two follows a public university's online
exams (questions 5 to 8); the university and its vendor are invented for this note. Every option, right or wrong, is
explained below. Legal facts are stated as of November 2026.

## The method: five moves for a case set

| Move | What you do | What it saves you from |
|---|---|---|
| 1 · Stems first | Read the questions' stems before the story | Reading the story without knowing what to hunt for |
| 2 · Read once, mark | Read the story once and mark four things: who acts, when, in which seat, and which law applies | Going back through the whole story for each question |
| 3 · Story order | Answer in the story's order: the questions follow it | Mixing up months, and facts that were not yet true |
| 4 · Case facts only | Use only the facts the case gives; an option that needs a fact from outside is usually the trap | Answers built on a fact you supplied yourself |
| 5 · Move on | Go back only to a fact you marked | Running out of time on one question |

Each question then still gets the four moves: **stage** (where the question's month sits on the life cycle), **seat**
(who acts, on whose system), **qualifier** (the capitalized word that decides: FIRST, BEST, MOST likely, MAIN, THREE)
and **eliminate** (the fact that rules each option out). Notice the details that decide nothing (a product launch in
another market, a new logo): case studies carry them on purpose.

## Where each question sits

| Question | Domain · indicator | Stage · seat | The pattern |
|---|---|---|---|
| 1 · A silent vendor update | IV · IV.C.2 | Monitor · deployer | Harm running, system not yours: contain within your role |
| 2 · The vendor's add-on | II · II.C.1 | Decide · deployer | Classify each system on its own purpose; check for a banned purpose first |
| 3 · Johanna's application | II · II.A.3 | Monitor · deployer | Decide again on corrected data; never assume the outcome |
| 4 · Closing the incident (select three) | III · III.C.4 | Monitor · developer | An incident closes on evidence: people put right, report complete, register updated |
| 5 · Flagged for following the rules | I · I.A.2 | Decide · deployer | Combine two facts to find the group a system harms |
| 6 · The assessment still owed | II · II.C.6 | Decide · deployer | The kind of body triggers the fundamental rights assessment |
| 7 · The board's figures | IV · IV.C.1 | Deploy · deployer | Agreement is not accuracy; review needs time, training and authority |
| 8 · The vendor's labels | III · III.B.4 | Data · developer | Labels that echo the model feed its errors back |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop, route to people or roll back,
within your role, keeping the evidence), and then the order resumes. Question 1 is that exception: genuine customers
are failing the identity check and waiting 26 hours, and the deployer contains the harm by bringing its own evidence
to the only party that can undo the change.

## Key terms

- **Case-study set:** a group of questions that share one longer scenario, each testing a different point.
- **Biometric verification** (one-to-one): comparing a person's biometric data with the stored template of the person
  they claim to be, to confirm the claim. The EU AI Act excludes verification whose sole purpose is to confirm identity
  from its listed high-risk biometric uses.
- **Biometric categorization system:** under the EU AI Act, an AI system that assigns people to categories (such as
  age, sex or ethnicity) on the basis of their biometric data, unless the function is purely ancillary to another
  commercial service and strictly necessary for objective technical reasons.
- **Personal data breach:** a breach of security leading to the accidental or unlawful destruction, loss, alteration
  or unauthorized disclosure of, or access to, personal data.
- **Serious incident:** under the EU AI Act, an incident or malfunction of an AI system that leads to death or serious
  harm to health, serious and irreversible disruption of critical infrastructure, a breach of fundamental-rights
  obligations, or serious harm to property or the environment. It is a separate label from a personal data breach,
  with its own clock.
- **Fundamental rights impact assessment (FRIA):** the assessment certain deployers of high-risk systems must make
  before first use, of the system's effects on the fundamental rights of the people it may affect.
- **Automation bias:** the tendency of people to over-rely on a system's output and to accept it without enough
  scrutiny.
- **Feedback loop:** a cycle in which a system's outputs shape the data it later learns from, so that a skew in its
  decisions is repeated and can grow.

## The trap

Three wrong options in these sets need a fact the case never gives: that Johanna's salary was among those misread
(question 3, option A), that poor light causes flags (question 5, option C), and that other universities' boards follow
different rules (question 8, option D). Each sounds likely, and each imports something from outside the story. Before
you choose an option, ask where in the case its premise is written. If you cannot point to it, strike the option.

## Case study 1 · Larkfield Financial (questions 1 to 4)

Larkfield Financial (fictional) is a lender based in Dublin. Its story is set after the EU AI Act's high-risk rules
apply.

Its identity check, bought from Mirelle, matches each applicant's selfie to their identity document. Failed matches go
to Larkfield's review team. The contract has no term on notice of model changes or on rollback.

Month 8. On day 2, Mirelle switches to a new matching model without telling Larkfield. Failed matches of genuine
customers rise from 1.9 to 3.4 percent, and to 7.9 percent for those aged 70 and over; the median wait for review grows
from 9 to 26 hours. Larkfield's monitoring flags the rise on day 9. Also this month, a proposal to use Mirelle's
add-on, which estimates each customer's age, sex and race or ethnic origin from the selfie, reaches intake.

Month 9. From day 3, after the open-banking aggregator changes its transaction categories, Larkfield's own mapping
feeds its credit model the salaries of 1,900 German applicants as irregular income; about 410 are wrongly declined.
The records arrive intact. On day 8, Johanna Brehm, a German applicant, is declined automatically. On day 10 she asks
for the reasons and a human review, and an underwriter upholds the decline. A weekly report catches the jump in German
declines on day 13. On day 16, Larkfield sends an incomplete first report to the market surveillance authority. The
customer assistant launches in the US.

Month 10. The mapping is fixed and tested on the new categories, a daily decline-rate check is added, and the affected
applications are being decided again. Johanna complains to a German data protection authority, which passes her case to
Larkfield's lead authority in Ireland.

**The facts that matter:** Larkfield deploys Mirelle's check, which only verifies identity; failed matches already go
to a person; the add-on infers race; Johanna was declined on day 8, inside the days of the mapping error; the records
arrived intact; the day 16 report was incomplete; as of November 2026, the EU AI Act's high-risk rules apply to Annex
III systems from 2 December 2027, so this story is set after that. The assistant's launch decides nothing.

**Question 1** (IV.C.2 · hard · case set · Monitor, deployer)

On day 9 of Month 8, Larkfield's monitoring flags the rise in failed matches. What should Larkfield do FIRST?

- **A.** Tell the market surveillance authority and suspend the check, as a deployer must
- **B.** Send Mirelle its failure rates by age group and ask for a rollback
- **C.** Wait for Mirelle's own evaluation of the new model before taking any step
- **D.** Switch the check off and verify every applicant by hand until Mirelle explains

**Answer: B.**

- **A:** The duty to inform the authority and suspend use (EU AI Act Art. 26(5)) binds deployers of high-risk systems.
  A check whose sole purpose is to confirm a person is who they claim is biometric verification, which Annex III point
  1(a) leaves out, so this check is not high-risk and the duty does not reach it.
- **B:** The key. Harm is ongoing, failed matches already reach Larkfield's review team, and only Mirelle can undo its
  own change. The containment within the deployer's power is to put its own figures, by age group, before the provider
  and ask for the rollback, even though the contract gives it no right to one.
- **C:** Waiting relies on the vendor that made the change without notice, while genuine customers keep failing and
  waiting 26 hours. Larkfield's own monitoring has already measured the harm, and that evidence is enough to act on.
- **D:** Failed matches already go to a person, so the harm is the extra failures and the longer wait. Checking every
  applicant by hand would lengthen the wait for everyone, a remedy larger than the problem it is meant to cure.

*The pattern:* Contain within your role. Harm is happening now, so the first step is the one that stops it, taken by
the actor who can take it and in proportion to the harm. NIST asks for contingency processes for failures in
third-party AI systems (GOVERN 6.2) and for third-party risks to be monitored with controls applied (MANAGE 3.1).
Lesson 13.4.

**Question 2** (II.C.1 · hard · case set · Decide, deployer)

Also in Month 8, the proposal to use Mirelle's add-on reaches Larkfield's intake. Under the EU AI Act, how is the add-on
BEST classified?

- **A.** A prohibited practice, because it infers race or ethnic origin from a face
- **B.** A high-risk system, because it sorts customers by sensitive traits from their faces
- **C.** A limited-risk system, once customers are told their faces are analyzed
- **D.** Outside the high-risk list, since it extends a check that only verifies identity

**Answer: A.**

- **A:** The key. Since 2 February 2025 the EU AI Act prohibits biometric categorization that infers a person's race
  (Art. 5(1)(g)). The age and sex estimates alone would be high-risk, yet one prohibited purpose is enough to bar the
  add-on.
- **B:** Categorization by sensitive traits is high-risk under Annex III point 1(b), which fits the age and sex
  estimates. Inferring race goes further: Art. 5(1)(g) prohibits it outright, so the high-risk route never opens.
- **C:** Art. 50(3) tells deployers of permitted categorization systems to inform the people exposed. A notice cannot
  make a prohibited practice lawful, and inferring race is prohibited.
- **D:** The exclusion in Annex III point 1(a) covers a check whose sole purpose is to confirm identity. The add-on
  estimates traits instead, a different purpose, so the exclusion does not carry over to it.

*The pattern:* Same vendor, different system: classify each one on its own purpose, and check for a prohibited purpose
first, because one is enough to end the question. Lesson 6.4.

**Question 3** (II.A.3 · hard · case set · Monitor, deployer)

In Month 10, Johanna Brehm's complaint reaches Larkfield's lead authority. A Larkfield manager proposes to leave her
application out of those being decided again, because an underwriter already reviewed her decline at her request. What
is Larkfield's BEST step on her application?

- **A.** Approve her loan at once, since the misread salaries caused those days' declines
- **B.** Keep the decline, since an underwriter reviewed it at her request on day 10
- **C.** Score her application again with her income read correctly, and decide it afresh
- **D.** Leave her application as it stands until the lead authority rules on her complaint

**Answer: C.**

- **A:** Nothing in the case says her salary was misread: about 410 of the 1,900 applicants affected were wrongly
  declined, and she may have been declined for another reason. Approving at once imports a fact the case never gives.
- **B:** This is the manager's proposal. Her review on day 10 ran on the same input as the decline, so it could only
  confirm the error. A review that cannot see inaccurate data does not cure the decision it reviews (GDPR Arts.
  5(1)(d), 22(3)).
- **C:** The key. She was declined automatically on day 8, in Germany, inside the days when salaries were misread, and
  her review saw the same input. As controller, Larkfield corrects inaccurate data without delay (GDPR Art. 5(1)(d))
  and decides again on the corrected input, which her right to contest also calls for (Art. 22(3)).
- **D:** Larkfield's duties as controller apply whether or not an authority is looking. Waiting for a ruling would leave
  a possibly wrong decision in place for months.

*The pattern:* Mark when and where. Her day 8 decline is the fact that decides, and her day 10 review ran on the same
input, so it gives no reason to leave her out of the applications being decided again. Under the GDPR, inaccurate
personal data are rectified or erased without delay (Art. 5(1)(d)), the person may have them rectified (Art. 16), and
for an automated decision the controller gives at least human intervention and the chance to express a view and to
contest (Art. 22(3)); a review counts only if it could see and correct what went wrong. Decide again on correct data,
without assuming the outcome. Lesson 4.5.

**Question 4** (III.C.4 · hard · case set, select three · Monitor, developer)

In Month 10, the fixed mapping has passed its tests and the daily check has run clean for a month. Which THREE should
be true before Larkfield closes the incident? Select 3.

- **A.** Every applicant wrongly declined in those days has been decided again
- **B.** The complete report has followed the incomplete first one of day 16
- **C.** The risk register records the tested mapping and the daily check
- **D.** The lead data protection authority has been told of a personal data breach
- **E.** The credit model has been retrained on the corrected income records

**Answer: A, B and C.**

- **A:** A key. People put right is part of closing: the applicants wrongly declined, about 410, are decided again on
  correct data before the incident can close.
- **B:** A key. The day 16 report was an incomplete first report, which the EU AI Act allows when a complete report
  follows (Art. 73(5)). Closing before it is sent would leave the provider's reporting duty open.
- **C:** A key. The register must show the controls that now treat the risk, so the next review rates it on what is
  really in place. An incident whose lesson never reaches the register can recur unseen.
- **D:** No breach occurred: the records arrived intact, and the misreading came from Larkfield's own mapping, not from
  a breach of security (GDPR Art. 4(12)). The 72-hour notice (Art. 33) applies to breaches only.
- **E:** The model did what it was built to do with the inputs it received; the fault sat in the mapping, now fixed and
  tested. Retraining would change a model that was never the cause.

*The pattern:* An incident closes on evidence, not when the symptom stops: cause removed, fix verified, people put
right, report complete, register updated. NIST asks that incidents be tracked, responded to and recovered from, each
step documented (MANAGE 4.3). Lesson 11.4.

**Case one, the marks:** the review team for question 1; the race inference for 2; day 8 for 3; the intact records and
the incomplete report for 4. One or two marks per question, and no second reading of the story.

## Case study 2 · A public university's online exams (questions 5 to 8)

A public university in Portugal buys a remote-proctoring system for its online exams from a software company in
Estonia. The system is high-risk under the EU AI Act, whose high-risk rules apply.

Under the university's rules, each student sits the exam alone in a quiet room, and anyone without one may book a
campus exam room. Answers are typed, with an on-screen calculator, and paper is not allowed. Blind students may use
screen-reading software that reads the questions aloud.

The system watches each student's webcam and microphone. It flags an exam when it detects a second face, a voice other
than the student's, or eyes away from the screen for more than ten seconds. A three-member exam board reviews every
flag and can annul the result.

Month 1. Before the first exams, the data protection officer completes a data protection impact assessment. The
university also picks a new logo for its exam portal.

Month 2. In the first session, 180 of 2,400 exams are flagged. The board confirms 171 of the flags, spending about two
minutes on each.

Month 4. The vendor proposes retraining its model on the reviewed flags of all its client universities, using each
board's decision as the label. Its contracts allow reviewed recordings to be used to improve the system.

**The facts that matter:** the university is public, and the system is high-risk; students sit alone and type, with
no paper; blind students may use screen readers, and the system flags any voice other than the student's; the board
confirms 171 of 180 flags, at about two minutes each; the contracts allow reuse. The new logo decides nothing.

**Question 5** (I.A.2 · medium · case set · Decide, deployer)

Before the first session, which students are MOST likely to be flagged although they follow every rule?

- **A.** Students who share a flat and sit the exam while their flatmates talk nearby
- **B.** Students who work out their answers on scrap paper beside the keyboard
- **C.** Students who sit the exam late in the evening, with poor light in the room
- **D.** Students who have each question read aloud to them by screen-reading software

**Answer: D.**

- **A:** Sitting alone in a quiet room is a rule, and a campus room is offered to anyone without one. Flatmates talking
  nearby breaks that rule, so these flags would not fall on students who follow every rule.
- **B:** Paper is not allowed, since answers are typed with an on-screen calculator. A student working on scrap paper
  is breaking a rule, so the stem's condition rules this group out.
- **C:** Nothing in the case says light affects the flags, which watch for a second face, another voice and eyes off
  the screen. Choosing this group imports a fact the case never gives.
- **D:** The key. Blind students may use screen-reading software, and its voice is a voice other than the student's,
  which the system flags. Students using a permitted aid are flagged for following the rules: a harm that falls on a
  group with a disability.

*The pattern:* Harms often fall on a group the system was never designed around, and here two marked facts meet to
show it. NIST notes that a system with balanced predictions may still be inaccessible to people with disabilities
(section 3.7) and asks that impacts on individuals and groups be identified (MAP 5.1). Lesson 2.8.

**Question 6** (II.C.6 · medium · case set · Decide, deployer)

In Month 1, the data protection impact assessment is done. Which step does the EU AI Act still require of the
university before the first exams?

- **A.** A fundamental rights impact assessment, as a public body deploying the system
- **B.** No further assessment, since the Act lets the GDPR assessment stand in for it
- **C.** A conformity assessment, since the university is putting the system into service
- **D.** Each student's consent to being monitored, collected before the first exam begins

**Answer: A.**

- **A:** The key. Before first use of an Annex III high-risk system, deployers that are bodies governed by public law
  assess its impact on fundamental rights (EU AI Act Art. 27(1)). A public university using a system that watches for
  prohibited behavior during tests, listed in Annex III point 3(d), is one.
- **B:** Since Regulation (EU) 2026/1744, a deployer may cross-refer to or include the parts of its data protection
  impact assessment that already meet the same duties (Art. 27(4)). The fundamental rights assessment itself is still
  required, and it weighs every fundamental right, not only data protection.
- **C:** Conformity assessment is the provider's duty before the system is placed on the market or put into service.
  The university buys the system and uses it under its own authority, which makes it the deployer.
- **D:** The Act asks deployers of Annex III systems that help decide about people to inform them that the system is
  used (Art. 26(11)). It does not make the use depend on each person's consent.

*The pattern:* Mark the kind of body. Under Art. 27(1), bodies governed by public law, private bodies providing public
services, and deployers of credit-scoring and life or health insurance pricing systems carry out a fundamental rights
impact assessment before first use. Reusing the data protection assessment saves work but never replaces it. As of
November 2026, these high-risk duties apply to Annex III systems from 2 December 2027 (Art. 113(c)(i)); the case is
set after that date. Lesson 6.8.

**Question 7** (IV.C.1 · medium · case set · Deploy, deployer)

After the first session in Month 2, what is the university's BEST response to the board's figures?

- **A.** Keep the review, since confirming 95 percent of flags shows the flags are accurate
- **B.** Give the board time and training to test each flag, and track its overrule rate
- **C.** Ask the vendor to raise its flag threshold, so that far fewer exams reach the board
- **D.** Annul flagged results without review, since the board's review changes so little

**Answer: B.**

- **A:** Agreement is not accuracy. About two minutes per flag is too little to test the evidence, so a 95 percent
  confirmation rate more likely shows a board deferring to the system (automation bias).
- **B:** The key. Deployers assign human oversight to people with the competence, training, authority and support it
  needs (EU AI Act Art. 26(2)). Time to test each flag and a tracked overrule rate turn a rubber stamp into a real
  check.
- **C:** Fewer flags would lighten the load, yet the board would still confirm whatever reaches it in two minutes. The
  weakness lies in the review, so the fix belongs there.
- **D:** Removing the review leaves no person able to catch a wrong flag before a result is annulled, the very
  safeguard a high-risk system's oversight is there to give (Arts. 14, 26(2)).

*The pattern:* A review only counts when the person doing it has the time, the training and the authority to say no.
The EU AI Act asks that the people overseeing a high-risk system stay aware of the pull to over-rely on its output
(Art. 14(4)(b)). Strengthen the review and measure it, without removing it or changing the model. Lesson 13.2.

**Question 8** (III.B.4 · hard · case set · Data, developer)

In Month 4, what is the MAIN risk in the labels the vendor proposes to train on?

- **A.** The universities never agreed that their recordings could train the vendor's model
- **B.** Confirmed cheating is too rare among the flags for a model to learn from
- **C.** Boards confirmed nearly every flag after a brief look, so labels echo the model
- **D.** Boards at different universities may judge the same behavior by different rules

**Answer: C.**

- **A:** The case says the contracts allow reviewed recordings to be used to improve the system, so the right to use
  them is covered. The open question is what the labels mean.
- **B:** Confirmed flags are plentiful: 171 at this university alone in one session, and the vendor would pool many
  universities. Rarity is a real risk in some data sets, yet the case shows the opposite.
- **C:** The key. A label is only as good as the judgment behind it. This board confirmed 171 of 180 flags in about two
  minutes each, so its decisions mostly echo the flags; training on them teaches the model its own errors, a feedback
  loop.
- **D:** A possible risk, yet nothing in the case describes other universities' rules. The MAIN risk is the one the
  case's facts show, and they point at how this board reviewed.

*The pattern:* One fact, two seats. The Month 2 figures that answered question 7 from the deployer's seat answer this
one from the developer's: decisions that echo the flags make labels that echo the model. The EU AI Act asks providers
of high-risk systems to examine training data for possible biases, especially where data outputs influence inputs for
future operations (Art. 10(2)(f)). Lesson 10.5.

**Case two, the marks:** the screen readers and the flagged voice for question 5; the word public for 6; 171 of 180 at
two minutes each for 7, and again for 8.

## Video chapters

- `00:00` Opening: the trap, lit
- `00:34` The five-move method
- `01:32` Case 1: Larkfield stems and story
- `02:28` Case 1 · Q1: Silent vendor update
- `03:26` Case 1 · Q2: Mirelle's add-on
- `04:06` Case 1 · Q3: Johanna's application
- `04:57` Case 1 · Q4: Closing the incident
- `06:10` Case 2: Public university stems and story
- `06:52` Case 2 · Q5: Flagged for following the rules
- `07:46` Case 2 · Q6: Assessment still required
- `08:26` Case 2 · Q7: The board's figures
- `09:08` Case 2 · Q8: The vendor's labels
- `09:56` Both cases: the five moves at work
- `10:23` Summary and takeaway

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), consolidated text of 27 July 2026 (as amended by Regulation (EU) 2026/1744),
  Arts. 5(1)(g), 10(2)(f), 14(4)(b), 26(2), (5) and (11), 27(1) and (4), 43, 50(3), 73(1), (2) and (5), 113(a) and
  (c)(i), and Annex III points 1(a), 1(b) and 3(d),
  http://publications.europa.eu/resource/celex/02024R1689-20260727
- Regulation (EU) 2016/679 (GDPR), Arts. 4(12), 5(1)(d), 16, 22(2)(a) and (3), 33(1),
  http://publications.europa.eu/resource/celex/32016R0679
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), section 3.7 and Tables 1, 2 and 4
  (GOVERN 6.2; MAP 5.1; MANAGE 3.1, 4.3), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
