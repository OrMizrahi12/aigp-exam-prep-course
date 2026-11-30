# Lesson 9.6 · Finding and managing design and build risks

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Design stage, in the developer's seat (Domain III), before any training starts. A risk found
here costs a change to the plan; the same risk found after release costs harm to people, an incident and a fix.

**The idea.** Name where the risks of a design come from, find them with the right methods, rate each one on two
scales, treat them in a fixed order, and have what remains accepted on purpose by someone with the authority to
accept it. Lessons 2.8 and 2.9 introduced the harms and the kinds of bias, 3.6 Larkfield's risk management
standard, 9.3 the impact assessment that feeds this work; Section 10 takes training and testing risks in depth.

## Six families of design and build risk

The risks come from **contributing factors**, some inside the developer's own choices and some in the world around
the system.

| Family | Internal or external | What it is | Larkfield's credit model (fictional) |
|---|---|---|---|
| Proxies and built-in bias | Internal | A feature or target that stands in for a protected trait and reproduces its effect | Version 4 cut the device type and the hour of day of the application, because both can act as proxies for income or age |
| Feedback loops | Internal | The system's decisions shape the data the next version learns from, so a skew repeats and can grow | Repayment outcomes exist only for applicants Larkfield approved |
| Explanation and oversight gaps | Internal | No specific reason can be given to the person refused, or the human check does not really check | Risks R-02 (vague decline reasons) and R-05 (underwriters rubber-stamp referrals) |
| Brittleness and drift | External | The system fails on cases unlike its training, or as the world shifts after release | Risk R-04 (drift makes the model under-predict default) |
| Security and misuse | External | Gaming, copying the model, uses nobody intended | Month 6 security tests: income gaming, model extraction through repeated applications |
| Vendor and data dependencies | External | A supplier's data or model changes under you | Risk R-03 (an upstream data change corrupts inputs) |

A risk nobody names gets no measure, so each family is a prompt for the risk list.

## How design and build risks are found

| Method | The question it answers | Where it sits | At Larkfield |
|---|---|---|---|
| Use-case evaluation | Is AI the right tool for this problem at all? (Lesson 9.2) | Plan | UC-005, the v4 use case |
| Stakeholder mapping | Who does the system touch, and who was heard? | Design | The repaired impact assessment names older applicants, the self-employed, non-nationals and Korean applicants (Lesson 9.3) |
| Design review | Does the plan meet policy and answer the risk list? | Design | Each design link checked against the AI policy (Lesson 9.4) |
| Threat modeling | Who could attack it, how, and with what impact? | Design | Done for the assistant's tools in Month 11 (Lesson 11.3) |
| Benchmarking | Is the new model better than a baseline? | Build | v4's out-of-time AUC 0.82 against 0.79 for v3.2 |
| Red teaming and security testing | Can a determined team make it fail or misbehave? | Test | v4's security tests in Month 6 |
| Pre-deployment pilot | How does it behave on real cases, small and supervised, before anyone relies on it? | Before release to use | v4's four-week shadow run from Month 7 |

## Rate: the probability-severity matrix

Each risk gets a **likelihood** and a **severity**, here each scored 1 to 5 as in Larkfield's risk register. Ranked on
both scales at once, a risk high on both is treated first; a frequent but minor risk, or a severe but rare one, comes
later, and every rated risk still gets a treatment. NIST's framework describes risk as a combination of an event's
probability and the magnitude of its consequences.

## Treat: the risk mitigation hierarchy

| Order | Response | What it does | Example |
|---|---|---|---|
| 1 | **Avoid** | Removes the cause: the feature, the data or the use | v4's date of birth is never a model input; two proxy features cut |
| 2 | **Reduce** | Lowers likelihood, severity or both: tests, controls, human review | A fairness test by age gates the release; human review on request |
| 3 | **Transfer or share** | Moves the cost to an insurer or partner | Insurance pays claims; the harm to people and the developer's duty stay |
| 4 | **Accept** | Signs off what remains, on purpose, at the right level | Residual risk accepted for a Tier 1 system by the Executive Risk Committee |

The law and the frameworks take the same line. **As of November 2026**, the EU AI Act asks the provider of a
high-risk system to eliminate or reduce risks through design first, then add mitigation and control measures, then
give deployers information and, where appropriate, training, until the residual risk is acceptable (Art. 9(5)); for
Annex III uses such as credit scoring these rules apply from 2 December 2027 (Art. 113, as amended), and Larkfield's
story is set after that date. NIST's AI Risk Management Framework lists the responses as mitigating, transferring,
avoiding or accepting (MANAGE 1.3), prioritizes treatment by impact and likelihood (MANAGE 1.2) and asks that
negative residual risks be documented (MANAGE 1.4). ISO/IEC 23894 gives AI-specific guidance for running this risk
process (it adapts ISO 31000 to AI).

## Larkfield's five credit-model risks (fictional; likelihood × severity)

| Risk | Inherent | Treatment | Residual | Owner |
|---|---|---|---|---|
| R-01 Unlawful discrimination against older applicants | 4 × 5 | Avoid: date of birth never an input. Reduce: fairness test by age before release; human review on request | 2 × 5 (a wrongful decline still shuts a person out of credit) | Yuki |
| R-02 Decline reasons too generic for explanation duties | 4 × 4 | Reduce: a specific reason drawn from each score | 2 × 4 | Luca |
| R-03 Upstream data change corrupts inputs | 3 × 4 | Reduce | 2 × 4; it happened anyway in Month 9 (INC-003, about 410 wrongful declines) | Yuki |
| R-04 Drift makes the model under-predict default | 3 × 4 | Reduce: monitoring with a watch level (0.10) and an action level (0.25) that sends the model back to the Data stage | 2 × 3 | Ilse |
| R-05 Underwriters rubber-stamp referrals (automation bias) | 4 × 3 | Reduce: the underwriters' course on automation bias | 3 × 3 (training lowers it only a little) | Marcus |

**Month 6, the order tested.** v4's bias test found an approval-rate ratio of 0.76 for applicants aged 60 and over,
under the 0.80 trigger; the cause was a design choice, pension income treated as unstable in the income-stability
feature. Luca, the product owner, wanted to release first; Ilse, the Head of Model Validation, refused. Larkfield's
risk appetite has no room for unlawful discrimination, so the risk could not be accepted, only treated: the fix
brought the ratio to 0.88, above the trigger. The residual risk is then accepted, for a Tier 1 system, by the
Executive Risk Committee on the AI Governance Committee's recommendation, inside the appetite the Board Risk Committee
approved; never by the builders or by the product owner whose launch depends on it.

**Residual risk is a smaller risk, still real.** It is reviewed at each stage gate, on a material change, after an
incident and when a monitoring threshold is crossed (Lesson 9.3).

## The trap

Three traps repeat in this indicator's questions:
1. **The wrong order**: accepting or transferring a risk before anyone tried to avoid or reduce it. A warning in the
   instructions, an insurance policy or a contract clause is a later rung.
2. **The wrong signature**: residual risk accepted by the builder or the product owner, instead of the body that
   answers for that level of risk.
3. **Risk taken as gone**: residual risk treated as zero, or a risk rated once and never reviewed.

## Key terms

- **Probability-severity matrix**: a grid that rates each risk by its likelihood and its severity, so risks can be
  compared and prioritized.
- **Risk mitigation hierarchy**: an ordered set of responses to risk, preferring to avoid a risk, then to reduce it,
  then to transfer or share it, and only then to accept what remains.
- **Residual risk**: the risk that remains after mitigation measures are applied.
- **Proxy variable**: a feature that is not a protected characteristic itself but correlates with one closely enough
  to reproduce its effect (for example, a postal code standing in for ethnicity).
- **Red teaming**: a structured exercise in which a team deliberately tries to make a system fail, misbehave or cause
  harm, in order to find weaknesses before others do.
- **Threat modeling**: a structured analysis of how a system could be attacked, by whom and with what impact, to
  decide which defenses it needs.

## The three questions, with every option explained

**Question 1 (the opening case).** A software company is designing a model that ranks job applicants for its
business clients. A design review finds that one planned feature, years since graduation, correlates closely with
applicants' age. The product manager proposes keeping the feature and adding a warning to the clients' instructions
for use. What should the AI governance officer recommend as the BEST response?

- A. Keep it and rely on the warning, since clients make the final decision. *Wrong.* A warning is the weakest
  response, after designing the risk out and adding controls; the age proxy would still shape every ranking, for
  every client.
- **B. Remove or replace the feature, then test whether a proxy effect remains. Correct.** Found at Design, the cause
  can be removed with a change to the plan, so the hierarchy starts with avoiding it; the test then checks that no
  other feature carries the same effect.
- C. Keep it and buy insurance that covers applicants' discrimination claims. *Wrong.* Insurance transfers the cost
  of claims; applicants are still ranked unfairly, and the developer keeps its duties.
- D. Accept the risk now and measure age effects once clients use the model. *Wrong.* Accepting before avoiding or
  reducing reverses the order, and waiting for clients' use lets a known design risk reach real applicants.

**Question 2.** A city council's software team is designing a model that routes tenants' repair requests in
council housing. Before any training, a risk workshop rated four design risks, each for likelihood and severity on a
scale of 1 to 5. Which risk should the team treat FIRST?

- A. Cosmetic repairs sent to the wrong crew, rated likelihood 5 and severity 1. *Wrong.* The most frequent, but each
  case does little harm, so it ranks low on the matrix.
- B. Winter heating faults queued behind routine jobs, rated likelihood 2 and severity 4. *Wrong.* Severe but rare: it
  is treated next, after the risk that is high on both scales.
- C. Duplicate requests for one fault opened twice, rated likelihood 3 and severity 2. *Wrong.* Possible and minor, it
  waits behind the risks rated higher on both scales together.
- **D. Mold reports from family homes left waiting, rated likelihood 4 and severity 4. Correct.** Ranked on both scales
  at once, it is the highest: likely, and serious when it happens.

**Question 3.** A bank's data science team has built a model that flags suspicious card payments for its fraud
staff. Before staff rely on it, the team wants to see how it behaves on real payments in one branch, with every flag
still checked by a person. Which method BEST describes the team's plan?

- **A. A pre-deployment pilot: a small, supervised trial of the model in daily work. Correct.** Real cases, a small
  scope and people checking every output, before anyone relies on it.
- B. Benchmarking that compares the model with the current rules on a held-out test set. *Wrong.* Benchmarking compares
  scores with a baseline on a fixed data set, away from real work.
- C. A red-team exercise in which testers deliberately try to make the model fail. *Wrong.* A red team hunts for
  failures on purpose; this plan watches normal use.
- D. Threat modeling that maps who could attack the model, how, and with what impact. *Wrong.* Threat modeling is an
  analysis of attackers and attacks, with no trial on real cases.

## Lesson chapters

0:00 Opening · 0:34 Where we are · 0:48 A case to start · 1:14 Where risks come from · 3:17 Rate and treat · 4:50 Larkfield's register · 6:28 The exam angle · 7:07 Pause and answer · 8:15 Summary and key terms

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689, Arts. 9 and 113, consolidated version of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), section 1.1, MAP 4.1, MAP 5.1, MEASURE 2.3, MEASURE 2.7,
  MANAGE 1.2, MANAGE 1.3, MANAGE 1.4: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- ISO/IEC 23894:2023, AI — Guidance on risk management (catalogue page; the standard is sold by ISO):
  https://www.iso.org/standard/77304.html

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's.*
