# Lesson 1.7 · How the questions are built: a first look

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Exam format and the New York City rule checked 27 November
2026.*

The questions below are original exam-style questions written for this course.

## The four parts of a question

| Part | What it is | What to do with it |
|---|---|---|
| Scenario | A few sentences of facts | Find **who is acting** (developer or deployer) and **which life-cycle stage** the system is at; every fact is there for a reason |
| Stem | The sentence that asks the question, after the facts | The same facts can carry a different stem, so answer the stem in front of you |
| Qualifier | The word in the stem that decides between defensible options: FIRST, BEST, MOST likely, PRIMARY, IMMEDIATELY, or NOT, EXCEPT, LEAST | Go through the stem twice, the second time for this word |
| Options | One keyed answer; each other option is built on a real misconception | Look for the four patterns below |

**How wrong options are built:** the right step at the wrong time · the right duty for the wrong actor · blind trust in
someone's word (a vendor's summary, a certificate, one clean test) · a response that goes too far.

**The governance-ideal answer.** When several options are things a good team would do, the exam keys the one that
follows governance order, within the actor's role: **assess → involve → document → act**. The exception: when harm is
happening right now, containing it comes first.

## Three forms to recognize

| Form | How you spot it | How to work it |
|---|---|---|
| Select-N item | The stem ends "Select 3" (or 2); five options | Judge each option on its own, true or false; credit only for exactly the right set, no partial credit |
| Negative stem | NOT, EXCEPT or LEAST in the stem | Three options fit; hold each against the stem as a yes or a no and find the odd one out |
| Case-study set | One longer scenario (dates, names, a detail that doesn't matter) shared by several questions | Read the story once for who acts and at which stage; let each stem send you back to the facts it needs |

## Key terms

- **Qualifier:** the word in a question stem that decides which defensible option is the answer, such as FIRST, BEST,
  MOST, PRIMARY or LEAST.
- **Select-N item:** a multiple-choice question that states how many options to choose and gives credit only when
  exactly the correct set is chosen.
- **Negative stem:** a question whose stem asks for the option that does not fit, using a word such as NOT, EXCEPT or
  LEAST.
- **Case-study set:** a group of questions that share one longer scenario, each testing a different point.
- **Governance-ideal answer:** the option keyed when several are defensible: the one that follows governance order
  (assess, involve the right people, document, then act) within the actor's role, unless harm is occurring now and
  must first be contained.

**The trap:** choosing the step that feels most responsible (monitor closely, trust the vendor's test, tell people)
before the facts are assessed. The qualifier asks which step comes first, not which step is good.

## The lesson's three questions

All three share one scenario (Larkfield Financial is fictional):

> Larkfield Financial bought a CV-screening tool that ranks job applicants and uses it for its European roles. HR now wants to use the same tool for new customer-service roles in New York City, starting next month. The vendor says the tool is fair and offers its own test summary.

### Question 1 · the opening question (scenario, qualifier FIRST)

What should Larkfield's AI governance lead do FIRST?

- **A.** Start the New York use and monitor the rankings closely through the first month.
- **B.** Accept the vendor's fairness summary as enough evidence for the New York roles.
- **C.** Assess the New York use against local law, with HR, legal and the vendor.
- **D.** Tell New York applicants that a software tool will help rank their applications.

**Key: C.**

- **A** (not keyed): Monitoring is a real deployer duty, but it belongs after the system is in use. Starting first and watching later acts before anyone has assessed the new city, the new roles or the law that applies there, so it fails the qualifier FIRST.
- **B** (not keyed): This is blind reliance. A vendor's own summary is one input to an assessment, never a substitute for it: it may not cover these roles, this applicant pool or New York's rules, and the deployer stays responsible for its use.
- **C** (keyed): Correct. A new city and new roles make this a new deployment decision, so the governance order starts here: assess the use and the law that applies, involving HR, legal and the vendor. As of November 2026, New York City requires an independent bias audit within the year before such a tool is used.
- **D** (not keyed): Telling applicants is a sound transparency step, and New York's rules call for notice, but it is the right step at the wrong time. What the notice must say depends on the assessment, which has not happened yet.


### Question 2 · pause and answer (select-N: Select 3)

Which THREE should Larkfield request from the vendor as evidence for its assessment of the New York use? Select 3.

- **A.** Bias test results by applicant group, for roles like the New York ones
- **B.** A signed statement from the vendor that the tool's rankings are fair
- **C.** A description of the data the ranking model was trained on
- **D.** The model's source code, so Larkfield can retrain the model in house
- **E.** Instructions for how recruiters should use and check the rankings

**Key: A, C, E.**

- **A** (keyed): Correct. Results broken down by applicant group, for comparable roles, are evidence Larkfield can examine against its own risk thresholds before the tool ranks New York applicants.
- **B** (not keyed): A signed statement is an assurance, not evidence. Relying on it is blind reliance: it shows nothing Larkfield can test, and the deployer remains responsible for the outcomes of its own use.
- **C** (keyed): Correct. Knowing what the model learned from lets Larkfield judge whether it fits New York's applicant pool and these roles, and where bias from past hiring decisions could enter.
- **D** (not keyed): A deployer of a bought tool does not retrain the vendor's model; that is the developer's work. Asking for source code reaches outside the deployer's role and does not help assess this use.
- **E** (keyed): Correct. The vendor's instructions for use tell Larkfield how the tool is meant to be used and overseen, which the assessment needs in order to plan recruiter review and training.


### Question 3 · pause and answer (negative stem: EXCEPT)

Each step below fits Larkfield's role as the deployer of this tool EXCEPT:

- **A.** Having trained recruiters review the rankings before any applicant is turned down
- **B.** Retraining the vendor's ranking model on Larkfield's own past hiring decisions
- **C.** Telling New York applicants that a tool helps rank their applications
- **D.** Checking the rankings regularly for gaps between groups of applicants

**Key: B.**

- **A** (not keyed): Fits the deployer's role. Assigning trained people to oversee the tool's output is a core deployer task, and here it keeps a person between the ranking and any decision about an applicant.
- **B** (keyed): Correct: this is the step that does not fit. Retraining the model is development work that belongs to the vendor as developer; a deployer using a subscribed tool can require, contract, monitor or pause its own use, but cannot retrain the model itself.
- **C** (not keyed): Fits the deployer's role. Telling the people affected that a tool is used in decisions about them is the deployer's job, because only the deployer knows where and how it uses the tool.
- **D** (not keyed): Fits the deployer's role. Monitoring its own use, including differences in outcomes between groups, is a deployer duty, and the results go back to the vendor when they show a problem.


## Sources (checked 27 November 2026)

- New York City Department of Consumer and Worker Protection, Automated Employment Decision Tools (Local Law 144 of
  2021): https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), Core: MAP 1.1, GOVERN 6.1, MEASURE 2.11, MANAGE 3.1:
  https://airc.nist.gov/airmf-resources/airmf/5-sec-core/ · full text: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Regulation (EU) 2024/1689 (EU AI Act), Art. 3 and Art. 26: https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- The exam's official format and rules: https://iapp.org/certify/aigp/

*Indicator numbers are this course's. Questions 1–3 test IV.A.1, IV.B.1 and I.B.5.*
