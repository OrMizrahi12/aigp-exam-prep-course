# Lesson 13.11 · Clinic: two Domain IV case-study sets

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Facts checked 28 November 2026.*

**The idea.** Two case-study sets written for this course, nine exam-style questions in all, closing Domain IV: the
deployer's work, from deciding on a system to switching it off. Case one follows Larkfield Financial, the course's
running case, as its customer assistant gets tools and two incidents follow (questions 1 to 4). Case two follows a
private hospital group in France that licenses an ambient scribe, from its impact assessment to a proposed new use
(questions 5 to 9). Both organizations are invented. The exam sets questions like these: one longer story, then
several questions on it, each turning on a fact in the story. Every option, right or wrong, is explained below. Legal
facts are stated as of November 2026.

## How to work a case set

**Read the story once, before the first question.** Mark the facts a question could turn on: a month, a number, who
acts, who approves, what changed. Notice the details that decide nothing (a letter about another system, a renamed
portal): case studies carry them on purpose. Then give each question the four moves.

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Stage | Which month or event does the question point to, and so where is the system on the life cycle (Decide, Deploy, Monitor, Retire)? | A step that belongs to an earlier or a later stage |
| 2 · Seat | Who acts, on whose system? Here it is always the deployer, using a model or a product someone else built | Duties pinned on the wrong party, such as testing the provider's model instead of your own controls |
| 3 · Qualifier | Which capitalized word decides: BEST supported, NEXT, NOT, BEST, MOST, MAIN, Select 3? | Real concerns ranked too high; true statements that answer a different question |
| 4 · Eliminate | Which fact in the story rules each option out? | Each wrong option, one misconception at a time |

## Where each question sits

| Question | Stage | Competency point | The pattern |
|---|---|---|---|
| 1 · What the upload shows | Monitor | Generative and agentic systems in operation (IV.C.1) | Read an incident for what each control did |
| 2 · The next test | Monitor | Assessing the system in use (IV.C.3) | Test the path the attack used |
| 3 · After the mix-up | Monitor | Incidents and documentation (IV.C.4) | Classify the system, then choose the regime |
| 4 · Before the tools come back | Monitor | Monitoring in deployment (IV.C.2) | Test a fix against the way it failed |
| 5 · The Month 1 assessment | Decide | Deployer impact assessment (IV.B.1) | Reuse a provider's evidence only as far as it reaches |
| 6 · The weekly check | Monitor | Monitoring in deployment (IV.C.2) | Check against an independent source |
| 7 · Telling people | Monitor | External communication (IV.C.6) | Tell people now, and keep searching |
| 8 · The wrong letters | Retire | Deactivating or localizing (IV.C.7) | Restrict along the cause of the failure |
| 9 · A new use | Decide | Secondary uses (IV.C.5) | A new purpose is a new use case |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop, route to people or roll back,
within your role, keeping the evidence), and then the order resumes with assessing. Larkfield did that in Month 13: it
turned the tools off and rolled the change back before anything else. In case two, the wrong letters of Month 4 are
harm still happening, so question 8 contains first; question 9's new use has not started, so it is assessed first.

## Key terms

- **Prompt injection · indirect prompt injection:** an attack in which instructions hidden in input or retrieved
  content make a model act against its instructions; the indirect form is mounted by a third party through data the
  system reads, such as an uploaded file, rather than typed in by the user.
- **Least privilege:** giving a person, system or agent only the access its task needs, and no more.
- **Red teaming · penetration test:** a structured exercise in which a team deliberately tries to make a system fail,
  misbehave or cause harm, to find weaknesses before others do; an authorized simulated attack on a system's security
  to find vulnerabilities an attacker could exploit.
- **Personal data breach:** a breach of security leading to the accidental or unlawful destruction, loss, alteration
  or unauthorized disclosure of, or access to, personal data.
- **Serious incident:** under the EU AI Act, an incident or malfunction of an AI system that leads to death or serious
  harm to health, serious and irreversible disruption of critical infrastructure, a breach of fundamental-rights
  obligations, or serious harm to property or the environment. Its reporting duties belong to high-risk systems.
- **High-risk AI system:** under the EU AI Act, a system that is a safety component of, or is itself, a product covered
  by listed EU product laws requiring third-party conformity assessment, or that is used in one of the areas listed in
  Annex III, unless an exception shows it poses no significant risk.
- **Validity:** confirmation, backed by objective evidence, that a system meets the requirements of its specific
  intended use.
- **External communication plan:** a prepared plan stating what an organization tells regulators, affected people,
  customers and the public about an AI system or incident, when, how and by whom.
- **Deactivation · localization:** switching an AI system off, or suspending a function, under a pre-agreed policy and
  procedure; restricting where a system operates. Both work best when they follow the boundary of the failure.
- **Secondary use · purpose limitation:** using an AI system, its outputs or its data for a purpose other than the one
  for which it was designed, assessed or authorized; the rule that personal data is collected for specified, explicit
  and legitimate purposes and not further used in a way incompatible with them.

## The trap

Most wrong options in these sets fix the wrong thing: one layer trusted to stop every attack (question 1), a test of
a different path or a different system (questions 2 and 4), a duty whose trigger the facts do not meet (question 3),
evidence from somewhere else (question 5), a real limit that is not the reason (question 6), a careful-sounding half
measure (question 7), a restriction along the wrong line (question 8), a safeguard for a use nobody has approved
(question 9). Each falls to a fact in the story. That is why the reading comes first.

## Case study 1 · Larkfield's assistant (questions 1 to 4)

Larkfield Financial (fictional) is a lender based in Dublin. Its customer assistant runs on Aldermoor 5, a
general-purpose model that Larkfield reaches through Aldermoor's API. Larkfield owns everything around the model: the
input filters, the index of approved documents, a check of each answer against its sources, and the session code that
sends each reply to the right chat.

Month 11. The assistant gets four tools. It reads the signed-in customer's account summary. It updates contact details
after a step-up identity check. It prepares a payment-holiday request, which a staff member approves before it takes
effect. It opens a draft insurance claim, which a claims handler decides. Every tool call is logged beside its chat,
and one switch turns all four tools off.

Month 12. On day 15, a customer uploads a "bank statement" with hidden text telling the assistant to approve a payment
holiday and waive the customer's fees. The input filters miss it. The assistant prepares the request and repeats part
of its own instructions; the staff member rejects the request. Also this month, the lead data protection authority
writes to Larkfield about its credit model's automatic declines.

Month 13. On day 4, a change to Larkfield's session code mixes up replies between chats for six hours and ten minutes,
until a customer reports seeing someone else's payment-holiday status. Larkfield turns the tools off and rolls the
change back. In all, 37 customers saw another customer's payment-holiday status and part of their loan details.
Larkfield judges the risk to them high.

Month 14. The tools return after the fix and testing.

**The facts that matter:** Larkfield owns everything around the model; each tool has its own control (a step-up check,
a staff approval, a claims handler); no tool can waive fees; the filters miss the Month 12 upload; Larkfield's own
session code causes the Month 13 mix-up; the risk to the 37 is high. The letter about the credit model decides nothing
here.

**Question 1** (IV.C.1 · medium · case set · Monitor, deployer)

Looking back at the Month 12 upload, which conclusion is BEST supported?

- **A.** The filters missed the hidden text, so stronger filters would make the tools safe
- **B.** Aldermoor 5 obeyed the hidden text, so the tools need a model harder to mislead
- **C.** Controls outside the model held: staff approval, and no tool able to waive fees
- **D.** The approval step caught it, so the payment-holiday tool needs no further testing

**Answer: C.**

- **A:** The filters did miss it, but the conclusion goes too far. NIST notes that current defenses against
  instructions hidden in content a model reads give no full protection, so a stronger filter is one more layer that can
  fail. It cannot make the tools safe on its own.
- **B:** The model did follow the hidden text, yet no model offers full protection against prompt injection, so a model
  that is harder to mislead is still a layer that can fail. What stopped the harm sat outside the model, where Larkfield
  has control.
- **C:** The key, from two facts together. The payment-holiday request needed a staff member's approval before it took
  effect, and the Month 11 tool list has no tool that waives fees, so that half of the instruction had nothing to act
  on. Both controls sit outside the model, which is how systems are designed when injection is assumed possible.
- **D:** The approval did catch this request, but one attack stopped is a single result, not proof the tool is safe.
  The model was still misled and repeated part of its own instructions, so the path from upload to tool needs more
  testing, not less.

*The pattern:* Read an incident for what each control did, not only for what failed. Systems exposed to untrusted
content are designed on the assumption that injection gets through, with permissions and approvals outside the model
(NIST AI 100-2 E2025, section 3.4.4; least privilege). BEST supported: the conclusion every fact backs, with nothing
added. Lesson 13.3.

**Question 2** (IV.C.3 · medium · case set · Monitor, deployer)

After the Month 12 upload, which assessment should Larkfield run NEXT?

- **A.** A red-team test hiding instructions in uploaded files, aimed at every tool
- **B.** A penetration test of the account systems that the tools call into
- **C.** A review of Aldermoor's own red-team results for hidden instructions
- **D.** A new check of how the assistant is classified under the EU AI Act

**Answer: A.**

- **A:** The key. The attack came in through content the model read and reached a tool, so the next assessment attacks
  that same path on purpose: instructions hidden in uploads, aimed at all four tools and their controls. Red teaming
  can run after a system is in use as well as before.
- **B:** A penetration test looks for weaknesses in systems and networks, such as an exposed interface. Nothing broke
  into the account systems here: the model was talked into preparing a request through a document.
- **C:** Aldermoor's results describe its model, not Larkfield's assistant with its filters, tools and approvals, and
  Larkfield already knows the model can be misled. Relying on the provider's tests in place of testing your own system
  is blind reliance.
- **D:** The classification turns on what the system is used for, and the upload changed nothing about that: the tools
  still neither assess creditworthiness nor decide claims.

*The pattern:* After an attack, test the path it used, end to end, in your own system (NIST AI 600-1, A.1.5; AI RMF
MEASURE 2.7). NEXT: the assessment the facts call for now. Lesson 13.4.

**Question 3** (IV.C.4 · medium · negative · case set · Monitor, deployer)

After the Month 13 mix-up, which step is NOT required of Larkfield?

- **A.** Notify the lead data protection authority within 72 hours of becoming aware
- **B.** Tell the 37 customers directly what happened, in clear and plain language
- **C.** Record the facts, the effects and the remedial action in its record of breaches
- **D.** Report a serious incident to the market surveillance authority within 15 days

**Answer: D.**

- **A:** Required. Showing customers' loan details to other customers is an unauthorized disclosure, a personal data
  breach, and it is not unlikely to harm them. As of November 2026, the controller notifies its supervisory authority
  without undue delay and, where feasible, within 72 hours of becoming aware (GDPR Art. 33(1)).
- **B:** Required. Larkfield judged the risk to the 37 high, so it tells them without undue delay, describing the breach
  in clear and plain language (GDPR Art. 34(1)-(2)). It can reach each of them, so no exception replaces the direct
  message.
- **C:** Required. Every personal data breach is documented, notified or not: its facts, its effects and the remedial
  action, so that the authority can check compliance (GDPR Art. 33(5)).
- **D:** The key: this one is not required. The AI Act's serious-incident reports belong to high-risk systems: their
  providers report (Art. 73(1)) and their deployers inform (Art. 26(5)). The assistant's tools neither assess
  creditworthiness nor decide claims, so it falls outside Annex III (point 5(b) covers creditworthiness), and the leak
  goes the GDPR's way.

*The pattern:* One incident can touch several regimes, and the facts decide which apply. Classify the system from what
it does, then choose the regime. A negative stem keeps the three steps that belong and asks for the one whose trigger
the facts do not meet. Lesson 13.5.

**Question 4** (IV.C.2 · medium · case set · Monitor, deployer)

Before the tools return in Month 14, what is the BEST evidence that the fault is fixed?

- **A.** A red-team test that hides instructions in uploaded files and aims at the tools
- **B.** Many sessions at once on the fixed code, each reply traced to its own chat
- **C.** The answer check run on sampled replies, to confirm each matches its sources
- **D.** Aldermoor's written confirmation that its model keeps no data between sessions

**Answer: B.**

- **A:** Red teaming fits the Month 12 attack, which came in through an uploaded file. The Month 13 fault was different:
  Larkfield's own session code sent replies to the wrong chats.
- **B:** The key. The fault sat in Larkfield's session code, so the evidence must exercise that code the way it failed:
  many sessions at the same time, with every reply traced to the chat it reached. Testing a fix against the failure it
  caused belongs to change management before a system goes back into use.
- **C:** The answer check compares an answer with the passages it rests on. A reply sent to the wrong chat was accurate
  for its real owner, so it would pass: the check tests what an answer says, not where it goes.
- **D:** The model was not the cause: the session code that routes replies is Larkfield's own. No assurance from a
  vendor replaces testing your own fix.

*The pattern:* Test a fix against the way it failed before the system goes back into use (AI RMF MANAGE 4.1; GDPR Art.
32(1)(d), regular testing of security measures). Lesson 13.4.

**Case one, the patterns:** read an incident for what each control did; test the path the attack used; classify the
system, then choose the regime; test a fix against the way it failed.

## Case study 2 · A hospital group's scribe (questions 5 to 9)

A private hospital group in France runs five hospitals and licenses an ambient scribe from a software vendor. With the
patient's agreement, the scribe records a consultation, transcribes it and drafts two texts: the doctor's clinical note
and the letter to the patient's family doctor. The doctor reviews both and signs them. The vendor keeps each recording
for 30 days, then deletes it.

Month 1. The group's impact assessment names patients, doctors and family doctors as affected. It takes its accuracy
figures from the vendor's documentation, which tested consultations held in French. At the Marseille hospital, many
consultations switch between French and the patient's home language. Doctors get a one-hour training session.

Month 2. On the first day, the scribe goes live in cardiology at all five hospitals. Each week, quality staff compare
20 signed letters with the signed clinical note of the same consultation; 99 percent agree. The group also renames its
patient portal.

Month 3. Near the end of the month, a family doctor calls about a letter listing a blood thinner the patient had
stopped taking. The recording confirms the patient said so. A search of the recordings still held finds 23 more signed
letters that list a medicine the patient said they had stopped.

Month 4. One letter in eight is wrong where the consultation switched languages; letters from consultations in French
alone are as accurate as the letters doctors wrote before the scribe. Such consultations are most frequent in
Marseille but occur at all five hospitals.

Month 5. The head of cardiology proposes that the scribe also score each doctor's communication with patients, from
the transcripts, for the annual appraisal.

**The facts that matter:** the scribe drafts both texts from one recording; recordings are deleted after 30 days; the
vendor tested French only; many consultations switch languages; the launch is the first day of Month 2 and the search
comes near the end of Month 3; switching consultations occur at all five hospitals. The portal's new name decides
nothing.

**Question 5** (IV.B.1 · medium · case set · Decide, deployer)

Before go-live, which weakness of the Month 1 assessment matters MOST?

- **A.** It names family doctors as affected, though they never attend the consultation
- **B.** It rests on French-only tests, though many consultations switch between languages
- **C.** It plans one hour of training, where a longer course would make doctors careful
- **D.** It does not ask the vendor for the recordings its model was first trained on

**Answer: B.**

- **A:** Family doctors are rightly named. They never meet the scribe, but they act on its letters, prescribing from the
  medicine list. People affected by a system's output belong in the assessment whether or not they use it.
- **B:** The key. A deployer may reuse the provider's documentation, but only for the conditions it covers. The vendor
  tested consultations held in French, while many consultations switch languages, so the assessment has no evidence
  for them and should test the scribe on the group's own consultations before go-live.
- **C:** A longer course might help doctors review letters, but it leaves the bigger gap open: no one has shown that
  the scribe works on the consultations the group actually holds.
- **D:** A deployer rarely gets a vendor's training data and does not need it to assess its own use. What it needs is
  evidence of performance in its own conditions.

*The pattern:* Reuse a provider's evidence only as far as it reaches (AI RMF MEASURE 2.3 and 2.5; NIST AI 600-1,
MG-3.1-003). MOST: the weakness that leaves a known group of patients without evidence. Lesson 12.7.

**Question 6** (IV.C.2 · hard · case set · Monitor, deployer)

What is the MAIN weakness of the weekly check that starts in Month 2?

- **A.** Twenty letters a week is too small a sample to catch errors that are rare
- **B.** The check began after go-live, when it should have run before the first patient
- **C.** It compares two texts that the scribe drafted from one and the same recording
- **D.** Quality staff are not doctors, so they cannot judge the medicines in a letter

**Answer: C.**

- **A:** A larger sample would help with rare errors, but it would only repeat the same comparison. When both texts carry
  the same mistake they agree, however many pairs are checked.
- **B:** Testing before go-live matters, yet a check in use is still needed, and starting later is not what makes this
  one blind. Begun on day one or on day 30, the same comparison would miss the same errors.
- **C:** The key, from two facts together: the note and the letter both come from the scribe's reading of one
  recording (the first paragraph), and the check compares one with the other (Month 2). A word the scribe mishears goes
  into both texts, so they agree, and 99 percent agreement measures consistency, not accuracy. A useful check compares
  a sample with an independent source, such as the recording itself.
- **D:** Checking whether two texts agree needs no medical training, and adding doctors would not change what is being
  compared. The flaw is the reference the check uses, not the reviewers' expertise.

*The pattern:* A monitoring check is only as good as what it compares with (AI RMF MEASURE 2.4 and 2.5; NIST AI 600-1,
MS-2.5-003). MAIN: the weakness that would blind the check at any sample size, start date or staffing. Lesson 13.4.

**Question 7** (IV.C.6 · hard · case set · Monitor, deployer)

After the Month 3 search, what is the group's BEST plan for telling people?

- **A.** Post a notice on the portal asking cardiology patients to check their medicines
- **B.** Wait until every letter since go-live is checked, then tell all of them at once
- **C.** Tell the 24 and their family doctors now, since only those letters are confirmed
- **D.** Tell the 24 and their family doctors now, and check letters no recording covers

**Answer: D.**

- **A:** A general notice suits people who cannot be reached one by one. The group knows each patient and each family
  doctor, and a family doctor may be prescribing from a wrong list today.
- **B:** Waiting leaves 24 family doctors working from wrong medicine lists while the rest is checked. An error is told
  to those who act on it as soon as it is known, and later findings follow in a second round.
- **C:** The tempting one. Telling the 24 at once is right, but the search could not cover every letter: recordings last
  30 days, the scribe went live on the first day of Month 2 and the search came near the end of Month 3, so the first
  weeks' letters had no recording to check. Unchecked is not confirmed correct.
- **D:** The key. The 24 confirmed letters go to their patients and family doctors now, so no one keeps acting on a
  wrong list. Letters older than the oldest recording still held are checked another way, against the patient's file
  or with the patient, and any wrong ones are told in a second round.

*The pattern:* Tell the people who act on an error as soon as it is known, and keep going as more is found (AI RMF
MANAGE 4.3; GDPR Art. 5(1)(d), inaccurate data corrected without delay). Lesson 13.7.

**Question 8** (IV.C.7 · hard · case set · Retire, deployer)

In Month 4, what is the BEST response to the wrong letters?

- **A.** Stop using the scribe in consultations that switch languages, at all five hospitals
- **B.** Switch the scribe off at the Marseille hospital until the vendor's fix is tested
- **C.** Keep the scribe in use, and have doctors check every medicine list before signing
- **D.** Switch the scribe off at all five hospitals until the vendor's fix is tested

**Answer: A.**

- **A:** The key. The errors follow the language of the consultation, not the hospital: letters from French-only
  consultations are as accurate as before, and switching consultations happen at all five sites. So the restriction
  follows the failing condition everywhere, and doctors write those letters themselves until the scribe is tested on
  them.
- **B:** The tempting one. Marseille has the most switching consultations, so turning the scribe off there feels
  targeted, but the same consultations occur at the other four hospitals and would keep producing wrong letters.
- **C:** Doctors already reviewed and signed letters listing stopped medicines in Month 3, so asking for more care relies
  on the control that failed. With one letter in eight wrong in these consultations, the harm is continuing.
- **D:** Letters from French-only consultations are as accurate as before, so switching the scribe off everywhere
  removes a working tool to fix a failure confined to one kind of consultation.

*The pattern:* Find the boundary of the failure (a place, a group, a language or a kind of input), then restrict the
system along it (AI RMF MANAGE 2.4, MEASURE 2.11). Lesson 13.8.

**Question 9** (IV.C.5 · hard · select 3 · case set · Decide, deployer)

Before the scribe scores any doctor for the appraisal, which THREE should the group do? Select 3.

- **A.** Test the appraisal use against the purpose patients were recorded for
- **B.** Ask each doctor to consent, so the scoring rests on every doctor's own choice
- **C.** Check whether scoring doctors' work would be a high-risk use under the EU AI Act
- **D.** Inform and hear the doctors' representatives, since doctors are the people scored
- **E.** Remove patients' names from the transcripts, so only doctors' own data is used

**Answer: A, C and D.**

- **A:** Belongs. The recordings were made, with the patients' agreement, to document their care. Scoring doctors is a
  new purpose, so the group tests whether it is compatible with the original one before any transcript is reused (GDPR
  Arts. 5(1)(b), 6(4)).
- **B:** Does not belong. Employees can give free consent only in exceptional cases, when refusing has no consequence at
  all, and an appraisal score has consequences (EDPB Guidelines 05/2020, paras 21-22). A doctor's consent would also
  say nothing about the patients whose words fill the transcripts.
- **C:** Belongs. The AI Act lists systems that monitor and evaluate the performance and behavior of workers as
  high-risk (Annex III point 4(b)), and turning a system to such a purpose can make the deployer its provider (Art.
  25(1)(c)). As of November 2026, those rules apply from 2 December 2027 (Art. 113).
- **D:** Belongs. The doctors are the people the scores would affect, so they are heard before the decision, through
  their representatives. The AI Act also requires employers to inform workers' representatives before using a
  high-risk system at work (Art. 26(7)).
- **E:** Does not belong. Removing names would not change the purpose: the transcripts would still be health
  conversations reused to judge the doctors, with the patients' own words in them.

*The pattern:* A use beyond the purpose a system and its data were set up for is a new use case, assessed before it
starts. Select 3: each keyed step is needed on its own, with no partial credit. Lesson 13.6.

**Case two, the patterns:** reuse a provider's evidence only as far as it reaches; check against an independent
source; tell people now and keep searching; restrict along the cause; treat a new purpose as a new use.

## Video chapters

- `0:00` Opening
- `0:38` Where we are and the method
- `1:20` Case 1: Larkfield's assistant
- `1:57` Case question 1: What the upload shows
- `2:59` Case question 2: The next test
- `3:35` Case question 3: After the mix-up (NOT)
- `4:34` Case question 4: Before the tools return
- `5:06` Case 1: Patterns so far
- `5:26` Case 2: A hospital group's scribe
- `6:03` Case question 5: Month 1 assessment
- `6:39` Case question 6: The weekly check
- `7:31` Case question 7: Telling people
- `8:24` Case question 8: The wrong letters
- `9:07` Case question 9: A new use (Select 3)
- `9:52` Case 2: Patterns and the order
- `10:24` Summary and Domain IV recap

## Primary sources

- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), Tables 3 and 4 (MEASURE 2.3, 2.4, 2.5,
  2.7, 2.11; MANAGE 2.4, 4.1, 4.3), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 600-1, Generative Artificial Intelligence Profile, MS-2.5-003, MG-3.1-003 and Appendix A.1.5,
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- NIST AI 100-2 E2025, Adversarial Machine Learning, sections 3.4.4 and 3.5,
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf
- NIST CSRC glossary, least privilege, https://csrc.nist.gov/glossary/term/least_privilege
- Regulation (EU) 2016/679 (GDPR), Arts. 4(12), 5(1)(b) and (d), 6(4), 32(1)(d), 33(1) and (5), 34(1)-(2),
  https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(49), 25(1)(c), 26(5) and (7), 73(1) and 113, and Annex III points 4(b)
  and 5(b), consolidated text of 27 July 2026, http://publications.europa.eu/resource/celex/02024R1689-20260727
- EDPB Guidelines 05/2020 on consent under Regulation 2016/679, version 1.1, paras 21-22,
  https://www.edpb.europa.eu/system/files/documents/files/file1/edpb_guidelines_202005_consent_en.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
