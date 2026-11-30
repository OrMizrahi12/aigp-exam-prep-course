# Lesson 8.6 · ISO/IEC 42005, and how laws, frameworks and standards fit together

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** **ISO/IEC 42005** (May 2025) is the international standard that guides an **AI system impact
assessment**: what an AI system could do to people, documented and fed into risk management and the AI management
system. It is guidance, so nothing is certified against it. Around it sits a stack of four kinds of instrument. **Law**
binds. **Standards** can show conformity (a harmonized standard gives a presumption; ISO/IEC 42001 can be certified).
**Frameworks** guide practice. An organization's **own policies** bind its staff. Each kind answers its own kind of
exam question, and no voluntary instrument switches off a legal duty.

ISO standards are copyrighted. This note describes them in our own words, from ISO's public catalog descriptions, and
quotes nothing from them.

## ISO/IEC 42005 in one table

| | ISO/IEC 42005:2025, AI system impact assessment |
|---|---|
| Its job | Guidance on assessing how an AI system and its foreseeable uses could affect individuals, groups and societies, and on documenting the result |
| What the assessment covers (our summary) | The system: its purpose, intended uses and the misuse you can foresee · who it could touch · benefits weighed beside harms · a measure for each harm · when to assess: at the life-cycle stages that matter and again after a change |
| Where the record goes | Into the organization's AI risk management and its AI management system |
| Requirements? | None: it gives guidance. Nothing to certify against |
| Who can use it | Any organization, whether it builds AI systems or buys them |
| Price on ISO's store (checked Nov 2026) | Paid |

**Its neighbors.**
- **ISO/IEC 42001** (Lesson 8.5): its planning clause (clause 6) *requires* an AI system impact assessment; ISO/IEC 42005
  shows how to run one.
- **ISO/IEC 23894** (2023): guidance on AI risk management for the organization, adapting ISO 31000. Risk to the
  organization's objectives is its subject; the effects of one system on people are 42005's.
- **The assessments laws require** each say who must assess and when; ISO/IEC 42005 gives the how, so it can shape each
  of them and replaces none:

| Assessment the law requires | Law | Who, when (as of Nov 2026) | Lesson |
|---|---|---|---|
| Data protection impact assessment (DPIA) | GDPR Art. 35 | The controller, before processing likely to result in a high risk to people | 4.4 |
| Fundamental rights impact assessment (FRIA) | EU AI Act Art. 27 | Certain deployers of high-risk systems (public bodies, private bodies providing public services, deployers of credit-scoring and life or health insurance pricing systems), before first use; applies to Annex III systems from 2 December 2027 | 6.8 |
| Impact assessment for high-impact AI | South Korea's AI Basic Act Art. 35 | Operators should try (an effort duty) to assess impacts on fundamental rights before providing high-impact AI | 7.1 |

The generic practice, the **AI impact assessment**, and how to perform or review one step by step, is Lesson 9.3.

## Study sheet: the governance stack

| Layer | What it is | Binding? | What it gives you | The exam question it answers | Larkfield's instances (fictional company) |
|---|---|---|---|---|---|
| **Law** | Acts and regulations, enforced by regulators with penalties | Yes | Duties, and who owes them | "What must we do, and who must?" | EU AI Act, GDPR, SB 26-189 (Colorado), South Korea's AI Basic Act |
| **Harmonized standard** | A European standard made at the Commission's request; its reference cited in the Official Journal | No (voluntary) | A **presumption of conformity** with the legal requirements it covers, nothing more | "How do we show that we comply?" | (As of Nov 2026, one is cited: EN 18286, quality management) |
| **Certifiable standard** | ISO/IEC 42001: requirements for an AI management system | No (voluntary) | A certificate: an independent audit of the management system, inside its declared scope | "Can our AI management system be certified?" | Certification decided in Month 18, for the next year |
| **Guidance and vocabulary standards** | ISO/IEC 42005 (impact assessment), ISO/IEC 23894 (risk management), ISO/IEC 22989 (terms) | No | Methods and shared terms; nothing to certify | "How do we assess impacts or risk?" "Which terms do we use?" | Its impact assessments can be checked against 42005's coverage |
| **Framework** | NIST AI RMF, OECD AI Principles | No | Outcomes and good practice; no certificate, no legal force | "What does good practice look like?" | Larkfield US's risk program and its NIST profile |
| **Own policies** | The organization's AI policy, standards, charter | Internally, for staff | How every layer above becomes daily work | "Who does what here, and when?" | AI policy, the Month 3 life-cycle standards, the committee charter |

**How a voluntary instrument becomes binding.** A framework or standard binds once a law, a contract or the
organization's own policy adopts it. Larkfield US runs its risk program on the NIST framework because Dana Whitcomb
kept it as internal policy when Colorado's 2024 law was replaced.

## A presumption, with limits (EU AI Act Art. 40)

Following a harmonized standard whose reference is published in the Official Journal gives a **presumption of
conformity** with the requirements that standard covers. Its limits:
- it reaches **only** the requirements the standard covers; the others must be shown some other way;
- the provider **still runs its conformity assessment** (Art. 43); standards can affect which procedure is open, never
  remove it;
- an authority that finds a risk **can still act**, even on a system that complies (Art. 82).

**As of November 2026**, one harmonized standard is cited: **EN 18286:2026**, quality management for EU AI Act
purposes (Commission Implementing Decision (EU) 2026/2274 of 12 October 2026, published 14 October 2026), designed to
sit on top of a management system such as ISO/IEC 42001 or ISO 9001. The rest (risk management, data, logging,
transparency, human oversight, accuracy, robustness, cybersecurity, conformity assessment) are still being drafted by
CEN-CENELEC's joint technical committee JTC 21. ISO/IEC 42001 itself is not harmonized, so its certificate gives no
presumption.

## At Larkfield: one record, many duties

The credit model's impact assessment (version 4, Month 4) set beside what ISO/IEC 42005 asks you to cover:

| Larkfield's section (5 of its 9 shown) | Where it sits in ISO/IEC 42005's coverage (our summary) |
|---|---|
| System and intended purpose | The system and its intended uses |
| People and groups affected (older applicants, the self-employed, non-nationals, Korean applicants) | Who it could touch |
| Harms by likelihood and severity; fundamental rights touched | Benefits and harms |
| Human oversight and the appeal route | Measures for each harm |
| Review triggers | When to assess again |

Its first draft missed Korea, the appeal route and older applicants (repaired in Month 4; Lesson 9.3), which is what a
coverage check against the standard catches. The same record serves several duties: the fundamental rights impact
assessment of Month 7 reuses its sections, so do the DPIA and Larkfield US's Colorado-model assessment (since the
Omnibus, the FRIA may cross-refer to the DPIA, EU AI Act Art. 27(4)). **The narrator's decision:** when the ISO/IEC
42001 auditor asks for the impact assessments behind clause 6, hand over these same records, because a copy written for
the certificate would drift from the one the laws rely on.

## The traps

1. **A voluntary instrument offered in place of a legal duty.** A framework, a guidance standard or a certificate can
   shape how a duty is met; it never switches the duty off.
2. **A harmonized standard read as immunity.** It gives a presumption, only for what it covers; the conformity
   assessment still runs and an authority can still act.
3. **ISO/IEC 42005 taken for a certifiable or legal requirement.** It is guidance; 42001 requires the assessment, the
   laws require theirs.

## Key terms

- **ISO/IEC 42005**: the international standard that guides organizations in performing and documenting an AI system
  impact assessment.
- **AI system impact assessment**: in ISO/IEC 42005's terms, an organization's documented assessment of how an AI
  system and its foreseeable uses could affect individuals, groups and societies.
- **Harmonized standard**: a European standard adopted at the Commission's request whose reference is published in the
  Official Journal; following it gives a presumption of conformity with the legal requirements it covers. Its use is
  voluntary.
- **Presumption of conformity**: under EU product law such as the EU AI Act, the rule that a product meeting a cited
  harmonized standard is treated as meeting the legal requirements that standard covers, until shown otherwise; it
  reaches no further than the standard.

## Questions, with every option explained

### Question 1 (the lesson's opening case)

A bank in Spain plans to start using a credit-scoring system in 2028, a use the EU AI Act treats as high-risk. Its risk
team notes that the bank follows the NIST AI RMF and assesses impacts as ISO/IEC 42005 describes, and proposes to skip
the Act's fundamental rights impact assessment. What is the BEST advice from the AI governance lead?

- A. Agree, since the framework and the standard already cover the assessment's ground
- B. Carry out the required assessment, shaped by the framework and the standard
- C. Seek ISO/IEC 42001 certification so the bank's AI governance is proven instead
- D. Wait until a harmonized standard on impact assessment is cited, then decide

**Answer: B.**
- A: This is the trap. The NIST AI RMF is a voluntary framework and ISO/IEC 42005 is a guidance standard; neither can
  switch off a duty the EU AI Act places on a deployer of a credit-scoring system. Following them can improve the legal
  assessment, but it does not stand in for it.
- B (correct): A deployer of a credit-scoring system listed in Annex III must carry out a fundamental rights impact
  assessment before first use (as of November 2026, these duties apply from 2 December 2027). The bank's framework and
  its ISO/IEC 42005 practice can shape how it runs and documents that assessment.
- C: ISO/IEC 42001 certification shows that an organization's AI management system meets a voluntary standard. It is
  not a legal assessment of this system's use, so it cannot replace the deployer's fundamental rights impact
  assessment.
- D: The duty to assess applies whether or not any harmonized standard exists. Harmonized standards are voluntary and
  give a presumption of conformity only for the requirements they cover; waiting for one would let first use pass
  without the required assessment.

*The pattern:* a voluntary instrument offered "instead of" a legal duty → meet the duty, and use the instrument inside it.

### Question 2

A provider of a high-risk AI system builds its quality management system on the harmonized standard cited for quality
management under the EU AI Act. It then tells a customer that its whole system is presumed to comply with the EU AI
Act. What does following that standard give the provider MOST directly?

- A. A presumption of conformity with every requirement the Act sets for the system
- B. An exemption from the conformity assessment the Act requires before market
- C. Protection from any authority action if the system is later found to pose a risk
- D. A presumption of conformity with the quality management requirements it covers

**Answer: D.**
- A: This is the trap. A harmonized standard gives a presumption of conformity only with the requirements it covers.
  The quality management standard covers the quality management system requirement, so the rest of the Act's
  requirements for a high-risk system must still be shown.
- B: The provider still carries out a conformity assessment before placing the system on the market. Applying
  harmonized standards can affect which procedure is open to it (for some biometric systems, internal control instead
  of a notified body), but it never removes the assessment.
- C: A presumption gives no immunity. Market surveillance authorities can act on a high-risk system that presents a
  risk, and Article 82 lets them require measures even for a system that complies with the Act.
- D (correct): EN 18286, cited by Commission Implementing Decision (EU) 2026/2274 of 12 October 2026 (Official
  Journal of 14 October 2026), covers the quality management system of Article 17. The Commission states that
  providers applying it benefit from a presumption of conformity with the Article 17 requirements the standard covers,
  and no further. (Article 40(1) states the general rule for the Section 2 requirements, Articles 8 to 15. Only EN
  18286 is cited as of 27 November 2026; re-check the count before relying on it.)

*The pattern:* "one standard, so the whole system complies" → a presumption reaches only as far as its standard.

### Question 3

A university in Canada, certified to ISO/IEC 42001, plans a system that flags students likely to drop out. Its
governance team wants guidance on how to assess the system's effects on students and how to document them. Which
instrument fits this need BEST?

- A. ISO/IEC 42005, on AI system impact assessment
- B. ISO/IEC 22989, on AI concepts and terminology
- C. ISO/IEC 23894, guidance on AI risk management
- D. ISO/IEC 42006, on certifying AI management systems

**Answer: A.**
- A (correct): ISO/IEC 42005 gives guidance on performing an AI system impact assessment of a system's effects on
  individuals, groups and societies, on when to perform it and how to document it, and on fitting it into risk
  management and an AI management system like the university's.
- B: ISO/IEC 22989 sets AI concepts and terminology. It gives the team shared terms, but it offers no method for
  assessing or documenting a system's effects on students.
- C: ISO/IEC 23894 guides AI risk management, adapting ISO 31000 for organizations that develop, deploy or use AI. It
  is close, but the need here is a structured assessment of the system's effects on people and its record, which is
  the subject of ISO/IEC 42005.
- D: ISO/IEC 42006 sets requirements for the bodies that audit and certify AI management systems. It matters to the
  university's certification body, not to a team assessing a system's effects on students.

*The pattern:* effects on people, plus documenting them → ISO/IEC 42005.

## Primary sources (links only)

- ISO/IEC 42005:2025, catalog page: https://www.iso.org/standard/42005
- ISO/IEC 42001:2023, catalog page: https://www.iso.org/standard/42001
- ISO/IEC 23894:2023, catalog page: https://www.iso.org/standard/77304.html
- ISO/IEC 22989:2022, catalog page (free download through ISO's store): https://www.iso.org/standard/74296.html
- ISO/IEC 42006:2025, catalog page: https://www.iso.org/standard/42006
- EU AI Act, Regulation (EU) 2024/1689 (Articles 27, 40, 43, 82): http://data.europa.eu/eli/reg/2024/1689/oj
- Commission Implementing Decision (EU) 2026/2274 (EN 18286:2026 cited): https://eur-lex.europa.eu/eli/dec_impl/2026/2274/oj/eng
- European Commission, standardisation of the AI Act: https://digital-strategy.ec.europa.eu/en/policies/ai-act-standardisation
- GDPR, Regulation (EU) 2016/679, Article 35: http://data.europa.eu/eli/reg/2016/679/oj
- NIST AI 100-1, AI Risk Management Framework 1.0: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- OECD Recommendation on AI (OECD/LEGAL/0449): https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449

*Indicator numbers are this course's: this lesson teaches II.D.3 (with Lesson 8.5).*
