# Lesson 3.5 · Developers, providers, deployers and users

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** One AI system usually passes through several organizations before it reaches a person, and each one can
govern only what it controls. The Body of Knowledge uses four labels for the tasks along that chain (developer,
provider, deployer, user) and notes that one organization often does several of them. Laws then turn some of these
tasks into legal roles with duties of their own.

## The chain: four roles

| Role | Who it is | Owes (responsible for) | Gains | Needs |
|---|---|---|---|---|
| **Developer** | The organization that designs, builds, trains or substantially changes the model or system | Sound data, testing, and an honest record of what the system can and cannot do | Control of the design | Data it may lawfully use, and feedback from real use, because it cannot see every customer's context |
| **Provider** | The organization that offers the system to others under its own name; usually the developer, but when one firm builds and another sells under its brand, the seller | Documentation, instructions, updates and support for the product it offers | Reach and revenue | The builder's evidence, to stand behind what it sells |
| **Deployer** | The organization that uses the system under its own authority, for its own purpose | Deciding whether the system fits its purpose and context, assigning human oversight, training its staff, informing the people affected, monitoring its own use | A capability it did not have to build | The provider's instructions and change notices, and a contract that gets it answers |
| **User** | The person who interacts with the system: an employee or a customer; never the organization behind them | Staff users: careful use as trained, and reporting problems | Help with the task or service | Staff: training. Customers: to know they are dealing with AI, and how to reach a person |

**Outside the chain: the affected person**, anyone on whom the system's output has an effect, whether or not they ever
use it (the nurses whose shifts a scheduling model sets; the applicant a credit model scores).

## What travels along the chain

```
Developer  ->  Provider  ->  Deployer  ->  User
   test results -> documentation -> instructions -> training        (information flows down)
   change notice: provider -> deployer -> users                       (when the model changes)
   problem report: user -> deployer -> provider -> developer's fix -> notice to all   (problems flow up)
```

Drop one link and the party that could fix a problem never hears of it. Each party acts within its own role: a
deployer cannot retrain a vendor's model; it can limit or pause its own use, tell the provider and use its contract,
while the fix runs upstream. A developer cannot decide how a deployer uses the system; it documents, instructs and warns.

## Where laws make them legal roles (as of November 2026)

| Law | Upstream role | Downstream role |
|---|---|---|
| EU AI Act (Regulation (EU) 2024/1689) | **Provider**: develops an AI system or general-purpose AI model, or has one developed, and places it on the market or puts it into service under its own name or trademark, paid or free (Art. 3(3)). A provider that builds a system on another company's model is a **downstream provider** (Art. 3(68)) | **Deployer**: uses an AI system under its authority, except in a personal non-professional activity (Art. 3(4)) |
| Colorado SB 26-189 (automated decision-making technology, signed 14 May 2026) | **Developer**: from 1 January 2027 gives deployers documentation of intended uses, training-data categories, known limitations and instructions for appropriate use and human review, and notice of material updates | **Deployer**: notice to consumers at the point of interaction; a plain-language description of the technology's role within 30 days of an adverse decision |
| South Korea's AI Basic Act | **AI development business operator**: develops and provides AI (Art. 2(7)(a)) | **AI use business operator**: provides products or services using AI from a developer (Art. 2(7)(b)); the Act also defines the "user" and the "impacted person" |

**Older material:** the European Commission's 2021 proposal for the AI Act used "user" for the party the final Act
calls the deployer. Today "user" in this course always means the person at the screen.

The legal roles in depth (importer, distributor, authorized representative, when a deployer becomes a provider) are
taught in lessons 6.3 and 7.2.

## Larkfield Financial (fictional) in the chain

**Credit model, two seats at once.** Larkfield's data science team builds the model, so Larkfield is its developer;
its credit operations use it on loan applications, so Larkfield is its deployer too. Because Larkfield puts the model
into service under its own name, the EU AI Act also makes it the provider. The seats do not merge: both sets of duties
apply, and the hand-off happens inside the company. The underwriters who use the model need its intended uses, its
limits and how to review its output, as an outside customer would. The lesson's choice: write that internal hand-over
like a vendor's documentation, because the underwriters cannot see inside the model any better than a customer can.

| System | Developer and provider | Deployer | Users | EU AI Act provider |
|---|---|---|---|---|
| Credit model | Larkfield | Larkfield | Underwriters | Larkfield |
| Hiring screener | Sievewell (vendor) | Larkfield | Recruiters | Sievewell |
| Identity check | Mirelle (vendor) | Larkfield | Onboarding review team | Mirelle |
| Customer assistant | Aldermoor (the general-purpose model) | Larkfield | Customers, contact-center agents | Larkfield (the assistant) |

**The assistant's twist.** Aldermoor develops and provides the general-purpose model, and Larkfield deploys it. But
Larkfield builds its own assistant on that model, so under the EU AI Act Larkfield is the provider of the assistant (a
downstream provider). That is why the duty to design the assistant so that customers are told they are interacting
with an AI falls on Larkfield (Art. 50(1), applying since 2 August 2026).

## The exam angle and the trap

Stems say who built a system, who sells it and who uses it, then ask which party should act or is responsible.

| Trap | Why it fails |
|---|---|
| A duty pinned on the wrong party (the deployer retrains the vendor's model; the developer decides the deployer's context) | Each party acts only within what it controls |
| The user treated as the deployer | The user is a person; the deployer is the organization using the system under its authority |
| One organization assumed to hold one role | Larkfield is developer, provider and deployer of its credit model at once |
| The builder taken for the provider | When another firm sells the system under its own name, that firm answers for it |

For the exam: answer a governance question with the task (developer, deployer); answer an EU AI Act question with the
legal role (provider, deployer).

## Key terms

- **Developer:** the organization that designs, builds, trains or substantially changes an AI model or system.
- **Provider:** under the EU AI Act, the party that develops an AI system or general-purpose AI model, or has one
  developed, and places it on the EU market or puts it into service under its own name or trademark, whether for
  payment or free of charge.
- **Deployer:** an organization or person that uses an AI system under its own authority in a professional capacity;
  under the EU AI Act, purely personal, non-professional use does not make someone a deployer.
- **User:** a person who interacts with an AI system, such as an employee or a customer; not the same as a deployer.
- **Affected person:** anyone on whom an AI system's output or decision has an effect, whether or not they use the
  system.

## The question from the lesson

**Question 1.** Tovrell Analytics builds a shift-planning model and licenses it to Calderway Health Software, which
sells it to hospitals under the Calderway name. Marrowfield Hospital buys the system for its ward managers, who will
use it to set nurses' shifts. Before rollout, Marrowfield wants the system's intended uses and known limits. Which
party is BEST placed to supply them?

- A. Tovrell Analytics, because it built and trained the model and knows it best
- B. Calderway Health Software, because it supplies the system under its own name
- C. The ward managers, because they will see how the schedules work in practice
- D. Marrowfield's risk team, because a deployer documents the systems it uses

**Answer: B.** Correct. Calderway offers the system to hospitals under its own name, so it is the provider and answers
for the product it sells. It draws the uses and limits it supplies from what Tovrell handed over; "best placed" points
to the party whose role is to supply them.
- **A:** Tovrell built the model and holds the evidence, yet it licensed its work to Calderway and has no relationship
  with the hospital. In the chain, the developer hands its evidence to the provider, which passes it on to its own
  customers.
- **C:** The ward managers are users: they interact with the system and will learn how it behaves in practice.
  Intended uses and known limits have to reach them before rollout, so they cannot be the source.
- **D:** Marrowfield is the deployer. It lists the system in its inventory and assesses its own use, yet it cannot
  state the intended uses and limits of a system it did not build; it needs them from the provider first.

## Pause and answer

**Question 2.** Larkfield's data science team builds the credit model, and its credit operations use the model to
decide loan applications. Before version 4 goes into use, a manager proposes skipping the hand-over documentation from
data science to credit operations, because both teams work for Larkfield. What is the BEST response?

- A. Agree, because one organization in both seats carries a single set of duties
- B. Agree, provided credit operations retest the whole model before using it
- C. Keep the hand-over, because the duties of both seats apply inside one company
- D. Keep it only for the parts of the model a regulator is likely to inspect

**Answer: C.** Correct. Larkfield sits in both seats, so both sets of duties apply. Credit operations and its
underwriters need the intended uses, known limits and how to review the output, exactly as an outside deployer would.
- **A:** Holding two seats does not merge them. Larkfield is both developer and deployer of the credit model, so it
  carries the duties of both, including passing what the builders know to the people who use the model.
- **B:** Retesting is a sound deployer check, yet it cannot recover the intended uses, design choices and known limits
  that only the builders hold, so it does not replace the hand-over.
- **D:** The hand-over serves the people who use the model before it serves any regulator. Writing only what an
  inspector might read leaves the users without the limits they must work within.

Between separate companies the same hand-off can be a legal duty: under Colorado's SB 26-189, from 1 January 2027 a
developer must give its deployers documentation of intended uses, known limitations and instructions for appropriate
use and human review (as of November 2026).

## Primary sources

- EU AI Act, Regulation (EU) 2024/1689, Art. 3(3), 3(4), 3(68) and 50(1), AI Act Service Desk,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3 and
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50 ; Official Journal text,
  http://data.europa.eu/eli/reg/2024/1689/oj
- Commission proposal for an Artificial Intelligence Act, COM(2021) 206 final, Art. 3(4) ("user"), as transmitted to
  the Council (document ST 8115/21), https://data.consilium.europa.eu/doc/document/ST-8115-2021-INIT/en/pdf
- Colorado SB 26-189, Automated Decision-Making Technology, https://leg.colorado.gov/bills/sb26-189
- South Korea, Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for Trust
  (AI Basic Act), Art. 2(7)–(9), official English translation, https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=73499
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Appendix A (AI actor tasks; third-party entities,
  end users, affected individuals and communities), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
