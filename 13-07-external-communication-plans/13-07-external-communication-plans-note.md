# Lesson 13.7 · External communication plans

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Monitor stage, in the deployer's seat, Month 13, day 4: a caching change in Larkfield's own
session code (not the model) mixed up the customer assistant's sessions (INC-006; Lesson 13.3). The incident record
is Lesson 13.5's; switching the tools off is Lesson 13.8's. This lesson is the communication: who is told what, when
and by whom.

**The idea.** One incident reaches several audiences, each with its own clock and its own needs, and they all compare
notes. So the plan is written before anything breaks, every message is written for its reader, and every version
tells one story.

## The plan, written before any incident

An **external communication plan** is a prepared plan of what an organization tells regulators, affected people,
customers and the public about an AI system or incident, when, how and by whom.

| Part of the plan | What it settles in advance |
|---|---|
| Audiences | The authority, the people affected, all customers, the public and the press, and the partners (vendors, providers) who must be aligned |
| Triggers | What brings each audience in (a personal data breach, a high risk to people, a service change, a press question) and who decides that it applies |
| Owners and approvals | Who drafts each message and who signs it off; one named spokesperson for the public |
| Channels | How each audience is reached (the authority's notification route, email, the app, the website, a press line) |
| Templates | Drafts prepared in calm weather: a regulator's notice, a plain-language customer message, a short public statement |
| Timing | Every legal clock written in, with its owner, and the order in which audiences hear |

Larkfield's AI incident standard of Month 3 already held the core: who is told, and by when (the authority, the
people affected and the provider, each on a clock). The other parts above are the course's illustration of what a
full plan adds.

## One incident, four audiences (Larkfield, fictional, INC-006)

What happened: for 6 hours 10 minutes, 37 customers saw another customer's payment-holiday status and part of their
loan details. A customer reported it in chat; the assistant's tools were switched off and the change was rolled back.

| Audience | What they need | By when | Larkfield's record, and the course's illustration |
|---|---|---|---|
| **The authority** (Larkfield's lead supervisory authority, Ireland's Data Protection Commission) | The legally required details: what happened, with roughly how many people and records; a contact point (the DPO or another); the likely consequences; the measures taken or proposed. Missing details may follow in phases | Without undue delay and, where feasible, within 72 hours of becoming aware | **Record:** notified 61 hours after Larkfield became aware, inside the limit |
| **The 37 customers** | In clear and plain language: what happened, what it means for them, what Larkfield has done, whom to contact, and advice on how they can protect themselves | Without undue delay, because Larkfield judged the risk to them high | **Record:** told directly. **Narrator's recommendation:** send the message by email, outside the chat, since the chat is the channel that leaked |
| **All customers** | A short, honest service notice in proportion: what happened, that the people affected have been told, what still works while the tools are off | As the plan sets it (no legal clock) | **Illustration only:** the case record holds no notice to all customers |
| **The public and the press** | One spokesperson, one approved statement, the same facts the authority received, and no blame placed before the cause is known | As the plan sets it (no legal clock) | **Illustration only:** the case record holds no press statement. The cause was Larkfield's own caching change, so a statement blaming the model's vendor would be wrong |

**Beside the four: the vendor and the provider.** Aldermoor processes the chats for Larkfield under a processor
contract, so the plan settles in advance who tells whom. Under the GDPR a processor must tell the controller of a
breach without undue delay; the controller notifies the authority and the people affected. Where a provider is
involved (a bought system), the plan also agrees the facts and the timing of each side's statements, so that nobody
blames a partner before the cause is known.

**Quick check.** Which two audiences have a legal clock? The authority (72 hours) and the people at high risk
(without undue delay). All customers and the press follow the plan's timing.

## The law, as of November 2026

- **GDPR Art. 33** (the authority). The controller notifies the competent supervisory authority without undue delay
  and, where feasible, within 72 hours of becoming aware, unless the breach is unlikely to result in a risk to people;
  later than 72 hours, it gives reasons for the delay (Art. 33(1)). The notice at least describes the breach (with,
  where possible, the categories and approximate numbers of people and records), names the data protection officer or
  another contact point, and describes the likely consequences and the measures taken or proposed (Art. 33(3)). Where
  not everything is known at once, information may be provided **in phases** without undue further delay (Art.
  33(4)). A processor tells the controller without undue delay (Art. 33(2)). Every breach is documented (Art. 33(5);
  Lesson 13.5).
- **GDPR Art. 34** (the people affected). When a breach is likely to result in a **high** risk, the controller tells
  the people affected without undue delay (Art. 34(1)), describing the breach in **clear and plain language**, with
  the contact point, the likely consequences and the measures (Art. 34(2)). No individual message is needed where the
  data were unintelligible to outsiders (for example, encrypted), where later measures mean the high risk is no longer
  likely, or where contacting people would take **disproportionate effort**, in which case a **public communication**
  or a similarly effective measure replaces it (Art. 34(3)). The authority can require the communication (Art. 34(4)).
- **EDPB Guidelines 9/2022 on personal data breach notification** (v2.0, adopted 28 March 2023): the first notice
  may say that more details will follow (para. 57); the message to individuals should, where appropriate, give
  specific advice on how they can protect themselves (para. 87); it should be a dedicated message, not part of a
  newsletter (para. 89); a press release or a blog post alone is not an effective way to tell the people affected
  (para. 90); and a controller should be wary of using a contact channel the breach compromised (para. 92).
- **A pending change.** As of November 2026 an EU proposal (the Digital Omnibus) would require notice to authorities
  only for high-risk breaches, within 96 hours, through a single entry point. It is still in the European
  Parliament's committees, so the 72 hours above stand.
- **EU AI Act** (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744). The customer assistant is not a
  high-risk system, so the serious-incident report (Art. 73) and the high-risk deployer's duty to tell the provider
  first and then the market surveillance authority (Art. 26(5)) do not bind it; INC-006 is a personal data breach, not
  a serious incident. What binds the assistant is Art. 50: telling people they are talking to an AI system, and the
  machine-readable marking of its replies. Art. 50(4) separately asks a deployer that publishes AI-generated text to
  inform the public on matters of public interest to disclose it, unless a person has reviewed or edited the text
  and someone holds editorial responsibility for it.
- **NIST AI Risk Management Framework** (NIST AI 100-1, United States, voluntary). GOVERN 4.3: practices enable the
  identification of incidents and information sharing (p. 24). MANAGE 4: risk treatments, including response, recovery
  and **communication plans**, are documented and monitored (p. 33). MANAGE 4.3: incidents and errors are
  communicated to relevant AI actors, including affected communities, and the processes for tracking, responding and
  recovering are followed and documented (p. 33).

## The five traps

- **Waiting for the full facts and missing the deadline.** The 72 hours run from awareness; details follow in phases.
- **Legal wording sent to customers.** The regulator's notice is written for a regulator; people need plain words,
  what to do and whom to contact.
- **Different stories to different audiences.** Reporters, regulators and customers compare notes; every version uses
  one set of facts.
- **A public statement that blames the vendor before the cause is known.** At Larkfield the cause was its own code.
- **No plan until the incident happens.** At hour one there is no time to decide who speaks or who approves.

## Questions

**Question 1 (the opening question).** A Spanish online travel agency finds that its booking assistant showed some
travelers other travelers' passport numbers. Its engineers know roughly how many travelers were affected, but the full
forensic report is a week away. The head of legal proposes waiting for the report, so that the authority and the
travelers receive one complete and accurate account. What is the BEST course of action?

- A. Wait for the forensic report, then send one complete account to everyone at once
- B. Notify the authority within 72 hours, add facts in phases, and tell the travelers
- C. Post a statement on the website now, and notify the authority once the report is in
- D. Notify the authority now, and tell the travelers only if the authority asks for it

**Key: B.**
- A: Waiting for complete facts is the trap the deadline is built against. As of November 2026 the GDPR's 72 hours run
  from awareness, and Article 33(4) lets information follow in phases, so a week's wait misses the deadline and leaves
  the travelers unwarned.
- B (correct): As of November 2026 the GDPR has the controller notify the authority within 72 hours where feasible,
  adding missing details in phases (Art. 33(1), (4)), and tell people directly without undue delay when their risk is
  likely high, as exposed passport numbers make it (Art. 34(1)).
- C: A website post does not tell people at high risk: a public communication replaces direct notice only when
  contacting them would take disproportionate effort (Art. 34(3)(c)), and the agency knows who they are. Holding the
  authority's notice for the report also misses the 72 hours.
- D: The controller itself judges the risk and tells people at high risk without undue delay. The authority may order
  a communication the controller has not made (Art. 34(4)), but its request is no precondition for the controller's
  own duty.

**Question 2 (pause and answer, at Larkfield, a hypothetical).** Suppose that in Month 13, after Larkfield has notified
the authority of the session mix-up in its customer assistant (INC-006), a journalist asks about the leak. A draft
statement blames "a fault in our AI vendor's model", although Larkfield told the authority that the cause was its own
caching change. What is Larkfield's BEST response?

- A. Issue the draft as written, since the assistant runs on its vendor's model
- B. Send the journalist the authority's notice, so the press gets the full facts
- C. Have the spokesperson give the approved statement, with the facts the authority has
- D. Let the agent who took the first report in chat answer, since that agent knows most

**Key: C.**
- A: Blaming the vendor before, or against, the known cause is a classic trap. Larkfield told the authority the cause
  was its own caching change, so the draft would contradict the regulator's file and wrongly accuse a supplier.
- B: Sharing the facts is right, but the authority's notice is written for a regulator and describes the people
  affected and their data; handing it to the press discloses more than the public needs, in the wrong language.
- C (correct): The plan gives the public one voice and one approved statement whose facts match what the authority was
  told, with no blame on the vendor. Every audience can compare notes, so every version must tell one story.
- D: The agent knows one conversation, not the whole picture, and was never named to speak for Larkfield. Letting
  whoever is nearest answer the press is how different audiences end up hearing different stories.

## Key terms

- **External communication plan:** a prepared plan stating what an organization tells regulators, affected people,
  customers and the public about an AI system or incident, when, how and by whom.
- **Personal data breach:** a breach of security leading to the accidental or unlawful destruction, loss, alteration
  or unauthorized disclosure of, or access to, personal data (GDPR Art. 4(12)).
- **Information in phases:** under the GDPR, breach details the controller gives the supervisory authority after its
  first notice, without undue further delay, when not everything could be known at once (Art. 33(4)).
- **Public communication (in place of individual notice):** under the GDPR, a public notice or similarly effective
  measure that replaces telling the people at high risk one by one, allowed only when contacting them would take
  disproportionate effort (Art. 34(3)(c)).
- **Lead supervisory authority:** the data protection authority of the EU member state where a controller has its main
  establishment, which handles its cross-border processing (for Larkfield, Ireland's Data Protection Commission).

## Primary sources (links only)

- Regulation (EU) 2016/679 (GDPR), Arts. 4(12), 33 and 34: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- EDPB Guidelines 9/2022 on personal data breach notification under GDPR, version 2.0, paras 56–57, 83–94:
  https://www.edpb.europa.eu/system/files/2023-04/edpb_guidelines_202209_personal_data_breach_notification_v2.0_en.pdf
- Regulation (EU) 2024/1689 (EU AI Act), Arts. 26(5), 50 and 73, as amended by Regulation (EU) 2026/1744:
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- NIST AI 100-1, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, January 2023, GOVERN 4.3 (p. 24),
  MANAGE 4 and 4.3 (p. 33): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Digital Omnibus proposal, procedure 2025/0360(COD) (pending):
  https://oeil.secure.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD)

*Indicator numbers are this course's: this lesson teaches IV.C.6.*
