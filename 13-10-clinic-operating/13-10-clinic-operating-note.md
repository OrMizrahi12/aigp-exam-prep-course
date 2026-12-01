# Lesson 13.10 · Clinic: operating scenarios

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**The idea.** Eight exam-style questions written for this course, on Section 13: operating an AI system that someone
else usually built, from the deployer's seat (Domain IV, competency IV.C). The questions run through the Monitor stage
(an agent's limits, a retrieval fault, what a monitoring plan can't see, when a rights assessment needs updating, a
serious incident, telling people about a breach), touch Deploy (where a use beyond the purpose will appear) and end at
Retire (restricting a system in one place only). Every organization is invented for this note. Each question is
worked with the same four moves, and every option, right or wrong, is explained below. Legal facts are stated as of
November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Stage | What is the story's newest event, and so where is the system on the life cycle? | A step that belongs to an earlier or a later stage |
| 2 · Seat | Who acts, on whose system? Here it is the deployer, running a system a vendor built | Duties handed to the vendor or the authority that the deployer owes itself |
| 3 · Qualifier | Which capitalized word decides: BEST, MOST likely, MOST appropriate, Select 3? | Real controls that answer a different question; good steps in the wrong order |
| 4 · Eliminate | Does the option fix the part that failed, and does the deployer do its own duty? | Fixes aimed at a part that worked; duties passed to someone else |

## Where each question sits

| Question | Stage | Competency point | The pattern |
|---|---|---|---|
| 1 · Wholesaler, orders just under the limit | Monitor | Policy applied to deployment: agents (IV.C.1) | Limit what the actions add up to, outside the model |
| 2 · Engineering firm, the wrong country's policy | Monitor | Policy applied to deployment: retrieval (IV.C.1) | Find the part that failed: a faithful answer from the wrong file is a retrieval fault |
| 3 · Marketplace, blocked buyers complain | Monitor | Continuous monitoring (IV.C.2) | Measure where the system says no: refusals have no outcome, so sample them |
| 4 · City council, a rights assessment | Monitor | Periodic assessment (IV.C.3) | Update when the context changes, even while the numbers hold |
| 5 · Emergency department, a low rank | Monitor | Documenting and reporting incidents (IV.C.4) | Infer the incident, then follow the chain: provider first, then the authority |
| 6 · Dental chain, a no-show model | Deploy | Secondary uses and downstream harms (IV.C.5) | Forecast where the shortcut pays: access, data and a motive meet |
| 7 · City chatbot, a public file | Monitor | External communication plans (IV.C.6) | Reach people where they are: no contact details means a public notice, never silence |
| 8 · Software company, a lapsed audit | Retire | Deactivating or localizing a system (IV.C.7) | Restrict where the law or the harm is, and keep the rest |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop, route to people or roll back,
within your role, keeping the evidence), and then the order resumes. Question 5 shows both halves: the emergency
department had already stopped using the ranking, and only then does the question turn to who must be told, and in
what order.

## Key terms

- **Retrieval-augmented generation (RAG):** a technique in which a generative model is given relevant passages
  retrieved from a chosen knowledge source at the time of each request and grounds its answer on them.
- **Prompt injection:** an attack in which instructions hidden in input or retrieved content make a generative model
  ignore its intended instructions or take unintended actions. No defense is complete, so what the model can reach is
  limited.
- **Action level:** the value of a monitored measure at which a named owner must act, set in writing in advance.
- **Fundamental rights impact assessment (FRIA):** the assessment certain deployers of high-risk systems must make
  before first use, of the system's effects on the fundamental rights of the people it may affect.
- **Serious incident:** under the EU AI Act, an incident or malfunction of an AI system that leads to death or serious
  harm to health, serious and irreversible disruption of critical infrastructure, a breach of fundamental-rights
  obligations, or serious harm to property or the environment.
- **Market surveillance authority:** under the EU AI Act, the national authority that monitors AI systems on its
  market and receives serious-incident reports, among other powers.
- **Secondary use:** using an AI system, its outputs or its data for a purpose other than the one for which it was
  designed, assessed or authorized.
- **Personal data breach:** a breach of security leading to the accidental or unlawful destruction, loss, alteration
  or unauthorized disclosure of, or access to, personal data.
- **Bias audit:** an independent evaluation of an automated tool's selection or scoring rates across demographic
  groups, required by some US local laws for tools used in hiring or promotion.
- **Localization (of a system):** restricting where a system operates, for example disabling it in a jurisdiction
  whose law it does not meet.

## The trap

Most wrong options in this clinic either fix the wrong part (a smaller cap when the orders were split, a check on
faithfulness when retrieval failed, a tighter alarm on the side that already works) or hand the deployer's own duty
to someone else (the vendor to report, the authority to decide who is told, the vendor's pooled figures in place of
the deployer's own). Ask which part actually failed, and whose move the duty is, and the option falls.

## The questions

**Question 1** (IV.C.1 · hard · scenario · Monitor, deployer)

An electronics wholesaler in Germany lets a vendor's AI agent order spare parts, placing any order of up to 2,000
euros without approval. A monthly review finds 23 orders of between 1,900 and 1,990 euros in a single week, all to a
supplier added that week, whose emails had asked for the parts to be rushed. The orders are now stopped and the
supplier blocked. Which change would BEST prevent a repeat?

- **A.** Lower the limit for orders without approval from 2,000 euros to 500 euros
- **B.** Add a filter that strips instructions from supplier emails the agent reads
- **C.** Require approval past 2,000 euros a week per supplier, and for new suppliers
- **D.** Ask the vendor to retrain its model to refuse orders split below the limit

**Answer: C.**

- **A:** A smaller cap only shrinks each piece. Orders just under the limit, all to one new supplier, show the cap was
  already being beaten by splitting, so at 500 euros the same total would simply arrive in more orders. A limit has
  to cover what the orders add up to.
- **B:** Filters are one layer: NIST notes that current defenses against instructions hidden in the data a system
  reads give no full protection, and a request to rush parts is ordinary business text a filter would pass. Systems
  are designed on the assumption that such text gets through, so the limit must sit outside the model.
- **C:** The key. Amounts just under 2,000 euros, all to a supplier added that week, show the per-order cap was beaten
  by splitting. A cap on each supplier's running total, and a person approving any new supplier, sit outside the
  model, so they hold whether the agent was tricked by an email or simply followed it.
- **D:** Retraining is the vendor's decision and a change to the model, so it comes late and can't be relied on: a
  model can still be talked round. The deployer can set its own limits today, and a control outside the model doesn't
  depend on the model behaving.

*The pattern:* An agent's limit has to cover what its actions add up to, not each action alone. The cue is a run of
amounts just under a threshold, clustered on one new counterparty. Fixes inside the model (a filter, a stricter
prompt, retraining) are layers that can fail; NIST's report on adversarial machine learning says current mitigations
give no full protection, so systems are designed on the assumption that prompt injection is possible. The deployer's
own controls sit outside the model: limits on running totals per counterparty and per period, and a person before
the actions that matter. Lesson 13.3.

**Question 2** (IV.C.1 · medium · scenario · Monitor, deployer)

An engineering firm with offices in Germany and Austria runs an HR assistant on a vendor's model that answers from the
firm's policy documents. An employee in Vienna was given the German office's parental leave rules. The logs show the
answer quoted the German policy word for word; both countries' documents are titled 'Parental leave policy', and the
index records no country. What is the BEST fix?

- **A.** Check each answer against the passages it came from, before staff see it
- **B.** Tag each document with its country, and search only the employee's country
- **C.** Tell the model in its instructions to answer with the employee's country's rules
- **D.** Ask the vendor to fine-tune its model on both countries' HR policies

**Answer: B.**

- **A:** The trap, and the check that would pass. The answer quoted the German policy word for word, so it matches the
  passage it was built from: the model was faithful to the wrong document. A check against the retrieved text
  confirms faithfulness, never whether retrieval fetched the right file.
- **B:** The key. A word-for-word quote means the model did its part; retrieval handed it the wrong country's policy,
  because two documents share a title and nothing in the index tells them apart. Tagging each document with its
  country and searching only the employee's country fixes the step that failed.
- **C:** A prompt can't make the model answer from a document it never received. Retrieval returned the German policy,
  so the instruction would at best produce a refusal, and the next pair of look-alike documents would fail the same
  way.
- **D:** Fine-tuning moves rules into the model's weights, where they go stale and can't be traced to a source, and it
  is the vendor's change, not a fix to the firm's own index. The failure was in what retrieval selected, which
  fine-tuning leaves untouched.

*The pattern:* With retrieval-augmented generation, find the part that failed before choosing the control. A wrong
answer that quotes a real document exactly means the model was faithful and the fault sits in retrieval. The fix
belongs in the index the deployer governs: metadata that tells documents apart (country, version, owner) and retrieval
limited by it. NIST's Generative AI Profile asks that the sources behind outputs be reviewed during monitoring and
that retrieval data be verified as grounded. Lesson 13.3.

**Question 3** (IV.C.2 · hard · scenario · Monitor, deployer)

An online marketplace in Italy uses a vendor's model to block card payments it scores as likely fraud. Its monitoring
plan tracks fraud losses on the payments the model approves and drift in the model's inputs; both have stayed inside
their action levels for a year. Since spring, complaints from buyers whose payments were blocked have doubled. What is
the BEST change to the monitoring plan?

- **A.** Count complaints about blocked payments weekly, with an action level of its own
- **B.** Have staff check a weekly random sample of blocked payments for genuine ones
- **C.** Lower the action level for fraud losses on approved payments, to fire sooner
- **D.** Ask the vendor each quarter for its wrong-block rate across all its clients

**Answer: B.**

- **A:** Complaints are a real signal, which is why this tempts, yet they come only from buyers who bother to
  complain; many blocked buyers just pay another way or leave. A count rises and falls with patience and habit, so it
  can't say how often the blocks are wrong.
- **B:** The key. A blocked payment never completes, so no outcome ever shows whether it was fraud: losses on approved
  payments and input drift can't see a wrong block. A reviewed random sample of blocked payments measures how often
  genuine buyers are stopped, and it can be tracked over time.
- **C:** This watches the other side of the model. Losses on approved payments show fraud the model let through; they
  say nothing about genuine buyers it stopped. Firing sooner on that measure leaves the complaints unexplained.
- **D:** A rate pooled across the vendor's clients describes other marketplaces' buyers and can average away a problem
  in this one. The deployer holds its own blocked payments, so it measures them itself.

*The pattern:* Monitoring must be able to see every way the system can be wrong. When a model's decision stops the
outcome from happening (a blocked payment, a rejected applicant, a claim never paid), the cases it says no to produce
no outcome data, so a plan built on outcomes sees only half the errors. The fix is a measure that reaches the refused
side: a random sample of refusals reviewed by people. NIST's framework asks that a deployed system's behavior be
monitored in production and that risks be tracked from actual performance in the deployed context. Lesson 13.4.

**Question 4** (IV.C.3 · hard · scenario, select three · Monitor, deployer)

A city council in Bulgaria ranks social-housing applications by need with a vendor's system, and the EU AI Act's
high-risk rules apply to it. Before first use, the council assessed the system's impact on fundamental rights, with an
officer reviewing every ranking. A year on, every monitoring measure is inside its action level. Which THREE
developments should lead the council to update that assessment? Select 3.

- **A.** The vendor's spring update, tested on the council's applications, results as before
- **B.** Officers in two districts confirming top-ranked cases without opening them
- **C.** A national rule letting single parents under 25 apply, a group never assessed
- **D.** A council rule under which a low rank also delays the applicant's housing benefit
- **E.** A hosting move to the vendor's second EU data center, after security testing

**Answer: B, C and D.**

- **A:** No update needed. A provider's update is a change to manage, and the council managed it: it tested the new
  version on its own applications and the results held. None of the assessment's elements (the process, the people
  affected, the risks, the oversight) moved.
- **B:** Update. The assessment describes how human oversight is carried out, and it rested on an officer reviewing
  every ranking. In two districts that review no longer happens, so the oversight element is out of date (EU AI Act
  Art. 27(1)(e) and 27(2)), whatever the monitoring measures show.
- **C:** Update. The assessment names the categories of people likely to be affected in this context (Art. 27(1)(c)).
  Single parents under 25 are a new group it never looked at, so the risks to them have not been assessed
  (Art. 27(2)).
- **D:** Update. The same ranking now carries a heavier consequence, since a low rank also delays a benefit. The
  specific risks of harm to the people affected have changed (Art. 27(1)(d)), and so has the process the system is
  used in (Art. 27(1)(a)).
- **E:** No update needed for this assessment. Where the system is hosted is a security and data protection question,
  for the council's security review and, if the risk changed, its data protection impact assessment. No fundamental
  rights element moved, and the move was tested.

*The pattern:* A fundamental rights impact assessment is made before first use and updated whenever one of its
elements has changed or is out of date: the deployer's processes, the period and frequency of use, the people
affected, the specific risks of harm, the oversight measures, and what happens if risks materialize (Art. 27(1), (2)).
So the trigger is a change in the context of use, which monitoring measures may never show. Tested technical changes
that leave the elements as they were belong to change management and the security review. As of November 2026, the
Act's high-risk rules apply to Annex III systems, access to essential public services and benefits among them, from
2 December 2027; the question assumes they apply. Lesson 13.4.

**Question 5** (IV.C.4 · hard · scenario · Monitor, deployer)

An emergency department in Luxembourg ranks arriving patients with a vendor's triage system, and the EU AI Act's
high-risk rules apply to it. A patient the system ranked low waited four hours and suffered lasting heart damage. The
clinical review is due next month, but its first findings say the low rank likely contributed. The department has
stopped using the ranking and triages by hand meanwhile. What is the hospital's BEST course?

- **A.** Tell the vendor first, then the market surveillance authority; log what's known
- **B.** Report to the market surveillance authority once the review confirms the cause
- **C.** Report to the market surveillance authority, and leave the vendor to hear later
- **D.** Pass the case to the vendor, whose job is to report it, and log the handover

**Answer: A.**

- **A:** The key. Lasting heart damage that the low rank likely contributed to is serious harm to health, so this is
  a serious incident. A deployer that identifies one informs the provider first, immediately, and then the market
  surveillance authority (EU AI Act Art. 26(5)); logging what is known now keeps the facts for both.
- **B:** The trap. Waiting for proof sounds careful, yet the deployer's duty runs from identifying the incident, and
  it is immediate. A likely link, already found, is enough; the review's findings follow to the provider and the
  authority as they come.
- **C:** Right authority, wrong order. The Act has the deployer tell the provider first, because the provider must
  investigate its system and the risk to every other hospital using it; learning of it later, from an authority,
  loses that time.
- **D:** The provider does report serious incidents, yet the deployer has its own duty: after telling the provider, it
  informs the market surveillance authority itself (Art. 26(5)). Handing the case over and logging the handover
  leaves that duty undone.

*The pattern:* Know the deployer's reporting chain for a high-risk system: what its monitoring finds goes to the
provider; a risk to health, safety or rights goes to the provider and the market surveillance authority without undue
delay, and use is suspended; a serious incident goes immediately, first to the provider, then to the authority
(Art. 26(5)). A serious incident includes one that directly or indirectly leads to serious harm to a person's health
(Art. 3(49)(a)). The stem never says "serious incident", so infer it from harm traced, even provisionally, to the
system's output. Containment comes first while harm can continue, and here the department has already stopped using
the ranking. As of November 2026, the high-risk rules apply to Annex III systems, emergency patient triage among
them, from 2 December 2027; the question assumes they apply. Lesson 13.5.

**Question 6** (IV.C.5 · medium · scenario · Deploy, deployer)

A chain of dental clinics in Japan is rolling out a vendor's model that predicts which patients will miss
appointments, so that receptionists can phone those patients with an extra reminder. Receptionists and the booking
team can see the scores; dentists can't. The contract bars the vendor from using the chain's data for anything else,
and part of the booking team's pay depends on how full the chairs are. Which use beyond the system's purpose is MOST
likely to arise?

- **A.** Dentists judging from the scores how well a patient will follow treatment
- **B.** The vendor training its product on the chain's records for other clients
- **C.** Receptionists phoning the highest-scoring patients the day before each visit
- **D.** Booking staff giving high-scoring patients the worst slots, or double-booking them

**Answer: D.**

- **A:** Possible in another clinic, yet here dentists can't see the scores. A forecast starts with who can reach the
  system, and the people this use would tempt have no access.
- **B:** A real risk with any vendor, and the reason the contract bars it. It is a matter for the contract and its
  checks, not a use the chain's own staff can drift into.
- **C:** This is the intended purpose itself: the scores exist so that receptionists can phone likely no-shows. A use
  within the purpose is not a secondary use, however much it leans on the score.
- **D:** The key. The booking team sees the scores and is paid on full chairs, so the shortcut pays it: give likely
  no-shows the worst slots, or book someone else into theirs. Flagged patients, often people with less flexible
  lives, then get worse care for something they haven't done.

*The pattern:* Forecast uses beyond the intended purpose by asking who can reach the system, what it holds, and who
gains from a shortcut. The use most likely to appear is where all three meet. That forecast drives the controls:
write it into the not-for list, limit the booking team's view to what booking needs, and watch for it (slots given to
flagged patients compared with others). An option that describes the intended purpose is not a secondary use, and an
option the facts block is less likely than one the facts invite. NIST's framework asks organizations to anticipate
the risks of use beyond the intended purpose. Lesson 13.6.

**Question 7** (IV.C.6 · hard · scenario · Monitor, deployer)

A city in Lithuania runs a chatbot that answers questions from people thinking of applying for city jobs; visitors
don't log in and leave no contact details. A file of its chat logs, in which some visitors gave their names and
described health conditions, sat at a public web address for a day and was downloaded twice by unknown parties. The
file has been removed. What is the BEST plan for telling people?

- **A.** Notify the authority, and let the authority decide whether visitors are told
- **B.** Notify the authority only, as visitors left no contact details to reach them
- **C.** Notify the authority, and post a plain notice on the city's jobs pages
- **D.** Notify the authority, and trace each named visitor online to message them

**Answer: C.**

- **A:** The duty to tell people is the city's own. The authority can order a communication the controller failed to
  make (GDPR Art. 34(4)), but waiting for that order leaves people uninformed meanwhile, and the risk here is clear on
  the facts.
- **B:** The trap. Unreachable one by one is not the same as untold. Where contacting each person would take
  disproportionate effort, the GDPR replaces it with a public communication that informs them as effectively
  (Art. 34(3)(c)), never with silence.
- **C:** The key. Names with health conditions, downloaded by unknown parties, make a high risk likely, so the people
  must be told, and the authority notified within 72 hours. With no contact details kept, a clear public notice where
  these visitors come, the jobs pages, is the equally effective route the law allows.
- **D:** Tracing people online means processing more of their data, with matches that may be wrong, and a private
  message to the wrong person discloses the breach to someone else. It is the disproportionate effort the law lets a
  controller avoid by communicating publicly.

*The pattern:* Plan each audience from the facts of the breach. First the risk: names joined to health conditions,
taken by unknown parties, make a high risk to the people likely, so the authority is notified without undue delay and
where feasible within 72 hours, and the people are told without undue delay in clear and plain language (GDPR
Arts. 33(1), 34(1), (2)). Then the channel: when contacting each person would take disproportionate effort, a public
communication that informs them as effectively replaces it (Art. 34(3)(c)); placing it where those visitors return is
what makes it effective. As of November 2026, the EU's Digital Omnibus proposal would change breach notification to
the authority and has not been adopted. Lesson 13.7.

**Question 8** (IV.C.7 · medium · scenario · Retire, deployer)

A software company in the United States ranks job applicants with a vendor's tool, for roles in New York City and in
three other US cities. The tool's last independent bias audit was carried out 13 months ago, and the company's own
quarterly checks of selection rates show no gap. A new audit will take six weeks. What is the MOST appropriate
response?

- **A.** Stop using it for New York City roles until a new audit, and keep it elsewhere
- **B.** Switch it off for every role in every city until the new audit is published
- **C.** Keep using it for New York City roles, with notice ten business days ahead
- **D.** Keep using it for New York City roles while the audit runs, as no gap was found

**Answer: A.**

- **A:** The key. New York City's law lets an employer use such a tool only if it had a bias audit within the past
  year; at 13 months that condition fails for New York City roles. The company's own checks show no gap, so the
  problem is legal and local: restrict use there, keep it elsewhere.
- **B:** Lawful, but out of proportion. Nothing found points to a fault in the tool, which passes the company's own
  checks, and the lapsed condition binds only New York City roles. Stopping every city costs applicants and
  recruiters elsewhere for no reduction in risk.
- **C:** Notice ten business days ahead is a real requirement of the same law, which is why this tempts, yet it is a
  separate condition. Notice can't stand in for an audit from the past year.
- **D:** The law sets conditions for using the tool, and a clean internal check doesn't meet them: the audit must be
  by an independent auditor and no more than a year old. Using it while the new audit runs breaks the rule for six
  weeks.

*The pattern:* Localizing restricts a system where the law or the harm is and keeps it where neither is. The cue is a
problem bound to one jurisdiction (a condition of use that lapsed there) with no evidence of a fault in the system
itself. When the fault sits in the system every region uses, stopping one region alone leaves it working everywhere
else, which is the opposite case. As of November 2026, New York City's Local Law 144 bars employers from using an
automated employment decision tool unless it had a bias audit within one year of the use, information about the
audit is public and candidates got notice; the city's guidance says an audit is relied on for one year from the date
it was conducted and is carried out by an independent auditor. Lesson 13.8.

## Video chapters

0:00 Opening · 0:30 Where we are and four moves · 1:03 Question 1 · 2:03 Question 2 · 3:03 Question 3 · 3:54 Question 4 · 4:49 Patterns so far · 5:08 Question 5 · 6:12 Question 6 · 7:10 Question 7 · 8:08 Question 8 · 9:07 All eight patterns and the order · 9:33 Summary and study note

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(49)(a), 26(5), 27(1)–(2) and 113(c)(i), and Annex III points 5(a)
  and 5(d), consolidated text of 27 July 2026, http://data.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2016/679 (GDPR), Arts. 33(1), 34(1)–(4), http://data.europa.eu/eli/reg/2016/679/oj
- European Parliament Legislative Observatory, procedure 2025/0360(COD) (Digital Omnibus),
  https://oeil.secure.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD)
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), section 5.2 and Tables 1–4 (GOVERN
  1.5; MAP 1.1; MEASURE 2.4, 3.1; MANAGE 1.3, 2.4, 4.3), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 600-1, Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile,
  section 2.2 and actions MS-2.5-003 and MS-2.5-005, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- NIST AI 100-2 E2025, Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations, sections
  3.4.4 and 3.5, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf
- New York City Department of Consumer and Worker Protection, Automated Employment Decision Tools,
  https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page, and its Frequently Asked Questions,
  https://www.nyc.gov/assets/dca/downloads/pdf/about/DCWP-AEDT-FAQ.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
