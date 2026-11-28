# Lesson 2.3 · How machine learning works, in plain English

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** A machine learning model is made from data by training, then used by inference. Each step in between
is a choice that people make, and each choice is something governance can ask about.

## One data set in, one model out

```
 LOAN RECORDS (training data)                 TRAINING                    MODEL
 features ........................ label     an algorithm adjusts        what training leaves
 income | employment | debts | ... | default   itself until its guesses    behind, saved as one
   (people choose them)            | in 12 mo  fit the labels; some        version (Larkfield's:
                                   |           records held back for       hundreds of small
                                   |           testing                     decision trees)
 -------------------------------------------------------------------------------------------------
 INFERENCE: new applicant's features ──► model ──► "6% probability of default"
            ──► credit policy (set by people): approve ≤ 3.5% · underwriter 3.5–8% · decline > 8%
```

| Part | In plain words | What governance asks |
|---|---|---|
| Data | Past records: one line per past borrower, one column per thing known when they applied | Where did the records come from, and may we use them for this purpose? The model can learn only what they hold |
| Features | The columns the model may learn from. Larkfield's version 4 uses 38; sex, nationality, ethnicity and marital status are left out, and age is used only for the 18+ check and fairness tests | Why is each feature in, and why is each one out? |
| Label | The known answer each record carries: here, default within 12 months | Does it measure what we mean? A borrower who stops paying in month 13 counts as a good loan here |
| Training | An algorithm works through the records again and again, adjusting until its guesses fit the labels | Which data, features and label made which version? |
| Model | What training leaves behind, saved as a version and sent to validation | Can each version be traced back to its data and choices? |
| Inference | Running the trained model on new input: one new applicant in, a probability out (Larkfield: about 950,000 applications a year) | The model gives a probability; people set the thresholds that turn it into a decision, so the thresholds need an owner |

**The model does not learn while it scores.** Inference uses the model without changing it. It changes when someone
retrains it, which sends the system back to the Data stage. A system built to keep learning in use (adaptive) is a
design choice that must be documented.

**An analogy, and where it breaks.** Training is like a trainee underwriter studying old files with the outcome
attached. The difference matters: the trainee can ask why; the model sees only its columns, so whatever the columns
miss, the model misses too.

## Three ways to learn

| Type | What it learns from | Example | The governance question it raises first |
|---|---|---|---|
| Supervised learning | Examples with known answers (labels) | Larkfield's credit model; a spam filter | Are the labels right, and do they measure what we mean? |
| Unsupervised learning | Data with no labels: it finds groups (clusters) or oddities (anomalies) by itself | Grouping applicants who look alike; flagging an unusual application | What does each group mean, who decides, and does a group quietly track a trait such as age? |
| Reinforcement learning | Its own experience: it acts, sees what happens, and gets a reward or a penalty | A robot arm learning to grasp; a reminder system rewarded when payments arrive | What does the reward pay for and leave out? Set limits and trial it in simulation before real people |

## Key terms

- **Feature:** one measurable input variable that a model learns from, such as income or existing debts; people decide which features go in and which are left out.
- **Label:** the known answer attached to each training example in supervised learning, which the model learns to predict; choosing it defines what the model tries to get right.
- **Training:** the process in which a learning algorithm adjusts a model's parameters so that its outputs fit the patterns in training data.
- **Model:** the artifact a learning algorithm produces from data: a mathematical function with learned parameters that maps inputs to outputs.
- **Inference:** the use of a trained model to produce an output from new input.
- **Supervised learning:** machine learning from examples that carry labels, so the model learns to map inputs to known outputs.
- **Unsupervised learning:** machine learning from data without labels, in which the model finds structure such as clusters or anomalies by itself.
- **Reinforcement learning:** machine learning in which an agent learns which actions to take by receiving rewards or penalties for the outcomes of its actions.

## The trap

**Unsupervised is about labels, not about people.** It means the training data has no labels; it says nothing about
whether a person oversees the system in use. **Scoring is not training.** Running a model on a new case is inference
and does not change the model, unless the system was deliberately built to keep learning. Exam stems describe the
learning and rarely name it: known outcomes point to supervised, no labels and a search for groups point to
unsupervised, trial and reward point to reinforcement.

## The question from the lesson

**Question 1.** Larkfield's credit model, version 4, was trained on six years of past loan records. Each record holds what Larkfield knew about the applicant when they applied, such as income, employment type and existing debts, together with whether the borrower defaulted within 12 months. In use, the model gives each new applicant a probability of default. Which description of how this model learns is MOST accurate?

- A. Supervised learning, since each record holds the known outcome to be predicted
- B. Unsupervised learning, since most applicants are decided without a person's review
- C. Reinforcement learning, since the model improves each time it scores an applicant
- D. Generative AI, since the model creates a fresh probability for each applicant

**Answer: A.** Correct. Every training record is paired with its known outcome, the label (default within 12 months), and the model learns to map the features to that outcome. Learning from labeled examples is what defines supervised learning.
- **B:** Unsupervised describes training data without labels; it says nothing about whether people review the system's outputs in use. These records carry a label, so the learning is supervised, however automated the decisions are.
- **C:** Scoring a new applicant is inference: it uses the trained model without changing it. Reinforcement learning means learning by trial and error from rewards, and nothing in this setup gives the model a reward or a penalty.
- **D:** A probability of default is a prediction about the applicant, so the model is predictive AI. Generative AI produces new text, images, audio or code, and a number estimated for each case does not make a model generative.

## Pause and answer

**Question 2.** Brannoch Hospital's data team trained a model on 40,000 past appointments, each marked with whether the patient attended. The model now flags new bookings at risk of a no-show, and the team has set no date for retraining. A manager says the model will keep improving because it learns from every booking it scores. Which response corrects the manager BEST?

- A. It improves by reinforcement learning, as each missed appointment acts as a penalty
- B. Scoring a booking is inference, leaving the model unchanged until it is retrained
- C. It improves only once switched to unsupervised learning, as new bookings lack labels
- D. It improves when features are added, as features change it without retraining

**Answer: B.** Correct. Running a trained model on new input is inference, and it does not change the model's learned parameters. This model changes only when the team retrains it on newer records, which is why monitoring and a retraining plan matter.
- **A:** A missed appointment can feel like a penalty, but nothing here feeds outcomes back to the model as rewards. Reinforcement learning needs a system built to act, receive a reward signal and adjust; this model was trained once on labeled records.
- **C:** Unsupervised learning finds groups or outliers in unlabeled data; it would not turn scoring into training. New bookings lacking labels is normal for any model in use, since the outcome is what the model is asked to predict.
- **D:** A model learns from features only during training. Adding a feature means building and training a new version, so it is a retraining, not a way for the current model to improve while it scores bookings.

## Pause and answer, one more

**Question 3.** Quillmere Logistics is training a system to plan delivery routes. Instead of learning from records of past routes, the system tries routes in a simulation of the company's road network and earns points for every parcel delivered on time. Which governance question is MOST specific to this way of learning?

- A. Were the past routes used in training labeled correctly as efficient or not?
- B. Do the groups of similar routes that the system found make sense to planners?
- C. Can drivers get an understandable reason for each route the system gives them?
- D. Does the points scheme reward anything unsafe, such as speeding to make a deadline?

**Answer: D.** Correct. Trial, error and points mean reinforcement learning: the system learns whatever earns reward. If on-time delivery is all that scores, it may learn unsafe shortcuts, so the reward and its limits are what governance must check.
- **A:** Label quality is the central question for supervised learning, which learns from records with known outcomes. This system learns from its own trials in a simulation and has no labeled past routes to check.
- **B:** Interpreting groups the system found is the central question for unsupervised learning. This system is not clustering routes; it is learning which actions earn points.
- **C:** Explaining outputs to the people affected matters for many AI systems, whatever way they learn. It is a fair question here, but nothing makes it specific to learning by trial and reward.

## Primary sources

- European Commission, Guidelines on the definition of an artificial intelligence system established by Regulation
  (EU) 2024/1689 (AI Act), C(2025) 5053 final, 29 July 2025, paras (22)–(23) on adaptiveness, (28) on the building and
  use phases, (33)–(37) on supervised, unsupervised, self-supervised and reinforcement learning,
  https://ai-act-service-desk.ec.europa.eu/sites/default/files/2025-08/commission_guidelines_on_the_definition_of_an_artificial_intelligence_system_established_by_regulation_eu_20241689_ai_actenglish_nf2skcqfrtjdfggjavcodopcwz4_112455.PDF
- EU AI Act, Regulation (EU) 2024/1689, recital 12 (machine learning approaches that learn from data),
  http://data.europa.eu/eli/reg/2024/1689/oj

*Larkfield Financial, Brannoch Hospital and Quillmere Logistics are fictional. Indicator numbers are this course's.
Questions are original exam-style questions written for this course.*
