# Lesson 8.7 · Clinic: standards questions, and Domain II on one page

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** These are eight exam-style questions written for this course, on Section 8: the frameworks and standards
of Domain II (competency II.D). There are two on the OECD, three on the NIST AI Risk Management Framework and three on
the ISO/IEC AI standards. Three are set at Larkfield Financial, the course's fictional company, and the others at
organizations invented for this note. Each question is worked with the same four moves, and every option, right or
wrong, is explained below. After the questions comes the whole of Domain II on one page. Legal facts are stated as of
November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Idea and stage | Which instrument is the question really about? Where is the system on the life cycle, if the story places it? | Options that answer with the wrong instrument: a framework where a law decides, a certificate where an assessment is needed |
| 2 · Seat | Who is acting, on whose system: the developer, the deployer, the vendor, the certification body? | Duties or roles pinned on the wrong party |
| 3 · Qualifier | Which capitalized word decides: BEST, MOST, EXCEPT, Select 3? | True statements that are not the most direct or the most accurate |
| 4 · Eliminate | What job does each wrong option give an instrument that it does not do? | Each wrong option, one stretched job at a time |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop or roll back, within your role).
After that, the order resumes with assessing. Question 1 shows the order. Nothing is harming anyone yet, so the
hospital assesses the alert itself before it buys, whatever the certificate says.

## Eight beliefs behind the traps

| Instrument | The belief a wrong option rests on | What the instrument actually does | Question |
|---|---|---|---|
| ISO/IEC 42001 | A certificate covers the whole company | A certificate covers the management system inside its declared scope, and it approves no product | 1 |
| OECD definitions | A near miss is an incident or nothing | An event that could plausibly have led to harm is an AI hazard; an incident needs harm that occurred | 2 |
| OECD classification framework | Describing a system rates it | The framework describes a system along five dimensions; a separate risk assessment rates it | 3 |
| NIST AI RMF core | Anything about a vendor belongs to Govern | Monitoring a third party's risks and applying controls is MANAGE 3.1; Govern writes the policy | 4 |
| NIST AI RMF | A risk you can't measure is low, or high | Neither: document it, track it with methods suited to missing metrics, and set your own tolerance | 5 |
| NIST companion resources | Any NIST resource lines up two standards | Only a crosswalk maps the framework against another standard | 6 |
| ISO/IEC AI standards | Every ISO AI standard can be certified | An organization is certified to ISO/IEC 42001; ISO/IEC 42006 sets rules for the certification bodies | 7 |
| ISO/IEC 22989 and the EU AI Act | A shared word means a shared duty | ISO's role names are vocabulary; the Act's own definitions decide who owes what | 8 |

## Key terms

- **AI incident (OECD):** an event in which the development, use or malfunction of an AI system directly or indirectly
  leads to harm that actually occurred. (The course's working sense for incident logs includes near misses. In an item
  that cites the OECD, a near miss is a hazard.)
- **AI hazard:** in the OECD's terms, an event, circumstance or series of events in which the development, use or
  malfunction of one or more AI systems could plausibly lead to an AI incident. The OECD counts near misses here,
  apart from incidents.
- **Crosswalk (NIST AI RMF):** a document that maps the NIST framework's elements against another framework or
  standard, so that an organization working with both can see which parts correspond. A listing on NIST's site does
  not mean NIST endorses the other document, or that either covers the other fully.
- **Profile (NIST):** a tailored use of the framework's functions, categories and subcategories for a particular
  sector, technology or use case, or a description of a current or target state.
- **AI management system:** an organization's set of interrelated policies, objectives, processes and controls for
  developing, providing or using AI responsibly, as specified by ISO/IEC 42001.
- **Harmonized standard:** a European standard adopted at the Commission's request whose reference is published in the
  Official Journal. Following it gives a presumption of conformity with the legal requirements it covers, and its use
  is voluntary.
- **Presumption of conformity:** under EU product law such as the EU AI Act, a product or system that meets a
  harmonized standard is treated as meeting the legal requirements that standard covers, to the extent it covers
  them, until shown otherwise. It does not replace the conformity assessment.
- **Qualifier:** the word in a question stem that decides which defensible option is the answer, such as FIRST,
  BEST, MOST, PRIMARY or LEAST.
- **Negative stem:** a question whose stem asks for the option that does not fit, using a word such as NOT, EXCEPT or
  LEAST. Find the options that belong; the one left over is the answer.
- **Select-N item:** a multiple-choice question that states how many options to choose (for example, "Select 3") and
  gives credit only when exactly the correct set is chosen.

## The trap

Every wrong option in this clinic takes a real instrument and gives it a job it does not do. A certificate is made to
vouch for a product, a description is made to rate a risk, a vocabulary is made to carry legal duties, or a guidance
standard is made to certify. Most of these options are built from something true: a real subcategory, a real
resource, a real finding about the system. Name the instrument's actual job, and the option falls.

## The questions

**Question 1** (ISO/IEC 42001 · hard · scenario · deployer at Decide)

A hospital group in Belgium plans to buy a sepsis-alert system from a software vendor. The vendor sends its ISO/IEC
42001 certificate, issued last year by an accredited certification body. The certificate's declared scope is the AI
management system of the vendor's division that develops document-processing tools. The sepsis-alert system is built
by the vendor's separate clinical division. What does the certificate show about the sepsis-alert system MOST
directly?

- **A.** That an independent auditor found the system safe and fair for hospital use
- **B.** That the system was built under a management system audited against the standard
- **C.** That the vendor's document-tools division runs an audited management system
- **D.** That the system is presumed to conform to the EU AI Act's requirements for it

**Answer: C.**

- **A:** An ISO/IEC 42001 certificate says a certification body found an organization's AI management system meets
  the standard's requirements. It never approves an AI system as accurate, fair or safe, so the hospital still has to
  assess the alert for its own use.
- **B:** This is the trap. The audit covers only the scope the vendor declared, the division that builds
  document-processing tools. The clinical division that builds the alert lies outside it, so the certificate says
  nothing about how this system was built.
- **C:** Correct. The certificate shows that an accredited body audited the AI management system of the division the
  scope names, the document-tools division, against ISO/IEC 42001. The alert comes from a division outside that scope,
  so the certificate tells the hospital nothing direct about it.
- **D:** As of November 2026, ISO/IEC 42001 is not a harmonized standard under the EU AI Act; the only one cited is EN
  18286, on quality management. So a 42001 certificate gives no presumption of conformity for any system, in scope or
  not.

*The pattern:* A certificate is only as wide as its declared scope. Even inside that scope, it shows that a
management system meets ISO/IEC 42001, not that a product is safe, fair or lawful. When a stem offers a certificate
as evidence, read the scope against the system in question. Remember too that, as of November 2026, 42001 gives no
presumption of conformity under the EU AI Act. The qualifier MOST directly asks what the document itself shows. What
the hospital does next follows the order: assess, involve, document, then act. Lesson 8.5.

**Question 2** (OECD definitions · medium · scenario · Monitor)

A pharmacy chain in Portugal uses an AI tool that drafts dosage instructions for prescriptions. One afternoon the
tool drafts a dose ten times too high for a child's medicine. The pharmacist checking the label catches the error
before anything is dispensed, and no patient is affected. The chain records AI events in the OECD's terms. Under the
OECD's definitions, how is this event BEST classified?

- **A.** As an AI incident, since the tool malfunctioned while it was in use
- **B.** As an AI hazard, since the error could plausibly have led to harm
- **C.** As no AI event, since the pharmacist's check meant no harm occurred
- **D.** As an AI incident, since a child's health was placed at risk by it

**Answer: B.**

- **A:** In the OECD's terms an AI incident is an event where an AI system's development, use or malfunction directly
  or indirectly leads to harm. The malfunction happened, but no harm followed, so the event fails the incident test.
- **B:** Correct. The OECD calls an event an AI hazard when an AI system's development, use or malfunction could
  plausibly lead to an AI incident. A tenfold dose for a child, stopped only by the pharmacist's check, is exactly
  that: a near miss.
- **C:** The OECD's terms keep near misses on the record: an event that could plausibly have led to harm is an AI
  hazard. Treating it as no event would drop exactly the events that warn of a future incident.
- **D:** Being put at risk is not the same as being harmed. An OECD incident needs harm that occurred, such as injury
  to a person's health. A risk the pharmacist stopped before it reached the child makes the event a hazard.

*The pattern:* The OECD splits AI events in two. An AI incident is one in which an AI system directly or indirectly
leads to harm, and an AI hazard is one that could plausibly lead to an incident. So the test is whether harm actually
happened. A near miss caught by a human check is a hazard, and it still belongs in the log. Watch for options that
turn a malfunction, or a risk, into an incident. Watch too for the option that drops the event because nobody was
hurt. Lesson 8.1.

**Question 3** (OECD classification framework · hard · scenario)

A city council in New Zealand describes its social-housing allocation model with the OECD Framework for the
Classification of AI Systems, dimension by dimension. Tenants cannot opt out of the process, the model is small and
simple, and the data are the council's own records. The project lead proposes recording the system as low risk,
because the AI model and data dimensions look simple. What is the BEST response to the project lead?

- **A.** Use the completed profile as the input to a separate assessment of its risks
- **B.** Base the risk rating on task and output instead, where the decisions are made
- **C.** Set the profile aside and judge the risk from the council's past complaints
- **D.** Rate it high instead, since tenants cannot opt out under people and planet

**Answer: A.**

- **A:** Correct. The framework characterizes a system along five dimensions so that a team sees which risks and
  principles are in play. The OECD presents it as a baseline that supports risk assessment, not as the assessment. The
  profile, tenants' lack of choice included, feeds a separate risk assessment.
- **B:** Task and output does describe what the model decides and how autonomously, but it is still one dimension of a
  description. Moving the rating to another dimension keeps the lead's mistake: treating the profile as a risk score.
- **C:** Complaints are useful evidence for the assessment, but setting the profile aside throws away what the
  framework is for. The profile shows which risks and principles apply, so that the assessment looks at all of them
  and not only at what people have complained about.
- **D:** That tenants cannot opt out is a real finding under people and planet, and it will weigh in the assessment.
  But rating the system high from that one dimension skips the assessment, just as the lead's low rating does.

*The pattern:* The classification framework describes a system along five dimensions: people and planet, economic
context, data and input, AI model, and task and output. Teams see from it which risks and principles apply. It
supports risk assessment but is not one: on its own it rates nothing. When a stem moves straight from a profile to a
risk level, high or low, the best answer sends the profile into a separate risk assessment. Lesson 8.1.

**Question 4** (NIST AI RMF · hard · scenario · Larkfield, Month 18 · Monitor)

In Month 18, Larkfield's US business builds a NIST AI RMF profile for its credit model. One target row:
every change notice from the open-banking data aggregator is logged in one place and reviewed each month,
and a test is added whenever a transaction category changes. In Month 9, an unannounced category change led to about
410 wrongful declines. Which subcategory does this target row serve MOST directly?

- **A.** Govern 6.1: policies and procedures address risks from third parties
- **B.** Map 4.1: risks of the system's components, third-party data included, are mapped
- **C.** Manage 3.1: third-party risks are monitored, and risk controls applied
- **D.** Measure 2.4: the system's functioning and behavior are monitored in production

**Answer: C.**

- **A:** GOVERN 6.1 asks for policies and procedures that address AI risks from third-party entities. Larkfield's
  third-party policy is the basis, but the target row describes running checks on one supplier's changes month by
  month, which is the outcome MANAGE 3.1 states.
- **B:** MAP 4.1 asks that approaches for mapping the risks of a system's components, third-party data and software
  included, are in place and documented. The aggregator's risk is already mapped, and Month 9 proved it real. The row
  is about watching that risk and acting on each change.
- **C:** Correct. MANAGE 3.1 states that AI risks and benefits from third-party resources are regularly monitored,
  and that risk controls are applied and documented. Logging and reviewing each change notice monthly, and adding a
  test when a category changes, is that outcome for the aggregator.
- **D:** MEASURE 2.4 is about monitoring the functionality and behavior of the AI system and its components in
  production. A supplier's change notices are tracked before they show up in the model's behavior, so this row serves
  the third-party outcome under Manage.

*The pattern:* Several NIST subcategories mention suppliers or monitoring, so a which-subcategory stem is decided by
what the activity actually does. Writing the rules for third parties is GOVERN 6.1. Mapping a component's risks while
the context is set is MAP 4.1. Monitoring the system's own behavior in use is MEASURE 2.4. Regularly monitoring a
third party's risks and applying controls is MANAGE 3.1. Read the verbs in the stem (logged, reviewed each month, a
test added on each change) and match them to the outcome, not to the word supplier. Lesson 8.3.

**Question 5** (NIST AI RMF · hard · scenario · select three)

A Canadian insurer runs its claims chatbot under the NIST AI RMF. One risk it has mapped, customers relying on the
chatbot's answers instead of their policy wording, has no reliable metric yet. The risk lead drafts five ways to
handle it for the AI committee. Which THREE are consistent with the framework? Select 3.

- **A.** Document it as a risk that cannot yet be measured, and record why
- **B.** Rate it low for now, since no test has yet shown it causing harm
- **C.** Keep tracking it with an approach suited to risks that lack metrics
- **D.** Treat it as high, since a risk that cannot be measured is presumed severe
- **E.** Have the committee set how much of it to bear, since NIST sets no level

**Answer: A, C and E.**

- **A:** Correct. MEASURE 1.1 asks that risks or trustworthiness characteristics that will not or cannot be measured
  are properly documented. So a risk without a metric stays on the record, with the reason it cannot yet be measured.
- **B:** The framework says the inability to measure an AI risk does not imply that the system poses either a high or
  a low risk. No test has shown harm because no test exists yet; rating the risk low would hide it.
- **C:** Correct. MEASURE 3.2 asks that risk-tracking approaches are considered where risks are hard to assess with
  current techniques or where metrics are not yet available. So the risk keeps being tracked, for example through
  complaints and reviews.
- **D:** Presuming the worst sounds prudent, but the framework is explicit that an unmeasured risk is not for that
  reason high, any more than it is low. Its level is judged on the evidence available and kept under review.
- **E:** Correct. The framework can help prioritize risk but does not prescribe risk tolerance. Each organization sets
  the level of risk it is ready to bear, shaped by law and its context, so the insurer's committee decides how much of
  this risk it accepts.

*The pattern:* A risk that cannot yet be measured is a measurement problem, not a verdict. The NIST AI RMF says the
inability to measure a risk implies neither a high nor a low risk. What the framework expects instead has three
parts. It wants documentation of what cannot be measured (MEASURE 1.1) and tracking approaches suited to missing
metrics (MEASURE 3.2). It also wants a risk tolerance the organization sets for itself, since the framework
prescribes none (section 1.2.2). In a select-N stem, judge each option on its own. Here both wrong options assign a
level the evidence cannot support, one in each direction. Lesson 8.2.

**Question 6** (NIST companion resources · medium · scenario)

A bank in Singapore is already certified to ISO/IEC 42001 for its AI management system. It now adopts the NIST AI RMF
for its US branch. Before writing anything new, its governance team wants to see which of its existing ISO/IEC 42001
practices already correspond to the framework's outcomes. Which NIST resource serves this need MOST directly?

- **A.** A crosswalk, matching each element of the framework to another standard
- **B.** The Playbook, with suggested actions for each subcategory of the core
- **C.** A use-case profile, selecting the subcategories for the bank's own setting
- **D.** A current profile, recording which outcomes the bank already meets today

**Answer: A.**

- **A:** Correct. NIST lists crosswalks among the framework's companion resources: documents that map its elements
  against another framework or standard. Its AI Resource Center lists one for ISO/IEC 42001. A listing does not mean
  NIST endorses the other document, or that either covers the other fully.
- **B:** The Playbook suggests voluntary actions, references and documentation for each subcategory. It helps the bank
  meet the outcomes it chooses, but it does not line the framework up against ISO/IEC 42001.
- **C:** A use-case profile applies the framework to one setting by selecting the subcategories that fit it. The bank
  may build one later, but selecting outcomes does not show where its 42001 practices correspond.
- **D:** A current profile records how an organization manages its AI risks today. Building one would still need the
  correspondence the team is looking for; a crosswalk supplies that mapping directly.

*The pattern:* NIST surrounds the framework with companion resources, each with one job. The Playbook suggests
actions for each subcategory. Profiles select and tailor outcomes for a setting (use-case, cross-sectoral, current
and target). Crosswalks map the framework against other frameworks and standards. When an organization already works
to another standard and asks where the two correspond, the answer is a crosswalk. Lesson 8.3.

**Question 7** (ISO/IEC AI standards · medium · scenario · negative stem · Larkfield, Month 18)

In Month 18, Larkfield Financial decides to seek ISO/IEC 42001 certification the next year. Noor Haddad's AI
governance team lists how it plans to use four ISO standards in the project. Each planned use fits the standard named
EXCEPT:

- **A.** ISO/IEC 22989, for one set of AI terms across its policies and contracts
- **B.** ISO/IEC 42005, for guidance on running and recording its impact assessments
- **C.** ISO/IEC 23894, for guidance on adapting its risk management process to AI
- **D.** ISO/IEC 42006, as the requirements its management system is certified to

**Answer: D.**

- **A:** Fits. ISO/IEC 22989 sets out AI concepts and terminology, including what an AI system is, the life-cycle
  stages and the stakeholder roles, so that policies, contracts and other standards share one vocabulary.
- **B:** Fits. ISO/IEC 42005 gives guidance on how and when to perform an AI system impact assessment and how to
  document it. It also covers integrating the assessment with risk management and with an AI management system, such
  as one built to ISO/IEC 42001.
- **C:** Fits. ISO/IEC 23894 gives guidance on managing AI-related risk. It adapts the ISO 31000 risk management
  process for organizations that develop, deploy or use AI.
- **D:** This is the exception. ISO/IEC 42006 sets requirements for the bodies that audit and certify AI management
  systems. Larkfield's own management system is certified against ISO/IEC 42001, the requirements standard.

*The pattern:* Each ISO AI standard does one job. 22989 gives the vocabulary. 42001 states the management-system
requirements an organization is certified against. 42005 guides AI system impact assessments, and 23894 guides AI
risk management. 42006 sets requirements for the certification bodies themselves. Only 42001 is the standard an
organization's own AI management system is certified to. In a negative stem, confirm the three that fit first, then
name why the fourth does not. Lessons 8.5 and 8.6.

**Question 8** (ISO/IEC 22989 and the EU AI Act · hard · scenario · Larkfield, Month 18)

In Month 18, Larkfield's contract team rewrites its vendor questionnaire in ISO/IEC 22989's terms and labels Mirelle an
AI provider. Mirelle trains the models in its face-match kit and licenses the kit to banks across the EU; Larkfield
builds the kit into its own app. A Larkfield lawyer concludes that the questionnaire's label is what makes Mirelle the
identity check's provider under the EU AI Act. Which comment on the lawyer's reasoning is MOST accurate?

- **A.** Sound: an ISO/IEC 22989 role carries the duties of the Act's role of that name
- **B.** Unsound: the Act's definition, applied to what Mirelle does, makes it the provider
- **C.** Unsound: building the kit into its app makes Larkfield the identity check's provider
- **D.** Unsound: the label binds Mirelle only once Mirelle signs the questionnaire

**Answer: B.**

- **A:** ISO/IEC 22989 names stakeholder roles, AI provider among them, as shared vocabulary; it sets no legal duties.
  A word that matches the Act's term does not import the Act's obligations. So the reasoning fails, even though
  Mirelle is in fact the provider.
- **B:** Correct. Under the EU AI Act a provider develops an AI system, or has it developed, and places it on the
  market under its own name or trademark (Art. 3(3)). Mirelle trains the kit's models and supplies its own kit to
  banks, which is developing it and placing it on the market under its name. So the definition, not the label, makes
  it the provider.
- **C:** Larkfield neither develops the check nor has it developed: it licenses Mirelle's kit and uses it in its app
  under its own authority, which makes it the deployer (Art. 3(4)). Building a bought kit into an app is use here, so
  the provider's duties stay with Mirelle.
- **D:** Roles under the EU AI Act follow from what a party does, as the Act defines it. No contract or questionnaire
  creates or removes them, and a signature changes nothing about who the provider is.

*The pattern:* Standards and laws share words that carry different weight. ISO/IEC 22989's roles (AI producer, AI
provider, AI customer and others) are a vocabulary for standards and contracts. The EU AI Act's roles are legal
definitions with duties attached, and they follow from what each party does: who develops the system, who places it
on the market under its own name, who uses it under its authority. Read those facts from the scenario, never from a
label. An option that reaches the right conclusion for the wrong reason is still a trap, so check the reason as well
as the answer. Lessons 8.5 and 3.5.

## Domain II on one page

The exam mixes all of Domain II, so place each stem on this page before you read the options. The first three rows
are binding law (Sections 4 to 7), and one AI system can answer to all three at once. The next three bind no one on
their own (Section 8). They become binding only when a policy, a contract or a law adopts them, and a harmonized
standard gives a presumption only for the requirements it covers.

| Family | What to recall | Binds? | What the exam asks |
|---|---|---|---|
| Privacy law | GDPR, South Korea's privacy law, US state privacy laws | Yes | Whose data? Which role? |
| Other existing law | Intellectual property, equal treatment, consumer protection, product liability | Yes | Does an older law reach the AI use without naming it? |
| AI-specific law | The EU AI Act, South Korea's AI Basic Act, US state AI laws | Yes | Which risk tier, which role, which duty? |
| Harmonized standard | As of November 2026, one is cited under the EU AI Act: EN 18286, on quality management | A presumption, for what it covers | Which requirements does it cover? |
| ISO/IEC standards | 22989 the vocabulary; 42001 the management system you can be certified to; 42005 guidance on impact assessment; 23894 guidance on risk management; 42006 rules for certification bodies | Voluntary | What does it prove, and for whom? |
| Frameworks | The OECD AI Principles, definitions and classification framework; the NIST AI RMF, its Playbook, profiles and crosswalks | Voluntary | Whose list is it? An outcome or a method? |

*The question to ask first:* can this option bind anyone at all? An option that treats rows 4 to 6 as law, or a
certificate as approval of a product, is usually the trap.

## Section 8 and Domain II on the course map

Domain II is now complete. It holds privacy law (Section 4), the other laws that reach AI (Section 5), AI-specific
law (Sections 6 and 7), and the standards and frameworks (Section 8).

## Primary sources

- NIST AI 100-1, Artificial Intelligence Risk Management Framework (AI RMF 1.0), January 2023: sections 1.2.1 and
  1.2.2, Tables 1 to 4 (GOVERN 6.1, MAP 4.1, MEASURE 1.1, 2.4 and 3.2, MANAGE 3.1), section 6 (profiles),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST, AI Risk Management Framework page (the framework is being revised as of November 2026; companion resources),
  https://www.nist.gov/itl/ai-risk-management-framework
- NIST Trustworthy and Responsible AI Resource Center, crosswalk documents, https://airc.nist.gov/airmf-resources/crosswalks/
- OECD.AI, AI Incidents and Hazards Monitor methodology (definitions of AI incident and AI hazard),
  https://oecd.ai/en/incidents-methodology
- OECD Framework for the Classification of AI Systems, two-page overview,
  https://wp.oecd.ai/app/uploads/2022/02/Classification-2-pager-1.pdf
- OECD Recommendation of the Council on Artificial Intelligence, OECD/LEGAL/0449,
  https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449
- Regulation (EU) 2024/1689 (EU AI Act), Art. 3(3) and 3(4) (provider, deployer) and Art. 40(1) (harmonized
  standards), https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- European Commission, first harmonised standard supporting the AI Act published in the Official Journal (EN 18286),
  https://digital-strategy.ec.europa.eu/en/library/first-harmonised-standard-supporting-ai-act-published-official-journal
- ISO/IEC 42001:2023, AI management system, https://www.iso.org/standard/42001
- ISO/IEC 42005:2025, AI system impact assessment, https://www.iso.org/standard/42005
- ISO/IEC 42006:2025, requirements for bodies auditing and certifying AI management systems,
  https://www.iso.org/standard/42006
- ISO/IEC 22989:2022, AI concepts and terminology, https://www.iso.org/standard/74296.html
- ISO/IEC 23894:2023, guidance on AI risk management, https://www.iso.org/standard/77304.html

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
