# Lesson 11.3 · Audits, red teaming, threat modeling and security testing

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Monitor stage, in the developer's seat. Larkfield's credit model (version 4) has scored
applications since Month 8, under the monthly monitoring of lesson 11.2. Monitoring watches the numbers; these four
activities step back and ask harder questions, some on a cycle and some whenever something changes.

## 1. Four activities, one table

| | **Audit** | **Red teaming** | **Threat modeling** | **Security testing** |
|---|---|---|---|---|
| **Asks** | Does it meet the criteria? | Can it be made to fail or cause harm? | Who could attack it, how, and how badly? | Can someone break into the system around it? |
| **Who runs it** | People independent of the work: internal audit (third line) or an outside firm | Domain experts, ordinary users or both, attacking the system the builders made | The builders with security experts | Security testers, often an outside firm |
| **When** | On a cycle; looks at one point in time | Before release, and after it (again after incidents and changes) | At design, and again before every change | Vulnerability scans often and automatically; penetration tests on a cycle and after big changes |
| **Produces** | Findings against each criterion, rated, with owners and deadlines | Failures found, and ways to fix them | A ranked list of threats and the defense each needs | Vulnerabilities rated by severity, each with a fix and a deadline |
| **Goes to** | The board or its committee | The system's owner and its builders | The builders and the security team | The security team and the system's owner |

**Audit.** An AI audit is an independent, evidence-based examination of an AI system or of AI governance against
defined criteria: a law, a standard, a policy or a threshold. Without a criterion there is nothing to find, because a
finding is the gap between what is and what should be. Independence matters as much: internal audit sits in the third
line and reports to the board, and at Larkfield Siobhán Keane's team neither built nor approved the model. An external
audit brings in a party from outside the organization. Examples at Larkfield (fictional): the Month 17 audit of its AI
governance, which found underwriters overruling the model in only about 2 of every 100 referred cases and went to the
Board Risk Committee; the independent bias audit of its hiring screener before use in New York City (Month 6); and the
ISO/IEC 42001 certification it decides in Month 18 to seek, which a certification body would audit (ISO/IEC 42006 sets
requirements for such bodies; the standard itself also requires internal audits, in the clause its published structure
calls "Internal audit").

- **The one statutory audit to know (as of November 2026):** New York City's Local Law 144 bars employers and
  employment agencies from using an automated employment decision tool unless it has had a bias audit within one year
  before use, the results are public and candidates get notice. The city's rule says an auditor is not independent if
  it is or was involved in using, developing or distributing the tool (6 RCNY § 5-300). Lesson 7.3 taught the law.
- **Not an audit:** the EU AI Act's conformity assessment is a legal gate before the market. For credit scoring
  (Annex III point 5) it is internal control by the provider, with no notified body (Art. 43(2), Annex VI); a notified
  body takes part only on the Annex VII route (lesson 6.8). A market surveillance authority, for a bank its financial
  supervisor (Art. 74(6)), can demand full access to documentation and data sets (Art. 74(12)): that is supervision,
  not an audit the company commissions.

**Red teaming.** A structured exercise in which a team deliberately tries to make a system fail, misbehave or cause
harm: adversarial, goal-directed and creative, improvising the way a real attacker would. NIST's Generative AI Profile
describes red teams of domain experts, of members of the public, or both, and says red teaming can run before or after
release (NIST AI 600-1, A.1.5). As of November 2026, the EU AI Act names adversarial testing as a duty for providers of
general-purpose AI models with systemic risk (Art. 55(1)(a); lesson 6.10); for a high-risk system it requires
resilience against attacks such as adversarial examples (Art. 15(5)) without naming red teaming as the method, and for
other systems red teaming is good practice.
Larkfield red-teamed its customer assistant before giving it tools in Month 11 and again after a prompt-injection
attempt in Month 12. Against a credit model, a red team's goal might be an approval the policy should refuse.

**Threat modeling.** A structured analysis of how a system could be attacked, by whom and with what impact, to decide
which defenses it needs. Lesson 9.6 named it at design, and lesson 10.4's five attacks on the credit model came from
one. A threat model goes stale the day the system changes, so it is redone before every change: in Month 11, the
assistant's new tools got a threat model before the red team went in.

**Security testing.** Checks the system around the model: the scoring service, its servers and their software.
Vulnerability scans hunt for known weaknesses, automatically and often. A penetration test is an authorized simulated
attack on the system's security that tries to break in, usually by outside specialists. Security testing asks whether
someone can get in; red teaming asks whether the system can be made to misbehave. NIST's AI RMF asks that security and
resilience be evaluated and documented (MEASURE 2.7), with people who did not build the system taking part in regular
assessments (MEASURE 1.3).

**Quick check.** Which of the four cannot begin until someone names a criterion? The audit, because every finding is a
gap between what is and what should be.

**How they fit together (a recommendation, not a rule).** Redo the threat model before each change; aim the red team
and the penetration testers at what it ranks highest; let the next audit check that each finding was fixed, because a
finding nobody tracks is just a list.

## 2. Choosing the right one

| The need in the scenario | The cue | The activity |
|---|---|---|
| The board wants to know whether the AI policy is followed | Assurance against rules | Audit |
| Security asks whether outsiders could break into the scoring servers | A way in | Security testing (penetration test) |
| Product asks whether a determined applicant could game the model into an approval | Make it misbehave | Red teaming |
| A new data feed joins the model next quarter | A change coming | Threat modeling, before anyone tests |

## The four traps

1. **Red teaming confused with a penetration test or an audit.** A red team chases a goal of failure or harm; a
   penetration test tries to break into the system; an audit judges against criteria.
2. **An "independent" audit run by the team that built the model.** The people being checked cannot do the checking.
3. **Threat modeling done once at design and never again.** Every change to how the system is reached sends it back.
4. **An audit with no criterion to audit against.** "Audit the fairness" names a topic; agree the criteria and scope
   first.

## The three questions

**Q1 (the opening case).** A Swedish online insurer has used its own claims-triage model for a year. The board's risk
committee asks for independent assurance that the model is governed as the company's AI policy requires. The head of
data science offers to have her team run a red-team exercise and report the results to the committee. What is the BEST
response?

- A. Accept, since a red-team exercise shows how well the model holds up
- B. Have internal audit examine its governance against the AI policy and report back
- C. Hire an outside security firm to run a penetration test of the claims system
- D. Ask the data science team to document its own review against the AI policy

**Answer: B.**
- A is wrong: a red-team exercise tries to make the model fail or misbehave. It does not judge governance against the
  AI policy, and run by the team that built the model it is not independent.
- B is right: an AI audit is an independent, evidence-based examination against defined criteria. Internal audit, the
  third line, is independent of the builders, the AI policy is the criterion, and the findings go back to the
  committee that asked.
- C is wrong, and the most tempting: an outside firm is independent, but a penetration test checks the system's
  security and says nothing about whether the model is governed as the policy requires.
- D is wrong: a review the builders write of their own work is a self-assessment, so it gives the committee no
  independent assurance.

**Q2.** Suppose that in Month 14, Larkfield Financial plans to let partner brokers send applications to the credit
model's scoring service through a new interface. Launch is six weeks away. The security team wants to book a
penetration test now, since the model itself has not changed. What should happen FIRST?

- A. Book the penetration test now, as the interface is the only new part
- B. Rely on the Month 6 security tests, since the model itself has not changed
- C. Update the threat model for the new interface, then aim the tests at it
- D. Ask internal audit to check the interface against the security policy

**Answer: C.**
- A is wrong, and the most tempting: the interface does need a penetration test, but booked first it is aimed without
  knowing what the new way in exposes.
- B is wrong: the model is unchanged, but the system around it is not. The Month 6 tests examined the model before
  release and never saw this interface.
- C is right: a threat model goes stale when the system changes, so a new way in sends it back for an update before
  release; the penetration test then aims at the threats it ranks.
- D is wrong: an audit examines controls against criteria, on a cycle and after the fact; it does not map the threats a
  new interface creates.

**Q3.** Suppose that in Month 17, the Board Risk Committee of Larkfield Financial asks internal audit to "audit the
credit model's fairness" and says nothing more. Before any fieldwork, what must the auditors settle FIRST?

- A. The criteria and scope: the policy rules, thresholds and laws it is judged against
- B. A rerun of the Month 6 bias test on this month's applications, to compare ratios
- C. Data science's own assessment of the model's fairness, attached to the file
- D. A red-team exercise that hunts for ways to make the model treat groups unfairly

**Answer: A.**
- A is right: an audit judges evidence against defined criteria, so the criteria and scope come first. At Larkfield
  that means the AI policy's rules, the 0.80 approval-rate trigger and the laws that apply. Only then can evidence
  show a gap that becomes a finding.
- B is wrong, and the most tempting: re-performing a test is good audit evidence, but run before the criteria are set
  its ratios have nothing to be measured against. It belongs in fieldwork, after the criteria.
- C is wrong: the builders' own assessment is not independent evidence, and attaching it does not settle what the
  model is judged against.
- D is wrong: a red-team exercise hunts for ways to make a system fail or cause harm; it can feed an audit but does not
  judge the model against any criterion.

## Key terms

- **AI audit:** an independent, evidence-based examination of an AI system or of AI governance against defined
  criteria such as a law, standard or policy.
- **Internal audit:** the organization's own audit function, the third line, giving the board independent and
  objective assurance; it does not build, run or approve what it audits.
- **External audit:** an audit by a party outside the organization, such as an audit firm, an independent bias
  auditor or a certification body.
- **Audit criteria:** the requirements an audit judges evidence against; a finding is the gap between the evidence and
  the criteria.
- **Red teaming:** a structured exercise in which a team deliberately tries to make a system fail, misbehave or cause
  harm, in order to find weaknesses before others do.
- **Threat modeling:** a structured analysis of how a system could be attacked, by whom and with what impact, to
  decide which defenses it needs.
- **Penetration test:** an authorized simulated attack on a system's security to find vulnerabilities an attacker
  could exploit.
- **Vulnerability scan:** an automated, repeated check of a system's software and configuration for known security
  weaknesses.

## Sources (read the originals; nothing here is copied from them)

- Regulation (EU) 2024/1689 (AI Act), Arts. 43, 55 and 74 and Annexes VI–VII, consolidated text of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- NIST AI 100-1, AI Risk Management Framework 1.0, MEASURE 1.3, 2.7 and 3.1 (Table 3):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 600-1, *Generative Artificial Intelligence Profile* (2024), appendix A.1.5 (Structured Public Feedback, AI red-teaming):
  https://doi.org/10.6028/NIST.AI.600-1
- NIST AI 100-2 E2025, *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*, glossary
  (red teaming): https://doi.org/10.6028/NIST.AI.100-2e2025
- New York City, Automated Employment Decision Tools (Local Law 144 of 2021 and its rule, 6 RCNY § 5-300):
  https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page
- The Institute of Internal Auditors, *Three Lines Model*, Statement of Position (2026):
  https://www.theiia.org/en/resources/statements-of-position/
- ISO/IEC 42001:2023 and ISO/IEC 42006:2025 (catalogue pages; the standards are sold by ISO):
  https://www.iso.org/standard/42001 · https://www.iso.org/standard/42006

*Indicator numbers are this course's. This lesson covers performance indicator III.C.3.*
