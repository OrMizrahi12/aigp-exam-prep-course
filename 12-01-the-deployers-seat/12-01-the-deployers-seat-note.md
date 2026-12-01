# Lesson 12.1 · The deployer's seat: build, buy, or both

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** Section 12 opens Domain IV, the deployer's side of the exam (21 to 25 questions). Section 12 covers
deciding and assessing (the Decide stage); Section 13 covers deploying, monitoring and retiring. This lesson sits at
the Decide stage, in the deployer's seat, in Month 4 of Larkfield's story, while Larkfield is choosing the hiring
screener. Lesson 9.1 sat in the developer's seat; lesson 3.5 built the chain of roles; lesson 6.3 taught the EU AI
Act's roles and how they change hands; lesson 11.6 showed what a provider hands its deployers.

**The idea.** One AI system has two seats. The **provider** (in governance terms, usually the developer) controls the
model and owes what makes the product sound. The **deployer** controls the context of use and owes what makes that
use sound. Buying a system moves the provider's duties to the vendor; it never moves the deployer's duties.

## One system, two seats (Larkfield's hiring screener, Month 4, fictional)

| | Sievewell, the provider | Larkfield, the deployer |
|---|---|---|
| Controls | The model: its design, training data and every update | The context: whether to use it, for which roles, what data goes in, who reads the rankings |
| Owes (EU AI Act, high-risk) | Conformity assessment, technical documentation, instructions for use, post-market monitoring across all its clients (Art. 16, Art. 72) | Use as instructed; human oversight by trained people with authority; relevant input data where it controls it; monitoring and logs; informing workers' representatives and the people assessed (Art. 26) |
| Watches | Its system across every client | Its own use |

**Where the seats meet.**
1. **The instructions for use.** The provider's knowledge crosses to the deployer (lesson 11.6); the deployer
   monitors on their basis.
2. **The contract.** What the provider must tell and allow: for Larkfield, Sievewell's 30 days' notice of model
   changes, an audit right and cooperation with the New York City bias audit (Month 5). Lesson 12.8 marks up a
   contract clause by clause.
3. **The incident channel.** It runs back up: a deployer that has reason to think the system presents a risk informs
   the provider and the market surveillance authority and suspends use; a serious incident goes first to the
   provider (Art. 26(5)).

**Monitor from both seats.** The provider watches its system across all its customers (post-market monitoring); the
deployer watches its own use. For a financial institution such as Larkfield, the deployer's monitoring duty is met
through its financial-services governance rules (Art. 26(5), second subparagraph). A vendor's model update is the
provider's move, but it sends the deployer back to the Decide stage.

**Dates.** As of November 2026, the EU AI Act's high-risk rules apply to Annex III systems, hiring tools among them
(Annex III point 4(a)), from 2 December 2027 (Art. 113, as amended in 2026). Larkfield's story is set after that
date.

## Build, buy, or both

| Choice | Larkfield's system | Who holds which seat | What it shifts |
|---|---|---|---|
| **Build** | Credit model | Larkfield holds both seats: developer and deployer; under the EU AI Act, provider and deployer | Every provider duty and every deployer duty is Larkfield's, and so is the control. The hand-over still happens inside (lesson 3.5). Lesson 12.9 weighs this path |
| **Buy** | Hiring screener | Sievewell provides; Larkfield deploys | The provider's duties stay with the vendor; the deployer's stay with Larkfield. Speed is gained and sight inside the model is lost, which is why the vendor's documents and the contract matter (lessons 12.7 and 12.8) |
| **Both** | Customer assistant | Aldermoor provides the general-purpose model; Larkfield builds the assistant on it | In the life-cycle sense Larkfield deploys a model; under the EU AI Act it is the **downstream provider** of the assistant, which it offers under its own name, and its deployer. So telling customers they are talking to an AI is Larkfield's duty as provider (Art. 50(1)) |

**A reasoned choice.** Treat a system you build on someone else's model as your own product from the first day,
because your name is the one people see.

**Other jurisdictions.** As of November 2026, Colorado's SB 26-189 splits duties the same way for systems used in
consequential decisions, from 1 January 2027: developers give deployers documentation and notice of material
updates; deployers give people notice and, on request, human review. Its "developer" also includes anyone who
substantially modifies a system into one the law covers. The NIST AI Risk Management Framework names deployment and
operation as tasks of their own, notes that systems bought from third parties may be opaque and their makers' risk
tolerances may differ from the buyer's, and asks for policies on third-party AI risk (GOVERN 6.1) and contingency
plans for failures in third-party systems (GOVERN 6.2).

## When a deployer becomes a provider (EU AI Act, Art. 25(1))

A distributor, importer, deployer or other third party is treated as the provider of a high-risk system, with all the
provider's duties, when it:
1. puts its own **name or trademark** on a high-risk system already on the market (contracts may allocate the duties
   otherwise in this case);
2. makes a **substantial modification**, a change its provider's conformity assessment did not foresee or plan that
   affects compliance or the intended purpose, and the system stays high-risk;
3. changes the **intended purpose** of a system that was not high-risk, a general-purpose one included, so that it
   becomes high-risk.

The original provider then stops being the provider of that system but must cooperate: technical documentation,
known limitations and failure modes, and technical access for testing (Art. 25(2)), unless it clearly said its system
must not be changed into a high-risk one. The quiet route is the second: retraining or fine-tuning a vendor's
high-risk model in a way nobody planned. (Fine-tuning a general-purpose AI model is a separate question: the
Commission's guidelines make the modifier the provider of the modified model only for a significant change; lesson
6.10.)

## The traps

1. **A bought system treated as carrying no deployer duties.** The vendor's conformity assessment covers the product;
   the use is the deployer's.
2. **A vendor's documents taken as the deployer's own assessment.** They feed the assessment; they do not replace it
   (lesson 12.7).
3. **A fine-tune or a rebrand that quietly turns a deployer into a provider.** Any one of the three routes is enough.

## Key terms

- **Deployer**: an organization or person that uses an AI system under its own authority in a professional capacity;
  under the EU AI Act, purely personal, non-professional use does not make someone a deployer.
- **Provider**: under the EU AI Act, the party that develops an AI system or general-purpose AI model, or has one
  developed, and places it on the EU market or puts it into service under its own name or trademark, whether for
  payment or free of charge.
- **Downstream provider**: a provider of an AI system that integrates an AI model, whether its own or one supplied by
  another company.
- **Substantial modification**: a change to an AI system after it is placed on the market or put into service that
  was not foreseen by the provider's conformity assessment and that affects its compliance or changes its intended
  purpose.

## Questions

### Question 1 (the opening case)

In Month 4, Larkfield Financial is choosing a CV-screening tool from Sievewell, the vendor that built it and will
carry out its conformity assessment as its provider under the EU AI Act. Larkfield would subscribe and use it to rank
applicants for its EU roles, a high-risk use. Henrik, the head of procurement, argues that once Larkfield subscribes
it will owe nothing under the Act, since Sievewell built the tool. What is the BEST response?

- A. Agree, since the provider's conformity assessment covers every use of the tool
- B. Ask Sievewell for its training data so Larkfield can redo the conformity assessment
- C. Plan the duties Larkfield owes as deployer before the tool goes into use
- D. Add a contract clause making Sievewell answer for every duty the Act sets

**Key: C.**

- A (wrong): the tempting option, because Sievewell built the tool and assesses it. But a conformity assessment shows
  that the product meets the high-risk requirements before it is placed on the market; it does not cover how a buyer
  will use it. The Act gives deployers duties of their own, which arise from use.
- B (wrong): repeating the conformity assessment is the provider's work, not the deployer's, and the Act gives a
  deployer no right to a vendor's full training data. Larkfield's part is to understand the system for its own use,
  from the instructions for use and the documentation it asks for.
- C (right): a deployer of a high-risk system owes its own duties: use it according to its instructions, assign
  oversight to trained people with authority, keep the input data it controls relevant, monitor the system and keep
  its logs, and inform workers' representatives and the applicants assessed. Planning them before use follows
  governance's order: assess, involve, document, then act.
- D (wrong): a contract can oblige Sievewell to give information, change notices and help, and that is worth having.
  It cannot move duties that the Act places on the deployer itself; relying on a clause to carry them is blind
  reliance.

### Question 2 (pause and answer)

Once the EU AI Act's high-risk rules apply, a staffing agency in Poland ranks job applicants with a vendor's
high-risk system. The agency's data team wants to retrain the model on the agency's own placement data, a change the
vendor's documentation does not foresee and that would shift its accuracy across groups. The agency would keep the
vendor's brand on every screen. Which statement BEST describes the agency if it goes ahead?

- A. It stays a deployer, because the vendor's brand stays on every screen
- B. It becomes the provider, as the unplanned retraining is a substantial modification
- C. It shares the provider role, with each party answering for its own part
- D. It stays a deployer, because it uses the system only in its own work

**Key: B.**

- A (wrong): the tempting option, because no new name goes on the system. But a name or trademark is only one of three
  routes by which a deployer becomes the provider of a high-risk system; a substantial modification is another, and it
  does not depend on whose brand appears.
- B (right): the retraining was not foreseen or planned in the vendor's conformity assessment and would shift
  accuracy across groups, so it affects compliance with the high-risk requirements: a substantial modification. A
  deployer that makes one, with the system still high-risk, is treated as its provider and takes on every provider
  duty (Art. 25(1)).
- C (wrong): the Act does not split the role. When a deployer becomes the provider of a high-risk system, the
  original provider is no longer the provider of that system; it must cooperate, for example by handing over technical
  documentation, known limitations and technical access for testing.
- D (wrong): using a system under its own authority in its own work is what makes an organization a deployer, and
  Art. 25(1) applies to deployers. A provider can also put a system into service for its own use, so keeping the
  retrained system in-house does not keep the agency out of the provider's duties.

## Sources (links to the originals; nothing is copied)

- EU AI Act, Regulation (EU) 2024/1689, consolidated text of 27 July 2026 (as amended by Regulation (EU) 2026/1744):
  Arts. 3(3), 3(4), 3(11), 3(23), 16, 25, 26, 27, 50(1), 113, Annex III point 4(a).
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1): GOVERN 6.1 and 6.2 (p. 24); Appendix A, AI actor tasks
  (pp. 35–37). https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Colorado SB 26-189, Automated Decision-Making Technology (2026). https://leg.colorado.gov/bills/sb26-189
- Further reading: ISO/IEC 42001 lists third-party and customer relationships among its control areas, as public
  descriptions of the standard put it (the standard is sold by ISO). https://www.iso.org/standard/42001

*Indicator numbers are this course's.*
