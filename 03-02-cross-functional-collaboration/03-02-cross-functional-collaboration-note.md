# Lesson 3.2 · Cross-functional collaboration and operating models

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** AI governance needs people from several functions, for two reasons: it works better, and it sees more.
An **operating model** decides where those people sit, by splitting governance work between a central team and the
business units. Whatever the model, an **AI governance committee** is where the experts meet and decide, and its
**charter** says what it may decide.

## Why mix expertise

| Reason | What it means | Larkfield Financial (fictional): the customer assistant |
|---|---|---|
| **Efficacy** | An AI system fails in ways that cross professions, so one team sees only its own slice of the risk | Data science checks that answers are accurate; legal sees the duty to tell people they are talking to an AI; privacy asks how long chats are kept (90 days); security worries about instructions hidden in an uploaded file; customer operations knows what people really ask at two in the morning |
| **Diversity of perspective** | People who differ in age, language, background and experience notice harms the builders never pictured, and a mixed team says its assumptions out loud, so problems surface early | A customer who is not a native speaker, or an older applicant, meets the system differently from the team that built it |

As of November 2026, the NIST AI Risk Management Framework 1.0 asks that decisions about AI risk be informed by a team
diverse in demographics, disciplines, experience, expertise and backgrounds (GOVERN 3.1), and that the people who
set a system's context bring interdisciplinary and user expertise, with their participation documented (MAP 1.2).
NIST has announced that the framework is being revised; check the current version before relying on its wording.

## Three operating models on one company

| | Centralized | Federated: a hybrid (hub and spoke) | Decentralized |
|---|---|---|---|
| **Writes the policy** | Central team | Central hub: common policy and standards | Each business line |
| **Approves use cases** | Central team, every case | Hub reviews the riskier cases | Each line (HR rules on its own screener) |
| **Runs daily checks** | Central team | A named owner in each line | Each business line |
| **Strength** | Consistent and expert | Consistent, with no single queue | Fast; decisions by people who know the work |
| **Weak spot** | One queue, far from the daily work | Needs clear roles, or hub and spokes each assume the other is checking | Rules drift apart; nobody can show the board one picture |

**Larkfield's choice (Month 2): federated.** A central AI governance office (Noor Haddad, Head of AI Governance, and
three staff) writes policy and reviews; an AI champion in each business line runs the first-line work. Adaeze
Nwankwo, the Chief Risk Officer, wanted AI folded into the model-risk governance Larkfield already had; Noor wanted
controls built for AI. Larkfield did both: AI decisions travel through the risk committees the board already trusts,
because a parallel structure would split accountability, and the checks inside them are written for AI.

## The committee and its charter (Larkfield's, in outline)

| Part of the charter | Larkfield's AI Governance Committee |
|---|---|
| **Purpose** | Govern AI risk across the group |
| **Members** | Privacy, legal, security, data science, model validation, procurement, HR, customer operations and the product owner of any system on the agenda; internal audit attends without a vote, so it stays free to audit the committee's decisions later |
| **Decision rights** | Sets each system's risk tier (Larkfield's own scale: Tier 1 high, Tier 2 medium, Tier 3 low); approves Tier 2 and Tier 3 use cases |
| **Escalation** | Tier 1: reviews and recommends; the Executive Risk Committee decides |
| **Meetings** | Monthly, with a quorum |
| **Records** | Every decision written down with its reasons, because a decision nobody wrote down cannot be checked |

## The exam angle and the trap

Questions on this indicator usually describe a **symptom** and ask for the fix:

| Symptom in the scenario | What it calls for |
|---|---|
| Rules that clash between units; nobody can say who is accountable | Common central standards (centralized or federated) |
| One central queue that slows every launch | Owners in the units who apply the standards (federated) |
| A decision taken by one function alone | The cross-functional committee |
| A body asked to decide something outside its charter | Act within its decision rights: review, recommend, escalate |

**The trap.** "More central control is always safer." The exam keys the model that fits the stated goals: when a stem
asks for consistency **and** speed, the answer is the hybrid (federated) model, even though a central team sounds like the strongest
control.

## Key terms

- **Operating model (governance):** how an organization divides AI governance work between the center and its business
  units: centralized, federated or decentralized.
- **Centralized model:** one central team sets policy and takes or approves the governance decisions.
- **Federated model (hub and spoke):** a hybrid of the two: the center sets common policy and standards; named owners in
  each business unit apply them.
- **Decentralized model:** each business unit governs its own AI with little central direction.
- **AI governance committee:** a cross-functional body that sets AI policy, reviews higher-risk use cases and takes or
  escalates governance decisions.
- **Committee charter:** the approved document that sets a committee's purpose, membership, decision rights, escalation
  route, meeting rules and how its decisions are recorded.

## The question from the lesson

**Question 1.** A European retailer has five business units, and each unit builds, approves and monitors its own AI
tools under its own rules. Two units launched pricing tools that apply different fairness rules, and when a consumer
regulator asked who was accountable for them, nobody could answer. The board now wants one set of standards across the
group without making every unit wait for a single central team. Which governance operating model BEST fits the board's
goals?

- A. Centralized: one central team writes the policy and approves every unit's AI tools
- B. Hybrid: a central team sets common standards that named owners in each unit apply
- C. Decentralized: each unit keeps its own rules and reports to the board once a year
- D. Ad hoc: a task force is formed to review each new AI tool as it comes up

**Answer: B.** Correct. The center sets one group-wide set of standards, so the clashing fairness rules end, and named
owners in each unit apply them, so no unit waits in one central queue. Mixing a central and a decentralized mechanism
this way meets both of the board's goals.
- **A:** One central team would end the clashing rules, which is half of what the board wants. But every unit's tools
  would then wait for that one team, the single queue the board wants to avoid. More central control is the better
  answer only when the facts call for it.
- **C:** This is the model the retailer already has. Separate rules per unit produced the clashing fairness rules and
  the unanswered regulator, and a yearly report to the board creates neither common standards nor a clear owner.
- **D:** Task forces formed case by case are no standing structure: they set no common standards and leave no lasting
  owner to answer a regulator. Governance works through permanent machinery such as policies, named owners and a
  committee.

## Pause and answer

**Question 2.** Larkfield Financial's AI Governance Committee has a charter that lets it set each AI system's internal
risk tier, approve Tier 2 and Tier 3 use cases, and recommend Tier 1 decisions to the Executive Risk Committee. In
Month 11, the committee rates a plan to give the customer assistant tools as Tier 1. The product owner asks the
committee to approve the plan at its next meeting so that the launch date holds. What is the committee's BEST response?

- A. Approve the plan at its next meeting, since the committee set the tier itself
- B. Let the AI champion in the assistant's business line approve it as first-line work
- C. Review the plan and send a recommendation to the Executive Risk Committee to decide
- D. Ask internal audit to approve it, since audit is independent of the product team

**Answer: C.** Correct. The committee acts within its charter: it reviews the plan with its cross-functional members
and passes a documented recommendation to the Executive Risk Committee, which holds the decision right for Tier 1.
- **A:** Setting a risk tier and deciding at that tier are separate decision rights. The charter lets the committee
  approve only Tier 2 and Tier 3 use cases, so approving a Tier 1 plan would exceed its authority, however tight the
  launch date.
- **B:** An AI champion applies the central rules in a business line as first-line work and holds no decision right
  for Tier 1; the charter puts that right with the Executive Risk Committee. Handing the decision to a champion would
  bypass both committees.
- **D:** Internal audit attends the committee without a vote so that it stays independent and can audit decisions
  later. Asking it to approve would make it judge its own decision, and the charter gives it no such right.

## Primary sources

- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023): Section 2 (diverse teams, pp. 9–10); Table 1,
  GOVERN 2.1 and GOVERN 3.1 (p. 23); Table 2, MAP 1.2 (p. 26), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI Risk Management Framework page (status of the announced revision),
  https://www.nist.gov/itl/ai-risk-management-framework
- EU AI Act, Regulation (EU) 2024/1689, Art. 50(1) (telling people they are interacting with an AI system),
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
