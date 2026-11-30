# Lesson 6.6 · High-risk requirements, part 1: risk management, data governance, documentation, records

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The EU AI Act's requirements for high-risk AI systems sit in Chapter III, Section 2 (Articles 8 to 15).
They are the **provider's** duties, because the provider designs the system (Art. 16(a)). Article 8 sets the frame:
each requirement is met with the system's **intended purpose** in mind and against the **generally acknowledged state
of the art**, so the bar rises as the field moves. Think of them as a compliance file. This lesson fills its first four
folders; lesson 6.7 covers the rest (transparency and instructions for use, human oversight, accuracy, robustness and
cybersecurity, quality management).

**When (as of November 2026).** The requirements apply from **2 December 2027** to systems listed in Annex III (credit
scoring, hiring and the other listed uses) and from **2 August 2028** to AI in products under Annex I. The AI Omnibus,
Regulation (EU) 2026/1744, moved them from the original dates, 2 August 2026 and 2 August 2027, which older material
still shows. Larkfield's story is set after these dates.

**How a provider shows it complies.** Following a **harmonized standard** whose reference is published in the Official
Journal gives a presumption of conformity with the requirements it covers (Art. 40). Use is voluntary. As of November
2026, the Commission has asked the European standards bodies (CEN and CENELEC, committee JTC 21) for standards in ten
areas; the ones for risk management, data, record keeping and the other Section 2 requirements are still being drafted.
The only AI Act harmonized standard cited so far is EN 18286 on quality management (lesson 6.7).

## The file: four folders

| Folder | What the provider must build | What proves it | At Larkfield Financial (fictional), credit model v4 |
|---|---|---|---|
| **1 · Risk management system** (Art. 9) | A documented, continuous, iterative process run across the whole life cycle and reviewed regularly: identify known and reasonably foreseeable risks to health, safety and fundamental rights; estimate them under intended use and reasonably foreseeable misuse; evaluate new risks from post-market monitoring data; adopt measures in order (design them out, control what remains, inform and train deployers) | Testing against metrics and probabilistic thresholds set in advance, before release at the latest; residual risk judged acceptable; attention to people under 18 and other vulnerable groups | The risk register (R-01: unfair declines for older applicants, 4×5 cut to 2×5). Foreseeable misuse: using the score to price insurance, which the model card rules out. As a bank, Larkfield may run this inside the risk process financial law already requires (Art. 9(10)) |
| **2 · Data and data governance** (Art. 10) | Governance of training, validation and test data: design choices; collection and origin, and the original purpose of personal data; preparation (labeling, cleaning); assumptions about what the data measures; availability and suitability; bias examined, especially where outputs feed future inputs, then detected, prevented and corrected; gaps identified | Data that is relevant, sufficiently representative and, to the best extent possible, free of errors and complete; fitted to the setting of use | Repayment outcomes exist only for approved applicants (a loop from outputs back into inputs). Each region's variant trains on its own market's data. Fairness tests use age and sex, which are not special categories under the GDPR |
| **3 · Technical documentation** (Art. 11, Annex IV) | Drawn up **before** the system is placed on the market or put into service, kept up to date, clear enough for authorities and notified bodies to assess. Annex IV minimum: general description (purpose, version), development and design choices with their reasons and trade-offs, data sheets, human oversight measures, pre-determined changes, validation and test reports (dated and signed) with their metrics, cybersecurity, the risk management system, changes over the life cycle, standards applied, the declaration of conformity, the post-market monitoring plan | Kept for 10 years after placing on the market (Art. 18). SMEs (start-ups included) may use a simplified Commission form, and since the Omnibus so may small mid-caps; notified bodies must accept it | The model card summarizes the file; the full file was finished before the Month 7 release gate. A financial institution keeps it with its financial-services documentation (Art. 18(3)). The change plan describes recalibrations within set bounds, so v4.1 in Month 16 needs no new conformity assessment (lesson 6.8) |
| **4 · Record-keeping** (Art. 12) | The system itself must technically allow automatic logging of events over its lifetime, to trace situations that may present a risk or a substantial modification, support post-market monitoring, and let deployers monitor operation | Logs kept by whoever controls them, at least six months unless other law says otherwise: the provider (Art. 19) and the deployer (Art. 26(6)) | Larkfield keeps them as provider and as deployer, with its financial records (Art. 19(2)). Each score's log holds the time, model version, inputs, result and reasons, which is how the applications misread in Month 9 were found and decided again |

**Bias detection with sensitive data (Art. 4a, since 27 July 2026).** A provider of a high-risk system may process
special categories of personal data (such as ethnic origin or health) for bias detection and correction only when all
of these hold: it cannot be done effectively with other data, synthetic or anonymized data included; technical limits
on re-use, state-of-the-art security and pseudonymization; strict, documented access; no transfer to or access by
other parties; deletion once the bias is corrected or the retention period ends, whichever comes first; and the reasons
recorded in the record of processing. Article 4a replaced old Article 10(5) and now also covers deployers of high-risk
systems and providers and deployers of other AI systems, without making such testing compulsory.

**The file across the life cycle (Larkfield, version 4).** Risk and data folders open at Design and Data (Month 4);
the test report is signed at Test (Month 6), when older applicants were approved at 76 percent of younger applicants'
rate, under Larkfield's 80 percent trigger, and the release was held until the fix brought it to 88 percent; the full
file is complete at Release (Month 7); logging runs from the first score; in Month 10, drift reopens the risk folder
and sends the model back to the Data stage.

## The traps

1. **Risk management done once.** A signed assessment at launch is the start of the process; it runs for the whole
   life cycle and takes in post-market data.
2. **Perfect data.** The test is relevant, sufficiently representative and, to the best extent possible, free of
   errors and complete.
3. **Documentation late, or confused with logs.** Technical documentation is drawn up before release and describes
   the system; logs record what the system did, event by event.
4. **A standard assumed to exist.** As of November 2026, harmonized standards for these four requirements are still
   being drafted; a harmonized standard is voluntary and gives a presumption of conformity only once cited.

## Key terms

- **Risk management system**: under the EU AI Act, a continuous, documented process run throughout a high-risk
  system's life cycle to identify, evaluate and reduce its foreseeable risks.
- **Data governance**: the policies, roles and controls that ensure data is lawfully obtained, of suitable quality, fit
  for its purpose, documented and protected throughout its use.
- **Technical documentation**: the documents a provider draws up before a high-risk system is placed on the market to
  show how it meets the requirements, kept up to date.
- **Record-keeping**: under the EU AI Act, a high-risk system's built-in ability to record events (logs) automatically
  over its lifetime, so that its functioning can be traced and monitored.
- **Harmonized standard**: a European standard adopted at the Commission's request whose reference is published in the
  Official Journal; following it gives a presumption of conformity with the requirements it covers.

## The question from the lesson

**A software company in Spain provides a high-risk AI system that ranks job applicants. Before launch, its team scored
every risk, signed the risk assessment and filed it. Six months later, deployers report that the ranking marks down
applicants over 50. Nobody reopens the file. Under the EU AI Act, which statement BEST describes the company's
position?**

- A. It complies, because its risk assessment was completed and signed before launch. *Wrong.* A signed assessment
  shows only that the process began; Article 9 makes risk management continuous across the life cycle, so a file
  closed at launch falls short once new evidence arrives.
- B. It complies, because risks that appear in use are for its deployers to manage. *Wrong.* Deployers have their own
  duties, but the provider must evaluate risks arising from post-market monitoring data, including what deployers
  report (Art. 9(2)(c)).
- C. It falls short, because its risk management must go on and use post-market data. **Correct.** The risk management
  system is maintained across the whole life cycle and takes in risks found through post-market monitoring; the
  reports should reopen the file and its measures.
- D. It falls short, because a notified body had to approve its risk assessment. *Wrong.* For an employment system
  (Annex III, point 4) conformity is assessed by internal control, with no notified body (Art. 43(2)); the gap is that
  the process stopped.

## Pause and answer

**1. Larkfield's data science team wants to test the credit model for bias against applicants of different ethnic
origins. Larkfield does not collect ethnicity in the EU, so the test would need this special-category data. Which
condition MUST be met under the EU AI Act before this processing?**

- A. Each applicant gives explicit consent to the use of their ethnicity data. *Wrong.* Consent is one GDPR route, but
  Article 4a is the Act's own exceptional basis, with its own conditions; individual consent is not among them.
- B. No other data, including synthetic or anonymized data, can detect the bias. **Correct.** Article 4a(1)(a) allows
  the processing only where bias detection and correction cannot be done effectively with other data; the other
  conditions must hold as well.
- C. An outside auditor receives the data so that the bias test is independent. *Wrong.* Article 4a(1)(d): the data may
  not be transmitted, transferred or otherwise accessed by other parties.
- D. The data is kept for the model's lifetime so later versions can be retested. *Wrong.* Article 4a(1)(e): the data
  is deleted once the bias is corrected or at the end of its retention period, whichever comes first.

**2. A company in Poland provides a high-risk AI system that grades students' exams. A school authority uses it. After
complaints about last spring's grades, the authority asks which model version and which inputs produced each grade.
Which requirement MOST directly makes that answer possible?**

- A. Technical documentation describing the system's design and training data. *Wrong.* It describes how the system
  was designed, built and tested, not what happened in each run.
- B. Data governance practices applied to the training and test data sets. *Wrong.* They govern the data sets used to
  build and test the model, not each new input in use.
- C. A risk management system that is reviewed across the life cycle. *Wrong.* It is the process for finding and
  reducing risks; it may use logs as evidence but does not record events itself.
- D. Automatic logging of events over the whole lifetime of the system. **Correct.** Article 12 requires the system to
  log events automatically so its functioning can be traced; logs tie each output to the version and inputs behind it.

## Sources (read the originals; nothing here is copied from them)

- Regulation (EU) 2024/1689 (EU AI Act), Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj
  (Arts. 8–12, 16, 18, 19, 26(6), 40, 43, 113; Annexes III and IV)
- Consolidated version of 27 July 2026, including the Omnibus (a reading aid with no legal effect):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Regulation (EU) 2026/1744 (AI Omnibus), Official Journal text: http://data.europa.eu/eli/reg/2026/1744/oj
  (Art. 4a; Arts. 10 and 11 as amended; new dates in Art. 113)
- European Commission, AI Act standardisation (page updated 25 November 2026):
  https://digital-strategy.ec.europa.eu/en/policies/ai-act-standardisation

*Indicator numbers are this course's. This lesson: II.C.2.*
