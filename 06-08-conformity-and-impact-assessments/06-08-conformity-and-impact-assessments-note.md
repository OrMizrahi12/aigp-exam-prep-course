# Lesson 6.8 · Conformity assessment, fundamental rights impact assessment, post-market duties

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026, against the consolidated
text of the EU AI Act of 27 July 2026 and the Official Journal text of the AI Omnibus, both from the EU Publications
Office.*

**The idea.** A high-risk AI system travels one road under the EU AI Act. Before the market, the **provider**
assesses conformity, signs a declaration, affixes the CE marking and registers the system. Before first use, some
**deployers** make a fundamental rights impact assessment (FRIA). After launch, the provider monitors the system for
its whole life, reports serious incidents, and goes back to the start when it changes the system substantially. Two
assessments, two owners, one system: the conformity assessment proves the **product**; the FRIA weighs the **use**.

## The route to the market

| Step | Who | What it means | Where |
|---|---|---|---|
| Assess | Provider | The conformity assessment: before placing on the market or putting into service, show that the system meets every requirement of Chapter III, Section 2 | Arts. 16(f), 43 |
| Declare | Provider | The EU declaration of conformity: written, signed, kept for 10 years; by signing it the provider takes responsibility for compliance | Art. 47 |
| Mark | Provider | The CE marking, digital for a system provided digitally; with the notified body's number when one took part | Art. 48 |
| Register | Provider | For an Annex III system: the provider registers itself and the system in the EU database before the market (critical infrastructure, point 2, at national level) | Arts. 49(1), 49(5), 71 |
| FRIA | Some deployers | The deployer's assessment of the use's effect on fundamental rights, before first use, results sent to the market surveillance authority | Art. 27 |
| Monitor | Provider (deployers help) | Post-market monitoring, serious-incident reports, corrections, and a new assessment after a substantial modification | Arts. 72, 73, 43(4) |

"Putting into service" includes supplying a system for the provider's **own use** (Art. 3(11)). An organization that
builds a model in house and uses it under its own name is its provider, and the whole route applies.

## Which procedure?

There are two procedures. In **internal control** (Annex VI) the provider checks itself: its quality management
system, its technical documentation against each requirement, and whether the design, development and post-market
monitoring are consistent with that documentation. With a **notified body** (Annex VII), an independent organization
designated by a member state assesses the quality management system and the technical documentation and issues a
certificate.

- **Annex III, points 2 to 8** (critical infrastructure, education, employment, essential services including credit
  scoring and life and health insurance pricing, law enforcement, migration, justice): **internal control**
  (Art. 43(2)).
- **Annex III, point 1, biometrics**: a **notified body**, unless the provider applied harmonized standards (or
  common specifications) in full; then it may choose either procedure (Art. 43(1)).
- **AI in a product under Annex I** (machinery, medical devices, toys and the other listed product laws): the
  **conformity assessment procedure of that product law**, which checks the AI requirements too (Art. 43(3)).

So most high-risk systems never see a notified body, and **no authority approves a high-risk system before use**.
Authorities supervise the market afterwards; for banks, insurers and other financial institutions, the financial
supervisor is the market surveillance authority (Art. 74(6)).

**When (as of November 2026).** The high-risk rules apply from **2 December 2027** to Annex III systems and from **2
August 2028** to AI in Annex I products (Art. 113, as amended by the AI Omnibus). A high-risk system already on the
market or in service before its date is caught only after a significant change in its design; systems intended for
public authorities must comply by 2 August 2030 in any case (Art. 111(2)).

## The deployer's assessment (FRIA)

**Who owes one** (Art. 27(1)). Only deployers of **Annex III** systems, never for point 2 (critical
infrastructure), and only three kinds of deployer:

1. bodies governed by public law;
2. private entities providing public services;
3. any deployer of **credit scoring** (point 5(b)) or of **life and health insurance risk assessment and pricing**
   (point 5(c)).

A private company that uses a listed hiring screener, and provides no public service, owes none. A provider that is
also the deployer of its own credit scoring model owes both the conformity assessment and the FRIA.

**What it holds** (six parts): the deployer's processes in which the system is used; the period and frequency of
use; the categories of people and groups likely to be affected; the specific risks of harm to them, using the
provider's instructions for use; the human oversight measures; and the measures if those risks materialize,
including internal governance and complaint mechanisms.

**When and then what.** Before first use. The deployer may rely on earlier FRIAs in similar cases or on the
provider's existing impact assessments, and updates the FRIA when a part changes (Art. 27(2)). It then notifies the
market surveillance authority of the results, on a template from the AI Office (Art. 27(3), (5)).

**FRIA, DPIA and conformity assessment side by side.**

| | Conformity assessment | FRIA | DPIA |
|---|---|---|---|
| Law | EU AI Act, Art. 43 | EU AI Act, Art. 27 | GDPR, Art. 35 |
| Whose duty | The provider | Certain deployers | The controller |
| Looks at | The product against the requirements | The use's effect on fundamental rights, in one setting | Processing of personal data likely to be high-risk |
| When | Before market or service | Before first use | Before the processing |
| Goes to | Recorded in the declaration and the marking | Results to the market surveillance authority | To the supervisory authority only for prior consultation (GDPR Art. 36) |

Since the AI Omnibus, where a DPIA already covers part of the FRIA, the deployer may **cross-refer** to the DPIA's
sections or **copy** the relevant parts into the FRIA (Art. 27(4)). One feeds the other; both stay required. Deployers
also use the provider's instructions for use when they write their DPIA (Art. 26(9)).

## After the market

**Post-market monitoring** (Art. 72). The provider sets up and documents a system that actively and systematically
collects and analyses data on the system's performance throughout its lifetime, including data deployers provide, to
check continuing compliance. It runs on a **post-market monitoring plan** that is part of the technical documentation;
the Commission's guidance and template for the plan are due by 2 September 2027. Financial institutions may fold it
into the monitoring their financial services law already requires (Art. 72(4)). Deployers monitor their own use and
tell the provider what they find (Art. 26(5)).

**Serious incident** (Art. 3(49)): an incident or malfunction that leads, directly or indirectly, to (a) a death or
serious harm to a person's health; (b) a serious and irreversible disruption of critical infrastructure; (c) an
infringement of EU law that protects fundamental rights; or (d) serious harm to property or the environment.

**Reporting** (Art. 73, as of November 2026). The provider reports to the **market surveillance authority of the
member state where the incident occurred**, immediately once it establishes a causal link with the system or its
reasonable likelihood, and at the latest:

| Case | Limit after becoming aware |
|---|---|
| Any serious incident | 15 days |
| A death | 10 days |
| A widespread infringement, or critical infrastructure (point (b)) | 2 days |

An incomplete first report is allowed, then a complete one (Art. 73(5)). The provider then investigates, assesses the
risk and corrects, and does not alter the system in a way that could affect the evaluation of the causes before
informing the authorities (Art. 73(6)). A deployer that identifies a serious incident informs the provider first,
then the importer or distributor and the authority (Art. 26(5)). Providers of Annex III systems already bound by
equivalent EU reporting rules report only point (c) incidents under the Act (Art. 73(9)). Since the AI Omnibus,
providers of systems under the AI Office's own supervision (chiefly systems built on the provider's own
general-purpose model) report to the AI Office instead (Art. 75(1a)). The GDPR's
72 hours are for personal data breaches (GDPR Art. 33), a different duty.

**Change** (Arts. 3(23), 43(4)). A **substantial modification**, a change after the market that the first
conformity assessment did not foresee and that affects compliance or the intended purpose, needs a **new conformity
assessment**. Changes the provider fixed in advance in the technical documentation, as part of the first assessment,
are not substantial.

## At Larkfield Financial (fictional)

- **Month 7, release gate.** Larkfield is the provider of its own credit model, version 4 (Annex III, point 5(b)). It
  ran internal control itself, signed the EU declaration of conformity, affixed the digital CE marking and registered
  the model in the EU database. No regulator approved anything.
- **Month 7, before first use.** As the model's deployer, Larkfield owed a FRIA. It reused the model's impact
  assessment, cross-referred its DPIA and sent the results to the financial supervisor, the market surveillance
  authority for a bank's high-risk AI. Its hiring screener is a listed use too, but Larkfield is a private employer
  providing no public service, so it owes no FRIA there.
- **Month 10.** Post-market monitoring caught drift for self-employed applicants, and the model went back to the
  Data stage.
- **Month 16.** Version 4.1, a recalibration, stayed inside the change plan written into the technical documentation
  at release, so it was not a substantial modification and needed no new conformity assessment.

## The traps

1. **A notified body for every high-risk system.** Only biometrics without full use of harmonized standards, and
   Annex I products under their own law. Credit scoring and insurance pricing use internal control.
2. **A regulator that approves.** Nobody approves a high-risk system before use. The provider assesses and declares;
   authorities supervise afterwards.
3. **A DPIA taken for the FRIA.** Different law, owner, object and recipient. The FRIA may cross-refer to the DPIA;
   it does not disappear into it.
4. **The wrong clock.** 15, 10 or 2 days to the market surveillance authority where the incident occurred; 72 hours
   is the GDPR's breach clock.

## Key terms

- **Conformity assessment.** The provider's pre-market check that a high-risk system meets the Act: internal control
  or a notified body.
- **Notified body.** An independent organization a member state designates to carry out third-party conformity
  assessments.
- **EU declaration of conformity.** The provider's signed statement that a high-risk system meets the Act, taking
  responsibility for it.
- **Fundamental rights impact assessment (FRIA).** The check some deployers make before first use of a high-risk
  system's effects on people's rights.
- **Post-market monitoring.** The provider's systematic collection and review of a system's performance data once it
  is in use.
- **Serious incident.** An AI incident leading to death, serious harm, infrastructure disruption, a rights breach or
  property harm.
- **Substantial modification.** A change after the market that the first conformity assessment did not foresee and
  that affects compliance or the intended purpose.

## The question from the lesson

**An insurer in Austria builds a model in house that prices life and health insurance for each applicant. It will
put the model into service in 2028, after the EU AI Act's high-risk rules apply, under its own name and only for its
own customers. Its compliance team wants a notified body to certify the model first. Which statement BEST describes
what the Act requires?**

- A. A notified body must certify the model first, because insurance pricing is high-risk. *Wrong.* High-risk does
  not mean third-party certification: Annex III points 2 to 8, including insurance pricing in point 5(c), use
  internal control (Art. 43(2)); a notified body is needed only for biometrics without full use of harmonized
  standards.
- B. The insurer runs internal control itself, then signs the declaration and marks it. **Correct.** The insurer is
  the provider (it develops the model and puts it into service under its own name). It runs internal control, signs
  the EU declaration of conformity, affixes the CE marking and registers in the EU database. As the model's
  deployer, it also owes a FRIA.
- C. The national insurance supervisor must approve the model before it goes into use. *Wrong.* The Act has no prior
  approval; the financial supervisor supervises the market afterwards as market surveillance authority (Art. 74(6)).
- D. No assessment is due, since the model serves only the insurer's own customers. *Wrong.* Putting into service
  includes own use (Art. 3(11)), and the assessment comes first (Art. 16(f)).

## Pause and answer

**1. Larkfield Financial built its credit model in house and uses it to score loan applicants in the EU. Suppose
that before version 4 goes into use, Elif, the data protection officer, says the model's updated DPIA already covers
the fundamental rights impact assessment, so none is needed. What is Larkfield's BEST response?**

- A. Agree, since an up-to-date DPIA on the same model meets the FRIA duty. *Wrong.* A DPIA looks at personal data
  processing under GDPR Art. 35; the FRIA is a separate duty for any deployer of credit scoring (Art. 27(1)). It may
  cross-refer to the DPIA, but it must still be made.
- B. Skip the FRIA, since Larkfield's conformity assessment as provider already covers it. *Wrong.* The conformity
  assessment checks the product; the FRIA weighs the use in the deployer's setting. Larkfield holds both roles and
  owes both, though it may reuse its own impact assessment (Art. 27(2)).
- C. Make the FRIA, cross-referring the DPIA's matching parts, and notify the authority. **Correct.** Before first
  use, with cross-references to the DPIA (Art. 27(4)), then the results to the market surveillance authority, for a
  bank the financial supervisor (Arts. 27(3), 74(6)).
- D. Make a FRIA only if the DPIA shows a high risk that remains after measures. *Wrong.* Nothing makes the FRIA
  depend on the DPIA's result; this condition resembles the GDPR's prior consultation (Art. 36).

**2. A company in Portugal provides a high-risk system that sets the priority of ambulance dispatch. A deployer in
Lisbon reports that a wrongly low priority delayed an ambulance in the city and a caller suffered serious harm to
health. The provider finds its system likely contributed. Under the EU AI Act, what must the provider do?**

- A. Report it to the market surveillance authority there within 15 days of awareness. **Correct.** Serious harm to
  health is a serious incident (Art. 3(49)(a)); the report goes to the authority of the member state where it
  occurred, here Portugal, immediately once a link is likely and within 15 days at most (Art. 73(1)–(2)).
- B. Notify the AI Office within 72 hours, just as it would for a personal data breach. *Wrong.* 72 hours is the
  GDPR's breach limit (GDPR Art. 33); this report goes to the national market surveillance authority. The AI Office
  receives reports only for systems in its own remit, such as one built on the provider's own general-purpose model
  (Art. 75(1a)).
- C. Leave the report to the deployer, which was running the system at the time. *Wrong.* The deployer informs the
  provider first (Art. 26(5)); the duty to report stays with the provider (Art. 73(1)).
- D. Log it in post-market monitoring and correct it in the next planned update. *Wrong.* Monitoring is how the
  provider learns of it, but a serious incident must be reported, and the system must not be altered before the
  authorities are told (Art. 73(6)).

## Sources (read the originals; nothing here is copied from them)

- Regulation (EU) 2024/1689 (EU AI Act), Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj
  (Arts. 3(3), 3(11), 3(23), 3(49), 16, 26, 27, 43, 47, 48, 49, 71, 72, 73, 74(6), 111, 113; Annexes I, III, VI, VII)
- Consolidated version of 27 July 2026, including the Omnibus (a reading aid with no legal effect):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Regulation (EU) 2026/1744 (AI Omnibus), Official Journal text: http://data.europa.eu/eli/reg/2026/1744/oj
  (Art. 27(4)–(5), Art. 43(3), Art. 72(3), Art. 75(1a), Art. 111(2) and the new dates in Art. 113)
- Regulation (EU) 2016/679 (GDPR), Official Journal text: http://data.europa.eu/eli/reg/2016/679/oj (Arts. 33, 35,
  36)

*Indicator numbers are this course's. This lesson: II.C.2, II.C.3.*
