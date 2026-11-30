# Lesson 9.3 · Performing or reviewing an impact assessment

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Design stage, in the developer's seat (Domain III). An impact assessment belongs before the
decision it informs: at Design for a system you build, at Decide for a system you buy (Lesson 12.7).

**The idea.** You will meet impact assessments under many names. Each law or standard adds its own owner, trigger
and timing, but underneath all of them sits one practice, the **AI impact assessment**, and one method: scope the
system, find the people it affects and hear them, rate the harms, set a measure for each, have the residual risk
accepted by the right person, and name the triggers that send the assessment back for review.

## Many names, one method

| Name | Whose duty, and when | Where it comes from | Lesson |
|---|---|---|---|
| Data protection impact assessment (DPIA) | The controller, before processing likely to result in a high risk to people's rights and freedoms | GDPR Art. 35 | 4.4 |
| Fundamental rights impact assessment (FRIA) | Certain deployers of high-risk systems (public bodies, private bodies providing public services, deployers of credit scoring and of life and health insurance pricing), before first use | EU AI Act Art. 27; applies to Annex III systems from 2 December 2027 (as of November 2026) | 6.8 |
| Impact assessment, Colorado's 2024 model | The deployer, for each high-risk system it deploys, then every year and within 90 days of a substantial modification | SB 24-205; repealed and replaced by SB 26-189 (from 1 January 2027) before its duties began; the replacement has no impact-assessment duty | 7.2 |
| Fundamental-rights impact assessment, Korea | Operators of high-impact AI should make an effort to assess the impact on fundamental rights before providing it (an effort duty) | South Korea's AI Basic Act, Art. 35 | 7.1 |
| AI system impact assessment | Any organization; guidance on assessing and documenting impacts across the life cycle, linked to risk management and an AI management system | ISO/IEC 42005:2025 (guidance; ISO/IEC 42001 requires such an assessment) | 8.6 |

The exam also uses **AI impact assessment** as the umbrella term for the practice the competency on design and build
asks you to perform or review.

## The method in six steps (and what a reviewer asks at each)

| Step | What it settles | Larkfield's credit model v4, Month 4 (fictional) | The reviewer's question |
|---|---|---|---|
| Before step 1: timing | The assessment comes before the decision it informs | Larkfield's AI policy: an impact assessment before any training | Was it written before the go or no-go decision, or after it? |
| 1 Scope | The system, its purpose, where it runs, which laws reach it | The first draft, by data science, left out Korea; the repair added Korean applicants and Korea's AI Basic Act | Does the scope cover every market, use and law? |
| 2 People | Who the system affects, and whether they were heard | The draft said "applicants", one group; the repair names older applicants, the self-employed, non-nationals and Korean applicants, and takes in refused applicants' complaints and appeals | Are the affected groups named, and were they or their representatives heard? |
| 3 Harms | Each harm rated for likelihood and severity | Unfair declines for older applicants: likelihood 4, severity 5 | Is every harm rated, with reasons? |
| 4 Mitigate | A measure for each harm | Fairness test by age before release, with the date of birth kept for that test alone; the draft had no appeal route, the repair adds human review on request for every automatic decline | Does each harm have a measure that fits it? |
| 5 Sign off | The residual risk, accepted by the right person or body | Likelihood 2, severity still 5; for a Tier 1 system, accepted by the Executive Risk Committee on the AI Governance Committee's recommendation, before training | Who accepted the residual risk, and is that the level the risk calls for? |
| 6 Review | The triggers that send the assessment back | Each stage gate, a material change, an incident, a monitoring threshold crossed | Are review triggers named, so the assessment stays current? |

## Reviewing someone else's assessment: a worked example

A city's housing office (an invented example) built a model that ranks applicants for social housing. Its
assessment, section by section, and what a reviewer flags:

| Section | What it says | Finding |
|---|---|---|
| Dated | After go-live was approved | Written after the decision, so it could not shape it |
| People consulted | Project team and IT | No applicants and no tenants' group heard |
| Harms rated | Wrongful refusal: likely, severe | Sound |
| Residual risk accepted by | The project manager | Accepted below the level a severe risk to people's housing needs |
| Review | None planned | No trigger to assess it again |

Each flag maps to a step of the method: timing before step 1, people at step 2, the signature at step 5, triggers
at step 6. The review report names each gap and its fix, and the assessment goes back before anyone relies on it.

## The trap

The exam hides the gap inside the story, and four traps repeat:
1. **An assessment written after the decision** (or after training has started): it can only describe a choice
   already made.
2. **Nobody affected heard**: a list of harms written from the builders' notes alone.
3. **Residual risk accepted by the wrong person**: the builder, the project manager or the risk's owner signing off
   so that work can start. Owning a risk means managing it; accepting it is a decision for whoever answers for it,
   at the level the organization's rules set.
4. **No trigger to assess again**: an assessment treated as a launch document instead of a living record.

## Key terms

- **AI impact assessment**: an assessment of an AI system's possible positive and negative effects on individuals,
  groups, the organization and society, with the measures to address them.
- **Affected person**: anyone on whom an AI system's output or decision has an effect, whether or not they use the
  system.
- **Residual risk**: the risk that remains after mitigation measures are applied.
- **Reassessment trigger**: a named event that sends an impact or risk assessment back for review before work goes
  on, such as a stage gate, a material change, an incident or a monitoring threshold crossed.

## The three questions, with every option explained

**Question 1 (the case at the start).** An online lender plans a model that sets customers' credit limits. Its
product owner drafted the impact assessment from the data team's notes and wants it approved this week, so that
training can start. The draft lists harms and mitigations, but the only affected people it names are "customers",
and no one outside the team was consulted. What should the AI governance officer do FIRST?

- A. Approve now, and add the affected groups to the draft before the release gate. *Wrong.* Adding the affected
  groups later reverses the order: once the draft is approved and training starts, the design choices the
  assessment should question are already made.
- **B. Send it back to name affected groups and hear them or their representatives. Correct.** "Customers" hides the
  groups a credit-limit model can affect differently, and no one affected was heard. Repairing the people step comes
  first, because every later step depends on it.
- C. Approve once the trained model passes a bias test across customer groups. *Wrong.* A bias test is a real
  control at the Test stage; it cannot stand in for an assessment that names who could be harmed while the design
  can still change.
- D. Escalate it to the board, since only the board may approve a credit model. *Wrong.* A board sets the risk
  appetite and oversees; it does not approve each model. The missing step can be sent back now through the
  existing process.

**Question 2 (Larkfield).** Larkfield Financial is designing version 4 of its in-house credit model, a Tier 1
system. Its risk standard says residual risk is signed off at the level the system's tier requires. Suppose that in
Month 4, with the repaired impact assessment complete, Yuki Tanabe-Ross, head of data science and owner of the
age-fairness risk, offers to sign off its residual risk personally so that training starts on time. What is the
BEST response?

- A. Accept the signature, as the risk's owner knows the model and its tests. *Wrong.* The owner manages the risk
  and its controls; whether Larkfield carries what remains is decided at the tier's level. A builder accepting the
  residual risk of their own model also removes the independent challenge.
- B. Start training now, and let the committee sign off the residual risk at the release. *Wrong.* Larkfield's
  policy asks for the assessment before any training; once training starts, the design the residual risk depends on
  is set.
- C. Ask internal audit to sign it off, as audit is independent of the model team. *Wrong.* Internal audit is the
  third line: it gives independent assurance and attends the AI Governance Committee without a vote. Accepting a
  risk would make it part of the decision it later audits.
- **D. Ask the Executive Risk Committee to accept it, on the governance committee's advice. Correct.** The stem
  gives the rule, sign-off at the level the tier requires, and the link is Larkfield's: its risk standard puts that
  level for a Tier 1 system at the Executive Risk Committee, on the AI Governance Committee's recommendation. So the
  acceptance sits above the team that built the model, and comes before training starts.

**Question 3.** A hospital network built a model in house that ranks emergency patients for triage, and assessed its
impact before launch a year ago. The assessment names no review triggers. The data team has now retrained the model
on two more years of records and plans to switch the new version in next week, saying nothing else changed. What
should the AI governance team do FIRST?

- A. Switch it in, then compare triage outcomes for a month against the old version. *Wrong.* That is monitoring, a
  later control; it would test the retrained model on patients before anyone has assessed what changed.
- B. Accept the data team's statement as the review and file it with the assessment. *Wrong.* That is blind reliance
  on the team under review; new training data can shift which patients the model ranks lower.
- **C. Reassess its impact before the switch and add review triggers to the assessment. Correct.** Retraining on new
  data is a material change, so the old assessment no longer describes the system. Reassess first, and add the
  triggers so the next change sends the assessment back on its own.
- D. Switch it in, and have clinicians double-check every triage ranking for a while. *Wrong.* Extra checks are an
  oversight measure a reassessment might choose; they cannot replace it, and the missing triggers stay missing.

## Primary sources (links, not copies)

- GDPR, Regulation (EU) 2016/679, Arts. 35 and 36: http://data.europa.eu/eli/reg/2016/679/oj
- EU AI Act, Regulation (EU) 2024/1689, Arts. 9, 27 and 113, consolidated version of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Colorado SB 26-189 (replacing SB 24-205): https://leg.colorado.gov/bills/sb26-189
- South Korea's AI Basic Act (official English translation): https://www.law.go.kr/LSW/eng/engLsInfoR.do?lsiSeq=268543
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), MAP 5.1, MAP 5.2, GOVERN 1.5, GOVERN 2.3, GOVERN 5.1,
  MANAGE 1.3, MANAGE 1.4: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- ISO/IEC 42005:2025, AI system impact assessment (catalogue page; the standard is sold by ISO):
  https://www.iso.org/standard/42005

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's.*
