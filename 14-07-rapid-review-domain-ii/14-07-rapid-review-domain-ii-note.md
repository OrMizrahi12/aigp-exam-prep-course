# Lesson 14.7 · Rapid review: Domain II on one map

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Exam blueprint, GDPR, EU AI Act, Product Liability Directive,
FTC Act and OECD facts checked 28 November 2026.*

The questions below are original exam-style questions written for this course. Larkfield Financial is the course's
fictional company.

## Domain II on one map

Domain II, how laws, standards and frameworks apply to AI, carries 19–23 of the exam's scored questions: II.A 4–6,
II.B 4–6, II.C 6–8, II.D 3–5 (Body of Knowledge v2.1, effective 2 February 2026, checked 28 November 2026). Read the
map column by column. If a line below feels shaky, go back to the lesson in the last column.

**Column 1 · II.A Privacy law**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| II.A.1 | Transparency, choice, lawful basis, purpose limitation | Each use of personal data needs its own reason, and a new use asks the question again | Month 8: using customer data to price life cover is refused | 4.2 |
| II.A.2 | Data minimization and privacy by design | A field stays only if the purpose needs it; privacy is built in from the design onward | Month 4: the credit model goes from 41 features to 38 | 4.3 |
| II.A.3 | Controller obligations | Assess first (DPIA), contract the processors, guard transfers abroad, answer people's requests, report breaches; the duties stay the controller's when work is handed out | Month 13: a personal data breach is notified to the authority 61 hours after Larkfield became aware of it | 4.4, 4.5 |
| II.A.4 | Sensitive and special categories of data | A lawful basis alone is not enough, and data counts as sensitive by what it reveals | Month 4: open-banking payments that reveal health, religion or union membership are blocked at ingestion | 4.6 |

**Column 2 · II.B Older law that reaches AI**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| II.B.1 | Intellectual property law | Three questions, each with a control: may we train on it, who owns the output, does the output infringe? | Month 4: Larkfield checks the model supplier Aldermoor's copyright policy | 5.1 |
| II.B.2 | Non-discrimination law | Disparate treatment and disparate impact both count, so a clean list of inputs is not enough | Month 14: a check finds the CV screener's selection-rate ratio for women in technology roles at 0.71 | 5.2 |
| II.B.3 | Consumer protection law | A claim made with or about AI is the company's own claim, tested for deception and unfairness | Month 6: a "bias-free AI decisions" campaign line is blocked | 5.3 |
| II.B.4 | Product liability law | Under the EU's new directive, software is a product, and only the listed kinds of damage count | Month 8: the vendor Mirelle's silent model switch causes no listed damage, so there is no product claim | 5.4 |

**Column 3 · II.C AI-specific law** (the largest share of Domain II)

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| II.C.1 | Risk classification | The EU AI Act sorts uses into prohibited, high-risk, transparency and minimal; South Korea and Colorado draw their own lines | Month 8: emotion analysis of collections calls is turned away at intake | 6.4, 6.5, Section 7 |
| II.C.2 | High-risk requirements | Risk management, data governance, technical documentation and logs, then conformity assessment before the market | Month 7: the credit model passes conformity assessment by internal control | 6.6, 6.8 |
| II.C.3 | Oversight, transparency, quality management | People who can understand and override the system, instructions for use, notices to people, and a quality management system | Month 6: the assistant's pilot screen mentioned AI only in the terms, and is corrected before launch | 6.7–6.9 |
| II.C.4 | General-purpose AI models | Every model provider documents its model and keeps a copyright policy; models with systemic risk owe more; downstream providers rely on that information | Month 4: Larkfield asks Aldermoor for its model documentation | 6.10 |
| II.C.5 | Enforcement and penalties | National authorities, the AI Office for general-purpose models, and fines in three tiers | As of November 2026, the top tier (EUR 35 million or 7 % of worldwide turnover, whichever is higher) caps Larkfield at EUR 42.7 million | 6.11 |
| II.C.6 | Requirements by role | Provider, deployer, importer, distributor; a deployer turns provider by rebranding or substantially modifying a high-risk system, or by repurposing a system so that it becomes high-risk | Month 13: reusing the CV screener for a new purpose most likely makes Larkfield its provider | 6.3 |

**Column 4 · II.D Voluntary frameworks and standards**

| # | The exam's term | One line | Larkfield pin | Revisit |
|---|---|---|---|---|
| II.D.1 | OECD principles and framework | Principles for AI actors, recommendations for governments, five dimensions to classify a system; none of it binds | Month 9: a refused applicant gets only the generic reason "income stability", which falls short on transparency | 8.1 |
| II.D.2 | NIST AI Risk Management Framework and Playbook | Voluntary and outcome-based: Govern runs through Map, Measure and Manage, and the Playbook only suggests | Month 18: Larkfield US builds a use-case profile | 8.2, 8.3 |
| II.D.3 | ISO/IEC 22989, 42001 and 42005 | 22989 gives the terms, 42001 sets a management system you can certify, 42005 guides impact assessment | Month 18: Larkfield decides to seek ISO/IEC 42001 certification | 8.5, 8.6 |

The pins run from Month 4 to Month 18 because the law stays with each system for its whole life. If you have one
evening left, spend it on the third column: it holds 6–8 of the 19–23 questions.

## The trap, and how to beat it

A stem rarely names its column. **Place the stem on the map first, then use that part's one line.** The wrong options
are often true rules from the wrong column: in question 1 below, the AI Act really does require human oversight, but
that duty binds the provider and the deployer, and the right to a review sits in privacy law.

## Key terms

| Term | Definition |
|---|---|
| Controller | The organization that decides why and how personal data is processed, and answers for that processing |
| Disparate impact | A neutral-looking practice that disproportionately harms a protected group, without a justifying need |
| Downstream provider | A provider of an AI system that integrates an AI model, its own or one supplied by another company |

## The lesson's three questions

### Question 1 · the opening question (scenario, qualifier MOST) · II.A.3

Once the EU AI Act's high-risk rules apply, a private university in the Netherlands decides admissions to one of its
programs with a high-risk AI system it bought from a vendor. Its decisions take effect with no person involved, and
applicants give their explicit consent to this when they apply. A refused applicant asks for a member of staff to look
at her application again. Which rule MOST directly entitles her to that review?

- **A.** The GDPR's safeguards on solely automated decisions, among them human intervention
- **B.** The AI Act's human oversight duty for those running the system
- **C.** The AI Act's right to an explanation of a high-risk decision
- **D.** The OECD principle that people harmed can challenge an AI output

**Key: A.**

- **A** (keyed): Correct. An admission decided solely by automated means on explicit consent falls under Art. 22(2)(c) of the GDPR, and Art. 22(3) then requires the controller to give at least the right to obtain human intervention, to express a point of view and to contest the decision. That is her own enforceable right, and it applies beside the AI Act.
- **B** (not keyed): The AI Act does require human oversight: Art. 14 has providers design for it, and Art. 26(2) has deployers assign it to competent people. These are duties on the organizations running the system, and they give a refused applicant no claim to a fresh look at her file. The option tempts because oversight and review sound alike.
- **C** (not keyed): Art. 86 gives a person affected by a decision based on a high-risk system's output a right to a clear explanation of the system's role, and only where Union law does not already provide one. An explanation tells her why she was refused; it orders nobody to look at her application again.
- **D** (not keyed): The OECD Recommendation asks AI actors to let people adversely affected by an AI system challenge its output. It is a recommendation that binds no university, so it cannot entitle her to anything; the binding right sits in the GDPR.

*The pattern:* when several true rules sit side by side, place each on the map and ask which one belongs to the
person. A duty on the organization and an explanation are not her right to a review. As of November 2026, the AI Act's
rules for high-risk uses listed in Annex III, such as admissions, apply from 2 December 2027. Lesson 4.5.

### Question 2 · pause and answer (scenario, qualifier BEST) · II.B.3

A US company sells a budgeting app and advertises that "our AI reads every receipt and finds your savings." In fact,
staff sort the receipts by hand with a written checklist, and no AI system is used. No federal or state law written
for AI covers the claim. Which statement BEST describes the claim's legal position?

- **A.** It stays lawful until a law written for AI starts regulating what companies claim
- **B.** It may be deceptive under the FTC Act, as a material claim likely to mislead
- **C.** It is deceptive only if regulators prove intent and that customers lost money
- **D.** It is lawful if the app's terms of service explain how receipts are really sorted

**Key: B.**

- **A** (not keyed): Section 5 of the FTC Act already declares unfair or deceptive acts or practices in or affecting commerce unlawful, whatever the claim is about. An AI claim needs no AI-specific law to be reached, so waiting for one leaves the company exposed today.
- **B** (keyed): Correct. Under the FTC's deception test, a representation that is likely to mislead consumers acting reasonably, on a point material to their choice, is deceptive. Saying AI reads every receipt when staff sort them by hand is such a claim, and the qualifier BEST fits the statement that names the test.
- **C** (not keyed): Deception under the FTC Act turns on whether the claim is likely to mislead, judged from a reasonable consumer's view. The FTC need not prove that the company meant to deceive, or that customers actually lost money.
- **D** (not keyed): Deception is judged by the net impression a claim makes. Terms of service that few customers read cannot cure a prominent advertising claim that AI reads every receipt.

*The pattern:* AI claims are tested by the consumer protection law that already applies; waiting for an AI law is the
trap. Lesson 5.3.

### Question 3 · pause and answer (scenario at Larkfield, qualifier MOST) · II.C.1

In Month 8, Larkfield Financial's use-case intake turns down a proposal for software that would analyze the voices on
collections calls to recognize emotions. Suppose a revised version scored only the customers' voices and never
analyzed the call-center agents' side. Which classification would the EU AI Act MOST likely give that version?

- **A.** A prohibited practice, because the emotions are inferred during a workplace call
- **B.** Minimal risk, because it only helps agents handle the calls and decides nothing
- **C.** High-risk, and the customers must be told that emotion recognition is in use
- **D.** Limited risk only, so a notice to the customers is its sole duty

**Key: C.**

- **A** (not keyed): Art. 5(1)(f) bans inferring the emotions of a natural person in the areas of workplace and education institutions, except for medical or safety reasons. Here only the customers' voices are scored and the agents' side is never analyzed, so no worker's emotions are inferred, and the ban most likely does not reach this version.
- **B** (not keyed): Help that decides nothing does not lower the class here: Annex III point 1(c) lists AI systems intended for emotion recognition as high-risk. Larkfield would also owe the people exposed to it a notice under Art. 50(3), so nothing about this use is minimal.
- **C** (keyed): Correct. Emotion recognition is listed as high-risk in Annex III point 1(c), so the provider and Larkfield as deployer owe the high-risk duties, and Art. 50(3) requires the deployer to inform the customers exposed to it. Scoring only customers keeps the use outside the workplace ban.
- **D** (not keyed): The Art. 50(3) notice is owed, and it adds to the high-risk duties. The Art. 6(3) exception for narrow procedural or preparatory tasks hardly fits a tool whose whole job is to infer emotions, so the system most likely stays high-risk.

*The pattern:* one fact moves a use between classes. As of November 2026, emotion recognition is prohibited in
workplaces and education institutions, high-risk elsewhere, and always comes with a notice to the people exposed. In
the case, the original proposal, which would also have scored the agents, was turned down in Month 8. Lesson 6.4.

## Where to practise next

The Domain II checkpoint (25 questions, after Section 8) and the clinics 4.7, 5.5, 6.12, 7.6 and 8.7 drill every
indicator on this map. Lesson 8.7 also looks at Domain II by law family and by how binding each source is. The rapid
reviews of Domains III and IV follow in lessons 14.8 and 14.9, on the same kind of map.

## Sources (checked 28 November 2026)

- IAPP, AIGP Body of Knowledge and Exam Blueprint, version 2.1 (effective 2 February 2026), item ranges per domain
  and competency: https://iapp.org/certify/body-of-knowledge-aigp
- Regulation (EU) 2016/679 (GDPR), Art. 22: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Regulation (EU) 2024/1689 (EU AI Act), consolidated text of 27 July 2026: Arts. 5(1)(f), 6, 14, 26(2), 50(3), 86,
  99(3), 113 and Annex III points 1(c) and 3(a): https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Directive (EU) 2024/2853 (Product Liability Directive), Arts. 2(1), 4(1) and 6:
  https://eur-lex.europa.eu/eli/dir/2024/2853/oj
- 15 U.S.C. 45 (FTC Act, Section 5): https://www.law.cornell.edu/uscode/text/15/45 · FTC Policy Statement on
  Deception (1983): https://www.ftc.gov/legal-library/browse/ftc-policy-statement-deception (checked 27 November 2026)
- OECD Recommendation of the Council on Artificial Intelligence (OECD/LEGAL/0449), section 1.3:
  https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449

*Indicator numbers are this course's. Questions 1–3 test II.A.3, II.B.3 and II.C.1.*
