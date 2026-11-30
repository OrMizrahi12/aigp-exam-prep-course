# Lesson 4.2 · Transparency, choice, lawful basis and purpose limitation

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Privacy law treats every use of personal data as needing its own reasons. Put four questions to any use,
and put them again whenever the data is used for something new.

| Question | What it asks (GDPR) |
|---|---|
| **Purpose** | Why is the data processed? The purpose must be specified, explicit and legitimate at collection, and later uses must stay compatible with it (**purpose limitation**, Art. 5(1)(b)) |
| **Lawful basis** | Which legal ground applies? One of six: consent, contract, legal obligation, vital interests, public task, legitimate interests (Art. 6(1)). None outranks the others |
| **Transparency** | Were people told? At collection: the purpose, the basis and any legitimate interest relied on (Art. 13). Before a new purpose: information about it first (Arts. 13(3), 14(4)). Data from another source: within a reasonable period, at the latest one month; if that is impossible or disproportionate, public information and other measures instead (Art. 14(3), 14(5)(b)) |
| **Choice** | What can the person do? Under consent, withdraw at any time, as easily as they gave it (Art. 7(3)). Under legitimate interests or a public task, object: the controller stops unless it shows compelling grounds (Art. 21(1)); an objection to direct marketing is absolute (Art. 21(3)) |

**Legitimate interests** takes a three-step test, assessed and written down before the processing: (1) a legitimate
interest, lawful, clearly stated and real; (2) a need to process this data for it, with no less intrusive way; (3) a
balance against people's interests and rights, including what they would reasonably expect. As of November 2026, the
European Data Protection Board says this basis can work for developing and deploying AI models when the test is met
(Opinion 28/2024, adopted 17 December 2024), and it adopted the final version of its guidelines on legitimate interests
on 10 November 2026 (Guidelines 1/2024, version 2.0). A proposal to amend the GDPR (the Digital Omnibus) would add an
article on legitimate interests for AI; as of November 2026 it is still before the European Parliament and is not law.

**Elsewhere: notice and choice.** The United States has no general list of lawful bases. Privacy there relies on
telling people how their data is used and letting them choose, and the Federal Trade Commission treats a privacy notice
as a promise: changing data practices for AI training through a quiet, retroactive edit of the terms may be unfair or
deceptive, and the FTC has ordered companies to delete models built from data used against their promises (Everalbum,
2021).

## Two moments in an AI system's life

An AI system meets the four questions twice: in use, when it handles each new person's data, and when its training
data is gathered. These are two different uses, so each needs its own four answers.

**Is a new purpose compatible? (the compatibility test, Art. 6(4)).** Weigh the link between the purposes; the context
and people's reasonable expectations; the nature of the data (special categories weigh heavily); the possible
consequences; and safeguards such as encryption or pseudonymization. No single safeguard and no new notice outweighs
the rest.

## Larkfield Financial (fictional): one applicant's data, three uses

| Question | In use: decide the loan | Training: credit model version 4 (Month 4) | New purpose: price life cover (Month 8) |
|---|---|---|---|
| Purpose | This loan decision | Compatible: the same lending decision, expected by applicants, records pseudonymized before training | Incompatible: a different business, a context nobody expected, bank data that can reveal health, a higher price or no cover |
| Lawful basis | Steps toward the contract the applicant asked for | Legitimate interests, with the three-step test written into the data protection impact assessment | None found |
| Transparency | The application's privacy notice | Told in the privacy notice | A notice could not cure it |
| Choice | The applicant chooses whether to connect their bank account | Objections honored | No say given |

**Why not consent for training?** An applicant cannot freely refuse consent to the lender that is deciding their loan,
and every withdrawal would leave a hole in the training set. The pricing proposal was turned away at intake; the Data
Protection Officer's rule: data collected to run a loan is not data collected for whatever comes next.

## The exam angle and the trap

Questions on this indicator hide the drift inside a sensible request: the data is already held, the model would help,
the notice can be updated. The wrong options rest on three beliefs:

| Wrong belief | Why it fails |
|---|---|
| Data held lawfully is free for any use | Lawful for one purpose says nothing about a new one: test compatibility |
| A notice can stand in for a lawful basis | A notice tells people what you do; the lawful basis is a separate ground |
| Consent is always the safest basis | One basis of six; fragile (it can be withdrawn) and often not freely given |

The keyed answer assesses the new purpose (compatibility and a lawful basis) before any data is used; notice and
training follow.

## Key terms

- **Purpose limitation**: personal data is collected for specified, explicit and legitimate purposes and not further
  used in a way incompatible with them.
- **Lawful basis**: one of the legal grounds a privacy law accepts for processing personal data, such as consent, a
  contract, a legal obligation or legitimate interests; processing without one is unlawful.
- **Legitimate interests**: a GDPR lawful basis that needs a real interest, a real need for the data, and a balance
  with people's rights and reasonable expectations; people may object to it.
- **Notice and choice**: the approach, typical of US law, of telling people how their data is used and letting them
  choose; the notice becomes a promise regulators enforce.

## Questions (original, exam-style, written for this course)

**1. (the opening question)** An EU mobile phone company keeps transcripts of its customer-support calls to resolve
complaints, and its privacy notice says so. Its data scientists now want to train a model on two years of transcripts
to predict which customers will cancel, so the sales team can call them with retention offers. They argue the
transcripts are already held lawfully. What should the privacy team do FIRST?

- A. Ask every customer in the transcripts for consent before any training begins
- B. Assess whether the new purpose is compatible and identify a lawful basis for it
- C. Allow the training, since the transcripts are already held lawfully for complaints
- D. Add the new use to the privacy notice, then start training once it is published

**Answer: B.**
- A: Consent tempts because it feels like the safest basis, but it is one of six lawful bases with no ranking among
  them, and choosing a basis comes after deciding whether the new purpose is compatible. Consent asked of customers who
  depend on the service may not be freely given either.
- B: Correct. Reusing data for a new purpose starts with the compatibility test (the link between purposes, the context
  and people's expectations, the nature of the data, the consequences, the safeguards) and a lawful basis for the new
  use. Notice to customers and any training follow from that assessment.
- C: Holding data lawfully for complaint handling settles nothing about a different purpose. Predicting cancellations
  for sales offers is a new use, and treating it as already covered is exactly the drift that purpose limitation
  forbids.
- D: Transparency is a separate duty: people must be told before their data is used for a new purpose, but a notice
  neither makes the use compatible nor supplies a lawful basis. Publishing and then training skips the assessment.

**2. (pause and answer)** In Month 8, a product team at Larkfield Financial proposes pricing a new life and income-cover
product with customers' loan records and the bank transactions gathered through open banking for their loan
applications. The data is held lawfully for credit decisions, and the team offers to replace names with codes before
modeling. Which response by the AI governance lead is BEST?

- A. Approve it, since the records are already held lawfully for credit decisions
- B. Approve it once the privacy notice has told customers about the pricing use
- C. Treat it as a new purpose and test compatibility before using customer data
- D. Approve it provided that names are replaced with codes before any modeling

**Answer: C.**
- A: Holding the data lawfully for credit decisions covers credit decisions. Pricing insurance is a different purpose,
  so it needs its own compatibility test and lawful basis; approving it on the strength of the original collection is
  purpose drift.
- B: Customers must be told before their data is used for a new purpose, but a notice does not make an incompatible
  purpose compatible. People who applied for a loan did not expect their bank data to price life cover, and a later
  notice does not change that.
- C: Correct. Every new purpose goes back to intake and through the compatibility test: the link to credit decisions is
  weak, the context and expectations differ, bank transactions can reveal health, and the consequences (a higher price
  or no cover) are real. No customer data is used until the test is passed and a lawful basis found.
- D: Replacing names with codes is a safeguard the compatibility test does weigh, and it lowers risk, but it cannot
  turn an unexpected purpose into an expected one. Coded data is still personal data, and the pricing still falls on
  the same customers.

**3.** An online retailer in the EU relies on legitimate interests under the GDPR to use its customers' purchase records
to train a demand-forecasting model. One customer objects to this use of their data, giving reasons tied to their own
situation. What must the retailer do?

- A. Continue, because the right to object applies only to processing based on consent
- B. Delete the whole trained model at once, because one objection makes training unlawful
- C. Continue without review, because objections only count against direct marketing
- D. Stop using that customer's data unless it shows compelling grounds overriding theirs

**Answer: D.**
- A: This confuses two kinds of choice. Under consent, a person withdraws; the right to object is the choice that
  applies to processing based on legitimate interests or a public task (GDPR Art. 21(1)).
- B: An extreme response. The objection stops further processing of this person's data unless compelling grounds exist;
  it does not make the earlier processing unlawful, and it does not by itself require the whole model to be deleted.
- C: Direct marketing is the case where an objection is absolute (Art. 21(3)). Outside it, the objection still applies
  to processing based on legitimate interests; it is weighed against compelling grounds, never ignored.
- D: Correct. Under Art. 21(1), after an objection the controller may no longer process that person's data on
  legitimate interests unless it demonstrates compelling legitimate grounds that override the person's interests,
  rights and freedoms, or needs the data for legal claims.

## Primary sources (links only)

- GDPR, Regulation (EU) 2016/679: Arts. 4(11), 5(1)(a)–(b), 6(1), 6(4), 7, 13, 14, 21; recital 50:
  http://data.europa.eu/eli/reg/2016/679/oj
- EDPB, Opinion 28/2024 on certain data protection aspects related to the processing of personal data in the context of
  AI models (17 December 2024):
  https://www.edpb.europa.eu/our-work-tools/our-documents/opinion-board-art-64/opinion-282024-certain-data-protection-aspects_en
- EDPB, Guidelines 1/2024 on processing of personal data based on Article 6(1)(f) GDPR, version 2.0 (10 November 2026):
  https://www.edpb.europa.eu/documents/guideline/guidelines-12024-on-processing-of-personal-data-based-on-article-61f-gdpr_en
- Digital Omnibus proposal, procedure 2025/0360(COD), Legislative Observatory:
  https://oeil.secure.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD)
- FTC, "AI (and other) Companies: Quietly Changing Your Terms of Service Could Be Unfair or Deceptive" (13 February
  2024): https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2024/02/ai-other-companies-quietly-changing-your-terms-service-could-be-unfair-or-deceptive
- FTC, Everalbum settlement (May 2021):
  https://www.ftc.gov/news-events/news/press-releases/2021/05/ftc-finalizes-settlement-photo-app-developer-related-misuse-facial-recognition-technology

*Indicator numbers are this course's. Larkfield Financial and its people are fictional.*
