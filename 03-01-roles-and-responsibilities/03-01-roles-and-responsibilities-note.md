# Lesson 3.1 · Who does what: roles and responsibilities

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Everyone helps with an AI system, and one person answers for each decision. A governance program works
when every seat knows its duty and every decision has exactly one accountable owner. Larkfield Financial, the course's
company, is fictional.

## The ten seats and their duties

| Seat | Line | Main duty | At Larkfield (Month 2) |
|---|---|---|---|
| **Board** (often through a risk committee) | Oversight | Approves the AI risk appetite, receives regular AI risk reports, oversees the program; does not sign off individual models | Margit Ekholm chairs the Board Risk Committee; quarterly AI risk report |
| **Executives** | Management | Turn the appetite into a funded program, appoint the people who run it, take the riskiest decisions; one of them is the executive sponsor | Adaeze Nwankwo, Chief Risk Officer, sponsors AI governance and chairs the Executive Risk Committee, which approves Tier 1 systems |
| **Product (business owner)** | First | Runs the system and owns its risks in use | Luca Benedetti owns the credit model as a business system |
| **Data science** | First | Builds, tests and retrains models; responsible for that work | Yuki Tanabe-Ross's team |
| **Procurement** | First (support) | Runs the purchase of systems the organization does not build | Henrik Lindqvist's team |
| **AI governance lead** | Second | Writes the AI policy, runs reviews, challenges the owners | Noor Haddad, Head of AI Governance; chairs the AI Governance Committee |
| **Legal** | Second | Checks the law that applies to each system and its contracts | Teresa Valadares's team |
| **Privacy** | Second | Checks the use of personal data | Elif Demirci, Data Protection Officer |
| **Security** | Second | Checks how a system could be attacked and how it is protected | Greg Wilk's team |
| **Internal audit** | Third | Gives the board independent assurance that the whole setup works; reports to the board; never runs what it audits | Siobhán Keane; attends the AI Governance Committee as a non-voting observer |

**The three lines.** The first line runs the systems and owns their risks. The second line sets the rules, advises
and challenges the first. The third line, internal audit, checks independently and reports to the board. The lines are
roles, not steps in a sequence.

## The responsibility matrix (Larkfield, Month 2)

R = responsible (does the work) · A = accountable (answers for the outcome and signs it off; exactly one per decision)
· C = consulted (before) · I = informed (after).

| Decision | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Set the AI risk appetite | Adaeze, chief risk officer | Board Risk Committee | Noor, AI governance | All executives |
| Approve a Tier 1 system | AI Governance Committee (reviews, recommends) | Executive Risk Committee | Legal, privacy, security | Board Risk Committee |
| Change the credit model | Yuki, data science | Luca, product owner | Ilse Vermeulen (model validation), Elif (privacy) | Noor, AI governance |
| Buy the hiring screener | Henrik, procurement | Odette Marchand, HR Director (owns hiring) | Teresa, Elif, Greg | Noor, AI governance |
| Audit AI governance | Internal audit team | Siobhán, internal audit | Noor, AI governance | Board Risk Committee |

Accountability changes with the decision: the board for the appetite, the executive risk committee for a Tier 1
approval, the business owner for a system in use or a purchase, audit for the audit.

**Why audit does not vote.** If internal audit voted to approve a system today, it would be auditing its own decision
later, and an audit of your own decision proves nothing.

## Where it is written (checked November 2026)

| Source | What it asks |
|---|---|
| NIST AI Risk Management Framework 1.0 (United States, voluntary) | GOVERN 2.1: roles, responsibilities and lines of communication for AI risk documented and clear. GOVERN 2.3: executive leadership takes responsibility for decisions about AI risks |
| ISO/IEC 42001:2023 (international, certifiable) | Under Leadership, top management assigns and communicates roles, responsibilities and authorities (clause 5.3) |
| EU AI Act, Art. 26(2) | Deployers of high-risk AI systems assign human oversight to people with the necessary competence, training, authority and support. Applies from 2 December 2027 for the high-risk uses listed in Annex III (as amended in 2026; 2 August 2028 for product systems under Annex I) |
| The Institute of Internal Auditors, Three Lines Model (2020; restated July 2026) | Management (first line) owns and manages risk; second-line roles give expertise, monitoring and challenge; internal audit gives independent assurance and advice without taking management responsibility |

## Key terms

- **Three lines model:** first line owns and manages risk, second line advises and challenges, internal audit assures
  independently.
- **Responsibility matrix (RACI):** a grid naming, for each decision, who is responsible, accountable, consulted and
  informed.
- **Accountable:** the one person or body that answers for a decision's outcome and signs it off; one per decision.
- **Executive sponsor:** the senior executive who champions the AI governance program, secures its resources and
  answers for it.
- **Risk appetite:** the amount and type of risk an organization is willing to pursue or retain to meet its
  objectives.

## The trap

The options in a roles question are real people in the wrong seat. Four recur: the governance function owning every
system (it sets rules and challenges; owning would leave nobody to challenge), the builders owning the business
decision (they do the work; the business answers for it), shared accountability (two or three accountable means each
can wait for the others), and audit helping to run what it audits (it must stay independent). Ask who owns it, who
checks it and who audits it, then let the qualifier pick.

## The question from the lesson

**Question 1.** In Month 2, Larkfield Financial is writing its first responsibility matrix for AI. Yuki Tanabe-Ross's
data science team builds and retrains the credit model. Luca Benedetti owns lending as a product. Noor Haddad heads AI
governance. Siobhán Keane heads internal audit. Who is the MOST appropriate person to name as accountable for the
credit model's risks?

- A. Noor Haddad, who heads AI governance and sets the AI risk policy
- B. Yuki Tanabe-Ross, whose team builds the model and understands it best
- C. Luca Benedetti, who owns lending, the business the model serves
- D. Siobhán Keane, whose internal audit team checks the model's controls

**Answer: C.** Correct. In the three lines model, management in the first line owns and manages risk. Luca owns
lending, the business the credit model serves, so he answers for the model's risks in use; data science, governance
and audit build, challenge or check.
- **A:** Noor's second-line team writes the AI policy, reviews systems and challenges their owners. If governance also
  owned each system's risks, nobody independent of the owner would be left to challenge them, so the head of AI
  governance is responsible for the review or consulted, and never the owner.
- **B:** Yuki's team builds and retrains the model, so it is responsible for that work. Knowing a model best does not
  make a team answerable for the business decisions made with it: the lending business that relies on the model owns
  its risks.
- **D:** Internal audit gives independent assurance on whether governance and controls work. Owning the model's risks
  would have Siobhán audit her own area, and the third line's value rests on its independence from management
  responsibilities.

## Pause and answer

**Question 2.** A city council is about to launch an AI tool that ranks applications for housing repair grants. Its
draft responsibility matrix marks three people as accountable for the tool's outcomes, so that no one is left out: the
head of housing services, the council's AI governance lead and its chief data officer. What is the BEST change to the
draft?

- A. Keep all three accountable, and have them agree every decision together
- B. Name the head of housing services as accountable, the rest responsible or consulted
- C. Make the AI governance lead accountable, because the tool is an AI system
- D. Add the head of internal audit as a fourth accountable, to check the other three

**Answer: B.** Correct. One accountable party per decision, and here it is the owner of the grant service, because
that service runs the tool and answers for its outcomes. The AI governance lead and the chief data officer keep real
roles as responsible or consulted.
- **A:** Shared accountability sounds thorough, but a responsibility matrix names exactly one accountable person or
  body per decision. With three, each can wait for the others, nobody clearly answers when something goes wrong, and
  decisions stall.
- **C:** The AI governance lead reviews, sets rules and challenges. Making the second line accountable for a service's
  outcomes takes ownership away from the people who run it; that the tool is an AI system does not move its business
  ownership to governance.
- **D:** Internal audit must stay independent of the decisions it later audits, so it is never accountable for a
  management decision. Adding a fourth accountable party also makes the shared-accountability problem worse.

## Primary sources

- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Table 1, GOVERN 2.1 and 2.3,
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI Resource Center, crosswalk list: NIST AI RMF to ISO/IEC 42001 crosswalk (provided by Microsoft; maps the
  final draft, ISO/IEC FDIS 42001; listed, not endorsed, by NIST),
  https://airc.nist.gov/docs/NIST_AI_RMF_to_ISO_IEC_42001_Crosswalk.pdf ;
  ISO/IEC 42001:2023 catalogue page, https://www.iso.org/standard/42001
- EU AI Act, Regulation (EU) 2024/1689, Art. 26 on the Commission's AI Act Service Desk,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-26 ; application dates as amended by Regulation (EU)
  2026/1744, http://data.europa.eu/eli/reg/2026/1744/oj
- The Institute of Internal Auditors, Three Lines Model: Assurance and Advice in Support of Effective Governance
  (Statement of Position, July 2026),
  https://www.theiia.org/globalassets/site/resources/statements-of-position/tlm_assurance_advice_support_effective_gov_en.pdf

*Indicator numbers are this course's (this lesson: I.B.1). Questions are original exam-style questions written for
this course.*
