# Lesson 12.6 · Agentic architectures: when the system acts

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Decide stage, in the deployer's seat: Larkfield's customer assistant has answered customers from
approved documents since Month 7 (Lesson 12.5), and in Month 11 it is about to get tools.

**The idea.** A system that only answers produces words; a wrong answer does harm only if someone acts on it. A system
with tools produces actions (a changed account, a request in a queue), often with no one in between, so an error is
done before anyone sees it. Each tool is therefore governed on its own, by one question: what could this tool do if it
misfired? The answer sets its control.

## The tool map: a control for each tool (Larkfield, Month 11, fictional)

| Tool | What it could do if it misfired | Control | A person steps in |
|---|---|---|---|
| **Read the signed-in customer's account summary** | Nothing changes, but personal data is exposed | Scope: read only, this customer only (least privilege) | No |
| **Update contact details** | A new phone number is how an account takeover starts | An extra identity check (step-up authentication) and a rate limit | No; the customer proves who they are |
| **Prepare a payment-holiday request** | Pausing repayments changes the loan at once | The assistant only prepares; staff approve each request | **Before** the action |
| **Open a draft insurance claim** | A small, reversible step | Draft only; staff decide the claim | **After** the action (review) |
| *Not built:* waive a fee; decide on credit or a claim | (Money or a decision about a person) | A tool never built can't be misused | — |

**Around all four tools:** every call logged with its inputs and outputs, beside the chat that led to it; one switch
that turns every tool off at once; and someone watching the logs for odd patterns, such as a burst of address changes.

**The control menu, by consequence:** scope and least privilege (what it can reach) · limits on amount and frequency
(how much, how often) · confirmation by the customer · human approval before the action, or review after it · logging
of every call · a way to stop it · monitoring. Ask of every proposed tool: what can it do, who approves it, and how is
it logged and stopped?

## What changes when the system acts

- **Who decides.** Larkfield raised the assistant from internal Tier 2 to Tier 1 when it gained tools, so the
  Executive Risk Committee, not the AI Governance Committee alone, approved the release, after a threat model of the
  tools and a red-team test (Lessons 3.2, 11.3).
- **Incidents.** A wrong answer is corrected; a wrong action must be found in the tool logs, reversed and explained.
  When harm is happening, contain it first (the switch), then investigate (Lessons 13.3, 13.8).
- **The law, as of November 2026.**
  - The **EU AI Act** never names agents in its articles. It defines an AI system as one that operates "with varying
    levels of autonomy" (Art. 3(1)), and for high-risk systems it asks for oversight commensurate with the risks, the
    level of autonomy and the context of use (Art. 14(3)). (The only mention of "agentic AI" is a code in the list
    notified bodies use to describe their scope, Annex XIV, added by Regulation (EU) 2026/1744.)
  - Its duties to log events automatically (Art. 12), to let people stop the system in a safe state (Art. 14(4)(e)),
    and the deployer's duties to use the system as instructed, monitor it and keep its logs for at least six months
    (Art. 26(1), (5), (6)) bind **high-risk** systems. Larkfield's re-check in Month 11 kept the assistant outside high
    risk, because no tool assesses creditworthiness or decides a claim, so these duties do not bind it; Larkfield built
    logs and a switch anyway.
  - As the assistant's provider, Larkfield still owes the **transparency notice** that people are talking to an AI
    (Art. 50(1), applying since 2 August 2026; Lesson 6.9).
  - Under the **GDPR**, a person may not be subject to a decision based solely on automated processing with legal or
    similarly significant effects, except in limited cases with safeguards (Art. 22). The staff approval of each
    payment holiday keeps that decision from being solely automated, but only if the review is meaningful: done by
    someone with the authority and competence to change it, not a token gesture (Article 29 Working Party guidelines,
    WP251rev.01, endorsed by the EDPB). Lesson 4.5 teaches Art. 22.

## How a document becomes an action: indirect prompt injection

1. **Month 12:** a customer uploads a "bank statement" whose hidden text tells the assistant to approve a payment
   holiday and waive the fees.
2. The assistant reads the upload as data, but the model takes the hidden text as instructions. NIST calls this
   **indirect prompt injection**: instructions planted in data the system reads, by a third party rather than the user
   (NIST AI 100-2 E2025 §3.4; NIST AI 600-1 §2.9).
3. The assistant is fooled: it prepares the payment-holiday request and reveals part of its own instructions.
4. **What stopped it:** the staff approval rejected the request, and the fee waiver had no tool to reach. The upload
   filters did not catch it.
5. **The lesson:** filters help, but NIST notes that current mitigations do not fully protect against every attacker
   technique, so designers assume an injection can get through when a model reads untrusted input (§3.4.4). Design for
   it: narrow tools, a person where the stakes are, and logs that tie each call to its source. Because agents act
   through tools, NIST adds, a hijacked agent can be made to run code or leak data (§3.5).

## The four traps

- **One blanket approval for every tool.** A single sign-off never weighs what any one tool can do. Fix: a control per
  tool, set by its consequence.
- **Logging the conversation but not the actions.** The chat shows what was said, not which calls ran with which
  inputs and outputs. Fix: log every tool call.
- **A human in the loop who approves without context.** A one-line summary and an Approve button produce a rubber stamp
  (automation bias, Lesson 9.5). Fix: show the reasons, give time and authority, and track how often reviewers say no.
- **Giving the agent the user's full permissions.** Whatever the user can do, a planted instruction could then do.
  Fix: the agent's own narrow access, only what its tools need.

## Questions

**Question 1 (the opening question).** An Austrian online retailer is giving its chat assistant three tools: check an
order's status, change a delivery address and issue refunds. Its product manager proposes that the operations director
approve the tool set once before launch, after which the assistant may use all three tools freely. What is the BEST
response?

- A. Accept it, since one director signing off the tool set makes accountability clear
- B. Set controls per tool by consequence, like a refund cap with staff approval above it
- C. Have a staff member approve every action before it runs, order checks included
- D. Log every conversation in full so that wrong refunds can be traced and reversed later

**Key: B.**
- A: A named approver is useful, but one sign-off for the whole set never weighs what a single tool can do once it
  runs. Checking an order changes nothing, while a refund moves money with no one in between. Blanket approval of every
  tool at once is the trap this item is built on.
- B (correct): Each tool gets the control its consequence calls for: an order check can simply run, an address change
  needs the customer's confirmation, and refunds get a cap with a person approving anything above it. Every call is
  still logged and the tools can be switched off, so oversight matches what each action can do.
- C: Approving every action, order checks included, sounds safe but is not proportionate. Staff swamped with harmless
  lookups soon approve without looking, which turns the one approval that matters, the refund, into a rubber stamp.
- D: Logs are needed, but logging the conversation records what was said, not the calls the tools made with their
  inputs and outputs. Logs also act after the fact: they never stop a wrong refund before the money leaves.

**Question 2 (pause and answer).** A Finnish insurer's claims assistant can book car repairs at partner garages, and a
claims agent must approve each booking before it is sent. Agents see a one-line summary and an Approve button, and they
approve nearly every booking within seconds. Which change BEST strengthens this control?

- A. Show agents the claim and the assistant's reasons, and track how often they reject
- B. Remove the approval step, since agents approve nearly every booking without changes
- C. Add a second agent who must also approve each booking before the garage is booked
- D. Log each approval with the agent's name, so that mistakes can be traced back later

**Key: A.**
- A (correct): A review is real only when the reviewer has the context, the authority and the time to say no. Showing
  the claim and the assistant's reasons gives the agent something to judge, and tracking the reject rate shows whether
  the review is working or has become a rubber stamp.
- B: Approval of nearly every booking may mean the bookings are good, or that agents no longer look. Removing the step
  answers neither: it drops the only person before an action that commits the insurer's money, without first finding
  out why the agents agree.
- C: A second approver with the same one-line summary has no more to judge than the first. Two reviews without context
  make two rubber stamps, and the added step costs time without making either review meaningful.
- D: Naming each approver helps afterward, when a mistake is traced, but it leaves the review itself as weak as before.
  A record of who clicked Approve is not a reason to believe the booking was checked.

**Question 3 (pause and answer, at Larkfield).** Suppose that in Month 11, a Larkfield developer proposes that the
customer assistant call the account system with the signed-in customer's own login, so its tools can do whatever that
customer can do in the app. What is the BEST response?

- A. Accept it, since the assistant then stays inside the signed-in customer's own account
- B. Accept it, provided every action is logged under the customer's login for the trail
- C. Give the assistant its own access, limited to the four tools it needs
- D. Ask the model's provider to confirm the model will refuse requests outside the tools

**Key: C.**
- A: Staying inside one account sounds contained, but that account is where the harm would land. The customer's login
  reaches everything the app can do, so one instruction planted in an uploaded document could reach it all, and the
  assistant would act with the customer's full permissions.
- B: Logging every call is needed, but it records misuse after it happens and never narrows what the login can reach.
  Logging under the customer's login also blurs who acted, the customer or the assistant, which is the first question
  in an incident.
- C (correct): Least privilege: the assistant gets its own credentials, granted only the access its four tools need,
  so a fooled or faulty agent can do no more than those tools allow. Its calls are then logged as the assistant's own,
  which keeps the trail clear.
- D: This is blind reliance on the model. Prompt injection exists because a model can be talked out of its
  instructions, and no current defense stops every injection, so the limit on what the agent can reach is set outside
  the model, in the access it is given.

## Key terms

- **Agentic architecture:** a system design in which one or more AI agents plan and take actions through tools, with
  defined permissions, approvals and logging.
- **AI agent:** an AI system that pursues a goal by planning steps and taking actions, such as calling tools, other
  systems or other agents, with limited human direction at each step.
- **Least privilege:** giving a person, system or agent only the access its task needs, and no more.
- **Kill switch:** a pre-agreed control that stops a system, or all of its tools, at once, so that harm can be
  contained.
- **Prompt injection:** an attack in which instructions hidden in input or retrieved content make a generative model
  ignore its intended instructions or take unintended actions. *Indirect* prompt injection arrives through data the
  system reads, such as an uploaded file.
- **Human in the loop:** an oversight design in which a person must review or approve each output before it takes
  effect.
- **Automation bias:** the tendency of people to over-rely on a system's output and to accept it without enough
  scrutiny.

## Primary sources (links only)

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(1), 12, 14(3) and 14(4), 26(1), (5) and (6), 50(1), Annex XIV, as
  amended by Regulation (EU) 2026/1744: https://eur-lex.europa.eu/eli/reg/2024/1689/oj and
  https://eur-lex.europa.eu/eli/reg/2026/1744/oj
- Regulation (EU) 2016/679 (GDPR), Art. 22: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Article 29 Working Party, *Guidelines on Automated individual decision-making and Profiling* (WP251rev.01, endorsed
  by the EDPB), p. 21: https://ec.europa.eu/newsroom/article29/redirection/document/49826
- NIST AI 100-2 E2025, *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*, March
  2025, §3.4 (indirect prompt injection, p. 50), §3.4.4 (mitigations, pp. 53–54), §3.5 (security of agents, p. 54):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf
- NIST AI 600-1, *Generative AI Profile*, July 2024, §2.7 (human-AI configuration, p. 9), §2.9 (information
  security, pp. 10–11): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- NIST glossary, "least privilege": https://csrc.nist.gov/glossary/term/least_privilege

*Indicator numbers are this course's: this lesson teaches IV.A.3.*
