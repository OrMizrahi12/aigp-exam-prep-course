# Lesson 10.6 · Documenting training and testing

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Test stage, in the developer's seat (Domain III). Lesson 10.3 wrote the test plan before
training (what is tested, on which data, against which pass marks, who signs each result); lessons 10.4 and 10.5 ran
the tests and dealt with what they found. This lesson is the record those tests leave. It joins the design record of
lesson 9.7 in the system's file. Lesson 10.7 assembles the credit model's data sheet and test plan; lesson 11.1 builds
the model card at release.

**Video chapters.** 00:00 The test report · 00:29 A case to start · 01:03 One report, three jobs · 03:26 Why the law
asks · 04:06 Kept with the model · 04:43 Exam angle and practice · 05:52 Summary and key terms.

**The idea.** A **test report** is the dated, signed record of what was tested, on what data, how, with what result,
and who signed. It has three jobs: **validate the results** (someone else can rerun the tests and check them),
**show compliance** (it answers what an auditor or a regulator asks for), and **manage risk** (what is still risky
reaches the people who decide).

## The test report, section by section

| Section | What it records | Which job it serves | Larkfield's credit model v4, Month 6 (fictional) |
|---|---|---|---|
| Versions tested | The model version, the code version and the exact snapshot of test data, so the test can be rerun | Validate | Model v4, its scoring code, the test-data snapshot |
| Method and data | Each test, the data it ran on, and how | Validate | The out-of-time test on the latest six months of loans, held apart from training |
| Results against pass marks | Each result beside the threshold the test plan fixed before training | Validate, compliance | AUC 0.82 against a pass mark of 0.81; predicted defaults within 20% of actual in every segment |
| Failures, causes, fixes | Every failed run or finding, its cause, the fix and the retest | Validate, risk | A collections flag recorded after the loan decision leaked the outcome and was removed; the approval-rate ratio for applicants aged 60 and over was 0.76, under the 0.80 trigger, and 0.88 after the cause was fixed and the test rerun |
| Limits and residual risk | Where the results stop holding, and the risk that remains for the release decision | Risk, compliance | Thin credit files and self-employed income; the release gate accepts or refuses what remains |
| Dates and signatures | Who ran and signed each result, and when | Compliance, validate | Every result dated and signed; Ilse Vermeulen's validators sign the performance results, because at Larkfield the people who build a model never validate it |

**Quick check.** Which section lets someone else check that 0.82? The versions: without the model, the code and the
data snapshot, nobody can rerun the test. That is **reproducibility**.

**A reasoned choice.** Keep the failures in the body of the report. Whoever retrains the model next will reach for
that collections flag again unless the reason it was removed is right there.

## Why the law and the frameworks ask for it (checked 27 November 2026)

| Source | What it asks |
|---|---|
| EU AI Act, Art. 11(1) and Annex IV | A high-risk system's technical documentation is drawn up before it is placed on the market or put into service and kept up to date. Annex IV point 2(g) asks for the validation and testing procedures, the validation and testing data and their main characteristics, the metrics for accuracy, robustness and potentially discriminatory impacts, and the test logs and all test reports, dated and signed by the responsible persons. Point 3 asks for the system's capabilities and limitations, including its accuracy for specific persons or groups; point 4 asks why the chosen performance metrics are appropriate. |
| EU AI Act, Art. 9(8) | Testing is done against metrics and probabilistic thresholds defined beforehand, during development and in any case before the system is placed on the market or put into service. |
| EU AI Act, dates | As of November 2026, these high-risk rules apply to credit scoring (an Annex III use) from 2 December 2027 (Art. 113, as amended in 2026). Larkfield's story is set after that date. |
| NIST AI RMF 1.0 (voluntary, United States) | MEASURE 2.1: test sets, metrics and details about the tools used in testing are documented. MEASURE 2.3: performance is measured and shown to hold in conditions like the deployment setting, and the measures are documented. MEASURE 2.5: the system is shown to be valid and reliable, and the limits of how far its results generalize are documented. MEASURE 2.11: fairness and bias are evaluated and the results documented. |
| Model cards (Mitchell et al., 2019) | The paper's model card reports metrics, evaluation data and quantitative analyses broken down by the groups that matter, plus caveats such as groups the evaluation did not cover. A card built from the test report carries its limits too. |

## Kept with the model it describes

- **Tied to one version.** The report describes the model it tested; a retrained model gets a new report, and the
  old one stays with the version it tested.
- **Filed with the design record** of lesson 9.7, in the technical file. Larkfield's AI policy names a keeper for
  every document, and nothing ships without its file.
- **How long.** In the EU, the provider keeps the technical documentation for 10 years after the system is placed on
  the market or put into service (Art. 18(1)(a)); a provider that is a financial institution keeps it with the
  documentation it already keeps under EU financial-services law (Art. 18(3)), as Larkfield does. In South Korea, an
  operator providing high-impact AI keeps documents proving its safety and trustworthiness measures (AI Basic Act
  Art. 34(1)), and the Enforcement Decree asks for that evidence to be kept for five years (Decree Art. 27(2)).
- **Read later by** validators, internal audit, a regulator, the team that retrains the model, and the credit teams,
  who read the model card. The card takes its numbers and its limits from this report.

## The traps

1. **A report of passes only.** Failed runs dropped or called "experiments" hide what changed and why the final run
   passed.
2. **Results nobody can reproduce.** Without the data and code versions, nobody can rerun the test, so nobody can
   check the number.
3. **Numbers with no link to the thresholds.** A result means something only beside the pass mark set before testing;
   a pass mark chosen after the results only describes them.
4. **Limits left out of the model card.** A card that shows strengths and leaves out weak groups and known limits
   misleads the people who rely on it.

## Key terms

- **Test report**: the dated, signed record of a test: which model, code and data versions were tested, the method,
  the results against thresholds set before testing, every failure with its cause, fix and retest, the limits found
  and the residual risk, and who signed each result.
- **Reproducibility**: the ability to rerun a test on the same model, code and data versions and get the same result,
  which lets someone other than the people who ran it check a reported result.
- **Residual risk**: the risk that remains after mitigation measures are applied.
- **Model card**: a short document that describes a model's intended use, performance across conditions and groups,
  limits and ethical considerations.

## Questions

### Question 1 (the opening case)

A logistics company in Hungary tests a model that predicts which deliveries will arrive late. The first two test runs
miss the accuracy target, so the team changes some features, and the third run passes. The test report sent to the
management board shows only the third run, signed and dated, and describes the earlier runs as experiments. What is
the BEST response from the AI governance team?

- A. Accept it, because only the final model's result matters for the release decision
- B. Ask the team to rerun the passing test once more and attach both scores
- C. Replace the report with the model card, which states the final accuracy
- D. Ask for every run in the report, with each failure's cause, fix and retest

**Key: D.**

- A (wrong): only the final model is released, yet the board cannot judge that pass without the runs that failed
  before it. Dropping them hides what the feature changes fixed and whether the target was reached by tuning toward
  it, so accepting the report rests on an incomplete record.
- B (wrong): a second passing run adds one more favorable number and still hides the two failures. Repeating a test
  does not show what went wrong, what was changed or why the third run passed, so the record stays incomplete.
- C (wrong): a model card is a short summary for readers outside the team, drawn from the test report at release. It
  cannot stand in for the report, and it would carry the same gap, because the failed runs and their causes would
  still be missing.
- D (right): a test report records every run against the target set beforehand, failures included, with each cause,
  the fix and the retest, dated and signed. That lets the board and later validators see what changed and judge
  whether the final pass can be trusted.

*The pattern:* reporting only the tests that passed defeats all three jobs of a test report. Watch for options that
add more passing evidence, put a summary such as a model card in the report's place, or treat a signature as proof.
The qualifier BEST asks for the response that completes the record itself.

### Question 2 (pause and answer)

Suppose that in Month 6, the draft test report for version 4 of Larkfield Financial's in-house credit model gives the
out-of-time AUC and the approval-rate ratios by group, each dated and signed by Ilse Vermeulen's model validation
team. It names neither the snapshot of test data nor the version of the scoring code that produced the results. What
is the MAIN weakness of the report?

- A. Its fairness ratios belong in the impact assessment, apart from accuracy results
- B. Nobody can rerun the tests on the same versions and check the results
- C. Its results should appear in the model card first, before any internal report
- D. Validators signed it, so the builders' own sign-off is missing

**Key: B.**

- A (wrong): fairness results are test results and belong in the test report beside accuracy; the impact assessment
  and the model card draw on them. Moving them would split the evidence and leave the real gap open, since nothing in
  the report would let anyone rerun the tests.
- B (right): a result can be checked only if someone can rerun the test on the same model, code and data and get the
  same number. Without the data snapshot and the code version, validators, auditors and the next team cannot
  reproduce the results or compare a retrained model against them.
- C (wrong): the model card is written for readers at release and takes its numbers and limits from the test report,
  so it follows the report. Publishing the results first in a summary would not make them any easier to reproduce or
  check.
- D (wrong): independent sign-off is the point. At Larkfield the people who build a model never validate it, so the
  validators' signatures on the performance results are what the report needs; a builder's signature in their place
  would weaken the check.

*The pattern:* a report that names its results and its signers but leaves out its versions looks complete and cannot
be verified. The qualifier MAIN asks for the weakness that defeats the report's purpose, which rules out options about
where results are filed or who else should sign. As of November 2026, the EU AI Act's high-risk rules apply to credit
scoring from 2 December 2027 (Larkfield's story is set after that date).

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689, Arts. 9, 11, 18 and 113 and Annex IV, consolidated version of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), MEASURE 2.1, 2.3, 2.5 and 2.11:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- South Korea's AI Basic Act (official English translation), Art. 34:
  https://www.law.go.kr/LSW/eng/engLsInfoR.do?lsiSeq=268543
- Mitchell et al., "Model Cards for Model Reporting" (2019): https://arxiv.org/abs/1810.03993

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's.*
