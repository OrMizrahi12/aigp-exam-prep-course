# Lesson 3.10 · Case build: Larkfield's governance program on one page

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Eight good parts make a governance program only when each part feeds the next. A part with no
connection to the next is paperwork. Build the parts in the course's order (**assess, involve, document, then act**),
check the **threads** between them, and test the whole page with a **walkthrough**: follow one real use case across it
and see that every part hands it on.

## Larkfield's program on one page

Larkfield Financial (fictional) built its program in Months 1–3, in this order.

| Step | Part | When | What Larkfield has | Lesson |
|---|---|---|---|---|
| Assess | **Mandate** | Month 1 | An AI governance charter approved by the Board Risk Committee; Adaeze Nwankwo (chief risk officer) sponsors; Noor Haddad heads AI governance | 3.1 |
| Assess | **Inventory** | Months 1–2 | Four AI systems (credit model, hiring screener, customer assistant, identity check) and three other entries, each with an owner, Larkfield's role and a risk tier; a screener trial nobody had approved was found | 3.7 |
| Assess | **Risk appetite and tailoring** | Month 2 | A board-approved risk appetite (none for unlawful discrimination); six dials set how formal each part gets; one group baseline, with each market adding what its own law requires | 3.4 |
| Involve | **Roles** | Month 2 | A responsibility matrix: one accountable owner per decision, across the three lines | 3.1 |
| Involve | **Operating model** | Month 2 | Federated (hub and spoke): Noor's central office of four, an AI champion in each business line | 3.2 |
| Involve | **Committee** | Month 2 | An AI Governance Committee with written decision rights: it sets each system's tier, approves Tier 2 and Tier 3, and only recommends on Tier 1 (the Executive Risk Committee decides) | 3.2 |
| Document | **Policy set** | Month 3 | The AI policy and its life-cycle standards (intake, risk management, data acquisition, third-party AI, incident), the acceptable-use policy, and four existing policies updated for AI (privacy, security, data governance, intellectual property) | 3.6, 3.7, 3.8, 3.9 |
| Act | **Training** | Months 2–3 | Five audiences (board, executives, builders, frontline users, all staff); from Month 3 the all-staff module carries the acceptable-use policy | 3.3 |

## The three threads

| Thread | Runs from → to | What breaks without it |
|---|---|---|
| 1 | **Inventory → tier → decider.** Every entry carries a tier; the tier says who approves the system and how deep its review goes | Systems reach the committee by chance, or skip it |
| 2 | **Policy → a named seat.** Each standard names who decides at its stage, and that name matches the committee's decision rights and the responsibility matrix | The policy points at nobody |
| 3 | **Champions → inventory and awareness.** Champions keep their line's inventory entries current and repeat the awareness messages | A hub of four cannot reach 1,380 people |

**As of November 2026**, the NIST AI Risk Management Framework 1.0 asks for the same parts in its Govern function:
policies (GOVERN 1), a mechanism to inventory AI systems (GOVERN 1.6), documented roles (GOVERN 2.1), training (GOVERN
2.2), executive responsibility (GOVERN 2.3) and policies for third-party risk (GOVERN 6.1). NIST has announced a
revision of the framework; version 1.0 is the current one.

## The walkthrough: the customer assistant

| Part crossed | What happened |
|---|---|
| Inventory | The assistant's entry already named Callum Reyes as its owner |
| Policy set (intake standard) | Callum submitted it through intake in Month 3; intake rated it Tier 2 |
| Committee | Tier 2 sits within the committee's own decision rights, so the committee approves it |
| Policy set (risk management) | Its risks went into the risk register, each with a named owner |
| Policy set (third-party standard) | In Month 4 the model provider received a vendor questionnaire |
| Training | The contact-center agents who take its handovers were already trained |

Compare the hiring screener's trial, found by the inventory in Month 2: it had crossed none of the parts, so it was
paused and procured properly.

## The exam angle and the trap

These indicators show you a program with every part in place and one broken thread. The wrong options add more of a
part; the key repairs the connection.

| Wrong pull | Why it fails |
|---|---|
| More meetings (send every system to the committee) | Rebuilds the queue and still routes nothing by risk |
| More policy (a broader charter clause) | A mandate tells nobody which system goes where |
| More central control (audit or the center approves) | Puts the checker in the owner's seat, or creates one bottleneck |
| Proof on paper (every document signed) | Shows each part exists, not that the parts connect |

## Key terms

- **AI governance charter:** the document, approved by the board or top management, that establishes an organization's
  AI governance program: its purpose, scope, authority, leadership and reporting lines.
- **Decision rights:** the decisions a person or body is authorized to take itself, as opposed to those it may only
  review, recommend or escalate to a higher body.
- **AI champion:** a named person in a business unit who runs that unit's first-line AI governance work under the
  central policy, such as intake, inventory entries and routine checks, and is the hub's contact there.
- **Walkthrough:** tracing one real case through every step of a process or program, to check that each step happens as
  documented and hands the case on to the next.

## The question from the lesson

**Question 1.** A health insurer set up its AI governance program in three months: a board-approved charter, an AI
governance committee, an AI champion in each business unit, an inventory listing 14 AI systems and a full set of AI
policies. Its first internal review finds that the committee spent its meetings on low-risk tools that teams chose to
bring to it, while a model that ranks claims for payment went into use on one manager's approval. Which change would
BEST address the cause of both findings?

- A. Have the committee review all 14 systems in full at each of its monthly meetings
- B. Add a charter clause saying the committee oversees every AI risk at the insurer
- C. Give each inventory entry a risk tier that sets its approver and review depth
- D. Have internal audit approve the claims-triage model before anyone uses it again

**Answer: C.** Correct. Both findings share one cause: nothing routes systems by risk. With a tier on each inventory
entry, the tier decides who approves the system and how deep its review goes, so low-risk tools stay with their owners
and the claims model must reach the committee. It repairs the thread from inventory to decider.
- **A:** Reviewing all 14 systems in full at every meeting feels thorough, but it rebuilds the queue the review found
  and still gives no rule for which systems need the committee and how deeply. Low-risk tools would keep crowding out
  risky ones, so the cause of both findings stays in place.
- **B:** The committee's mandate is not what is missing: the charter already exists. Writing a broader clause tells
  nobody which system goes to which decider, so teams would still choose what to bring and a risky model could still go
  into use on one sign-off.
- **D:** Stopping one model treats a symptom and leaves the next risky system free to slip through. It also puts
  internal audit, whose job is to check the program independently, in the approver's seat, which weakens the
  separation between those who own risk and those who check it.

## Pause and answer

**Question 2.** In Month 3, Larkfield Financial issues its acceptable-use policy for AI to all 1,380 employees. Among
its rules, customer data never goes into a public AI tool, and staff check AI output before they use it. Larkfield runs
a federated model with an AI champion in each business line, and an all-staff AI awareness module has run since Month
2. Which step would BEST make the new policy stick?

- A. Email the policy to all staff and post it on the intranet's policy page
- B. Teach it in the all-staff module that champions repeat, and track who completes it
- C. Have each employee sign the policy once, on joining or at their next review
- D. Block public AI tools on company devices, so the policy needs no training

**Answer: B.** Correct. Policies stick when training carries them. The all-staff module already reaches every
employee, the champions in each business line repeat its messages, and tracking completion shows who has not yet been
reached. NIST asks for training consistent with related policies (GOVERN 2.2).
- **A:** Sending the policy out and posting it makes it available, which is needed, but nobody checks that staff read
  or understood it. Availability alone rarely changes behavior, and Larkfield already has an awareness channel built
  for this.
- **C:** One signature records that a person saw the policy at a single moment; it teaches none of the rules and fades
  as tools and uses change. Attestation can support training, but on its own it does not make a policy stick.
- **D:** Blocking public tools on company devices enforces one rule, and only on those devices. Checking outputs, not
  using personal accounts, disclosing AI help and reporting near misses all still depend on people knowing the rules.

**Question 3.** A logistics company's new head of AI governance has spent four months building its program: a
board-approved charter, a committee with written decision rights, an AI inventory, life-cycle policies and role-based
training. Each part was drafted by a different team. She is about to tell the board that the program is in place.
Which check would BEST show that its parts work together?

- A. Confirm that every document in the program has been approved, signed and dated
- B. Ask each business unit's AI champion to confirm that the unit follows the policies
- C. Compare the program with a peer company's and add any part that it is missing
- D. Trace one recent AI use case from intake through its approval, records and training

**Answer: D.** Correct. Tracing one real use case from intake through approval, its records and training is a
walkthrough: it shows each part handing the case on to the next, or where it stops. Parts drafted by different teams
are most likely to fail at the joins, and a walkthrough tests exactly those.
- **A:** Checking that every document is approved, signed and dated proves that each part exists on paper. It says
  nothing about whether the inventory feeds the tiers, the tiers reach the committee, or the policies name the seats
  the committee holds.
- **B:** Asking each unit's champion to confirm compliance relies on the people whose work is being checked to vouch
  for it. Self-attestation can be one input, but it cannot show how a real case moved between parts drafted by
  different teams.
- **C:** Benchmarking against a peer may reveal a missing part, but this program already has every part. Adding more
  parts tests no connection between the ones built by different teams, which is where this program is most likely to
  fail.

## Your own page

The template in this folder (`03-10-one-page-program-template.md`) has the same eight parts, three threads and a
walkthrough table, blank, to fill in for your own organization or for a practice case.

## Primary sources

- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Table 1, Govern function (GOVERN 1.3, 1.5, 1.6,
  2.1, 2.2, 2.3, 6.1), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI Risk Management Framework page (status of the announced revision),
  https://www.nist.gov/itl/ai-risk-management-framework
