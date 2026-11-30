# Lesson 11.1 · Ready for release? Gates, model cards, conformity

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** Section 11 finishes Domain III: the release, and the developer's upkeep after it. This lesson sits
at the Release stage, in the developer's seat, in Month 7 of Larkfield's story, with credit model v4 tested. Lesson
10.6 wrote the test report this gate reads; lesson 9.7 introduced the model card as one reader of the design record;
lesson 6.8 taught the EU AI Act's route to market. Lesson 11.2 takes the model into monitoring and retraining; lesson
11.6 covers the documents that go to deployers and regulators.

**The idea.** A **release gate** is the point where a body named in policy decides, on evidence, whether a system is
ready. It reads **release criteria** fixed before testing, the evidence for each one, a **model card** for the
version being released and, for an EU high-risk system, the finished conformity steps. Then it gives one decision:
go, no-go, or go with conditions.

## Lesson chapters (08:03)

- `00:00` Opening · `00:33` You are here · `00:46` A case to start · `01:08` Criteria and evidence · `02:23` The model card · `03:34` Conformity · `04:48` Go or no-go · `05:46` The exam angle · `06:21` Pause and answer · `07:38` Summary and key terms

## The release gate (Larkfield's credit model v4, Month 7, fictional)

| Station | What it holds | Larkfield |
|---|---|---|
| Criteria | Measurable conditions, each with a threshold, the evidence that proves it and who signs it, fixed before testing | Set in Month 4, before any training: out-of-time AUC at least 0.81; predicted defaults within 20% of actual in every segment; approval-rate ratios at least 0.80 for every group monitored |
| Evidence | A result in the test report for each criterion, signed by people who did not build the model | AUC 0.82; every segment inside 20%; ratio for applicants aged 60 and over 0.88 after the fix (0.76 before); validators sign, because builders never validate their own work |
| Model card | The card for this version, for the people relying on its scores | See the next table |
| Conformity | For an EU high-risk system, the provider's steps done before the system goes into service | Internal control, the declaration, digital CE marking, registration in the EU database |
| Decision | Go, no-go, or go with conditions, taken by the body that policy names | Tier 1: the AI Governance Committee recommends, the Executive Risk Committee decides. Go: a four-week shadow run (scoring without deciding), then in use from Month 8 (Korea, Month 9) |

**Quick check.** Why set the bar before the test? Because a bar drawn after the results always fits them: it
describes the model, it does not test it.

## The model card, filled in for release

| Section | What it says | Larkfield Credit Score v4 (fictional) |
|---|---|---|
| Model and version | Which model, which version: a new version gets an updated card | Larkfield Credit Score, version 4 |
| Readers | Who it is written for | Credit teams in three markets, validators, auditors |
| Intended use | What it is for | Estimating whether an applicant will default within 12 months |
| Out of scope | What it must not be used for | Insurance pricing, marketing, decisions about employees |
| Performance, overall and by group | Results overall and broken down by the groups that matter | AUC 0.82 (v3.2: 0.79); approval-rate ratios 0.88 for applicants aged 60 and over, 0.94 women to men, 0.91 non-nationals |
| Limits | Where to trust a score less | Thin credit files; self-employed income; outcomes known only for approved applicants |

**A reasoned choice.** Put the limits near the top: that is where a credit team learns how far to trust a score. An
average can hide the group a model fails, which is why the card reports results by group.

## Conformity before the market (EU AI Act, checked 27 November 2026)

Lesson 6.8 taught the route; here it is applied to Larkfield as provider.

1. **Which route.** Credit scoring is high-risk under Annex III point 5(b). For Annex III points 2 to 8 the route is
   **internal control** (Art. 43(2), Annex VI), with **no notified body**.
2. **Internal control.** The provider checks that its quality management system meets Art. 17, examines its
   technical documentation against each requirement, and checks that the design, development and post-market
   monitoring match that documentation (Annex VI).
3. **Declaration.** The provider draws up and signs the EU declaration of conformity and takes responsibility for
   compliance (Art. 47).
4. **CE marking.** The provider adds the CE marking; for a system provided only digitally, a digital marking (Art.
   48).
5. **Registration.** The provider registers itself and the system in the EU database before placing it on the market
   or putting it into service (Art. 49(1)). What the entry contains is lesson 11.6's subject.
6. **Then the gate.** No regulator approves any of it: the provider assesses and declares.

**Not a one-off.** A **substantial modification** (a change not foreseen or planned in the first assessment that
affects compliance with the requirements or changes the intended purpose, Art. 3(23)) needs a new conformity
assessment (Art. 43(4)). A change foreseen at the first assessment and set out in the technical documentation, which
this course calls the change plan, is not a substantial modification (Art. 3(23)).

**Dates.** As of November 2026, these high-risk rules apply to credit scoring (an Annex III use) from 2 December 2027
(Art. 113, as amended in 2026). Larkfield's story is set after that date.

## Go, no-go, or go with conditions

- **Go:** every criterion met, its evidence signed.
- **No-go:** a criterion failed. Fix the cause, retest, come back to the gate.
- **Go with conditions:** a go with limits, such as one market first, each condition with an owner, a deadline and a
  consequence if it is not met.
- **The limit of a condition.** A condition can watch a risk the decision-makers have accepted; it cannot stand in for
  a failed test. In Month 6, with the ratio for applicants aged 60 and over at 0.76, under the 0.80 bar, Luca wanted
  to release and fix it later; Ilse refused. The lesson sides with Ilse.
- NIST's AI Risk Management Framework makes this decision an explicit step: whether the system achieves its purpose
  and whether it should proceed (MANAGE 1.1). It places a first go or no-go earlier, at the end of its Map function
  (p. 25).

## The traps

1. **Release criteria written after the results.** A bar fitted to results already seen cannot fail.
2. **A model card without its limits or its results by group.** It shows strengths and hides where the model is weak.
3. **Conformity treated as a one-off certificate.** A substantial modification restarts it.
4. **A notified body assumed for credit scoring.** Annex III point 5 uses internal control.

## Key terms

- **Release gate**: the point where a body named in policy decides, on evidence, whether a system is released; it
  reads the release criteria, their evidence, the model card and, where the law requires, the conformity steps, and
  ends in go, no-go or go with conditions.
- **Release criteria**: measurable conditions a system must meet to be released, each with a threshold, the evidence
  that proves it and who signs that evidence, fixed before testing.
- **Model card**: a short document that describes a model's intended use, performance across conditions and groups,
  limits and ethical considerations.
- **Conditional release**: a go decision with limits, each with an owner, a deadline and a consequence if it is not
  met; it can watch an accepted risk but never replaces a failed criterion.

## Questions

### Question 1 (the opening case)

A telecom company in Italy has built a model that predicts which customers are likely to miss a bill payment, so
that it can offer them a payment plan. Testing is finished. At the release review, the team finds that no release
criteria were written before testing, so the product manager proposes setting them now, at levels the tested model
already meets, and releasing next week. What is the BEST response?

- A. Accept the criteria, since they are now written down and the results meet them
- B. Derive criteria from the use case and its risks, then retest on unseen data
- C. Release next week, then set thresholds from the first three months of real use
- D. Release once its accuracy beats the average of published industry benchmarks

**Key: B.**

- A (wrong): the tempting option, because the criteria would at last be on paper. But criteria chosen to match
  results already seen cannot fail, so they show only what the model does, not whether that is good enough for its
  purpose. Writing them down after the fact documents the results; it does not test them.
- B (right): release criteria come from the use case's purpose and risks: a threshold for each, the evidence it needs
  and who signs it. None were set in advance, so the team now sets them on those grounds, independent of the results
  seen, retests the model against them on data not already used to judge it, and records why. Only then can the go
  or no-go decision rest on evidence.
- C (wrong): monitoring after release is a real duty, but it watches a system that was already judged ready.
  Thresholds drawn from the first months of use would let an unproven model affect customers first, and would again
  fit the bar to whatever the model happens to do.
- D (wrong): published benchmarks measure other models, on other data, for other purposes. Beating an industry
  average says nothing about whether this model is accurate and fair enough for this company's customers and the
  decision it supports.

*The pattern:* release criteria are set before testing, from the use case's purpose, success measures and risks. The
cue is a team setting or adjusting pass marks once it has seen the results. The qualifier BEST asks for the response
that restores an independent test before the go decision, not one that documents the results, defers the judgment to
monitoring or borrows someone else's benchmark.

### Question 2 (pause and answer)

Suppose that in Month 12, Larkfield Financial's data science team wants to replace credit model v4's gradient-boosted
trees with a neural network trained on the same data. Validators expect the change to alter the model's accuracy and
how its decline reasons are produced. The change plan written for v4 does not foresee it. A product manager says the
Month 7 conformity assessment and declaration still cover the credit model. What is the BEST response?

- A. Rely on the Month 7 declaration, since the model's intended purpose is unchanged
- B. Have a notified body certify the new model before it replaces version four
- C. Treat it as a substantial modification and run internal control again before use
- D. Update the model card's version line and tell the credit teams of the change

**Key: C.**

- A (wrong): the tempting option, because the model still scores the same applicants for the same purpose. But a
  substantial modification is an unplanned change that either affects the system's compliance with the high-risk
  requirements or changes its intended purpose; one is enough. A new model type that alters accuracy and the decline
  reasons affects compliance.
- B (wrong): credit scoring is listed in Annex III point 5(b), and for points 2 to 8 the EU AI Act prescribes
  conformity assessment by internal control, with no notified body. Larkfield repeats the assessment itself; a
  certifier is not what the law requires and would not take over the provider's own duties.
- C (right): the change was not foreseen at the first conformity assessment and is expected to affect accuracy and
  the decline reasons, so it is a substantial modification and needs a new assessment before use. For credit scoring
  that means internal control again, an updated technical file, declaration and database entry, and a return through
  the release gate.
- D (wrong): updating the model card and telling the credit teams are good practice once a new version exists, but
  documentation follows an assessment; it cannot stand in for one. Without a new conformity assessment, the changed
  model would be put into service unassessed.

*The pattern:* conformity is not a one-off certificate. The cue is a change to a released high-risk system that its
documentation did not plan for; recital 128 of the Act gives a change of software architecture as an example of a
change that may affect compliance. The qualifier BEST picks the response that restarts conformity by the right route
before use: for credit scoring, internal control, never a notified body. As of November 2026, these rules apply to
Annex III systems from 2 December 2027; Larkfield's story is set after that date.

### Question 3 (pause and answer)

Suppose that in Month 7, the draft model card for Larkfield Financial's credit model v4 gives the intended uses and
one overall performance figure, AUC 0.82. It leaves out the approval-rate ratios by group and the known limits,
because the product team fears they would alarm the credit teams who use the scores. What is the MAIN problem with
the draft?

- A. Its readers can't see where the model is weak, or for which groups
- B. It reports AUC instead of accuracy, which credit teams understand better
- C. It has not yet been reviewed and approved by the financial supervisor
- D. It names version four, so it will be out of date after any change

**Key: A.**

- A (right): a model card exists to tell the people who rely on a model what it is for and not for, how it performs
  across the groups and conditions that matter, and where it is weak. Leaving out the results by group and the limits
  hides exactly what a credit team needs to judge how far to trust a score.
- B (wrong): which metric to report is a fair question, and an AUC can be explained in plain words. But swapping one
  overall figure for another would still leave out the results by group and the limits, which is the real gap.
- C (wrong): no regulator approves a model card. Under the EU AI Act the provider of a credit-scoring system assesses
  conformity itself and takes responsibility by signing the declaration; a supervisor's review would not supply the
  missing sections.
- D (wrong): naming the version is a strength: a model card describes one version, so a new version gets an updated
  card. Being tied to version four is what makes the card reliable, not a flaw.

*The pattern:* the model-card paper (Mitchell and others, 2019) proposes reporting results broken down by group
because an average can hide where a model fails, and the EU AI Act's instructions for use, which Larkfield draws from
the card, must cover performance for specific persons or groups (Art. 13(3)(b)(v)). The cue is a card that shows
strengths and leaves out limits or results by group, whatever reason is given. The qualifier MAIN asks for the defect
that defeats the card's purpose.

## Further reading

The international standard for AI management systems, ISO/IEC 42001:2023, groups its reference controls under nine
objectives, one of them the AI system life cycle (A.6), as public descriptions list them. This lesson does not rely on
its wording, and no question here turns on it.

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689, Arts. 3(23), 13, 16, 43, 47, 48, 49 and 113, Annex III and Annex VI,
  consolidated version of 27 July 2026: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- EU AI Act as published in the Official Journal (recital 128):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), p. 25 and MANAGE 1.1 to 1.4:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Mitchell et al., "Model Cards for Model Reporting" (2019): https://arxiv.org/abs/1810.03993

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's. This
lesson covers performance indicator III.C.1.*
