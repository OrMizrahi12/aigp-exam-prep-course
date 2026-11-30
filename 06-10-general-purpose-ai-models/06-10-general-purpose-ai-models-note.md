# Lesson 6.10 · General-purpose AI models and systemic risk

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The EU AI Act (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744) regulates
general-purpose AI models on their own track, beside the four risk tiers for AI systems. Every provider of such a
model owes four duties; a model with systemic risk owes four more. Companies that build systems on a model are
**downstream providers**: they are owed the model information they need, and they keep the duties of their own
systems.

**Model or system?** A model is what training produces; a system wraps it with an interface, rules and data so it does
a job (Lesson 2.5). A **general-purpose AI model** shows significant generality and competently performs a wide range
of distinct tasks, however it is placed on the market, so it can sit inside many systems (Art. 3(63), recital 97). The
risk tiers classify a system by its use; a model has no single use, so its duties follow the model.

**When (as of November 2026).** The model duties have applied since **2 August 2025**. The Commission's power to fine
model providers (up to 3% of worldwide turnover or EUR 15 million, whichever is higher; Lesson 6.11) has applied since
**2 August 2026**. Models placed on the market before 2 August 2025 must comply by **2 August 2027** (Arts. 113(b),
101, 111(3)). The July 2026 amendment did not change these dates.

## The two tiers of duties

| Tier | Duty | Where |
|---|---|---|
| **1 · Every provider** | Technical documentation of the model, its training, testing and evaluation results, kept up to date for the AI Office and national authorities on request | Art. 53(1)(a), Annex XI |
| | Information and documentation for downstream providers, enough to understand the model's capabilities and limitations and meet their own duties | Art. 53(1)(b), Annex XII |
| | A policy to comply with EU copyright law, including identifying and honoring text-and-data-mining opt-outs | Art. 53(1)(c) |
| | A sufficiently detailed public summary of the content used for training, on the AI Office's template (published 24 July 2025) | Art. 53(1)(d) |
| | A provider outside the EU appoints an authorized representative in the EU, by written mandate, before placing the model on the market | Art. 54 |
| **2 · Systemic risk** (on top of tier 1) | Notify the Commission within two weeks of meeting the threshold (it may argue its model is the exception) | Art. 52(1)–(3) |
| | Evaluate the model to the state of the art, including adversarial testing | Art. 55(1)(a) |
| | Assess and mitigate systemic risks at EU level | Art. 55(1)(b) |
| | Track, document and report serious incidents to the AI Office without undue delay | Art. 55(1)(c) |
| | Adequate cybersecurity for the model and its physical infrastructure | Art. 55(1)(d) |

**Which models have systemic risk.** A model with **high-impact capabilities** (matching or exceeding the most
advanced models), presumed when its cumulative training compute exceeds **10²⁵ floating-point operations**; or a model
the Commission designates, on its own initiative or after an alert from the scientific panel, using the Annex XIII
criteria (parameters, data, compute, modalities, benchmarks, reach: at least 10,000 registered business users in the
EU is presumed high impact). The Commission publishes a list and can update the threshold (Arts. 51, 52).

**The open-source break.** A model released under a free and open-source license, with its weights, architecture and
usage information public, skips the Annex XI documentation, the Annex XII information and the authorized
representative. It still needs the copyright policy and the training summary. A model with systemic risk gets no
break at all (Arts. 53(2), 54(6); recital 104).

**How providers show compliance.** The **General-Purpose AI Code of Practice** (10 July 2025; three chapters:
transparency, copyright, and safety and security, the last only for systemic-risk models) was assessed as adequate by
the Commission and the AI Board. Signing is voluntary; a provider that does not adhere to it shows other adequate means
until harmonized standards exist (Arts. 53(4), 55(2), 56).

## Down the chain

| | What the Act says | Where |
|---|---|---|
| **Downstream provider** | A provider of an AI system that integrates a model, its own or another company's | Art. 3(68) |
| Owed to it | The Annex XII information: intended tasks and the kinds of systems the model fits, acceptable-use policies, release date and distribution, how it interacts with other hardware and software, inputs and outputs and their size, integration means, the type and provenance of training data | Art. 53(1)(b), Annex XII |
| If withheld | A reasoned complaint to the AI Office | Art. 89(2) |
| Not owed to it | The training data itself, the Annex XI documentation kept for the authorities, any conformity assessment of the model | Art. 53(1)(a), (d) |
| Its own duties | Those of its own AI system: for example telling people they are interacting with an AI system, and marking generated content where Art. 50 applies; if it puts the system to a high-risk use, it is the provider of a high-risk system | Arts. 4, 50, 25(1)(c) |
| If it modifies the model | Fine-tuning is one way of modifying a model. The Commission's guidelines (content approved 18 July 2025, adopted as C(2025) 7719 final of 19 November 2025; not binding) make the modifier the provider of a new model only for a significant change, indicatively more than a third of the original model's training compute; its duties then cover only its modification. A modified systemic-risk model is presumed to keep systemic risk | Guidelines paras 57–68; recital 109 |

## Larkfield Financial (fictional)

**Aldermoor Labs**, San Francisco, provides **Aldermoor 5**, a general-purpose model it treats as having systemic risk
(presumed above the compute threshold). It notified the Commission and has an authorized representative in the EU, so
it owes both tiers. Larkfield builds its customer assistant on the model under its own name: it is the assistant's
**downstream provider** and its deployer (Lesson 6.3). In Month 4, Aldermoor offered its documentation for downstream
providers, and Larkfield's legal team checked Aldermoor's copyright policy and public training summary instead of
relying on a sales promise.

| Larkfield may rely on (from Aldermoor) | Larkfield owes itself |
|---|---|
| The downstream documentation: what the model is for, its limits, how to integrate it | Telling customers they are interacting with an AI system (Art. 50(1), as the assistant's provider) |
| The copyright policy and the public training summary, checked by its legal team | Marking generated text where Art. 50(2) applies |
| | Testing the assistant on its own policy questions before launch: Aldermoor's evaluations measured the model, and customers see answers shaped by Larkfield's own retrieval and filters (the narrator's decision, good governance) |

## Exam traps

1. **A general-purpose model is not itself a high-risk system.** High risk comes from a system's use; a system built
   on a model becomes high-risk only through a listed use or a regulated product.
2. **Fine-tuning does not make you a model provider by default.** Only a significant modification does, and then the
   duties cover the modification.
3. **The open-source break never covers a model with systemic risk**, and even without systemic risk it never covers
   the copyright policy or the training summary.

## Key terms

- **General-purpose AI model**: an AI model, typically trained on large amounts of data at scale, that shows
  significant generality and can competently perform a wide range of distinct tasks, whatever the way it is placed on
  the market.
- **General-purpose AI model with systemic risk**: a general-purpose model whose high-impact capabilities could have a
  significant effect on the EU market or on health, safety, rights or society, presumed when its training compute
  exceeds the Act's threshold, or designated by the Commission.
- **High-impact capabilities**: capabilities that match or exceed those of the most advanced general-purpose models.
- **Downstream provider**: a provider of an AI system that integrates an AI model, whether its own or one supplied by
  another company.
- **AI Office**: the European Commission body that supervises and enforces the rules on general-purpose AI models.
- **General-Purpose AI Code of Practice**: the voluntary code of July 2025 that providers can adhere to in order to show
  they meet their model duties.

## Questions

### 1 (the opening question)

A legal-tech company in Spain builds a contract-review assistant on a general-purpose AI model that a US developer
offers through an API. It adds its own case-law look-up, instructions and a chat window, and sells the assistant to
law firms under its own name. The model's training compute is above the EU AI Act's threshold for systemic risk. Which
statement BEST describes the company's position under the Act?

- A. It must notify the Commission, because the model is over the compute threshold
- B. It shares the systemic-risk duties, because its assistant runs on that model
- C. It is a downstream provider: it gets model information, owes its own duties
- D. It owes no duties under the AI Act, since the model's developer answers for it

**Key: C.**
- A: Notification is owed by the provider of the general-purpose model: under Article 52(1), the provider whose model
  meets the compute presumption notifies the Commission within two weeks. The legal-tech company places no model on
  the market; it builds a system on one, so the duty is not its own.
- B: The extra duties of Article 55 (model evaluation with adversarial testing, systemic-risk assessment and
  mitigation, serious-incident reporting, cybersecurity) bind the provider of the model with systemic risk. Building a
  system on that model does not move them onto the company.
- C: Correct. A provider of an AI system that integrates a model, its own or another company's, is a downstream
  provider (Article 3(68)). The model's provider must give it the information on capabilities and limitations set out
  in Annex XII (Article 53(1)(b)), and the company keeps the duties that attach to its own assistant as an AI system.
- D: This is blind reliance. The model provider's duties cover the model only. The company provides the assistant
  under its own name, so the duties for that system stay with it, such as AI literacy and, where it applies, telling
  people they are interacting with an AI system.

### 2

A US software company releases a small general-purpose AI model in the EU under a free and open-source license that
allows access, use, modification and distribution, and it publishes the model's weights, architecture and usage
information. Its training compute is far below the threshold at which the EU AI Act presumes systemic risk. Which
obligation under the Act still applies to the company?

- A. Draw up technical documentation of the model for the AI Office
- B. Make public a summary of the content used for training
- C. Give integration documentation to the providers that build on the model
- D. Appoint an authorized representative established in the European Union

**Key: B.**
- A: Article 53(2) lifts the technical-documentation duty of Article 53(1)(a) and Annex XI for a model released under a
  free and open-source license with public weights, architecture and usage information, as long as the model has no
  systemic risk.
- B: Correct. The open-source exemption does not reach the public summary of training content (Article 53(1)(d)) or the
  copyright policy (Article 53(1)(c)). Recital 104 explains why: publishing the weights reveals little about the
  training data or how copyright law was respected.
- C: Article 53(2) also lifts the duty to give providers that integrate the model the Annex XII information (Article
  53(1)(b)), for the same open-source models without systemic risk.
- D: Article 54(6) exempts such open-source models from appointing an authorized representative in the EU unless they
  present systemic risk. Without the exemption, a US provider would need one before placing the model on the EU market.

### 3

In Month 4, Larkfield Financial is choosing Aldermoor 5, a general-purpose AI model with systemic risk, as the model
under its customer assistant. Before signing, Larkfield's team lists what the EU AI Act entitles it to require from
Aldermoor as a downstream provider. Which item can Larkfield require from Aldermoor under the Act?

- A. Information on the model's capabilities and limitations for integrating it
- B. A copy of the full data set used to train the model
- C. A conformity assessment and CE marking for the model itself
- D. The full technical documentation Aldermoor keeps for the AI Office

**Key: A.**
- A: Correct. Article 53(1)(b) obliges every general-purpose model provider to give providers that integrate the model
  enough information to understand its capabilities and limitations and meet their own duties, with at least the Annex
  XII elements: intended tasks, acceptable-use policies, inputs and outputs, integration means, and the type and
  provenance of training data.
- B: The Act asks for a sufficiently detailed public summary of the content used for training (Article 53(1)(d)); Annex
  XII adds only the type and provenance of the training data. The data set itself is not owed, and trade secrets stay
  protected.
- C: Conformity assessment and CE marking belong to high-risk AI systems. A general-purpose model is not itself a
  high-risk system: the model track has its own duties, and none of them is a conformity assessment.
- D: The full Annex XI technical documentation is kept for the AI Office and national authorities, which receive it on
  request (Article 53(1)(a)). Downstream providers are owed the narrower Annex XII information.

## Primary sources (links only; checked 27 November 2026)

- EU AI Act, Regulation (EU) 2024/1689, Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj (Arts. 3, 51–56,
  89, 101, 111, 113; Annexes XI–XIII; recitals 97, 104, 109)
- Amending Regulation (EU) 2026/1744: http://data.europa.eu/eli/reg/2026/1744/oj
- The General-Purpose AI Code of Practice (European Commission): https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai
- Guidelines on the scope of obligations for providers of general-purpose AI models (European Commission, C(2025) 7719
  final, 19 November 2025; content approved 18 July 2025):
  https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act
- Template for the public summary of training content (European Commission, 24 July 2025):
  https://digital-strategy.ec.europa.eu/en/library/explanatory-notice-and-template-public-summary-training-content-general-purpose-ai-models

*Indicator numbers are this course's. This lesson covers II.C.4.*
