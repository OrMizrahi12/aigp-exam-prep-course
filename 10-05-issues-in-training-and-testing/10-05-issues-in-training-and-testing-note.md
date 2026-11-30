# Lesson 10.5 · Issues and risks during training and testing

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Build and Test stages, in the developer's seat: the team that builds the model is training it and
checking every result before the release gate.

**The idea.** Four things go wrong while a model trains and tests. Each one shows up first as a **symptom** in a test
result. Behind the symptom sits a **cause**, and the **response** goes after that cause. Every time, governance asks
four questions: who decides, what the threshold triggers, what is fixed and retested, and what is recorded.

## The table: symptom, cause, response

| Issue | Symptom | Cause | Response |
|---|---|---|---|
| **Overfitting** | Far better on training data than on new (validation or test) data | The model learned its training data too closely, noise included (for trees: grown too deep) | Limit complexity (cap depth), stop training once validation stops improving, choose every setting on validation data; keep the test set locked for the final check; log every setting |
| **Data leakage** | Too good to be true: far above the model in use, often carried by one input | Information the model will not have in use is in the inputs (a field recorded after the outcome), or test records reached training or model selection | Find out when each input is recorded; remove the leak, retrain, retest before the gate; record why in the test report |
| **Memorization** | Training data comes back out (a record repeated word for word), or the model reveals who was in its training data | The model stored single examples where it should have learned patterns | Treat it as personal data: privacy (the data protection officer) involved, a training-data extraction test before release, the training data or the model fixed, the data protection impact assessment updated |
| **Amplified bias** | A group's gap in the model's results is wider than in the data | A skewed feature and a thin group in the data; feedback from earlier decisions can widen it further | Find and fix the cause, retest by group against the threshold, record why; more of the same data does not fix it |

The opposite of overfitting, **underfitting** (a model too simple to learn the pattern, weak on training and new data
alike), is a quality problem the same test results show; it is rarely the governance question.

## At Larkfield Financial (fictional): credit model version 4, Months 5 and 6

- **Overfitting, Month 5.** The first draft scored 0.99 on its training data and 0.90 on validation data (ranking
  score: 0.5 is chance, 1 is perfect). Its trees had grown deep enough to fit single applicants. Data science capped
  the depth, stopped training once validation stopped improving, chose every setting on validation data, kept the test
  set locked and logged every setting.
- **Leakage, Month 6.** The out-of-time test came back at 0.95 against 0.79 for the model in use: too good to be true.
  Validators asked when each input is recorded. A new candidate feature, a collections flag, is only set after a loan
  has gone wrong, so the model was reading the answer. The flag was removed, the model retrained and retested before
  the gate, and the test report says why. Leakage lifts training, validation and test results alike, so it shows no
  gap between them: the warning is the score itself. **Decision:** every feature shows when it is recorded, and
  nothing recorded after the decision may be an input.
- **Memorization.** Version 4 writes no text, yet trees that fit single applicants can reveal who was in its training
  data (membership inference). In a model that writes text, memorization means repeating training records word for
  word, names and numbers included; researchers have extracted such text from a public language model, even text that
  appeared in only one document.
- **Amplified bias, Month 6.** In the past decisions behind version 4's data, applicants aged 60 and over were approved
  at 0.84 of younger applicants' rate. The draft approved them at 0.76, under Larkfield's 0.80 trigger, so no release
  until a retest passes. Causes: the income-stability feature counted pensions as unstable, like irregular freelance
  pay, and older applicants are a thin group in the data. The team fixed the feature, retested by age group at 0.88 and
  recorded why; the product owner wanted to release first, and the release waited.

## What the law and the frameworks say

- **EU AI Act** (as of November 2026; consolidated text of 27 July 2026): for high-risk systems, the data
  governance must include examining the data for possible biases, especially where outputs influence the inputs of
  later operations (feedback loops), and appropriate measures to detect, prevent and mitigate them (Art. 10(2)(f)–(g)).
  Accuracy and robustness must be appropriate and stated (Art. 15(1)); systems that keep learning must limit biased
  feedback loops (Art. 15(4)); security measures address attacks on confidentiality (Art. 15(5)). Credit scoring is
  high-risk (Annex III point 5(b)); these rules apply to it from 2 December 2027 (Art. 113(c)(i)).
- **NIST AI RMF 1.0** (AI 100-1): test sets and metrics documented (MEASURE 2.1); performance measured in conditions
  like deployment (MEASURE 2.3); validity and reliability shown, with limits of generalization documented (MEASURE
  2.5); privacy risk examined and documented (MEASURE 2.10); fairness and bias evaluated and the results documented
  (MEASURE 2.11); decide whether development should proceed (MANAGE 1.1), and develop, plan and document responses to
  the high-priority risks (MANAGE 1.3).
- **NIST SP 1270** (bias): "amplification bias" is a glossary entry; feedback loops can result in disparity
  amplification, and AI systems can perpetuate and amplify bias in their data.
- **Research:** text-generating models can memorize and reproduce training data, including personal data that
  appeared once (Carlini et al., 2021); a model's answers can reveal whether a record was in its training data, and
  among models of the same type, the more overfitted one tends to leak more, though overfitting is not the only cause
  (Shokri et al., 2017); leakage takes recurring forms, among
  them an unclean split between training and test data and features that act as a proxy for the outcome (Kapoor and
  Narayanan, 2022).

## The exam angle

These questions arrive as a test result and a choice of next step. Four traps repeat:
1. **A high score read as success.** A result that looks too good is a reason to check the inputs.
2. **A symptom fixed by tuning on the test set.** Once the test set picks the model, it can no longer grade it.
3. **Memorization treated as a quality defect.** Training data coming back out puts personal data at risk; filtering
   outputs leaves the data inside the model.
4. **More data offered as the cure for bias.** More of the same decisions carries the same skew.

## Questions from the lesson (original, written for this course)

**Question 1 (the case at the start).** An insurer in Finland trains a model to flag fraudulent claims for
investigation. On held-out test data, it beats every earlier model by a wide margin, and the project team asks for
sign-off at the next release meeting. Before the meeting, validators notice that one input does most of the work: a
review code that claim handlers enter on each claim. What should the AI governance lead do FIRST?

- A. Approve the release, since the model beat the pass mark on data it never trained on
- B. Find out when the review code is entered, and hold sign-off until that is confirmed
- C. Drop the review code, retrain the model, and bring the new test score to the meeting
- D. Retrain on several more years of claims, so the high test score can be confirmed

**Answer: B.**
- A: This is the tempting option and the first trap: a high score read as success. Held-out data only shows the model
  was not graded on its own training rows. If the review code is recorded after a claim has been judged, the outcome
  sits in the inputs, so every held-out score is inflated and the pass mark proves nothing yet.
- B: Correct. A score far above every earlier model, carried by one input, is the classic sign of leakage. The first
  step is to establish the fact that decides it: whether the code exists at the moment a new claim is scored. Holding
  sign-off until that is confirmed keeps anyone from relying on a result that may be inflated.
- C: Removing the input may turn out to be the right fix, but it acts before anyone has assessed whether the code
  leaks. The code may be legitimate if handlers enter it at intake, and a new score with no finding behind it gives the
  release meeting nothing on record about why the old one was wrong.
- D: More data cannot cure leakage. If the code is entered after the outcome, a larger data set carries the same leak
  and only confirms the inflated score. It also spends time before the cause is known, which reverses the order of
  assessing first and acting after.

*Pattern:* a score far above everything before it, carried by one input, means "suspect leakage, check when the input
is recorded" before anything else.

**Question 2 (pause and answer).** Larkfield's credit model v4 is in testing. In Month 6, the bias test shows
applicants aged 60 and over approved at 0.76 of younger applicants' rate, under the 0.80 trigger. A data scientist
proposes a quick fix: add two earlier years of loan records, decided under the old scorecards, and retrain before
anyone looks for the cause. What is the MAIN weakness of this proposal? *(A hypothetical: Larkfield did not do this.)*

- A. Older records reflect past conditions and could make the model less accurate today
- B. Retraining would undo the depth cap, so the Month 5 overfitting would come back
- C. Records decided the same way carry the same skew, and the cause stays unexamined
- D. More records would slow training and push the release gate back by several weeks

**Answer: C.**
- A: Older records can describe conditions that no longer hold, so the concern is real. It is a side cost here,
  though. The question asks for the MAIN weakness, and the proposal's central flaw is that it leaves the bias in place:
  more past decisions made the same way cannot close a gap that the data and one feature created.
- B: Settings such as a depth cap are chosen for each training run and stay in place when more data is added.
  Retraining on a larger set does not by itself bring overfitting back, so this option names a risk the proposal does
  not create.
- C: Correct. The earlier loans were decided under the same scorecards, so they carry the same pattern that put older
  applicants behind. Adding them repeats the skew and can even entrench it. Retraining before anyone looks for the
  cause also skips the step that matters: finding why the model widened the gap, such as a feature that misreads
  pension income.
- D: A few weeks of delay is a schedule matter, and a bias finding under the trigger already holds the release. The
  MAIN weakness is that the proposal would not fix the gap, so the time would be spent without a result the gate can
  accept.

*Pattern:* when a model widens a group's gap, look for the cause in the data and the features; more of the same data
is the fourth trap.

**Question 3 (pause and answer).** A bank in South Korea fine-tunes a language model on five years of
customer-service chat logs so that it can draft replies for its agents. In testing, the quality of its drafts beats the
target the bank set. A tester then finds that, given the start of a message, the model sometimes completes it with a
real customer's account number and home address. What is the BEST response before the model is released?

- A. Add an output filter that blocks account numbers, then retest the drafts before release
- B. Release the drafts to agents only, since agents already handle customer account details
- C. Retrain on more chat logs, so that no single conversation is learned closely enough to repeat
- D. Hold release while privacy assesses exposure and identifiers are masked in training data

**Answer: D.**
- A: Filtering outputs treats the finding as a quality defect, the third trap. A retest checks the filter, not the
  model: the account numbers and addresses are still stored in it, other prompts may draw them out, and the bank has
  not assessed whose data is exposed. A filter can be a useful extra control, but it is not the response.
- B: Agents seeing account data in their own work does not make it acceptable for a model to place one customer's
  details in drafts written for other customers, and those drafts are meant to reach customers. Limiting who sees them
  reduces exposure but leaves the memorized data in the model.
- C: This assumes memorization is only overfitting that more data dilutes. Research on language models shows they can
  memorize and repeat text that appears in a single document even when trained on very large data sets, so retraining
  on more logs that still hold the identifiers leaves the risk in place.
- D: Correct. A model that reproduces real customers' account numbers holds personal data it can disclose, so
  release waits on privacy: involve the privacy function, assess whose data is exposed and how, and fix the cause
  in the training data, by removing or masking identifiers and retraining, with a training-data extraction test before release.

*Pattern:* training data coming back out is a privacy finding first; the response is owned by privacy and fixed at the
source.

## Key terms

| Term | Meaning |
|---|---|
| **Overfitting** | A model learning its training data so closely, noise included, that it performs well on that data and poorly on new data |
| **Data leakage** | Information that would not be available when the model is used getting into training, for example test records in the training set or a field recorded after the outcome, which makes test results look better than real performance |
| **Memorization** | A model storing specific training examples and reproducing them in its outputs, which can expose personal or copyrighted data |
| **Bias amplification** | A trained model treating groups more unequally than the data it learned from, so that a gap in the data comes out wider |

## Video chapters

- **0:00** Four symptoms
- **0:28** Where we are
- **0:38** A case to start
- **1:07** Symptom, cause, response
- **5:28** The exam angle
- **6:08** Pause and answer
- **7:24** Summary and key terms

## Sources (read the originals; nothing here is copied from them)

- Regulation (EU) 2024/1689 (EU AI Act), consolidated version including Regulation (EU) 2026/1744: Art. 10(2)(f)–(g),
  Art. 15(1), (4) and (5), Art. 113(c)(i), Annex III point 5(b):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- NIST AI 100-1, AI Risk Management Framework 1.0, Table 3, MEASURE 2.1, 2.3, 2.5 (p. 29), 2.10, 2.11 (p. 30); Table
  4, MANAGE 1.1, 1.3 (p. 32): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST SP 1270, Towards a Standard for Identifying and Managing Bias in Artificial Intelligence (2022), section 3.1.1
  (p. 17) and the glossary entry "amplification bias" (p. 49):
  https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1270.pdf
- Carlini et al., "Extracting Training Data from Large Language Models", USENIX Security 2021:
  https://arxiv.org/abs/2012.07805
- Shokri et al., "Membership Inference Attacks against Machine Learning Models", IEEE Symposium on Security and Privacy
  2017: https://arxiv.org/abs/1610.05820
- Kapoor and Narayanan, "Leakage and the reproducibility crisis in machine-learning-based science", Patterns 4(9), 2023
  (preprint 2022):
  https://arxiv.org/abs/2207.07048

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's. This
lesson covers performance indicator III.B.4.*
