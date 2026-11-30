# Lesson 9.7 · Documenting design and build

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Design and Build stages, in the developer's seat (Domain III). Lessons 9.2 to 9.6 each produced
decisions: the use case, the impact assessment, the design chain, oversight and thresholds, the risks and their
treatment. This lesson turns them into one record. Lesson 10.6 documents training and testing; lesson 11.1 builds the
model card at release.

**The idea.** A **design record** is written as each decision is made, because a reason written down months later is
only a guess. Every entry says four things: what was decided, why (with the assumptions behind it), what was
rejected, and who decided, when. The record is the single source; each later reader gets a document drawn from it.

## What the design record holds

| Section | What is recorded | Larkfield's credit model v4 (fictional) | Lesson |
|---|---|---|---|
| Use case and purpose | The problem, intended purpose, users, people affected, success measures, the go or no-go decision | UC-005, owned by lending: estimate the risk of default within 12 months | 9.2 |
| Impact assessment | Scope, people heard, harms rated, measures, residual risk and who accepted it, review triggers | Repaired in Month 4: Korea, the appeal route and older applicants added | 9.3 |
| Requirements and architecture | What the system must and must never do, with a measure and an owner for each; what is built or bought | A specific reason for every decline; the fairness trigger 0.80; built in house | 9.4 |
| Model choice | The model chosen, the reason, what the choice rests on, the options rejected | Decision trees (gradient boosting) over a points scorecard, which is kept as the fallback | 9.4 |
| Oversight and thresholds | Who reviews what, metrics and their thresholds, feedback and controls | Refer band 3.5% to 8% to underwriters; human review of any automatic decline on request | 9.5 |
| Risks and treatment | Each risk rated, treated in order, its owner, the residual risk signed off | R-01 to R-05 on the register | 9.6 |
| Build log | Every model version with its code, data and settings, so it can be rebuilt | Larkfield's AI policy: every version logged; builders never validate their own model | 9.7 |

**Two entries from Month 4, as the lesson opens them.** *Model choice:* decided, gradient-boosted decision trees;
why, they were expected to rank risk better; rests on, feature attribution giving every score its top reasons;
rejected, the points scorecard, kept as the fallback; who and when, data science, Month 4. *Trade-offs:* the date of
birth is kept only for the age check and fairness testing, stored apart from the model's inputs; three features
were cut from version 4, and the reasons are kept for whoever retrains the model next.

## Why it is kept

| Reason | What asks for it (checked 27 November 2026) |
|---|---|
| Compliance, EU | EU AI Act Art. 11(1): a high-risk system's technical documentation is drawn up before it is placed on the market or put into service and kept up to date; Annex IV point 2(b) asks for the design specifications, "the key design choices including the rationale and assumptions made" and the trade-offs made to meet the requirements. As of November 2026 these rules apply to credit scoring (Annex III) from 2 December 2027; Larkfield's story is set after that date. The design record fills the technical-documentation folder of the compliance file from Lesson 6.6. |
| Compliance, US framework | NIST AI RMF 1.0: teams document the risks and potential impacts of what they design and build (GOVERN 4.2); a system's knowledge limits and how people may use and oversee its output are documented (MAP 2.2); the model is explained, validated and documented (MEASURE 2.9). Voluntary. |
| Compliance, South Korea | AI Basic Act Art. 34(1): an operator providing high-impact AI prepares and keeps documents that verify the safety and trustworthiness measures it took. |
| Compliance, standard | ISO/IEC 42001, clause 7.5: documented information is created, updated and controlled (its sub-clauses are "General", "Creating and updating documented information" and "Control of documented information"). |
| Risk | A record of what each feature is meant to measure lets testers trace a bad number to its cause: Larkfield's Month 6 test found applicants aged 60 and over approved at 0.76 of the rate of others, and the cause was a design choice that treated pension income as unstable. |

## Who reads it later, and what each one gets

| Reader | What they need | The document they get |
|---|---|---|
| The next team (retraining, maintaining) | Why each choice was made, so it is not undone by accident | The whole record |
| Validators (Larkfield: Ilse Vermeulen's team) | Each choice and its evidence, to challenge it | The whole record, with the test reports |
| Internal audit | Proof that the process ran ("if it isn't documented, it didn't happen") | The record and its history |
| A regulator or notified body | Evidence of compliance | The technical documentation |
| Deployers (Larkfield's own credit teams in the US and Korea) | Intended use, performance and limits | The instructions for use and the model card |
| The affected person (an applicant) | A reason they can understand and contest | Notices and specific decline reasons, drawn from the record; they never see the record itself |

## Who keeps it, and how it stays current

- **A named keeper for every document** (Larkfield's AI policy, documentation rule) and **nothing ships without its
  file**.
- **Every change versioned and dated, with its author**; the record **reviewed at each stage gate**; its entries
  **reopened whenever the model goes back to the Data stage** (good practice, in line with ISO/IEC 42001 clause 7.5).
- **EU retention:** the provider keeps the technical documentation for **10 years** after the system is placed on the
  market or put into service (Art. 18(1)); a provider that is a financial institution keeps it with the documentation
  it already keeps under EU financial-services law (Art. 18(3)), which is what Larkfield does.

## The traps

1. **Documentation written after the fact.** A record rebuilt from memory at release is a guess with a date on it.
   A signature dates the write-up, not the decisions.
2. **A model card that hides limitations.** Showing the strengths and leaving out weak groups and known limits
   defeats the reason the card exists. Larkfield's card lists thin credit files and self-employed income as limits.
3. **Records nobody owns.** With no keeper and no versions, a record goes stale and its readers rely on different
   copies. Larkfield's own internal audit in Month 17 found risk entries not reviewed since Month 8.

## Key terms

- **Design record**: the developer's running account of an AI system's design and build: each decision with its
  reasons and assumptions, the options rejected, and who decided and when, kept current by a named keeper; the
  documents each reader receives are drawn from it.
- **Model card**: a short document that describes a model's intended use, performance across conditions and groups,
  limits and ethical considerations.
- **Technical documentation**: the documents a provider draws up before a high-risk system is placed on the market to
  show how it meets the requirements, kept up to date.
- **Documented information** (ISO/IEC 42001): information an organization must control and maintain, together with
  the medium that holds it; it covers the management system's documents and the records that show results achieved.

## Questions

### Question 1 (the opening case)

A health-tech company in Germany built a model that flags patients for follow-up calls. Its team settled the design
choices in meetings and chat threads and wrote none of them down. Three weeks before release, the product manager
asks an engineer to write the design documentation from memory, signed and dated, for the release file. What is the
BEST response from the AI governance lead?

- A. Accept the write-up as long as the engineer signs and dates it before release
- B. Rebuild it from dated evidence, flag gaps, and document new choices as made
- C. Skip the write-up and let the model card summarize the design for readers
- D. Leave the design documentation to the hospitals that will deploy the model

**Key: B.**

- A (wrong): a signature dates the write-up, not the decisions. Documentation written from memory after the fact
  cannot show the reasons that drove each choice when it was made, and it presents guesses as if they were the
  record.
- B (right): a design record is trustworthy only when it rests on evidence made at the time. Rebuilding from dated
  sources such as meeting notes, tickets and test plans, flagging what cannot be confirmed, and documenting each
  later decision when it is made repairs the gap honestly and fixes the cause.
- C (wrong): a model card is a short summary drawn from the record for its readers at release. It cannot replace the
  record of design choices, their reasons and the options rejected, which validators, auditors and authorities rely
  on.
- D (wrong): documenting the design is the developer's job, because only the developer made the design choices.
  Deployers document their own use of the system; they cannot say why the builder chose what it chose.

*The pattern:* design and build are documented as decisions are made. When there is no record, rebuild it honestly
from dated evidence, flag the gaps and change the process; never produce a polished document after the fact. Watch
for a signature, a summary such as a model card, or another party's documents offered in place of the developer's
own record.

### Question 2 (pause and answer)

Suppose that in Month 5, the design decisions for version 4 of Larkfield Financial's in-house credit model sit in one
file on the data science team's shared drive. Whoever needs to change an entry edits the file directly, and each save
replaces the text that was there before. Model validation will challenge the model in Month 6, and the credit teams
in the United States and Korea will rely on its documented limits. Which change is BEST?

- A. Give the file one responsible owner, and keep every earlier version with its date
- B. Lock the file at the release gate, and start a new file for any later change
- C. Give each reader a copy of the file, and email them each change as it is made
- D. Move the decisions into the model card, and publish it again with every release

**Key: A.**

- A (right): one owner answers for keeping the record current, and earlier versions with their dates let validators
  and auditors see what changed, when and from what. The EU AI Act asks for technical documentation kept up to date
  that describes relevant changes through the system's life (Art. 11(1), Annex IV point 6); NIST asks for
  documented, clear responsibilities (GOVERN 2.1).
- B (wrong): locking the file at release tempts because it stops silent edits later. But until the gate, entries are
  still overwritten with no one answering for them, and afterwards the history splits across files. The record has to
  change with the model, for example at a retraining, and EU technical documentation must be kept up to date.
- C (wrong): copies sent to each reader drift apart as emails are missed, so validators and the credit teams end up
  relying on different versions, and the source file still loses its earlier text. One controlled record, with
  documents drawn from it for each reader, avoids that.
- D (wrong): a model card is a short summary drawn from the record for readers at release. It cannot hold every
  decision, reason and rejected option, so moving the record into it would leave validators and auditors without the
  detail and without the history of how the decisions changed.

*The pattern:* read how the record is kept. Anyone edits it and each save erases the earlier text, so there is
neither an owner nor a history: records nobody owns go stale, and records that overwrite themselves lose the evidence
of what changed. As of November 2026, the EU AI Act's high-risk rules apply to credit scoring from 2 December 2027
(Larkfield's story is set after that date). Wrong options freeze the record, multiply it into copies, or replace it
with a summary.

## Video chapters

- **0:00** The design record
- **0:28** A case to start
- **1:00** One record, as you decide
- **2:25** Why it's kept
- **3:43** Who reads it, who keeps it
- **4:53** Exam angle and the opening case
- **5:32** Pause and answer
- **6:09** Summary and key terms

## Primary sources (links, not copies)

- EU AI Act, Regulation (EU) 2024/1689, Arts. 11, 18 and 113 and Annex IV, consolidated version of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1), GOVERN 2.1, GOVERN 4.2, MAP 2.2, MEASURE 2.9:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- South Korea's AI Basic Act (official English translation), Art. 34:
  https://www.law.go.kr/LSW/eng/engLsInfoR.do?lsiSeq=268543
- ISO/IEC 42001:2023, AI management system (catalogue page; the standard is sold by ISO):
  https://www.iso.org/standard/42001
- Mitchell et al., "Model Cards for Model Reporting" (2019): https://arxiv.org/abs/1810.03993
- Gebru et al., "Datasheets for Datasets" (Communications of the ACM, 2021): https://arxiv.org/abs/1803.09010

*Larkfield Financial is a fictional company used throughout this course. Indicator numbers are this course's.*
