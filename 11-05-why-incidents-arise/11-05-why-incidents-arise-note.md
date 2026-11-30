# Lesson 11.5 · Why incidents arise

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Monitor stage, in the developer's seat. A developer's work does not stop at Release: when a
system it built fails in use, finding out why is still its job.

**The idea.** One failure in use can grow from different roots. **Root-cause analysis** works back from the failure to
the reason it happened, so that the fix lands on the cause and not on the symptom. For AI systems, five roots keep
coming back. Each leaves different evidence, and each kind of evidence sits with a different team, which is why the
review needs more than the team that built the model.

## One failure, five roots

| Root | What it is | The evidence that tells it apart | Who sees that evidence | Where the course prevents it |
|---|---|---|---|---|
| **Brittleness** | The model does well on inputs like its training data and fails sharply on inputs just outside them | Errors cluster at the edge of what the model was trained on: a new kind of applicant, a value it never met | Data science; model validation | Representative test sets and the out-of-time test (10.3); documenting where results stop holding (10.6) |
| **Weak robustness** | The model does not keep its performance when inputs shift slightly or someone pushes on them | A flip: nudge one input slightly, or craft one, and the answer changes | Data science; security | Robustness as a principle (2.10); security and attack testing (10.4); red teaming (11.3) |
| **Poor data** | The inputs are wrong or thin: gaps, errors, groups the data barely covers | Correct the input, score it again, and the answer comes out right; lineage leads back to the field that broke | Data engineering; data science | Quality and fitness for purpose (10.1); lineage and provenance (10.2) |
| **Thin testing** | The model did what it was built to do, in a situation nobody tested | The test plan has no test for the failing case; passing every test proved nothing about it | Model validation (risk); data science | The test plan and the kinds of test (10.3, 10.4); the test record (10.6) |
| **Drift** | The world moved while the model stayed the same (data drift, concept drift) | A slow trend across a whole population over months: the input mix shifting, predictions pulling away from outcomes | Data science (monitoring); the business owner, who knows what changed in the market | Monitoring and retraining triggers (11.2) |

A symptom on its own (a jump in declines, a burst of false alerts, more complaints) is common to all five roots and
cannot pick one. The review looks for the evidence that separates them.

**Robustness and accuracy are different questions.** Accuracy is how often the model is right on data like its tests.
Robustness is whether it stays right when the inputs change. The NIST framework notes that the two can be in tension:
a model can score well on its test set and still be fragile outside it.

## At Larkfield Financial (fictional): INC-003, Month 9

**What happened.** The open-banking aggregator changed its transaction categories. For 11 days, the salaries of German
applicants were counted as irregular income, and about 410 applicants were wrongly declined. A jump of six points in
the German decline rate and a rise in complaints gave it away. (How Larkfield detected, contained, recorded and
reported it is lesson 11.4.)

**Each root tested.**

| Root | Finding | Verdict |
|---|---|---|
| Brittleness | Every category the model received was one it knew: nothing sat outside its training | Ruled out |
| Weak robustness | A salary turned into irregular income is a big change, and the model reacted as it was built to | Ruled out |
| Poor data | Scored again with salaries labeled as salaries, the same applications are approved; the error came upstream, from the aggregator's change | **Root** |
| Thin testing | No test ever changed the aggregator's categories, and the risk register's entry for an upstream data change named no control | **Root** |
| Drift | The jump came on one day, in one market, from one source; drift builds slowly across a population | Ruled out for this incident; the next monthly check did find drift among self-employed applicants, logged as a separate issue (lesson 11.2) |

The model held up; the system around it had no guard against a bad feed. The 410 applications were decided again.

**Decision (a recommendation):** test every category change the aggregator makes before it reaches the model, because
the aggregator will change its categories again.

## Who must be in the room

| Team | What it brings to the review |
|---|---|
| **Data science** | Reruns the model: checks brittleness, robustness and drift |
| **Data engineering** | Traces the feed to what changed upstream, and when |
| **Risk** (model validation, the second line) | Challenges the findings independently; asks which test was missing |
| **Security** | Rules out tampering or an attack |
| **Customer operations** | Hears the complaints; looks after the people affected |
| **Compliance and legal** | Decide what must be reported, to whom, and what affected people are owed |
| **Business owner** | Owns the fix and the remediation; knows what changed in the market |

**Why one team misses roots.** Data science reviewing alone reruns the model, finds it clean and files the incident,
which is exactly what poor data looks like from inside the model. Data engineering alone knows the feed changed but not
what it did to decisions. The NIST framework asks for internal experts who did not build the system, or independent
assessors, in its assessments, and for decisions on AI risk to be informed by a team diverse in disciplines and
expertise; it also asks that incidents and errors be communicated to the relevant actors, affected communities
included, and that tracking, response and recovery be followed and documented.

## The exam angle: four traps

1. **Blaming the algorithm** when the root is the data or the process around the model.
2. **Filing a failure as a one-off** without a look at drift (ruling drift out takes a look at the trend).
3. **Confusing robustness with accuracy** (right on data like the tests is not the same as right when inputs change).
4. **A root-cause review run only by the team that built the model.**

Questions on this point usually describe a failure and ask what to do next or which finding points where. Look for the
step that finds the root with the right people before any fix, and for the evidence that separates one root from the
others. When harm is still happening, containing it comes first; the review follows.

## What the law and the frameworks say

- **EU AI Act** (as of November 2026; consolidated text of 27 July 2026): high-risk systems must reach an appropriate
  level of accuracy, robustness and cybersecurity and perform consistently in those respects throughout their life
  cycle (Art. 15(1)); they must be as resilient as possible to errors, faults or inconsistencies within the system or
  its environment, in particular from interaction with people or **other systems**, with technical and organizational
  measures (Art. 15(4)). For systems listed in Annex III, credit scoring among them (Annex III point 5(b)), these rules
  apply from **2 December 2027** (Art. 113(c)(i)); Larkfield's story is set after that date. An error arriving from
  another system, as in INC-003, is exactly what Art. 15(4) asks the system to withstand.
- **NIST AI Risk Management Framework** (AI 100-1, checked November 2026): robustness or generalizability is a
  system's ability to keep its level of performance under a variety of circumstances, and accuracy and robustness can
  be in tension (section 3.1); MEASURE 2.5 asks that a system be shown valid and reliable and the limits of its
  generalization documented; MEASURE 2.6 that it can fail safely, particularly when made to operate beyond its
  knowledge limits; MEASURE 1.3 that internal experts who were not its front-line developers, or independent
  assessors, take part in assessments; GOVERN 3.1 that decisions on AI risk are informed by a diverse team; MANAGE 4.3
  that incidents and errors are communicated and that tracking, response and recovery are followed and documented.
  Appendix B lists drift among the reasons AI systems need more frequent maintenance.

## Questions

**Question 1 (a case to start).** A water utility in Portugal uses a model to flag possible meter tampering for
inspection. One week, flags in one district triple, and inspectors find most of them false; that district's flags now
go to a person before any visit. The data science team that built the model reruns its test suite, finds accuracy
unchanged, and proposes filing the event as a one-off. What should the AI governance team do NEXT?

- A. File it as a one-off, since the model passed the same tests it passed at release
- B. Reopen it with data, field and risk staff to check inputs, test coverage and drift
- C. Retrain the model on the latest month so it learns the district's new pattern
- D. Replace the model with simple rules that the inspectors can check by hand

**Answer: B.**
- A: This is the tempting option and a classic trap: a failure filed as a one-off without anyone checking for drift or
  bad inputs. Passing the release tests shows the model still does what it did then; it says nothing about wrong
  inputs, a situation the tests never covered, or a world that has moved.
- B: Correct. The harm is contained, because a person now checks the district's flags first, so the next step is to
  find the root. Each possible root leaves its evidence with a different team: the inputs with data engineering, the
  situation on the ground with field staff, test coverage and independent challenge with risk. The builders alone can
  see only their model.
- C: Retraining acts before anyone knows the cause. If the district's inputs are wrong, the model would learn the
  error; if nothing in the world changed, retraining fixes nothing. It may become the response once a review finds
  drift, and the retrained model would still need testing before use.
- D: An extreme response. Nothing yet shows the model is at fault, and simple rules can fail on the same bad inputs.
  Replacing a system is a decision for after the root is known, taken by its business owner with the evidence in hand.

*Pattern:* passing tests do not end an inquiry; with harm contained, find the root with the teams that hold its
evidence before any fix.

**Question 2 (pause and answer).** In Month 9, Larkfield's credit model wrongly declines about 410 German applicants
over 11 days. In the root-cause review that follows, four teams each bring one finding to the table. Which finding
points MOST clearly to poor data as a root?

- A. Scored again with salaries labeled correctly, the same applications are approved
- B. The decline rate for German applicants jumped by six points within a few days
- C. Every test in the model's test plan passed before its release in Month 7
- D. Self-employed applicants make up a growing share of applications each month

**Answer: A.**
- A: Correct. This is the test that separates poor data from a fault in the model: correct the input and score again.
  If the same applications are approved once salaries are labeled as salaries, the model scores right whenever its
  inputs are right, so the inputs were wrong. At Larkfield the error came from an upstream change in the aggregator's
  categories.
- B: This is the tempting option. The jump in the decline rate is the symptom that raised the alarm, and it is real
  evidence that something failed. Brittleness, weak robustness, poor data, thin testing and drift could each produce
  such a jump, so it cannot tell the roots apart.
- C: Passing release tests shows only what the tests covered. If no test ever changed the aggregator's categories, the
  clean results say nothing about this failure; they point toward thin testing as a second root and do not show that
  the inputs were wrong.
- D: A growing share of one group is a shift in the population over time, the evidence of data drift. Drift builds
  slowly across months, while this failure began on one day in one market, so the finding belongs to a separate
  monitoring question.

*Pattern:* a symptom is shared by every root; the evidence that picks one is the finding only that root would leave.

## Key terms

| Term | Meaning |
|---|---|
| **Root-cause analysis** | Working back from a failure, incident or error to the underlying reason it happened, so that the response fixes the cause and not only the symptom |
| **Brittleness** | A model's tendency to perform well on inputs like its training data and to fail sharply on inputs just outside them |
| **Robustness** | A system's ability to keep performing acceptably when inputs or conditions differ from those it was trained on, including deliberate attempts to make it fail |
| **Data drift** | A change in the distribution of the input data a system receives compared with the data it was trained on |

## Sources (read the originals; nothing here is copied from them)

- Regulation (EU) 2024/1689 (EU AI Act), consolidated version including Regulation (EU) 2026/1744: Art. 15(1) and
  (4), Art. 113(c)(i), Annex III point 5(b):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- NIST AI 100-1, AI Risk Management Framework 1.0: section 3.1 (pp. 13–14); Table 1, GOVERN 3.1 (p. 23); Table 3,
  MEASURE 1.3, 2.5 (p. 29), 2.6 (p. 30); Table 4, MANAGE 4.3 (p. 33); Appendix B (pp. 38–39):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's. This
lesson covers performance indicator III.C.5.*
