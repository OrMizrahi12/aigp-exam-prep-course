# Lesson 12.5 · As is, fine-tuned, or with retrieval

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Decide stage, in the deployer's seat: the model is chosen (Lesson 12.3), and the organization
decides how to adapt it to its own use before anything is built around it.

**The idea.** The same general-purpose model can be put to work three ways. Each changes a different place (around
the model, inside it, or beside it), touches different data, and so moves the risk and the responsibility somewhere
new. A deployer chooses the build by asking four questions of each: what changes, what new data it touches, where the
risk moves, and who must test and record what.

## The customer assistant, built three ways

| | **As it comes** (system prompt and guardrails) | **Fine-tuned** (on past customer chats) | **With retrieval** (an index of approved documents) |
|---|---|---|---|
| **What changes** | Only around the model: the standing instructions and the filters on what goes in and out | Inside the model: its weights are trained further on the deployer's data | Beside the model: an index it searches at each request; the weights stay as supplied |
| **New data** | Customers' messages, passing through to the model's provider | The training set: past chats with names, arrears and health details | The documents in the index; no customer data if it is designed that way |
| **Where risk moves** | Confident answers about policies the model has never seen (confabulation) | Personal data repeated to someone else; the vendor's safety training weakened; erasure that cannot reach the weights | Stale, wrong or missing documents become confident wrong answers; the model can still stretch a passage |
| **Who answers** | The deployer for the assistant it offers; the model's provider for the model | The deployer for its tuned version and the data it trained on (see below) | The deployer for every document it puts in the index |
| **Test and record** | The instructions and filters, on the deployer's own questions | Safety and security controls tested again; whether the model can repeat a customer's data | That the right passage is found and that each answer matches its source; who owns each document, and its date |

NIST's Generative AI Profile (NIST AI 600-1) lists confabulation among the risks generative AI brings and asks to
reassess risk after fine-tuning or adding retrieval (MG-3.1-001, MG-3.1-003), to verify that fine-tuning does not
compromise safety and security controls (MS-2.7-008), and to review sources and check that fine-tuning or retrieval
data is grounded (MS-2.5-003, MS-2.5-005). The AI RMF asks deployers to map the risks of every component, third-party
data and software included (MAP 4.1).

## Who answers for a tuned model (EU, as of November 2026)

1. **Is the assistant offered under the deployer's own name?** Then the deployer is already its provider (a
   downstream provider, EU AI Act Art. 3(68)) in every build, and owes the duty to tell people they are talking to an
   AI (Art. 50(1), applying since 2 August 2026). Lessons 6.3, 6.10 and 12.1 teach this.
2. **Did the fine-tuning use more than a third of the compute that trained the original model?** That is the
   indicative line in the Commission's guidelines on general-purpose AI models (published 18 July 2025; adopted as
   C(2025) 7719 of 19 November 2025; not binding). Above it, the modifier becomes the provider of the modified model,
   with duties limited to its modification. The Commission notes that few modifications reach it today.
3. **Did the change make the system high-risk?** Then Art. 25(1) makes the one who changed it the provider of a
   high-risk system (Lesson 6.3). The high-risk rules apply to Annex III systems from 2 December 2027.
4. **Otherwise** the model's maker stays the model's provider, but its evaluations describe its original model: the
   deployer tests and records its own tuned version.

## At Larkfield (fictional): Month 4

With Aldermoor 5 chosen, Larkfield compares the three builds. **As it comes**, the model would answer from general
knowledge, and Larkfield's payment protection cover has exclusions no general model knows. **Fine-tuning** on the
contact center's past chats was set aside: the chats were collected to serve customers, not to train a model; a tuned
model cannot forget one customer on request; and every new policy wording would mean training again. **Retrieval**
was chosen, over approved documents only, with no customer data in the index. The lesson recommends one rule on top:
every document goes in with an owner and a review date, because a stale page is where this build breaks. In Month 9 a
table the index had missed produced a wrong answer about cover (Lesson 13.3): retrieval reduced the guessing without
ending it.

## The four traps

- **Retrieval assumed to end hallucination.** Grounding reduces made-up answers; the documents, the passages found and
  the answers still need checking.
- **Fine-tuning on customer chats without a purpose and lawful-basis check.** Data collected to serve customers needs
  a compatible purpose and a lawful basis before it trains a model (GDPR Arts. 5(1)(b), 6), and often a DPIA (Art. 35).
- **A fine-tuned model treated as the vendor's responsibility.** The vendor tested its original; the tuned version is
  the deployer's to test and record.
- **Erasure that reaches the index but not the weights.** An index entry can be deleted; a model that can still
  reproduce a person's data is still processing it (EDPB Opinion 28/2024), so erasure must reach the model too. In the
  United States, the FTC has ordered companies to delete models built on data they had no right to use (*Everalbum*,
  2021).

## Questions

**Question 1 (the opening question).** A Danish energy retailer wants its customer chat assistant to sound like its
own service agents. It plans to fine-tune a vendor's general-purpose model on three years of customer chat
transcripts, which include names, account details and payment problems. The project manager says the vendor remains
responsible for the model, so a short annex to the existing contract is all that is needed. What should the AI
governance lead do FIRST?

- A. Sign the annex, since the vendor stays the model's provider and owes its duties
- B. Remove names and account numbers from the chats, then send them for tuning
- C. Assess with privacy and legal whether the chats may be used for training
- D. Switch to retrieval, since grounding the answers ends the wrong ones

**Key: C.**
- A: The vendor's duties cover the model it supplies. The customer chats, the decision to train on them and the
  behavior of the tuned version are the retailer's: a contract annex cannot settle whether the data may be used, and
  the vendor's tests describe its original model, not the tuned one.
- B: Removing names and account numbers lowers identifiability, but the chats still describe identifiable customers
  and stay personal data. Pseudonymizing them first is a safeguard the assessment may choose; it does not answer
  whether training is a compatible purpose with a lawful basis, so it acts before assessing.
- C (correct): The chats were collected to serve customers, so training a model on them is a new use: its
  compatibility with the original purpose, its lawful basis and, at this scale, a data protection impact assessment
  are settled with privacy and legal before any transcript is used. That assessment comes before every other step.
- D: Retrieval grounds answers on chosen documents, which reduces made-up answers without ending them, and it would
  not meet the goal of sounding like the retailer's agents. Swapping the technique also skips the question the stem
  raises: whether the customer chats may be used at all.

**Question 2 (pause and answer).** A Belgian online bank fine-tuned a vendor's general-purpose model on past customer
chats for its assistant, which also uses retrieval over the bank's public help pages. A former customer asks the bank
to erase her personal data. The team deletes her chats from the chat archive and from the training data folder, and
confirms that the help pages say nothing about her. Which question MOST needs an answer before the bank confirms the
erasure?

- A. Whether the help pages in the retrieval index were reviewed in the past year
- B. Whether the tuned model can still reproduce her details from what it learned
- C. Whether the vendor removed her chats from its original model's training data
- D. Whether the erasure must be reported to the data protection authority in 72 hours

**Key: B.**
- A: Reviewing indexed pages keeps retrieval answers current and is good practice against stale documents, but the
  team has already confirmed the help pages hold nothing about her. Page freshness has no bearing on whether her
  personal data is gone.
- B (correct): Deleting the source files does not remove what the weights learned from them. The EDPB treats a model
  from which personal data can be extracted as still processing that data, so the bank must check whether the tuned
  model can reproduce her details and, if it can, make the erasure reach the model, for example by training again
  without her chats.
- C: The vendor's original model was trained before and apart from the bank's chats; her data entered only the bank's
  tuned version. Asking the vendor points the erasure at the one place her data never went.
- D: The 72-hour notification to the supervisory authority applies to personal data breaches. An erasure request is a
  data subject right answered to the person, without undue delay and at the latest within one month (extendable), and
  it is not reported to the authority.

**Question 3 (pause and answer, at Larkfield).** In Month 4, Larkfield compares three ways to build its customer
assistant on Aldermoor 5. A product manager argues that if Larkfield fine-tuned Aldermoor 5 on its own chats, using a
small fraction of the compute that trained it, the result would still be Aldermoor's model, covered by Aldermoor's own
tests. The assistant would still only answer customers' questions. Which statement about the fine-tuned option is MOST
accurate?

- A. Larkfield isn't the model's provider, yet must test and record its tuned version
- B. Larkfield becomes the provider of a new general-purpose model, with all its duties
- C. Aldermoor's tests still cover the tuned model, so usual monitoring is enough
- D. The assistant becomes a high-risk system, so a conformity assessment comes first

**Key: A.**
- A (correct): As of November 2026, the Commission's guidelines make a downstream modifier the provider of a modified
  general-purpose model only for a significant change, indicatively more than a third of the original training
  compute; a small fine-tune stays below that. Aldermoor's evaluations describe its original model, so Larkfield must
  test and record its tuned version before use.
- B: This overstates a small fine-tune. Under the Commission's guidelines (not binding), modifying a model makes the
  modifier its provider only above the indicative line of a third of the original training compute, and even then its
  duties are limited to the modification.
- C: This is the vendor trap. Aldermoor tested the model it released; fine-tuning changes the model's behavior and can
  weaken its safety controls, which is why NIST AI 600-1 asks deployers to verify safety after fine-tuning and to
  reassess risk for tuned third-party models.
- D: Answering customers' questions is not a listed high-risk use, so tuning the model does not by itself make the
  assistant high-risk. Article 25 turns a deployer into the provider of a high-risk system only when its change makes
  the system high-risk or substantially modifies one that already is.

## Key terms

- **System prompt:** standing instructions that the organization building on a generative model sends with every
  request, shaping how it answers.
- **Guardrails:** checks around a model that filter what goes in and what comes out, under rules the organization sets.
- **Fine-tuning:** further training an existing model on a smaller, task-specific data set to adapt its behavior.
- **Retrieval-augmented generation (RAG):** a technique in which a generative model is given relevant passages
  retrieved from a chosen knowledge source at the time of each request and grounds its answer on them.
- **Grounding:** tying a model's answer to the sources it was given, so that each claim can be checked against them.
- **Hallucination (confabulation in NIST's wording):** output from a generative model that is presented as fact but is
  false or unsupported by its sources.

## Primary sources (links only)

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(23), 3(68), 25(1) and 50(1), as amended by Regulation (EU)
  2026/1744: https://eur-lex.europa.eu/eli/reg/2024/1689/oj and https://eur-lex.europa.eu/eli/reg/2026/1744/oj
- European Commission, *Guidelines on the scope of the obligations for providers of general-purpose AI models*,
  C(2025) 7719 final, paras 57–66:
  https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act
- Regulation (EU) 2016/679 (GDPR), Arts. 5, 6, 12, 17, 33 and 35: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- EDPB Opinion 28/2024 on AI models: https://www.edpb.europa.eu/our-work-tools/our-documents/opinion-board-art-64/opinion-282024-certain-data-protection-aspects_en
- NIST AI 600-1, *Generative AI Profile*, July 2024 (confabulation, p. 4; MS-2.5-003 and MS-2.5-005, p. 31;
  MS-2.7-008, p. 33; MG-3.1-001 and MG-3.1-003, p. 42): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- NIST AI 100-1, *AI Risk Management Framework (AI RMF 1.0)*, Table 2, MAP 4.1, p. 27:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- US Federal Trade Commission, *Everalbum* proposed consent order, 86 FR 6888 (25 January 2021):
  https://www.govinfo.gov/content/pkg/FR-2021-01-25/pdf/2021-01430.pdf

*Indicator numbers are this course's: this lesson teaches IV.A.3.*
