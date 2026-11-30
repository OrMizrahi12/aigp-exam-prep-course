# Lesson 11.6 · Public disclosures: technical documentation, instructions for use, post-market monitoring plans

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Release stage, in the developer's seat, in Month 7 of Larkfield's story: credit model v4 has
passed its release gate (lesson 11.1). This lesson sorts the documents that leave Larkfield with the model: who
receives each one, in what form, and why. Lesson 6.6 taught the technical documentation and Annex IV, lesson 6.7 the
instructions for use (Art. 13), lesson 6.8 registration, post-market monitoring and serious incidents, lesson 9.7 the
design record and its readers, lesson 10.6 the test report. Lesson 11.7 assembles the whole development file;
Sections 12 and 13 take the deployer's seat, where these documents are used.

**The idea.** Every document that leaves has a reader and a reason. The **technical documentation** proves that a
high-risk system meets the EU AI Act; it stays with the provider and goes to an authority that asks for it. Each
**deployer** gets **instructions for use**, because its own duties run on them. The **public** gets the system's
entry in the **EU database**. The **affected person** hears from the deployer.

## Who gets what (Larkfield's credit model v4, Month 7, fictional)

| Reader | What it gets | Why | EU AI Act |
|---|---|---|---|
| **Deployers** (Larkfield's own credit teams) | Instructions for use, with the system; notice of planned changes and of corrective actions | To use, oversee and monitor the system as it was built to run | Arts. 13, 20(1), 26 |
| **Authority** (market surveillance) | The technical documentation and logs **on a reasoned request**; a report of every serious incident | To check compliance and act on incidents; it must keep what it receives confidential | Arts. 18, 21, 73, 78 |
| **The public** | The system's entry in the EU database | Transparency about which high-risk systems are on the market | Arts. 49(1), 71(4), Annex VIII Sec. A |
| **Applicants** (affected persons) | Notice that the system is used, and the reasons for a decision, **from the deployer** | They deal with the deployer, not the provider | Arts. 26(11), 86 |
| **Nobody outside** (stays inside) | The technical documentation itself, including the post-market monitoring plan | It is evidence, and it holds design detail and security tests | Arts. 11, 18, 72(3) |

**Quick check.** Who sees the full file? Only an authority that asks for it, since the file is evidence of
compliance, and the authority must keep it confidential (Arts. 21, 78).

## The instructions for use: what a deployer needs

A deployer of a high-risk system must use it according to its instructions for use, assign human oversight to people
with the competence, training and authority to do it, and monitor its operation on the basis of the instructions
(Art. 26(1), (2), (5)). It cannot do any of that blind, so the provider must supply instructions that are concise,
complete, correct and clear (Art. 13(2)). Art. 13(3) sets the minimum content.

| Art. 13(3) asks for | Version four's instructions (fictional) | Drawn from the technical file |
|---|---|---|
| The provider's identity and contact | Larkfield Financial, Dublin | General description |
| The intended purpose | Estimating whether an applicant defaults within 12 months | General description |
| Accuracy levels and metrics, and what can lower them | AUC 0.82; predicted defaults within 20% of actual in every segment | Tests and metrics |
| Performance for specific groups, where appropriate | Approval-rate ratios: aged 60 and over 0.88, women to men 0.94, non-nationals 0.91 | Performance and limits |
| Known risks and limits | Thin credit files; self-employed income | Performance and limits |
| The human oversight measures | The refer band, decided by an underwriter; a human review of an automatic decline on request | Risks and oversight |
| Changes pre-determined at the conformity assessment | Recalibration within the change plan | The change plan |
| Resources, expected lifetime, maintenance; how to collect and read the logs | Set out for the decision engine (not shown in the lesson) | General description |

Each line is drawn from the technical documentation; the documentation itself never travels with it. The same
instructions go to the credit teams in all three markets, so every underwriter works from the same limits. Deployers
also use the instructions for their own data protection impact assessment (Art. 26(9)), and a deployer of a credit
model uses them in its fundamental rights impact assessment (Art. 27).

**Other laws ask for the same hand-over.** As of November 2026, Colorado's 2026 law (SB 26-189, for decisions from 1
January 2027) requires a developer to give each deployer a general statement of intended uses and known harmful or
inappropriate uses, the categories of training data, known limitations, instructions for appropriate use, monitoring
and meaningful human review, and the information the deployer needs for its own notices, protecting trade secrets
and telling the deployer if anything is withheld; and to notify each deployer of material updates (C.R.S. 6-1-1702).
The group data science team builds the credit model only for the group's own lending, so Larkfield US receives the same
instructions as group policy.

## What stays inside, and why

- **The technical documentation** is drawn up before the system is placed on the market or put into service and kept
  up to date (Art. 11(1)); the provider keeps it for 10 years at the disposal of the national authorities (Art. 18(1)),
  and a financial institution keeps it with its financial-services records (Art. 18(3)). An authority receives it on
  a reasoned request (Art. 21(1)) and must treat it confidentially (Art. 78).
- **The post-market monitoring plan** is part of that documentation (Art. 72(3); Annex IV point 9). The provider's
  monitoring system must be based on it, collecting data on the system's performance in use, including what deployers
  report (Arts. 72(2), 26(5)). It is a duty, written before release. A financial institution may fold the plan's
  elements into the monitoring its financial-services rules already require (Art. 72(4)); it may not drop them.
  Larkfield's monthly calibration check (lesson 11.2) is the plan at work. The Commission's guidance and voluntary
  template for the plan are due by 2 September 2027 (Art. 72(3), as amended in 2026).
- **A reasoned choice.** Publishing the whole file "for trust" would also publish the income-gaming tests it records,
  a playbook for anyone who wants to game the score. The public gets the database entry instead.

## What the public sees

As of November 2026, the information a provider registers for an Annex III high-risk system is publicly available in
the EU database, easy to navigate and machine-readable (Art. 71(4)); only law-enforcement, migration, asylum and
border systems sit in a non-public section (Art. 49(4)). For each system the provider enters and keeps up to date
(Annex VIII Section A): its name, address and contact; the system's trade name; a description of the intended
purpose; a basic, concise description of the data used and the operating logic; the system's status; the member
states where it is offered; a copy of the EU declaration of conformity; and **electronic instructions for use**. So the
instructions for use become public; the technical documentation does not.

**South Korea** adds its own public step: an operator of high-impact AI posts the main points of its risk management,
explanation and user-protection measures, and the contact of the person overseeing the system, at its office or on its
website (AI Basic Act, Enforcement Decree Art. 27(1)). Larkfield Korea does so for the credit model.

**Other disclosures you met earlier.** Telling people they are talking to an AI system and marking generated content
(Art. 50) is lesson 6.9 (Larkfield, as provider of the customer assistant). A general-purpose AI model's provider gives
downstream providers the Annex XII information and publishes a summary of its training content (Art. 53(1)(b), (d)),
lesson 6.10. NIST's AI Risk Management Framework asks teams to document the risks and impacts of what they build and
communicate about them more broadly (GOVERN 4.2), to implement post-deployment monitoring plans (MANAGE 4.1) and to
communicate incidents to relevant AI actors, including affected communities (MANAGE 4.3).

## The traps

1. **The technical documentation published, or handed to a deployer whole.** It stays with the provider and goes to an
   authority on request; the deployer gets instructions, the public gets the database entry.
2. **Instructions for use that leave out limits, accuracy or human-oversight measures.** Art. 13(3) makes each one
   part of the minimum.
3. **A deployer assumed to manage without its provider's information.** Its use, oversight and monitoring all run on
   the instructions (Art. 26).
4. **The post-market monitoring plan treated as optional.** It is part of the technical documentation, written before
   release; a bank may integrate it, not drop it.

## Key terms

- **Technical documentation**: the documents a provider draws up before a high-risk system is placed on the market to
  show how it meets the requirements, kept up to date.
- **Instructions for use**: the information a provider gives deployers about a high-risk system's intended purpose,
  performance, limits, oversight measures and maintenance.
- **Post-market monitoring plan**: the provider's documented plan for collecting and analyzing data on a system's
  performance once it is in use, part of its technical documentation.
- **EU database** (for high-risk AI systems): the database the Commission sets up for the high-risk systems listed in
  Annex III: providers register themselves and their systems in it before placing them on the market, and
  public-authority deployers register their use; systems for critical infrastructure (Annex III, point 2) are
  registered at national level instead.

## Questions

### Question 1 (the opening case)

A software company in Austria provides a high-risk AI system that ranks job applicants for employers in the EU. A bank
that is about to deploy it for its own hiring asks the company for the system's full technical documentation,
including the test reports and risk records, and says it cannot meet its own duties as a deployer without them. The
company's product team must decide how to answer. What is the BEST response from the company?

- A. Send the full technical documentation, since the bank needs it for its own duties
- B. Give instructions for use with the purpose, accuracy, limits and oversight measures
- C. Decline, since a deployer's duties rest only on its own assessment of the use
- D. Publish the technical documentation online, so every client reads the same file

**Key: B.**

- A (wrong): the tempting option, because the bank's need is real. But the EU AI Act meets that need through the
  instructions for use (Art. 13); the full technical documentation is the provider's evidence of compliance, kept for
  the authorities and handed to them on a reasoned request (Arts. 18, 21). Sending the whole file is not what the
  deployer's duties require.
- B (right): a deployer must use the system according to its instructions, assign trained people to oversee it and
  monitor it on the basis of those instructions (Art. 26(1), (2), (5)). Art. 13(3) says what the instructions must
  contain at least: the intended purpose, accuracy levels and metrics, known risks, results for groups where
  appropriate, and the human oversight measures.
- C (wrong): a deployer cannot meet its duties without the provider's information: the Act ties its use, its
  oversight and its monitoring to the instructions for use (Art. 26), and the provider must supply them with the
  system (Art. 13(2)). A refusal leaves the bank unable to comply.
- D (wrong): the technical documentation is written for authorities and notified bodies to assess compliance (Art.
  11(1)) and holds test reports, risk records and design detail. The Act does not ask for it to be published; what
  becomes public for a high-risk system is its EU database entry (Art. 71(4), Annex VIII).

*The pattern:* a provider owes each deployer instructions for use complete enough to use, oversee and monitor the
system; the technical documentation proves compliance and goes to an authority that asks. The cue is a deployer asking
for "everything". BEST asks for the response that gives the deployer what its duties need through the instrument the
law designed for it.

### Question 2 (pause and answer)

Larkfield Financial is the provider of its in-house credit model, a high-risk AI system under the EU AI Act. In Month
7, just before v4's release gate, a product manager proposes leaving the post-market monitoring plan out of v4's
technical documentation: the data science team will run a monthly calibration check from Month 8 anyway, the manager
says, so a written plan would only describe it. What is the MAIN problem with the proposal?

- A. The Act makes the plan part of the technical documentation, drawn up before release
- B. The plan must also go into the public EU database, where applicants can read it
- C. The plan must first be approved by the financial supervisor as market authority
- D. Nothing, since a bank's financial-services rules replace the plan altogether

**Key: A.**

- A (right): the provider's post-market monitoring system must be based on a post-market monitoring plan, and that
  plan is part of the technical documentation (Art. 72(3); Annex IV point 9), which is drawn up before the system is
  placed on the market or put into service (Art. 11(1)). A planned check with no written plan in the file leaves
  the documentation incomplete.
- B (wrong): the EU database entry for an Annex III system holds the provider's details, the intended purpose, a brief
  description of data and logic, the declaration and the instructions for use (Annex VIII Section A); the monitoring
  plan is not on that list. It stays in the technical documentation.
- C (wrong): no regulator approves a credit-scoring system's documents in advance: the provider follows internal
  control, with no notified body and no prior approval (Art. 43(2), Annex VI). Annex VI does check that the
  post-market monitoring is consistent with the documentation, which is one more reason the plan must be in it.
- D (wrong): the tempting option, because a bank's governance rules do replace much of the quality management system.
  But they do not cover post-market monitoring (Art. 17(4)), and Art. 72(4) only lets a financial institution fold the
  plan's elements into the monitoring it already has, provided the protection is equivalent: the plan's content stays
  required.

*The pattern:* post-market monitoring is a provider duty and its plan is part of the technical documentation, so it
exists before release. Financial institutions get flexibility in where the plan lives, never an exemption from having
it. MAIN asks for the defect that makes the proposal fail on its own terms.

## Sources (primary; read on 27 November 2026)

- EU AI Act, Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744, consolidated version of 27 July 2026:
  Arts. 11, 13, 17(4), 18, 20, 21, 26, 27, 43(2), 49, 53, 71, 72, 73, 78, 86; Annexes IV, VI, VIII:
  http://publications.europa.eu/resource/celex/02024R1689-20260727 (Official Journal text:
  http://data.europa.eu/eli/reg/2024/1689/oj)
- Colorado SB 26-189, Session Laws 2026, ch. 131, C.R.S. 6-1-1702 and 6-1-1704:
  https://leg.colorado.gov/bills/sb26-189
- South Korea's AI Basic Act (Framework Act on the Development of Artificial Intelligence and the Creation of a
  Foundation for Trust), Art. 34, and its Enforcement Decree, Art. 27: https://www.law.go.kr
- NIST AI 100-1, AI Risk Management Framework 1.0 (2023), GOVERN 4.2 (p. 24), MANAGE 4.1 and 4.3 (p. 33):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's: this lesson covers III.C.6.*
