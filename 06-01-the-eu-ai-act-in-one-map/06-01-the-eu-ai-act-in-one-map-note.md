# Lesson 6.1 · The EU AI Act in one map: scope, definitions, timeline

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Facts checked 27 November 2026 against the Official Journal
texts and the consolidated version of 27 July 2026.*

**The idea.** The **EU AI Act** (Regulation (EU) 2024/1689) is a regulation: it binds directly in every member state,
with no national law needed to switch it on. It sets harmonized rules for AI systems and general-purpose AI models and
grades AI systems by risk: the more a system can harm people's health, safety or fundamental rights, the heavier its
duties. It entered into force on 1 August 2024 but applies **part by part**, so the useful question is never "does the
Act apply yet?" but "does the part this duty belongs to apply yet?".

## The Act in one map (as of November 2026)

| Part of the map | Where in the Act | What it holds | Taught in |
|---|---|---|---|
| Scope and roles | Chapter I (Arts. 1–4) | Whom and what the Act reaches; definitions (AI system, provider, deployer, placing on the market); AI literacy | 6.1, 6.3 |
| Prohibited practices | Chapter II (Art. 5) | Uses banned outright: the unacceptable-risk tier | 6.4 |
| High-risk systems | Chapter III | Two routes in; requirements; duties of providers, deployers and others; conformity assessment | 6.5–6.8 |
| Transparency | Chapter IV (Art. 50) | Telling people they are dealing with AI or with AI-generated or manipulated output | 6.9 |
| General-purpose AI models | Chapter V | Duties of every model provider; extra duties for models with systemic risk | 6.10 |
| Governance and penalties | Chapters VII and XII | The AI Office, the European AI Board, national authorities; fines up to EUR 35 million or 7% of worldwide annual turnover, whichever is higher | 6.11 |
| Timeline (under all of it) | Art. 113 (and Art. 111) | Each part's date of application | 6.1 |

## The four tiers, and a separate track

1. **Unacceptable risk**: the prohibited practices.
2. **High risk**, by two routes: the **product route** (AI that is, or is a safety component of, a product under the
   EU laws in Annex I that needs third-party conformity assessment) and the **listed-use route** (the areas of Annex
   III, such as hiring and credit scoring, with an exception for systems that pose no significant risk).
3. **Limited risk (transparency obligations)**: chatbots, synthetic content, emotion recognition, biometric
   categorization.
4. **Minimal risk**: no new obligations (voluntary codes). Most AI sits here.

**General-purpose AI models are not a fifth tier.** They run on their own track beside the tiers: every provider of
such a model has baseline duties, and models with systemic risk carry extra ones.

## Whom the Act reaches: three tests (Art. 2(1))

| Test | Covered |
|---|---|
| 1 · Placed on the EU market or put into service in the EU? | The provider, **wherever it is established**, in the EU or in a third country |
| 2 · Is the deployer established or located in the EU? | The deployer |
| 3 · From outside the EU: is the system's output used in the EU? | The provider or deployer in the third country |

Also covered: importers, distributors, product manufacturers that put AI on the market with their product under their
own name, authorized representatives of non-EU providers, and affected persons located in the EU.

**Placing on the market** means making an AI system or general-purpose AI model available on the EU market for the
first time. **Putting into service** means supplying a system for first use directly to the deployer, or using it for
one's own purposes, in the EU, for its intended purpose.

**Outside the Act (Art. 2(3), (6), (8), (10)):** military, defence and national security uses; AI systems and models
developed and put into service solely for scientific research and development; research, testing and development
before a system is placed on the market or put into service (testing in real-world conditions is **not** excluded);
purely personal, non-professional use by individuals. Free and open-source systems are outside unless they are
high-risk, prohibited or covered by Article 50. The Act does not affect the GDPR, which keeps applying (lesson 4.1).

## The timeline, as amended (as of November 2026)

| Date | What applies | Source |
|---|---|---|
| 1 Aug 2024 | Entry into force (no obligations yet) | Art. 113 |
| 2 Feb 2025 | Chapters I and II: definitions, AI literacy, the prohibitions | Art. 113(a) |
| 2 Aug 2025 | General-purpose AI models, governance, notified bodies, penalties (fines on model providers only from 2 Aug 2026) | Art. 113(b) |
| 27 Jul 2026 | The AI Omnibus, Regulation (EU) 2026/1744, enters into force | Reg. 2026/1744 |
| **2 Aug 2026** | **General date of application**, including Article 50 transparency | Art. 113 |
| 2 Dec 2026 | Two new prohibitions: AI that generates sexual images of identifiable people without their consent, and AI that generates child sexual abuse material | Art. 113(a), as amended |
| **2 Dec 2027** | **High-risk rules for listed uses (Annex III)** | Art. 113(c)(i), as amended |
| **2 Aug 2028** | **High-risk rules for AI in products (Annex I)** | Art. 113(c)(ii), as amended |

**Superseded dates you will meet in older material:** 2 August 2026 for Annex III systems and 2 August 2027 for
Annex I systems. The AI Omnibus replaced both in July 2026.

**Grace period (Art. 111(2)).** A high-risk system placed on the market or put into service before its high-risk date
is caught only if its design changes significantly from that date (the Omnibus confirms that the grace covers every
unit of a type and model whose first unit was placed in time). Systems intended for use by public authorities must
comply by 2 August 2030 whatever happens. Example: a health insurer's pricing model, a listed use, in service in 2026
is caught only after a significant design change made from 2 December 2027. Other transitional deadlines: general-purpose
AI models placed on the market before 2 August 2025 comply by 2 August 2027; generative systems placed on the market
before 2 August 2026 mark their output (Art. 50(2)) by 2 December 2026.

## At Larkfield Financial (fictional)

| Larkfield's system | Role under the Act | Tier | Date its part applies |
|---|---|---|---|
| All four systems | Provider or deployer of AI systems | — | AI literacy since 2 Feb 2025 |
| Credit model (built in house) | Provider (puts it into service under its own name) and deployer (uses it) | High risk, listed use | 2 Dec 2027 |
| Hiring screener (bought) | Deployer; the vendor is the provider | High risk, listed use | 2 Dec 2027 |
| Customer assistant (on a third-party general-purpose model) | Provider of the assistant and its deployer (lessons 6.3, 6.9, 6.10 refine this) | Limited risk (transparency) | 2 Aug 2026 |
| Identity check (bought) | Deployer; the vendor is the provider | Minimal risk (verification only) | No new obligations |

Larkfield is established in Dublin, so the Act reaches it at the first two tests. Its story is set after all of these
dates: the rules already bind its credit model in the story.

## The trap

**"The AI Act was postponed."** Only the high-risk rules moved. The prohibitions, AI literacy, the general-purpose
model rules and the transparency duties kept their dates. On the exam, find the part of the Act the duty belongs to
first; its date follows. The second trap is any date written before July 2026.

## Questions (original, written for this course)

**1 · A case to start.** In November 2026, an online retailer in Germany launches a customer-service chatbot. It built
the chatbot on a vendor's general-purpose AI model and offers it under its own name. Its compliance officer has heard
that the EU AI Act was postponed. Which statement BEST describes the retailer's position under the Act?

- A. Its duties begin on 2 December 2027, when the postponed rules start to apply
- B. Its duty to tell people they are talking to an AI has applied since 2 August 2026
- C. Its duties began on 2 August 2025, with the rules for general-purpose AI models
- D. It has no duties under the Act, because its chatbot is not a high-risk AI system

**Key: B.**
- A: This treats the 2026 amendment as a delay of the whole Act. Regulation (EU) 2026/1744 moved only the high-risk
  rules, to 2 December 2027 for Annex III uses and 2 August 2028 for Annex I products; the transparency duties of
  Article 50 kept their date of 2 August 2026 (Art. 113).
- B: Correct. A system that interacts directly with people must be designed so that they are told they are dealing
  with an AI, unless that is obvious (Art. 50(1)). The retailer offers the chatbot under its own name, so it is the
  chatbot's provider, and as of November 2026 Article 50 has applied since 2 August 2026.
- C: The rules for general-purpose AI models (Chapter V, applying since 2 August 2025) bind the provider of the model,
  here the vendor. The retailer builds a system on that model; it does not provide the model, so those duties are not
  its own.
- D: Being outside the high-risk tier is not being outside the Act. A chatbot sits in the limited-risk tier, whose
  transparency obligations apply whether or not a system is high-risk (Art. 50), so the retailer still has a duty.

**2 · Pause and answer.** Larkfield Financial's credit model scores loan applicants in Ireland, the Netherlands and
Germany, a high-risk use listed in Annex III of the EU AI Act. An older training deck says the Act's high-risk rules
applied to it from 2 August 2026. As of November 2026, from which date do those rules apply to the credit model?

- A. 2 August 2026, the original date for listed high-risk uses
- B. 2 August 2027, the original date for high-risk products
- C. 2 December 2027, the current date for listed high-risk uses
- D. 2 August 2028, the current date for high-risk products

**Key: C.**
- A: 2 August 2026 is the date the original text set for Annex III systems. Regulation (EU) 2026/1744 replaced it in
  July 2026, so material that still gives it is out of date; 2 August 2026 remains only the Act's general date of
  application.
- B: 2 August 2027 was the original date for high-risk AI in products covered by Annex I, the product route. It never
  governed listed uses such as credit scoring, and the 2026 amendment has since replaced it as well.
- C: Correct. Evaluating the creditworthiness of natural persons or setting their credit score is a listed use (Annex
  III, point 5(b)). As amended, Article 113(c)(i) applies the high-risk rules to Annex III systems from 2 December 2027,
  as of November 2026.
- D: 2 August 2028 is the current date for the product route (Article 6(1) and Annex I; Art. 113(c)(ii)). A credit
  model is not a regulated product or its safety component; it comes in through the listed-use route, which has the
  earlier date.

**3 · Pause and answer.** Four organizations ask whether the EU AI Act reaches the AI they build or use. Which one is
MOST likely outside the Act's scope?

- A. A US software firm, with no EU office, that sells its loan-scoring system to banks in Italy
- B. A Brazilian retailer whose AI ranks job applicants for its own office in Paris
- C. An Irish hospital that uses a bought triage tool in its emergency department
- D. A Dutch university lab that builds a model solely for its own scientific research

**Key: D.**
- A: A provider that places an AI system on the EU market is covered whether it is established in the EU or in a third
  country (Art. 2(1)(a)). Having no EU office does not take the firm outside the Act; selling to banks in Italy brings
  it in.
- B: Providers and deployers in third countries are covered when the output of their system is used in the EU
  (Art. 2(1)(c)). The rankings are used to hire for the Paris office, so the Act reaches the retailer.
- C: A deployer established or located in the EU is covered (Art. 2(1)(b)). The hospital uses the tool under its own
  authority in Ireland, so the Act reaches it as a deployer.
- D: Correct. The Act does not apply to AI systems or models, or their output, specifically developed and put into
  service for the sole purpose of scientific research and development (Art. 2(6)). A lab building a model solely for
  its own research falls under that exclusion.

## Key terms

- **EU AI Act**: the European Union regulation that sets harmonized rules for AI systems and general-purpose AI models
  placed on the EU market, put into service or used in the EU, graded by risk.
- **Placing on the market**: making an AI system or general-purpose AI model available on the EU market for the first
  time.
- **Date of application**: the date from which a provision starts to bind; the AI Act entered into force on 1 August
  2024 and applies part by part on the dates of Article 113.
- **AI Omnibus**: Regulation (EU) 2026/1744, in force since 27 July 2026, which amended the AI Act and moved its
  high-risk dates.
- **General-purpose AI model**: an AI model, typically trained on large amounts of data at scale, that shows
  significant generality and can competently perform a wide range of distinct tasks.

## Primary sources (links, not copies)

- Regulation (EU) 2024/1689, Official Journal text (authentic): http://data.europa.eu/eli/reg/2024/1689/oj
- Consolidated version of 27 July 2026 (a reading aid, no legal effect):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- Regulation (EU) 2026/1744 (AI Omnibus), Official Journal text: http://data.europa.eu/eli/reg/2026/1744/oj
- European Commission, AI Act Service Desk, implementation timeline:
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act

Lesson 6.2 shows how to find each part of this map in the official text. Indicator numbers used in this course
(II.C.1, II.C.6) are this course's own.
