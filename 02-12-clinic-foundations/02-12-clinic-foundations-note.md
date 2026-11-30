# Lesson 2.12 · Clinic: foundations questions worked aloud

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Eight exam-style questions written for this course, on the four foundations of Domain I: what AI is and
its types, the risks and harms it brings (bias included), the characteristics that make it need its own governance,
and the principles of responsible AI. Each one is worked with the same four moves, and every option, right or wrong,
is explained below. Larkfield Financial, in questions 6 and 8, is the course's fictional company.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Idea and stage | Which idea is being tested? Where is the system on the life cycle, if the story places it? | Options that answer a different idea (a control for the wrong characteristic, a test for the wrong principle) |
| 2 · Seat | Who is acting, on whose system? | Actions outside the actor's power |
| 3 · Qualifier | Which capitalized word decides between good options: FIRST, BEST, MOST, EXCEPT, Select 3? | Good steps in the wrong order; the right idea at the wrong strength |
| 4 · Eliminate | Which misconception is each wrong option built on? | Each wrong option, one reason at a time |

## The patterns this clinic practises

| Pattern | Questions |
|---|---|
| Name a type of AI by what it hands you (its output), whatever technique sits inside | 1, 5 |
| Match each characteristic of AI to its own control; ordinary software controls stay, and answer none of them | 2, 6 |
| Let the stem's facts strike the options: each wrong kind of bias is ruled out by one fact | 3 |
| Check what the stem has already satisfied, then name the principle that is still missing | 4 |
| Turn a negative stem around: find the options that belong, and the one left over is the answer | 2, 7 |
| In a select three, each keyed option must earn its place, and neighbors (fairness, security) are the trap | 8 |

## Key terms

- **Qualifier:** the word in a question stem that decides which defensible option is the answer, such as FIRST,
  BEST, MOST, PRIMARY or LEAST.
- **Negative stem:** a question whose stem asks for the option that does not fit, using a word such as NOT, EXCEPT or
  LEAST.
- **Select-N item:** a multiple-choice question that states how many options to choose (for example, "Select 3") and
  gives credit only when exactly the correct set is chosen.

## The trap

Two traps run through Section 2's questions. The first is a label that pulls you toward the wrong idea: "large
language model" sounds generative even when its only output is a category, and "more accurate" sounds fairer even
when the errors fall on one group. The second is a true statement answering the wrong question: every wrong option
in questions 2, 6 and 8 is a real control or a real test, for a different characteristic or a different principle.

## The eight questions

**Question 1** (types of AI · medium · scenario)

A consumer lender runs an algorithm over two years of its customers' account activity. The data carries no labels,
and nobody tells the algorithm what to look for. It sorts the customers into six groups. The head of collections
wants to call group four "likely to default" and lower those customers' credit limits next month. What should the
lender do FIRST?

- **A.** Lower group four's limits now, since the algorithm found that pattern in real data
- **B.** Retrain the algorithm with a reward per repayment so it learns which group defaults
- **C.** Have people check what group four's customers share, including any link to age
- **D.** Tell group four's customers that an AI system has placed them in a higher-risk group

**Answer: C.**

- **A:** Unsupervised learning finds groups in data with no labels, so nothing told the algorithm that group four
  defaults. Treating a cluster as a prediction confuses it with supervised learning, and acting on it next month
  skips the check that the qualifier FIRST calls for.
- **B:** Reinforcement learning learns from rewards for actions; it is a different way of learning, and switching to
  it does not explain the group already found. Rebuilding the system first acts before anyone knows what group four
  is.
- **C:** Correct. Groups found without labels carry no meaning until people interpret them, and a group can quietly
  track a protected trait such as age through other data. Checking what the group shares comes before any use, so it
  is FIRST: every other step depends on it.
- **D:** Telling customers is a transparency step, but here it would announce a label nobody has checked. Notice
  follows a decision about the group, so it cannot come FIRST.

*The pattern:* Unsupervised learning finds structure, such as clusters, in data that carries no labels. Nobody told
the algorithm what a group means, so a name like "likely to default" is a human guess until people check it, and a
cluster can track a protected trait through other data. The cue is a story where the data has no labels and someone
wants to act on a group. The qualifier FIRST asks for the step every other step depends on: interpret and check the
group before limits change or customers are told. Lesson 2.3.

**Question 2** (characteristics of AI · hard · scenario, negative stem)

A retailer is replacing the fixed formula that orders its stock with a machine learning model that forecasts demand
for each store. Its AI governance head lists controls to add on top of the ordinary software process. Each control
below answers a characteristic of AI that the ordinary process misses EXCEPT:

- **A.** Monitor incoming sales data for shifts away from the data the model learned from
- **B.** Use a separate method to show which factors drove each store's forecast
- **C.** Measure forecast errors across many weeks and set the error the business accepts
- **D.** Require a second engineer to approve every change to the model's code before release

**Answer: D.**

- **A:** This answers data dependency: the model is only as good as its data and can slip with no code change once
  incoming sales stop resembling what it learned from. An ordinary software process does not watch the data, so this
  control belongs.
- **B:** This answers opacity: a forecast's reasons are spread across learned patterns, so no line of code explains
  it. A separate explanation method is a control for AI, so it belongs in the list.
- **C:** This answers probabilistic output: forecasts are estimates that will sometimes be wrong, so the business
  measures errors over many cases and sets the error it accepts. A fixed formula is checked once; a model is not.
- **D:** Correct, this is the exception. Two-person approval of code changes is ordinary change control. The model
  needs it too, but it answers no characteristic of AI, because a model can drift or err while its code stays
  untouched.

*The pattern:* An AI system keeps the ordinary software controls, such as change control, access rights and security
reviews, and adds controls for what sets it apart: data dependency, opacity, probabilistic output, complexity,
autonomy, speed and scale, and potential for harm or misuse. In a negative stem, turn the question around: three
options each answer one of those characteristics, and the exception is the control that would be just as complete
for a fixed formula. Code approval guards the code, while a model's behavior also moves with its data. Lesson 2.7.

**Question 3** (risks, harms and bias · medium · scenario)

A parcel company's model scores its couriers for a quarterly incentive payment. The team chose average minutes per
delivery as the main feature, to capture how hard each courier works. Rural couriers, 40 percent of staff, drive long
distances between stops, and almost none of them earn the payment, although their customer ratings and on-time
records match those of urban couriers. The payments follow automatically from the scores. Which kind of bias does
this MOST likely show?

- **A.** Measurement bias: the chosen feature captures effort unequally across route types
- **B.** Representation bias: rural couriers are too small a share of the data to learn from
- **C.** Historical bias: past managers' judgments of couriers carried an unfair preference
- **D.** Automation bias: managers accept the model's scores without questioning them enough

**Answer: A.**

- **A:** Correct. Minutes per delivery was chosen to measure effort, but long rural distances push it up whatever the
  courier does, so the feature measures effort unequally across groups. That is measurement bias, which entered at
  the Design stage when the feature was chosen.
- **B:** Representation bias comes from a group being a small slice of the data. Rural couriers are 40 percent of
  staff, so they are well represented; the problem is what the feature measures.
- **C:** Historical bias comes from past unfair decisions recorded in the data. These scores are computed from
  delivery times, not from managers' judgments, so no past decision carries the skew.
- **D:** Automation bias is people relying too much on a system's output. The payments follow from the scores with no
  manager involved, so there is no human reliance here to cause the pattern.

*The pattern:* Measurement bias arises when a feature or label measures the intended quality inaccurately, or
unequally across groups. The cue is a metric that stands in for what the organization cares about and depends on
circumstances one group cannot change, here the length of its routes. Each wrong option names a real kind of bias,
and the stem rules each one out with a fact: the group is 40 percent of staff, the scores come from delivery times,
and no manager is involved. The qualifier MOST likely asks which kind the facts support best. Lesson 2.9.

**Question 4** (responsible AI principles · medium · scenario)

A city's benefits office uses a model to flag applications for a fraud check, and a caseworker reviews every flag
before any payment is held. Residents are not told that a model is involved. When a resident asks why her payment was
held, staff explain clearly which facts in her application raised the flag, and a named manager handles appeals.
Which principle does the office fall short of MOST clearly?

- **A.** Explainability, because each resident should get an understandable reason for a flag
- **B.** Transparency, because residents should be told that a model is part of the process
- **C.** Accountability, because someone identified must answer for the model's outcomes
- **D.** Human-centricity, because a person rather than a model should decide on fraud

**Answer: B.**

- **A:** Explainability means giving a person an understandable reason for a specific output. Staff already explain
  which facts in her application raised the flag, so this principle is met for anyone who asks.
- **B:** Correct. Transparency means people are told, in a meaningful way, that AI is in use, how it is used and its
  limits. Residents are never told that a model screens their applications, so they learn it only if they think to
  ask.
- **C:** Accountability means identified people answer for a system's outcomes and can correct it. A named manager
  handles appeals, so that principle is in place.
- **D:** Human-centricity asks that AI serve people's well-being, rights and dignity; it does not forbid models. A
  caseworker reviews every flag before a payment is held, so a person already stands between the model and the
  outcome.

*The pattern:* Transparency and explainability are neighbors the exam likes to swap. Transparency tells people, about
the system in general and before they ask, that AI is in use, how it is used and what its limits are. Explainability
gives one person an understandable reason for one output, usually once they ask. A clear answer to one resident tells
no other resident that a model screens them. The cue is a stem where people are never told a system is involved.
Check which principles the stem has already satisfied: the reasons cover explainability, the manager covers
accountability, the caseworker covers human review. What is left is telling people. Lesson 2.11.

**Question 5** (types of AI · hard · scenario)

An insurer in South Korea uses a large language model to read each incoming customer complaint and assign it one of
12 categories. The category decides which team handles the complaint. The model writes nothing that customers or
staff read; its only output is the category. Which check follows MOST directly from the kind of output this system
produces?

- **A.** Check any text it writes against approved sources, as such models can invent facts
- **B.** Limit which systems it can act in and log each action, as it routes complaints alone
- **C.** Measure how often it assigns the wrong category, overall and per kind of complaint
- **D.** Control who may edit the 12 categories, since the insurer wrote that list itself

**Answer: C.**

- **A:** Checking for invented facts is the main check for generated text. This model's only output is a category,
  and nobody reads any text from it, so the risk of fluent false statements has nowhere to appear in this use.
- **B:** Tool permissions and action logs govern an agent that plans steps and acts in other systems. This model
  returns a category that decides routing; it calls no tools and takes no actions of its own.
- **C:** Correct. The type follows the output: a category is a prediction, so the check that follows is how often the
  prediction is wrong, broken down by kind of complaint because errors can gather in one kind. Being a large language
  model does not make this use generative.
- **D:** Governing who edits the rules is the control for a rule-based system. The category list is an input people
  defined; the model's choice among the categories is learned, and that choice is what can go wrong.

*The pattern:* Classify an AI use by what it hands you, not by the technique inside it. A large language model that
returns one of 12 categories is making a prediction, a classification, so the governance concern is how often that
prediction is wrong and for whom, measured overall and by segment. The trap is the label: "large language model"
pulls candidates toward the checks for generated text. The decisive fact is that the only output is a category nobody
reads as text. The qualifier MOST directly asks for the check tied to that output type. Lesson 2.2.

**Question 6** (characteristics of AI · hard · scenario · Larkfield Financial, fictional)

Until Month 11, Larkfield's customer assistant only answers customers' questions. In Month 11, Larkfield gives it
tools: it can see a signed-in customer's account summary, change contact details after an extra identity check, and
prepare payment-holiday requests. Which control BEST answers the characteristic of AI that this change raises the
most?

- **A.** Ask each question many times and set a limit on how often answers may be wrong
- **B.** Have staff approve each payment holiday and keep one switch that turns all tools off
- **C.** Show which approved passages each answer drew on, so that reviewers can trace it
- **D.** Watch incoming customer questions for drift away from the ones seen in testing

**Answer: B.**

- **A:** Repeated testing with an error limit answers probabilistic output. The assistant's answers could vary before
  Month 11 as well, so this control does not address what the tools change.
- **B:** Correct. Tools let the assistant act in Larkfield's systems instead of only answering, so autonomy rises
  most. Autonomy calls for deciding where a person steps in and keeping the power to stop: a staff approval on payment
  holidays and one switch for all tools do both.
- **C:** Tracing answers to their sources answers opacity, which matters for any assistant. The Month 11 change is
  about actions the assistant can now take, and this control governs none of them.
- **D:** Watching for drift answers data dependency. Customer questions could drift before Month 11 as well; the new
  risk is what the assistant can now do in other systems.

*The pattern:* When a system gains tools, the characteristic that rises most is autonomy: it can now act in other
systems, and an action taken in error has already happened. Governance answers autonomy by deciding where a person
steps in and by keeping the power to override and stop. Each wrong option is a real control for a different
characteristic that the assistant already had before the change. Name the characteristic the change raises, then
pick its control. The qualifier BEST asks for the control matched to that characteristic. Lesson 2.7.

**Question 7** (risks, harms and bias · hard · scenario, negative stem)

A bank's head of data science drafts a one-page briefing on bias for new analysts, and the head of model validation
reviews it before it is sent. Each statement in the draft is accurate EXCEPT:

- **A.** Raising a model's overall accuracy also narrows its error gaps between groups
- **B.** Accurate records can still teach a model the unfair decisions they describe
- **C.** A feature left in the data can carry a protected trait the inputs leave out
- **D.** Reviewers who rarely disagree with a model can let its errors pass unchecked

**Answer: A.**

- **A:** Correct, this is the inaccurate statement. Training aims to be right on average, so the largest groups shape
  the model most; overall accuracy can rise while a smaller group's errors stay high or grow. Gaps show up only when
  results are measured group by group.
- **B:** Accurate. This is historical bias: the records describe past decisions correctly, the decisions themselves
  were unfair, and the model learns them.
- **C:** Accurate. This is a proxy variable: a feature such as a postal code can stand in for a protected trait, so
  leaving the trait out of the inputs does not remove its effect.
- **D:** Accurate. This is automation bias: people who rely too much on a model's output accept its errors, so their
  review stops catching them.

*The pattern:* A negative stem tests all four options: three are true and one does not belong. Here three statements
describe real ways bias enters a system: historical bias in the records, a proxy among the features, and automation
bias in use. The odd one out is a common belief, that a more accurate model is a fairer one. Accuracy is an average,
so it can hide a group whose errors are much higher, which is why outcomes and errors are measured group by group.
Turn the stem around: find the three true statements first, and the false one is left. Lesson 2.9.

**Question 8** (responsible AI principles · hard · scenario, select three · Larkfield Financial, fictional)

In Month 6, Larkfield's model validation team plans the tests that credit model version 4 must pass under the safety
and reliability principle before release. Which THREE tests belong in that plan? Select 3.

- **A.** Compare approval rates for applicants aged 60 and over against younger applicants
- **B.** Compare predicted with observed default in every customer segment
- **C.** Score the latest six months of applications, kept out of training
- **D.** Send many varied applications to see whether the model can be copied
- **E.** Re-test with a shifted mix of applicants, such as many more self-employed

**Answer: B, C and E.**

- **A:** This is the fairness test: an approval-rate ratio between groups asks whether a group loses out without good
  reason. It is a real test for version 4, under a different principle.
- **B:** Correct. This is calibration, whether predicted default matches observed default, checked segment by segment
  so that one segment's errors cannot hide in the average. It tests whether the model performs as intended.
- **C:** Correct. Testing on the most recent months, held out of training, checks that performance holds over time and
  on data the model never saw, which is what reliability asks.
- **D:** This is the extraction test: whether someone could rebuild a working copy of the model from its answers. It
  protects the model from people, which belongs to the security principle.
- **E:** Correct. This is robustness, the stress version of reliability: whether performance holds when inputs or
  conditions differ from those the model was trained on.

*The pattern:* Safety and reliability asks whether a system keeps performing as intended, without failure, over time
and under the conditions it is meant for, and harms no one; robustness asks the same under changed or hostile
conditions. On a credit model, its tests are calibration by segment, performance on recent unseen data, and a stress
test with a shifted mix of applicants. Neighbors are the trap in a select-N item: an approval-rate comparison tests
fairness, and an extraction attack tests security. Each keyed test is needed on its own, and there is no partial
credit. Lesson 2.10.

## Primary sources

- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023): Section 3.1 (valid and reliable), Sections 3.4 and
  3.5 (accountable and transparent; explainable and interpretable), Section 3.7 (fair, with harmful bias managed),
  MAP 3.5 and MANAGE 2.4 (human oversight; disengaging a system), Appendix B (how AI risks differ from traditional
  software), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 600-1, Generative AI Profile (July 2024), risk 2, confabulation,
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- OECD AI Principles (Recommendation of the Council on Artificial Intelligence, OECD/LEGAL/0449, amended 2024),
  principle 1.3, transparency and explainability (making people aware of their interactions with AI systems),
  https://oecd.ai/en/dashboards/ai-principles/P7
- European Commission, Guidelines on the definition of an artificial intelligence system under the EU AI Act,
  C(2025) 5053 final, paragraphs 33 and 35 (supervised and unsupervised learning),
  https://ai-act-service-desk.ec.europa.eu/sites/default/files/2025-08/commission_guidelines_on_the_definition_of_an_artificial_intelligence_system_established_by_regulation_eu_20241689_ai_actenglish_nf2skcqfrtjdfggjavcodopcwz4_112455.PDF

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
