# Lesson 11.8 · Clinic: release and monitoring scenarios

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**The idea.** Eight exam-style questions written for this course, on Section 11: governing an AI system's release,
monitoring and maintenance from the developer's seat (Domain III, competency III.C). The developer's work does not stop
at release, so the questions run from the Release stage (is the evidence enough to go, and whose step is each duty?)
into Monitor (which signals warn first, what protects people while a fix is built, which check a change needs, what to
do when harm is happening now, where a failure really started, and who must hear about a new limit). One is set at
Larkfield Financial, the course's fictional company; the others at organizations invented for this note. Each is
worked with the same four moves, and every option, right or wrong, is explained below. Legal facts are stated as of
November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Stage | What is the story's newest event, and so where is the system on the life cycle? | A step that belongs to an earlier or a later stage |
| 2 · Seat | Who acts, on whose system? Here it is always the developer (the provider, in EU AI Act questions), which keeps its system in view after release | Duties pinned on the wrong party, such as a deployer's assessment demanded of the provider |
| 3 · Qualifier | Which capitalized word decides: BEST, NOT, SOONEST, NEXT, FIRST, MOST likely, Select 3? | Good steps in the wrong order; real checks that answer a different question |
| 4 · Eliminate | Does the option trust a result that never covered the case, or wait while harm keeps running? | Each wrong option, one untested assumption or one delay at a time |

## Where each question sits

| Question | Stage | Competency point | The pattern |
|---|---|---|---|
| 1 · Home insurer, the release gate | Release | Readiness and release (III.C.1) | No evidence, no pass: a criterion is met only on evidence that covers the conditions it names |
| 2 · Pricing-system provider, before the market | Release | Readiness and release (III.C.1) | Each duty has a seat: the provider's conformity steps against the deployer's own assessment |
| 3 · Returns model, the monitoring plan | Monitor | Monitoring (III.C.2) | Watch what arrives first: inputs, outputs and overrides; outcomes confirm last |
| 4 · Larkfield, while the fix is built | Monitor | Maintenance and retraining (III.C.2) | A trigger starts the fix and protects nobody meanwhile: add an interim control |
| 5 · Travel agency, a new tool | Monitor | Periodic assessment (III.C.3) | Test the route that's left: break-in tested, now test misbehavior |
| 6 · Energy supplier, warnings every hour | Monitor | Incidents (III.C.4) | Harm happening now: contain first with the narrowest step, logs kept, then assess |
| 7 · Online pharmacy, half the checks | Monitor | Why incidents arise (III.C.5) | Find the root in the evidence: same inputs, same model, so same scores; a changed outcome means look around the model |
| 8 · Proctoring provider, a new limit | Monitor | Public disclosures (III.C.6) | Known means told: a new limit goes to the deployers, in the instructions, now |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop, route to people or roll back,
within your role, keeping the evidence), and then the order resumes with assessing. Question 6 is that exception: a
batch of warnings goes out every hour on stale payment data. Question 4 sits nearby: no single moment of harm, yet a
known error keeps deciding cases for months, so a proportionate interim control goes in while the governed fix runs.

## Key terms

- **Release criteria:** measurable conditions a system must meet to be released, each with a threshold, the evidence
  that proves it and who signs that evidence, fixed before testing.
- **Conditional release:** a go decision with limits, each with an owner, a deadline and a consequence. It can watch a
  risk the decision-makers accepted; it never replaces a failed or untested criterion.
- **Conformity assessment:** under the EU AI Act, the provider's process of showing, before placing a high-risk system
  on the market, that it meets the Act's requirements; by **internal control** (the provider checks itself, no notified
  body) for the listed uses in points 2 to 8 of Annex III.
- **Fundamental rights impact assessment:** the assessment certain deployers of high-risk systems make before first
  use, of the system's effects on the fundamental rights of the people it may affect.
- **Instructions for use:** the information a provider gives deployers about a high-risk system's intended purpose,
  performance, limits, oversight measures and maintenance.
- **Data drift · model drift:** a change in the inputs a system receives compared with its training data; a decline in
  performance over time, usually caused by data drift or concept drift.
- **Retraining trigger:** a condition written in advance that sends a model back to be retrained and retested between
  scheduled checks.
- **Red teaming · penetration test:** a structured exercise that deliberately tries to make a system fail, misbehave or
  cause harm; an authorized simulated attack on a system's security to find weaknesses an attacker could exploit.
- **Containment:** the immediate step that stops or limits harm already happening, taken before the cause is known,
  within the actor's role and keeping the evidence. It does not close an incident.
- **Root-cause analysis:** working back from a failure to the underlying reason it happened, so that the response
  fixes the cause and not only the symptom. The course's five roots: brittleness, weak robustness, poor data, thin
  testing, drift.

## The trap

Most wrong options in this clinic either trust a result that never covered the case (criteria met on a test set with
almost no rural claims, a clean penetration test of a door nobody will use, a fixed test set rescored every month) or
wait while harm keeps running (tracing a cause while warnings go out, waiting months for a retrained version, holding
a known limit back until the fix). Ask what the result really tested, and whether anyone is being affected while you
wait, and the option falls.

## The questions

**Question 1** (III.C.1 · hard · scenario · Release, developer)

A home insurer in Denmark built its own model that estimates repair costs from photos of storm damage. Before testing,
the team fixed its release criteria, one of them a maximum gap in error between estimates for city homes and for rural
homes. The test set was drawn from the claims system's records of the past two years, and the test report shows every
criterion met. The insurer's rural branches moved their claims onto that system last month. What is the BEST decision
for the release committee?

- **A.** Go, since every criterion was fixed before testing and the report shows each one met
- **B.** Go, on condition that staff check every rural estimate for the first three months
- **C.** Hold the decision until rural claims are tested against the criteria already fixed
- **D.** Hold the decision until the builders confirm in writing rural homes are similar

**Answer: C.**

- **A:** The trap. Fixing criteria before testing is right, but a criterion is met only by evidence that covers it. The
  test set came from two years of the claims system's records, and the rural branches joined that system only last
  month, so the city and rural gap was measured on almost no rural claims.
- **B:** A condition can watch a risk the committee has accepted on evidence; it cannot stand in for a criterion nobody
  has tested. Staff checks would catch some poor rural estimates after release, yet nobody knows how large the gap is,
  so there is nothing the committee can knowingly accept.
- **C:** The key. A criterion without evidence is not met. Rural claims reached the claims system only last month, so
  the two-year test set holds almost none of them. Testing rural claims against the criteria already fixed, then
  deciding, keeps the bar where it was set and gives the gate real evidence (NIST AI RMF MEASURE 2.3, MANAGE 1.1).
- **D:** A statement from the people who built the model is an assurance, not evidence, and builders do not validate
  their own work. The gate needs test results on rural claims, assessed by people independent of the build (NIST AI
  RMF MEASURE 1.3).

*The pattern:* A release gate decides on evidence, and a criterion counts as met only when the evidence covers the
conditions it names. The cue is a gap between where the test data came from and where the model will be used. Fixing
criteria first is necessary but not enough; a condition after release cannot replace a missing test, and an assurance
from the builders is not evidence. BEST favors the option that keeps the criteria as fixed and produces the evidence
before the go decision. NIST asks that performance be demonstrated for conditions similar to deployment (MEASURE 2.3)
and that a determination be made whether a system should proceed (MANAGE 1.1). Lesson 11.1.

**Question 2** (III.C.1 · hard · scenario, negative stem · Release, developer)

A software company in Estonia provides an AI system that insurers across the EU will use to set prices for life and
health insurance for individuals. The EU AI Act's high-risk rules apply to the system. The company is preparing to
place it on the market. Which of the following is NOT required of the company before it does so?

- **A.** A fundamental rights impact assessment of each insurer's use of the system
- **B.** A conformity assessment by internal control against each of the Act's requirements
- **C.** An EU declaration of conformity, signed, and the CE marking affixed
- **D.** Instructions for use for the insurers that will deploy the system

**Answer: A.**

- **A:** The key, the one that does not belong. The fundamental rights impact assessment is a deployer's duty: each
  insurer that deploys a life and health insurance pricing system assesses the impact of its own use before that use
  begins (Art. 27(1)). The provider supports it through the information in its instructions for use; it cannot perform
  the insurers' assessments for them.
- **B:** Required. A provider must have its high-risk system undergo the conformity assessment before placing it on
  the market (Art. 16(f)). For Annex III points 2 to 8, insurance pricing included, the route is internal control under
  Annex VI, with no notified body (Art. 43(2)).
- **C:** Required. The provider draws up and signs the EU declaration of conformity, taking responsibility for
  compliance, and affixes the CE marking, a digital one for a system provided digitally, as part of placing a
  conforming system on the market (Arts. 16(g) and (h), 47, 48).
- **D:** Required. A high-risk system must be accompanied by instructions for use that give deployers its intended
  purpose, accuracy, limits and human oversight measures (Art. 13(2) and (3)). The insurers rely on them, including
  when they assess the risks of their own use (Art. 27(1)(d)).

*The pattern:* Ask whose duty each step is and when it falls due. Before placing a high-risk system on the market,
the provider runs the conformity assessment (internal control for Annex III points 2 to 8), signs the EU declaration of
conformity, affixes the CE marking, registers in the EU database and supplies instructions for use. The fundamental
rights impact assessment belongs to certain deployers, among them every deployer of a credit-scoring or a life and
health insurance pricing system, and is done before that deployer's first use, because it weighs the use in the
deployer's own context. As of November 2026 (the EU AI Act as amended by Regulation (EU) 2026/1744), the high-risk
rules apply to Annex III systems from 2 December 2027. Lesson 11.1.

**Question 3** (III.C.2 · hard · scenario, select 3 · Monitor, developer)

A software company in Canada provides a model that predicts which online orders will be returned. Its 40 retail
customers use the predictions to decide which orders get a second check before they ship, and their staff can overrule
any prediction. A return can arrive up to 90 days after the sale. The company is writing the monitoring plan for its
next version. Which THREE checks would warn it SOONEST that the model is drifting? Select 3.

- **A.** Compare each week's order features with the training data, retailer by retailer
- **B.** Measure accuracy on each order once its 90-day return window has closed
- **C.** Track how often the retailers' staff overrule the model, and their reasons
- **D.** Rescore the original test set every month and compare it with the launch result
- **E.** Track the share of orders the model predicts will be returned, every week

**Answer: A, C and E** (all three needed; no partial credit).

- **A:** Must be in. Order features shift as soon as retailers add products, run a sale or reach new buyers, so
  comparing this week's inputs with the training data shows data drift at once, long before any return can confirm it.
- **B:** A real check, and the one that finally confirms model drift, but the slowest: an order's outcome is known only
  after 90 days. As an early warning it comes last, which is why the plan also needs signals that move first.
- **C:** Must be in. Staff who overrule the model are reacting to cases it gets wrong in practice, often long before
  outcomes arrive, so a rise in overrides, with their reasons, is an early warning (NIST AI RMF MANAGE 4.1 names
  override among the inputs to capture).
- **D:** Rescoring a fixed test set gives the same answer every month, because neither the model nor the data has
  changed. It can catch a broken deployment, but it can never show that the world has moved away from the training
  data.
- **E:** Must be in. When the share of orders predicted to be returned moves for no reason the business knows of, the
  inputs or their link to returns have changed. That share can be seen every day, long before outcomes arrive.

*The pattern:* Monitoring is built in the order trouble reaches it: the inputs first, then what the model says, then
what people do with it, and last the confirmed outcomes. When outcomes take months, the early signals are the ones that
move at once; outcome accuracy stays in the plan as the slow confirmation, and a fixed test set cannot drift. The
developer watches its model across all its customers. NIST asks for monitoring in production (MEASURE 2.4), for
capturing input from users, including overrides (MANAGE 4.1), and notes that drift calls for more frequent maintenance
(Appendix B). SOONEST rules out the lagging measure. Lesson 11.2.

**Question 4** (III.C.2 · medium · scenario · Monitor, developer · Larkfield, a hypothetical)

Suppose that in Month 11, Larkfield Financial's monthly check shows that its in-house credit model still predicts far
fewer defaults than actually occur among self-employed applicants. The retraining triggered in Month 10 will
not produce a validated version for several months. Applications that score below the refer band are approved with no
person involved. What is the BEST response in the meantime?

- **A.** Wait for the new version, and record the self-employed gap in the monitoring log
- **B.** Switch all three markets to the fallback scorecard until the new version is ready
- **C.** Retrain on this month's self-employed applications and use it at once
- **D.** Send self-employed applications to underwriters until the new version is validated

**Answer: D.**

- **A:** The trap. Logging the gap is right, but the trigger only starts the fix. Until the new version is validated,
  the model keeps scoring self-employed applicants as safer than they are, and those below the refer band are approved
  with nobody looking. Waiting leaves that risk running for months.
- **B:** Switching every market to the fallback replaces the model for everyone because of one segment, and
  nothing shows the fallback does better for that segment. A proportionate response targets the part of the
  model's work that is wrong.
- **C:** A version trained on one month and used at once skips the validation every new version needs: tested against
  the same thresholds by people who did not build it, with its model card and documentation updated. It could fail in
  ways nobody has checked.
- **D:** The key. The model underestimates self-employed applicants' risk, so some are approved automatically when a
  person should look. Sending that segment to underwriters uses a control that already exists, the human review of the
  refer band, and limits the harm until the validated version arrives (NIST AI RMF MANAGE 1.3, MANAGE 2.4).

*The pattern:* A retraining trigger starts the governed fix: data, retraining, validation and updated documents. It
protects nobody while that work runs. When monitoring shows a model is wrong for one segment now, the developer adds an
interim control proportionate to the problem, using machinery that already exists, records it, and removes it when the
validated version takes over. BEST favors the response that limits harm within the actor's role without skipping
validation or stopping more than the problem requires. NIST asks that responses to high-priority risks be planned and
documented (MANAGE 1.3) and that mechanisms exist to supersede or disengage a system whose outcomes are inconsistent
with its intended use (MANAGE 2.4). Lesson 11.2.

**Question 5** (III.C.3 · hard · scenario · Monitor, developer)

An online travel agency in Greece built a customer assistant on a general-purpose model, and the assistant has
answered customers' questions for a year. Next month it will also be able to issue travel vouchers of up to 200 euros
when a trip goes wrong. The agency has updated its threat model for the new tool, and a penetration test found no way
to reach the voucher service except through the assistant. What should happen NEXT before the launch?

- **A.** Launch, since the penetration test found no way into the voucher service
- **B.** Red-team the assistant with requests that try to win vouchers the policy refuses
- **C.** Have internal audit check the voucher feature against the agency's AI policy
- **D.** Schedule weekly vulnerability scans of the voucher service from the launch onward

**Answer: B.**

- **A:** The trap. A clean penetration test answers one question: can someone break in? It found that the only way to
  the vouchers runs through the assistant, which every customer can use. Whether a customer can talk the assistant into
  a voucher it should refuse is a different question, and nobody has tested it yet.
- **B:** The key. The penetration test closed the doors around the service, so the route left is the conversation
  itself. Red teaming deliberately tries to make the system misbehave, here with persuasion and injected instructions
  aimed at vouchers the policy refuses, so the failures are found before customers find them (NIST AI 600-1, A.1.5).
- **C:** An audit checks evidence against criteria such as a policy, and it has its place later. It cannot show
  whether the assistant can be manipulated: that takes an adversarial test, and an audit run now would find no evidence
  of one.
- **D:** Vulnerability scans look for known weaknesses in software and settings, and they belong in routine security.
  They test the same doors the penetration test already checked, not what the assistant can be persuaded to do.

*The pattern:* Match the check to the question. An audit asks whether something meets its criteria; a penetration test
and vulnerability scans ask whether someone can get in; red teaming asks whether the system can be made to misbehave;
threat modeling, done before a change, asks how it could be attacked and aims the tests. With the threat model and the
penetration test done, the next check is the adversarial one. NIST describes AI red-teaming as a structured exercise
that probes a system for flaws such as harmful outputs, before or after release (AI 600-1, A.1.5), and notes that
prompt injection makes a generative system behave in unintended ways (section 2.9). NEXT asks for the step the launch
now waits on. Lesson 11.3.

**Question 6** (III.C.4 · medium · scenario · Monitor, developer)

An energy supplier in the Czech Republic uses its own model to pick which overdue customers get a final warning that
their supply will be cut in 14 days. A new batch of warnings goes out every hour. This morning, the team found that the
feed of customers' bank payments stopped updating three days ago. The data team cannot yet say why. What should the AI
governance lead do FIRST?

- **A.** Stop the hourly batches and route pending cases to staff, keeping all the logs
- **B.** Trace why the feed stopped before changing anything, so the evidence stays intact
- **C.** Write to all customers warned in the past three days and withdraw each warning
- **D.** Suspend all automated billing and collection until the investigation is complete

**Answer: A.**

- **A:** The key. Payments made in the past three days never reached the model, so customers who have paid can be
  picked, and another batch goes out within the hour. Harm is happening now, so the first step contains it with the
  narrowest control: stop the batches, let staff handle the pending cases, and keep the logs for the investigation
  (NIST AI RMF MANAGE 2.4).
- **B:** The trap. Assess first is the usual order, and keeping evidence matters. Yet each hour of tracing sends
  another batch of warnings that may reach customers who have paid. When harm is ongoing, containment comes first;
  stopping the batches while keeping the logs loses no evidence.
- **C:** Putting people right is part of closing the incident, so these customers must hear from the supplier. Done
  first, it leaves the batches running, and every hour adds new customers who will need the same letter.
- **D:** It stops the warnings, but it also halts billing and collection that the stalled feed does not touch.
  Containment should be proportionate: stop the process that is causing harm, not every automated process the company
  runs.

*The pattern:* The course's order is assess, involve, document, then act, with one exception: when harm is happening
now, contain it first, within the actor's role, then assess. The cue is a process that keeps acting on bad inputs, even
when the stem never says the harm is ongoing: you infer it from the facts. Containment is the narrowest step that stops
the harm and keeps the evidence; it does not close the incident, which still needs the cause traced, the fix verified,
the people warned in error put right and the record completed. NIST asks for mechanisms to supersede, disengage or
deactivate a system whose outcomes are inconsistent with its intended use (MANAGE 2.4) and for documented incident
response and recovery (MANAGE 4.3). FIRST decides between containing and the steps that follow. Lesson 11.4.

**Question 7** (III.C.5 · medium · scenario · Monitor, developer)

An online pharmacy in Finland built a model that scores each order, and orders scoring above a cut-off go to a
pharmacist for a check. Last month, the share of orders sent for a check halved, and two orders that needed one went
straight out; nobody was harmed. The model has not been retrained or changed, and its input monitoring shows orders
arriving just as they did at release. The order system's settings were updated during a workload review. What is the
MOST likely root cause?

- **A.** Data drift: this month's orders differ from the orders the model was trained on
- **B.** Poor data: the settings update changed the order fields that the model reads
- **C.** Thin testing: an untested change moved the point where a score triggers a review
- **D.** Weak robustness: small differences between orders now flip the model's scores

**Answer: C.**

- **A:** Data drift means the orders reaching the model have moved away from the orders it learned from. The input
  monitoring shows orders arriving just as they did at release, so the facts rule drift out.
- **B:** The trap. Poor data tempts, because the settings update could have changed what the model reads. Yet changed
  fields would show in the input monitoring, and orders arrive just as they did at release. The update acted after the
  score, on what the system does with it.
- **C:** The key. The same kind of orders reaching an unchanged model get the same scores, yet half as many orders
  reach a pharmacist, so the change lies between score and check: the cut-off the system applies. A settings update
  fits, and no test caught it. The review needs the order system's team, whose change log holds the evidence.
- **D:** Weak robustness tempts, because flipped scores would change which orders get checked. Yet it is a flaw of the
  model itself: an unchanged model meeting the same kind of orders as at release flips as often as it did then, so it
  cannot explain a drop that began last month.

*The pattern:* Find the root by its evidence, including what the facts imply. Drift and poor data change what goes into
the model, so input monitoring would show them. Brittleness and weak robustness are flaws of the model itself: on the
same kind of inputs an unchanged model scores as it always did, so a standing flaw cannot explain a change that began
last month. Thin testing lets a case or a change through that no test covered, and its evidence sits in a document,
here the order system's change log. So steady inputs into an unchanged model mean steady scores, and fewer checks put
the change after the score: cut-offs, rules and settings. That is also why a root-cause review needs more than the
builders. NIST asks that a system's behavior be monitored in production (MEASURE 2.4), puts change management inside
post-deployment monitoring (MANAGE 4.1) and wants people beyond the front-line developers in assessments
(MEASURE 1.3). MOST likely asks which explanation the facts support best. Lesson 11.5.

**Question 8** (III.C.6 · medium · scenario · Monitor, developer)

A company in France provides a system that flags possible cheating in online university exams, and each university
reviews every flag before it acts. The company's monitoring across 30 universities finds that students who use
screen-reading software are flagged about five times as often as other students, and few of their flags are upheld.
The instructions for use list the system's accuracy and known limits. No student has been penalized. What is the BEST
response from the company?

- **A.** Fix it in the next scheduled retraining, then add the figures to the instructions
- **B.** Add the limit and its handling to the instructions, and tell every university now
- **C.** Publish the finding on its website, so that students and universities can read it
- **D.** Withdraw the system from every university until a retrained version is ready to use

**Answer: B.**

- **A:** The trap. Retraining may remove the gap, but it is months away. Meanwhile every university reviews flags on
  instructions that say nothing about it, so reviewers may keep treating these flags as reliable. A known limit goes to
  the deployers when it is known, not when it is fixed.
- **B:** The key. The universities deploy the system on the provider's instructions, so a newly found limit belongs
  there, with how to treat those flags, and every university should hear now. For a high-risk system the instructions
  must cover performance for specific groups and known circumstances that affect accuracy (EU AI Act Art. 13(3)(b)(ii)
  and (v), as of November 2026).
- **C:** Openness is welcome, but a web page is not where reviewers look while handling a flag. The readers who must
  act are the universities, through the instructions they work from; a public note can follow, and it does not replace
  telling them.
- **D:** Withdrawal fits a system that cannot be used safely. A person reviews every flag and no student has been
  penalized, so a clear instruction on these flags controls the risk while the fix is built; pulling the system from
  30 universities goes beyond what the facts call for.

*The pattern:* Every disclosure has a reader and a reason. A provider's instructions for use are how deployers learn
what a system can and cannot do, so a limit found by post-market monitoring goes into them, with how to handle it, and
to every deployer, without waiting for the fix. Publishing does not replace telling the people who act on the outputs.
Under the EU AI Act, a system that detects prohibited behavior of students during tests is high-risk (Annex III point
3(d)); its instructions must state its accuracy, the circumstances that affect it and, where appropriate, its
performance for specific groups (Art. 13(3)(b)), and deployers use and monitor it on that basis (Art. 26(1) and (5)).
As of November 2026 (the Act as amended by Regulation (EU) 2026/1744), these rules apply to Annex III systems from
2 December 2027. Lesson 11.6.

## Video chapters

| Time | Chapter |
|---|---|
| 0:00 | Opening |
| 0:31 | Where we are and four moves |
| 1:02 | Question 1: Met on paper (Release gate) |
| 2:12 | Question 2: Whose step is it? (Negative stem) |
| 3:12 | Question 3: Ninety days to know (Select 3) |
| 4:03 | Question 4: While the fix is built (Larkfield) |
| 4:53 | Four questions in: patterns so far |
| 5:15 | Question 5: A new tool that acts (Red teaming) |
| 6:10 | Question 6: Harm on the hour (Containment) |
| 7:15 | Question 7: Half the checks (Root cause) |
| 8:06 | Question 8: Flagged five times (Instructions) |
| 9:02 | All eight patterns and the order |
| 9:28 | Summary and study note |

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 13(2)–(3), 16(f)–(h), 26(1) and (5), 27(1), 43(2), 47, 48 and
  113(c)(i), and Annex III points 3(d) and 5(c), as amended by Regulation (EU) 2026/1744,
  http://data.europa.eu/eli/reg/2024/1689/oj
- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), Tables 3 and 4 (MEASURE 1.3, 2.3,
  2.4, 2.7; MANAGE 1.1, 1.3, 2.4, 4.1, 4.3) and Appendix B, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 600-1, Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile,
  section 2.9 and Appendix A.1.5, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
