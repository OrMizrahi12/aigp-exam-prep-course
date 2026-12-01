# Lesson 14.6 · Rapid review: Domain I on one map

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Exam blueprint, EU AI Act and NIST facts checked 28 November 2026.*

The questions below are original exam-style questions written for this course. Larkfield Financial is the course's
fictional company.

## Domain I on one map

Domain I, the foundations, carries 16–20 of the exam's scored questions: I.A 4–6, I.B 5–7, I.C 6–8 (Body of Knowledge
v2.1, effective 2 February 2026, checked 28 November 2026). Read the map column by column. If a line below feels
shaky, go back to the lesson in the last column.

**Column 1 · I.A What AI is, and why govern it**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| I.A.1 | Definitions and types of AI | An AI system infers how to produce its outputs; rules that people wrote in full stay ordinary software | Month 2: the inventory rules the fraud rules engine out of scope | 2.1–2.5 |
| I.A.2 | Risks and harms | Sort each harm by who bears it (a person, a group, the organization, society), then name the risk behind it: misalignment, ethics and bias, or complexity and scale | Month 6: testing finds applicants aged 60 and over approved at 76 % of the others' rate, a group harm | 2.8, 2.9 |
| I.A.3 | Characteristics that call for governance | Seven traits (complexity, opacity, autonomy, speed and scale, potential for harm or misuse, data dependency, probabilistic output) each need a control of their own; data dependency lets a model slip with no code change | Month 2: a trigger on the incoming data is added to the code-change trigger | 2.7 |
| I.A.4 | Principles of responsible AI | Six principles (fairness, safety and reliability, privacy and security, transparency and explainability, accountability, human-centricity), each a test you run with evidence; when two collide, assess, involve, document, then act | Month 4: birth dates kept only for the age check and fairness testing, stored apart, never a model input | 2.10, 2.11 |

**Column 2 · I.B Who governs, and how**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| I.B.1 | Roles and responsibilities | The first line owns a system's risk, the second sets rules and challenges, internal audit stays independent; one person is accountable per decision | Month 2: Luca, who owns lending, is accountable for the credit model | 3.1 |
| I.B.2 | Cross-functional collaboration | AI fails across professions, so mixed expertise and perspectives decide together, through an operating model and a chartered committee | Month 2: a hybrid (hub and spoke) model; the committee approves only the lower tiers | 3.2 |
| I.B.3 | Training and awareness | Depth by role (terminology, strategy, governance), awareness for everyone; as of November 2026 the EU AI Act asks providers and deployers to support their staff's AI literacy | Month 2: the one deep course goes to the 85 underwriters, who decide the loans the model refers | 3.3 |
| I.B.4 | Tailoring governance | Six dials (size, maturity, industry, products and services, objectives, risk tolerance), each set on its own, so size never decides alone | Month 2: one group baseline, with local additions per market | 3.4 |
| I.B.5 | Developers, providers, deployers and users | Each seat owes what it controls; information flows down the chain, problems flow back up; one company can hold two seats | Month 7: version 4 of the credit model reaches Larkfield's own underwriters with instructions for use | 3.5 |

**Column 3 · I.C Policies for the life cycle** (the largest share of Domain I)

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| I.C.1 | Policies across the life cycle | A policy locks onto each stage, from use-case intake to incident management; risk management runs under all ten; the AI inventory comes first | Month 2: the inventory finds a CV-screener trial nobody approved | 3.6, 3.7 (2.6) |
| I.C.2 | Updating existing policies | A gap analysis of privacy, security, data governance and intellectual property policies; each new rule goes into the policy its owner enforces, and the AI policy points to it | Month 1: a customer's arrears pasted into a public chat tool trigger the privacy policy's update | 3.8 |
| I.C.3 | Third-party risk | A policy, an assessment and a contract term for each risk (procurement, supply chain, people, acceptable use), free tools included | Month 5: the screener's contract gains an audit right and notice of model changes | 3.9 |

Every pin falls in Larkfield's first seven months: Domain I is the groundwork the rest of the story stands on.

## The trap, and how to beat it

A stem rarely names its indicator. **Place the stem on the map first, then use that part's one line.** The wrong
options are often true lines from a neighboring part of the map, which is why every option can sound right: in
question 2 below, three options describe real characteristics of the model, and only one matches what the stem adds.

The order assess, involve, document, then act has one exception: when harm is happening now, contain it first (within
your role), then assess.

## Key terms

| Term | Definition |
|---|---|
| Competency | A broad area of knowledge within a domain of the Body of Knowledge. Domain I has three: I.A, I.B, I.C |
| Performance indicator | One specific task or ability within a competency that exam questions are written to assess. Domain I has 12 |
| AI literacy | The skills, knowledge and understanding that let people who build, use or are affected by AI make informed decisions about it and see its risks |

## The lesson's three questions

### Question 1 · the opening question (scenario, qualifier BEST) · I.B.4

A large retail bank has run model risk management for ten years: an inventory of its credit models, independent
validation, and a model risk committee that reports to the board. It is now rolling out its first generative AI tools,
including an assistant that answers customers. A consultant proposes building a separate AI governance function with
its own committee and approval process. What is the BEST way to tailor the bank's AI governance?

- **A.** Build the separate AI function, so AI risk gets attention of its own
- **B.** Run AI through the existing model risk process unchanged, since it already works
- **C.** Run AI through the existing model risk process, adding checks written for AI
- **D.** Adopt a peer bank's published AI framework in full, since both share supervisors

**Key: C.**

- **A** (not keyed): A separate function sounds dedicated because generative AI feels new, yet it ignores the bank's maturity. A second committee and approval route beside the one the board already trusts splits accountability for AI risk in two, so the same questions can be answered twice by different people.
- **B** (not keyed): Building on the existing machinery is right for a bank this mature, but leaving it unchanged stops halfway. A process built to validate credit models does not test what a customer-facing generative assistant needs, such as how often its answers are wrong or what it can be led to say.
- **C** (keyed): Correct. The maturity dial says build on the model risk machinery the bank already runs and the board already trusts; the products dial, a generative assistant answering customers, says that machinery needs checks written for AI. NIST's framework likewise asks for AI risk management to be integrated into broader enterprise risk management.
- **D** (not keyed): Copying a peer's framework reads one dial, the shared industry and supervisors, and skips the rest. The peer's size, maturity, products and risk tolerance may differ, so its program fits the peer, and the bank's own machinery goes unused.

*The pattern:* read every tailoring dial; keep the machinery that works and add what the new AI use demands. A
parallel structure tempts because it sounds dedicated, yet it splits accountability. Lesson 3.4.

### Question 2 · pause and answer (scenario, qualifier MOST) · I.A.3

A parcel delivery company uses a model that plans each driver's route and estimates how many minutes each stop should
take. The model was built and tested for route planning only. The HR team now proposes using those estimates to rank
drivers for their annual raise. Which characteristic of AI does this proposal MOST directly show?

- **A.** Autonomy: the model plans each route without a person approving it
- **B.** Potential for harm or misuse: its outputs turned to an untested purpose
- **C.** Opacity: drivers cannot see how it arrives at their minutes per stop
- **D.** Data dependency: its estimates rest on past deliveries that may be outdated

**Key: B.**

- **A** (not keyed): The model does plan routes without a person approving each one, but the proposal adds no autonomy: people in HR would rank the drivers. The qualifier MOST directly points at what the proposal changes.
- **B** (keyed): Correct. An AI system's outputs can be turned to purposes beyond the one it was built and tested for, and ranking drivers for pay is such a purpose, with real stakes for people. Governance answers by stating the intended purpose, assessing harm before any new use and watching how the system is really used.
- **C** (not keyed): Drivers may well not see how their minutes are estimated, so opacity is true of this model. Nothing in the proposal turns on how the model works inside; the new fact in the stem is the new use.
- **D** (not keyed): The estimates do rest on past deliveries, so data dependency is true of this model. The proposal changes the purpose and leaves the data as it was, so this is not what the situation shows most directly.

*The pattern:* several characteristics are usually true of the same model; match the one the stem's new fact points
to. Lesson 2.7.

### Question 3 · pause and answer (scenario at Larkfield, qualifier BEST) · I.C.2

In Month 3, Larkfield Financial reviews its existing policies to cover AI. Teresa Valadares, the General Counsel,
owns the intellectual property policy. She drafts a new rule: licenses for the documents that the customer assistant
looks up must cover that use. Where should this rule BEST live?

- **A.** In her intellectual property policy, with the AI policy pointing to it
- **B.** In the AI policy alone, so that every AI rule sits in one document
- **C.** Word for word in both the AI policy and her policy, so nobody misses it
- **D.** In the acceptable use policy, which tells staff which AI tools they may use

**Key: A.**

- **A** (keyed): Correct. Each new rule goes into the policy whose owner already enforces it, so the people who apply the intellectual property policy meet it there, and the AI policy points to it. That is how Larkfield's Month 3 updates were made: each policy marked up by its own owner.
- **B** (not keyed): A standalone AI rulebook separates the rule from the owner who enforces it and from the licensing rules it belongs with, so it ends up applied by people who do not run licensing.
- **C** (not keyed): Two copies feel safe because nobody could miss the rule, yet copies drift apart as one is updated and the other is not, and then nobody knows which version binds.
- **D** (not keyed): The acceptable use policy tells staff which AI tools and uses they may rely on. Whether licenses cover the documents an assistant looks up is an intellectual property question for that policy's owner.

*The pattern:* evaluate each existing policy with its owner, then keep each new rule where its owner enforces it.
Lesson 3.8.

## Where to practise next

The Domain I checkpoint (25 questions, after Section 3) and the clinics 2.12 and 3.11 drill every indicator on this
map. Rapid reviews of Domains II, III and IV follow in lessons 14.7–14.9, on the same kind of map.

## Sources (checked 28 November 2026)

- IAPP, AIGP Body of Knowledge and Exam Blueprint, version 2.1 (effective 2 February 2026), item ranges per domain
  and competency: https://iapp.org/certify/body-of-knowledge-aigp
- Regulation (EU) 2024/1689 (EU AI Act), Art. 4 (AI literacy, as amended by Regulation (EU) 2026/1744) and Art. 3(13)
  (reasonably foreseeable misuse): https://eur-lex.europa.eu/eli/reg/2024/1689/oj · the European Commission's AI Act
  Service Desk: https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4 and
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1): section 1.2.4, GOVERN 1.2, GOVERN 1.3, MAP 1.1:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions 1–3 test I.B.4, I.A.3 and I.C.2.*
