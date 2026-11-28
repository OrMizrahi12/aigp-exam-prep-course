# Lesson 2.7 · Why AI needs its own governance

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Legal and framework facts checked 27 November 2026.*

**The idea.** Ordinary software already gets governance: change control, access rights, security reviews. An AI
system needs all of that too, and more, because seven characteristics set it apart. Each one breaks an assumption
that ordinary controls rely on, and each one calls for something governance has to add. The lesson sets Larkfield
Financial's affordability calculator (a fixed formula that people wrote) beside its AI systems, one characteristic at
a time.

## Ordinary software against an AI system

The seven, in the order that each leads to the next. Larkfield Financial is a fictional company.

**Inside the system: how it works**

| Characteristic | Ordinary software (the calculator) | AI system (Larkfield's example) | What governance adds |
|---|---|---|---|
| **Data dependency** | Logic written by people; it changes only when they change it | The credit model learned from years of loan outcomes; it is only as good as that data and can get worse with no code change when new applicants differ from the old ones | Govern the data (quality, fairness, right to use it) and keep watching the data coming in |
| **Probabilistic output** | Deterministic: same input, same answer | The credit model gives a probability of default, so some applicants rated safe will still default; a generative assistant can answer one question two ways | Set an acceptable error rate, test on many cases, give people a way to challenge a result |
| **Complexity** | One formula you can read in one sitting | Hundreds of small decision trees over dozens of features; large models can hold billions of decision points | Review across several disciplines (data science, risk, legal, the business owner) |
| **Opacity** | Any output traces back to the line that produced it | A score's reasons are spread across thousands of learned splits | Explanation methods (Larkfield finds each score's top reasons with a separate method) and logs, so decisions can be rebuilt |

**Out in the world: what it does**

| Characteristic | Ordinary software (the calculator) | AI system (Larkfield's example) | What governance adds |
|---|---|---|---|
| **Autonomy** | It only calculates; people decide what its number means | The credit model approves or declines 86 % of EU applications by itself; the assistant answers customers with nobody reading first | Decide where a person must step in; keep the power to override and to stop |
| **Speed and scale** | Runs at scale too, but its errors are bugs someone can find in the code | One flaw in the model's judgments repeats across about 950,000 applications a year and shows only in the results | Pilot first (Larkfield runs a four-week shadow run before version 4 goes into use), monitor results, be able to pause fast |
| **Potential for harm or misuse** | It can only calculate | In Month 13 a restructuring team uses the hiring screener to rank 120 employees for redeployment, a job it was never tested for | State the intended purpose, assess harm before use, watch how the system is really used |

**Why the laws agree (as of November 2026).** NIST's AI Risk Management Framework makes the same comparison with
traditional software in its Appendix B. The EU AI Act writes the answers into its requirements for high-risk AI
systems: risk management that covers reasonably foreseeable misuse (Art. 9), data governance (Art. 10), logs (Art. 12),
transparency to deployers (Art. 13), human oversight scaled to the risks and the level of autonomy (Art. 14), and
accuracy declared and kept up over the life cycle (Art. 15). These high-risk requirements apply from 2 December 2027 for
the listed uses and from 2 August 2028 for AI in regulated products. South Korea's AI Basic Act, in force since
22 January 2026, requires operators of high-impact AI to take risk management, explanation and human oversight
measures and to keep documents proving them (Art. 34).

## Key terms

- **Data dependency:** the characteristic of an AI system whose behavior is learned from data and keeps depending on
  the data it receives in use, so its quality, fairness and lawfulness follow from that data, and its performance can
  change when the data changes even though nobody changes its code.
- **Probabilistic output:** an output that can vary for the same input, or that comes as a likelihood rather than a
  certainty, because the system works on learned statistical patterns; the opposite of deterministic output.
- **Deterministic output:** output that is always the same for the same input, because the system follows fixed logic
  that people wrote.
- **Opacity:** the difficulty of seeing or explaining how an AI system reaches its outputs; a fully opaque system is
  called a black box.
- **Autonomy:** the degree to which an AI system produces outputs or takes actions without a person's involvement at
  each step. On its own it does not make a system AI (lesson 2.1).

**The trap.** Exam stems describe a symptom and ask which characteristic explains it, or which control answers it.
Wrong options lean on two habits: picking the characteristic that sounds most alarming (autonomy, scale) instead of
the one the facts point to; and treating an AI system like ordinary software (test once against a specification,
review only when the code changes, lock the version and assume the output is fixed).

## The question from the lesson

In Month 2, Larkfield Financial's technology team proposes to manage the credit model under the change process it
uses for the affordability calculator, a fixed spreadsheet formula. Each version is tested against its written
specification before release. After that, the system is reviewed again only when someone changes its code. Which
characteristic of the credit model does that review trigger MOST clearly overlook?

- A. Its speed and scale, since it scores hundreds of thousands of applications a year
- B. Its data dependency, since its behavior shifts as applicants and their data change
- C. Its autonomy, since it approves or declines most applications with nobody involved
- D. Its opacity, since nobody can trace a single score back to a rule a person wrote

**B is correct.** The model's behavior was learned from loan data and depends on the data it meets in use. When
applicants change, its accuracy can drift while its code stays the same, so a review that waits for a code change can
miss a model that has quietly got worse. NIST lists dependence on data and drift-driven maintenance among the risks
that set AI apart from traditional software.
**A:** scale is real here (about 950,000 applications a year), but it is answered by piloting and by monitoring
results; it has nothing to do with what triggers a review.
**C:** the model does decide most applications by itself, but autonomy is answered by deciding where a person steps
in and keeping the power to override and stop; it does not depend on when reviews happen.
**D:** the model is opaque, and opacity is answered by explanation methods and logs; a review schedule neither creates
nor removes that need.

What the lesson recommends: keep the code-change trigger and add a second one on the incoming data, with an action
level for how far it may shift. Larkfield's monitoring does exactly that.

## Pause and answer

A regional water utility is about to launch a vendor's generative AI assistant that answers customers' billing
questions. In acceptance testing, it answered all 50 test questions correctly, each asked once. A tester then asks one
of those questions twice and receives two different answers, one of them wrong. Which step BEST addresses this before
launch?

- A. Run each question many times, measure how often answers go wrong, set an error limit
- B. Ask the vendor to explain the model's inner workings so every answer can be traced
- C. Lock the assistant's software version so its code cannot change before the launch
- D. Retrain the vendor's model on the utility's billing records so it learns the answers

**A is correct.** A generative model's output is probabilistic: the same question can produce different answers. One
pass of 50 questions cannot show how often it goes wrong, so the utility tests each question repeatedly, measures the
error rate and decides what rate it can accept before customers rely on the answers.
**B:** this treats the problem as opacity. Even a full account of the model's inner workings would not stop one
question from producing different answers, and it would not tell the utility how often answers are wrong.
**C:** locking a version is how ordinary, deterministic software stays stable, and it guards against unannounced
updates. But the same version gave two different answers, so a locked version would still vary.
**D:** this treats the problem as data dependency and acts outside the utility's control, since the model belongs to
the vendor. Retraining would not make a generative model's output fixed, and the result would still need repeated
testing.

## Primary sources (read the originals; nothing is copied here)

- NIST AI 100-1, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, January 2023, Part 1 and Appendix B
  "How AI Risks Differ from Traditional Software Risks": https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
  (NIST has announced a revision; as of November 2026 no draft is published, so 1.0 is current.)
- Regulation (EU) 2024/1689 (EU AI Act), Articles 9, 10, 12, 13, 14 and 15: http://data.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2026/1744 (Digital Omnibus on AI), which set the application dates of the high-risk requirements:
  http://data.europa.eu/eli/reg/2026/1744/oj
- South Korea, Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for Trust
  (the AI Basic Act), Article 34, English translation by the Korea Legislation Research Institute:
  https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=73499
- OECD Recommendation on Artificial Intelligence (OECD/LEGAL/0449), Section I (AI systems vary in their levels of
  autonomy): https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449

*Indicator I.A.3 · Indicator numbers are this course's.*
