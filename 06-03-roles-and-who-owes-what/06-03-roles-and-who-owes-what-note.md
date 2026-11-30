# Lesson 6.3 · Providers, deployers, importers, distributors: who owes what

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The EU AI Act (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744) gives a legal role to
every party on an AI system's path into the EU market, and each role carries its own duties. The provider, which
shapes the design, owes the most. Roles are not fixed: a distributor, importer or deployer can become the provider.

**When the duties below apply (as of November 2026).** The high-risk duties apply from **2 December 2027** for the uses
listed in Annex III (hiring, credit scoring and the rest) and from **2 August 2028** for AI in products covered by
Annex I. Older material says 2 August 2026 and 2 August 2027: those dates were replaced in July 2026.

## The path into the EU market

| Role (Art. 3) | How an organization lands in it | Headline duties for a high-risk system |
|---|---|---|
| **Provider** (3(3)) | Develops a system, or has one developed, and places it on the EU market or puts it into service under its own name or trademark, paid or free | Meets the requirements; quality management system; documentation and logs; conformity assessment before market; EU declaration of conformity; CE marking; registration; corrective action; name and contact on the system (Art. 16) |
| **Authorized representative** (3(5)) | An EU-based party holding a written mandate from a provider established outside the EU | Checks that the declaration, documentation and conformity assessment exist; keeps them for the authorities for 10 years; answers and cooperates with them; ends the mandate if the provider breaks the rules (Art. 22). A non-EU provider must appoint one before making a high-risk system available |
| **Importer** (3(6)) | An EU-based party that places on the market a system bearing the name or trademark of a company established outside the EU | Before placing it: checks the conformity assessment, technical documentation, CE marking, declaration, instructions and the representative; does not place a system it has reason to think non-conforming; adds its own name and address; keeps copies 10 years (Art. 23) |
| **Distributor** (3(7)) | Any other party in the supply chain, besides the provider and the importer, that makes a system available on the EU market | Checks the CE marking, declaration and instructions; holds back a system it has reason to doubt; corrective action or informs the provider or importer (Art. 24) |
| **Deployer** (3(4)) | Uses a system under its own authority, outside purely personal use | Uses it according to the instructions for use; assigns human oversight to competent, trained people with authority; keeps input data under its control relevant and representative; monitors, and suspends use and informs the provider when a risk appears; keeps logs at least six months; as an employer, informs workers' representatives and the workers before use; tells people when an Annex III system makes or helps make decisions about them (Art. 26). Some deployers also run a fundamental rights impact assessment (Lesson 6.8) |
| **Product manufacturer** (Art. 25(3)) | Places a high-risk AI safety component on the market with its product, or puts it into service, under its own name | Is the provider of that AI, with every provider duty |

**Operator** is the Act's umbrella word for all of these: provider, product manufacturer, deployer, authorized
representative, importer and distributor (Art. 3(8)).

**Who the Act reaches (Art. 2(1), recap of Lesson 6.1).** A provider that places a system on the EU market or puts it
into service there, wherever it is established; a deployer established or located in the EU; a provider or deployer
outside the EU whose system's output is used in the EU; importers, distributors, product manufacturers and
authorized representatives; affected persons in the EU. Hosting a system outside the EU does not take anyone out.

## When someone else becomes the provider (Art. 25)

A distributor, importer, deployer or other third party becomes the provider of a high-risk system, with every
provider duty, if it:

1. puts its own name or trademark on a high-risk system already on the market (contracts may allocate the duties
   differently);
2. makes a **substantial modification** to a high-risk system and it stays high-risk; or
3. changes the **intended purpose** of a system that was not high-risk, a general-purpose AI system included, so that
   it becomes high-risk.

A **substantial modification** is a change after release that the provider's initial conformity assessment did not
foresee or plan, and that affects compliance with the requirements or changes the intended purpose (Art. 3(23)).
Changes a continuously learning system makes within limits set and assessed in advance are not one.

When a new provider steps in, the original provider is no longer the provider of that system, but it must cooperate:
since the July 2026 amendment, that includes technical documentation, known limitations and failure modes, and
targeted technical access for testing. This does not apply if the original provider clearly said the system must not
be changed into a high-risk one.

## The GDPR assigns roles differently

| | GDPR | EU AI Act |
|---|---|---|
| Roles | Controller · processor | Provider · deployer · importer · distributor (and the others above) |
| What decides the role | Who decides why and how personal data is processed | The system's path: whose name it carries, who places it on the market, who uses it |
| Sievewell (Larkfield's screener vendor) | Processor for Larkfield (applicants' data) | Provider of the screener |
| Larkfield | Controller | Deployer of the screener |

Both laws can apply to the same system at once, and both move a role when a party oversteps: a processor that sets
its own purposes becomes a controller for that processing (Lesson 4.4); a deployer that rebrands, substantially
modifies or repurposes into high risk becomes a provider.

## At Larkfield Financial (fictional)

Larkfield's story is set after 2 December 2027, so the high-risk rules bind it.

| System | Provider | Deployer | Also on the path |
|---|---|---|---|
| Credit model (high-risk) | Larkfield: puts it into service under its own name | Larkfield: its underwriters use it | No one else |
| Hiring screener (high-risk) | Sievewell Talent, London: a provider outside the EU | Larkfield | Sievewell's EU authorized representative. Sold directly as a service, so no importer or distributor |
| Identity check (minimal risk) | Mirelle Identity, Vilnius: an EU provider | Larkfield | No one else |
| Customer assistant (transparency duties) | Larkfield, a **downstream provider**: it builds the assistant on Aldermoor's model and offers it under its own name | Larkfield | Aldermoor Labs: provider of the general-purpose model, with its own EU representative |

Because Larkfield is the assistant's provider, the duty to design it so that people are told they are talking to an
AI system is Larkfield's (Art. 50(1), applying since 2 August 2026).

**Month 13: a new purpose for the screener.** HR's restructuring team used the screener to rank 120 collections
employees for redeployment, a purpose Sievewell never tested or stated. Ranking staff for redeployment is itself a
listed high-risk employment use. Does that make Larkfield a provider? A substantial modification includes a change
of intended purpose (Art. 3(23)), and recital 128 treats a system whose intended purpose changes as a new system that
needs a new conformity assessment, so the text points to yes, under Article 25(1)(b). The Commission's guidance on
substantial modification is still being prepared (November 2026), so this is the likely reading, not a settled rule.
What is certain either way: Larkfield broke its first duty as deployer, to use the system according to its
instructions (Art. 26(1)). The right response is to stop that use at once, because Larkfield cannot meet a provider's
duties on a model it cannot even retrain. The use was stopped, the employees were informed and people re-made the
decisions.

## The traps

1. **The deployer turned provider.** A party that rebrands a high-risk system, substantially modifies it, or puts a
   system (a general-purpose one included) to a high-risk use becomes its provider.
2. **The provider out of reach.** Being established outside the EU changes nothing if the system is placed on the EU
   market or its output is used in the EU; such a provider needs an authorized representative in the EU.
3. **Importer or distributor?** The importer is the EU party that first places a foreign-branded system on the EU
   market; anyone selling it on after that is a distributor.
4. **User is not a role.** The Act's term is deployer; "user" was the 2021 proposal's word (Lesson 6.2).

## Key terms

- **Provider**: under the EU AI Act, the party that develops an AI system or general-purpose AI model, or has one
  developed, and places it on the EU market or puts it into service under its own name or trademark, whether for
  payment or free of charge.
- **Deployer**: an organization or person that uses an AI system under its own authority in a professional capacity.
- **Importer**: under the EU AI Act, a party located or established in the EU that places on the EU market an AI
  system bearing the name or trademark of a party established outside the EU.
- **Distributor**: under the EU AI Act, a party in the supply chain, other than the provider or the importer, that
  makes an AI system available on the EU market.
- **Authorized representative**: under the EU AI Act, a party located or established in the EU that has accepted a
  written mandate from a provider established outside the EU to carry out the provider's obligations and procedures
  under the Act on its behalf.
- **Operator**: the EU AI Act's umbrella term for a provider, product manufacturer, deployer, authorized
  representative, importer or distributor.
- **Putting into service**: supplying an AI system for first use directly to the deployer, or using it for one's own
  purposes, in the EU, for its intended purpose.
- **Intended purpose**: the use for which the provider designs an AI system, including its context and conditions, as
  stated in its instructions, documentation and promotional material.
- **Substantial modification**: a change to an AI system after it is placed on the market or put into service that
  was not foreseen by the provider's conformity assessment and that affects its compliance or changes its intended
  purpose.
- **Downstream provider**: a provider of an AI system that integrates an AI model, whether its own or one supplied by
  another company.

## Exam-style questions (written for this course)

**1. (The opening question.)** Once the EU AI Act's high-risk rules apply, a bank in Portugal licenses a US vendor's
general-purpose AI assistant, sold for drafting emails and summaries. The bank's lending team sets the assistant up
to score consumer loan applicants, and the scores feed its credit decisions. The vendor's terms say nothing about
credit scoring. Which statement BEST describes the bank's role for this use?

- A. A deployer only, because the vendor developed the assistant
- B. The provider of a high-risk system, because it changed the purpose
- C. An importer, because it brought a US vendor's system into the EU
- D. Outside the high-risk rules, because the assistant is general-purpose

**Answer: B.**
- A: The bank does deploy the assistant, but that is not the whole answer. By setting a general-purpose system to
  assess creditworthiness, a use listed as high-risk, it changed the intended purpose so that the system became
  high-risk, and Article 25(1)(c) then treats the bank as the provider of that system as well.
- B (correct): Under Article 25(1)(c), a deployer that modifies the intended purpose of an AI system that was not
  high-risk, a general-purpose AI system included, so that it becomes high-risk, is considered its provider and takes
  on the provider duties of Article 16. Creditworthiness assessment of natural persons is listed in Annex III, point
  5(b).
- C: An importer is an EU-based party that places on the EU market a system bearing the name of a company established
  outside the EU. The bank places nothing on the market for others; it uses the assistant in its own lending, so the
  importer role does not fit.
- D: Article 25(1)(c) names general-purpose AI systems expressly. Being general-purpose is no shelter: once such a
  system is put to a listed high-risk use, the high-risk rules reach it, and the party that changed its purpose
  becomes its provider.

**2.** A company in Canada makes an AI system that grades students' exams, a high-risk use, and sells it under its own
brand. A company in Germany is the first to sell it in the EU, still under the Canadian brand. A reseller in Austria
then sells it on to schools. Which role does the German company hold under the EU AI Act?

- A. Importer, because it first places a non-EU-branded system on the EU market
- B. Distributor, because it sells the system on to others in the supply chain
- C. Authorized representative, because it acts for the Canadian company in the EU
- D. Provider, because it is the first company to sell the system in the EU

**Answer: A.**
- A (correct): Under Article 3(6), an importer is an EU-based party that places on the market a system bearing the
  name or trademark of a company established outside the EU. The German company is the first to put the
  Canadian-branded system on the EU market, so before doing so it must check the conformity assessment, documentation,
  CE marking and EU representative (Article 23).
- B: A distributor is any other party in the supply chain, besides the provider and the importer, that makes a system
  available on the EU market (Article 3(7)). Selling the system on describes the Austrian reseller; the German company
  is the first to place it on the market, which makes it the importer.
- C: An authorized representative holds a written mandate from the non-EU provider to carry out tasks on its behalf
  (Articles 3(5) and 22). Nothing in the scenario gives the German company such a mandate; buying a system and selling
  it on is a different role.
- D: A provider develops a system, or has it developed, and places it on the market under its own name or trademark.
  The system still carries the Canadian brand, so the Canadian company stays the provider; the German company would
  become one only by putting its own name on the system (Article 25(1)(a)).

**3.** Larkfield Financial uses Sievewell's hiring screener, a high-risk system under the EU AI Act, to rank job
applicants for its roles in the EU. Sievewell, based in London, is its provider. Which duty falls on Larkfield
itself, as the deployer?

- A. Carry out the conformity assessment before the screener is used
- B. Draw up the screener's technical documentation for the authorities
- C. Assign oversight to trained staff with authority over the rankings
- D. Appoint an authorized representative in the EU for Sievewell

**Answer: C.**
- A: Conformity assessment is a provider duty: Article 16(f) requires the provider to have a high-risk system undergo
  it before placing it on the market or putting it into service. Sievewell carries it as provider; Larkfield relies on
  the CE marking and the declaration of conformity that result.
- B: The technical documentation is drawn up and kept by the provider (Articles 11, 16 and 18). What the deployer
  receives is the instructions for use, which it must follow (Article 26(1)).
- C (correct): Article 26(2) requires deployers of high-risk systems to assign human oversight to natural persons with
  the necessary competence, training and authority, and the support they need. The recruiters who act on the rankings
  are those people, and the duty is Larkfield's whatever oversight features Sievewell builds into the tool.
- D: Article 22(1) puts this on the provider: a provider established outside the EU appoints its own authorized
  representative in the EU by written mandate before making a high-risk system available. Sievewell, based in London,
  does that; the deployer has no such duty.

## Primary sources (links only)

- EU AI Act, Regulation (EU) 2024/1689, Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj
  (Articles 2, 3, 16, 22–26, 50, 113; recitals 84 and 128; Annex III)
- Regulation (EU) 2026/1744 (the AI Omnibus), Official Journal text: http://data.europa.eu/eli/reg/2026/1744/oj
  (Article 1(12): Article 25(2) and (4) replaced; Article 1(40): new dates in Article 113)
- Consolidated version of the AI Act on EUR-Lex (a reading aid, not the authentic text):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- GDPR, Regulation (EU) 2016/679, Article 4(7) and (8): http://data.europa.eu/eli/reg/2016/679/oj

*Indicator numbers are this course's: this lesson teaches II.C.6.*
