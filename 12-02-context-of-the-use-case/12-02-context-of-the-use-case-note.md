# Lesson 12.2 · The context of the use case

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Decide stage, in the deployer's seat: nothing is signed or built yet, and the organization is
choosing whether to put a system to work in its own setting.

**The idea.** Before a deployer signs, it weighs the **context of use**: the setting, people, data and conditions the
system will meet there. Lesson 9.2's use-case sheet asked whether to build a system; the go or no-go sheet below asks
whether to deploy one. It has five factor lines and ends in a recorded decision.

## The go or no-go sheet, line by line

| Line | What it must weigh | The governance check |
|---|---|---|
| **Business objective and measure** | What the system must achieve, and how you will know: a measure set now, against today's way of working | Savings alone do not make the case: a cheap wrong answer still costs someone |
| **Performance requirements** | How well it must work, measured on your own cases and data, and what one error costs the person affected | A vendor's demo shows only the vendor's questions |
| **Data availability and rights** | What data exists, whether it is good enough, and your right to use it for this purpose | Personal data needs a lawful basis, and often a data protection impact assessment first (Lesson 4.4) |
| **Ethics and people affected** | Who could be harmed, how badly (Lesson 2.8), and how people learn they are dealing with an AI (Lesson 6.9) | Settle it before the contract is signed: afterwards every fix means reopening the deal |
| **Workforce readiness** | Who supervises the system, trained how (Lesson 3.3), and what happens to the jobs it touches | A training slide is not readiness: the line names people, skills and a plan |
| **Decision and who signs** | Go, go with conditions, or no-go, by the body your policy names | NIST's framework: a determination on whether deployment should proceed (MANAGE 1.1) |

Which model, where it runs and how it is adapted are weighed next (Lessons 12.3 to 12.5); the deployer's impact
assessment of a selected system is Lesson 12.7, shown on the hiring screener; the contract is Lesson 12.8.

## At Larkfield (fictional): the customer assistant, Month 4

Callum Reyes, product owner of the customer assistant, brings it to the sheet. Cathal Brennock, the chief executive,
wants the contract signed this month to hold the launch date.

| Line | Larkfield's entry | Note |
|---|---|---|
| Business objective and measure | Customers get answers at any hour, with a person when needed | The bar is set now: as accurate as Larkfield's own agents on the same questions |
| Performance requirements | Tested on Larkfield's own questions and documents | Error cost: a customer who relies on a wrong answer about their cover can lose money |
| Data availability and rights | The approved documents the assistant will look up are ready | The chats will carry personal data, health details included, so the DPIA comes before the pilot (GDPR Art. 35) |
| Ethics and people affected | Customers in arrears are the people a confident wrong answer hurts most; everyone is told it is an AI | As the assistant's provider, Larkfield must make sure people are told at the first interaction (EU AI Act Art. 50(1), (5)); South Korea's AI Basic Act asks for notice in advance (Art. 31) |
| Workforce readiness | The 220 contact-center agents take the handovers; routine questions move to the assistant, harder cases stay with agents | Agents are trained first in what the assistant cannot see and when to step in, a measure the EU AI Act's AI literacy duty asks for (Art. 4); Marcus Adeyemi, head of customer operations, explains the plan to them before the pilot |
| Decision and who signs | Go, with conditions | The AI Governance Committee decides, because Tier 2 lies within its own decision rights |

**The lesson's recommendation:** let the conditions set the date, because a launch can move a month, while a wrong
answer that a customer in arrears relies on cannot be taken back.

**The five conditions of the go:** (1) the DPIA done before the pilot; (2) a contract that keeps Larkfield's chats out
of the vendor's training; (3) a pilot that meets the accuracy bar on Larkfield's own questions; (4) the AI notice on the
first screen before launch; (5) agents trained for the handovers before launch. The assistant launched to EU customers
in Month 7.

**The law, as of November 2026.** EU AI Act (Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744):
Art. 50(1) has the provider of a system that interacts directly with people design it so that they are informed they
are interacting with an AI, unless that is obvious; Art. 50(5) requires the information clearly, at the latest at the
first interaction; Art. 50 applies since 2 August 2026. Art. 4 (wording since 27 July 2026) has providers and deployers
take measures to support the AI literacy of their staff and others operating AI for them, taking into account their
knowledge, the context of use and the people affected. GDPR Art. 35: a controller assesses processing likely to result
in a high risk before it starts. South Korea's AI Basic Act, Art. 31(1): an operator offering a product or service that uses
generative or high-impact AI tells users in advance that it runs on AI.

## The four traps

- **A decision on cost alone.** Savings say nothing about errors, data or the people affected.
- **Performance judged on the vendor's demo.** The requirement is met only on the deployer's own cases and data, in
  conditions like its own setting.
- **Workforce readiness reduced to a training slide.** Readiness names who supervises, how they are trained to check
  and step in, and how jobs change.
- **Ethics weighed after the contract is signed.** Harms and notices are settled first, while the deal can still
  change.

## Questions

**Question 1 (the opening question).** A regional water utility is deciding whether to deploy a vendor's AI assistant
to answer customers' billing questions. In the vendor's demo, it answered every sample question correctly, and its
yearly fee is far below what the call center now pays in overtime. The finance director wants to sign the contract
this week. What should the AI governance lead do FIRST?

- A. Approve the purchase, since the demo and the savings already make the business case
- B. Ask the vendor for its full training data so the team can judge the model's quality
- C. Test it on the utility's own billing questions and weigh data, customers and staff
- D. Train the call-center agents now so they can supervise the assistant from launch

**Key: C.**
- A: Approving on a demo and a price is the cost-alone trap: savings say nothing about how the assistant performs on
  the utility's own customers, what data it touches, who could be harmed or whether staff are ready. The context of the
  use case is weighed before the decision, so approval cannot come FIRST.
- B: A deployer of a vendor's system rarely receives the full training data, and it does not need it to decide. It
  needs evidence of performance on its own cases, the vendor's documentation and the right contract terms. Asking for
  the data set first chases something the decision does not need.
- C (correct): A demo on the vendor's sample questions shows nothing about the utility's own customers. The deployer
  first tests performance on its own billing questions and weighs the rest of the context of use (the data and the
  right to use it, the customers who could be harmed, staff readiness) before it decides whether to sign.
- D: Training staff is part of workforce readiness, but training people to supervise a system nobody has decided to
  deploy acts before the decision. Readiness is one factor weighed before the go or no-go; preparing for launch comes
  after it, so this cannot be FIRST.

**Question 2 (pause and answer).** In Month 4, Larkfield is completing the go or no-go sheet for its customer
assistant. The 220 contact-center agents will take the assistant's handovers. To keep the launch date, a project
manager proposes marking workforce readiness as done once every agent has watched a short video about the assistant.
What does the workforce readiness line need MOST before the committee decides?

- A. A record that every agent watched the video, passed a quiz and signed the use policy
- B. A named supervisor, training for agents to step in, and a plan for how roles change
- C. The vendor's list of user skills, its training slides and its sign-off that agents are ready
- D. A forecast of the roles the company can cut, with the savings and a launch date

**Key: B.**
- A: A video, a quiz and a signed policy are all records of attendance. They do not show who supervises the
  assistant, whether agents can spot a wrong answer and take over a handover, or how their work will change, which is
  what readiness means. This is the training-slide trap.
- B (correct): Workforce readiness asks who will supervise the system, how the people who use and override it are
  trained for that role, and what happens to the jobs it touches. As of November 2026, Article 4 of the EU AI Act also
  has providers and deployers take measures to support their staff's AI literacy, fitted to the context of use.
- C: A vendor's skills list and slides can inform training, but the model's provider does not know Larkfield's agents,
  cases or handover routes. Readiness is the deployer's own assessment of its own people, so taking the vendor's
  sign-off that agents are ready is blind reliance.
- D: How jobs change belongs on the line, but cuts, savings and a launch date make up the business case. They say
  nothing about who supervises the assistant or how agents are trained to step in, so they reduce readiness to cost.

## Key terms

- **Context of use:** the setting in which an organization will use an AI system: its purpose there, the people who
  use it and are affected by it, the data it meets and the conditions it runs under.
- **Performance requirement:** the level an AI system must reach for a use, stated before the decision and measured on
  the deployer's own cases and data, together with what an error costs the people affected.
- **Workforce readiness:** whether the people around an AI system are prepared for it: who supervises it, how they are
  trained to use, check and override it, and how the jobs it touches will change.
- **Go or no-go decision:** the recorded decision, taken by the body that policy names, on whether a proposed AI use
  goes ahead, goes ahead with conditions or stops.

## Primary sources (links only)

- NIST AI 100-1, *AI Risk Management Framework (AI RMF 1.0)*, January 2023: Table 1 (GOVERN 2.2, GOVERN 3.2), Table 2
  (MAP 1.3, MAP 1.4, MAP 3.2, MAP 3.4), Table 3 (MEASURE 2.3), Table 4 (MANAGE 1.1):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(56), 4 and 50, as amended by Regulation (EU) 2026/1744:
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj and https://eur-lex.europa.eu/eli/reg/2026/1744/oj
- Regulation (EU) 2016/679 (GDPR), Art. 35: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- South Korea's *Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for
  Trust* (AI Basic Act, Act No. 20676), Art. 31: https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=73499
- ISO/IEC 42001:2023 (an AI management system plans for the organization's context and for the competence of its
  people; the standard is sold by ISO): https://www.iso.org/standard/42001

*Indicator numbers are this course's: this lesson teaches IV.A.1.*
