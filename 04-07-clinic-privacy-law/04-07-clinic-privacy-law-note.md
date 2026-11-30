# Lesson 4.7 · Clinic: privacy law questions

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Eight exam-style questions written for this course, on Section 4: privacy and data protection law
applied to AI (Domain II, competency II.A). Two questions test each of the section's four indicators: transparency,
choice, lawful basis and purpose; data minimization and privacy by design; the controller's obligations; and
sensitive data. Two are set at Larkfield Financial, the course's fictional company; six at other organizations.
Each question is worked with the same four moves, and every option, right or wrong, is explained below. The law in
every question is the GDPR's text as of November 2026, read in the Official Journal version on 27 November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Idea and stage | Which idea is being tested? Where is the system on the life cycle, if the story places it? | Options that answer a different idea, or the right step at the wrong stage |
| 2 · Seat | Who is acting, and which privacy role does it hold: controller or processor? | Duties placed on the wrong party; a role read from a contract's label instead of from who sets the purpose |
| 3 · Qualifier | Which capitalized word decides between good options: BEST, MOST, EXCEPT, Select 3? | Good steps that answer a different question; the right idea at the wrong strength |
| 4 · Eliminate | Which misconception is each wrong option built on? | Each wrong option, one reason at a time |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role,
and with the law settled before convenience. It has one exception: **when harm is happening now, contain it first**
(for a data leak in progress: stop the exposure within your role), and then the order resumes with assessing.

## The patterns this clinic practises

| Pattern | Questions |
|---|---|
| Found data owes a notice: data scraped or bought still carries the duty to inform; when people cannot be reached, the information is published instead | 1 |
| Consent covers its purpose: withdrawal stops what consent covered, from that moment; data held for another purpose on its own basis stays for it; what was done before stays lawful; a controller does not swap bases | 2 |
| Fit data to the purpose: measure every plan on each line at once (how much, how identifying, how long), and check that what is left still serves the purpose; a plan that strips a link the purpose needs fails as surely as one that keeps too much | 3 |
| Match technique to risk: keeping data home, protecting it on its way, replacing people with generated ones and limiting what a model reveals are different answers; meet every condition the stem sets | 4 |
| Two tests at once: a rule on automated decisions needs a decision made by the machine alone and a legal or similarly significant effect; test every option on both | 5 |
| In a select-N item there is no partial credit, so decide each option on its own | 5 |
| Own purpose, own role: whoever sets the purpose is the controller for that processing, whatever the contract says | 6 |
| Sensitive and special are different questions: the special categories are a closed list, read by what the data reveals; a person's sex and age are protected against discrimination but are not on it | 7 |
| Turn a negative stem around: find the options that belong, and the one left over is the answer | 7 |
| Free means no cost: explicit consent at work holds only when saying no costs the worker nothing, unpaid time included | 8 |

## Key terms

- **Qualifier:** the word in a question stem that decides which defensible option is the answer, such as FIRST,
  BEST, MOST, PRIMARY or LEAST.
- **Negative stem:** a question whose stem asks for the option that does not fit, using a word such as NOT, EXCEPT or
  LEAST.
- **Select-N item:** a multiple-choice question that states how many options to choose (for example, "Select 3") and
  gives credit only when exactly the correct set is chosen.
- **Controller:** the organization that decides why and how personal data is processed, and that carries the main
  legal responsibility for that processing. **Processor:** an organization that processes personal data on behalf of
  a controller and on its instructions.
- **Data minimization:** the rule that personal data must be adequate, relevant and limited to what is necessary for
  the purpose.
- **Storage limitation:** the rule that personal data is kept in a form that identifies people for no longer than the
  purpose needs.
- **Federated learning:** training a model across many devices or sites that keep their data locally, sharing only
  model updates rather than the data itself.
- **Differential privacy:** a mathematical technique that adds calibrated noise to data or results so that the
  presence or absence of any one person cannot be reliably inferred.
- **Automated decision-making:** making a decision about a person by technological means without meaningful human
  involvement; several privacy laws restrict such decisions when they have legal or similarly significant effects.
- **Explicit consent:** consent given by an express statement for one or more specified purposes; under the GDPR it
  is one of the exceptions that allow special-category data to be processed and, like all consent, it must be freely
  given, specific, informed and unambiguous.
- **Special categories of personal data:** personal data that privacy laws protect more strictly because its use can
  cause serious harm, such as data on health, ethnic origin, religion, sex life, union membership, and genetic or
  biometric data used to identify a person.

## The trap

Section 4's wrong options rest on a handful of beliefs: that data found in public is free to use; that a safeguard
(codes, encryption, a signed form, a template) answers a question it does not touch; that a contract's label decides a
party's role; that a withdrawal of consent reaches either too far or not far enough; that a review after the decision
puts a human in it; and that data which feels sensitive must be special. Each wrong option below names the belief it
rests on.

## The eight questions

**Question 1** (transparency · medium · scenario · Data stage, developer)

A start-up in Berlin trains a model that drafts job ads on 2 million posts collected from public online forums where
people discuss their work. The authors appear only under usernames, and the start-up has no way to contact any of
them. It relies on legitimate interests as its lawful basis. Which step BEST meets its transparency duty toward the
authors?

- **A.** Give no notice at all, since the authors published their posts openly online
- **B.** Ask each author for consent through the forums before training starts
- **C.** Make the required information public, since reaching each author is impossible
- **D.** Tell an author about the training only if that author asks about their posts

**Answer: C.**

- **A:** Posts published openly are still personal data, and Article 14 covers data not obtained from the person,
  wherever it was found. Publishing online does not waive the right to be told how the data is used.
- **B:** Consent answers the lawful-basis question, which the start-up has already settled with legitimate interests.
  Reaching two million authors it cannot contact is exactly the effort the exception in Article 14(5)(b) recognizes.
- **C:** Correct. As of November 2026, Article 14 requires the information within a reasonable period, at the latest
  one month, unless giving it proves impossible or disproportionate; then the controller takes appropriate measures,
  including making the information publicly available.
- **D:** Answering a person who asks is the right of access. Transparency is owed without being asked, so waiting for
  questions would leave almost every author uninformed.

*The pattern:* data a controller finds, rather than collects from the person, still owes the person information. The
fact that the authors cannot be reached switches on the exception for impossible or disproportionate effort, which
changes how the information reaches people (published openly, with other protective measures) but does not remove the
duty. Lesson 4.2.

**Question 2** (lawful basis and purpose · hard · scenario · Monitor stage, developer)

A language-learning app in France keeps each learner's voice recordings to show their progress in the app, a feature
of the service its terms describe. With separate consent, it also uses the recordings to train its pronunciation
model. One learner withdraws that consent but keeps using the app; her recordings were in last month's training run.
Which response is MOST appropriate?

- **A.** Stop training on her recordings, keep them for her progress, keep the trained model
- **B.** Train on her recordings under legitimate interests, since the app holds them anyway
- **C.** Stop training on her recordings, delete them all, and retrain last month's model
- **D.** Keep her recordings in the training data until she also asks for their erasure

**Answer: A.**

- **A:** Correct. Withdrawal stops the processing that rested on consent, the training, from now on. The recordings
  also serve her progress feature under the contract, so they stay for that (European Data Protection Board,
  Guidelines 05/2020, para. 118), and Article 7(3) keeps last month's training lawful.
- **B:** A controller that chose consent for the training cannot swap to another basis when consent is withdrawn
  (Guidelines 05/2020, paras. 120-123). Holding the recordings for a different purpose does not move the training onto
  a new basis.
- **C:** Withdrawal reaches only what consent covered. The progress feature rests on the contract, so its recordings
  need not be erased, and processing done before the withdrawal stays lawful, so there is nothing to retrain.
- **D:** Withdrawal is enough on its own: from that moment the training has no basis, and the controller must stop it.
  Waiting for an erasure request would keep using her data without any basis.

*The pattern:* consent is tied to a purpose, and withdrawal stops that purpose only. The cue is the two purposes in the
stem, each with its own basis. MOST appropriate asks for the response that stops exactly what consent covered: no less
(training on under a new basis, or waiting for an erasure request) and no more (erasing everything and retraining a
lawfully trained model). Lesson 4.2.

**Question 3** (data minimization · hard · scenario · Larkfield · Monitor stage, deployer)

In Month 10, Larkfield wants customer-assistant chat logs to test the assistant's next version, and its Data
Protection Officer has found that purpose compatible. The six-month test needs about 5,000 chats about loan repayments
and must check that each customer gets consistent answers across their repeat chats; it never needs to know who the
customers are. Logs are normally redacted automatically and deleted after 90 days. Which retention plan BEST meets
data minimization?

- **A.** Keep 5,000 repayment chats, every identifier removed, until the six-month test ends
- **B.** Keep 5,000 repayment chats, customers coded, key held apart, until the test ends
- **C.** Keep 5,000 repayment chats, every identifier removed, for testing later versions too
- **D.** Keep every repayment chat, customers coded, key held apart, until the test ends

**Answer: B.**

- **A:** The amount and the period fit, but with every identifier removed nobody can tell which chats come from the
  same customer, so the test cannot check consistency across repeat chats. Minimization asks for data that is
  adequate for the purpose as well as limited to it (Article 5(1)(c)).
- **B:** Correct. Coding each customer, with the key held apart from the testers, keeps the one link the test needs,
  which chats share a customer, without showing who anyone is. Article 25(1) names pseudonymization as a measure that
  puts minimization into effect, and the plan keeps only the chats needed, for the test's six months.
- **C:** Removing every identifier breaks the consistency check, and the period fails as well: loan chats that still
  describe the customers stay personal data, so storage limitation ties the period to the purpose, and this purpose
  ends with the six-month test, whatever later versions may need.
- **D:** The coding and the period fit, but the amount does not: the test needs about 5,000 repayment chats, so
  keeping every one holds far more personal data than the purpose needs.

*The pattern:* data minimization has two edges: personal data must be adequate and relevant for the purpose, and
limited to what is necessary (Article 5(1)(c)). Stripping every identifier is right only when the purpose needs no
link between records. Here the consistency check needs to know which chats belong together, never who wrote them,
and pseudonymization gives exactly that, which is why Article 25(1) names it as a measure that implements
minimization. Coded data stays personal data, so the GDPR keeps applying to it. Lesson 4.3.

**Question 4** (privacy by design · hard · scenario · Design stage, developer)

Five hospitals in three EU countries will train one shared model that warns of sepsis, then publish it for other
hospitals to use. Patient records may not leave any hospital's servers, the model must learn from real records, and
the ethics board requires that the published model not reveal whether any patient's record was used in training.
Which approach BEST meets all three conditions?

- **A.** Code the records, pool them on one server, and add calibrated noise in training
- **B.** Train at each hospital and add calibrated noise to the updates before combining them
- **C.** Train at each hospital, and encrypt the model updates on their way to be combined
- **D.** Generate synthetic records at each hospital, then pool the copies to train the model

**Answer: B.**

- **A:** Noise added during training answers the third condition, but pooling moves coded records, which are still
  personal data, off each hospital's servers, so the first condition fails.
- **B:** Correct. Training at each hospital keeps the records on its servers and learns from real patients.
  Calibrated noise on the updates, differential privacy, limits what the finished model can reveal about whether any
  one patient was in the training data.
- **C:** Federated learning meets the first two conditions, and encryption protects the updates against anyone who
  intercepts them. But the combined model can still memorize, so whether a patient was in the training data could be
  inferred from it; encryption does nothing about that.
- **D:** Synthetic records keep the real ones at home, but the model would learn from generated patients rather than
  real ones, so the second condition fails.

*The pattern:* each privacy technique answers a different risk: federated learning keeps data where it is, encryption
protects data on its way, synthetic data replaces real people, and differential privacy limits what an output, such as
a published model, reveals about any one person. The European Data Protection Supervisor warns that federated
learning alone does not stop model updates or the resulting model from revealing whether someone was in the training
data, and advises combining it with other privacy-enhancing technologies. Read every condition and match each to the
technique that answers it. Lesson 4.3.

**Question 5** (automated decisions · hard · scenario, select 3)

An online lender in Austria reviews five of its processes to find which ones fall under Article 22 of the GDPR, the
rule on decisions based solely on automated processing. Which THREE processes fall under that rule? Select 3.

- **A.** A fixed rule, with no model, rejects applications stating income under 900 euros
- **B.** The model advises, and an underwriter who can overrule it reads the file and decides
- **C.** The model cuts a customer's credit limit automatically when it predicts arrears
- **D.** The model declines applications alone; applicants may then ask a person to review
- **E.** The model sorts incoming customer emails so that the most urgent are answered first

**Answer: A, C and D.**

- **A:** Correct. Article 22 covers decisions based solely on automated processing whether a model or a fixed rule
  makes them, and the GDPR's own example of a significant effect is the automatic refusal of an online credit
  application (recital 71).
- **B:** A person with the authority to change the outcome weighs the file and decides, so the decision is not based
  solely on automated processing, even though a model recommended it.
- **C:** Correct. No person takes part, and cutting a customer's credit limit changes their contract and their
  financial circumstances, a legal or similarly significant effect.
- **D:** Correct. The machine alone makes the decline. A person who looks again on request is the safeguard Article
  22(3) requires for such decisions, not human involvement in making them.
- **E:** The order in which emails are answered has no legal or similarly significant effect on anyone, so the
  processing is automated but outside the rule.

*The pattern:* Article 22 needs two things at once: a decision based solely on automated processing, and a legal or
similarly significant effect. "Solely" turns on whether a person with the authority and competence to change the
outcome weighs the case before the decision; a token sign-off does not count, and a review offered afterwards is the
safeguard, not involvement in the decision. Neither a model nor profiling is needed. With no partial credit, decide
each option on its own. Lesson 4.5.

**Question 6** (controller and processor · medium · scenario · Decide stage, deployer)

A Belgian bank uses a vendor's AI tool to summarize customer complaints for its staff, under a processor contract. The
vendor, based in the Netherlands, sends new terms: it may use the complaint texts to train the general model it sells
to all of its clients. The bank's procurement team is inclined to accept. If the bank accepts, which statement is MOST
accurate?

- **A.** The vendor stays a processor, because the bank's contract would allow the training
- **B.** The vendor becomes the sole controller of the complaints, in place of the bank
- **C.** The vendor becomes a controller for that training, as it sets that purpose itself
- **D.** The training falls outside the GDPR once names in the texts are replaced by codes

**Answer: C.**

- **A:** A processor acts only on the controller's behalf and may not process for its own purposes. Permission in a
  contract does not turn the vendor's own purpose into the bank's instruction.
- **B:** The summaries are still made for the bank and on its instructions, so the bank stays controller of that
  processing; only the training for the vendor's own purpose gives the vendor a controller's role.
- **C:** Correct. An entity that processes personal data for its own purpose is a controller for that processing
  (European Data Protection Board, Guidelines 07/2020; GDPR Article 28(10)). The vendor then needs its own lawful
  basis, and the bank must check that it may let its customers' data go to that use.
- **D:** Pseudonymized texts are still personal data while anyone can link them back, so the GDPR keeps applying to
  the training.

*The pattern:* roles follow purposes. The cue is the general model sold to all clients: a purpose the bank does not
have. For the bank, the next question is a governance one: whether it may let its customers' data serve that purpose
at all. Lesson 4.4.

**Question 7** (special categories · medium · scenario, negative stem · Larkfield)

Larkfield Financial's Data Protection Officer reviews the personal data that three of its systems handle for EU
customers, to find which data needs an Article 9 exception on top of a lawful basis. Each item below is
special-category data under the GDPR EXCEPT:

- **A.** Faceprints the identity check makes to confirm applicants are who they claim to be
- **B.** Applicants' sex, taken from the application to test the credit model for bias
- **C.** Health details a customer volunteers in a chat with the customer assistant
- **D.** Regular payments to a trade union, visible in an applicant's bank transactions

**Answer: B.**

- **A:** Faceprints are biometric data, which allow or confirm a person's unique identification, so a one-to-one check
  processes special-category data under the GDPR, even though the AI Act's high-risk list leaves verification out.
- **B:** Correct. Sex is protected by non-discrimination law, which is why Larkfield tests the credit model for bias
  by it, but it is not one of the GDPR's special categories: the list names sex life and sexual orientation, not a
  person's sex. A lawful basis covers it without an Article 9 exception.
- **C:** Data concerning health is a special category whoever volunteers it, which is one reason the assistant's chat
  logs are redacted.
- **D:** Data that allows trade union membership to be revealed is special-category data: the Court of Justice treats
  processing that can reveal a category as processing of that category (Meta v Bundeskartellamt).

*The pattern:* the GDPR's special categories are a closed list, and two traps sit around it. Some data belongs
without looking like it: biometric data that confirms an identity as well as data that searches for one, and data
that reveals a category, such as payments that reveal a union card. Other data feels sensitive without belonging: a
person's sex and age are protected against discrimination, yet the list names sex life and sexual orientation, not
sex itself. With a negative stem, find the three that belong first. Lesson 4.6.

**Question 8** (special categories at work · hard · scenario · Decide stage, deployer)

A warehouse operator in the EU plans fingerprint scanners for its 900 staff to clock in and out, relying on each
worker's explicit consent. Workers who decline will clock in at a supervisor's desk that opens 15 minutes before each
shift, and that wait is unpaid. No law or collective agreement in its country provides for biometric time recording.
What is the BEST step before the scanners go into use?

- **A.** Let staff who decline clock in another way that costs them no unpaid time
- **B.** Collect each worker's consent in writing, with a clear way to withdraw it later
- **C.** Rely on the GDPR's employment exception instead, as clocking in is part of the job
- **D.** Keep each fingerprint only as a template on the scanner, never as an image

**Answer: A.**

- **A:** Correct. Explicit consent can lift the Article 9 ban only if it is also freely given, and the European Data
  Protection Board says that at work this holds only when refusing has no adverse consequence at all. An unpaid early
  wait is such a consequence; an alternative that costs nothing removes it.
- **B:** Writing and an easy withdrawal are real requirements, but they make consent explicit and informed, not free:
  while declining costs 15 unpaid minutes a shift, the consent fails the freely given test however it is recorded.
- **C:** The employment exception in Article 9(2)(b) applies only where Union or national law, or a collective
  agreement, authorizes the processing with safeguards. The stem says none does, so it cannot replace consent here.
- **D:** Keeping templates on the device is good privacy by design, but a template is still biometric data used to
  identify each worker, so the processing still needs a valid exception, and the consent still fails.

*The pattern:* biometric data used to identify people needs two keys: a lawful basis and an Article 9 exception.
Explicit consent is the exception here, because no law or collective agreement supplies another, and between employer
and worker it is valid only when saying no costs nothing at all. The cue is the unpaid wait: a quieter cost than
losing shifts, but a cost. A data protection impact assessment is also likely to be due before such scanners go into
use. Lesson 4.6.

## Section 4 on the course map

Domain II now holds privacy law: the four families of law, lawful basis and purpose (with transparency and choice),
data minimization and privacy by design, the controller's duties (impact assessments, processors, transfers, rights,
automated decisions, breaches and records), and sensitive data.

## Primary sources

- Regulation (EU) 2016/679 (GDPR), Arts. 4(5), 4(7), 4(8), 4(11), 4(14), 5(1)(c), 5(1)(e), 6(1)(a)-(b), 7(3), 7(4), 9,
  14, 17(1)(b), 22, 25, 28 and recitals 26, 39, 51 and 71, http://data.europa.eu/eli/reg/2016/679/oj
- European Data Protection Board, Guidelines 05/2020 on consent under Regulation 2016/679 (version 1.1),
  https://www.edpb.europa.eu/system/files/documents/files/file1/edpb_guidelines_202005_consent_en.pdf
- European Data Protection Board, Guidelines 07/2020 on the concepts of controller and processor in the GDPR
  (version 2.1),
  https://www.edpb.europa.eu/system/files/2023-10/EDPB_guidelines_202007_controllerprocessor_final_en.pdf
- Article 29 Working Party, Guidelines on Automated individual decision-making and Profiling, WP251 rev.01 (endorsed
  by the European Data Protection Board), https://ec.europa.eu/newsroom/article29/redirection/document/49826
- European Data Protection Supervisor, TechDispatch #1/2025, Federated Learning (10 June 2025),
  https://www.edps.europa.eu/system/files/2025-06/techdispatch_federated-learning_en.pdf
- NIST Special Publication 800-226 on evaluating differential privacy (March 2025),
  https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-226.pdf
- Court of Justice of the EU, C-252/21 Meta Platforms v Bundeskartellamt (4 July 2023),
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62021CJ0252

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
