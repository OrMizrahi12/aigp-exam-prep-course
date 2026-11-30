# Lesson 4.3 · Data minimization and privacy by design

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Three privacy rules decide how much personal data an AI system may hold, and for how long. The purpose
is the yardstick for all three: a field stays only if the purpose needs it, and a hunch that it might help the model
someday does not count.

| Rule | What it requires | Where it is written |
|---|---|---|
| **Data minimization** | Personal data adequate, relevant and limited to what is necessary for the purpose | GDPR Art. 5(1)(c) |
| **Storage limitation** | Data that identifies people kept no longer than the purpose needs (longer only for archiving, research or statistics with safeguards; a legal duty to keep sets its own period) | GDPR Art. 5(1)(e) |
| **Privacy by design and by default** | Protections built in when the system's means are decided and kept while it runs; by default only the data each purpose needs, in the amount collected, the extent of use, the storage period and who can see it | GDPR Art. 25(1)–(2) |

**Beyond the EU, as of November 2026.** South Korea's Personal Information Protection Act also requires collecting
only the minimum the purpose needs, and puts the burden of proving it on the company (Arts. 3(1), 16(1)). Breaking a
GDPR principle (Art. 5) sits in the higher fine tier (up to EUR 20 million or 4% of worldwide turnover); breaking the
Art. 25 duty sits in the lower one (up to EUR 10 million or 2%) (Art. 83(4)–(5)).

## Less data, at every stage

An AI system meets the rules at every stage of its life. Larkfield Financial (fictional) made one decision at each
stage of its credit model, version 4.

| Stage | The question | Larkfield's credit model |
|---|---|---|
| **Design** | What is the purpose, and what will the defaults be? | Month 4: the Data Protection Officer asked to reduce the date of birth to an "18 or over" flag. Data science and model validation pushed back: fairness testing compares older and younger applicants. The AI Governance Committee kept the date of birth for two named uses (the age check and fairness testing), stored apart, never a model input, and recorded the trade-off in the impact assessment. Necessary for the purpose includes testing for fairness |
| **Data** | What do we collect? | Each of the old model's 41 features had to earn its place; three that added almost nothing were cut, leaving 38. Postcodes are reduced to a region; merchant categories that could reveal health or religion are blocked at ingestion |
| **Build** | What do we strip before training? | Training records are pseudonymized: names and account numbers become codes, and the key sits with another team. Full anonymization was not possible: each loan must be linked to its repayment a year later, and people who ask about their data must be answered. Differential privacy was rejected for this model: noise costs accuracy where data is thin, hardest on the smallest groups the fairness test must see |
| **Deploy** | What does a person get by default? | Bank transactions come in only if the applicant chooses to connect an account |
| **Monitor and Retire** | What do we keep, and for how long? | The identity check deletes selfies and faceprints after 30 days; the customer assistant's chat logs are redacted, then deleted after 90 days. The identity document image is kept five years after the customer relationship ends, because EU anti-money-laundering rules require it, and may not be reused for model training without its own legal basis |

## Five techniques, by what each leaves you holding

| Technique | Still personal data? | How it protects | What it costs | Fits |
|---|---|---|---|---|
| **Anonymization** | No, if truly anonymous | Cuts the link to people for good: nobody can be singled out, records cannot be linked, and nothing can be inferred about a person, by any means reasonably likely to be used | Hard to achieve and prove; a trained model is not anonymous just because it holds no names | Publishing or sharing data or results |
| **Pseudonymization** | Yes, for whoever holds or can reach the key | Codes replace identifiers; the key is kept apart | The GDPR (and Korea's law) still applies in full | Training on records that must still link to people |
| **Synthetic data** | Can be, if real people can still be identified from it | Generated look-alike records with the real data's structure | Can miss rare real patterns; poor for measuring real-world accuracy | Testing software, pipelines and demos |
| **Differential privacy** | The source data, yes | Calibrated noise in data or results, so no one person's presence can be inferred | Accuracy, worst where data is thin and for small groups | Statistics and models released to many people |
| **Federated learning** | Yes, where it sits | Training happens where the data sits; only model updates travel | Many sites to coordinate; the updates still need protection | Data that cannot be pooled in one place |

Two points the exam leans on:
- **Pseudonymized is not anonymous.** For the organization that holds the key (Larkfield, for its training records),
  coded data is still personal data, so every rule still applies (GDPR recital 26). Korea's law says the same, and lets
  pseudonymized information be used without consent for statistics, scientific research and public-interest archiving
  (PIPA Arts. 2, 28-2). Since a 2025 Court of Justice judgment (*EDPS v SRB*), whether coded data is personal for a
  recipient that cannot reach the key may depend on that recipient's means; the EDPB's draft anonymisation guidelines
  (8 July 2026, consultation closed 30 October 2026, not final as of November 2026) build on it.
- **A trained model is not automatically anonymous.** The EDPB says a model trained on personal data is anonymous only
  if the chance of extracting personal data from it, directly or by queries, is insignificant (Opinion 28/2024).

**Privacy techniques can cost accuracy.** The NIST AI Risk Management Framework notes that privacy-enhancing
techniques can lose accuracy under conditions such as sparse data, which can affect fairness (section 3.6). That is
why Larkfield chose pseudonymization and access control over added noise for its credit model.

## The exam angle and the trap

Questions on this indicator ask for less data, then offer a safeguard that leaves the data set the same size.

| Wrong pull | Why it fails |
|---|---|
| Pseudonymize, then copy everything | Coded data is still personal data, and every field is still copied |
| Encrypt it, restrict access | Security protects data; it does not reduce what is collected or kept |
| Get consent for the extra fields | Consent is a lawful basis (lesson 4.2); minimization applies whatever the basis |
| Add noise to real records | Differential privacy protects people in results and models; real records stay real |

The keyed answer measures every field against the purpose, collects or copies only what it needs, sets how long it is
kept, and makes the private setting the default.

## Key terms

- **Data minimization:** the rule that personal data must be adequate, relevant and limited to what is necessary for the
  purpose.
- **Storage limitation:** the rule that personal data is kept in a form that identifies people for no longer than the
  purpose needs.
- **Privacy by design:** building privacy protections into a system's design and default settings from the start,
  rather than adding them later.
- **Anonymization:** processing data so that the people it relates to can no longer be identified by any means
  reasonably likely to be used; truly anonymous data falls outside privacy law.
- **Pseudonymization:** replacing direct identifiers with codes so that data cannot be linked to a person without
  additional information kept separately; pseudonymized data is still personal data.
- **Synthetic data:** artificial records generated to resemble the structure and patterns of real data without
  describing real people; personal data if real people can still be identified from it.
- **Differential privacy:** a mathematical technique that adds calibrated noise to data or results so that the presence
  or absence of any one person cannot be reliably inferred.
- **Federated learning:** training a model across many devices or sites that keep their data locally, sharing only
  model updates rather than the data itself.

## The question from the lesson

**Question 1.** An online retailer in Spain plans to train a model that predicts which orders customers will return.
Its data scientists ask for a copy of every customer account record: names, home addresses, birth dates, full purchase
histories and saved payment card details. They argue that more fields can only make the model better. Which step BEST
applies data minimization before training begins?

- A. Replace names and card numbers with codes, then copy every record for training
- B. Agree which fields predicting returns needs, copy only those, set a deletion date
- C. Ask customers for consent to use their full account records for model training
- D. Encrypt the copied records and restrict the training environment to data scientists

**Answer: B.** Correct. Data minimization measures each field against the purpose: only what predicting returns needs
is copied. Setting a deletion date for the training copy adds storage limitation, so the copy is kept no longer than the
purpose needs.
- **A:** Coding the identifiers tempts because pseudonymization is a real safeguard, but every field is still copied,
  so nothing is minimized. The coded records also remain personal data for the retailer, which holds the key.
- **C:** Consent is a lawful basis, a separate question. It cannot make collecting more than the purpose needs
  acceptable: minimization applies whatever the basis, and the extra fields would still be copied.
- **D:** Encryption and access control are security measures. They protect the copied records from outsiders, but they
  leave every unnecessary field in the training copy, so the amount of personal data does not shrink.

## Pause and answer

**Question 2.** In Month 5, while Larkfield Financial builds version 4 of its credit model, its engineers prepare to
test the pipeline that passes applications to the model and produces decline reasons. They ask for a copy of real
applicant records for the test environment, which many developers and contractors can open. The tests check that every
field is handled correctly. Which data source BEST meets data minimization for these tests?

- A. Synthetic applicant records that match the real records' fields, formats and ranges
- B. Real applicant records with names and account numbers replaced by coded identifiers
- C. Real applicant records, encrypted at rest, with access limited to the engineers
- D. Real applicant records with calibrated noise added to the income and debt fields

**Answer: A.** Correct. The tests check how the pipeline handles fields, which needs realistic formats and values but
no real person. Synthetic records generated to match the fields, formats and ranges meet that purpose, so no
applicant's personal data has to enter a widely opened environment.
- **B:** Coded records tempt because pseudonymization lowers risk, but Larkfield holds the key, so they remain personal
  data, and the tests do not need any real applicant at all. They would also sit where many developers and contractors
  can open them.
- **C:** Encryption at rest is a security measure: anyone allowed to decrypt still sees every real applicant. It
  protects the copy without reducing the personal data in it, and the tests need none.
- **D:** Adding noise to two fields changes some values but leaves every other field about a real applicant. Noise is
  the tool for protecting individuals in statistics or a trained model, and this test copy needs no real people at all.

## Sources (primary; links only)

- GDPR, Regulation (EU) 2016/679: Arts. 4(5), 5(1)(c) and (e), 25, 83(4)–(5); recitals 26 and 78 ·
  http://data.europa.eu/eli/reg/2016/679/oj
- EDPB Opinion 28/2024 on AI models (17 December 2024) ·
  https://www.edpb.europa.eu/our-work-tools/our-documents/opinion-board-art-64/opinion-282024-certain-data-protection-aspects_en
- EDPB news, 8 July 2026: guidelines on anonymisation (consultation version) ·
  https://www.edpb.europa.eu/news/edpb-sheds-light-on-anonymisation-and-web-scraping-for-generative-ai-and-adopts-final-version_en
- Directive (EU) 2015/849 (anti-money-laundering), Art. 40(1): records kept five years after the business relationship
  ends · http://data.europa.eu/eli/dir/2015/849/oj
- South Korea, Personal Information Protection Act (official English translation, Act No. 21445): Arts. 2, 3, 16,
  28-2, 58-2 · https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=75275
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), section 3.6 Privacy-Enhanced ·
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. This lesson covers II.A.2.*
