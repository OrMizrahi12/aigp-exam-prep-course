# Lesson 3.11 · Clinic: program questions and a first case-study set

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Eight exam-style questions written for this course, on Section 3: building the AI governance program
(Domain I, competencies I.B and I.C). Four are single questions set at four different organizations. The other four
share one story, Larkfield Financial's first three months, which is the course's fictional company: your first
case-study set. Each question is worked with the same four moves, and every option, right or wrong, is explained
below.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Idea and stage | Which idea is being tested? Where is the system on the life cycle, if the story places it? | Options that answer a different idea, or the right step at the wrong stage |
| 2 · Seat | Who is acting, on whose system? | Actions outside the actor's role (a deployer retraining a vendor's model, audit deciding) |
| 3 · Qualifier | Which capitalized word decides between good options: FIRST, BEST, MOST, EXCEPT, Select 3? | Good steps in the wrong order; the right idea at the wrong strength |
| 4 · Eliminate | Which misconception is each wrong option built on? | Each wrong option, one reason at a time |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop or roll back, within your role),
and then the order resumes with assessing. Case question 1 is that exception.

## The patterns this clinic practises

| Pattern | Questions |
|---|---|
| Mix the people: involve the right functions and the affected people's voices before a decision is fixed | 1 |
| Read every dial: size is one of six factors, a low-risk use can be lean in a large organization, and no factor turns governance off | 2 |
| Problems flow back up: information flows down the chain, and a developer needs feedback from real use | 3 |
| Find what AI adds: each markup names new data, assets, attacks or uses; a blanket clause changes nothing | 4 |
| Turn a negative stem around: find the options that belong, and the one left over is the answer | 4 |
| Something in use skipped the gate: contain it, then put it through the gate | Case 1 |
| Keep the checker out of the decision: internal audit attends without a vote | Case 2 |
| Put depth where a knowledge gap meets a decision about people now; the loudest fact is often the trap | Case 3 |
| In a select-N item, test each option against what can exist at that stage | Case 4 |
| In a case set, find the fact each question uses and set aside the facts that decide nothing | Case 1–4 |

## Key terms

- **Qualifier:** the word in a question stem that decides which defensible option is the answer, such as FIRST,
  BEST, MOST, PRIMARY or LEAST.
- **Negative stem:** a question whose stem asks for the option that does not fit, using a word such as NOT, EXCEPT or
  LEAST.
- **Select-N item:** a multiple-choice question that states how many options to choose (for example, "Select 3") and
  gives credit only when exactly the correct set is chosen.
- **Case-study set:** a group of questions that share one longer scenario, each testing a different point.
- **Governance-ideal answer:** the option an exam keys when several are defensible: the one that follows governance
  order (assess, involve the right people, document, then act) within the actor's role, unless harm is occurring now
  and must first be contained.
- **Proportionate governance:** AI governance whose depth and formality match the organization (its size, maturity,
  industry, products and services, objectives and risk tolerance) and the risks of each system, while meeting every
  legal duty that applies.

## The trap

Two traps run through Section 3's questions. The first is the loudest fact in the story: a large headcount, an
incident everyone remembers, a builder who knows the model best. It pulls you toward an option that answers that
fact while another fact, quieter, decides the question. The second is "more of the same": a second team of the same
experts, more testing on the same data, a sentence saying a policy also covers AI. Each sounds thorough and changes
nothing that matters here.

## The four single questions

**Question 1** (cross-functional collaboration · medium · scenario)

A public employment agency is building a model that suggests which job seekers should get intensive coaching. The
whole project team comes from its analytics unit: six data scientists with similar training. Next week they plan to
set the model's fairness measures and decide where caseworkers can overrule it. Which step would BEST strengthen these
design decisions?

- **A.** Add caseworkers, legal, privacy and job seekers' representatives before they decide
- **B.** Have a second analytics team recheck the fairness measures before they are final
- **C.** Set the fairness measures after training, once real results show what matters
- **D.** Have an outside firm certify the model as fair once the agency is using it

**Answer: A.**

- **A:** Correct. Fairness measures and override points need mixed expertise and diverse views: caseworkers know
  where the model meets people, legal and privacy see the duties, and job seekers' representatives notice harms the
  builders may miss. Involving them before the measures are fixed is the BEST step.
- **B:** A second analytics team is a real check, but it brings the same discipline and training as the first, so it
  shares the same blind spots. More of one expertise does not make the decision cross-functional.
- **C:** Fairness measures belong to the Design stage, before training, while they are cheap to change. Setting them
  after results come in lets the results choose the measure, so this acts at the wrong stage.
- **D:** A certificate after the model is in use comes at the Monitor stage, too late to shape these decisions, and
  relying on one outside check alone is blind reliance.

*The pattern:* AI risk crosses professions, so governance mixes them: a team drawn from one discipline sees only its
slice, and a team that differs in background and expertise says its assumptions out loud. The cue is a design
decision about people that builders are about to take alone. The qualifier BEST asks for the most complete governance
response at this stage: involve the right functions and the affected people's representatives before the decision is
fixed. A recheck by the same discipline, a decision moved after training or a certificate after launch each leaves
the gap open. Lesson 3.2.

**Question 2** (tailoring governance · medium · scenario)

A logistics group with 30,000 staff in 12 EU countries uses AI in two places: a model that forecasts parcel volumes at
each depot, and a tool that suggests warehouse shelf layouts. Neither uses personal data or makes decisions about
people. Its board asks for AI governance that fits, and a consultant proposes a large bank's full structure: three
committees, independent validation of every model and a quarterly board report on each system. What is the BEST
approach for the group?

- **A.** Adopt the bank's full structure, since a group of 30,000 staff needs that scale
- **B.** Wait to build AI governance until it uses AI that makes decisions about people
- **C.** Fit governance to its two low-risk uses, and let intake deepen it for riskier ones
- **D.** Copy the program of a rival logistics group of similar size in the same markets

**Answer: C.**

- **A:** Size is one of six factors. It points to a layered program, but the products factor is lean here: two
  low-risk uses that touch no personal data and decide nothing about people. Reading one factor as the whole answer
  builds committees with little to govern.
- **B:** Proportionate governance never drops to nothing. Even low-risk uses need an owner, an inventory entry and a
  basic policy, and waiting leaves no gate in place when the first riskier use is proposed.
- **C:** Correct. Governance fits the organization and the risk of each use: today's two uses are low-risk, so a lean
  structure fits now, and intake gives any riskier use the depth it needs when it is proposed. It reads every factor,
  which makes it the BEST approach.
- **D:** Copying a rival matches two inherited factors, size and industry, but leaves out the ones the group sets
  itself: its products and services, its objectives and its risk tolerance. Another company's program fits that
  company.

*The pattern:* AI governance is proportionate to the organization and to the risk of each AI use. Six factors set how
formal a program gets: size, maturity and industry are inherited; products and services, objectives and risk
tolerance are chosen, and each moves on its own. The cue is a scenario that makes one factor loud (here, size) while
another (what the AI does, and to whom) points the other way. The qualifier BEST asks for the approach that reads
every factor: lean now for low-risk uses, with intake that adds depth when a riskier use appears. No factor ever
turns governance off. Lesson 3.4.

**Question 3** (developers, providers, deployers and users · hard · scenario · Monitor stage, developer's seat)

A software company builds a model that sorts incoming patient messages by urgency and sells it, under its own name,
to 40 clinics. Their nurses use the ranking to decide which messages to answer first. The company tests every release
on its own data, but it has no view of how the ranking performs inside the clinics. Which step would BEST give the
company what it needs?

- **A.** Retest every release on a larger set of its own messages before shipping it
- **B.** Agree with each clinic how to report problems and share results from real use
- **C.** Let each clinic adjust the model's settings to fit its own patients and nurses
- **D.** Write fuller instructions for use, so each clinic applies the model as intended

**Answer: B.**

- **A:** More testing on the company's own data sounds thorough, yet it still shows nothing about how the ranking
  performs in the clinics, with their patients and their nurses. The gap in the stem is real use, which its own test
  set cannot supply.
- **B:** Correct. A developer cannot see every context of use, so it needs feedback from its deployers: problems
  reported back and results from real use. Agreeing that path with each clinic gives the company what it lacks, which
  makes it the BEST step.
- **C:** Changing the model's settings is the developer's work. Spreading it across 40 deployers creates 40 versions
  nobody tested and still sends nothing back to the company.
- **D:** Instructions for use are what a developer owes its deployers, and they flow down the chain. The gap here runs
  the other way: the company needs information to flow back up from use.

*The pattern:* Each role in an AI system's chain owes, gains and needs something. Information flows down: test
results become documentation and instructions for use. Problems flow back up: users report, deployers check their
own use and tell the provider, and the developer fixes the system and warns everyone downstream. The cue is a
developer that cannot see real use. The qualifier BEST asks for the step that meets that need: a feedback path from
each deployer. A developer's work continues after release, at the Monitor stage, where it watches its system across
all its customers. Lesson 3.5.

**Question 4** (updating existing policies · hard · scenario, negative stem)

An online travel agency is adding a generative AI assistant that drafts trip plans for customers, using the agency's
licensed guidebooks as its reference. Before launch, the owners of four existing policies mark them up for AI. Each
markup below addresses something that AI changes EXCEPT:

- **A.** Privacy: what the assistant infers about a customer counts as personal data
- **B.** Security: prompts and logs become assets, and testing covers prompt injection
- **C.** Intellectual property: guidebook licenses must cover their use by the assistant
- **D.** Data governance: an opening line states the policy also applies to AI

**Answer: D.**

- **A:** Belongs. A model can infer things about a customer that nobody entered, and those inferences are personal
  data too, so the privacy policy must say so. That is something AI adds.
- **B:** Belongs. Prompts and chat logs are new assets that can be stolen or changed, and prompt injection is an
  attack only AI invites, so the security policy gains both.
- **C:** Belongs. Licenses written for staff reading the guidebooks may not cover a model drawing on them to write
  plans, so the intellectual property policy has to check that use.
- **D:** Correct, as the exception. Existing policies already apply to AI, because AI runs on the same data and
  systems. A sentence saying so names no new data, asset, attack or output, so it fixes no gap, which is why it is the
  EXCEPT answer.

*The pattern:* Updating existing policies for AI starts with a gap analysis: each policy, with its owner, set beside
what AI adds, such as new data (inferences about people), new assets (models, prompts, logs), new attacks (prompt
injection) and new uses of licensed material. Each change goes into the policy its owner enforces. A negative stem is
turned around: find the three markups that answer something AI adds, and the one left over is the answer. A blanket
statement that a policy covers AI changes nothing, because the policy already applied. Lesson 3.8.

## The case-study set: Larkfield Financial, Months 1–3

Read the story once, then answer the four questions. Each question uses a different part of it, and one or two
details decide nothing.

> Larkfield Financial (fictional) is a lender and insurer with its head office in Dublin, 1,380 staff and customers
> in the EU, the United States and South Korea.
>
> Month 1. The board's risk committee approves an AI governance charter, and Noor Haddad joins as Head of AI
> Governance. An inventory of AI systems starts. In week 3, a contact-center agent pastes a customer's name and
> arrears into a public AI chat tool.
>
> Month 2. The inventory is complete. It lists the in-house credit model, which scores every loan application and
> refers borderline ones to 85 underwriters, and an identity check bought from a vendor. It also finds that HR has
> been trialing a vendor's hiring screener on Dublin job applicants, under click-through terms nobody reviewed.
>
> The AI Governance Committee's charter is drafted, with members from privacy, legal, security, data science, model
> validation and the business. One draft gives the Head of Internal Audit a vote, so that assurance is built into
> every approval.
>
> Larkfield also launches its AI literacy program: short awareness for all staff, including what never goes into a
> public AI tool, and training by role. For now, the budget covers one deep, role-based course.
>
> Month 3. Larkfield issues its AI policy set, including a use-case intake standard and a third-party AI standard.
> Callum Reyes, product owner for a planned customer assistant built on a vendor's general-purpose model, prepares
> its intake record for the committee.

**Which facts each question uses.** Case question 1: the screener trial (Month 2). Case question 2: the draft charter's
vote for internal audit (Month 2). Case question 3: the budget for one deep course, with the Month 1 incident as the
tempting fact. Case question 4: the intake record (Month 3). The head office in Dublin and the Korean customers decide
nothing.

**Case question 1** (third-party risk · hard · case set · Decide stage, deployer's seat)

In Month 2, the inventory finds HR's trial of the hiring screener on Dublin job applicants. What should Larkfield do
FIRST?

- **A.** Let the trial run while procurement negotiates AI terms, since recruiters decide
- **B.** Get the vendor's written word that the screener is fair, then let the trial go on
- **C.** Pause the trial and send the screener through intake and vendor due diligence
- **D.** End the trial and bar HR from using any AI tool in hiring from now on

**Answer: C.**

- **A:** Recruiters having the final say does not make an unassessed ranking safe: the tool keeps ranking real
  applicants, on terms nobody reviewed, while procurement negotiates. It lets use continue before anyone has assessed
  it.
- **B:** A vendor's written word is blind reliance. It is no assessment of the screener, its data or its testing, and
  the trial keeps running in the meantime.
- **C:** Correct. A tool in use that skipped every gate is contained first, then put through the gate: pause the
  trial, then run intake and vendor due diligence before any further use. That is what Larkfield did in Month 3, and
  it is the FIRST step.
- **D:** A permanent ban decides before anyone has assessed the tool, and it shuts out hiring tools that could pass a
  proper review. It is an extreme response the facts do not call for.

*The pattern:* Third-party AI arrives through side doors: a free tool, a click-through license, a trial. A third-party
AI standard sends every AI tool, model or feature through intake and vendor due diligence before use. When the
inventory finds a tool already in use that skipped that gate and is affecting people now (here, ranking real job
applicants), the governance order has its exception: contain first, then assess. The qualifier FIRST therefore asks
for the pause, followed by the gate. Carrying on, trusting the vendor's word or banning AI outright each skips the
assessment. Lesson 3.9.

**Case question 2** (roles and responsibilities · medium · case set)

In Month 2, one draft of the committee's charter gives the Head of Internal Audit a vote, so that assurance is built
into every approval. What is the BEST role for internal audit on the committee?

- **A.** An observer without a vote, free to audit the committee's work later
- **B.** A voting member, so that assurance is part of every approval it makes
- **C.** A co-chair beside the Head of AI Governance, so the board sees each decision
- **D.** The member who signs off each approval after the others have voted

**Answer: A.**

- **A:** Correct. Internal audit, the third line, gives the board independent assurance. Attending without a vote
  keeps it informed and leaves it free to audit the committee's decisions later, which is the BEST role. Larkfield's
  Head of Internal Audit turned the vote down for this reason.
- **B:** A vote puts audit inside the decisions it must later check, and an audit of its own decisions proves
  nothing. Assurance comes from independence, which a vote takes away.
- **C:** Co-chairing makes audit run the committee it has to audit. The board gets its independent view from audit's
  own reports, which a co-chair could no longer give.
- **D:** Signing off each approval turns audit into the final decider, a management role. It would then be checking
  its own sign-offs, which removes its independence.

*The pattern:* Roles in AI governance follow the three lines: the business owns its systems' risks; specialist
functions such as AI governance, legal, privacy and security set rules, advise and challenge; internal audit gives
the board independent assurance. Audit may attend a committee to stay informed, but a vote, a chair or a sign-off
would make it audit its own decisions. The cue is any option that gives the checker a seat in the decision. The
qualifier BEST asks for the role that keeps assurance independent. Lesson 3.1.

**Case question 3** (training and awareness · hard · case set)

In Month 2, the literacy budget covers one deep, role-based course. Whose course would do the MOST to protect the
people Larkfield's AI systems affect today?

- **A.** The contact-center agents, since one of them put customer data in a public tool
- **B.** The 85 underwriters, who decide the loan applications the credit model refers
- **C.** The data scientists, who build the credit model and need the deepest knowledge
- **D.** The board, which approves the risk appetite and oversees the whole program

**Answer: B.**

- **A:** The agents tempt because the Month 1 incident is the loudest fact, but the all-staff awareness already covers
  what never goes into a public AI tool. A deep course for them protects fewer people today than one for the people
  deciding applications.
- **B:** Correct. The underwriters decide every application the credit model refers, so they are the human check on a
  system scoring people now. A deep course on what the score means and on automation bias protects applicants the
  MOST.
- **C:** Builders need the deepest technical knowledge, and they already have the most of it. A deep course for them
  closes a smaller gap and protects fewer people today than training those who decide referred applications.
- **D:** The board needs enough knowledge to question claims and oversee the risk appetite, which a shorter session
  gives. Its decisions shape the program, but they decide no applicant's loan today.

*The pattern:* A training and awareness program sets what each audience must know, by role: awareness for everyone,
short and repeated, and deeper training for the roles that build, approve, oversee or use AI. When resources are
limited, depth goes first where a knowledge gap meets a decision about people now. The cue is a fixed budget and a
human check on a system already in use. The qualifier MOST asks which course protects the most people today; the
loudest fact in the story, an incident the awareness already covers, is the trap. Lesson 3.3.

**Case question 4** (policies across the life cycle · hard · case set, select 3)

In Month 3, Callum Reyes prepares the customer assistant's intake record for the committee. Which THREE belong in it
under the use-case intake standard? Select 3.

- **A.** The people the assistant would affect and the markets where it would run
- **B.** The bias and accuracy results from the assistant's tests before release
- **C.** Whether an option without AI, such as clearer help pages, would meet the need
- **D.** A first risk tier, with a screen of the laws that could classify it
- **E.** The terms agreed with the model's vendor on data use, audit and notice

**Answer: A, C and D.**

- **A:** Correct. Intake describes the use case: its purpose, its users, the people it affects, its data and its
  markets. Without the people and the markets, no tier or legal screen can be set.
- **B:** Bias and accuracy results come from the Test stage, after the system is built. At intake no tested assistant
  exists yet, so these results cannot belong in the record.
- **C:** Correct. Intake asks whether AI is the right tool at all, against alternatives without it, such as clearer
  help pages. A need that a simpler option meets may not need AI.
- **D:** Correct. Intake gives a first risk tier with a screen of the laws that could apply, because the tier decides
  who approves the use and how deep every later review goes.
- **E:** Terms with the model's vendor come later, once the use case is approved, the vendor is chosen and the
  third-party standard's due diligence is done. They follow intake.

*The pattern:* The use-case intake standard locks onto the start of the life cycle: every new AI use passes it before
anyone builds or buys. Its record says what the use case is (purpose, users, people affected, data, markets), whether
AI is the right tool against alternatives without it, and a first risk tier with a legal screen; then a named body
decides. In a select-N item, test each option against what can exist at that stage: test results and agreed vendor
terms come later, so they cannot be part of intake. There is no partial credit. Lesson 3.6.

## Section 3 on the course map

Domain I now holds the governance program itself: roles and owners, the committee and its operating model, training
by audience, tailoring, the chain of roles, policies across the life cycle, existing policies updated for AI, and
third parties.

## Primary sources

- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Table 1 (GOVERN 1.2, 1.3, 1.6, 2.2, 3.1, 5.1,
  6.1), Table 2 (MAP 1.1, 1.2, 1.4, 1.5, 3.4, 3.5, 4.1), Table 3 (MEASURE 3.3), Table 4 (MANAGE 1.1, 4.1),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- The Institute of Internal Auditors, Three Lines Model: Assurance and Advice in Support of Effective Governance
  (Statement of Position, 2026),
  https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
