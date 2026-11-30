# Lesson 11.2 · Continuous monitoring, maintenance, updates and retraining

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Monitor stage, in the developer's seat, from Month 8 of Larkfield's story, with credit model
version 4 in use. A developer's work does not stop at Release: the provider monitors its system wherever it is used
(under the EU AI Act, post-market monitoring), while each deployer monitors its own use. Lesson 11.1 released
version 4; lesson 11.3 covers audits and red teaming, lesson 11.4 incidents and the risk register, and lesson 11.6
the post-market monitoring plan as a document that leaves the building.

**The idea.** A model stays the same while the world around it moves, so its predictions bend away from what really
happens. Monitoring has to catch the bend early, from signals that arrive before the slow outcome confirms it, and
retraining has to be governed like a release: a retrained model is a new model.

## What to monitor (version 4's dashboard, Larkfield fictional)

Built in the order trouble reaches it:

| Part | What it watches | Larkfield v4 | Signal |
|---|---|---|---|
| Inputs | Whether this month's applicants still match the training data (a stability index per input) | Watch at 0.10, act at 0.25 | Early |
| Outputs | Approval and decline rates, by market | Compared month on month | Early |
| Fairness | Approval-rate ratios by group | Trigger at 0.80 | Early |
| Overrides | How often underwriters overrule the model, and why | Read with credit operations | Early |
| Complaints | Complaints and appeals from applicants | Read with credit operations | Early |
| Performance | Predicted against actual defaults, in every segment | Observed within 20% of predicted | Late: a 12-month default takes a year to happen |

NIST's AI Risk Management Framework asks for production monitoring (MEASURE 2.4), for tracking risks against actual
performance in deployed contexts (MEASURE 3.1) and for post-deployment monitoring plans that include ways to capture
input from users, appeal and override, decommissioning, incident response, recovery and change management (MANAGE
4.1).

## Why models drift, and where each kind shows first

| Kind | What changes | Typical cause in credit | Shows first in |
|---|---|---|---|
| **Data drift** | The mix of inputs | A marketing push or a new market brings applicants unlike the training data | The input stability index, at once |
| **Concept drift** | The link between inputs and outcome | An interest-rate shock: applicants look the same, yet the same income now carries more risk | Early outcome signals: early missed payments, more overrides (the inputs stay quiet) |
| **Model drift** | Performance itself | Usually one of the two above; a changed product (say, longer loan terms) can cause both | Predicted against actual defaults, months later |

**Quick check.** Which drift can the inputs alone catch? Data drift, because it is the only one that changes them.

## Month 10 (Larkfield, fictional)

- **Inputs:** the stability index for income type reaches 0.27, past the 0.25 action level, as self-employed
  applicants grow.
- **Performance:** for self-employed applicants, observed 12-month defaults run at 6.2% against 3.9% predicted, far
  outside the 20% tolerance.
- **Reading:** the inputs moved first, toward self-employed income, a limit the model card already named, and the
  errors followed in that group: data drift turning into model drift.
- **What Larkfield does:** logs it as an issue (not an incident); the crossed action level is a written retraining
  trigger, so the model goes back to the Data stage.
- **A reasoned choice.** Add early missed payments for each month's new loans to the dashboard: they arrive long
  before a 12-month default, so concept drift would show in time to act.

## Schedule and trigger

- **Schedule:** the regular check (for Larkfield, monthly), run even when all is quiet, because slow drift can hide
  under every alarm.
- **Triggers:** conditions written in advance that force action between dates: a drift level crossed, a new product,
  a change in law, a change in an upstream data source. Each has an owner and names the next step (roll back, retrain
  or retire). NIST notes that AI systems may need more frequent maintenance, and triggers for corrective maintenance,
  because of data, model or concept drift (AI RMF, Appendix B).

## Retraining, governed (version 4.1, Month 16)

| Step | What happens | Larkfield |
|---|---|---|
| Data | Gather the newest data and check it is complete and fit for training | The latest repayment history |
| Build | Retrain or recalibrate | Version 4.1, a recalibration |
| Test | Meet the same thresholds as the release, validated by people who did not build it | Model validation (Ilse Vermeulen's team); builders never validate their own work |
| Release | Update the model card and the technical documentation, record the decision, then put it into use | The card and file now name version 4.1 |
| Legal route | Decide separately whether the change needs a new conformity assessment or a notice | See below |

**The legal route (checked 27 November 2026).**

- **EU AI Act.** As of November 2026, the high-risk rules apply to credit scoring (Annex III point 5(b)) from
  2 December 2027; Larkfield's story is set after that date. A **substantial modification** is a change after release
  that the provider's initial conformity assessment did not foresee or plan and that affects compliance with the
  high-risk requirements or changes the intended purpose (Art. 3(23)). Version 4.1 is a recalibration foreseen in the
  change plan of version 4's technical documentation, so it is not a substantial modification and needs no new
  conformity assessment. For a system that keeps learning after release, changes pre-determined by the provider at
  the initial assessment and documented are not substantial modifications either (Art. 43(4)). An unforeseen change
  that affects compliance or the purpose needs a new conformity assessment.
- **Who monitors under the Act.** The provider runs post-market monitoring based on a plan in its technical
  documentation (Art. 72(1) to (3)); a financial institution subject to EU internal-governance rules may build it
  into its existing systems for credit scoring (Art. 72(4), second subparagraph). The deployer monitors operation on
  the basis of the instructions for use, informs the provider, and suspends use if it has reason to think the system
  presents a risk; for financial institutions the monitoring duty is deemed met by complying with their
  internal-governance rules (Art. 26(5)). A provider that finds its system non-conforming takes corrective action at
  once (Art. 20).
- **Colorado (United States).** From 1 January 2027, Colorado's SB 26-189 counts an update that the developer knows
  or should know is likely to materially affect the outputs or performance for the intended use as a **material
  update**; routine maintenance, cosmetic changes and bug fixes that do neither are excluded, and developers notify
  each deployer of material updates (C.R.S. 6-1-1701(14), 6-1-1702(2)). Larkfield gives Larkfield US such a notice as
  group policy, and Larkfield US updates its internal impact assessment. Older study materials describe annual impact
  assessments by deployers under the 2024 Colorado AI Act: that Act was repealed and replaced by SB 26-189, enacted in
  May 2026 before its duties were due to start, for decisions from 1 January 2027.

**No new assessment never means no new test.** The change plan settles the legal route; it does not replace the
retest and the sign-off.

## The traps

1. **Monitoring only accuracy.** Inputs, fairness, overrides and complaints go unseen.
2. **Waiting for defaults.** A 12-month outcome confirms drift a year late.
3. **Retraining as routine upkeep.** No retest, no sign-off, no updated model card.
4. **Blaming the model.** The population changed; the model did not.

## Key terms

- **Data drift**: a change in the distribution of the input data a system receives compared with the data it was
  trained on.
- **Concept drift**: a change in the relationship between inputs and the correct output, so that patterns the model
  learned no longer hold.
- **Model drift**: a decline in a model's performance over time, usually caused by data drift or concept drift.
- **Retraining trigger**: a condition set in advance, such as a drift level crossed, a new product or a change in law,
  that sends a model back to be retrained and retested between scheduled checks.
- **Stability index**: a measure of how far an input's distribution this month has moved from its distribution in
  the training data; a common early signal of data drift.
- **Post-market monitoring**: the provider's documented, active collection and analysis of how its system performs
  over its lifetime, based on a plan in its technical documentation (EU AI Act, Art. 72).

## Questions

### Question 1 (the opening case)

A payments company in Sweden built its own model to flag card fraud. Its monitoring dashboard shows one number, the
model's accuracy, which has stayed steady for six months. Fraud is confirmed only after a 90-day dispute window, and
since spring the company has added hundreds of online gaming merchants whose transactions the model rarely saw in
training. What is the MAIN weakness of this monitoring?

- A. It watches only a lagging outcome, so a shift in incoming transactions stays hidden
- B. It sets no retraining date, so the model should be retrained every month regardless
- C. Its accuracy alert is too lenient, so the alert should fire at a far smaller drop
- D. It ignores fairness, so a bias test by customer group should replace accuracy

**Key: A.**

- A (right): accuracy can only be computed once fraud is confirmed, 90 days after each transaction, so it lags. The
  new merchants changed the mix of incoming transactions at once (data drift), and a check on the inputs would have
  shown it months before accuracy could move. Monitoring needs early signals beside the slow outcome measure.
- B (wrong): the tempting option, because it sounds proactive. Retraining every month whatever the results is a
  schedule without evidence: it does not show whether or why the model drifted, and it can bake a problem in faster.
  Retraining should follow scheduled checks and written triggers, once the cause is understood.
- C (wrong): tightening the alert on the same number does not remove the lag. Accuracy still waits for fraud to be
  confirmed 90 days later, so a stricter threshold fires no sooner when the inputs shift.
- D (wrong): fairness belongs on a monitoring dashboard, but replacing accuracy with one bias measure still leaves a
  single signal and still says nothing about the shift in incoming transactions.

*The pattern:* a monitoring plan watches several things: the inputs, the outputs, fairness by group, what people do
with the outputs and performance against real outcomes. When a stem names a lag and a change in who or what reaches
the model, the weakness is the missing early signal on the inputs. The qualifier MAIN asks for the central gap.

### Question 2 (pause and answer)

A consumer lender in South Korea built its own credit model and checks it every month. After a sharp rise in
interest rates, the stability index on its inputs stays below the watch level, yet early missed payments climb in
every segment of new loans. Which reading is MOST likely?

- A. Data drift: higher rates have changed which people apply for credit
- B. Concept drift: the same applicant profile now carries more risk than before
- C. A fault in the model: results fell while its inputs stayed the same
- D. No drift: an input index below its watch level shows the model is sound

**Key: B.**

- A (wrong): data drift is a change in the mix of inputs. The input stability index stays below its watch level,
  which is evidence that the applicant mix has not shifted, so the facts do not support this reading.
- B (right): the inputs look the same, yet the same applicant profile now leads to more missed payments after the
  rate rise. That is concept drift: the relationship between inputs and outcome has changed. It cannot show on an
  input index; it shows first in early outcome signals such as early missed payments.
- C (wrong): the tempting option, because performance fell while the inputs held still. But nothing in the model
  changed, and the rise came across every segment right after a market shock. Blaming the model's code mistakes a
  change in the world for a defect in the model.
- D (wrong): a low input index only shows that the inputs still resemble the training data. It cannot see a change in
  how those inputs relate to repayment, which is exactly what the rising missed payments suggest.

*The pattern:* tell the drifts apart by what changes. Stable inputs with worse outcomes in every segment after a
market shock point to concept drift. The qualifier MOST likely asks which reading the facts support best.

### Question 3 (pause and answer)

After the Month 10 drift trigger, Larkfield's data science team recalibrates the credit model. In Month 16, version
4.1, a recalibration that the change plan in version four's technical documentation foresaw, is ready. An engineer
proposes putting it into use the same day, because no new conformity assessment is needed. What is the BEST
response?

- A. Put it into use at once, since a change the plan foresaw needs no further checks
- B. Run a new conformity assessment, as every retraining is a substantial modification
- C. Validate it on the same thresholds, then update its model card and documentation
- D. Put it into use and have the credit teams watch complaints closely for a quarter

**Key: C.**

- A (wrong): the tempting option, because half of it is true: a change the initial conformity assessment foresaw is
  not a substantial modification, so no new conformity assessment is needed (Art. 3(23)). That settles only the legal
  route. A recalibrated model is still a new model and must be validated before anyone relies on it.
- B (wrong): a substantial modification is a change the initial conformity assessment did not foresee or plan that
  affects compliance or changes the intended purpose. A recalibration the change plan foresaw is not one, so treating
  every retraining as one overreaches.
- C (right): the recalibrated model must meet the same release thresholds, validated by people who did not build it,
  and the model card and technical documentation are updated to name the new version before use. The change plan
  removes the need for a new conformity assessment, not the need for a retest and sign-off.
- D (wrong): monitoring after use cannot replace validation before use. Putting an untested version into use and
  waiting for complaints exposes applicants to errors a retest could have caught, and leaves the model card
  describing a model that is no longer the one in use.

*The pattern:* retraining produces a new model, so release governance applies again; separately, settle the legal
route. The trap is reading "no new assessment" as "no new test". The qualifier BEST picks the complete response. (A
hypothetical proposal in Larkfield's story, not an event.)

## Further reading

The international standard for AI management systems, ISO/IEC 42001:2023, places monitoring and measurement under its
clause 9, Performance evaluation, as public descriptions list it. This lesson does not rely on its wording, and no
question here turns on it.

Indicator numbers (III.C.2) are this course's own labels for the Body of Knowledge's performance indicators.

## Primary sources (links, not copies)

- NIST AI Risk Management Framework 1.0 (NIST AI 100-1): MEASURE 2.4 (p. 29), MEASURE 3.1 (p. 30), MANAGE 4.1 and 4.2
  (p. 33), Appendix B (p. 38): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- EU AI Act, Regulation (EU) 2024/1689, Arts. 3(23), 20, 26(5), 43(4), 72 and 113, Annex III, consolidated version of
  27 July 2026: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Colorado SB 26-189 (2026), C.R.S. 6-1-1701(14) and 6-1-1702(2) as reenacted: https://leg.colorado.gov/bills/sb26-189
