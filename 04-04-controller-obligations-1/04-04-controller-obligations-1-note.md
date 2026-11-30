# Lesson 4.4 · Controller obligations, part 1: impact assessments, processors, transfers

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** When AI meets personal data, the **controller** (the organization that decides why and how the data is
processed) owes three duties under the GDPR, and all three are settled before any data moves, at the Design or Decide
stage of the AI life cycle. Handing the data to a vendor does not hand over the duties.

| Step the data takes | The duty | In one line |
|---|---|---|
| People → the controller | **1 · Assess first** | A data protection impact assessment (DPIA) before processing that is likely to be high risk |
| Controller → a processor | **2 · Contract every processor** | Only processors that can protect the data, each bound by a contract with the terms Art. 28 requires |
| Processor or controller → outside the EEA | **3 · A tool at every border** | Adequacy, or a safeguard such as standard contractual clauses, checked in order |

## Duty 1 · The DPIA: when it is due

| Question | Answer |
|---|---|
| When? | Before processing that is **likely to result in a high risk** to people's rights and freedoms (GDPR Art. 35(1)) |
| Always required for | (a) systematic and extensive evaluation of people, including profiling, on which decisions with legal or similarly significant effects are based; (b) special-category or criminal-offence data on a large scale; (c) systematic monitoring of a publicly accessible area on a large scale (Art. 35(3)) |
| Otherwise | National authorities publish lists; the European regulators' guidance treats **two or more** risk signals (scoring, automated decisions with significant effect, systematic monitoring, sensitive data, large scale, combined data sets, vulnerable people, new technology, blocking a right or a service) as the usual trigger (WP248 rev.01) |
| Who? | The **controller**. Others (a vendor, a consultant) can draft or help, and a processor must assist (Art. 28(3)(f)), but the controller stays accountable. The controller seeks its data protection officer's advice where it has one (Art. 35(2)) |
| What is in it? | A description of the processing and its purposes; whether it is necessary and proportionate; the risks to people; the measures against them (Art. 35(7)) |
| High risk still left? | **Prior consultation**: the controller consults the supervisory authority before starting, which answers with written advice within up to eight weeks, extendable by six (Art. 36). It advises; it does not approve a model |
| Afterwards | Reviewed at least when the risk changes (Art. 35(11)) |

**Other names, other laws.** The general term, not tied to one law, is a **privacy impact assessment** (PIA). In the
United States, as of November 2026, California's privacy regulations (in force since 1 January 2026) require a business
to conduct a **risk assessment** before processing that presents significant risk, for example using automated
decision-making technology for a significant decision such as lending.

**At Larkfield Financial (fictional).** All four AI systems needed a DPIA: the credit model (scores applicants and
declines some automatically, at scale), the hiring screener (evaluates job applicants), the customer assistant (new
technology, serving customers in arrears) and the identity check (biometric data, a special category). The credit
model's DPIA was updated in Month 4, before version 4 was trained (the developer's seat, Design stage); the screener and
the assistant had theirs in Month 5, before use (the deployer's seat, Decide stage).

## Duty 2 · The processor contract

A **processor** processes personal data on the controller's behalf and on its instructions. The controller may use only
processors that can protect the data as the GDPR requires, and must bind each one by a contract (Art. 28(1), (3)). The
contract states the subject, duration, nature and purpose of the processing, the types of data and of people, and that
the processor:

| Term | What it says |
|---|---|
| Instructions | Processes only on the controller's documented instructions, including on transfers |
| Confidentiality and security | Its staff are bound to confidentiality; it takes the Art. 32 security measures |
| Sub-processors | Engages another processor only with the controller's written permission, on the same terms (Art. 28(2), (4)) |
| Help | Assists with people's rights requests and with security, breach notification, DPIAs and prior consultation (the rights and the breach duties themselves: lesson 4.5) |
| At the end | Deletes or returns the data, as the controller chooses |
| Audits | Gives the information needed to show compliance and allows audits and inspections |

**The AI-vendor trap.** A processor that decides its own purposes for the data, such as training its own model on the
client's data, is treated as a **controller** for that processing (Art. 28(10)). That is why Larkfield's Month 5 contract
with Aldermoor, the assistant's model provider, rules out training on Larkfield's data.

## Duty 3 · Data across borders: the transfer check, in order

Personal data may leave the European Economic Area only with a tool the GDPR accepts (Art. 44). Check in this order:

1. **Is it a transfer?** Sending data, or making it available, to a recipient outside the EEA. **Remote access** from a
   third country counts, even when data is only displayed on a screen for support (EDPB Guidelines 05/2021).
2. **Adequacy?** Has the Commission found that **this country** (or this sector) protects **this data** adequately
   (Art. 45)? Read the exclusions.
3. **If not, a safeguard** (Art. 46): standard contractual clauses (Commission Decision (EU) 2021/914), binding corporate
   rules for a group, and others, with an assessment of the destination's law and extra measures where needed (the
   *Schrems II* judgment, C-311/18).
4. **Only then the narrow exceptions** (Art. 49), such as explicit consent after being told of the risks.

**Larkfield's two borders, as of November 2026.**

| Data | Border | Tool |
|---|---|---|
| EU applicants' CVs, scored in Sievewell's UK region (hiring screener) | EU → United Kingdom | The UK adequacy decision, renewed in December 2025, runs to 27 December 2031. Sievewell's processor contract is still needed: adequacy settles the border, the contract binds the processor |
| EU customers' chats, viewable by Aldermoor's support engineers in the United States (customer assistant; the model runs in Aldermoor's EU region) | EU → United States (remote access) | The EU-US Data Privacy Framework if Aldermoor is certified (an adequacy decision in force, under appeal at the Court of Justice, case C-703/25 P); otherwise standard contractual clauses with a transfer assessment |
| (none) EU credit data to Korea | — | Korea's adequacy decision excludes personal credit information processed by entities supervised by the Financial Services Commission, so such a transfer would need another tool. Larkfield sends none: each credit model variant trains in its own region |

## The exam angle and the trap

Three traps carry most wrong options on this indicator:
1. **The vendor's paperwork** standing in for the controller's own DPIA.
2. **An assessment after launch**: the DPIA is due before the processing.
3. **A transfer judged by where the servers are**: access from abroad is a transfer too.

Also watch: prior consultation brings advice, never an approval; an adequacy decision can exclude some data; a processor
contract is not a transfer tool.

## Key terms

- **Data protection impact assessment (DPIA)**: the assessment the GDPR requires of a controller before processing
  that is likely to result in a high risk to people's rights and freedoms.
- **Privacy impact assessment (PIA)**: a general assessment of how a project or system affects individuals' privacy
  and what measures reduce the risk; not tied to one law.
- **Processor**: an organization that processes personal data on behalf of a controller and on its instructions.
- **Cross-border data transfer**: sending personal data, or giving access to it, from one jurisdiction to another;
  many privacy laws allow it only with an approved mechanism.
- **Adequacy decision**: a decision by the European Commission that a country, territory or sector outside the EEA
  protects personal data to a standard essentially equivalent to the EU's, so data can go there without further
  authorization.
- **Standard contractual clauses (SCCs)**: contract terms adopted by the European Commission that an exporter and an
  importer sign to protect personal data sent outside the EEA where no adequacy decision applies.

## The question from the lesson

**A Portuguese insurer plans to let a vendor's AI model score every insurance claim for likely fraud. Claims the model
flags are held for several weeks while staff investigate. The vendor hosts the model in the EU and has carried out its
own risk assessment. The project lead wants to launch next month. What should the insurer do FIRST?**

- A. Rely on the vendor's risk assessment, since the vendor built and hosts the model. *Wrong.* The insurer decides why
  and how claims are scored, so it is the controller, and the DPIA is its duty. The vendor's assessment covers its
  product, not this use, and is input only.
- **B. Carry out its own data protection impact assessment before any claim is scored. Correct.** Automated scoring of
  every claim, with flagged claims held for weeks, is an evaluation of people driving decisions with significant
  effects, a case where a DPIA is always required, before the processing starts.
- C. Launch on schedule and assess the impact once results show the real risks. *Wrong.* A DPIA comes before the
  processing; the later review when risk changes comes on top of it, never in its place.
- D. Ask the supervisory authority to approve the model before it goes into use. *Wrong.* The authority is consulted
  only when high risk remains after the DPIA's measures, and it gives advice; it does not approve models.

## Pause and answer

**1. A Dutch hospital group hires a software firm to train a model that predicts missed appointments. The firm will use
the hospital's patient booking records only on the hospital's behalf. Under the GDPR, which term MUST their contract
include?**

- **A. The firm processes the records only on the hospital's documented instructions. Correct.** It is the core term of
  every processor contract (Art. 28(3)(a)) and what keeps the firm a processor.
- B. The firm owns the trained model and may license it to other hospitals. *Wrong.* Using the patients' data for its
  own business makes the firm a controller for that processing (Art. 28(10)).
- C. The firm carries out the impact assessment in the hospital's place. *Wrong.* The processor helps with the DPIA; the
  duty stays with the controller.
- D. The firm stores all of the records only on servers located in the Netherlands. *Wrong.* The GDPR sets no rule that
  data stay inside one EU country; data moves freely within the EEA.

**2. Larkfield Financial's customer assistant runs on the general-purpose model of Aldermoor Labs, a US company acting
as Larkfield's processor, in Aldermoor's EU region. Aldermoor's own support engineers in the United States can open EU
customers' chat logs on screen to fix faults. Nothing is copied or stored in the United States. Which statement BEST
describes the position under the GDPR?**

- A. No transfer occurs, because the chat logs stay stored only on servers in the EU. *Wrong.* Remote access from a
  third country counts as a transfer, even view-only, wherever the data is stored.
- B. No transfer occurs, because Aldermoor acts only as Larkfield's processor. *Wrong.* A processor's access from
  outside the EEA is still a transfer; the EDPB's own example is a third-country processor accessing EU data for support.
- **C. A transfer occurs, so it needs an adequacy decision or another approved tool. Correct.** The EU-US Data Privacy
  Framework if Aldermoor is certified (under appeal as of November 2026), otherwise standard contractual clauses with an
  assessment of the destination's law.
- D. A transfer occurs, but the processor contract alone is enough to cover it. *Wrong.* An Art. 28 contract governs
  what the processor may do; it is not a transfer tool under Arts. 45 to 49.

## Coming in part 2 (lesson 4.5)

This lesson covered what a controller settles before its data moves. Part 2 follows the data into use: data subject
requests (including those that reach a model), automated decisions under Article 22 and the explanations owed,
personal data breaches (Arts. 33–34), and records (the record of processing activities, Art. 30, and accountability,
Art. 5(2)).

## Primary sources

- GDPR, Regulation (EU) 2016/679, Arts. 28, 35, 36, 44–46 and 49, http://data.europa.eu/eli/reg/2016/679/oj
- Article 29 Working Party, Guidelines on Data Protection Impact Assessment, WP248 rev.01 (endorsed by the EDPB),
  https://ec.europa.eu/newsroom/article29/redirection/document/47711
- EDPB, Guidelines 05/2021 on the interplay between Article 3 and Chapter V of the GDPR, version 2.0,
  https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052021-interplay-between-application-article-3_en
- European Commission, adequacy decisions (list, including the United Kingdom renewal of December 2025),
  https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en
- Commission Implementing Decision (EU) 2022/254 (Republic of Korea), Art. 1(2), http://data.europa.eu/eli/dec_impl/2022/254/oj
- Commission Implementing Decision (EU) 2023/1795 (EU-US Data Privacy Framework), http://data.europa.eu/eli/dec_impl/2023/1795/oj ;
  appeal C-703/25 P, http://data.europa.eu/eli/C/2025/6610/oj
- Standard contractual clauses, Commission Implementing Decision (EU) 2021/914, http://data.europa.eu/eli/dec_impl/2021/914/oj
- California Privacy Protection Agency, regulations on risk assessments and automated decisionmaking technology
  (Cal. Code Regs. tit. 11, § 7150), https://cppa.ca.gov/regulations/ccpa_updates.html

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
