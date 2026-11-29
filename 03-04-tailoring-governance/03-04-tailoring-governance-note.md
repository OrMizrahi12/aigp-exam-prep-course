# Lesson 3.4 · One size does not fit all: tailoring governance

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Every organization that builds or uses AI needs governance, but not the same amount or the same shape.
Too little leaves harm unmanaged; too much buries a small team in paperwork. Good governance is **proportionate**: as
deep and formal as the organization and the risks of each system require, and never below what the law demands. Six
factors set it. Picture each one as a dial running from **lean** (few people, simple written rules) through
**balanced** to **layered** (committees, lines of defense, formal validation and audit).

## The six dials: a start-up and a large bank

The start-up: 20 people, selling a model that reads insurance claims for insurers. The bank: a large, long-established
lender.

| | Factor | What it decides | Start-up | Large bank |
|---|---|---|---|---|
| **Dials you inherit** | **Size** | How many people governance can have | Lean: one founder owns governance | Layered: a governance office, with owners in every business line |
| | **Maturity** | How much machinery already exists to build on | Lean: starts with the basics (a list of its AI, one policy, a named owner) | Layered: builds AI checks into existing risk management, model validation and audit |
| | **Industry** | Which regulators and sector rules apply | Lean: mostly general law | Layered: supervisors who already expect strong governance |
| **Dials you choose** | **Products and services** | What the AI does, and to whom | Balanced: its model sorts claims that people are waiting on | Layered: lending and fraud models that decide about customers |
| | **Objectives** | What the business wants from AI | Balanced: insurers, its customers, ask for test evidence | Layered: efficiency without risking its license |
| | **Risk tolerance** | The acceptable variation around the risk appetite for a specific objective or activity, often a threshold | Lean: accepts more risk to move fast | Layered: accepts little, with tight thresholds and more decisions escalated |

**What to remember.** The dials move separately. Size seemed to decide everything on the first three, yet the
start-up's product and customers push two of its dials up. For each system, the program follows its most demanding
dial: a small company can need heavy controls on one product. And **no dial goes to zero**: tailoring changes how much
governance and how formal it is, never whether the law applies.

**The law scales the "how", not the "whether".**
- EU AI Act (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744), Art. 17(2), as of November 2026: a
  provider of a high-risk AI system implements its quality management system in proportion to the size of its
  organization (SMEs, including start-ups, are named), but keeps the rigor and the level of protection the Act
  requires. Art. 17(4) lets financial institutions meet most of this duty through the governance rules of EU financial
  services law, an example of the industry dial written into law.
- United States, NIST AI Risk Management Framework 1.0 (voluntary): it is built for organizations of all sizes and
  sectors, it does not set a risk tolerance for you (Section 1.2.2), and it asks each organization to determine and
  document its risk tolerances (MAP 1.5) and to set the level of its risk management activities by them (GOVERN 1.3).

## Risk appetite and risk tolerance

| | Risk appetite | Risk tolerance |
|---|---|---|
| What it is | The amount and type of risk an organization is willing to pursue or retain to meet its objectives | The acceptable variation around the appetite for one objective or activity, often expressed as a threshold |
| Who sets it | The top: at Larkfield, drafted by the Chief Risk Officer and approved by the Board Risk Committee | Turned into numbers for each system by its owners and the governance and validation functions |
| Larkfield Financial (fictional), credit model | No appetite for unlawful discrimination | An approval-rate ratio between groups below 0.80 starts an investigation |

Frameworks word these terms differently: NIST describes risk tolerance as an organization's readiness to bear risk to
achieve its objectives. For the exam, keep the pair: the appetite is the broad statement, the tolerance is the
measurable limit for one activity.

## Larkfield on the dials (Month 2)

| Factor | Larkfield | Why |
|---|---|---|
| Size | Balanced | 1,380 staff: between the two |
| Maturity | Balanced | Seasoned risk management, but AI governance only weeks old |
| Industry | Layered | A licensed lender and insurer, like the bank |
| Products and services | Layered | Its credit model decides on 950,000 loan applications a year |
| Objectives | Balanced | Speed for the chief executive, control for the risk chief |
| Risk tolerance | Split by system | Credit model layered (no appetite for unlawful discrimination, with the 0.80 trigger); customer assistant balanced (a moderate appetite for automating customer service) |

**Industry has a second side: each market brings its own regulators.** Dana Whitcomb, who runs Larkfield US, wants
Colorado's rules first, before Dublin decides. The lesson's choice: one group baseline set centrally, and each market
adds what its own law requires, so the board keeps one picture and each market meets its own law on its own clock.

## The exam angle and the trap

Questions on this indicator describe an organization by a few of its factors and offer to copy another
organization's program, to postpone governance, or to hand it to someone else.

| Option pattern | Why it fails |
|---|---|
| Copy a large organization's full framework | It fits the other organization's dials, not this one's |
| Wait until the company is bigger | No dial goes to zero; the risk exists today |
| Leave it to customers, vendors or users | Each party governs its own part; the builder governs what it builds |
| Let one factor, usually size, decide everything | Each dial is read on its own; one heavy dial calls for heavy controls |

## Key terms

- **Proportionate governance:** governance as deep and formal as the organization and the risks of each system need,
  never below what the law requires.
- **Governance maturity:** how developed an organization's existing governance, risk management and control machinery
  is, in general and for AI.
- **Risk appetite:** the amount and type of risk an organization is willing to pursue or retain to meet its objectives.
- **Risk tolerance:** the acceptable variation around the risk appetite for a specific objective or activity, often
  expressed as a threshold.

## The question from the lesson

**Question 1.** A 25-person start-up sells a tool that ranks job applicants for the recruiters of its client
companies. It has no compliance team, and its founders want governance sized for a start-up, with more added once the
company grows. An adviser suggests copying the full governance framework of a large bank, committees included. What
is the BEST approach to the start-up's AI governance?

- A. Adopt the bank's full framework with its committees, so that every risk is covered
- B. Keep governance light on everything until the company passes a size threshold
- C. Keep a small structure, and give the ranking tool bias testing and documentation
- D. Leave governance to the clients, since their recruiters make the hiring decisions

**Answer: C.** Correct. Each factor is weighed on its own. Size and maturity call for a small structure with a named
owner, but the product ranks people for jobs, a use with serious effects on them, so it needs rigorous bias testing
and complete documentation whatever the company's size. As of November 2026, the EU AI Act lists AI used to recruit or
select people among its high-risk uses (Annex III, point 4), with those rules applying from 2 December 2027.
- **A:** The bank's framework is built for a bank: thousands of staff, mature risk functions and banking supervisors.
  Copied into a 25-person company, its committees would sit empty or stall the work, and the paperwork would crowd out
  what matters most here, which is testing the ranking tool.
- **B:** Small size lowers how much structure the start-up needs, but no factor turns governance off. The tool already
  ranks real applicants, so the risk exists today, and waiting for a headcount threshold leaves today's applicants
  exposed to an untested tool.
- **D:** The clients deploy the tool and govern their own use of it, but the start-up designs, trains and tests it.
  Flaws built into the ranking can only be found and fixed by its builder, so governance of the tool itself cannot be
  handed to the clients.

## Pause and answer

**Question 2.** In Month 2, Larkfield Financial sets up its AI governance program, and Noor Haddad's team drafts the
governance papers for the credit model, which scores loan applications. The papers will guide the model's owner, its
validators and the AI Governance Committee. Four statements from the draft are below. Which statement BEST expresses a
risk tolerance?

- A. Larkfield has no appetite for unlawful discrimination in any lending decision
- B. Observed defaults must stay within 20 percent of predicted defaults in each segment
- C. Each new version must be independently validated before it is released
- D. The credit model is rated Tier 1, the highest, on Larkfield's internal risk scale

**Answer: B.** Correct. The tolerance is the acceptable variation around the appetite for one activity, usually
stated as a threshold. Here the credit model's defaults may differ from its predictions by up to 20 percent in each
segment, and a larger gap tells the validators to act.
- **A:** This is a risk appetite statement: it says which kind of risk Larkfield will not pursue at all. It sets the
  direction for every lending decision but gives the validators no measurable limit for this model; a tolerance is
  what turns it into one.
- **C:** This is a control: it sets a check that every new version must pass before release. It helps keep the model
  within its limits, but it states no amount of variation in the model's results that Larkfield will accept.
- **D:** This is a risk rating: it places the model on Larkfield's internal scale so that the right body reviews it.
  The tier sets how much scrutiny the model gets; it does not state how much variation in its results is acceptable.

## Primary sources

- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023): Section 1 (organizations of all sizes and sectors,
  p. 2); Section 1.2.2 (risk tolerance, p. 7); Table 1, GOVERN 1.3 (p. 22); Table 2, MAP 1.5 (p. 26),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- EU AI Act, Regulation (EU) 2024/1689, Art. 17(2) and 17(4) (quality management system) and Annex III, point 4
  (employment), https://eur-lex.europa.eu/eli/reg/2024/1689/oj ; as amended by Regulation (EU) 2026/1744,
  http://data.europa.eu/eli/reg/2026/1744/oj

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
