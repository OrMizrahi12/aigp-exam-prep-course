# Lesson 9.4 · Governing design and build, part 1: purpose, requirements, architecture, data analysis

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Design stage, in the developer's seat: the team that will build the system is deciding how it
will work, and nothing is trained yet.

**The idea.** Design is a chain of decisions, and each link inherits the one before. Governance checks every link,
in order, with the same three questions: what is decided, who answers, and what is recorded. The order matters as
much as the answers: requirements come before the model, and explainability is settled when the model is chosen,
before training.

## The design chain

| Link | The governance question | Who answers | What is recorded |
|---|---|---|---|
| **1 Purpose** | Is it still the approved job, for the same people, as on the use-case sheet (Lesson 9.2)? | The business owner | The intended purpose, word for word: every later link is measured against it |
| **2 Requirements** | What must the system do, and never do? Have they come from everyone with a stake? | Everyone with a stake: legal, privacy, risk, security, the staff who will use it, the people it affects (their views, or their representatives') | Every requirement with a measure (so it can be tested) and an owner |
| **3 Architecture** | How do the parts fit (model, data feeds, decision rules, logs)? Which to build, which to buy? | The builders, with procurement and legal when a part comes from outside | The architecture, with every outside component named: a bought part brings its supplier's choices inside |
| **4 Model** | Which kind of model? Can it give the reasons the requirements demand? | Data science proposes, validators challenge, legal confirms the reasons meet the law | The choice, the alternatives considered and the trade-off |
| **5 Data analysis** | Can the data support this purpose at all? Does it exist for the people the system will score, which groups are thin, and what is each field assumed to measure? | Data science, with the data's owners | The gaps and assumptions, each with a plan; the rights to use each source and its quality are judged in depth at the Data stage (Lesson 10.1) |

**The model link in two words.** A model is **interpretable** when a person can follow how its inputs become an
output (a points scorecard). A complex model may rank risk better; then each decision's reasons must come from an
**explanation** method such as feature attribution. Because the model you pick sets which explanations are possible,
explainability is a design decision.

**What the frameworks and laws say.**
- NIST's AI Risk Management Framework asks that system requirements be elicited from and understood by the relevant
  people, with design decisions weighing their effects on people (MAP 1.6); that the tasks and methods the system will
  use be defined (MAP 2.1); and that data availability, representativeness and suitability be identified and
  documented (MAP 2.3).
- For a high-risk system, the EU AI Act asks the provider's technical documentation to describe the key design
  choices with their rationale and assumptions, what the system is designed to optimize for, and the trade-offs made
  (Annex IV point 2(b)), and how any pre-trained systems or tools from third parties were used (point 2(a)). Its data
  governance rules cover design choices, the assumptions about what the data measure and represent, the availability,
  quantity and suitability of the data, and the gaps and how they are addressed (Art. 10(2)). Lessons 6.6 and 6.7
  teach these requirements.
- As of November 2026, the EU AI Act's high-risk rules for credit scoring (Annex III point 5(b)) apply from
  2 December 2027 (Art. 113(c), as amended by Regulation (EU) 2026/1744; the older date of 2 August 2026 is
  superseded). Larkfield's story is set after that date.

## Larkfield Financial (fictional): credit model version 4, Month 4

| Link | What Larkfield decided |
|---|---|
| Purpose | Each applicant's chance of default within 12 months, to decide whether to lend and on what terms; owner Luca Benedetti, lending |
| Requirements | A specific reason behind every automatic decline (US adverse-action rules reject vague reasons; EU applicants can ask how an automated result was reached); the fairness trigger (an approval-rate ratio under 0.80 starts an investigation); inputs kept to what the purpose needs |
| Architecture | Buy a vendor's ready-made credit score, or build? The vendor's score gave no reasons and could not be tested on Larkfield's own markets, and the technology chief's rule is "buy the commodity, build the edge": credit risk is Larkfield's edge. Larkfield built |
| Model | Hundreds of small decision trees (a gradient-boosted model) against a points scorecard. The scorecard is interpretable; the trees were expected to rank risk better, with feature attribution giving each score its top reasons |
| Data analysis | Repayment outcomes exist only for approved applicants, so past decisions shape what the model can learn; bank data arrives only when an applicant chooses to connect an account, so the model must score everyone without it; older and self-employed applicants are small groups the fairness test must still measure |

**The decision.** Let the trees in on one condition: specific reasons are a pass mark for the model choice, tested by
the validation team before release. A model that cannot give a specific reason cannot decline anyone the way the law
requires, however well it ranks.

**Where this lesson stops.** Every finding goes into the design record with its plan. Lesson 9.5 designs the people
around the model (human oversight), its metrics and thresholds, stakeholder feedback and the operational controls.

## The exam angle: two traps

A stem usually describes a design already under way and offers four sensible steps from different links.

1. **A model chosen before the requirements.** "The team has already chosen…" while nobody has written down what the
   system must do: the chain is running backwards, and the requirements end up fitted to the model. The first step
   is to gather the requirements.
2. **Explainability left until after the build.** "We'll pick an explanation method once we see which model wins":
   by then the trained model has fixed which explanations are possible. Explainability is a requirement applied when
   the model is chosen.

Also watch for data checks done for a model picked in advance (data is judged against a purpose and its
requirements), and for a notice that AI is used offered as an explanation (that is transparency; it gives no one the
reasons for their own decision).

## The three questions

### Question 1 (the case at the start)

A car insurer in Spain wants an AI model that sets each customer's premium. Its data scientists have already chosen
a deep neural network, because it scored best in a pilot on last year's claims, and they want to start training next
week. Nobody has yet written down what the pricing system must do for customers, for regulators or for the claims
staff who will use it. What should the governance officer do FIRST?

- A. Let training start, and test the network's explanations before it is released
- B. Get requirements from the business, legal and users, then judge the network on them
- C. Check that last year's claims data is large and clean enough to train the network
- D. Swap the network for a simpler model, since a simple model is easier to explain

**Answer: B.**
- A: Testing explanations before release is a real step, but here it is the trap of settling explainability after
  the build. The model choice fixes which explanations are possible, so whether each premium must be explainable, and
  to whom, is a requirement decided before training. FIRST rules out a check that can only follow the build.
- B (correct): Design starts from requirements gathered from the people with a stake: the business owner, legal and
  the claims staff who will use the system, with customers' interests represented. Each requirement gets a test, and
  only then can the chosen network be accepted or replaced. Every other option depends on those requirements
  existing.
- C: Data analysis is a real design link, and it tempts because the data is at hand. But whether data can support a
  system is judged against its purpose and requirements, which nobody has written; checking volume for a model picked
  in advance repeats the first trap in another form.
- D: Swapping in a simpler model is still a model choice made before any requirement exists, the same mistake in
  reverse. A simpler model may turn out right, and complex models can also be explained with explanation methods;
  which one is acceptable depends on the requirements, so this acts before assessing.

*The pattern:* the cue is a model "already chosen" while nobody has written what the system must do. FIRST points to
the step every other option depends on. The key does not rest on the EU AI Act: car insurance pricing is not a listed
high-risk use (the Act's insurance entry covers life and health insurance only).

### Question 2 (pause and answer)

In Month 4, Larkfield Financial's data science team is designing version 4 of its credit model. Legal has already
required that every automatic decline carry specific reasons. The team proposes to train both a gradient-boosted
model and a points scorecard first, and to choose an explanation method afterwards, once it is clear which model ranks
risk better. What is the BEST response?

- A. Agree, since validation will test whichever method is chosen before the release
- B. Agree, and cover the explanations in the applicant notice that says AI is used
- C. Choose the scorecard now, because only an interpretable model gives lawful reasons
- D. Make specific reasons a pass mark now, so only qualifying models are trained

**Answer: D.**
- A: Validation does test the explanation method, which is why agreeing tempts. But this is the trap of deciding
  explainability after the build: once a model is trained and chosen, it has fixed which explanations are possible,
  and a model that cannot give specific reasons fails a requirement that already exists.
- B: A notice that AI is used is transparency. It tells applicants that a system is involved; it gives nobody the
  specific reasons behind their own decline, which is what legal required and what explainability supplies. The
  proposal stays unanswered.
- C: An interpretable scorecard is one way to meet the requirement, but a feature-attribution method can give a
  complex model's top reasons for each score, so ruling the trees out before any assessment is an extreme. The
  requirement decides which models qualify; it does not name one in advance.
- D (correct): The reasons requirement is written before training, so it becomes a criterion for the model choice
  itself: only candidates that can produce specific reasons are trained and compared, and the explanation method is
  chosen with the model and tested by validation before release. The choice and its trade-off go on the design
  record.

*The pattern:* in the US, Regulation B requires specific principal reasons for adverse action and treats "failed to
achieve a qualifying score" as insufficient; in the EU, the GDPR gives people meaningful information about the logic
of automated decisions, and the Consumer Credit Directive, which applies from 20 November 2026, a clear explanation of
an automated creditworthiness assessment (as of November 2026). This question is a teaching hypothetical, not an
event in Larkfield's story.

### Question 3 (pause and answer)

A hospital network in the Netherlands is designing a model that predicts which patients will miss their
appointments, so that clinics can send reminders. Its appointment history covers only patients who booked online, yet
the model is meant to score every patient, including those who book by phone. Training has not started. What should
the design review MAINLY do with this finding?

- A. Proceed, since more online records will make the model accurate for every patient
- B. Leave it to testing, where accuracy for phone bookers can be measured later
- C. Record the gap with a plan to collect more, reweight or narrow the purpose
- D. Ask the booking system's vendor to confirm that online and phone patients are alike

**Answer: C.**
- A: More data feels like the cure, but more of the same online records cannot describe patients they never include.
  Volume does not fix a gap in who the data covers, so the model would still score phone bookers on patterns learned
  from other people.
- B: Testing is a later stage, and with no phone-booking history there is little to test the model against. Leaving
  the gap until then means the design is already built on data that cannot support part of its purpose.
- C (correct): Whether the data can support the purpose for the people the system will score is the design-time data
  analysis. A coverage gap is a design finding: it is recorded as an assumption with a plan (collect phone-booking
  history, reweight, or narrow the intended purpose) before anyone trains.
- D: This is blind reliance. The vendor's view cannot replace an analysis of the hospital's own data, and nobody can
  vouch for how patients behave when the data never saw them; the gap still has to be recorded and addressed in the
  design.

*The pattern:* look for who is missing from the data, which groups are thin, and what each field is assumed to
measure. MAINLY asks for the central response: record it, with a plan, before training.

## Key terms

| Term | Meaning |
|---|---|
| **Intended purpose** | The use for which the provider designs an AI system, including its context and conditions, as stated in its instructions, documentation and promotional material |
| **System requirements** | What an AI system must do and must not do, gathered at the Design stage from the people with a stake in it, each with a measure so it can be tested and an owner |
| **Build-or-buy decision** | The design choice between developing a component in house and acquiring it from a third party, weighed on what each option lets the organization test, explain and control |
| **Interpretability** | The degree to which a person can understand how a model works internally, that is, how its inputs relate to its outputs |
| **Explainability** | The ability to give a person an understandable reason for a specific output or decision of a system |
| **Feature attribution** | An explanation method that estimates how much each input contributed to one output, so a specific decision can be given its main reasons |

*NIST's framework uses the words "explainability" and "interpretability" the other way round (Lesson 2.11); this
course keeps the definitions above.*

## Sources (read the originals; nothing here is copied from them)

- NIST AI 100-1, AI Risk Management Framework 1.0, Table 2 (MAP 1.6, 2.1, 2.3), pp. 26–27:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Regulation (EU) 2024/1689 (EU AI Act), consolidated version including Regulation (EU) 2026/1744: Art. 10(2)–(3),
  Art. 13(1) and 13(3)(b)(iv), Art. 113(c), Annex III point 5, Annex IV points 2(a)–(b):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Regulation (EU) 2016/679 (GDPR), Arts. 15(1)(h), 22, 25: http://data.europa.eu/eli/reg/2016/679/oj
- Directive (EU) 2023/2225 (Consumer Credit Directive), Art. 18(8): http://data.europa.eu/eli/dir/2023/2225/oj
- 12 CFR 1002.9 (Regulation B, notifications and statement of specific reasons):
  https://www.ecfr.gov/current/title-12/chapter-X/part-1002/section-1002.9

*Indicator numbers are this course's. This lesson covers performance indicator III.A.3 (part 1 of 2).*
