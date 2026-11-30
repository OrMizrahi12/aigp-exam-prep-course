# Lesson 5.3 · Consumer protection: unfair and deceptive practices

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Consumer protection law was written long before AI and never mentions technology, so it reaches an AI
product the day it is sold. In the United States, Section 5 of the FTC Act bans "unfair or deceptive acts or practices";
the states have their own unfair-or-deceptive-practices laws, enforced by their attorneys general. In the EU, the Unfair Commercial Practices
Directive (Directive 2005/29/EC) asks the same two questions. Whoever built the model, a claim made with AI is the
claim of the company that makes it.

## The two tests

| Deception (a claim misleads) | Unfairness (a practice harms) |
|---|---|
| 1 · A representation, omission or practice | 1 · **Substantial injury** to consumers (actual or likely) |
| 2 · **Likely to mislead** a consumer acting reasonably in the circumstances | 2 · **Not reasonably avoidable** by consumers themselves |
| 3 · **Material**: likely to change the consumer's decision | 3 · **Not outweighed** by benefits to consumers or competition |
| 4 · **Evidence first**: objective claims need competent and reliable evidence before they are made | No claim is needed at all |
| No intent needed; no loss needed | Harm is the starting point |

Sources: FTC Act § 5, 15 U.S.C. § 45(a)(1) and (n); FTC Policy Statement on Deception (1983), as restated by the FTC in
91 FR 41638 (2026).

**The EU's version.** A commercial practice is unfair if it is misleading (false or deceptive information about, for
example, a product's main characteristics or the results to expect from it, likely to change the average consumer's
decision: Art. 6), aggressive, or contrary to professional diligence and materially distorting the average consumer's
behavior (Art. 5). An annex lists practices banned **in all circumstances**, including false consumer reviews and
claiming that reviews come from real customers without reasonable checks (Annex I, points 23b and 23c). The directive
applies **before, during and after** a sale (Art. 3(1)), and courts or authorities can require a trader to prove its
factual claims (Art. 12).

## Deception with AI: three forms

| Form | Example |
|---|---|
| Claims about what the AI can do | DoNotPay advertised a "robot lawyer" it could not back up; the FTC's 2025 order bans such claims without evidence |
| AI hidden where it matters | A chatbot that presents itself as a person, where knowing it is a machine would change the customer's choice |
| Fake reviews | The FTC's rule on consumer reviews (16 CFR Part 465, in force since 21 October 2024) bans reviews that misrepresent that the reviewer exists or used the product, whoever or whatever wrote them; in the EU, false reviews are blacklisted |

**Unfairness with AI.** In the FTC's 2023 case against Rite Aid, facial recognition in stores flagged innocent shoppers
as suspected shoplifters; shoppers could not avoid an error they did not know was coming.

## Larkfield's three claims (Larkfield Financial is fictional)

| Claim | Deception test | Unfairness test | Verdict |
|---|---|---|---|
| "Approved in 60 seconds" on the loan page, with "automatic approvals" spelled out beside it | Passes: true, and Larkfield's timing logs back it before publishing | Passes: no injury | Runs |
| The assistant's answer (Month 9): payment protection cover pays out for job loss during probation | Fails: false information about what the cover pays (EU directive; the cover is sold only in the EU, and after-sale answers are covered) | Fails: people may have relied on it, and asking the insurer itself left no way to avoid it | Correct and redress: 140 customers contacted, index fixed, answers checked against sources; Femke Hoogstraten's claim paid in Month 12 |
| "Our AI makes bias-free lending decisions" (Month 6) | Fails: a checkable claim that Larkfield's own test contradicts | Not needed | Blocked by the General Counsel |

Larkfield's name is on the assistant, so its answers are Larkfield's claims, whichever company built the model.

## Remedies regulators use on AI (mild to severe)

| Remedy | Example (as of November 2026) |
|---|---|
| Stop the claim | DoNotPay (final order 2025): no claims it cannot substantiate |
| Notice and money | DoNotPay: notice to subscribers, USD 193,000 |
| Ban the technology | Rite Aid: no facial recognition for surveillance for five years |
| Fines (EU) | For breaches across several Member States, the maximum fine must be at least 4% of the trader's annual turnover in the Member States concerned, or at least EUR 2 million where turnover is unknown (Art. 13(3)–(4)) |
| **Algorithmic disgorgement** | Everalbum (2021) had to delete its face data and the models and algorithms built from users' photos; WW's Kurbo app (2022) and Rite Aid (2023) got the same kind of order |

**Priorities shift.** On 22 December 2025 the FTC set aside its own 2024 order against Rytr, an AI review-writing tool,
saying the complaint did not plead a violation; it says it still pursues companies that deceive consumers about what
their AI can do. In July 2026 it proposed (not adopted) a policy statement on AI systems whose outputs are steered away
from accuracy. In the EU, the Commission proposed a Digital Fairness Act on 11 November 2026: a proposal, not law.

## The trap

The wrong options rest on four beliefs: that AI needs an AI-specific law before consumer law applies; that deception
needs intent or proven harm; that fine print cures a misleading headline (the overall impression decides); and that
deleting the unlawfully used data is enough (the model keeps what it learned).

## Key terms

- **Deceptive practice**: a representation, omission or practice that is likely to mislead a reasonable consumer about
  something material.
- **Unfair practice**: a business practice that causes or is likely to cause substantial harm to consumers that they
  cannot reasonably avoid and that is not outweighed by benefits.
- **Substantiation**: competent and reliable evidence, held before a claim is made, that the claim is true.
- **Algorithmic disgorgement**: a regulatory remedy that requires a company to delete models or algorithms built with
  data it obtained or used unlawfully.
- **Puffery**: vague praise that no reasonable consumer reads as a measurable fact; a specific, checkable claim is not
  puffery.

## Questions (original exam-style questions written for this course)

**1.** In Month 6, Larkfield Financial's head of marketing proposes a campaign line for its loans: "Our AI makes
bias-free lending decisions." The same month, testing of the new credit model finds that applicants aged 60 and over
are approved at 0.76 times the rate of younger applicants, and a fix is being designed. Legal is asked whether the line
can run in Larkfield's EU and US markets. Which response to the marketing head is BEST?

- A. No: it is a checkable claim about the model that Larkfield's own tests contradict
- B. Yes: "bias-free" is puffery that no reasonable applicant reads as a measurable fact
- C. Yes, once the age fix ships, because the claim will then be true of the model in use
- D. Yes, as long as a footnote sets out the fairness tests the model goes through

**Key: A.**
- A (correct): "Bias-free" is a specific claim about how the model decides, so it can be checked, and Larkfield's own test
  contradicts it. Evidence must exist before a claim is made, and fairness matters to applicants, so the line is likely
  deceptive under FTC Act Section 5 and misleading under the EU's Unfair Commercial Practices Directive.
- B: Puffery is vague praise that nobody could measure, such as calling a lender friendly. A statement that lending
  decisions are free of bias is objective and testable, and regulators treat specific, checkable statements as claims
  of fact, so the puffery defense fails here.
- C: Fixing the age gap repairs one measured result, but "bias-free" is an absolute claim about every group and every
  decision. One repaired ratio does not substantiate it, and the evidence has to exist before the claim runs, not after
  a later fix.
- D: A footnote cannot cure a misleading headline: deception is judged by the overall impression, and a less prominent
  disclosure rarely corrects a prominent claim. Setting out the tests would also show that the claim is untrue.

**2.** A US fitness app trained a pose-recognition model on members' workout videos. Its privacy notice had promised
that the videos would be stored privately and never used for any other purpose. The FTC concludes that the training
was deceptive. Which remedy removes the benefit the company gained from the videos MOST directly?

- A. Delete the workout videos, while keeping the model already trained on them
- B. Pay a civil penalty sized to the revenue the trained model has earned so far
- C. Delete the workout videos and every model or algorithm trained on them
- D. Update the privacy notice so that future members agree to the training

**Key: C.**
- A: Deleting the videos stops further use of the data, but the trained model still holds what was learned from them,
  so the company keeps the benefit of the broken promise. That gap is why regulators have ordered models deleted as
  well.
- B: A payment may punish or compensate, but the trained model and the advantage it gives stay with the company, so the
  benefit of the unlawful use remains in place.
- C (correct): This is algorithmic disgorgement: the company deletes the data and the models or algorithms built with
  it, as the FTC ordered against Everalbum (2021) and in the Kurbo case (2022). Only this removes what the company
  gained from the videos.
- D: Asking future members to agree may make later training lawful, but it does nothing about the model already built
  on videos collected under a different promise. Changing data practices quietly, without real notice, can itself be
  unfair or deceptive.

## Primary sources (links only)

- FTC Act § 5, 15 U.S.C. § 45, https://www.govinfo.gov/link/uscode/15/45?link-type=html
- FTC Policy Statement on Deception (1983), https://www.ftc.gov/legal-library/browse/ftc-policy-statement-deception ;
  restated in the FTC's proposed AI policy statement, 91 FR 41638 (7 July 2026),
  https://www.federalregister.gov/documents/2026/07/07/2026-13628/policy-statement-concerning-the-suppression-of-accuracy-in-artificial-intelligence-systems
- FTC, Trade Regulation Rule on the Use of Consumer Reviews and Testimonials, 16 CFR Part 465,
  https://www.ecfr.gov/current/title-16/chapter-I/subchapter-D/part-465
- Directive 2005/29/EC (Unfair Commercial Practices Directive), consolidated, Arts. 3, 5, 6, 12, 13 and Annex I,
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02005L0029-20220528
- DoNotPay, proposed consent order, 89 FR 79594 (30 September 2024),
  https://www.federalregister.gov/documents/2024/09/30/2024-22400/donotpay-inc-analysis-of-proposed-consent-order-to-aid-public-comment
- Everalbum, proposed consent order, 86 FR 6888 (25 January 2021),
  https://www.federalregister.gov/documents/2021/01/25/2021-01430/everalbum-inc-analysis-of-proposed-consent-order-to-aid-public-comment
- FTC v. Rite Aid Corp., No. 2:23-cv-05023 (E.D. Pa.), https://www.ftc.gov/legal-library/browse/cases-proceedings/2023190-rite-aid-corporation-ftc-v
- European Commission, Digital Fairness Act proposal (11 November 2026),
  https://commission.europa.eu/law/law-topic/consumer-protection-law/digital-fairness-act_en

*Indicator numbers are this course's (this lesson: II.B.3). Questions are original exam-style questions written for
this course.*
