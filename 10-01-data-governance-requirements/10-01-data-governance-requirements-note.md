# Lesson 10.1 · Data governance: the right to use data, and whether it is fit for purpose

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** Section 10 opens: still Domain III, now the Data, Build and Test stages. This lesson sits at the
Data stage, in the developer's seat: the team is choosing what a model will learn from.

**The idea.** Data governance makes sure the data a model trains on is lawfully obtained, fit for its purpose and
documented. For each candidate data set that means two tests, **in order**: first the right to use, then fitness for
purpose. The order matters because measuring data means processing it: a trial run on data you may not use is
already a use you cannot defend. Every decision, a rejection included, is then written down.

## The data gate

| Station | The question | What to check |
|---|---|---|
| **Source** | Who collected it, from whom, and why? | Where the data came from and the purpose it was originally collected for; that purpose travels with the data |
| **1 Right to use** | May we use it for this purpose? | A lawful basis for the new use, and whether training is compatible with the original purpose · license and contract terms (do they allow training at all?) · special-category data, collected or revealed by inference, and fields that can stand in for it (proxies). **Publicly available data faces every one of these questions** |
| **2 Fit for purpose** | Is it good enough for this model's job and these people? | **Quality**: accurate, complete values · **Quantity**: enough records for every group the model will score · **Integrity**: whole and consistent since its source · **Representativeness**: records that look like the people the model will score, in the setting where it will run |
| **Record** | What was decided, and why? | Accepted, accepted with conditions, or rejected; the reasons, the conditions, who decided and when. Validators, auditors and regulators check this record later; a rejection on record stops the same data being bought again without new evidence |

**What the laws and frameworks say.**
- **EU AI Act** (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744). For a high-risk system, the
  provider's data governance covers the design choices, how the data was collected and where it came from, and for
  personal data the original purpose of collection; preparation; the assumptions about what the data measures;
  availability, quantity and suitability; bias; and gaps (Art. 10(2)). Training, validation and test data must be
  relevant, sufficiently representative and, to the best extent possible, free of errors and complete for the intended
  purpose (Art. 10(3)), and reflect the setting where the system will be used (Art. 10(4)). The technical documentation
  includes, where relevant, datasheets on the training data: provenance, scope, how the data was obtained and selected,
  labeling and cleaning (Annex IV point 2(d)). As of November 2026, these rules apply to credit scoring (Annex III
  point 5(b)) from 2 December 2027 (Art. 113, as amended). Lesson 6.6 teaches Art. 10.
- **GDPR.** Purpose limitation and the compatibility test for a new use (Arts. 5(1)(b), 6(4)), a lawful basis
  (Art. 6(1)), information to people whose data you did not collect from them, within a month at the latest
  (Art. 14(3)), accuracy (Art. 5(1)(d)), and the extra conditions for special-category data, including data revealed by
  inference (Art. 9). Personal data published online is still personal data. The European Data Protection Board adds
  that unlawful processing in a model's development can affect the lawfulness of its later use, judged case by case
  (Opinion 28/2024). Lessons 4.2, 4.3 and 4.6 teach these rules.
- **EU consumer credit.** For creditworthiness assessment, the Consumer Credit Directive (EU) 2023/2225 limits the
  information to what is relevant and accurate about income, expenses and other financial and economic circumstances,
  excludes special-category data, and says social networks are not an external source (Art. 18(3)); as of November
  2026 it applies from 20 November 2026.
- **South Korea.** The Personal Information Protection Act keeps personal information to the purposes it was collected
  for and requires it to be accurate, complete and up to date for them (Art. 3(2)–(3)).
- **NIST AI Risk Management Framework.** Document data collection and selection, including availability,
  representativeness and suitability (MAP 2.3), and map the legal risks of third-party data, including infringement of
  others' rights (MAP 4.1).
- **ISO/IEC 42001** has a group of controls on data for AI systems (Annex A, A.7); the standard is paid and its wording
  is not reproduced here.

## Larkfield Financial (fictional): credit model version 4, Month 4

| Candidate | Right to use | Fit for purpose | Decision on record |
|---|---|---|---|
| **Two newer years of Larkfield's own loan records** | Collected to decide each loan; training the next version of the same lending decision is a use applicants can expect, so the purpose is compatible; basis: legitimate interests, applicants told, objections honored (Lesson 4.2) | Larkfield's own EU applicants for the EU variant; two limits: outcomes exist only for approved applicants, and older and self-employed applicants are thin groups the fairness tests must still reach | Accepted, with both limits on record |
| **A data broker's phone-payment histories** (offered for applicants with thin credit files) | The broker cannot show where each record came from, what the people were told, or that its license covers training a credit model | Not assessed: data you may not use is not worth measuring | Rejected, with the reasons on record |
| **Open-banking transactions already held** (12 months, from applicants who chose to connect an account) | Training the next version of the same lending decision passed the compatibility test, basis legitimate interests as for the loan records; accepted on one condition: transactions can reveal health, religion or union membership, so the blocklist removes those merchant categories first | Coverage gap: connecting is off by default and only some applicants do it, so the model must score everyone without bank data | Accepted, with the blocklist and the gap on record |

**The decision.** Reject the broker's data outright: rights nobody can show make data unusable however well it
predicts, so its fitness never gets a hearing. Lesson 10.2 follows one record from its source to the model (lineage
and provenance); Lesson 10.7 assembles the full data sheet.

## The exam angle: three traps

A stem usually hides the data question inside a request that sounds reasonable.

1. **Lawful, but unfit.** The data is held lawfully, so the team treats it as cleared, yet it does not represent the
   people or the setting the model will serve. A sound lawful basis says nothing about quality or representativeness.
2. **Fit, but not lawfully reusable.** The data predicts well, so the team wants it, yet its right to use cannot be
   shown (origin, purpose, notice, license). Accuracy never cures a missing right.
3. **Publicly available taken to mean free to use.** "Anyone can read it" is not a lawful basis. Published personal
   data still needs a basis, a purpose compatible with why it was published, notice to the people it is about, and
   respect for the site's terms.

A FIRST qualifier in a data question usually points to the right-to-use check; a MAIN or MOST qualifier asks which
single defect, rights or fitness, decides the case.

## Key terms

- **Data governance**: the policies, roles and controls that ensure data is lawfully obtained, of suitable quality,
  fit for its purpose, documented and protected throughout its use.
- **Right to use (data)**: an organization's lawful and contractual permission to use a data set for a specific
  purpose, established before the data is used or tested.
- **Fit for purpose (data)**: the condition of data being relevant, representative and of sufficient quality and
  quantity for the specific purpose and population a model will serve.
- **Data integrity**: the condition of data staying complete, consistent and unchanged from its source except through
  recorded, authorized processing.
- **Data sheet**: the record kept for each data set: its source and terms, lawful basis and original purpose, contents,
  checks and their results, known limits, and the decision to use it with its conditions and approver.

## The three questions

### Question 1 (the case at the start)

A rental platform in Spain is building a model that ranks tenant applicants by how likely they are to pay rent on
time. Its data team wants to train it on thousands of reviews that landlords posted about named tenants on a public
online forum, arguing that anyone can read them. The forum's terms of use forbid automated collection of its content.
What should the platform's governance team do FIRST?

- A. Approve the reviews, since information published online is free for anyone to reuse
- B. Train a trial model on the reviews first, to see whether they improve its accuracy
- C. Settle the right to use them: lawful basis, the forum's terms, notice to tenants
- D. Strip the tenants' names first, since reviews without names fall outside privacy law

**Answer: C.**
- A: Publicly available data is still governed data. Reviews about named tenants are personal data under the GDPR
  wherever they were posted, so the platform needs its own lawful basis and must tell the tenants, and here the forum's
  terms forbid the collection outright. Approving on the ground that anyone can read the reviews skips the whole
  right-to-use test.
- B: This is the trap of testing fitness before rights. A trial run already collects and processes the reviews, so it
  needs the same right to use as full training, and a gain in accuracy cannot cure a missing lawful basis or a breach of
  the forum's terms. The qualifier FIRST rules out a step that already uses the data.
- C (correct): The right to use comes first: a lawful basis for this new use, a purpose compatible with why the reviews
  were posted, the forum's terms (which forbid automated collection) and notice to tenants who never gave their data to
  the platform. Only data the platform may use is then judged for fitness, such as whether landlords' reviews are
  accurate enough to score anyone.
- D: Removing names is at best pseudonymization: the reviews' details can still point to the tenants, so the data
  stays personal data under the GDPR. The step also leaves the forum's ban on automated collection untouched, so the
  right to use is still missing.

*The pattern:* "anyone can read them" is the cue for the publicly-available trap; FIRST points to the step every
other option depends on, the right to use.

### Question 2 (pause and answer)

In Month 6, while version 4 of Larkfield's credit model is being tested, Ilse Vermeulen's validation team asks why the
two newer years of Larkfield's own loan records were accepted as training data in Month 4: what was checked about
their rights and their quality, and on what conditions they were accepted. Which record should answer this MOST
directly?

- A. The model card for version 4, which names the data the model was trained on
- B. The data sheet that Larkfield keeps for each data set used in training
- C. The privacy notice that tells applicants their records train the credit models
- D. The data protection impact assessment, which weighs the risks to the applicants

**Answer: B.**
- A: A model card summarizes the model for the people who use it: intended use, performance, limits and a short
  description of the training data. It is drawn up for release, and it does not hold the checks behind accepting each
  data set or the conditions set on it.
- B (correct): The data sheet is the record kept for each data set: source and terms, lawful basis and original
  purpose, the quality, quantity and coverage checks with their results, known limits, the decision, its conditions
  and who approved it. It answers both halves of the question; the EU AI Act's technical documentation asks, where
  relevant, for such datasheets.
- C: A privacy notice tells applicants how their data is used; Larkfield's says their records help develop and test
  the credit models. It informs people but records no assessment of the data's rights, quality or coverage, so it
  cannot show why the records were accepted.
- D: The DPIA tempts, because Larkfield wrote its legitimate-interests test into it. But a DPIA assesses risks to
  applicants' rights and freedoms; it does not record the data set's quality, quantity, integrity and coverage checks
  or the conditions of acceptance, so it answers only part of the question.

*The pattern:* a reviewer asks "why" and "on what conditions" about one data set; MOST directly points to the record
kept for that data set.

### Question 3 (pause and answer)

A water utility in Portugal is training a model to spot customers likely to fall behind on their bills, so that it
can offer payment plans early. It uses five years of its own billing records, held lawfully and named in its privacy
notice for this use. Two years ago it switched from quarterly estimated bills to monthly bills based on smart-meter
readings, and the model will score customers on their monthly bills. What is the MAIN problem with this training
data?

- A. Most records reflect a billing setting that ended, unlike the bills it will score
- B. The lawful basis must be checked again, since billing data is now used for training
- C. Payment records are special-category data, so an Article 9 exception is required
- D. Five years is too little, so older billing records should be added to the set

**Answer: A.**
- A (correct): Data is fit for purpose only if it represents the setting the model will work in. Three of the five
  years describe quarterly estimated bills, a pattern of amounts and timing the model will never see again, so most of
  the training data does not resemble the monthly bills it will score. The review should record the mismatch and plan
  to rely on the recent data or to reweight it.
- B: This treats a fitness problem as a rights problem. The stem says the records are held lawfully and the privacy
  notice names this use, so the right to use is settled; checking it again would leave the real defect, data from a
  setting that no longer exists, untouched.
- C: Billing and payment records are ordinary personal data: they are not among the GDPR's special categories, such
  as health, ethnic origin or religion, so no Article 9 exception is needed. Payment data can sometimes reveal a special
  category by inference, but nothing in this scenario suggests it.
- D: More data does not fix data from the wrong setting. Adding older quarterly records would make the mismatch
  larger; quantity matters once the records represent the bills the model will score.

*The pattern:* lawful data can still be unfit; the cue is a change in how the data is produced while the model will
score only the new kind.

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689: http://data.europa.eu/eli/reg/2024/1689/oj · amending Regulation (EU)
  2026/1744: http://data.europa.eu/eli/reg/2026/1744/oj (Arts. 10, 113; Annex III point 5(b); Annex IV point 2(d))
- GDPR, Regulation (EU) 2016/679: http://data.europa.eu/eli/reg/2016/679/oj (Arts. 5, 6, 9, 14)
- Consumer Credit Directive (EU) 2023/2225: http://data.europa.eu/eli/dir/2023/2225/oj (Art. 18)
- EDPB Opinion 28/2024 on AI models:
  https://www.edpb.europa.eu/our-work-tools/our-documents/opinion-board-art-64/opinion-282024-certain-data-protection-aspects_en
- Korea, Personal Information Protection Act (official English translation):
  https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=75275 (Art. 3)
- NIST AI 100-1, AI Risk Management Framework 1.0: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf (Table 2,
  MAP 2.3 and MAP 4.1, p. 27)
- ISO/IEC 42001:2023 catalogue page: https://www.iso.org/standard/42001

*Indicator numbers are this course's. Larkfield Financial and the other organizations in this note are fictional.*
