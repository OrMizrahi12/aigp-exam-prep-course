# Lesson 12.10 · Clinic: deployment decision scenarios

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**The idea.** Eight exam-style questions written for this course, on Section 12: deciding on an AI system and
assessing it from the deployer's seat, before anyone relies on it (Domain IV, competencies IV.A and IV.B). The
questions walk the section: what one error costs in the use case, what a model type changes about testing, where the
model runs, how it is built (as is, fine-tuned or with retrieval), agents that act, the deployer's own impact
assessment, the vendor contract, and deploying a model you built yourself. All eight are set at organizations
invented for this note. Each is worked with the same four moves, and every option, right or wrong, is explained below.
Legal facts are stated as of November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Stage | What is the story's newest event, and so where is the system on the life cycle? Here it is always Decide: the system is being chosen and assessed | A step that belongs to a later stage, such as monitoring a system nobody has approved |
| 2 · Seat | Who acts, on whose system? Here it is the deployer, which in question 8 becomes the provider as well | Duties pinned on the wrong party, such as a deployer handing its own assessment to a vendor |
| 3 · Qualifier | Which capitalized word decides: MOST, BEST, MOST accurate, NOT, Select 3? | Good steps that answer a different question; real duties in the wrong seat |
| 4 · Eliminate | Does the option trust a vendor's number, or patch a symptom while the cause stays? | Each wrong option, one borrowed figure or one late patch at a time |

## Where each question sits

| Question | Topic | Competency point | The pattern |
|---|---|---|---|
| 1 · Ferry operator, a no-show model | The use case's context | IV.A.1 | The bar comes from what one error costs a person, route by route |
| 2 · Tax department, a generative drafter | Model types | IV.A.2 | Judge a generative model by what it writes: check drafts against their sources |
| 3 · City council, the vendor's cloud | Where the model runs | IV.A.3 | Accountability stays with the deployer wherever the model runs |
| 4 · Shipbuilder, the whole HR drive | As is, fine-tuned or with retrieval | IV.A.3 | With retrieval, govern the index |
| 5 · Wholesaler, an agent that pays | Agentic architectures | IV.A.3 | A person before an action you can't undo |
| 6 · Bank, the provider's papers | The deployer's impact assessment | IV.B.1 | Reuse product facts; check results measured on other people |
| 7 · Freight forwarder, the update clause | Vendor and licensing agreements | IV.B.2 | Keep the contract's evidence current: notice and a retest for each material update |
| 8 · Health insurer, its own model | Deploying your own model | IV.B.3 | Ask which seat is new: building for your own use makes you the provider too |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop, route to people or roll back,
within your role, keeping the evidence), and then the order resumes with assessing. In this clinic every system was
still being decided, so the order held in all eight: each key assesses or sets the evidence before anyone relies on
the system.

## Key terms

- **Performance requirement:** the level an AI system must reach for a given use, stated before the deployment
  decision, measured on the deployer's own cases and data in conditions like its own setting, together with what an
  error costs the people affected.
- **Hallucination (fabricated output):** output from a generative model presented as fact but false or unsupported by
  its sources. NIST's Generative AI Profile calls the same risk *confabulation*.
- **Controller · processor:** the organization that decides why and how personal data is processed and carries the
  main legal responsibility for it; an organization that processes personal data on a controller's behalf and on its
  instructions.
- **Data protection impact assessment (DPIA):** the assessment the GDPR requires of a controller before processing that
  is likely to result in a high risk to people's rights and freedoms.
- **Retrieval-augmented generation (RAG):** a generative model is given relevant passages retrieved from a chosen
  knowledge source at each request and grounds its answer on them. What the index holds is the organization's to own,
  date and correct.
- **Indirect prompt injection:** prompt injection mounted by a third party through data the system reads, such as an
  emailed file, a web page or a retrieved document, rather than typed in by the user.
- **Fundamental rights impact assessment (FRIA):** the assessment certain deployers of high-risk systems must make
  before first use, of the system's effects on the fundamental rights of the people it may affect. Under the EU AI
  Act it covers, among others, deployers of credit scoring and of life and health insurance pricing systems.
- **Notice of material updates (contract term):** the vendor tells the deployer before a change likely to affect the
  model's outputs or performance, with time to retest it before it is used.
- **Putting into service:** supplying an AI system for first use directly to the deployer, or using it for one's own
  purposes, in the EU, for its intended purpose. So an organization that builds a system and uses it only in house is
  its provider as well as its deployer.

## The trap

Most wrong options in this clinic either trust a number that someone else measured (a 94 percent average, a vendor's
99 percent, benchmark scores on other people's questions, error rates pooled across other lenders) or patch a symptom
while the cause stays (a filter on the answers while the index still holds personnel files, a log read after the
money has gone, a warranty that pays after bad declarations go out). Ask whose facts the figure describes, and whether
the option acts before harm or after it, and the option falls.

## The questions

**Question 1** (IV.A.1 · hard · scenario · Decide, deployer)

A ferry operator in Croatia is deciding whether to deploy a vendor's model that predicts which booked passengers will
not turn up, so that it can sell more tickets than a sailing has seats. Run on the operator's own bookings from the
past two seasons, the model was right about 94 percent of passengers. Several of the operator's routes serve small
islands with one sailing a day. What does the decision need MOST before the operator signs?

- **A.** Retest the model on the latest season alone, to confirm the 94 percent still holds
- **B.** Set a limit, route by route, on how often a booked passenger is left ashore
- **C.** Plan how port staff will rebook and look after the passengers left ashore
- **D.** Weigh the forecast extra sales against the refunds paid to passengers left ashore

**Answer: B.**

- **A:** A fair check on freshness, but it keeps the wrong measure. One accuracy figure treats every error alike, while
  the error that leaves someone ashore on a route with one sailing a day costs that person a day. Confirming 94
  percent again still leaves the decision without a bar for that error.
- **B:** The key. A performance requirement starts from what one error costs a person here. On a route with one
  sailing a day, a passenger left ashore waits until tomorrow, so the operator sets how often that may happen on each
  route and tests the model against it before signing (NIST AI RMF MAP 3.2, MEASURE 2.3).
- **C:** Workforce readiness is a real line of the review, and staff will need a plan. But caring for people the model
  leaves ashore treats the harm after it happens; without a limit on how often it happens, nobody can say whether the
  model is fit to use at all.
- **D:** The business case matters, yet this weighs the harm only as money. A refund doesn't get an island passenger
  home tonight, so the decision needs a limit on how often that error may happen, not only its price.

*The pattern:* Before a deployer signs, it sets performance requirements from what one error costs a person in its
context, not from a single accuracy figure. Here the costly error is hidden in the overall number: a passenger the
model wrongly expects to stay away is left ashore, and on a route with one sailing a day that means waiting a day. So
the requirement is set route by route, and the model is tested against it before the decision. NIST's framework asks
that the costs of errors, non-monetary costs included, be examined against the organization's risk tolerance (MAP 3.2)
and that performance be shown for conditions like the deployment setting (MEASURE 2.3). Cue: an overall accuracy
figure plus a detail that makes one kind of error far worse for some people; the qualifier MOST picks the step the
decision cannot do without. Lesson 12.2.

**Question 2** (IV.A.2 · medium · scenario · Decide, deployer)

A city's tax department in Latvia sorts taxpayers' letters with a classic model that assigns each letter to one of 12
topics. It plans to replace it with a generative model that drafts the reply to each letter for staff to send. The
team proposes to validate the new model the way it validated the old one: a score on 2,000 held-out letters with known
right answers, rechecked monthly. What is the BEST response?

- **A.** Check sample drafts against the tax rules they cite, and track staff corrections
- **B.** Keep that score, and raise the held-out set to 10,000 letters for a firmer result
- **C.** Choose the largest model on offer, since larger models invent fewer facts
- **D.** Rely on the vendor's scores on public tax-question tests, updated each release

**Answer: A.**

- **A:** The key. A drafted reply has no single right answer, and a generative model can state a made-up rule with
  confidence (confabulation). So validation checks drafts against the rules they cite, and staff corrections show
  where drafts fail in use (NIST AI 600-1, MS-2.5-003).
- **B:** A larger set makes the old score steadier, but the score still counts one right answer per letter, the kind of
  output a classic model gives. It says nothing about whether a drafted reply invents a rule, the failure this model
  brings.
- **C:** Bigger isn't more accurate for this task by default, and no size removes invented facts. The model is chosen
  and accepted on tests of the department's own letters, not on its size.
- **D:** Public benchmark scores measure other people's questions under other rules. They can't show how the drafts
  handle this city's taxes, which is what staff will send.

*The pattern:* A generative model is governed differently from a classic one. A classic model gives a label or a
score, so a held-out set with known answers measures how often it is wrong. A generative model writes something new
each time, so there is no single right answer to score, and its typical failure is a confident, false statement.
Validation therefore reviews outputs against their sources and watches how people correct them in use. NIST's
framework asks that the task and its method be defined (classifier, generative model and so on; MAP 2.1), and its
Generative AI Profile names confabulation as a risk and suggests reviewing sources and citations in outputs before
deployment and in monitoring (MS-2.5-003). Cue: a team carrying a classic model's test over to a generative system.
Lesson 12.3.

**Question 3** (IV.A.3 · medium · scenario · Decide, deployer)

A city council in Romania will answer residents' questions about permits, waste collection and parking with a
vendor's assistant, run as a service in the vendor's EU cloud. The contract makes the vendor responsible for the
security of the service. The council's IT lead concludes that the council's own data protection impact assessment and
security review can now be dropped. Which statement is MOST accurate?

- **A.** The security review can go, as security is now the vendor's job, but the DPIA stays
- **B.** The DPIA can go, as the data stays in the EU, but checks on the vendor remain
- **C.** Both stay, as the council itself must still assess the processing and check on the vendor
- **D.** Both can rest on the vendor's own DPIA and security review, as the vendor runs the service

**Answer: C.**

- **A:** Half right: the DPIA stays, and so does the council's part in security. It may use only a processor able to
  protect the data as the law requires (GDPR Art. 28(1)), and controller and processor each owe security appropriate
  to the risk (Art. 32(1)). The contract shares the security work; it does not end the council's check.
- **B:** Half right: the checks on the vendor stay, and so does the DPIA. An EU region answers where the data sits, not
  whether the processing is likely to result in a high risk; the council still judges that and assesses the impact
  where it is (Art. 35(1)), wherever the servers are.
- **C:** The key. The council decides why residents' data is processed, so it remains the controller and the vendor
  its processor. It assesses the processing, with a DPIA where the risk calls for one (Art. 35(1)), and checks that the
  vendor can protect the data (Art. 28(1)), through a processor contract that gives it instructions, help and audits
  (Art. 28(3)).
- **D:** The vendor's reviews can feed the council's, but not replace them. The DPIA is the controller's duty
  (Art. 35(1)): a processor helps with it (Art. 28(3)(f)) and someone else may do the work, but the council stays
  accountable for it. The vendor's review of its own service is not an assessment of the council's processing, so
  taking it as the council's is blind reliance.

*The pattern:* Where a model runs changes who does the work, never who is accountable. Moving an assistant into a
vendor's cloud makes the vendor the deployer's processor: it runs, patches and monitors the service on the deployer's
instructions. The deployer stays the controller, so it still assesses the processing, uses only a processor able to
protect the data as the law requires and checks it through the contract; both owe security measures appropriate to the
risk (GDPR Arts. 24(1), 28(1), 28(3), 32(1), 35(1)). Cue: a contract or a hosting region offered as a reason to drop
the deployer's own reviews. Each wrong option keeps part of the duty and lets the rest go: the contract taken to hand
security to the vendor, an EU region taken to settle the DPIA, and the vendor's own reviews taken in place of the
council's. MOST accurate picks the statement that keeps both. Lesson 12.4.

**Question 4** (IV.A.3 · hard · scenario · Decide, deployer)

A shipbuilder in South Korea will let its staff ask a vendor's general-purpose model about HR rules, from leave to
overtime. To ground the answers, the project team plans to index the HR department's whole shared drive, about 40,000
files built up over 15 years, and to give every employee access to the assistant. What is the BEST change to the plan?

- **A.** Fine-tune the model on the drive instead, so no file is looked up at answer time
- **B.** Show the source passage beside every answer, so staff can check what it used
- **C.** Index only approved, current documents, each with a named owner and a review date
- **D.** Filter names and staff numbers out of every answer before an employee sees it

**Answer: C.**

- **A:** Fine-tuning moves the same files into the model's weights, where old rules and personal details can't be
  found and removed one by one, and every rule change means training again. It keeps both problems and makes them
  harder to fix.
- **B:** Citations help staff spot a wrong answer, but they don't remove its cause, and here they could add harm: a
  passage pulled from someone's personnel file would be shown to whoever asked. The index itself has to change.
- **C:** The key. Fifteen years of an HR drive hold superseded rules, drafts and personnel files. Retrieval answers
  from whatever is indexed, so a stale rule becomes a confident wrong answer and a personnel file a leak. Indexing only
  approved, current documents, each owned and reviewed, removes both (NIST AI 600-1, MS-2.5-005).
- **D:** An output filter catches some names and numbers, but not a salary, an illness or a warning described in
  words, and it does nothing about answers drawn from rules that no longer apply. It patches the output instead of the
  index.

*The pattern:* Retrieval leaves the model alone and moves the risk into the documents: the assistant answers from
whatever the index holds. So the governance work is the index itself: which documents go in, who owns each one and
when it is reviewed. A shared drive built up over years almost always holds old versions, drafts and personal files,
so indexing it whole turns stale rules into confident wrong answers and private records into answers anyone can get.
NIST's Generative AI Profile suggests verifying that retrieval-augmented generation data is grounded (MS-2.5-005) and
lists data privacy, the leaking of personal information, among the risks generative systems raise (section 2.4). Cue:
a plan to index everything; the qualifier BEST picks the change that removes the cause rather than a patch on the
output. Lesson 12.5.

**Question 5** (IV.A.3 · hard · scenario · Decide, deployer)

A building-supplies wholesaler in Canada plans to let an AI agent read the supplier invoices that arrive by email and
schedule each payment, up to 5,000 dollars per invoice. The agent's vendor says its model was trained to resist
manipulation, and its filters stopped 99 percent of attacks in the vendor's own tests. What is the BEST response
before the agent goes live?

- **A.** Rely on the vendor's filters, and make their 99 percent result a contract warranty
- **B.** Red-team the agent with crafted invoices, and go live if none of them get through
- **C.** Keep the 5,000-dollar limit, and log each payment beside the invoice that caused it
- **D.** Let the agent prepare each payment, and have finance staff check and release it

**Answer: D.**

- **A:** A vendor's test result and a warranty are blind reliance. One attack in a hundred still gets through, every
  invoice comes from outside, and a warranty pays only after the money has gone.
- **B:** A red-team exercise is worth running, but a clean result shows only that these crafted invoices failed. NIST
  notes that current mitigations don't fully protect against prompt injection, so going live on one clean test
  assumes the next attacker tries the same thing.
- **C:** The limit caps each payment and the log traces one afterwards, but neither stops a payment going out. Many
  invoices of 5,000 dollars add up, and a log is read after the money has left.
- **D:** The key. The agent reads documents anyone can send, so it is designed as if a hidden instruction will one day
  get through. Money leaving the company is where the stakes are, so a person checks and releases each payment while
  the agent still reads and prepares (NIST AI 100-2 E2025, section 3.4.4).

*The pattern:* Once a system acts, each tool's control is set by what the tool can do if it misfires. An agent that
reads email from outside the company is exposed to indirect prompt injection: instructions planted in a document it
reads. NIST says current mitigations do not fully protect against every technique, so designers may assume injection
is possible whenever a model reads untrusted input, and limit what it can do with it (NIST AI 100-2 E2025, sections
3.4.4 and 3.5). Paying money is hard to undo, so the person stands before the action, not after it; limits and logs
stay as further layers. Cue: a vendor's percentage or one clean test offered as the reason to let a system act alone
on outside input. Lesson 12.6.

**Question 6** (IV.B.1 · medium · scenario, negative stem · Decide, deployer)

A bank in Malta will score consumer loan applicants with a vendor's high-risk system once the EU AI Act's high-risk
rules apply. About a third of its applicants moved to Malta within the past two years. The vendor's documentation
covers the four points below. Which one should the bank's impact assessment NOT take as written?

- **A.** The intended purpose: scoring the creditworthiness of applicants for consumer loans
- **B.** The known circumstances in which the system's accuracy can fall short
- **C.** The human oversight measures that its instructions require of each deployer
- **D.** Its error rates by age and sex, measured across 30 client lenders

**Answer: D.**

- **A:** Taken as written. The intended purpose describes the product and sets the outer edge of any use, so the bank
  takes it from the instructions for use (Art. 13(3)(b)(i)) and checks that its own use stays inside it.
- **B:** Taken as written. The known circumstances that can lower accuracy are the provider's knowledge of its own
  system (Art. 13(3)(b)(ii)); the bank takes them in as known risks and adds what only it knows about its applicants.
- **C:** Taken as written. A deployer uses the system according to its instructions and assigns oversight to trained
  people with authority (Art. 26(1), (2)); its assessment then describes how it puts those measures in place
  (Art. 27(1)(e)).
- **D:** The key. Error rates pooled across 30 other lenders describe other lenders' applicants. A third of this
  bank's applicants are recent arrivals, a group the figures don't break out and likely to have thin local credit
  files. The bank treats the figures as a claim to check and tests the system on its own recent applicants.

*The pattern:* A deployer's impact assessment uses the provider's papers in three ways: some parts are reused as
written, some are checked against the deployer's own facts, and some steps only the deployer can fill. What describes
the product (its intended purpose, its known limits, the oversight it needs) can be reused. Results measured on
someone else's population are a claim to check, because a pooled figure can hide a group that is large in this
deployer's context. As of November 2026, the EU AI Act's high-risk rules reach credit scoring from 2 December 2027;
the bank then also owes a fundamental rights impact assessment before first use, naming the groups likely to be
affected in its specific context and taking the provider's information into account (Art. 27(1)(c), (d)); it may rely
on a provider's assessment only in similar cases (Art. 27(2)). Cue: a negative stem listing what a vendor hands over;
the odd one out is the result measured on other people. Lesson 12.7.

**Question 7** (IV.B.2 · hard · scenario · Decide, deployer)

A freight forwarder in Hungary will use a vendor's model to read scanned customs documents and fill in its
declarations, which staff then check and sign. The forwarder's approval rests on a test run on 3,000 of its own
documents. The vendor's draft contract lets it update the model at any time and gives 60 days' notice before it
retires a model version. Which change to the draft is BEST?

- **A.** Extend the notice before a model version is retired from 60 days to 120 days
- **B.** Require notice of each material update, with time to retest it before it is used
- **C.** Require a warranty that each new version reads documents as well as the last
- **D.** Require a yearly independent audit of how the vendor tests its model updates

**Answer: B.**

- **A:** Longer retirement notice helps plan a move, but retirement is only one kind of change. The draft still lets
  the vendor update the model the forwarder relies on at any time, without a word.
- **B:** The key. The approval rests on a test run of one version; an update the forwarder never hears about leaves
  that approval resting on a model that no longer exists. Notice of material updates and time to retest each one keep
  the evidence current, since a changed model sends the forwarder back to its decision.
- **C:** A warranty moves money after a worse version has already filled in declarations; it doesn't tell the
  forwarder that anything changed. And few vendors will promise that every document is read as well as before, so the
  clause would be narrow or refused.
- **D:** An audit right is worth having, but a yearly look at the vendor's process can't warn the forwarder before a
  particular update reaches its declarations. It checks how updates are tested in general, after the fact.

*The pattern:* A deployer's approval and its tests describe one version of a vendor's model, so the contract has to
keep that evidence true over time. The term that does it is notice of material updates with a window to test before
the update is used, with a right to leave over a change the deployer cannot accept. Notice before retirement covers
only the end of a version; warranties and indemnities pay after harm lands; an audit checks the vendor's process, not
this change. NIST's framework asks for policies on third-party AI risks (GOVERN 6.1) and for risks from third-party
resources to be monitored and controlled (MANAGE 3.1). Cue: a notice clause that names one kind of change; the
qualifier BEST picks the term that acts before harm reaches anyone. Lesson 12.8.

**Question 8** (IV.B.3 · hard · scenario, select three · Decide, deployer becoming provider)

A health insurer in Slovakia sets the price of each customer's health cover with a vendor's system, and the EU AI
Act's high-risk rules apply to it. The insurer decides to replace that system with a pricing model that its own data
team will build and use only for its own customers. Which THREE duties will the insurer take over from the vendor?
Select 3.

- **A.** Carry out a fundamental rights impact assessment before first use
- **B.** Draw up the technical documentation and assess conformity by internal control
- **C.** Register the system in the EU database before putting it into service
- **D.** Assign trained staff with the authority to oversee the system in use
- **E.** Draw up an EU declaration of conformity and affix the CE marking

**Answer: B, C and E** (all three are needed; there is no partial credit).

- **A:** Not taken over: the insurer owed it already. Every deployer of a life or health insurance pricing system
  assesses the impact on fundamental rights before first use (Art. 27(1)), so the duty stays the insurer's, now for
  its own model.
- **B:** Must be in. Building the system and putting it into service for its own use makes the insurer its provider
  (Art. 3(3), (11)), so it draws up the technical documentation before use (Art. 11(1)) and assesses conformity, by
  internal control for Annex III point 5 (Art. 43(2)).
- **C:** Must be in. Before putting an Annex III system into service, its provider registers itself and the system in
  the EU database (Art. 49(1)). A private deployer has no such duty, so this one arrives with the provider's seat.
- **D:** Not taken over: assigning oversight to people with the competence, training and authority it needs is a
  deployer's duty (Art. 26(2)), which the insurer owed while using the vendor's system and still owes. The provider
  designs for oversight; the people are the deployer's.
- **E:** Must be in. Before the system goes into service, its provider draws up the EU declaration of conformity,
  taking responsibility for compliance, and affixes the CE marking (Art. 16(g), (h); Arts. 47, 48).

*The pattern:* Building a system and using it yourself puts both seats in one organization. The EU AI Act counts own
use as putting into service, so the insurer becomes the provider of its pricing model while staying its deployer.
What it takes over are the provider's duties the vendor used to carry: technical documentation, the conformity
assessment, the declaration and CE marking, registration in the EU database, and also a quality management system
(which an insurer can largely meet through its sector's governance rules, Art. 17(4)) and post-market monitoring. Its
deployer duties, the fundamental rights impact assessment for insurance pricing and trained human oversight, were its
own all along. As of November 2026, the high-risk rules reach life and health insurance pricing from 2 December 2027.
Cue: five real duties under the Act; sort each by seat, then ask which seat is new. Lesson 12.9.

## Section 12 in one table

| Lesson | The decision it governs | Carry into the exam |
|---|---|---|
| 12.1 | Build, buy or both, from the deployer's seat | Name who acts on whose system before anything else |
| 12.2 | The use case's context | The bar comes from what one error costs the people affected |
| 12.3 | Model types | Test a model the way its outputs can fail |
| 12.4 | Where the model runs | Hosting moves work, never accountability |
| 12.5 | As is, fine-tuned or with retrieval | With retrieval, govern the index |
| 12.6 | Agents and their tools | Set each tool's control by what it can do if it misfires |
| 12.7 | The deployer's impact assessment | Reuse product facts; check results on other people; fill what only you know |
| 12.8 | Vendor and licensing agreements | The contract keeps the approval's evidence true |
| 12.9 | Deploying your own model | Building for your own use adds the provider's seat |

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(3), 3(11), 11(1), 13(3)(b) and (d), 16(g)–(i), 17(4), 26(1)–(2),
  27(1)–(2), 43(2), 47, 48, 49(1) and 113(c)(i), and Annex III points 5(b) and 5(c), as amended by Regulation (EU)
  2026/1744, http://data.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2016/679 (GDPR), Arts. 24(1), 28(1), 28(3), 32(1) and 35(1), http://data.europa.eu/eli/reg/2016/679/oj
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), Tables 1 to 4 (GOVERN 6.1; MAP 1.1,
  2.1, 3.2; MEASURE 2.3; MANAGE 3.1), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 600-1, Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile,
  sections 2.2, 2.4 and 2.9, and actions MS-2.5-003 and MS-2.5-005,
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- NIST AI 100-2 E2025, Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations, sections
  3.4, 3.4.4 and 3.5, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
