# Lesson 13.2 · Human oversight in operation, and AI use by the workforce

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Monitor stage, in the deployer's seat, Month 17. Larkfield Financial (a fictional lender and
insurer) has its AI governance audited internally. Two findings belong to this lesson: underwriters overrule the
credit model in only 2.1% of the cases referred to them, and completion of the acceptable use training stands at 81%
against a 95% target.

**The idea.** Lessons 6.7 and 9.5 designed the pair: a model, a reviewer who can overrule it, and a decision about a
person. In daily use the danger is **automation bias**: every right answer makes checking feel wasted, until the
reviewer agrees with everything. A reviewer who always agrees adds a signature and nothing more, so "a human reviews
it" proves little until the review is tested.

## Three tests: is the check real?

| Test | How it works | What it shows |
|---|---|---|
| **1. Override rate, against what it should be** | Count the share of outputs reviewers overrule, and why. Compare it with what you would expect: borderline cases ought to draw disagreement. | A rate far below what the cases should produce is a question to test, never proof. A perfect model and a reviewer who stopped looking both give a rate near zero. |
| **2. Blind second review of a sample** | Another qualified person decides a sample of cases again without seeing the first answer. | If the second reviewer disagrees far more often than the first reviewer overruled the model, the first reviewer's agreement was deference. |
| **3. Trace decisions to their reasons** | Follow a decision to the reason given and the data behind it. | Whether the reviewer tested the reason or only accepted it. |

## Larkfield's numbers (fictional)

| What | Number | Reading |
|---|---|---|
| EU loan applications with a default chance above 3.5% and up to 8% are referred to 85 underwriters. The Month 17 audit: how often do they overrule the model? | **2.1%** of referred cases, even after a Month 2 course on automation bias | Borderline cases should draw more disagreement than that. The rate cannot say on its own whether the model is sharp or the people defer: test it. |
| The hiring screener ranks applicants; no score rejects anyone. How often do recruiters open an applicant ranked in the bottom 60%? | **3%** | A ranking nobody looks past decides in practice, so the claim that "recruiters decide" wears thin under EU privacy law (below). |

**Johanna Brehm's decline, traced** (Months 9 to 10):

1. Month 9: her loan application is **declined automatically**.
2. She asks for a human review; an underwriter **upholds the decline**.
3. The reason given: **"income stability"**, a generic reason that names no input.
4. Traced to her inputs, the reason lands on her **salary, filed as irregular income** after a supplier changed its
   transaction categories (incident INC-003).
5. Month 10: once that cause was found, her application was decided again and **approved**.

The reviewer had upheld a reason nobody had tested against the data behind it.

## The fixes: where the bias comes from

| Fix | On | Why it works |
|---|---|---|
| Competence in what the model can't see | the reviewer | Knowing the model's limits tells the reviewer when to doubt it. |
| Time for each case | the reviewer | Deference grows when review time shrinks. |
| Authority to disagree, without extra paperwork | the reviewer | If overruling costs more effort than agreeing, people agree. |
| Performance judged beyond throughput (on sampled decision quality too) | the reviewer | If only speed is measured, agreeing with the model is the fastest path. |
| Reasons shown with their inputs | the model | A reviewer can test "income stability" only if the input behind it is visible. |
| Seeded cases with known answers | the model's queue | A missed planted file is evidence, and repeating the test shows whether the other fixes work. |

What would I do with the 2.1%? Test it before booking more training: blind second reviews of a sample and a few
planted files with known answers.

## Staff using AI tools at work

The same pair sits at every desk where staff use public AI tools (the tool, the person, the work output), only nobody
designed it. At Larkfield, in Month 1 a contact-center agent pasted a customer's name and arrears into a public chat
tool (INC-001), and the Month 2 inventory found staff using such tools (entry W-01): **shadow AI**.

Banning every tool tempts, yet staff on a deadline tend to keep using them on personal phones, so a known risk goes
hidden. Larkfield's **acceptable use policy** (Month 3) approves tools instead, on work accounts, under business terms
that keep staff input out of the vendor's training. Four of its rules matter most:

| Rule | Governs |
|---|---|
| Only approved tools, on work accounts (personal accounts are not allowed for work) | the tool |
| No customer, staff or confidential data in a public AI tool | what staff enter |
| A person checks every output before use and stays accountable for the work | the output |
| AI help disclosed where a customer would expect to know | the output |

A policy also has to be **trained and measured**. Larkfield's all-staff module carries the policy, and its completion
is tracked against a 95% target. The audit found 81%: find which teams the missing fifth sit in, starting with those
handling customer data.

## What the law and the frameworks say (as of November 2026)

- **EU privacy guidance** (Article 29 Working Party, WP251rev.01, endorsed by the EDPB, p. 21): human involvement counts
  only if the oversight is meaningful, carried out by someone with the authority and competence to change the
  decision, who considers all the relevant data. A token review does not take a decision outside GDPR Art. 22, which
  covers decisions based solely on automated processing that produce legal or similarly significant effects. The EU
  Court of Justice held in *SCHUFA* (C-634/21, 7 December 2023) that a score can itself be such a decision when a
  third party draws strongly on it to decide.
- **EU AI Act** (Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744): high-risk systems are built so the
  people overseeing them can stay aware of automation bias (Art. 14(4)(b)); deployers assign oversight to people with
  the necessary competence, training and authority, and the support they need (Art. 26(2)). For Annex III systems
  such as credit scoring these apply from 2 December 2027 (Art. 113); Larkfield's story is set after that date.
- **NIST AI RMF 1.0** (AI 100-1): data on how often, and why, people overrule an AI system's output in deployed
  systems may be useful to collect and analyze (Appendix C, pp. 40–41); post-deployment monitoring plans include
  capturing user input (MANAGE 4.1, p. 33).
- **NIST Generative AI Profile** (AI 600-1): names automation bias as part of human-AI configuration risk (§ 2.7, p. 9)
  and suggests establishing acceptable use policies for generative AI and updating them for third-party tools and
  personnel (GV-1.4-002, GV-3.2-003, GV-6.1-010).

## Key terms

- **Automation bias**: the tendency of people to over-rely on a system's output and to accept it without enough
  scrutiny.
- **Override rate**: the share of a system's outputs that human reviewers overrule, read against the share expected.
- **Meaningful human review**: a review by someone with the authority and competence to change the decision, who weighs
  the relevant data.
- **Shadow AI**: AI tools used inside an organization without the knowledge or approval of its governance function.
- **Acceptable use policy**: a policy that tells employees and other users which AI tools and uses are allowed, which
  are not, and on what conditions.

## The four traps

1. **"A human reviews it"** taken as proof of meaningful oversight. Ask whether the reviewer can change the decision,
   has the time and the data, and whether anyone has tested the review.
2. **A low override rate** taken as proof of a good model. It fits a good model and a rubber stamp alike; test it.
3. **A ban on every AI tool.** It drives use onto personal devices, out of sight. Approve tools and set rules.
4. **An acceptable use policy published but never trained or measured.** Track completion and act on the gap.

## Practice questions

**1.** A city council in Finland uses a vendor's AI system to flag benefit claims for possible fraud, and a caseworker
reviews every flag before anything happens to a claim. After a year, caseworkers have confirmed 98% of the flags.
Citing that figure, the head of benefits says the system has proved accurate and proposes cutting the time allowed for
each review to a quarter. What should the council's AI governance lead do FIRST?

- A. Approve the shorter reviews, since 98% agreement shows the flags are accurate
- B. Have a sample of confirmed flags decided again blind by a second reviewer
- C. Retrain caseworkers on automation bias, then shorten the reviews as planned
- D. Ask the vendor for its accuracy test results, then decide on the shorter reviews

*Answer: B.*
- A: This reads agreement as accuracy. When reviewers defer to a system, agreement rises whether or not the flags are
  right, so 98% cannot show accuracy on its own. Cutting review time would make deference more likely.
- B (correct): An independent reviewer decides a sample of the same claims without seeing the first answer, so the
  disagreement rate shows whether the 98% reflects correct flags or deference. It establishes the facts before
  anything changes, which is what FIRST asks for.
- C: Training on automation bias can help, but it says nothing about what the 98% means, and it still ends in shorter
  reviews that no evidence supports yet.
- D: The vendor's results describe the system on its own test data, not how this council's caseworkers review its
  flags, so they cannot tell whether the caseworkers check the flags or defer to them.

*The pattern:* a high agreement rate fits a good system and a rubber stamp alike. Test it before acting on it.

**2.** A claims manager at an insurer in South Korea finds that claims handlers have been pasting claim notes into
public AI chatbots, on their personal accounts, to draft letters to customers faster. The chief information security
officer proposes blocking every generative AI tool across the company, permanently. What is the BEST response for the
insurer?

- A. Block every generative AI tool across the company, permanently, as proposed
- B. Let handlers keep their chatbots if they remove customers' names before pasting
- C. Approve a work tool with no training on inputs, then set data rules, train staff
- D. Ask each chatbot provider to delete the pasted claim notes and to confirm in writing

*Answer: C.*
- A: A permanent ban on every tool is the kind of extreme the exam tends to punish. Staff under deadline pressure tend
  to keep using such tools on personal devices, so the use moves out of sight.
- B: Removing names leaves the rest of each claim note, often enough to identify the customer, in a tool the insurer
  has no contract with, on accounts it cannot see. It relies on each handler's judgment instead of a rule.
- C (correct): It meets the handlers' need with an approved tool on business terms that keep inputs out of the
  vendor's training, then sets rules on what may be entered and how outputs are checked, trains the handlers and
  tracks completion.
- D: Asking for deletion may be part of handling what was already pasted, but it governs nothing that happens next:
  the need remains, and so does the use of public tools on personal accounts.

*The pattern:* shadow AI is managed by bringing the use into the open through an approved tool, a policy and
training.

**3.** Larkfield Financial's Month 17 internal audit finds that its underwriters overrule the credit model
in only 2.1% of the borderline applications referred to them, although they took a course on automation bias in
Month 2. Suppose the AI governance team now weighs changes to how underwriters review referred cases. Which THREE
changes BEST address the finding? Select 3.

- A. Show each score's top reasons with the inputs behind them, for underwriters to check
- B. Set a minimum override rate that every underwriter must reach each month
- C. Judge underwriters on sampled decision quality as well as on cases handled
- D. Let the model's decision stand when an underwriter has not acted within a day
- E. Plant files with known right answers in the queue and check how each is handled

*Answer: A, C and E.*
- A (correct): Reasons a reviewer can test, with the inputs behind each stated reason, let an underwriter see when a
  reason rests on a wrong input, such as a salary filed as irregular income.
- B: A quota fixes the number and leaves the habit: underwriters would overrule to reach it, without better judgment.
  The override rate is a signal to read and test, never a target.
- C (correct): If speed is all that is measured, agreeing with the model is the fastest path. Measuring the quality of
  sampled decisions rewards real review and shows where it fails.
- D: This removes the person from the cases that most need one, turning part of the referral band into automatic
  decisions.
- E (correct): Seeded cases with known answers test the review itself; a missed one is evidence, and repeating them
  shows whether the other fixes work.

*The pattern:* a low override rate after training is a cue to test and repair the review. A quota or the removal of
the reviewer treats the number instead of the cause.

## Sources (links to the originals; nothing is copied)

- Article 29 Working Party, Guidelines on automated individual decision-making and profiling, WP251rev.01, endorsed by
  the EDPB: p. 21, <https://ec.europa.eu/newsroom/article29/redirection/document/49826> (checked 28 Nov 2026).
- GDPR, Regulation (EU) 2016/679: Art. 22, <https://eur-lex.europa.eu/eli/reg/2016/679/oj> (checked 28 Nov 2026).
- Court of Justice of the EU, Case C-634/21 *SCHUFA Holding (Scoring)*, judgment of 7 December 2023,
  <https://curia.europa.eu/juris/liste.jsf?num=C-634/21> (checked 28 Nov 2026).
- EU AI Act, Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744: Arts. 14, 26 and 113, consolidated
  text of 27 July 2026, <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727> (checked
  28 Nov 2026).
- NIST AI 100-1, AI Risk Management Framework 1.0: MANAGE 4.1 (p. 33), Appendix C (pp. 40–41),
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf> (checked 28 Nov 2026).
- NIST AI 600-1, Generative AI Profile: § 2.7 (p. 9), GV-1.4-002 (p. 15), GV-3.2-003 (p. 18), GV-6.1-010 (p. 21),
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf> (checked 28 Nov 2026).

*Indicator numbers are this course's. This lesson: Domain IV, competency IV.C, performance indicator IV.C.1 (and
I.C.3 for staff's own use of AI tools).*
