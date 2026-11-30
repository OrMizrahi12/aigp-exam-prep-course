# Lesson 10.3 · Training and testing, part 1: the plan and the kinds of test

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Build and Test stages, in the developer's seat: the team that builds the model is about to
train it, so the test plan has to exist first.

**The idea.** A test plan is written before training. It says what will be tested, on which data, against which pass
mark, and who signs each result. A pass mark chosen after the results only describes them.

## The three data sets

| | Training data | Validation data | Test data |
|---|---|---|---|
| What it is for | The model learns from it | Tuning settings and choosing between versions while building | Estimating how the finished model performs on cases it has never met |
| When it is used | Again and again during training | Many times while building | Once, at the end |
| The rule | Represents the people and setting the model will serve | Held back from training | Kept apart from both, sealed until the end |

**Why the test set stays sealed.** Think of it as a sealed exam paper, with validation data as the practice papers.
The comparison breaks in one place: an exam board can print a new paper, but once a test set has shaped the model
(the team tuned or chose a version by looking at it), it has become validation data, and only fresh data can test the
model again.

**Quick check.** A team picks its best version by the score on a held-back set. Is that score a test result? No:
choosing on it turned that set into validation data, so a real test still needs untouched data.

## The four kinds of test, in the order they run

| Test | What it checks | What a pass proves | What it does not prove | Who should sign it |
|---|---|---|---|---|
| **Unit** | One component on its own against its specification (a feature calculation, a cleaning step, the scoring code) | Each part works alone | Anything about the parts together | The builders |
| **Integration** | The components together: data from the pipeline into the model, scores from the model into the application, in the right format and order | The seams between parts work | Whether the model does the job it is for | The team that runs the system the model sits in |
| **Validation** | Whether the model does the job it was built for, meeting the requirements of its intended use | It is fit for its intended use | How it will score on unseen data against the pass marks | People who did not build it |
| **Performance** | The finished model on the sealed test data, against pass marks fixed beforehand | It meets its pass marks on cases it never saw | Security, bias or interpretability (Lesson 10.4) | Independent validators; the results feed the release decision |

Each kind proves one thing, and none stands in for another: a good accuracy score on clean held-out data says nothing
about whether the model receives the data it expects in use.

## Larkfield Financial (fictional): credit model version 4, Month 5

The story is set after the EU AI Act's high-risk rules reach credit scoring: as of November 2026, they apply to
credit scoring from 2 December 2027.

- **The plan.** The data science team writes it; Ilse Vermeulen's model validation team signs it before training
  starts.
- **The split.** Six years of Larkfield's own loans. The latest six months are set aside first, for an
  **out-of-time test**; the rest is split 70% training, 15% validation, 15% test. A credit model always scores people
  who apply later, so a test on the newest months shows how it copes with a period it never saw.
- **The pass marks** (set in Month 4 with the use case, never moved): on the out-of-time test, an AUC of at least
  0.81 (the model in use scores 0.79); predicted defaults within 20% of actual ones in every segment; fairness ratios
  of at least 0.80 for every monitored group, which have their own test (Lesson 10.4). **AUC** measures how well a
  model ranks cases by risk, from 0.5 (no better than chance) to 1 (perfect); the narration says "81 out of 100".
- **The signers.** Unit tests: the builders (data science). Integration tests: the technology team of Kasimir Novák,
  the chief technology officer, which runs the pipeline and the decision engine. Validation and performance tests:
  Ilse Vermeulen's validators, because at Larkfield the people who build a model never validate it.
- **The decision.** Ilse's team should also hold the sealed test set, because the people who built a model are the
  ones most tempted to peek.
- **The result.** By the release gate, version 4 scored an AUC of 0.82 on the out-of-time test, with predictions
  within the limit in every segment, after Month 6's tests had caught two problems (Lessons 10.4 and 10.5).

## The four traps

1. **Validation data taken for test data.** A score used to pick a version is not a test result.
2. **Tuning on the test set.** Once the test set guides the tuning, only fresh data can test the model.
3. **A pass mark set after the results.** Pass marks come first and do not move.
4. **Two meanings of "validation".** In machine learning, validation data tunes a model while it is built. In
   governance, validation confirms with evidence that the system meets the requirements of its intended use.

## What the laws and frameworks say (checked 27 November 2026)

- **EU AI Act** (Regulation (EU) 2024/1689, consolidated text of 27 July 2026). It defines training data (fitting the
  model's learnable parameters), validation data (evaluating the trained system and tuning its non-learnable
  parameters and learning process, among other things to prevent underfitting or overfitting), a validation data set
  (a separate set or part of the training set, as a fixed or variable split) and testing data (an independent
  evaluation that confirms the system's expected performance before it is placed on the market or put into service)
  (Art. 3(29)–(32)). High-risk systems are tested to find the most appropriate risk management measures and to ensure
  they perform consistently for their intended purpose (Art. 9(6)); testing may include real-world testing (Art. 9(7));
  it is carried out during development as appropriate and in any event before the system is placed on the market or
  put into service, against **prior defined metrics and probabilistic thresholds** appropriate to the intended purpose
  (Art. 9(8)). Training, validation and testing data sets must be relevant, sufficiently representative and, as far as
  possible, free of errors and complete, and must take account of the setting the system will be used in (Art.
  10(3)–(4)). Accuracy levels and metrics are declared in the instructions for use (Art. 15(3)). The technical
  documentation describes the validation and testing procedures and data, the metrics, and **test logs and test
  reports dated and signed by the responsible persons** (Annex IV point 2(g)). As of November 2026, these rules apply
  to high-risk systems listed in Annex III, credit scoring included (Annex III point 5(b)), from 2 December 2027
  (Art. 113(c), as amended by Regulation (EU) 2026/1744; the earlier date of 2 August 2026 no longer applies).
- **NIST AI Risk Management Framework** (NIST AI 100-1, AI RMF 1.0). Test, evaluation, verification and validation
  are performed throughout the life cycle, and tests can be planned as early as design; ideally, the people who carry
  out verification and validation are distinct from those who perform test and evaluation (Appendix A). Test sets,
  metrics and tools used in testing are documented (MEASURE 2.1); performance is demonstrated for conditions similar
  to the deployment setting (MEASURE 2.3); the system is shown to be valid and reliable, and the limits of its
  generalizability are documented (MEASURE 2.5); internal experts who were not front-line developers, or independent
  assessors, are involved in assessments (MEASURE 1.3).

**Words to watch.** "Performance testing" in software engineering can also mean speed and load testing; in AI
governance questions it means the model's measured performance against its thresholds. "Validation" has the two
meanings of trap 4.

## Exam-style questions (written for this course)

### Question 1 (the opening case)

A hospital group in Austria builds a model that flags patients likely to be readmitted within 30 days. Each component
passed its own tests, and the model beat its accuracy target on held-out data. In its first week on the wards, it
flags the wrong patients, because the hospital's records system sends dates in a different format from the one the
model expects. Which test, run before release, would MOST likely have caught this?

- A. Unit tests of the date-reading function against its own written specification
- B. Integration tests of the whole chain, from source systems to the model
- C. Performance tests of the model's accuracy on a larger set of held-out records
- D. Validation tests with clinicians confirming the flags suit the intended clinical use

**Answer: B.**
- **A.** Unit tests check one component against its own specification, and the scenario says every component already
  passed them. The date-reading function did what its specification said; the fault is that the records system sends
  something else, which only shows when the parts run together.
- **B. Correct.** Integration tests check that components work together: here, that the data the records system
  really sends reaches the model in the format the model expects. A mismatch between two systems is exactly what they
  exist to catch, before release rather than on the wards.
- **C.** Performance tests measure the finished model against its pass marks on held-out data. A larger held-out set
  would still be clean, prepared data, so it would show the same good accuracy and never meet the records system's
  date format. The accuracy target was already beaten.
- **D.** Validation tests confirm that a model meets the requirements of its intended use, often with the people who
  will rely on it. They matter, but they ask whether the right thing was built; a date format lost between two systems
  is a fault in how the parts connect.

*The pattern:* each test proves one thing. A fault between two systems, when every part passed its own tests, points
to integration; the qualifier MOST likely asks for the test designed to catch it.

### Question 2 (pause and answer)

Suppose that in Month 5, as credit model v4's test plan is written, a data scientist at Larkfield Financial proposes
to shuffle all six years of loan records and split them at random into training, validation and test sets. The
separate test on the latest six months would be dropped, so that every period is used evenly. What is the MAIN risk of
this proposal?

- A. The training set would shrink, leaving too few records for the model to learn from
- B. Validation records would leak into training once the three sets are mixed
- C. The test would share periods with training, hiding how it does on later applicants
- D. Fairness ratios could no longer be computed, because age groups would be shuffled

**Answer: C.**
- **A.** The proposal keeps the same shares for training, validation and test; only which records land in each set
  changes. The training set does not shrink, so too little data is not the risk. This option confuses how records are
  assigned with how many are assigned.
- **B.** A random split still assigns each record to exactly one set, so validation records do not move into
  training. The leakage it does cause is temporal: once time-ordered records are shuffled, later months inform
  training, so the test can no longer show how the model does on a later period.
- **C. Correct.** A credit model scores people who apply later. With a random split, test records come from the same
  months the model learned from, so the score cannot show how it copes with a newer period. Holding out the latest
  months tests the model the way it will be used.
- **D.** Shuffling changes which set a record lands in, not what is known about it, so approval rates by age group can
  still be compared on the test set. How fairly the model treats groups is a separate test from how the data is
  divided over time.

*The pattern:* when a model will score cases that arrive after its data, a time-based hold-out gives the honest
estimate; a random split lets later months into training, a form of temporal leakage. Watch for proposals that sound
neutral or efficient but remove it.

### Question 3 (pause and answer)

An energy supplier in Denmark tests a model that predicts which customers will miss bill payments. The pass mark was
set before testing. On the sealed test set, the model falls short of it. The team adjusts the model's settings and
reruns it on the same test set four more times until it passes, then reports the passing score as the expected
performance. What is the MAIN problem with the reported score?

- A. The test set guided the tuning, so its score stops showing performance on new data
- B. The pass mark should have been lowered once the first run showed it was too high
- C. Each component should have been unit-tested again before the test set was rerun
- D. Five runs on one test set are too few to average into a reliable final score

**Answer: A.**
- **A. Correct.** Each rerun after adjusting the model let the test set guide the tuning, so it now works as
  validation data. The final score was kept because it passed on these records, so it overstates how the model will do
  on new data. Only fresh, untouched data can now test the model.
- **B.** Moving the pass mark after seeing a result makes the test describe the result instead of judging it. The pass
  mark was set in advance for that reason; lowering it is the trap of a threshold set after the results, and it would
  not fix the tuning problem either.
- **C.** Unit tests check that each component works on its own. They are a different kind of test and cannot restore
  the independence of a test set that has already been used to tune the model.
- **D.** The number of runs is not the defect. Each extra run on the same test set made the result less trustworthy,
  because each one fitted the model further to those particular records.

*The pattern:* a test set that has guided the tuning is validation data. The fix is fresh hold-out data with the pass
mark unchanged.

## Key terms

- **Validation data:** data held back from training and used during development to tune a model and choose between
  versions.
- **Test data:** data kept apart from both training and validation and used once at the end to estimate how the model
  will perform on new data.
- **Unit test:** a test of one component on its own, against its specification.
- **Integration test:** a test of components working together, so that data and results pass correctly between them.
- **Validation test:** a test that confirms, with evidence, that a model meets the requirements of its intended use.
- **Performance test:** a test of the finished model on unseen test data, against pass marks set before it ran.
- **Out-of-time test:** a performance test on the most recent period of data, held out from training.
- **Test plan:** the document, written before training, that sets what is tested, on which data, against which pass
  marks, and who signs each result.

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689: http://data.europa.eu/eli/reg/2024/1689/oj · consolidated text of 27 July
  2026: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Regulation (EU) 2026/1744 (amending the dates of application): http://publications.europa.eu/resource/celex/32026R1744
- NIST AI 100-1, AI Risk Management Framework 1.0: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Kapoor and Narayanan, "Leakage and the reproducibility crisis in machine-learning-based science" (temporal
  leakage): https://arxiv.org/abs/2207.07048

*Next: Lesson 10.4 (security, bias and interpretability tests). Indicator numbers are this course's: III.B.3.*
