# Lesson 12.7 · The impact assessment on the system you selected

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Decide stage, in the deployer's seat: the system is chosen and the contract signed, and before
first use the deployer assesses what its own use will do to people.

**The idea.** The provider's documents feed the deployer's impact assessment; they cannot write it. Each part of the
assessment takes something from the provider's papers in one of three ways (reused as written, checked against the
deployer's own facts, or tested again in the deployer's context), and some parts take nothing at all, because only the
deployer knows its own population, context, staff, processes and the people affected. The steps are the six of
Lesson 9.3; ISO/IEC 42005 (Lesson 8.6) describes the same kind of assessment as guidance.

## Their papers, your assessment (Larkfield's hiring screener, Month 5)

| Step of the deployer's assessment | What the provider's papers supply | How it is used | What only the deployer knows or does |
|---|---|---|---|
| **1 Scope** | The intended purpose (instructions for use); the public EU database entry | Purpose **reused as written**; the database entry **checked** against it | Where and for what it will really be used: EU roles now, US roles only after a new assessment |
| **2 People** | Nothing usable: bias results pooled across many client employers cannot say who applies here | None | Its own applicants and who among them may be hurt (women, carers, older applicants, people with career gaps); the workers' representatives and a panel of recent applicants are heard |
| **3 Harms** | Known limits (instructions); bias results pooled across clients | Limits **reused**; pooled results **checked**, because a pooled figure can hide one employer's gap | The harms that go on its own risk register: unfair ranking of women or carers, use beyond the purpose |
| **4 Measures** | The oversight measures in the instructions | Oversight **reused**; fairness **tested again** | A test run on its own recent applicants before launch, comparing selection rates by group, then a quarterly check |
| **5 Sign-off** | Nothing: the provider signs its own conformity documents, not the deployer's risk | None | Who accepts the remaining risk under its own rules (a Tier 1 system: the Executive Risk Committee, on the AI Governance Committee's advice; owner, the HR Director) |
| **6 Review** | Change notices (30 days ahead, under the contract) | A notice is a **trigger** | The named triggers that reopen the assessment: a change notice, a new market or use, a quarterly check under the 0.80 trigger. Each sends the system back to Decide |

Larkfield Financial and Sievewell are fictional. The narrator's view: hold the sign-off until the test run is in,
because no one should accept a risk that has not been measured.

## Two legal assessments, and one that does not exist (as of November 2026)

| | What it asks | Hiring screener (private employer) | Credit model (credit scoring) |
|---|---|---|---|
| **DPIA** · GDPR Art. 35 | The controller assesses processing likely to result in a high risk, before it starts | Required (large-scale profiling of applicants) | Required |
| **FRIA** · EU AI Act Art. 27 | Certain deployers of Annex III high-risk systems assess the impact on fundamental rights before first use | Not owed | Owed (Lesson 6.8) |
| **Colorado SB 26-189** | Deployer notices and human review for decisions from 1 January 2027 | No impact-assessment duty | No impact-assessment duty |

- **Who owes a FRIA:** bodies governed by public law, private bodies providing public services, and any deployer of a
  credit-scoring or life and health insurance pricing system (Art. 27(1)). Not every deployer of a high-risk system.
- **Reuse without duplicating:** the deployer uses the provider's instructions for use for its DPIA (Art. 26(9)). Since
  the AI Omnibus (Regulation (EU) 2026/1744), a FRIA may cross-refer to the relevant sections of the DPIA or include
  them (Art. 27(4)). The AI assessment and the DPIA can point to each other, so the data, retention and transfer
  sections are written once.
- **Reliance:** a deployer may rely on earlier FRIAs or on existing impact assessments by the provider only in similar
  cases (Art. 27(2)), and must update the assessment when its elements change.
- **Dates:** the high-risk rules, the FRIA included, apply to Annex III systems from 2 December 2027.

## The four traps

1. **The vendor's assessment adopted as the deployer's own.** It describes other people and other uses.
2. **A FRIA confused with a DPIA, or assumed for every deployer.** The DPIA protects personal data and is the
   controller's; the FRIA covers all fundamental rights and is owed only by the deployers listed above.
3. **An assessment done once at purchase and never updated.** Without named triggers it goes stale.
4. **The people affected never consulted.** Only the deployer can reach its own applicants, staff and their
   representatives.

## Questions

**Question 1 (the opening question).** Once the EU AI Act's high-risk rules apply, a Dutch health insurer will price
its policies with a vendor's AI system. The vendor hands over its instructions for use and its own impact assessment,
built on data about other insurers' customers. A month before launch, the head of compliance proposes adopting the
vendor's assessment as the insurer's own. What is the BEST course for the insurer?

- A. Adopt the vendor's assessment, since the Act lets deployers rely on earlier ones
- B. Do its own fundamental rights assessment, checking the vendor's papers as inputs
- C. Do only a DPIA, since fundamental rights assessments are for public bodies
- D. Ask the vendor to reissue its assessment under the insurer's name and launch date

**Key: B.**
- A: The AI Act lets a deployer rely on earlier assessments, including the provider's, only in similar cases. This one
  describes other insurers' customers and processes, so the insurer's own people, use and oversight are missing.
  Adopting it is blind reliance on a vendor.
- B (correct): Pricing health insurance is a listed high-risk use whose deployers must assess the impact on fundamental
  rights before first use. The vendor's instructions and assessment feed that work, but each claim is checked against
  the insurer's own customers, processes and oversight.
- C: A DPIA is likely needed too, but it does not replace the rights assessment. As of November 2026 the FRIA reaches
  public bodies, private bodies providing public services and every deployer of credit scoring or life and health
  insurance pricing, so this private insurer owes one.
- D: Putting the insurer's name and date on the vendor's document changes nothing about its content: it still
  describes other insurers' customers. It is the same blind reliance as adopting it, dressed up as the insurer's own
  work.

**Question 2 (pause and answer).** A Czech logistics company will use a vendor's high-risk AI system to rank its
drivers for promotion. The company's impact assessment is complete and leaves some remaining risk of unfair rankings
for older drivers. The vendor's account manager offers to sign off that remaining risk on the vendor's behalf, so the
company can launch next week. What is the BEST response to the offer?

- A. Accept the offer, since the vendor's conformity assessment already covers the risk
- B. Accept the offer, provided the contract makes the vendor liable for harm to drivers
- C. Have the company's risk owner accept that risk at the level its rules set
- D. Ask the drivers' representatives to approve the remaining risk before launch

**Key: C.**
- A: The conformity assessment shows the product meets the Act's requirements before it reaches the market. It says
  nothing about this company's drivers, processes or oversight, which is where the remaining risk comes from.
- B: A liability term can move some of the cost of harm to the vendor, and the contract may well need one. It does not
  make the vendor the owner of a risk that comes from the company's own use, and the company's duties as deployer stay
  with it.
- C (correct): The remaining risk arises from how the company uses the system on its own drivers, so it is accepted by
  the company's own risk owner, at the level its risk rules set, and recorded with the assessment. The vendor's view
  can inform that decision, not make it.
- D: Employers using a high-risk system at work must inform workers' representatives, and hearing them is good
  practice. Being informed or consulted is not the same as accepting a risk: that decision belongs to the accountable
  owner inside the company.

**Question 3 (pause and answer).** Suppose that in Month 7, Larkfield's HR team wants the hiring screener to start
ranking applicants for roles in Denver, New York City and Chicago. The Month 5 impact assessment covered EU roles only.
HR argues that the system is the same, so the existing assessment can stand unchanged. What should the governance team
do FIRST?

- A. Reopen the scope and people steps for the new places, applicants and laws
- B. Start ranking US roles now and add them to the screener's next quarterly check
- C. Ask Sievewell to confirm in writing that the model works the same for US applicants
- D. Commission a fundamental rights impact assessment before any US role is ranked

**Key: A.**
- A (correct): A new market is one of the assessment's own triggers. New places bring new applicants and new laws,
  including New York City's bias audit and notices, and Colorado's notices and human review from January 2027, so scope
  and people are reassessed before any US role is ranked.
- B: Monitoring is part of the plan, but a quarterly check looks back at decisions already made, so it finds harm only
  after US applicants have been ranked. It also skips the legal steps that must come before first use in New York City.
- C: Sievewell can supply documentation, and its answer may be useful input. An assurance from the provider is not
  evidence about Larkfield's US applicants or its US obligations: relying on it alone is blind reliance on a vendor.
- D: The fundamental rights impact assessment is an EU AI Act duty, and as of November 2026 a private employer using a
  hiring tool does not owe one. For US roles the relevant rules are local and state laws, which the reopened assessment
  must map.

## Key terms

- **AI impact assessment:** an assessment of an AI system's possible positive and negative effects on individuals,
  groups, the organization and society, with the measures to address them.
- **Instructions for use:** the information a provider gives deployers about a high-risk system's intended purpose,
  performance, limits, oversight measures and maintenance.
- **Data protection impact assessment (DPIA):** the assessment the GDPR requires of a controller before processing that
  is likely to result in a high risk to people's rights and freedoms.
- **Fundamental rights impact assessment (FRIA):** the assessment certain deployers of high-risk systems must make
  before first use, of the system's effects on the fundamental rights of the people it may affect.
- **Residual risk:** the risk that remains after mitigation measures are applied.

## Primary sources (links only)

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 13, 26(1), (2), (5), (7), (9), 27, 49 and 113, Annex III points 4 and
  5, as amended by Regulation (EU) 2026/1744: https://eur-lex.europa.eu/eli/reg/2024/1689/oj and
  https://eur-lex.europa.eu/eli/reg/2026/1744/oj
- Regulation (EU) 2016/679 (GDPR), Art. 35: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Colorado SB 26-189, Automated Decision-Making Technology: https://leg.colorado.gov/bills/sb26-189
- New York City, automated employment decision tools (Local Law 144 of 2021):
  https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page
- NIST AI 100-1, *AI Risk Management Framework (AI RMF 1.0)*, MANAGE 1.3 and 1.4; Appendix A, third-party entities
  (p. 37): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- ISO/IEC 42005:2025, *AI system impact assessment* (catalogue page; the standard is sold by ISO):
  https://www.iso.org/standard/42005

*Indicator numbers are this course's: this lesson teaches IV.B.1.*
