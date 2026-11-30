# Lesson 9.5 · Governing design and build, part 2: human oversight, metrics, feedback, controls

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** Still the Design stage, in the developer's seat: the team that will build the system is deciding how
it will be checked, measured, corrected and stopped once it is in use, and nothing is trained yet.

**The idea.** Lesson 9.4 walked five design links, from the purpose to the data analysis. Four more finish the chain,
and they are about the model in use. They are still decided before training, because the model has to be built to
allow them: to show its reasons, log its scores and be stopped.

## Four more links

| Link | The governance question | What a good design has | The trap |
|---|---|---|---|
| **6 Oversight** | Who checks the output, and with what power? | The form of oversight matched to impact and volume (below); reviewers with the authority to override, the competence to judge, time for each case and the model's reasons on screen | A person in the loop who only rubber-stamps |
| **7 Metrics** | Which numbers, and what limits? | Every metric with a **threshold**, an **owner** and the **action** that crossing it starts, all set before training and not moved to fit the results | A metric with no threshold, or a threshold with no owner |
| **8 Feedback** | Who reports back, and how does it return? | Users report through their overrides and notes; affected people through complaints and appeals; both routes reach the builders and feed the metrics | Feedback that stops at the complaints desk and never reaches the builders |
| **9 Controls** | What keeps the system running as designed? | A log of every decision, change control on every version, limits on who can alter the system, and named people who can stop it and switch to a fallback | Controls that exist on paper with nobody named to use them |

## Three places for a person: one decision

| Form | What the person does | When it fits |
|---|---|---|
| **Human in the loop** | Reviews or approves each output before it takes effect | Few or uncertain cases where one wrong output can do serious harm |
| **Human on the loop** | Lets the system act on its own, monitors it, and can intervene or stop it | Many decisions that can be reversed, with a human review on request |
| **Human over the loop** | Supervises the overall operation and decides when and how the system is used, without reviewing single outputs | Always: someone owns the whole system |

**When does a person in the loop count?** Only when they can really say no: authority to override, competence, time
per case and the information to judge with, such as the model's reasons. Without these, **automation bias** (the pull
to accept the output without enough scrutiny) turns the review into a rubber stamp. As of November 2026, the EU's
privacy guidance on automated decisions (the Article 29 Working Party's guidelines WP251rev.01, endorsed by the EDPB)
says a controller cannot avoid the GDPR's rule on solely automated decisions by fabricating human involvement: the
oversight must be meaningful rather than a token gesture, carried out by someone with the authority and competence to
change the decision. Lesson 6.7 showed the EU AI Act's version for high-risk systems (Art. 14): the provider designs
the system so overseers can understand its limits, stay aware of automation bias, interpret the output, override it
and stop it; the deployer assigns oversight to people with the competence, training, authority and support to do it
(Art. 26(2)). As of November 2026, these high-risk rules apply to listed uses such as credit scoring from
2 December 2027 (Art. 113(c) as amended by Regulation (EU) 2026/1744); Larkfield's story is set after that date.

**What the frameworks say.** NIST's AI Risk Management Framework asks that roles for human-AI configurations and
oversight be defined (GOVERN 3.2) and that oversight processes be defined, assessed and documented (MAP 3.5); that
metrics be selected starting with the most significant risks (MEASURE 1.1); that feedback processes let end users and
affected communities report problems and appeal outcomes, built into the evaluation metrics (MEASURE 3.3); that
mechanisms and assigned responsibilities exist to supersede, disengage or deactivate a system whose outcomes are
inconsistent with its intended use (MANAGE 2.4); and that monitoring plans capture input from users, appeal and
override (MANAGE 4.1). For high-risk systems, the EU AI Act also lets robustness rest on backup or fail-safe plans
(Art. 15(4)).

## Larkfield Financial (fictional): credit model version 4, Month 4

| Link | What Larkfield's design has |
|---|---|
| **Oversight** | About 620,000 applications a year in the EU (the shares below are the EU decision policy). In the loop: applications with a probability of default above 3.5% and up to 8% (about 1 in 7, 14%) go to one of 85 underwriters, who can overrule the model. On the loop: automatic approvals (52%) and declines (34%), watched by monitoring, with a human review for any declined applicant who asks. Over the loop: the AI Governance Committee and the Executive Risk Committee approve each release and can switch the model off |
| **Against automation bias** | Underwriters see each score's top reasons; a Month 2 course taught them what the score cannot see and when to overrule it |
| **Metrics** | Approval-rate ratio between groups under 0.80: investigate (target 0.90). Drift: stability index, watch at 0.10, act at 0.25. Every alarm has a named owner and a next step: roll back, retrain or retire |
| **Feedback** | Underwriters' overrides go back to data science with the underwriter's reason; complaints and appeals handled by customer operations reach data science and the AI Governance Committee every month |
| **Controls** | The decision engine logs every score with its model version, inputs and reasons; every model version is logged so it can be rebuilt; named people can switch at once to a fallback points scorecard, which data science keeps ready under the same Tier 1 controls |

**The decision in the lesson.** Should every automatic decline get a person in the loop too? No: 34% of the EU's 620,000 is
over 200,000 declines a year, and forced reviews at that volume would become the rubber stamp the design is trying to
avoid. People are kept where their judgment changes outcomes: the refer band and every decline an applicant contests.
And one metric is added for oversight itself, the override rate, because an audit later found underwriters overruling
the model in only about two cases in a hundred.

## The exam angle: three traps

The stem describes a design that looks complete; check it for:
1. **A rubber stamp.** A person in the loop who cannot really say no (too many cases, no reasons, no time, a speed
   target, no authority).
2. **A metric nobody owns.** A number with no threshold, or a threshold with no owner and no action.
3. **Feedback that stops short.** Complaints, appeals or overrides that never reach the builders or the metrics.

## The three questions

### Question 1 (the case at the start)

An insurer in Belgium is designing a model that recommends whether to pay or reject each health claim. In the design,
a claims handler must approve every rejection before it is sent. About 2,000 rejections a day are expected for eight
handlers. Their screen will show only the model's recommendation, and their target is the number of claims closed
per hour. What is the BEST advice on this oversight design?

- A. Approve the design, since a person signs off every rejection before it is sent
- B. Send handlers fewer, harder cases, with the reasons, time and power to overrule
- C. Keep the design, and train the handlers on automation bias before go-live
- D. Let rejections go out automatically, since eight handlers add no real check

**Answer: B.**
- A: A person signing every rejection looks like a human in the loop, which is why it tempts. With about 250
  rejections a day each, only the recommendation on screen and a speed target, the review cannot change outcomes: a
  token review, which EU privacy guidance treats as no real human involvement.
- B (correct): Oversight is matched to impact and volume: each handler gets fewer cases than today, with the model's
  reasons, enough time and the power to overrule, so each review can change the outcome. Rejections still need that
  review: a decision based on health data may be left to the model alone only with explicit consent or a substantial
  public interest under law (GDPR Art. 22(4)).
- C: Training on automation bias is a real countermeasure, and it tempts because the risk is real. But a course
  cannot fix the design that creates the bias: the volume per handler, the bare recommendation and a target that
  rewards speed. The design changes first; training supports it.
- D: Removing the handlers swaps a weak check for none. Rejecting a health claim is a serious, contestable decision,
  so someone must be able to review and reverse it. The answer to a rubber stamp is to make the review real.

*The pattern:* the cue is the arithmetic and the screen: 2,000 rejections for eight people, a recommendation with no
reasons, a speed target. BEST picks the option that fixes the cause inside the design, rather than one that adds a
step around it or removes oversight altogether.

### Question 2 (pause and answer)

Suppose that in Month 4, the first draft of the monitoring plan for version 4 of Larkfield Financial's credit model
compares approval rates between age groups every month. When the ratio between groups falls below the fairness
trigger of 0.80, the plan posts an alert on the monitoring dashboard that the data science and credit teams share.
What is the BEST change to the draft at the design review?

- A. Email each alert to both teams as well, so that every member sees it at once
- B. Raise the trigger to 0.90, so that the alert fires earlier and gives more warning
- C. Swap the age ratio for overall accuracy, which is simpler to track each month
- D. Give each alert a named owner and the investigation that the owner must open

**Answer: D.**
- A: Emailing both teams tempts, because an alert on a dashboard can be missed. But more readers is not an owner: an
  alert sent to two whole teams is one that each person can expect someone else to answer. Seeing an alert is
  different from being named to act on it.
- B: Raising the trigger to 0.90 tempts because an earlier alert sounds safer. It changes the number and
  leaves the gap: an earlier alert that no one is named to answer still goes unanswered. Thresholds are also set
  before training and kept, so the fix is an owner and an action.
- C: Overall accuracy is a real metric, but it can look good while one age group is approved far less often, so
  swapping it in would hide the very risk the fairness trigger was set to catch. It also leaves the draft's real gap:
  no one is named to answer the alert.
- D (correct): A metric works only with three parts: a threshold, an owner and the action that crossing it starts.
  The draft has the threshold and an alert, but no one who must answer it and nothing the alert sets off. A named
  owner who must open an investigation, which can hold a release or send the model back, turns the number into a
  control.

*The pattern:* look for what the draft leaves out. It says what is measured, how often, the trigger and where the
alert appears, but not who must answer it or what follows: an alert shared with two teams is seen by many and owned
by none. This draft is a hypothetical: Larkfield's own policy already requires a named owner for every monitoring
threshold.

### Question 3 (pause and answer)

An online marketplace in South Korea is designing a model that suspends seller accounts it suspects of fraud. A
suspended seller can appeal to the support team, which can reinstate the account. The design says nothing more about
appeals. What is the MAIN gap in this design?

- A. Appeal outcomes have no route back to the builders or the model's metrics
- B. Appeals are decided by the support team rather than by an independent reviewer
- C. The design sets no deadline for how quickly the support team answers appeals
- D. Sellers can get the model's suspensions reversed, so its decisions are never final

**Answer: A.**
- A (correct): The appeal lets a seller reverse a wrong suspension, but nothing carries the outcomes back to the
  builders or into the model's metrics, so a pattern of wrong suspensions is fixed one seller at a time and never in
  the model. Feedback from affected people belongs in the evaluation metrics.
- B: An independent reviewer can strengthen appeals, which is why it tempts. But the support team can already
  reinstate accounts, so a person able to say no is in place; what is missing is the route by which appeal outcomes
  reach the people who can fix the model.
- C: A response deadline is good service and helps sellers who were wrongly suspended. It does not fix the model's
  errors: appeals answered quickly but never fed back still leave the same wrong suspensions repeating.
- D: Being able to reverse a wrong automated suspension is the purpose of an appeal and a safeguard in itself. Treating
  reversals as a weakness confuses the model's authority with its accuracy.

*The pattern:* a channel that ends at the support desk. MAIN asks for the gap that defines the problem, the missing
loop back, rather than improvements to the appeal itself. The answer rests on governance practice, not on Korean law.

## Key terms

| Term | Meaning |
|---|---|
| **Human in the loop** | An oversight design in which a person must review or approve each output before it takes effect |
| **Human on the loop** | An oversight design in which the system acts on its own while a person monitors it and can intervene or stop it |
| **Human over the loop** | An oversight design in which a person supervises the system's overall operation and decides when and how it is used, without reviewing individual outputs |
| **Automation bias** | The tendency of people to over-rely on a system's output and to accept it without enough scrutiny |
| **Threshold** | The value of a chosen performance or fairness measure that a system must reach, or must not cross, for it to be released or to keep running |
| **Operational controls** | The standing measures that keep a system working as designed in use: decision logs, change control, limits on who can alter it, monitoring against thresholds with named owners, and the means to stop it |
| **Fallback system** | A simpler, governed alternative kept ready to take over when an AI system has to be stopped, so the service continues in a safe state |

## Sources (read the originals; nothing here is copied from them)

- NIST AI 100-1, AI Risk Management Framework 1.0, GOVERN 3.2 (p. 23), MAP 3.5 (p. 27), MEASURE 1.1 (p. 29),
  MEASURE 3.3 (p. 31), MANAGE 2.4 (p. 32), MANAGE 4.1 (p. 33): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Article 29 Working Party, Guidelines on Automated individual decision-making and Profiling for the purposes of
  Regulation 2016/679, WP251rev.01 (endorsed by the EDPB), p. 21:
  https://ec.europa.eu/newsroom/article29/redirection/document/49826
- Regulation (EU) 2016/679 (GDPR), Art. 22, including Art. 22(4) (decisions based on special categories of data),
  and Art. 9(2)(a), (g): http://data.europa.eu/eli/reg/2016/679/oj
- Regulation (EU) 2024/1689 (EU AI Act), consolidated version including Regulation (EU) 2026/1744: Art. 14(4),
  Art. 15(4), Art. 26(2), Art. 113(c): https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727

*Indicator numbers are this course's. This lesson covers performance indicator III.A.3 (part 2 of 2).*
