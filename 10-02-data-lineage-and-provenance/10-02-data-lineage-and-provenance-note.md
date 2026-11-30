# Lesson 10.2 · Data lineage and provenance

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Data stage, in the developer's seat: the team that builds the model is preparing what it will
learn from.

**The idea.** Every data set raises two questions, and governance keeps one record for each. **Provenance** answers
*where did it come from?* **Lineage** answers *what has happened to it since?* Provenance is written once, at the
source, and travels with every copy; lineage changes every time the pipeline runs, so the pipeline should capture it
itself.

## Two records, side by side

| | Data provenance | Data lineage |
|---|---|---|
| The question it answers | Where did the data come from, and may we use it? | What happened to the data, and where did it go? |
| What it holds | The source and supplier, from whom, how and when it was collected, the rights and conditions attached (license, contract, consent, original purpose) | Every move, join and transformation, the code version and date of each run, the training sets it entered and the model versions and outputs that used it |
| When it is written | Once, when the data is acquired, and kept with every copy | Every time the pipeline runs, ideally by the pipeline itself |
| Who keeps it | Whoever acquires the data, under the organization's data acquisition rules | The owner of the pipeline, under the data governance policy |
| What it protects against | An unlawful source; data used beyond its terms; an access request nobody can answer about where data came from | A broken transformation; an erasure nobody can trace; a join that quietly drops a group and skews the data; an audit question about which models used which data |

**Quick check.** An auditor asks which license allows a data set to train a model. That is provenance: the license
comes with the source, while lineage shows where the data went next.

## One record at Larkfield Financial (fictional): credit model version 4, Month 5

One application from Ireland, followed from source to model.

| Step | What happens | Which record |
|---|---|---|
| **1 Source** | Three sources: the applicant's form; a credit bureau's file; 12 months of bank transactions through an open-banking aggregator, present only because the applicant chose to connect an account | Provenance: each source's supplier, date and terms, under the data acquisition standard |
| **2 Ingest** | Merchant categories that can reveal health, religion, political or trade-union activity are blocked; the postcode is cut to a region | Lineage from here on |
| **3 Join** | The aggregator's categories sort each payment (salary or irregular income); the three sources are joined into one row | Lineage |
| **4 Transform** | Data engineering replaces names and account numbers with codes and keeps the key away from data science; the row becomes model input features, income stability among them | Lineage |
| **5 Training set** | The row joins version 4's training set | Lineage |
| **6 Model** | Version 4 trains on the set | Lineage: each step logged with its code version, date and run |

**What each record protects against, at Larkfield.** Provenance is where the data broker of Lesson 10.1 failed: it
could not show where its records came from or that its license covered training. Lineage is what, in Month 9, leads
from a jump in declines back to one field, when the aggregator changes its transaction categories and salaries are
sorted as irregular income (the cause is the aggregator's change, not the model; Lessons 11.4 and 11.5). Lineage also
traces an erasure to every training set and model version that holds the record.

**Who keeps them.** Kasimir Novák, the technology chief, owns the data governance policy, so the pipeline writes
lineage from the source through the training set to the model version. Provenance is written by whoever acquires the
data, under the data acquisition standard.

**The decision.** Every training set carries its sources' terms forward. Lineage shows a set's path, but only
provenance shows that the set may be used, and a set that loses its terms cannot prove it.

## What the laws and frameworks say

- **EU AI Act, high-risk systems.** Training, validation and test data are subject to data governance covering data
  collection processes and the **origin** of the data, and for personal data the original purpose of collection
  (Art. 10(2)(b)), and the data-preparation operations such as annotation, labeling, cleaning, updating, enrichment and
  aggregation (Art. 10(2)(c)). The technical documentation includes data sheets with information about the data's
  **provenance**, scope and main characteristics, how it was obtained and selected, labeling and cleaning
  (Annex IV point 2(d)). As of November 2026, these rules apply to credit-scoring systems (Annex III point 5(b)) from
  2 December 2027 (Art. 113(c) as amended by Regulation (EU) 2026/1744; the older date of 2 August 2026 is
  superseded). Larkfield's story is set after that date. Lesson 6.6 teaches Article 10.
- **GDPR.** The controller must be able to demonstrate compliance (Art. 5(2)). When data was not obtained from the
  person, they are told its source (Art. 14(2)(f)) and can ask for any available information about it (Art. 15(1)(g)).
  An erasure must be communicated to each recipient the data was disclosed to, unless that proves impossible or
  involves disproportionate effort (Arts. 17, 19). The record of processing describes purposes, categories and
  recipients (Art. 30(1)), at a level that does not trace one person's rows. Lessons 4.2 and 4.5 teach these duties.
- **NIST AI Risk Management Framework.** Maintaining the provenance of training data, and being able to attribute a
  system's decisions to subsets of its training data, supports transparency and accountability (section 3.4). MAP 4.1
  asks that legal risks of the system's components, including third-party data, and the risk of infringing others'
  rights be mapped and documented.
- **United States.** The Federal Trade Commission has ordered companies to delete models and algorithms built on
  improperly obtained data; in the Everalbum case (2021) the order covered models developed using users' photos.
- **Words to watch.** Some sources use "provenance" broadly, for the whole history of a piece of data, the steps
  included (the W3C PROV model, for example). This course keeps the two apart: provenance for origin and terms,
  lineage for the path. When a question turns on a source's terms, think provenance; when it turns on where data
  went, think lineage.

## The exam angle

This indicator tends to arrive as a question somebody cannot answer. Three traps repeat:
1. **The terms swapped:** origin and terms called lineage, or the path called provenance.
2. **Path kept, terms lost:** every step logged, while the source's license or consent is not carried forward.
3. **A record that stops at the warehouse:** no trail into the training sets and model versions that used the data.

## Questions from the lesson (original, written for this course)

**Question 1 (the case at the start).** A telecom company in Belgium has trained several models that predict which
customers will leave. A former customer asks the company to erase her personal data. Its engineers find her rows in
the data warehouse, but nobody can say which training sets took in those rows, or which model versions learned from
those sets. Which record would have answered this MOST directly?

- A. A retention schedule setting how long each category of customer data is kept
- B. A provenance record of each data set's source, collection date and usage terms
- C. A lineage record of each copy, join and transformation made from customer data
- D. A record of processing listing purposes, data categories and recipients

**Answer: C.**
- A: A retention schedule says how long each category of data may be kept and when it must go. It records time
  limits, not movements, so it cannot say which training sets or model versions took her rows.
- B: The tempting neighbor. Provenance records where data came from and on what terms, so it ends where the data
  arrived. The question runs the other way: where her rows went after the warehouse.
- C: Correct. Lineage records data's path through systems, including the joins, copies and transformations that carry
  it into training sets and the model versions trained on them, so the company can follow her rows forward.
- D: The record of processing describes purposes, categories of people and data, and categories of recipients for the
  whole processing. It holds no path for one person's rows into particular training sets or models.

*Pattern:* a request that must be followed forward from a store is a lineage question; the qualifier MOST directly
asks for the record built to show that path.

**Question 2 (pause and answer).** Suppose that in Month 5 an internal auditor at Larkfield Financial reviews the file
behind credit model v4's training set. Every step from ingestion to the training set is logged with its code version
and date, and the quality checks on each feed are on file. For the credit bureau feed, the file records only the
supplier's name. What is the MAIN gap in this file?

- A. A log of each step the feed went through between ingestion and the training set
- B. The terms the bureau supplied the feed under, and whether they cover training
- C. A quality test showing the feed is complete for every group of applicants
- D. The key that maps the feed's coded records back to the named applicants

**Answer: B.**
- A: A step log is lineage, and every step is already logged. The path is complete; what is missing sits at its start.
- B: Correct. The terms under which data was supplied, and whether they allow training, are its provenance. Without
  them the file cannot show that Larkfield may use the feed to train the model.
- C: Completeness for every group is a fitness check, and the quality checks are already on file. Fitness also cannot
  cure data the organization has no right to use.
- D: The key that turns codes back into named applicants is deliberately kept apart from the training data and from
  data science; adding it would weaken the pseudonymization.

*Pattern:* when the steps and checks are on file and something about the source is thin, the gap is provenance (the
second trap).

## Key terms

| Term | Meaning |
|---|---|
| **Data provenance** | The record of data's origin: where and from whom it came, how and when it was collected, and the rights and conditions attached to it |
| **Data lineage** | The record of data's path through a system: where it moved, how it was transformed and combined, and which models and outputs used it |

## Sources (read the originals; nothing here is copied from them)

- Regulation (EU) 2024/1689 (EU AI Act), consolidated version including Regulation (EU) 2026/1744: Art. 10(2)(b)–(c),
  Art. 113(c), Annex III point 5(b), Annex IV point 2(d):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Regulation (EU) 2016/679 (GDPR), Arts. 5(2), 14(2)(f), 15(1)(g), 17, 19, 30(1): http://data.europa.eu/eli/reg/2016/679/oj
- NIST AI 100-1, AI Risk Management Framework 1.0, section 3.4 (p. 16) and Table 2, MAP 4.1 (p. 27):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Federal Trade Commission, Everalbum final order (May 2021):
  https://www.ftc.gov/news-events/news/press-releases/2021/05/ftc-finalizes-settlement-photo-app-developer-related-misuse-facial-recognition-technology
  Federal Register: 86 FR 6888 (25 January 2021, the order as proposed, Part III) and 87 FR 51273, at 51279 (the FTC
  citing the final order of 6 May 2021): https://www.govinfo.gov/content/pkg/FR-2021-01-25/pdf/2021-01430.pdf
- W3C, PROV-Overview (Working Group Note, 30 April 2013): https://www.w3.org/TR/prov-overview/

*Indicator numbers are this course's. This lesson covers performance indicator III.B.2.*
