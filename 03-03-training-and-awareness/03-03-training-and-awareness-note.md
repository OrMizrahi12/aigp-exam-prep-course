# Lesson 3.3 · Training and awareness for every stakeholder

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** One course for everyone fits almost nobody. A training and awareness program starts from the
**audiences**: who builds, approves, oversees or uses AI, and what each must know about three things: **terminology**
(the words that let people talk about AI), **strategy** (why and where the organization uses it) and **governance**
(the rules, roles and duties around it). Everything serves **AI literacy**: the skills, knowledge and understanding to
make informed decisions about AI and to recognize its opportunities, risks and possible harms.

## Who needs to know what (Larkfield Financial, fictional)

| Audience | Terminology | Strategy | Governance |
|---|---|---|---|
| **Board** | Enough to question a confident claim | Where AI earns money and where it could hurt customers | Sets the risk appetite and oversees it |
| **Executives** | The same basics as the board | The trade-offs behind each investment | Own the risks and fund the program |
| **Builders** (data scientists, engineers) | Deep and technical: they choose the data and the tests | The purpose each system is built for | The policies that bind their work |
| **Frontline users** (underwriters with the credit model, recruiters with the hiring screener, contact-center agents with the customer assistant) | What their tool does and what it cannot see | Which uses are approved | When to challenge an output, and whom to tell |
| **All staff** | What counts as AI | Why Larkfield uses it | The rules for safe use, including how to report a problem |

**Training and awareness are two layers.** The bottom line of the table is **awareness**: short, repeated messages
for everyone. The lines above are **role-based training**: deeper, and built for a job. People get both: a recruiter
who joins next month gets the frontline training for her job and the all-staff awareness.

**Design steps.** Find the audiences (the inventory and the responsibility matrix say who touches which system); set
what each must know in the three areas; choose a format and depth that fit each (a board briefing is not a technical
course); track completion and check understanding, since a completion rate proves attendance, not literacy; refresh
when a system, a law or an incident changes what people need to know.

## Larkfield's program (Month 2)

- **One group got special weight.** The 85 underwriters review every application the credit model refers to them, so
  their course covers **automation bias**: the tendency to over-rely on a system's output and accept it without enough
  scrutiny. With budget for only one deep course, the underwriters come first: they are the human check on the
  referred cases, and a check that always agrees with the model checks nothing.
- **The all-staff awareness had a trigger.** In Month 1 an employee pasted a customer's arrears details into a public
  AI chat tool, so the module says what never goes into one. The AI champions repeat the messages in each business
  line, and completion is tracked against a 95 percent target.

## The legal duty: AI literacy

| Element | EU AI Act, Article 4, as of November 2026 |
|---|---|
| **Who must act** | Providers and deployers of **any** AI system, at any risk level (not only high-risk systems) |
| **What they do** | Take measures to support AI literacy |
| **For whom** | Their staff, and others who operate or use AI systems on their behalf |
| **Fitted to** | People's technical knowledge, experience, education and training; the context of use; the people the systems are used on |
| **Not required** | A set level of literacy for any individual: the duty is about measures, not results per person |
| **Since when** | Article 4 has applied since 2 February 2025. Its current wording took effect on 27 July 2026 (Regulation (EU) 2026/1744, the AI Omnibus). From 2 February 2025 to 26 July 2026 it required providers and deployers to ensure, to their best extent, a sufficient level of AI literacy, which is the wording older study material may still use |

The Commission and the Member States must support providers and deployers in meeting the duty, and the Commission
publishes practical examples.

**Outside the EU.** In the United States, the NIST AI Risk Management Framework 1.0 asks that an organization's
personnel **and partners** receive AI risk management training so they can perform their duties (GOVERN 2.2). Both
texts reach beyond employees to people who work with AI on the organization's behalf.

## The exam angle and the trap

Questions on this indicator usually describe a program that fails someone:

| What the scenario shows | What is wrong |
|---|---|
| One course for every employee, and failures in different groups | No audience analysis: assess who needs what first |
| A high completion rate offered as proof that people understand | Completion proves attendance, not understanding |
| Training only for the people who work with high-risk systems | The EU literacy duty covers every AI system |
| A vendor or provider expected to train the deployer's staff | Deployers carry the duty for their own staff too |

**The trap.** "More training for everyone fixes it." A longer course for all repeats the mistake; the fix starts with
the audiences.

## Key terms

- **AI literacy:** the skills, knowledge and understanding that let people who build, use or are affected by AI make
  informed decisions about it and recognize its opportunities, risks and possible harms.
- **Role-based training:** instruction that gives one group of people who build, approve, oversee or use AI the
  knowledge and skills its role requires, with content and depth set for that audience.
- **Awareness:** short, repeated communication that keeps everyone aware of the AI in use, the rules for using it and
  how to raise a concern or report a problem.
- **Automation bias:** the tendency of people to over-rely on a system's output and to accept it without enough
  scrutiny.
- **AI literacy duty (EU):** Article 4 of the EU AI Act: providers and deployers of any AI system take measures to
  support the AI literacy of their staff and others operating AI on their behalf.

## The question from the lesson

**Question 1.** A hospital group in the EU uses an AI tool that drafts discharge letters, which doctors check and
sign. To train its 4,000 staff, it gave everyone the same one-hour online course on what AI is, and 98 percent
completed it. A year later, an internal review finds that board members cannot name the tool's main risks and that
doctors sign most drafts without changes. What should the head of AI governance do FIRST?

- A. Extend the course to three hours and have every employee repeat it each year
- B. Identify each audience's role with the tool and set what each one must learn
- C. Require doctors to edit every draft by hand so that no letter goes out unchanged
- D. Send the doctors on a technical course about how the tool's model was trained

**Answer: B.** Correct. Both findings come from one course for everyone. Working out who does what with the tool, and
what each audience must know about terminology, strategy and governance, is the assessment every later fix depends on.
- **A:** More of the same course keeps the cause of both findings: one content for every audience. Making it longer
  still gives the board no view of the tool's risks and still does not teach doctors how to check a draft.
- **C:** Forced edits are a control on the output, chosen before anyone has assessed the gap. The board would still be
  unable to name the risks, and doctors who edit without knowing the tool's limits gain little.
- **D:** This tempts because the harm shows at the doctors. But how a model was trained is the builders' content;
  doctors need to know how to check a draft and resist automation bias, and the board stays untrained.

## Pause and answer

**Question 2.** Larkfield Financial, an EU-based lender and insurer, is designing its AI literacy program in Month 2.
It builds its own credit model and uses a bought hiring screener, a customer assistant on a general-purpose model and
a face-match identity check. A manager proposes training only the staff who work with systems the EU AI Act treats as
high-risk, since that is where the Act's duties are heaviest. What is the BEST response to the manager's proposal?

- A. Accept it, since the EU literacy duty applies only where a system is high-risk
- B. Replace it with one course that all staff take, the same for every role
- C. Cover staff who use any of its AI systems, with depth set by role
- D. Leave literacy to the vendors, since providers carry the duty for their systems

**Answer: C.** Correct. As of November 2026, Article 4 covers providers and deployers of every AI system, whatever its
risk level, and the measures should fit each group's knowledge and context, so the program reaches all users at a
depth set by role.
- **A:** Article 4 of the EU AI Act is not limited to high-risk systems. As of November 2026 it applies to providers
  and deployers of any AI system, so staff using the customer assistant or the identity check are covered too.
- **B:** This fixes the scope but drops the depth. The duty asks for measures that take account of people's
  knowledge, experience and the context of use, and one course cannot fit the board and the underwriters alike.
- **D:** Larkfield deploys the bought systems, and Article 4 puts the literacy duty on deployers as well as providers,
  for their own staff and people acting for them. No vendor can meet that duty on Larkfield's behalf.

## Primary sources

- EU AI Act, Regulation (EU) 2024/1689, Art. 4 (AI literacy) and Art. 3(56) (definition), consolidated text of 27 July
  2026, on the Commission's AI Act Service Desk: https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4 ·
  official text: https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2026/1744 (Digital Omnibus on AI), in force 27 July 2026: http://data.europa.eu/eli/reg/2026/1744/oj
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Table 1, GOVERN 2.2 (p. 23):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
