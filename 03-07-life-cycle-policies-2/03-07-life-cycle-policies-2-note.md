# Lesson 3.7 · Policies across the life cycle, part 2: build to incident

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Part 1 (lesson 3.6) locked four policies onto the track: use-case assessment, ethics by design, data
acquisition and use, and risk management under every stage. This lesson completes the stretch from Build to Retire
with five more policies. Then it adds what every policy stands on: the **AI inventory**. A policy can only govern the
systems somebody has listed.

## The finished track

| Stage (seat) | Policy that locks on | Why there |
|---|---|---|
| **Plan** (developer) | **Use-case assessment** (part 1) | Every new AI use is assessed before anyone builds it |
| **Design** (developer) | **Ethics by design** (part 1) | Ethical requirements are cheapest to set before any training |
| **Data** (developer) | **Data acquisition and use** (part 1) | The right to use the data, and its quality, are settled before training |
| **Build** (developer) | **Development** | Every version must be checkable and challenged by someone who did not build it |
| **Test** (developer) | **Training and testing** | Pass marks are fixed before results exist, and a failed test stops release |
| **Release** (developer) | **Documentation and reporting** | Nothing ships without its file |
| **Decide** (deployer) | **Use-case assessment**, again (part 1) | A bought system meets the same lock before anyone buys it |
| **Deploy to Retire** (deployer) | **Deployment and monitoring** | The thresholds that watch a system also decide when to roll it back, retrain it or switch it off |
| **Monitor** (deployer) | **Incident management** | Some failures cannot wait for the next review |
| **All ten stages** | **Risk management** (part 1) | A risk spotted at Plan can grow at Data and only surface at Monitor |
| **Underneath everything** | **AI inventory** | Every policy needs to know which systems exist |

Ten policy chips sit on the track, but the use-case assessment appears twice (Plan and Decide), so the track carries
nine policies, with the inventory underneath them all.

## What each of the five new policies must contain, and how Larkfield Financial (fictional) wrote it

Larkfield issued its policy set in Month 3.

**1. Development** (in Larkfield's AI policy, as its build rules)

| Must contain | Larkfield's version |
|---|---|
| Every version logged | Code, data and settings kept with each model version, so it can be rebuilt |
| Independent challenge | The people who build a model never validate it: Yuki Tanabe-Ross's data science team builds the credit model, Ilse Vermeulen's model validation team challenges it |

**2. Training and testing** (in Larkfield's AI policy, as its test rules)

| Must contain | Larkfield's version |
|---|---|
| Pass marks set first | Success measures fixed before training and never moved afterward |
| Test data kept apart | 70 percent training, 15 percent validation, 15 percent test, plus a test on the latest six months |
| A failed test stops release | No release until a retest passes |

At Larkfield: in Month 6 the bias test on credit model version 4 found an approval-rate ratio of 0.76 for applicants
aged 60 and over, under the 0.80 trigger. Luca Benedetti, the product owner, wanted to release and fix it later; Ilse
refused. The fix was retested first (0.88).

**3. Documentation and reporting**

| Must contain | Larkfield's version |
|---|---|
| Which documents each stage leaves | For a release: a model card and instructions for use, among others |
| Who keeps them | Each document has a named keeper; the model card names the system's owner and its validator |
| Who gets a report | The Board Risk Committee receives an AI risk report every quarter |

Larkfield's file for version 4 (Month 7) held a model card with the intended use, the limits and fairness by group,
and instructions for the credit teams who rely on its scores.

**4. Deployment and monitoring** (Larkfield's release and monitoring rules)

| Must contain | Larkfield's version |
|---|---|
| A release gate | For a Tier 1 system, the Executive Risk Committee decides |
| A careful start | A four-week shadow run: the new model scores applications without deciding them |
| Thresholds with owners | Named people act when an alarm goes off |
| Watch and action levels | Drift in the incoming data (a stability index): watch at 0.10, act at 0.25 |
| The next step, named | Roll back, retrain or retire |

At Larkfield: in Month 10 the stability index reached 0.27 as more self-employed people applied, and their defaults
ran at 6.2 percent against 3.9 percent predicted. Because the policy named the next step, the credit model went back
to the Data stage. Drift like this is an issue for monitoring, not an incident.

**5. Incident management** (Larkfield's AI incident standard)

| Must contain | Larkfield's version |
|---|---|
| What counts as an AI incident | An event in which the development or use of an AI system causes harm, or nearly does |
| Severity levels | Low, medium and high, each with its response |
| Who may switch a system off | Named people can stop a system at once |
| Who is told, and by when | The authority, the people affected and the provider, each on a clock |
| Root cause, back to the register | Each incident is logged, and its cause feeds the risk register |

At Larkfield: in Month 9 a data supplier changed its transaction categories, so the credit model counted salaries as
irregular income and wrongly declined about 410 applicants. Nothing was down and nothing was breached, so a security
incident process would never have started.

**The law, as of November 2026.**
- EU AI Act (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744): a serious incident is an incident or
  malfunction of an AI system that leads, directly or indirectly, to death or serious harm to health, serious and
  irreversible disruption of critical infrastructure, an infringement of EU law protecting fundamental rights, or
  serious harm to property or the environment (Art. 3(49)). A provider of a high-risk system reports a serious
  incident to the market surveillance authority no later than 15 days after becoming aware of it, and sooner in the
  gravest cases (Art. 73). For Annex III uses such as credit scoring, the high-risk rules apply from 2 December 2027
  (older material says 2 August 2026).
- NIST AI Risk Management Framework 1.0 (voluntary, United States): incidents and errors are communicated to the
  relevant AI actors, including affected communities, and tracked (MANAGE 4.3); post-deployment monitoring plans
  include decommissioning and incident response (MANAGE 4.1).

## The AI inventory comes first

An **AI inventory** is a maintained register of the AI systems an organization develops, buys or uses, with each
one's owner, purpose, risk level and status. It answers the one question no policy can: which systems do we have?
NIST's AI RMF asks for mechanisms to inventory AI systems, resourced according to the organization's risk priorities
(GOVERN 1.6).

Larkfield started its inventory in Month 1, before any policy existed, and completed it in Month 2:

| Entry | System | Owner | Note |
|---|---|---|---|
| AIS-01 | Credit model | Luca | Built in house; Tier 1 |
| AIS-02 | Hiring screener | Odette | Bought from Sievewell; found on an HR trial nobody had approved |
| AIS-03 | Customer assistant | Callum | Built on a third-party model; still an idea in Month 2 |
| AIS-04 | Identity check | Priya | Bought from Mirelle; Tier 1 |
| N-01, N-02 | Fraud rules engine, affordability calculator | | Reviewed and found not to be AI |
| W-01 | Staff use of public chat tools | | Workforce use, not a Larkfield system |

The screener trial had passed no gate at all. Without the list, no policy would ever have reached it.

## The exam angle and the trap

Questions on this indicator hand you a full set of policies and an urgent request, then leave the inventory out. The
trap is acting on the one system everyone is talking about.

| Pattern | What to remember |
|---|---|
| A full policy set, unknown tools, and a request about one known system | Build the inventory first; every policy needs to know what it governs |
| A rule about versions and independent checks | Development, at Build |
| Pass marks, test data or a failed test | Training and testing, at Test |
| What each stage leaves and who gets a report | Documentation and reporting, at Release |
| Thresholds, alarm owners, rollback or retirement | Deployment and monitoring, from Deploy to Retire |
| Harm from a system working as built | Incident management, at Monitor: define an incident by harm, not by an outage |

## Key terms

- **Model card:** a short document describing a model's intended use, performance by group, limits and ethical
  considerations.
- **AI incident:** an event in which the development or use of an AI system causes, or nearly causes, harm.
- **AI inventory:** a maintained register of AI systems developed, bought or used, with owner, purpose, risk level
  and status.
- **Life-cycle policy:** an approved rule tied to a stage of the AI life cycle that says when it applies, what must be
  done before work moves on, who decides and what is recorded.

## The question from the lesson

**Question 1.** A city council has just approved AI policies for development, testing, deployment and monitoring,
documentation, and incidents. Its new head of AI governance learns that the housing team scores benefit claims with a
tool it bought last year, and that two other departments may be trying AI tools. The council's leader wants the
incident policy working before anything goes wrong. What should the head of AI governance do FIRST?

- A. Run an incident-response exercise with the housing team on its claim-scoring tool
- B. Commission an independent bias audit of the housing team's claim-scoring tool
- C. Require every new AI project to pass the testing policy before it is deployed
- D. Build an inventory of the council's AI systems with owners, uses and risk levels

**Answer: D.** Correct. Each policy just approved can only reach systems someone has listed. An inventory with each
system's owner, use and risk level shows what the policies govern, finds tools nobody approved, and sets the order of
later steps such as audits and exercises. NIST's AI RMF asks for mechanisms to inventory AI systems (GOVERN 1.6).
- **A:** An exercise is a sound way to test an incident policy, and the leader asked for it, but it covers only the
  one tool everyone knows about. The policy cannot say who responds, or for which systems, until the council knows what
  AI it runs and who owns each tool.
- **B:** A bias audit is a real check on a tool that scores benefit claims, but it acts on one known system before the
  council knows what else exists. The tools the other two departments may be trying would stay unseen and ungoverned.
- **C:** Gating new projects is useful, but it governs future work only. The claim-scoring tool and whatever the other
  departments are trying are already in use, so a rule for new projects leaves them unlisted and outside every policy
  just approved.

## Pause and answer

**Question 2.** In Month 3, Larkfield Financial drafts its AI incident standard. The draft simply points to the
security team's existing incident process, which starts when a system goes down, data is breached or an attack is
detected. Which change to the draft is MOST important for Larkfield's AI systems?

- A. Count harm from a system working as built, such as wrong decisions, as an incident
- B. Add a deadline for telling the authority about any personal data breach
- C. Hand every AI incident to the data science team that built or bought the system
- D. Treat an incident as resolved only when the vendor confirms the fix

**Answer: A.** Correct. An AI system can harm people while nothing is down, breached or attacked: wrong decisions,
unfair outcomes, drift. A security process never starts for those, so the AI standard must define an incident by harm
or near harm. As of November 2026, the EU AI Act's serious incident is defined by its harm, such as to health or
fundamental rights, not by an outage (Art. 3(49)).
- **B:** Breach notice is a real duty under data protection law, but the security process already starts when data is
  breached, so this adds nothing for AI. The gap is the harm a working AI system causes with no breach at all.
- **C:** The builders know the system, but an AI incident also needs legal, privacy, risk and the business owner who
  acts on its output. Handing every incident to one team that built the system also leaves it judging its own failure.
- **D:** Waiting on the vendor is blind reliance on a third party, and in-house systems such as Larkfield's credit
  model have no vendor at all. The organization decides when an incident is closed, after root cause and remediation.

## One more for practice

**Question 3.** A logistics company's AI policies are being drafted. One rule says that before a route-planning model
goes into use, its owner sets drift and accuracy thresholds, names who acts when each one is crossed, and states when
the model is rolled back, retrained or retired. In which policy does this rule BEST belong?

- A. Incident management, which sets how harmful events are contained and reported
- B. Deployment and monitoring, which governs a system's rollout and its watch in use
- C. Training and testing, which sets the pass marks a model must meet before release
- D. Documentation and reporting, which sets the records each stage keeps and who sees them

**Answer: B.** Correct. The deployment and monitoring policy runs from rollout to retirement: it sets the thresholds
that watch a system in use, names an owner for each, and states the next step when one is crossed, from rollback to
retraining to retirement. NIST's AI RMF lists monitoring plans and decommissioning among these duties (MANAGE 4.1,
GOVERN 1.7).
- **A:** Incident management starts once harm happens or nearly happens. Thresholds that watch a model in use are set
  before anything goes wrong, so they belong to the policy that governs the system in use, which can hand a crossed
  threshold to the incident process.
- **C:** Training and testing sets pass marks a model must meet before release. Drift only shows once the model meets
  real data in use, and the rule names actions after release, so it is outside a pre-release testing policy.
- **D:** Documentation and reporting records the thresholds and reports on them, but it does not set them or decide
  who acts. Writing a threshold down is not the same as owning the decision when it is crossed.

## Primary sources

- EU AI Act, Regulation (EU) 2024/1689, Art. 3(49) (serious incident), Art. 73 (reporting of serious incidents) and
  Art. 113(c), https://eur-lex.europa.eu/eli/reg/2024/1689/oj ; as amended by Regulation (EU) 2026/1744,
  http://data.europa.eu/eli/reg/2026/1744/oj
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023): Table 1, GOVERN 1.6 and 1.7 (p. 23) and GOVERN 4.3
  (p. 24); Table 3, MEASURE 2.4 (p. 29); Table 4, MANAGE 2.4 (p. 32), MANAGE 4.1 and 4.3 (p. 33),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
