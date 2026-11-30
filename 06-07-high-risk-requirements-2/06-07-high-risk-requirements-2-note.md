# Lesson 6.7 · High-risk requirements, part 2: human oversight, transparency, accuracy and robustness, quality management

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Lesson 6.6 filled the first four folders of a high-risk system's compliance file (risk management, data
governance, technical documentation, record-keeping). This lesson completes it with the last three requirements of
Chapter III, Section 2: **transparency and instructions for use** (Art. 13), **human oversight** (Art. 14) and
**accuracy, robustness and cybersecurity** (Art. 15). All seven are the **provider's** duties (Art. 16(a)). Around
them sits the **quality management system** (Art. 17, a provider obligation under Art. 16(c)): the written procedures
that keep every folder current. For each folder, ask two questions: what must the provider build, and who runs it once
the system is in use?

**When (as of November 2026).** These requirements apply from **2 December 2027** to systems listed in Annex III
(credit scoring, benefits decisions, hiring and the other listed uses) and from **2 August 2028** to AI in products
under Annex I. Regulation (EU) 2026/1744 (the AI Omnibus) moved them from 2 August 2026 and 2 August 2027, which older
material still shows. Larkfield's story is set after these dates.

## The file completes: three folders and the frame

| Folder | What the provider must build | Who runs it in use | At Larkfield Financial (fictional), credit model v4 |
|---|---|---|---|
| **5 · Transparency and instructions for use** (Art. 13) | A system transparent enough for deployers to interpret its output and use it appropriately, shipped with instructions that are concise, complete, correct and clear. Minimum content: provider identity and contact; intended purpose; the levels of accuracy (with metrics), robustness and cybersecurity it was tested to, and what may affect them; foreseeable risks; capabilities that help explain outputs; performance for specific groups; input-data specifications; human oversight measures; pre-determined changes; computing needs, expected lifetime and maintenance; how to collect the logs | The deployer uses the system according to the instructions (Art. 26(1)) and draws on them for its data protection impact assessment (Art. 26(9)) | Written for its own underwriters and credit teams before the Month 7 release: limits (thin credit files, self-employed income), the top reasons behind each score, approval-rate ratios by group (aged 60 and over 0.88, women to men 0.94) |
| **6 · Human oversight** (Art. 14) | A system designed so people can effectively oversee it while in use, with measures built in by the provider or identified by it for the deployer to apply, all fixed before release. The design must let overseers: understand its capacities and limits and watch for anomalies; stay aware of **automation bias**; interpret the output correctly; decide not to use it, or disregard, override or reverse its output; intervene or stop it safely ("stop" button or similar) | The deployer assigns oversight to people with the necessary competence, training and authority, and the support they need (Art. 26(2)) | Applications with a probability of default above 3.5% and up to 8% go to one of 85 underwriters; any automatic decline is reviewed by a person on request; named people can switch to a fallback scorecard at once. As deployer, Larkfield trained the underwriters on automation bias in Month 2 |
| **7 · Accuracy, robustness and cybersecurity** (Art. 15) | Appropriate levels of each, performing consistently throughout the life cycle. Accuracy levels and metrics declared in the instructions for use. Resilience to errors, faults and inconsistencies, including from people or other systems, through technical and organizational measures (backup or fail-safe plans). Systems that keep learning after release built to limit feedback loops. Resistance to attacks: data poisoning, model poisoning, adversarial examples (model evasion), confidentiality attacks, model flaws | The deployer monitors operation on the basis of the instructions and tells the provider what it finds (Art. 26(5); lesson 6.8) | Declared: calibration within 20% in every segment. Month 10: self-employed applicants defaulted at 6.2% against 3.9% predicted, so the model went back to the Data stage. Month 9: an aggregator's category change got salaries counted as irregular income (an error from another system); the fallback scorecard is the fail-safe. Month 6 tests: income gaming and model extraction |
| **The frame · Quality management system** (Art. 17) | Written policies, procedures and instructions covering at least 13 aspects: (a) a compliance strategy, including managing changes; (b) design, design control and verification; (c) development, quality control and assurance; (d) examination, testing and validation, and how often; (e) technical specifications and standards; (f) data management; (g) the risk management system; (h) post-market monitoring; (i) serious-incident reporting; (j) communication with authorities and others; (k) record-keeping; (l) resource management, security of supply included; (m) an accountability framework. Proportionate to the provider's size (SMEs and small mid-caps named), with the same rigor (Art. 17(2)). Its documents are kept 10 years (Art. 18(1)(b)) | The provider; it is assessed in the conformity assessment (lesson 6.8) | Larkfield is a bank: its internal governance under EU financial-services law counts as its quality management system, **except** points (g), (h) and (i), which it must still meet under the AI Act (Art. 17(4)). The lesson's recommendation: map all 13 points to the committees (Month 2) and policies (Month 3) where they live |

**Two seats, one oversight.** The exam's favorite trap here: oversight is **designed in by the provider** (Art. 14)
and **carried out by the deployer** (Art. 26(2)). A stem that blames only one side usually misses half the rule. When
one organization holds both seats, as Larkfield does with its credit model, both duties still apply.

**One rule with a fixed number (Art. 14(5)).** For **remote biometric identification** (identifying people without
their active involvement, typically at a distance, against a reference database; Annex III point 1(a)), the deployer
takes no action or decision on an identification until **at least two** people with the necessary competence,
training and authority have separately verified and confirmed it. Law-enforcement, migration, border-control and
asylum uses can be exempted where Union or national law finds the rule disproportionate. **Biometric verification**
(confirming that a person is who they claim to be, one to one) is not a listed high-risk use, so Larkfield's
face-match identity check is outside the rule.

**Harmonized standards (as of November 2026).** The only harmonized standard cited so far under the AI Act is
**EN 18286:2026**, *Artificial intelligence – Quality management system for EU AI Act regulatory purposes*, published
in the Official Journal by Commission Implementing Decision (EU) 2026/2274 (dated 12 October, published 14 October
2026). Following it gives a presumption of conformity with Article 17 for what it covers; it is designed to sit on top
of an existing management system such as ISO/IEC 42001, ISO 9001 or a sector's own. Standards for the other areas the
Commission requested (risk management, data, record keeping, transparency, human oversight, accuracy, robustness,
cybersecurity, conformity assessment) are still being drafted. Also useful: a high-risk system within the Cyber
Resilience Act (Regulation (EU) 2024/2847) that meets its essential requirements is deemed to meet Article 15's
cybersecurity requirement (Art. 42(3), added by the Omnibus).

## The traps

1. **Oversight is the deployer's job alone.** The provider must design it in; the deployer assigns it to trained
   people with authority.
2. **Any reviewer counts.** A person who cannot see reasons, cannot override and agrees with nearly every output is
   automation bias, not oversight.
3. **Accuracy checked once.** It must hold across the life cycle, and its levels and metrics are declared to deployers
   in the instructions.
4. **A bank's governance covers the whole quality system.** For financial institutions it covers most of it; risk
   management, post-market monitoring and serious-incident reporting stay the AI Act's own.

## Key terms

- **Instructions for use**: the information a provider gives deployers about a high-risk system's intended purpose,
  performance, limits, oversight measures and maintenance.
- **Human oversight**: measures that let competent people monitor an AI system while it is in use, understand its
  limits, interpret its output and override, stop or disregard it.
- **Automation bias**: the tendency of people to over-rely on a system's output and to accept it without enough
  scrutiny.
- **Robustness**: a system's ability to keep performing acceptably when inputs or conditions differ from those it was
  trained on, including deliberate attempts to make it fail.
- **Quality management system**: the documented policies, procedures and instructions a provider uses to ensure and
  show that its high-risk systems comply throughout their life cycle.

## The questions, with every option explained

**Opening question. Once the EU AI Act's high-risk rules apply, a regional benefits agency in Belgium uses a provider's
high-risk AI system that recommends whether to grant social benefits. Caseworkers see only the recommendation: no
reasons, no confidence level and no way to enter a different decision. They accept 99% of its recommendations. Under
the EU AI Act, which statement BEST describes the provider's position?**

- A. It has met its duties: overseeing the system in use is the agency's job alone. *Wrong.* The agency must assign
  oversight to competent, trained people with authority (Art. 26(2)), but Article 14 first requires the provider to
  design the system so it can be effectively overseen.
- B. It falls short: its design must let caseworkers interpret and override outputs. **Correct.** Article 14(1) and
  (4)(b)–(d): overseers must be able to interpret the output, stay aware of automation bias and disregard, override or
  reverse it; Article 13(1) asks for operation transparent enough to interpret.
- C. It has met its duties: caseworkers still take every final decision themselves. *Wrong.* A final say counts only
  if the person can understand, question and set aside the output; 99% agreement with no reasons on screen is the
  automation bias the design must counter.
- D. It falls short only if the agency never trained its caseworkers to use the system. *Wrong.* Training is the
  deployer's side; the provider's design duty stands on its own, and no training lets a caseworker override a screen
  that offers no way to.

**Pause and answer 1. Larkfield Financial is the provider of its in-house credit model, a high-risk AI system under
the EU AI Act, and also its deployer. Before the Month 7 release, the data science team drafts the instructions for use
that Larkfield's own underwriters and credit teams will follow. Under the EU AI Act, which information MUST the
instructions contain?**

- A. The model's source code, so the credit team can inspect how each score is made. *Wrong.* Article 13 asks for
  information to interpret and use the output, including what helps explain it, not the source code.
- B. A copy of the full training data set, so underwriters can recheck any score. *Wrong.* The instructions give
  input-data specifications or relevant information about the data sets, where appropriate (Art. 13(3)(b)(vi)), not
  the data itself.
- C. The accuracy levels and metrics it was tested to, and what could lower them. **Correct.** Article 13(3)(b)(ii);
  Article 15(3) requires accuracy levels and metrics to be declared in the instructions.
- D. The results of the fundamental rights impact assessment for Larkfield's own use. *Wrong.* That assessment is the
  deployer's own, made before first use (Art. 27); it draws on the instructions and is not part of them.

**Pause and answer 2. A retail chain in the Netherlands uses a high-risk AI system that identifies people entering its
stores from camera images taken at a distance, by comparing them with a database of people banned for shoplifting.
Staff are alerted when it finds a match. Under the EU AI Act, what MUST happen before staff act on a match?**

- A. One trained security guard reviews the match on the screen before anyone acts. *Wrong.* One person is a human in
  the loop; for remote biometric identification, Article 14(5) asks for at least two.
- B. The system reports a match confidence above the provider's tested threshold. *Wrong.* The score is what the
  people must check; a threshold cannot replace their separate verification.
- C. A notified body confirms the system's matching accuracy for that store. *Wrong.* A notified body may take part in
  conformity assessment before the market; it does not confirm matches in use.
- D. At least two people with the needed competence each verify and confirm it. **Correct.** Article 14(5): no action
  or decision on an identification until at least two competent, trained people with authority have separately
  verified and confirmed it; a retailer's use cannot be exempted. Whether the store may use such a system at all is a
  separate question under the GDPR.

## Sources (read the originals; nothing here is copied from them)

- Regulation (EU) 2024/1689 (EU AI Act), Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj
  (Arts. 3(36), 3(41), 13–18, 26, 27, 42, 113; Annex III)
- Consolidated version of 27 July 2026, including the Omnibus (a reading aid with no legal effect):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Regulation (EU) 2026/1744 (AI Omnibus), Official Journal text: http://data.europa.eu/eli/reg/2026/1744/oj
  (Art. 17(2) as replaced; Art. 42(3) added; new dates in Art. 113)
- Commission Implementing Decision (EU) 2026/2274 (EN 18286:2026): http://data.europa.eu/eli/dec_impl/2026/2274/oj
- European Commission, AI Act standardisation (page updated 25 November 2026):
  https://digital-strategy.ec.europa.eu/en/policies/ai-act-standardisation

*Indicator numbers are this course's. This lesson: II.C.3.*
