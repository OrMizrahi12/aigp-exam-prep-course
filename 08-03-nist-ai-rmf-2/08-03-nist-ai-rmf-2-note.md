# Lesson 8.3 · The NIST framework, part 2: categories, subcategories, the Playbook, profiles

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Video chapters (8:40):** 00:00 Opening · 00:35 A question to start · 00:56 Down to a subcategory · 02:29 The Playbook · 03:41 Profiles · 05:14 The Generative AI Profile · 06:10 The exam angle · 06:54 Pause and answer · 08:09 Summary and key terms

**The idea.** The NIST AI Risk Management Framework (AI RMF 1.0, NIST AI 100-1, January 2023) states **outcomes**. Its
companion, the **Playbook**, **suggests** actions for reaching each one. A **profile** is the organization's **own
selection** of outcomes for one setting, today and as a target. Keep the three apart and most questions on this level
answer themselves. As of November 2026, NIST says version 1.0 is being revised; no revised text has been published, so
1.0 is the version to study (Lesson 8.2).

## The core, one level down

| Level | What it is | Count in AI RMF 1.0 | Example |
|---|---|---|---|
| Function | The highest level: Govern, Map, Measure, Manage (Lesson 8.2) | 4 | Measure |
| Category | A group of related outcomes inside a function | 19 (Govern 6, Map 5, Measure 4, Manage 4) | Measure 2: systems are evaluated for trustworthy characteristics |
| Subcategory | One outcome inside a category; the finest unit of the core | 72 (Govern 19, Map 18, Measure 22, Manage 13) | Measure 2.11: fairness and bias, as identified in Map, are evaluated and the results documented |

**Read an identifier as an address.** *Measure 2.11* = function Measure · category 2 · the eleventh outcome in that
category. You have met these addresses before: Larkfield's AI inventory answers **Govern 1.6** (Lessons 3.7, 3.10),
its staff training **Govern 2.2** (Lesson 3.3), the mixed team behind its decisions **Govern 3.1** (Lesson 3.2).

**Read a subcategory as an outcome.** Measure 2.11 (in our words): fairness and bias are evaluated and the results
written down. Three things to notice:
1. It **points back to Map**: you test for the biases Map found in this system's context. Subcategories cross-refer
   between functions.
2. It states **what must be true**, not how to get there. NIST says the core's actions are not a checklist nor
   necessarily an ordered set of steps.
3. It names **no metric and no threshold**: those are the organization's choices, which it documents.

## The Playbook

NIST's online companion to the framework, with **one entry per subcategory**, on NIST's AI Resource Center. Each entry
has the same parts: **About** (what the outcome means), **Suggested Actions**, **Transparency and Documentation**
(questions on what to record), and **References** (papers, guides and, for some entries, software tools).

- **Voluntary.** NIST says the Playbook is neither a checklist nor a set of steps to follow in its entirety;
  organizations borrow as many or as few suggestions as fit their use case, and can tailor them and contribute their
  own. It is updated online (NIST plans releases about twice a year, and says it will update the Playbook after the AI
  RMF is revised).
- **Not exhaustive.** A sound step missing from the Playbook still counts toward an outcome.

**Measure 2.11's entry, applied to a lender.** Among its suggested actions: define acceptable levels of difference in
performance between groups; define the actions to take when disparities rise above them; identify input features
that may act as proxies for group membership ("stand-in" inputs). Larkfield already does the first two: an approval
rate below 80 percent of a comparison group's (a ratio under 0.80) starts an investigation, and the target is 0.90 or
more. It had never written the proxy review down as a step, and nothing obliges it to.

## Profiles

A profile tailors the framework's functions, categories and subcategories to one setting, based on the user's
requirements, risk tolerance and resources (AI RMF 1.0, section 6).

| Kind | What it covers | Example |
|---|---|---|
| **Use-case profile** | One setting or application | NIST's examples: a hiring profile, a fair housing profile |
| **Cross-sectoral profile** | Risks of models or uses shared across sectors | Large language models, cloud services, acquisition; the Generative AI Profile |
| **Temporal profiles** | The **current** state of AI risk management and the **target** state | Comparing them shows the gaps; action plans close them, in the user's order of priority |

NIST **prescribes no profile template**, and the framework is voluntary: a profile is the organization's own
selection, and there is no NIST certification to earn for it.

## At Larkfield Financial (fictional): a use-case profile for the credit model, Month 18

Larkfield's American business builds a profile for the credit model. Three of its rows:

| Subcategory | Current (Month 18) | Target | Gap |
|---|---|---|---|
| Govern 1.6 · inventory of AI systems | Met: the inventory kept since Month 2 | Same | None |
| Measure 2.11 · fairness and bias evaluated and documented | Met: approval-rate ratios checked against the 0.80 trigger | Adds a check for stand-in inputs on every new input | Stand-in check |
| Manage 3.1 · third-party risks regularly monitored, controls applied and documented | Partly met: the Month 17 audit found vendor change notices not tracked in one place | Change notices tracked in one place | Central tracking |

**The decision (the narrator's).** Close the Manage 3.1 gap first, because an untracked outside change has already
hurt this model's applicants: in Month 9 the open-banking aggregator changed its transaction categories and about 410
applicants were wrongly declined (INC-003). The stand-in check guards against a harm nobody has seen yet.

## The Generative AI Profile (NIST AI 600-1, July 2024)

A **cross-sectoral profile** for generative AI. It describes **twelve risks** that generative AI creates or makes worse,
then suggests actions, each filed under an AI RMF subcategory. It covers only some subcategories, not all 72, and
NIST says the AI RMF and Playbook actions still apply as well.

The twelve risks (section 2): CBRN information or capabilities · confabulation (confident false or made-up output,
also called hallucination) · dangerous, violent or hateful content · data privacy · environmental impacts · harmful
bias and homogenization · human-AI configuration · information integrity · information security · intellectual
property · obscene, degrading and/or abusive content · value chain and component integration.

**Action IDs** read like the subcategory addresses: *MS-2.11-002* = Measure (MS) 2.11, suggested action 002 (GV =
Govern, MP = Map, MS = Measure, MG = Manage). Each action is tagged with the risks it treats.

| Risk, for Larkfield's customer assistant | Action ID | Suggested action, in our words |
|---|---|---|
| Confabulation | MS-2.5-003 | Review and verify the sources and citations in its answers, before deployment and in monitoring |
| Information security | MS-2.7-007 | Red-team it for resilience against attacks, prompt injection included |
| Harmful bias and homogenization | MS-2.11-002 | Fairness assessments: performance across demographic groups and subgroups |

The last one sits under **Measure 2.11**, the same address as the Playbook entry above.

**Crosswalks.** NIST's AI Resource Center also lists crosswalks that map the framework against other frameworks and
standards (for example ISO/IEC 42001, ISO/IEC 23894 and ISO/IEC 42005, Singapore's AI Verify, Korea's guidebook for
trustworthy AI, Japan's AI guidelines for business). NIST says a listing does not imply endorsement, nor that either
document fully covers the other.

## The traps

1. **Outcome against method.** A subcategory states an outcome; it never fixes a metric, a threshold or a procedure.
2. **The Playbook is optional and never complete.** Not a checklist, not required, not exhaustive.
3. **A profile is your own selection.** NIST sets no template, does not issue an organization's profile, and offers
   no certification against the framework (certification belongs to management-system standards such as ISO/IEC
   42001, Lesson 8.5).

## Key terms

- **Subcategory (NIST):** the finest unit of the NIST framework's core: one outcome of a category within a function,
  identified by the function's name and two numbers, such as Govern 1.6.
- **Playbook (NIST):** NIST's companion resource that suggests actions, references and documentation for achieving
  each subcategory of the framework.
- **Profile (NIST):** a tailored use of the framework's functions, categories and subcategories for a particular
  sector, technology or use case, or a description of a current or target state.
- **Current profile and target profile:** temporal profiles describing where an organization's AI risk management
  stands today and where it aims to be; comparing them shows the gaps to close.
- **Generative AI Profile (NIST AI 600-1):** NIST's cross-sectoral profile of the framework for generative AI,
  published in July 2024, which describes twelve risks that generative AI creates or worsens and suggests actions keyed
  to the framework's subcategories.

## Exam-style questions (written for this course)

**1.** An online insurer in the United States adopts the NIST AI Risk Management Framework for its claims-triage
model. Its governance team records which of the framework's outcomes it meets today, which it should meet within a
year, and a plan to close the difference. Which BEST describes what the team has built?

- A. A certification file for NIST to review before the insurer may claim use
- B. A current profile and a target profile, compared to show the remaining gaps
- C. A tailored Playbook listing the actions the insurer will take per outcome
- D. A crosswalk mapping the insurer's own practices onto the framework's outcomes

**Answer: B.**
- A: The framework is voluntary. NIST prescribes no profile template and offers no certification against the
  framework, so there is nothing to submit to NIST for review. A certificate belongs to management-system standards
  such as ISO/IEC 42001.
- B (correct): NIST calls a description of today's state a Current Profile and the desired state a Target Profile
  (temporal profiles). Comparing the two reveals gaps, and action plans are built to close them. That is exactly what
  the team recorded.
- C: The Playbook is NIST's companion of suggested actions for each subcategory. A list of planned actions would use
  it, but the team's record of what it meets now and what it wants later is a statement of states, which is a profile.
- D: On NIST's site a crosswalk maps the framework against another framework or standard, such as an ISO/IEC
  standard. The team compared its own state with the framework's outcomes over time, which is not a mapping between
  two documents.

**2.** A hospital's AI committee is applying Measure 2.11 of the NIST AI Risk Management Framework, on evaluating and
documenting fairness and bias, to its patient-triage model. Its data scientists ask which fairness metric and
threshold the framework requires. Which reply is MOST accurate?

- A. The framework requires demographic parity, with every group within 80 percent
- B. They must carry out every fairness action the Playbook lists for Measure 2.11
- C. The subcategory sets the outcome; the hospital picks and documents its metrics
- D. The Map function fixes the metric and threshold, and Measure only records them

**Answer: C.**
- A: Measure 2.11 names no metric and no threshold. An 80 percent ratio is a figure an organization may choose for
  itself, but the NIST framework does not require it or any other single metric.
- B: The Playbook's suggested actions for Measure 2.11 are voluntary. NIST says the Playbook is neither a checklist
  nor a set of steps to follow in its entirety; organizations borrow as many or as few suggestions as fit.
- C (correct): A subcategory states an outcome: fairness and bias, as identified in Map, are evaluated and the results
  documented. Choosing context-specific metrics and acceptable levels of difference is left to the organization,
  which then documents them.
- D: Map establishes context and identifies the risks, including the biases Measure 2.11 must evaluate. It does not
  fix a metric or a threshold; the organization sets those, guided by its own risk tolerance.

**3.** A software company runs its customer chatbot under the NIST AI Risk Management Framework. The chatbot team
added a step of its own: before each release and monthly in use, reviewers check the sources the chatbot cites. A
manager wants the step dropped because it is not in the Playbook. What is the BEST response?

- A. Keep it: the Playbook is not exhaustive, so the team's own step can serve too
- B. Drop it, since a step outside the Playbook is no evidence for the subcategory
- C. Keep it but log it outside the framework, since it cannot count toward an outcome
- D. Keep it, but add the Playbook's suggested actions for that subcategory first

**Answer: A.**
- A (correct): The Playbook offers voluntary suggestions that organizations borrow and add to; it is not exhaustive.
  NIST's Generative AI Profile even suggests reviewing and verifying sources and citations in outputs before
  deployment and in monitoring (MS-2.5-003), so the team's step serves a framework outcome.
- B: Evidence for a subcategory is whatever shows its outcome is met, and the Playbook does not limit it. NIST calls
  the suggestions voluntary, to borrow as many or as few as apply, so a documented source check can evidence the
  outcome, and being absent from the Playbook is no reason to drop a sound control.
- C: Outcomes can be met by any step that fits the context, the team's own included. Recording the check outside the
  framework would hide evidence that the related outcome is being met, which weakens the documentation the framework
  asks for.
- D: The Playbook is a menu to borrow from, not a baseline to complete before a team's own step counts: NIST says it is
  neither a checklist nor a set of steps to follow in its entirety. The team's check already serves the outcome, so
  adding suggested actions first is optional work, not a condition.

## Primary sources (links only)

- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), January 2023:
  https://doi.org/10.6028/NIST.AI.100-1 (section 5, pp. 20–21; Tables 1–4, pp. 22–33, with MEASURE 2.11 on p. 30;
  section 6, Profiles, pp. 33–34)
- NIST AI RMF Playbook: https://airc.nist.gov/airmf-resources/playbook/ (Measure entries, including MEASURE 2.11:
  https://airc.nist.gov/airmf-resources/playbook/measure/)
- NIST AI 600-1, Generative AI Profile, July 2024: https://doi.org/10.6028/NIST.AI.600-1 (section 2, pp. 4–5; section
  3, MS-2.5-003 p. 31, MS-2.7-007 p. 33, MS-2.11-001 to 005 pp. 36–37)
- NIST AI Resource Center, Crosswalk Documents: https://airc.nist.gov/airmf-resources/crosswalks/
- NIST, AI Risk Management Framework page (status of the revision): https://www.nist.gov/itl/ai-risk-management-framework

*Indicator numbers are this course's: this lesson teaches II.D.2.*
