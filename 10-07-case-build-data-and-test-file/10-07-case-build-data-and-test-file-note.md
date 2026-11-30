# Lesson 10.7 · Case build: the credit model's data sheet and test plan

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Data and Test stages, in the developer's seat (Domain III), for version 4 of Larkfield
Financial's in-house credit model (Larkfield is fictional). Nothing in this lesson is new: it assembles two documents
from the parts lessons 10.1 to 10.6 taught, then reads them side by side. The design record of lesson 9.7 and the
technical documentation of lessons 6.6 and 6.7 sit beside them in the same file; lesson 11.1 takes the test results to
the release gate.

## Document 1: the data sheets (Month 4, one per data set)

A **data sheet** is the record kept for each data set: its source and terms, the lawful basis and original purpose,
its contents, the checks run and their results, known limits, and the decision to use it with its conditions and
approver.

| Part of the sheet | Where it comes from | Sheet 1: Larkfield's two newer years of loan records |
|---|---|---|
| Source and terms (the provenance) | Lesson 10.2: written once, by whoever acquires the data | Larkfield's own applicants, collected to decide each loan |
| Lawful basis and purpose | Lesson 10.1: the right to use comes first | Legitimate interests; training the next version of the same decision is a compatible further use |
| Contents | Lesson 10.1 | The two newer years of loans and their outcomes |
| Checks, in order | Lesson 10.1: right to use, then fit for purpose (quality, quantity, integrity, representativeness) | Rights confirmed; fits Larkfield's EU applicants, for the EU variant |
| Known limits | Lesson 10.1 | Outcomes exist only for approved applicants; older and self-employed applicants are thin groups |
| Decision and approver | Larkfield's responsibility matrix (lesson 3.1): choosing training data changes the credit model | Accepted with both limits. Prepared by Yuki Tanabe-Ross's data science team; Elif Demirci (privacy, for the right to use) and Ilse Vermeulen (model validation, for fitness) consulted; decided by Luca Benedetti, who owns the model; Noor Haddad informed |

The other two sheets use the same parts:

| | Sheet 2: a data broker's phone-payment histories | Sheet 3: open-banking transactions already held |
|---|---|---|
| Source and terms | The broker could not show where each record came from | 12 months of transactions, from applicants who chose to connect an account |
| Right to use | Fails: no evidence of origin, of what people were told, or of a license that covers training a credit model | A compatible further purpose; condition: the ingestion blocklist strips merchant categories that can reveal health, religion or union membership |
| Fit for purpose | Never assessed: rights nobody can show make data unusable however well it predicts | Coverage gap: only some applicants connect |
| Limits or reasons | Reasons kept on file, so the set is not bought later without new evidence | Version 4 must score everyone without bank data |
| Decision | Rejected | Accepted on one condition |

The four older years of loan records that version 3.2 trained on come from the same source on the same basis; Section
10 shows no separate sheet for them. **Lineage** is not on the sheet: the pipeline logs every step from source to model
version on each run (lesson 10.2), and the sheet points to that record.

## Document 2: the test plan (Month 5, before any training)

A **test plan** is the document, written before a model is trained, that sets what will be tested, on which data,
against which pass marks, and who signs each result.

| Part of the plan | Where it comes from | Larkfield's plan for version 4 |
|---|---|---|
| Written and signed | Lesson 10.3 | Written by data science; signed by Ilse Vermeulen's model validation team before training starts |
| Data | Lesson 10.3 | Six years of loan outcomes; the latest six months set aside first for the out-of-time test; the rest split 70% training, 15% validation, 15% test; the test set sealed until the end |
| Tests in order, and signers | Lesson 10.3 | Unit tests (feature and scoring code): the builders. Integration tests (pipeline into model, scores into the decision engine): Kasimir Novák's technology team. Validation and performance tests: model validation, because at Larkfield the people who build a model never validate it |
| Fairness and security | Lesson 10.4 | Fairness test: approval-rate ratios for applicants aged 60 and over against younger applicants, women against men, non-nationals against nationals, the date of birth kept apart and never an input. Security tests: income gaming (evasion) and model extraction through many applications spread across every range, designed with Greg Wilk's security team. Model validation signs both kinds |
| Pass marks | The Month 4 use case (lesson 9.2), never moved | Out-of-time AUC of at least 0.81 (version 3.2: 0.79); predicted against observed default within 20% in every segment; approval-rate ratio of at least 0.80 for every monitored group, with no release until a retest passes |

**What the plan caught in Month 6** (lessons 10.5 and 10.6): an out-of-time result far too good (0.95), traced to a
collections flag recorded after the loan decision, which was removed; and an approval-rate ratio of 0.76 for
applicants aged 60 and over, traced to the income-stability feature's treatment of pensions, fixed and retested at
0.88. The test report keeps both failures with their cause, fix and retest, beside the final results (AUC 0.82). The
overfitting found in Month 5 while building (0.99 on training data against 0.90 on validation data) is in the build
log, not the test report, because no test had run yet.

## Side by side: each limit meets a test

| On a data sheet | In the test plan or its report |
|---|---|
| Older applicants are a thin group (sheet 1) | The fairness test by age group, against the 0.80 trigger |
| Outcomes exist only for approved applicants (sheet 1) | The trigger is an approval-rate ratio, which can be measured on every applicant; error rates need outcomes |
| The broker was rejected (sheet 2) | Thin credit files stay a known limit, which the test report carries to the release gate (lesson 11.1), with self-employed income |
| Coverage gap: many applicants bring no bank data (sheet 3) | A suggestion from this lesson, not a fact of the story: test applicants without bank data as a segment of their own, because a limit nobody tests reaches the gate as a guess |
| Each sheet approved in Month 4 | The plan signed in Month 5, before training |

**What an auditor checks first.** The links, because a file can be complete and still disconnected: every limit on a
sheet should meet a test, or a limit the test report states. Then the dates: each sheet approved and the plan signed
before training, with the pass marks still matching the use case.

**Quick check.** A data sheet says where the data came from. Which record shows every step after that? The lineage
record, which the pipeline writes on each run; the sheet points to it.

## Why the law and the frameworks ask for both (checked 27 November 2026)

| Source | What it asks |
|---|---|
| EU AI Act, Art. 10(2)–(3) | Training, validation and testing data go through data governance practices covering, among other things, the origin of the data and the original purpose of personal data, examination for possible biases and the identification of data gaps; the data must be relevant, sufficiently representative and, as far as possible, free of errors and complete for the intended purpose |
| EU AI Act, Art. 11(1) and Annex IV | Technical documentation drawn up before the system is placed on the market or put into service. Point 2(d): the data requirements in datasheets (the training data's provenance, scope and main characteristics; how it was obtained and selected; labelling and cleaning). Point 2(g): the validation and testing procedures, data and metrics, including potentially discriminatory impacts, with test logs and all test reports dated and signed. Point 3: limitations and accuracy for specific persons or groups |
| EU AI Act, Art. 9(8) | Testing against metrics and probabilistic thresholds defined beforehand, before the system is placed on the market or put into service |
| EU AI Act, dates | As of November 2026, the high-risk rules apply to credit scoring (an Annex III use) from 2 December 2027 (Art. 113, point (c)(i), as amended in 2026). Larkfield's story is set after that date |
| NIST AI RMF 1.0 (voluntary, United States) | MAP 2.3: data collection and selection, including representativeness and suitability, are documented. MEASURE 2.1: test sets, metrics and tools are documented. MEASURE 2.3: performance is shown for conditions like the deployment setting. MEASURE 2.11: fairness and bias are evaluated and documented |
| Gebru et al., "Datasheets for Datasets" (2021) | The idea behind the data sheet: every data set comes with a document of its motivation, composition, collection process, uses and more |

## The traps

1. **A limit nobody tests.** The data sheet admits a thin group or a gap; the test plan has only an overall pass mark.
2. **A pass mark set after the results.** A threshold chosen once the numbers are in only describes them.
3. **Data approved by the team that wants it.** A decision nobody outside the requesting team reviewed cannot show the
   right to use or the fit was confirmed.

## Key terms

- **Data sheet**: the record kept for each data set: its source and terms, the lawful basis and original purpose, its
  contents, the checks run and their results, known limits, and the decision to use it with its conditions and
  approver.
- **Test plan**: the document, written before a model is trained, that sets what will be tested, on which data,
  against which pass marks (thresholds), and who signs each result.
- **Data provenance**: the record of data's origin: where and from whom it came, how and when it was collected, and
  the rights and conditions attached to it.
- **Data lineage**: the record of data's path through a system: where it moved, how it was transformed and combined,
  and which models and outputs used it.

## Questions

### Question 1 (the opening case)

A housing association in Sweden builds a model that flags tenants likely to fall behind on rent, so staff can offer a
payment plan early. Its data sheet accepts six years of rent records, with one limit on record: tenants who pay
through its new mobile app appear only in the last year. The test plan sets one pass mark: overall accuracy on a
random test split. What is the BEST change to the test plan before training starts?

- A. Add a separate test of the app-paying tenants, with a threshold of its own set in advance
- B. Add older years of rent records, so the training data covers far more of the tenants
- C. Keep the plan, and watch the app-paying tenants' results once the model is in use
- D. Move the app limit into the model card, so the people who use the model can see it

**Key: A.**

- A (right): the data sheet names app-paying tenants as a thin group, so the plan has to test them on their own,
  against a pass mark fixed before training. Overall accuracy on a random split can look fine while the model fails
  that group, because it barely figures in the average.
- B (wrong): more data is the tempting cure, yet the app launched a year ago, so older records hold no app-paying
  tenants at all. The group stays thin, and the plan still never checks how the model treats it.
- C (wrong): monitoring after release is real work, but it cannot stand in for a test before release. Waiting means
  the first evidence about app-paying tenants comes from real tenants already affected by the model.
- D (wrong): a model card shows limits to its readers; it does not test them. Writing the limit down again leaves the
  plan unchanged, so nobody learns how the model performs for app-paying tenants before release.

*The pattern:* every limit a data sheet records should meet a test in the plan, with a pass mark set before training,
or be stated as a limit in the test report. The qualifier BEST asks for the change that deals with the cause inside
the plan.

### Question 2 (pause and answer)

Suppose that in Month 6 an auditor sets the data sheets of version 4 of Larkfield Financial's in-house credit model
beside its test plan. The data sheet for Larkfield's own two newer years of loan records lists applicants aged 60 and
over as a thin group that the tests must still reach. Which part of the test plan answers that entry MOST directly?

- A. The out-of-time test, which needs an AUC of at least 0.81 on its full sample
- B. The fairness test, which needs an approval-rate ratio of at least 0.80 by age group
- C. The sealed test set, which holds older applicants among the 15 percent kept apart
- D. The input rule, which keeps date of birth apart and never lets it into the model

**Key: B.**

- A (wrong): the out-of-time test is the plan's headline performance test, and older applicants are among the six
  months it scores, but inside one figure. A thin group barely moves a pooled AUC, so the model could fail older
  applicants while the overall figure still passes.
- B (right): the fairness test compares the approval rate of applicants aged 60 and over with that of younger
  applicants against Larkfield's 0.80 trigger, with no release until a retest passes. It was built for exactly that
  entry, and in Month 6 it caught 0.76, fixed to 0.88.
- C (wrong): the sealed test set does hold older applicants, yet holding them is not testing them: a data set
  measures nothing on its own. Only a test that computes a result for that group, against a pass mark of its own,
  shows whether the model fails it.
- D (wrong): keeping date of birth out of the inputs is a real design rule, but leaving age out does not make a model
  fair to older applicants, because other inputs can stand in for it. The rule measures nothing, so it cannot show how
  the thin group is treated.

*The pattern:* read the two documents side by side and match each limit to the test built for it. The other options
are real parts of the same plan that leave the group unmeasured: a pooled figure, the data the tests run on, and a
rule that keeps age out. As of November 2026, the EU AI Act's high-risk rules apply to credit scoring from 2 December
2027 (Larkfield's story is set after that date).

### Question 3 (pause and answer)

A grocery chain in Ireland wants to train a model on its loyalty-card records to predict which customers will stop
shopping with it. The data sheet lists its author as the head of data science; the right-to-use and fitness checks as
run by two data scientists on that team; and the approval of the data's use as signed by the head of data science.
After training, the sheet goes to the privacy team and to the marketing director who will own the model. What is the
MAIN weakness?

- A. The sheet should wait until a first model shows whether the records are worth using
- B. The sheet logs fitness checks but no test of how well each store region is covered
- C. The people who want the data also checked it and approved its use
- D. The approval should have been signed by the chain's data protection officer

**Key: C.**

- A (wrong): checking the data after a first model reverses the order: training on the records is already a use, so
  the right to use has to be settled, and the decision recorded, before any model is built.
- B (wrong): coverage by region is one fitness question among several, and nothing in the record suggests it was
  missed or matters here. Even a complete set of fitness checks would still rest on a decision that nobody outside the
  requesting team reviewed, which is the weakness that undermines the whole record.
- C (right): the checks may be sound, but the team that wants the data wrote the sheet, ran both checks and approved
  the use, and privacy and the model's business owner see it only after training. The decision needs privacy involved
  in the right to use, the business owner deciding, and an approver outside the requesting team.
- D (wrong): a data protection officer informs, advises and monitors compliance, and should be consulted here, but the
  GDPR does not make the officer the one who decides on a data set's use. The decision stays with the business that
  will own the model, made with privacy involved before training.

*The pattern:* assess, involve, document, then act. A data sheet's decision is only as good as the people involved in
it; the cue is one team in every role, with the others arriving after training. The qualifier MAIN points to the
weakness that undermines the record itself.

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689, Arts. 9, 10, 11 and 113 and Annex IV, consolidated version of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- GDPR, Regulation (EU) 2016/679, Art. 39(1) (tasks of the data protection officer): https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), GOVERN 2.1, MAP 2.3, MEASURE 2.1, 2.3 and 2.11:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST SP 1270, Towards a Standard for Identifying and Managing Bias in Artificial Intelligence (2022), section 3.1.1
  (leaving out a protected attribute does not remove it, since proxies can stand in):
  https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1270.pdf
- Gebru et al., "Datasheets for Datasets": https://arxiv.org/abs/1803.09010

*The template that comes with this note gives both documents as blank forms. Larkfield Financial is a fictional
company used throughout this course. Indicator numbers are this course's.*
