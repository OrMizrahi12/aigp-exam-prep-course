# Lesson 12.9 · Deploying your own proprietary model

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Decide stage, and both seats belong to the same organization. Larkfield Financial (a fictional
lender) built its own credit model, version four, and uses it on its own applicants. In Month 4 its design review
turned down a vendor's ready-made credit score (Lesson 9.4). This lesson weighs that choice.

**The idea.** Buy a model and two companies share the work: the vendor is the provider, the buyer the deployer. Build
it and use it yourself, and the two seats merge. Under the EU AI Act, putting a system into service includes using it
for your own purposes, so a model that never leaves the building still has a provider: you. Holding both seats adds
every provider duty, with no vendor to share liability or supply a file. In return, building buys control, tests on
your own markets and groups, reasons for each decision, and the edge.

## The ledger: buy or build

| | **Buy** · the vendor's score | **Build** · version four |
|---|---|---|
| **Duties and liability** | Split with the vendor: it is the provider, the lender the deployer | All the lender's: provider and deployer at once |
| **Data, design, change** | The vendor's timetable | The lender's own change plan (version 4.1 came when its monitoring called for it) |
| **Tests on its own groups** | Not possible | Each regional variant on its own market, and groups such as applicants aged 60 and over |
| **Reasons for each score** | None given | The top reasons behind every score |
| **Credit risk** | Bought as a commodity | Kept as the edge ("buy the commodity, build the edge") |

**When buying would be better:** the task is a commodity, not where you compete; a vendor gives reasons for each
decision and lets you test on your own applicants and groups; or your team cannot carry a provider's documentation and
monitoring. A buyer of a high-risk system still owes its deployer duties.

## What the merge adds (EU, as of November 2026)

The high-risk rules apply to credit scoring of natural persons (Annex III point 5(b)) from **2 December 2027**. From
then, an organization that builds such a model and uses it itself owes, as provider:

| When | Duty | Where in the AI Act |
|---|---|---|
| Before first use | Technical documentation, kept up to date | Arts. 11, 16 |
| Before first use | A quality management system | Art. 17 |
| Before first use | Conformity assessment (for credit scoring, internal control by the provider itself), then the EU declaration and CE marking | Arts. 16, 43(2), 47, 48; Annex VI |
| Before first use | Registration in the EU database | Arts. 16, 49 |
| After release | Post-market monitoring | Art. 72 |
| After release | Serious-incident reports to the authority where the incident happened, no later than 15 days after becoming aware (shorter limits for the gravest cases) | Art. 73 |
| Always | Documentation kept for 10 years; automatically generated logs kept | Arts. 18, 19 |

As deployer it also owes: use under the instructions, human oversight, input data, keeping the logs under its
control, and, for credit scoring, a fundamental rights impact assessment before first use (Arts. 26, 27). Under the
GDPR it is the **controller** of the training and scoring data: its own lawful basis, a DPIA, and responsibility for
showing compliance (Arts. 6, 24, 35). No vendor stands beside it with a file to start from.

**Liability.** The duties sit with the organization that develops the system or has it developed, whoever writes the
code (AI Act Art. 3(3)). Under the new Product Liability Directive (for products placed on the market or put into
service after 9 December 2026), a manufacturer includes whoever develops a product for its own use (Art. 4(10)(c)),
but compensable damage is death or personal injury, damage to property and loss of non-professional data (Art. 6); a
wrongly declined loan is mostly pure economic loss, which falls to other law, such as GDPR Art. 82 compensation where
the processing broke the GDPR.

**Explanations (as of November 2026).** In the EU, a consumer whose creditworthiness is assessed by automated
processing can obtain a clear explanation of the assessment (Consumer Credit Directive (EU) 2023/2225, Art. 18, applied
from 20 November 2026). In the United States, a creditor that declines must give the specific principal reasons; "a low
score" alone is not enough (Regulation B, 12 CFR 1002.9). In Colorado, SB 26-189 excludes from "developer" a person
that builds and uses a decision system for internal purposes, its affiliates' use included, and makes it available to
no one else for consequential decisions; that person is the deployer when it uses it. "Internal purposes" is not
defined and no court has read the exclusion, so for Larkfield's in-house credit model it most likely applies.

## The four traps

1. **"We only use it internally, so we're only a deployer."** Own use is putting into service: you are the provider
   too.
2. **A bought model, quietly changed.** A deployer that fine-tunes a bought high-risk system beyond what its provider
   planned (a substantial modification), or puts its own name or trademark on it, becomes its provider (Art. 25(1);
   Lessons 6.3 and 12.1).
3. **"The provider's duties end at release."** Post-market monitoring, incident reports and records begin there.
4. **"Whoever wrote the code answers."** The provider is the company that develops the system or has it developed.

## The two questions, explained

**Opening question.** A consumer lender in Spain built its own credit-scoring model with its in-house data team. It
uses the model only to score its own loan applicants and sells it to no one. Its compliance lead tells the board that,
because the model never leaves the building, the lender is only a deployer under the EU AI Act and owes none of the
provider's duties. Which statement about the lender's role is MOST accurate?

- A. Only a deployer, since a model used in house is never placed on the market. *Tempting, and wrong:* placing on
  the market is one way to become a provider; putting into service, which includes own use, is the other.
- **B. Provider and deployer, since using its own system in house puts it into service. Correct.** It developed the
  system and puts it into service under its own name (Art. 3(3), (11)), and it uses it under its own authority
  (Art. 3(4)).
- C. Only the provider, since building the system replaces the duties of using it. Wrong: it still uses the system,
  so the deployer's duties (oversight, logs, the impact assessment) apply as well.
- D. A deployer, while the staff who wrote the code carry the provider's duties. Wrong actor: the provider is the
  company that develops the system or has it developed, whoever writes the code.

**Pause and answer.** An online lender in Portugal must choose between building a credit-scoring model and buying a
vendor's. It competes on its app and its service, and its two data scientists have never documented a high-risk
system. A quarter of its customers are gig workers, and the vendor's score does not use the lender's own records of
how they repay. The vendor's score comes with the main reasons behind every decision, and the vendor will let the
lender test it on its own applicants before signing. Which choice is BEST supported?

- **A. Buy, after testing the score on its own applicants, as it can't carry provider duties. Correct.** Scoring is
  not the lender's edge and its team could not carry a provider's file, while the vendor gives reasons and allows a
  test on the lender's own applicants, gig workers included, before signing. Buying leaves the provider's duties with
  the vendor.
- B. Build, since owning the model keeps the lender outside the EU AI Act's high-risk rules. Wrong: building makes the
  lender the provider, and credit scoring is high-risk either way.
- C. Buy, since buying hands the EU AI Act's high-risk duties over to the vendor. Wrong: buying moves the provider's
  duties, but the lender keeps its deployer duties, such as human oversight, keeping logs and a fundamental rights
  impact assessment.
- D. Build, since its gig workers' repayment records give it an edge the vendor's score lacks. *Tempting, and wrong:*
  a data source the vendor leaves out is a reason to test, not yet to build. The test on the lender's own applicants
  shows whether the gap matters, and building would add every provider duty for a team that has never carried them.

## Key terms

- **Provider:** under the EU AI Act, the party that develops an AI system or general-purpose AI model, or has one
  developed, and places it on the EU market or puts it into service under its own name or trademark, whether for
  payment or free of charge.
- **Putting into service:** supplying an AI system for first use directly to the deployer, or using it for one's own
  purposes, in the EU, for its intended purpose.
- **Post-market monitoring:** the provider's systematic collection and review of data on a system's performance after
  it is on the market, to detect problems and take corrective action.
- **Build-or-buy decision:** the design choice between developing a component of an AI system in house and acquiring
  it from a third party, weighed on what each option lets the organization test, explain and control, and recorded
  with its reasons.

## Primary sources (links only)

- Regulation (EU) 2024/1689 (EU AI Act) as amended by Regulation (EU) 2026/1744, Arts. 3(3), (4), (11), 11, 16–19,
  25–27, 43, 47–49, 72, 73, 113; Annex III point 5(b); Annex VI:
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj and https://eur-lex.europa.eu/eli/reg/2026/1744/oj
- Regulation (EU) 2016/679 (GDPR), Arts. 6, 24, 35, 82: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Directive (EU) 2024/2853 (Product Liability Directive), Arts. 2(1), 4(10)(c), 6: https://eur-lex.europa.eu/eli/dir/2024/2853/oj
- Directive (EU) 2023/2225 (Consumer Credit Directive), Art. 18: https://eur-lex.europa.eu/eli/dir/2023/2225/oj
- 12 CFR 1002.9 (Regulation B, adverse action notices):
  https://www.ecfr.gov/current/title-12/chapter-X/part-1002/section-1002.9
- Colorado SB 26-189, C.R.S. 6-1-1701(8)(b)(I)(B): https://leg.colorado.gov/bills/sb26-189

*Indicator numbers are this course's: this lesson teaches IV.B.3.*
