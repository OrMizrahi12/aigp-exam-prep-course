# Lesson 10.4 · Training and testing, part 2: security, bias, interpretability

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Test stage, in the developer's seat. The model is trained and its performance is measured; three
harder questions remain: can it be attacked, is it fair, and can its reasons be trusted?

## 1. Under attack: five attacks, five tests

NIST's taxonomy of adversarial machine learning (NIST AI 100-2 E2025) sorts attacks by when they strike and what they
are after. Only poisoning strikes before the model is used.

| Attack | What it does | When | What a lender faces | The test |
|---|---|---|---|---|
| **Data poisoning** | Corrupts training data so the trained model behaves as the attacker wants | Training | A tampered data feed; altered repayment labels | Sample training rows against their sources; audit labels (lineage makes this possible) |
| **Evasion** (adversarial examples) | Feeds the model inputs crafted to fool it | In use | Gaming: nudging stated income or debts just enough to cross into approval | Send gamed applications and see which slip through |
| **Model inversion** | Reconstructs sensitive information about the training data from the model's outputs | In use | A typical applicant's financial profile inferred from scores | Attempt a reconstruction from the outputs the service returns |
| **Membership inference** | Determines whether a specific record was in the training data | In use | Learning that a named person borrowed from the lender | Compare the model's behavior on records it trained on with held-out records it never saw |
| **Model extraction** | Rebuilds a working copy of the model from its answers | In use | A rival or fraudster copies the model, then rehearses gaming offline | Send many applications spread across every range the model accepts, fit a model to the decisions and see how often it agrees with the live one; in use, watch query volumes and patterns |

**Not once.** As of November 2026, the EU AI Act asks high-risk systems to be resilient against these attacks, naming
data poisoning, model poisoning, adversarial examples or model evasion, confidentiality attacks and model flaws (Art.
15(5)), and to keep an appropriate level of robustness and cybersecurity throughout their life cycle (Art. 15(1)). For
credit scoring, those rules apply from 2 December 2027. NIST calls the design of defenses "ad hoc and fallible", so
security tests are rerun after every change and continued in use, and NIST's AI RMF asks that security and resilience
be evaluated and documented (MEASURE 2.7). A red-team exercise runs such attacks together, the way a real attacker
would.

**Quick check.** Which of the five can strike before the model is ever used? Poisoning, because it works on the
training data.

## 2. Under a bias test: four choices

**Step 1, the metric.** No single metric proves a model fair.

| Metric | What it compares | Credit example | Limit |
|---|---|---|---|
| **Demographic parity** | The rate of favorable outcomes across groups | Approval rates of older and younger applicants, as a ratio | Can look fine while errors fall unevenly |
| **Equalized odds** | Error rates across groups: approvals among people who repay, and wrongful approvals among people who default | Are creditworthy women declined as often as creditworthy men? | Needs true outcomes, which lenders have only for people they approved |
| **Calibration** | Whether the same score means the same real risk in every group | A predicted 4% default rate matches the observed rate in each group | Can hold while approval rates differ |

When groups default at different rates, these cannot all hold at once (NIST SP 1270 warns of exactly this). So the
choice is a judgment: choose what fits the use, set a threshold, and document why.

**Steps 2 to 4, at Larkfield Financial (fictional), credit model version 4, Month 6.**

| Choice | Larkfield's bias test plan |
|---|---|
| Metric | Approval-rate ratio by group (a parity measure), measurable on every applicant. The narrator's view: also check error rates on past loans, where repayment outcomes exist |
| Groups | Applicants aged 60 and over against younger ones; women against men; non-nationals against nationals |
| Attribute data | Age from the date of birth, stored apart and never a model input, kept for the eligibility check and fairness testing only. In the EU, sex and age are not special categories of personal data under the GDPR. As of November 2026, if a bias test truly needed special-category data (for example ethnic origin), the EU AI Act allows it only where strictly necessary, under strict safeguards, with deletion once the bias is corrected (Art. 4a, which replaced Art. 10(5)) |
| Proxies | Removing a protected input does not remove bias: other features can carry it back in. Testers check which features track age; in Month 6, pension income did (the cause and the fix are Lesson 10.5's) |
| Trigger and action | Ratio under 0.80: investigate, and no release until a retest passes. Month 6: applicants aged 60 and over at 0.76; after the fix, 0.88 |

**Where 0.80 comes from.** The "four-fifths rule" is a rule of thumb in the US Uniform Guidelines on Employee Selection
Procedures (29 CFR 1607.4(D)): a selection rate below 80% of the highest group's rate is generally regarded as evidence
of adverse impact, and is not a safe harbor either way. It is an employment rule; in credit, Larkfield's 0.80 is its
own policy line.

## 3. What an explanation shows, and what it can't

| Shows | Can't show |
|---|---|
| **Local:** which inputs pushed one score (feature attribution, such as SHAP or LIME); the source of decline reasons | **The model's actual reasoning:** an attribution is an estimate laid over the model. NIST IR 8312 treats explanation accuracy, whether an explanation correctly reflects the reason for an output, as its own question, and notes that explanations can be manipulated to hide bias |
| **Global:** which inputs matter across all scores | **Whether a reason is fair:** a reason can look reasonable and still carry a protected characteristic, like income stability carrying age. Only a bias test on outcomes by group shows that |
| **Counterfactual:** the smallest change that would have flipped the decision | **Whether the score itself is right:** a wrong score can be explained as fluently as a right one |

**Why it matters for decline letters.** In the United States, Regulation B requires a creditor that declines to give
the specific principal reasons; "failed to reach our qualifying score" is not specific enough, and the rule names no
model type, so it binds a complex model as fully as a scorecard (12 CFR 1002.9(b)(2)). In the EU, a person can ask for
meaningful information about the logic involved in an automated decision, and the Court of Justice has said this means
the procedure and principles actually applied to their data (GDPR Art. 15(1)(h); *Dun & Bradstreet Austria*,
C-203/22). So validators test the explainer too: change the inputs it names and check that the score really moves.

## The four traps

1. **One metric treated as proof of fairness.** Metrics can conflict; choose one and record why.
2. **A removed protected input treated as removed bias.** Proxies carry it back in.
3. **An explanation treated as the model's reasoning.** It is an estimate laid over the model.
4. **Security tested once, before release.** Attacks evolve: retest after every change and keep watching in use.

## The three questions

**Q1 (the opening case).** A consumer lender in Poland is testing a new credit model before release. Its fairness
report shows that women and men are approved at the same rate. A validator then runs the model on past borrowers who
repaid their loans and finds that it would have declined a larger share of the women than of the men. What is the
BEST reading of these results?

- A. Release it as fair, since women and men are approved at equal rates
- B. Two fairness measures disagree; decide which fits this use and record why
- C. Remove sex and the inputs most linked to it, then run both tests again
- D. Check the decline reasons to see which inputs drove the gap

**Answer: B.**
- A is wrong: it treats one fairness metric as proof. Equal approval rates satisfy demographic parity, yet the
  validator has found unequal errors: creditworthy women are turned down more often than creditworthy men.
- B is right: approval rates (demographic parity) and error rates among people who repay (one half of equalized odds)
  measure different kinds of fairness, and when groups default at different rates they cannot all hold at once. The
  lender must decide which matters for a credit decision, set its threshold and record the reasons.
- C is wrong: removing protected inputs is "fairness through unawareness". Other features can still carry sex in as
  proxies, and dropping inputs cannot make two metrics agree when the groups' default rates differ, so the retest
  meets the same conflict. It also reaches for a fix before anyone has decided which measure matters.
- D is wrong: decline reasons explain single scores, one applicant at a time. Each is an estimate of what pushed one
  score, so together they cannot explain a gap in error rates across a whole group, and reading them leaves open
  which fairness measure the lender should use.

**Q2.** Suppose that in Month 6, during credit model v4's security testing at Larkfield Financial, a tester sends
thousands of made-up applications to the model's scoring service, spread evenly across every range of income, debt and
loan amount it accepts. She stores every decision that comes back, then measures how often a model she fits to those
decisions agrees with the service. Which attack is she MOST closely simulating?

- A. Data poisoning, corrupting the data the model learns from
- B. Evasion, crafting inputs that push one application into approval
- C. Model extraction, rebuilding a working copy from its answers
- D. Membership inference, finding whose records it trained on

**Answer: C.**
- A is wrong: poisoning strikes during training by corrupting training data or labels; the tester only queries the
  finished model.
- B is wrong, though it tempts because black-box evasion attacks also send many queries and see only the decisions.
  But they walk inputs toward the decision boundary to flip one result; here the applications are spread over every
  range, and the answers are used to fit a model. A copy can help craft evasion offline later, but building it is
  extraction.
- C is right: model extraction queries a model and uses its answers to build a functionally equivalent copy. Queries
  spread over the whole range of inputs, every decision stored, and a model fitted to them and checked for agreement
  with the service is that pattern; a copy would let an attacker rehearse other attacks offline.
- D is wrong: membership inference asks whether a specific person's record was in the training data, and every
  application here is made up.

**Q3.** Suppose that in Month 6, before the fix, a validator at Larkfield Financial reviews a declined test applicant
aged 64 under credit model v4. The feature attribution lists income stability and existing debts as the top reasons.
Age is not a model input, so she concludes that age played no part in the decline. What is the MAIN flaw in her
conclusion?

- A. Attribution shows which inputs pushed a score, not whether one carries age
- B. Attribution is too unreliable to support any decline reason at all
- C. Only a global explanation would show the model's actual reasoning
- D. Age must be added as an input before its effect can be measured

**Answer: A.**
- A is right: attribution estimates how much each input pushed one score. It names income stability but cannot say
  whether that feature stands in for age. At Larkfield it did, through pension income, and only the bias test comparing
  approval rates by age could show it.
- B is wrong: too strong. Attributions are estimates, but once validated they can support specific decline reasons; the
  flaw is what she infers from them.
- C is wrong: a global explanation is also an estimate laid over the model, not its actual reasoning, and it would not
  reveal that a feature carries age either.
- D is wrong: making age an input would score people by age, which non-discrimination law restricts. The date of birth
  kept apart lets the bias test measure age effects without making age an input.

## Key terms

| Term | Meaning |
|---|---|
| **Data poisoning** | An attack that corrupts training data so that the trained model behaves as the attacker wants |
| **Evasion attack** | An attack on a model in use that feeds it inputs crafted to make it give the output the attacker wants; the altered input is an adversarial example |
| **Model inversion** | An attack that works back from a model's outputs to sensitive information about its training data |
| **Membership inference** | An attack that determines whether a specific record was part of a model's training data |
| **Model extraction** | An attack that sends a model many inputs and uses its outputs to rebuild a working copy of it |
| **Demographic parity** | A fairness measure comparing the rate of favorable outcomes, such as approvals, across groups |
| **Equalized odds** | A fairness measure comparing error rates across groups, among those who qualify and those who don't |
| **Calibration** | How closely the probabilities a model predicts match the outcomes actually observed |
| **Feature attribution** | An explanation method that estimates how much each input contributed to one output of a model |
| **Counterfactual explanation** | An explanation stating the smallest change to an input that would have produced a different output |

## Sources (read the originals; nothing here is copied from them)

- Regulation (EU) 2024/1689 (EU AI Act), consolidated version including Regulation (EU) 2026/1744: Art. 4a, Art.
  10(2)(f)–(g), Art. 15(1) and (5), Art. 113(c), Annex III point 5(b):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Regulation (EU) 2016/679 (GDPR), Art. 9(1) and Art. 15(1)(h): http://data.europa.eu/eli/reg/2016/679/oj
- Court of Justice of the EU, *Dun & Bradstreet Austria*, C-203/22 (27 February 2025):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62022CJ0203
- NIST AI 100-2 E2025, *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*:
  https://doi.org/10.6028/NIST.AI.100-2e2025
- NIST AI 100-1, AI Risk Management Framework 1.0, MEASURE 2.7, 2.9 and 2.11 (p. 30):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST SP 1270, *Towards a Standard for Identifying and Managing Bias in Artificial Intelligence* (2022), section
  3.2.2: https://doi.org/10.6028/NIST.SP.1270
- NIST IR 8312, *Four Principles of Explainable Artificial Intelligence* (2021), sections 2.3, 6.2 and 6.3:
  https://doi.org/10.6028/NIST.IR.8312
- 12 CFR 1002.9 (Regulation B, notifications): https://www.ecfr.gov/current/title-12/chapter-X/part-1002/section-1002.9
- 29 CFR 1607.4(D) (Uniform Guidelines, the four-fifths rule):
  https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XIV/part-1607
- Hardt, Price and Srebro, *Equality of Opportunity in Supervised Learning* (2016): https://arxiv.org/abs/1610.02413

*Indicator numbers are this course's. This lesson covers performance indicator III.B.3.*
