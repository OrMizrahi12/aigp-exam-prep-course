# Lesson 4.5 · Controller obligations, part 2: rights, automated decisions, incidents, records

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where part 1 left off.** Lesson 4.4 covered what a controller settles before its data moves: the data
protection impact assessment, the processor's contract and transfers. This lesson follows the data into use.

**The idea.** Some of a controller's duties start when a person asks: for reasons, for a human review, for access, for
a correction. Others start without anyone asking: when personal data is exposed, and in the records the controller must
keep all along. Each one comes with a deadline, and each one reaches the AI systems that use the data.

## When a decision counts as automated (GDPR Art. 22)

| Question | If no | If yes |
|---|---|---|
| Is the decision based **solely** on automated processing, profiling included? | Art. 22 does not apply | Next question |
| Does it have **legal or similarly significant effects** on the person? | Art. 22 does not apply | Next question |
| Is it necessary for a **contract**, authorized by **law** with safeguards, or based on **explicit consent**? | Not allowed | Allowed, with safeguards |

- The GDPR's own examples (recital 71): an online credit application refused automatically; e-recruiting without any
  human intervention.
- **Safeguards** in the contract and consent cases (Art. 22(3)): at least the right to obtain human intervention, to
  express one's point of view and to contest the decision. Recital 71 adds an explanation of the decision reached.
  Such decisions may not rest on special-category data except with explicit consent or a substantial public interest
  in law, with safeguards (Art. 22(4)).
- **A real human review.** Human involvement counts only when it is meaningful: the reviewer has the authority and
  competence to change the decision and considers the relevant data. Routinely confirming the system's output is a
  token gesture, and the decision stays "solely automated" (Article 29 Working Party guidelines WP251rev.01, endorsed by
  the EDPB).
- **A score can be the decision.** When a lender draws strongly on a credit agency's automated probability score to
  grant or refuse a contract, calculating that score is itself an automated decision (Court of Justice, *SCHUFA*,
  C-634/21, 7 December 2023).
- **The explanation owed.** Under the right of access (Art. 15(1)(h)) the person can require the procedure and
  principles actually applied to their data, in a concise and intelligible form. Handing over a complex formula such
  as an algorithm, or every step of the process, does not meet it. Where the controller claims trade secrets or other
  people's data, it gives the information to the supervisory authority or the court, which balances the interests
  (Court of Justice, *Dun & Bradstreet Austria*, C-203/22, 27 February 2025).
- **Elsewhere.** United States: a lender's adverse-action notice must give the specific principal reasons; saying the
  applicant failed to reach a qualifying score on the creditor's scoring system is not enough (Regulation B, 12 CFR
  1002.9(b)(2)). South Korea: under the Personal Information Protection Act a person may ask for an explanation of an
  automated decision and, outside decisions resting on consent, law or a contract, object to a fully automated decision
  that significantly affects their rights (Art. 37-2, in force since 15 March 2024).

## Requests that touch a model

| Request | What the controller owes | Deadline |
|---|---|---|
| **Access** (Art. 15) | Confirmation, a copy, the purposes, categories, recipients, retention, the source, the rights available, and for automated decisions meaningful information about the logic, its significance and consequences | Without undue delay and within one month; extendable by two further months for complex or numerous requests if the person is told, with reasons, within the first month (Art. 12(3)) |
| **Rectification** (Art. 16) | Correct inaccurate data; complete incomplete data | Without undue delay |
| **Erasure** (Art. 17) | Erase when a ground applies (no longer needed, consent withdrawn, successful objection, unlawful processing, legal duty) | Without undue delay |
| **Objection** (Art. 21) | Stop processing based on legitimate interests or a public task unless compelling grounds override (lesson 4.2) | Free of charge; a refusal is explained, with the complaint route, within one month (Art. 12(4)–(5)) |

- **Training data is inside the request.** Training records are personal data, pseudonymized or not (Art. 4(5),
  recital 26), so access, rectification and erasure reach them.
- **The model itself.** The European Data Protection Board treats a trained model as anonymous only when the
  likelihood of extracting personal data from it, directly or through queries, is insignificant; otherwise the model
  still processes personal data (Opinion 28/2024).

## Larkfield Financial (fictional): one applicant, five requests

| Request | When | What happened | The duty it tested |
|---|---|---|---|
| **Reasons** | Month 9, day 10 | Declined automatically by the credit model; the reply said only "income stability" | The procedure and principles actually applied, in plain terms; never the code |
| **Human review** | Month 9, day 10 | The underwriter upheld the decline | A review that could change the outcome and weighs the relevant data |
| **Access** | Month 10 | A copy of her data, purposes, sources, recipients and the logic | One month, or three for complex requests if she is told within the first; training records included |
| **Correction** | Month 10 | A data supplier's category change had classed salaries of 1,900 German applicants as irregular income | Rectification, fixed at the source; the 410 wrongful declines re-decided; Johanna approved |
| **Complaint** | Months 10–16 | A German authority passed it to Ireland's; in Month 12 Ireland's authority wrote about the automatic declines, the reasons and the reviews (28 days to reply); in Month 16 it closed the inquiry with recommendations and no fine | Every answer has to be shown, so it has to be on record |

**Why fix it at the source?** One applicant's correction mends one file. The same broken category had touched every
German salary read in those days, so the fix belongs where the error entered, and every decision it touched is made
again.

## Breaches and records

A **personal data breach** is a breach of security that leads to the accidental or unlawful destruction, loss,
alteration, unauthorized disclosure of, or access to, personal data (Art. 4(12)).

| Question | If no | If yes |
|---|---|---|
| Is the breach likely to put people's rights and freedoms at risk? | Document it internally | Notify the supervisory authority without undue delay and, where feasible, within 72 hours of becoming aware; give reasons if later; details may follow in phases (Art. 33(1), (4)) |
| Is the risk likely to be high? | Authority only | Also tell the people affected, without undue delay, in clear and plain language (Art. 34(1)–(2)) |

- **Every** breach is documented, notified or not: the facts, the effects and the remedial action (Art. 33(5)).
- A processor tells its controller without undue delay; the duties to notify stay with the controller (Art. 33(2)).
  The processor's contract obliges it to help with this (lesson 4.4).
- People need not be told if the data was unintelligible to others (encryption, for example), if later measures removed
  the high risk, or if telling each one would take disproportionate effort, in which case a public communication is
  used (Art. 34(3)).
- Larkfield: **INC-001** (Month 1), customer arrears details pasted into a public chat tool, judged unlikely to put the
  customer at risk, recorded and not notified. **INC-006** (Month 13), a caching change in the customer assistant
  showed 37 customers another customer's loan details; Ireland's authority was notified 61 hours after Larkfield
  became aware, and with the risk judged high, all 37 were told directly.
- **As of November 2026**, the EU's Digital Omnibus proposal would notify authorities only of high-risk breaches,
  within 96 hours; it is still before the European Parliament (awaiting committee decision), so the 72-hour rule
  stands.

**The record of processing activities (Art. 30).** Each controller keeps a written record of its processing: its name
and contacts (and its data protection officer's), the purposes, the categories of people and of data, the recipients,
transfers outside the EU, the time limits for erasure where possible, and a general description of the security
measures; it shows the record to the supervisory authority on request. Organizations with fewer than 250 employees are
exempt only when their processing is occasional, unlikely to be risky and free of special-category or criminal data,
so a system that scores people rarely qualifies. Behind it sits **accountability** (Art. 5(2)): the controller must be
able to show that it complies.

| Larkfield's record for the credit model | Entry |
|---|---|
| Purposes | Decide loan applications; train new versions of the model |
| People and data | Applicants: application form, bank transactions (with their consent), credit bureau data |
| Recipients and transfers | Cloud processor; EU data stays in the EU region |
| Time limits for erasure | Set for each category of data |
| Security measures | A general description of the controls |

## The exam angle and the trap

Questions on this indicator hide the duty behind a reassuring detail: a person signed off, the model is a trade
secret, the leak was small. The wrong options rest on three beliefs:

| Wrong belief | Why it fails |
|---|---|
| Any human in the loop takes a decision outside Article 22 | Only involvement that could change the outcome counts; a rubber stamp is a token gesture |
| Explaining a decision means handing over the algorithm | The person is owed the procedure and principles applied, in plain terms; a formula alone does not meet the duty |
| A breach needs notice only once harm is proven | The test is a likely risk (authority) and a likely high risk (people), and the clock starts at awareness |

## Key terms

- **Automated decision-making:** making a decision about a person by technological means without meaningful human
  involvement; several privacy laws restrict such decisions when they have legal or similarly significant effects.
- **Data subject rights:** the rights privacy laws give people over their personal data, such as access, correction,
  deletion, objection and portability.
- **Personal data breach:** a breach of security leading to the accidental or unlawful destruction, loss, alteration,
  unauthorized disclosure of, or access to, personal data.
- **Record of processing activities:** the written record a controller (and, for its own part, a processor) keeps of
  its processing, listing purposes, categories of people and data, recipients, transfers, time limits for erasure and
  security measures, and shows to the supervisory authority on request.

## Exam-style questions (written for this course)

### Question 1 (the opening question)

An EU staffing agency's screening model scores job applicants from 0 to 100, and everyone scoring under 40 receives an
automatic rejection email. Each evening a recruiter confirms the day's rejections with one click, without opening any
files. A rejected applicant asks for a person to review her application and for an explanation of how the decision was
reached. The agency replies that a recruiter confirmed every rejection, so no review is owed. Which response by the
agency is BEST?

- A. Decline the review, since a recruiter confirmed each rejection before it was sent
- B. Treat it as solely automated and give her a real human review and an explanation
- C. Delete her data from the training set and confirm the deletion to her in writing
- D. Send her the model's source code and weights, since access covers the algorithm

**Answer: B.**
- A: Sign-off counts as human involvement only when the person has the authority and competence to change the outcome
  and considers the relevant data. One click on a batch of rejections, with no file opened, is a token gesture, so
  each rejection is still based solely on automated processing.
- B: Correct. An automatic rejection of a job application has a significant effect, and the click adds nothing that
  could change the result, so Article 22 applies. Where an exception allows the decision, the agency must offer at
  least human intervention, a chance to give her view and to contest it, and she can ask for meaningful information
  about the logic involved.
- C: Erasure is a separate right with its own grounds, and she did not ask for it. Deleting her data gives her neither
  the review nor the explanation she requested, and it can remove the very record a reviewer would need.
- D: She is owed the procedure and principles actually applied to her data, in a concise and intelligible form. The
  Court of Justice has said that handing over a complex formula such as an algorithm does not meet that duty, and
  source code and weights would not explain her result.

### Question 2 (pause and answer)

On a Friday evening, an online pharmacy in the EU learns from its chat-support vendor that a misconfigured log made
customers' chat transcripts, including questions about their prescriptions, visible to another of the vendor's
business clients for two days. The vendor says it has fixed the setting and will send a full investigation report in
ten days. Which action by the pharmacy is BEST?

- A. Wait for the vendor's investigation report before deciding whether to notify anyone
- B. Record it internally only, as the data reached a business rather than the public
- C. Notify the authority within 72 hours and tell the affected customers without delay
- D. Ask the vendor to notify the authority, as its misconfigured log caused the leak

**Answer: C.**
- A: The 72 hours run from the moment the controller becomes aware, and the pharmacy became aware when its vendor told
  it. Information it does not have yet can follow in phases; waiting ten days for a full report would miss the
  deadline.
- B: Disclosure to anyone not authorized, a business included, is a personal data breach. Every breach is documented,
  but recording it alone is enough only when the breach is unlikely to put people at risk, and exposed prescription
  questions are health data.
- C: Correct. Customers' prescription questions reached an unauthorized party, which makes a risk to them likely and,
  because the data concerns health, the risk high. The pharmacy notifies the supervisory authority within 72 hours of
  becoming aware and tells the affected customers without undue delay.
- D: Processors must tell their controller about a breach without undue delay, which the vendor did. The duties to
  notify the supervisory authority and to tell the people affected stay with the pharmacy as controller, whoever
  caused the breach.

### Question 3 (extra practice)

In Month 11, a Larkfield Financial customer in the Netherlands who repaid a loan two years ago makes an access request
and asks whether her data trains the credit model. Data science confirms that her old loan record is in the training
set for version 4, with her name and account number replaced by codes whose key another team keeps. The draft reply
leaves the training set out. Which change to the reply is BEST?

- A. Include her training record and its purpose, since coded data is still personal data
- B. Keep the training set out of the reply, since coded records are no longer personal data
- C. Delete her record from the training set first, so the reply need not mention it
- D. Send her the trained model file, since her record helped shape the model

**Answer: A.**
- A: Correct. Her coded record is personal data that Larkfield processes, so the reply confirms it, gives her a copy
  and states the purpose of training, alongside the other information the access right lists.
- B: Replacing names and account numbers with codes is pseudonymization: the records can still be linked to her with
  the key another team keeps. Pseudonymized data remains personal data, so the training record is inside the access
  request.
- C: Changing or deleting data to avoid answering a request defeats the right of access, and she asked for access, not
  erasure. The reply must reflect the data held when she asked.
- D: The access right covers her personal data and information about its processing. The credit model's file is a set
  of learned parameters, and handing it over would not tell her which data of hers is used or why.

## Primary sources (links only)

- GDPR, Regulation (EU) 2016/679: Arts. 4(5), 4(12), 5(2), 12, 15–18, 20–22, 30, 33, 34; recitals 26, 71:
  http://data.europa.eu/eli/reg/2016/679/oj
- Court of Justice, C-634/21 *SCHUFA Holding (Scoring)*, 7 December 2023:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62021CJ0634
- Court of Justice, C-203/22 *Dun & Bradstreet Austria*, 27 February 2025:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62022CJ0203
- Article 29 Working Party, Guidelines on automated individual decision-making and profiling, WP251rev.01 (endorsed by
  the EDPB): https://ec.europa.eu/newsroom/article29/items/612053
- EDPB, Opinion 28/2024 on certain data protection aspects related to the processing of personal data in the context of
  AI models (17 December 2024):
  https://www.edpb.europa.eu/our-work-tools/our-documents/opinion-board-art-64/opinion-282024-certain-data-protection-aspects_en
- Digital Omnibus proposal, procedure 2025/0360(COD), Legislative Observatory:
  https://oeil.secure.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD)
- Regulation B, 12 CFR 1002.9 (notifications and statement of specific reasons): https://www.ecfr.gov/current/title-12/part-1002/section-1002.9
- Republic of Korea, Personal Information Protection Act, Art. 37-2 (official English translation):
  https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=75275

*Indicator numbers are this course's. Larkfield Financial and its people are fictional.*
