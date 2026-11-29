# Lesson 3.6 · Policies across the life cycle, part 1: intake to data

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** A policy for oversight and accountability does three jobs: it says **when it applies**, **what must be
done before work moves on**, and **who decides**, with the reason written down. That is why each policy "locks onto" a
stage of the AI life cycle: at that stage, work cannot move on until the policy's step is done. This lesson covers the
first stretch of the track, from the first proposal to the data; part 2 (lesson 3.7) completes it from Build to Retire.

## The track with its locks

| Stage (seat) | Policy that locks on | Why there |
|---|---|---|
| **Plan** (developer) | **Use-case assessment** (often called intake) | Every new AI use is assessed before anyone builds it |
| **Decide** (deployer) | **Use-case assessment**, again | A bought system meets the same lock before anyone buys it |
| **Design** (developer) | **Ethics by design** | Ethical requirements are cheapest to set before any training |
| **Data** (developer) | **Data acquisition and use** | The right to use the data, and its quality, are settled before training |
| **All ten stages** | **Risk management** | A risk spotted at Plan can grow at Data and only surface at Monitor |

Build, Test, Release, Deploy, Monitor and Retire carry policies of their own (part 2).

## What each policy must contain, and how Larkfield Financial (fictional) wrote it

Larkfield issued its policy set in Month 3.

**1. Use-case assessment** (Larkfield's use-case intake standard)

| Must contain | Larkfield's version |
|---|---|
| When it applies | Every new AI use, built or bought, and every new purpose, before work starts |
| What the use case is | Purpose, users, people affected, data, markets |
| Whether AI is the right tool | Alternatives without AI; measures of success |
| A first risk tier and a legal screen | Tier 1, 2 or 3; is the use prohibited or high-risk? The tier decides how deep every later review goes |
| Who decides, on the record | Tier 1: the Executive Risk Committee; Tiers 2 and 3: the AI Governance Committee; decision and date kept |

At Larkfield: in Month 3 the customer assistant enters intake at Tier 2 and the committee approves it; in Month 8 the
same step turns three proposals away, including voice emotion analysis on collections calls. The lesson's suggestion:
add one line to the intake form, "may we use this data at all?", because a use case built on data that cannot be used
is dead before Design starts. The full data check still comes at the Data stage.

**2. Risk management** (Larkfield's AI risk management standard)

| Must contain | Larkfield's version |
|---|---|
| One method, one scale | Likelihood and severity, each scored 1 to 5 |
| Evaluation against appetite and tolerances | Per-system tolerances, such as the credit model's fairness trigger (an approval-rate ratio below 0.80 starts an investigation) |
| Who accepts the residual risk | Residual risk signed off at the level the system's tier requires |
| A register with named owners | For example, unfair declines for older applicants: 4×5 before controls, 2×5 after, owned by the Head of Data Science |
| When to look again | At every stage gate, after a material change, after an incident, and when monitoring crosses a threshold |

**The law, as of November 2026.**
- EU AI Act (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744): providers of high-risk AI systems
  must keep a quality management system documented as policies and procedures, covering among other things design,
  data management (including data acquisition), the risk management system and an accountability framework (Art. 17);
  the risk management system is a continuous, iterative process run throughout the life cycle and regularly reviewed
  (Art. 9). For Annex III uses such as credit scoring, these rules apply from 2 December 2027 (older material says
  2 August 2026).
- South Korea's AI Basic Act: operators that provide high-impact AI must establish and operate risk management
  measures, among others, and keep documents proving them (Art. 34), in force since 22 January 2026.
- NIST AI Risk Management Framework 1.0 (voluntary, United States): risk management is set through transparent
  policies, procedures and controls (GOVERN 1.4), with ongoing monitoring and periodic review (GOVERN 1.5).

**3. Ethics by design** (in Larkfield's AI policy, as its design requirements)

| Must contain | Larkfield's version |
|---|---|
| Fairness, made testable | Approval-rate ratio between groups: act below 0.80, aim for 0.90 or more |
| Explanations designed in | Specific reasons for every declined applicant |
| Human oversight designed in | The refer band, where underwriters decide; human review on request |
| Impact assessed early | An impact assessment of the people and groups affected, before any training |
| Trade-offs written down | Month 4: date of birth kept only for the age check and fairness testing, stored apart from the model's inputs, approved by the AI Governance Committee with its reasons |

**4. Data acquisition and use** (Larkfield's data acquisition standard)

| Must contain | Larkfield's version |
|---|---|
| The right to use the data, for this purpose | Open-banking transactions with each applicant's consent, for the credit decision |
| Provenance | Source, date and terms kept for every data set |
| Fitness for the purpose | Relevant, representative and complete enough for the people the model will score |
| Minimization | Spending categories that can reveal health, religion, politics or trade-union activity are blocked as the data arrives |
| A new purpose starts over | Reuse for another purpose goes back to intake: in Month 8 a plan to price life cover with loan and open-banking data is rejected there |

## The exam angle and the trap

Questions on this indicator give you a policy set and a team in a hurry, then offer a careful step from the wrong stage.
The trap is reaching for the loudest detail (attractive data, a deadline) instead of the policy that locks on first.

| Pattern | What to remember |
|---|---|
| A new use, and a step from a later stage is offered | Use-case assessment comes first: it decides go or no-go and sets the tier |
| A risk assessed once and filed | Risk management runs under every stage; it names when to look again |
| A requirement set before training (fairness, oversight, trade-offs) | That is ethics by design, at Design |
| Data reused for a new purpose | The data policy sends it back to intake |

## Key terms

- **Life-cycle policy:** an approved rule tied to a stage of the AI life cycle that says when it applies, what must be
  done before work moves on, who decides and what is recorded.
- **Use case:** a specific business purpose for which an AI system is or would be used, in a defined context and with
  defined users and affected people.
- **Use-case assessment (intake):** the step at which a proposed AI use is described, screened and given a first risk
  tier, and a named body decides whether it goes ahead.
- **Ethics by design:** building ethical requirements into an AI system's design from the start, rather than reviewing
  them only after it is built.
- **Data provenance:** the record of data's origin: where and from whom it came, how and when it was collected, and the
  rights and conditions attached to it.

## The question from the lesson

**Question 1.** A hospital network has just adopted four AI policies: use-case assessment, risk management, ethics by
design, and data acquisition and use. A week later, its data scientists propose a model that predicts which patients
will miss appointments. A broker offers three years of phone location data to sharpen the predictions, and the team
wants to start training this month. Under the new policies, what should happen FIRST?

- A. Review the broker's license terms and patient consent before buying the data
- B. Set the model's fairness measures and thresholds before any training begins
- C. Submit the proposal to use-case assessment for its purpose, people and risk tier
- D. Train a small trial model on the network's own records to test the idea first

**Answer: C.** Correct. The use-case assessment is the first lock: it captures the purpose, the people affected, the
data and the alternatives, gives a first risk tier and a legal screen, and decides whether the work goes ahead at all.
Every later policy, from the data review to the design requirements, depends on that decision and on the tier.
- **A:** Checking the license and the consent is a real requirement of the data acquisition and use policy, but it
  belongs to the Data stage and serves a use case that has already been approved. Vetting or buying data for a proposal
  nobody has assessed puts the data step ahead of the decision it depends on.
- **B:** Setting fairness measures and thresholds before training is what an ethics-by-design policy asks for, at the
  Design stage. It comes after intake has approved the use case and set its tier, and the tier decides how demanding
  those requirements must be.
- **D:** Training a trial model acts before anyone has assessed the use case, and it uses patient records for a purpose
  nobody has approved. Prototyping may be a later step that the assessment allows; it cannot take the assessment's
  place.

## Pause and answer

**Question 2.** In Month 3, Noor Haddad's office drafts Larkfield Financial's AI risk management standard. It must
cover each AI system from its first proposal until it is retired, including the credit model, which scores loan
applications. Four clauses are proposed. Which clause BEST makes the standard work across the whole life cycle?

- A. Assess each system's risks in full at intake, then file the approved assessment
- B. Reassess risks at each stage gate, after material changes and on monitoring alarms
- C. Make the data science team the owner of every risk in each model it builds
- D. Send every risk scored above medium to the Board Risk Committee for acceptance

**Answer: B.** Correct. Risk management runs under every stage, so the standard says when risks are reassessed: at each
stage gate, after a material change and when monitoring crosses a threshold. The EU AI Act describes the same idea for
high-risk systems: a continuous, iterative process run throughout the life cycle and regularly reviewed (Art. 9).
- **A:** Assessing in full at intake is a good start, but a risk scored once goes stale: the data, the model, its use
  and the law change as the system moves from Design to Monitor. Filing the assessment after approval leaves no point at
  which anyone looks at the risks again.
- **C:** Each risk needs a named owner, but owners sit where the risk arises: some in data science, others in lending,
  model validation or customer operations, where people act on the model's output. Handing one team every risk leaves
  the risks of use without an owner who can act on them.
- **D:** Escalation follows the tier and the decision rights, not a score alone. Sending every risk above medium to the
  board would swamp it with decisions that Larkfield's Executive Risk Committee and AI Governance Committee exist to
  take, while the board sets the risk appetite.

## One more for practice

**Question 3.** An online retailer is writing its AI policies. One draft rule says that before any model that affects
customers is trained, the team must set the fairness measures it will test, decide how a person can review and override
the model's outputs, and write down any trade-off between accuracy and fairness with its reasons. In which policy does
this rule BEST belong?

- A. The ethics-by-design policy, which turns principles into requirements set at design
- B. The risk management policy, which sets how risks are scored, treated and accepted
- C. The data acquisition and use policy, which governs the data a model learns from
- D. The use-case assessment policy, which decides whether a proposed use goes ahead

**Answer: A.** Correct. The rule turns fairness, human oversight and accountability into requirements set at the Design
stage, before any training. That is what an ethics-by-design policy is for: building ethical requirements into a system
from the start and writing down the trade-offs made along the way.
- **B:** The risk management policy sets the method for scoring, treating and accepting risks at every stage. Fairness
  thresholds can also serve as risk tolerances, but this rule sets design requirements that each model must meet before
  training, which is the work of ethics by design.
- **C:** Fairness depends on the data, and the data policy covers the right to use it, its provenance, its fitness and
  minimization. This rule sets what the model must achieve and how people oversee it, so it belongs with the design
  requirements rather than the rules for acquiring data.
- **D:** The use-case assessment decides whether a use goes ahead and gives it a first tier, at the Plan stage. This
  rule applies later, once a use is approved and the team designs the model, so it belongs to ethics by design.

## Primary sources

- EU AI Act, Regulation (EU) 2024/1689, Art. 9 (risk management system), Art. 17 (quality management system) and
  Art. 113(c), https://eur-lex.europa.eu/eli/reg/2024/1689/oj ; as amended by Regulation (EU) 2026/1744,
  http://data.europa.eu/eli/reg/2026/1744/oj
- South Korea, Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for Trust
  (Act No. 21311), Art. 34, official English translation,
  https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=73499
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023): Table 1, GOVERN 1.2, 1.4 and 1.5 (p. 22); Table 2,
  MAP 1.1 (p. 26) and MAP 3.5 (p. 27); Table 4, MANAGE 1.1 (p. 32), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
