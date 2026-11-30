# Lesson 6.5 · High, limited and minimal risk: classifying a system

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Every duty in the EU AI Act hangs on a system's class, so classification comes first. The Act has four
classes: **unacceptable risk** (the prohibited practices), **high risk** (the heaviest duties), **limited risk**
(transparency obligations) and **minimal risk** (no duties of its own). General-purpose AI models run on a separate
track beside them. One path places any AI system: ask four questions in order and stop at the first yes.

## The path

| Ask | If yes | Where in the Act |
|---|---|---|
| 1. Is it a prohibited practice (one of the nine of lesson 6.4)? | **Prohibited**: it may not be placed on the market or used | Art. 5 |
| 2. Is it a safety component of a product covered by the EU product laws in Annex I, or is it such a product, **and** does that product need a third-party conformity assessment? | **High risk, product route** | Art. 6(1), Annex I |
| 3. Is it intended for a use listed in Annex III, with no way out under Article 6(3)? | **High risk, listed-use route** | Art. 6(2)–(4), Annex III |
| 4. Does it chat with people, generate synthetic images, audio, video or text, or recognize emotions or categorize people biometrically? | **Limited risk**: transparency obligations | Art. 50 |
| Every no | **Minimal risk**: no duties of its own; voluntary codes of conduct; the Act's general rules, such as AI literacy, still apply | Arts. 4, 95 |

**Question two needs both conditions.** Medical devices, lifts, toys and machinery are typical Annex I products. A
third-party check required only for reasons other than safety (for example radio spectrum or electromagnetic
compatibility) does not count.

**What decides question three is the intended purpose**: the use the provider designs the system for, as stated in its
instructions, documentation and marketing. A sector or a technology alone proves nothing.

**Dates, as of November 2026.** Article 50 has applied since 2 August 2026, whatever the system's class. The high-risk
rules apply from **2 December 2027** for Annex III systems and from **2 August 2028** for Annex I products, after
Regulation (EU) 2026/1744 moved them. Older material still says 2 August 2026 and 2 August 2027.

**Names.** The Act itself never says "minimal risk". The Commission's AI Act page calls the classes unacceptable risk,
high risk, **transparency risk** and **minimal or no risk**; older study material says **limited risk** for the
transparency tier. Know both names.

## Annex III: the eight areas

1. **Biometrics**: remote biometric identification, categorization by sensitive attributes, emotion recognition.
   *Carved out:* verification whose only purpose is to confirm that a person is who they claim to be.
2. **Critical infrastructure**: safety components in digital infrastructure, road traffic, and water, gas, heating and
   electricity supply.
3. **Education and vocational training**: admission, evaluating learning outcomes, assessing the level of education,
   monitoring students during tests.
4. **Employment and worker management**: recruitment and selection (filtering applications, evaluating candidates),
   decisions on promotion and termination, allocating tasks, monitoring and evaluating performance.
5. **Essential private and public services**: eligibility for public assistance benefits; **creditworthiness and
   credit scoring** (*carved out:* detecting financial fraud); **risk assessment and pricing in life and health
   insurance**; triage of emergency calls.
6. **Law enforcement**: risk assessments, polygraphs and similar tools, evaluating evidence, profiling in
   investigations.
7. **Migration, asylum and border control**: risk assessments, examining applications for asylum, visas and residence
   permits, detecting and identifying people.
8. **Administration of justice and democratic processes**: assisting a judicial authority in researching and
   interpreting facts and the law and applying it, influencing the outcome of an election or referendum or voting
   behavior.

The Commission can add or modify uses **within** these eight areas by delegated act (Art. 7).

## The way out (Article 6(3)) and what closes it

An Annex III system is **not** high-risk if it poses no significant risk of harm to health, safety or fundamental
rights, including by not materially influencing the outcome of a decision, **and** it meets one of four conditions:

1. it performs a **narrow procedural task**;
2. it **improves the result of a human activity already completed**;
3. it **detects decision-making patterns** or deviations from them, and is not meant to replace or influence the
   human assessment without proper human review;
4. it performs a **preparatory task** to an assessment relevant to an Annex III use.

**Two limits.**

- **Profiling closes the way out.** An Annex III system that profiles people is always high-risk. Profiling means
  automated processing of personal data to evaluate personal aspects of a person, in particular to analyze or predict
  their work performance, economic situation, health, preferences, interests, reliability, behavior, location or
  movements (GDPR Art. 4(4)).
- **The way out has paperwork.** A provider that relies on it must document its assessment before placing the system
  on the market or putting it into service, register the system in the EU database (Art. 49(2)), and give the
  assessment to the authorities on request (Art. 6(4)).

The profiling rule works in one direction only: it keeps a **listed** system high-risk; it never puts an unlisted
system on the list.

The Commission's guidelines on classification (Art. 6(5)) were still a **draft of 19 May 2026** on 27 November 2026;
they are non-binding.

## One system, two classes

Article 50 stands on its own: its duties apply to the listed systems whether or not they are high-risk. A high-risk
system that chats with people owes both the high-risk duties and the chatbot notice.

## At Larkfield Financial (fictional)

| System | The walk | Class |
|---|---|---|
| Credit model | Not prohibited, not a product; evaluating creditworthiness is a listed use (Annex III 5(b)); it profiles every applicant, so the way out is closed | **High risk**; Larkfield is provider and deployer; applies from 2 December 2027, and Larkfield's story is set after that |
| Hiring screener | Filtering and ranking job applications is a listed use (Annex III 4(a)); ranking people on their CVs evaluates them, which is profiling | **High risk**; Sievewell is the provider, Larkfield the deployer |
| Customer assistant | Judges no one's creditworthiness and decides no claim, so question three is a no; it chats with customers, so question four is a yes | **Limited risk**; as the assistant's provider, Larkfield makes it say it is an AI from the first message |
| Identity check (a selfie matched to an ID photo) | Biometrics is a listed area, but verification whose only purpose is confirming identity is carved out; it infers no emotion and sorts no one into categories | **Minimal risk**; the GDPR still governs the biometric data |
| Customer assistant, Month 11 | Gains tools that prepare payment-holiday requests a staff member approves; walked again because a new tool can change what a system is for; it still decides no credit and no claim | **Still limited risk**; Larkfield raises its own internal tier |

## The traps

1. **A human decides.** A person making the final call takes nothing off the Annex III list.
2. **The way out.** Profiling closes it, every time; a preparatory or pattern-flagging role does not help a system
   that profiles people.
3. **A sector or a technology.** Working in finance, or using machine learning, proves nothing alone: the intended
   use decides, and the listings have carve-outs (fraud detection, identity verification).
4. **One class only.** A system can owe duties from two classes: high risk and a transparency duty together.

## Key terms

- **High-risk AI system**: under the EU AI Act, a system that is a safety component of, or is itself, a product
  covered by listed EU product laws requiring third-party conformity assessment, or that is used in one of the areas
  listed in Annex III, unless an exception shows it poses no significant risk.
- **Profiling**: automated processing of personal data that evaluates personal aspects of a person, such as work
  performance, economic situation or reliability; an Annex III system that profiles people is always high-risk.
- **Intended purpose**: the use for which the provider designs an AI system, including its context and conditions, as
  stated in its instructions, documentation and promotional material.
- **Transparency obligations**: duties to tell people that they are interacting with an AI system, that content was
  generated or manipulated by AI, or that an emotion recognition or biometric categorization system is in use; the EU
  AI Act's limited-risk tier.
- **Minimal risk**: AI that triggers no prohibition, no high-risk route and no transparency duty; no duties of its
  own beyond the Act's general rules, and voluntary codes of conduct.

## The question from the lesson

**A software company in the Netherlands sells a tool that ranks job applicants by how well their CVs match each
vacancy. A recruiter reviews the ranking and makes every hiring decision. The company's lawyer concludes that the tool
only performs a preparatory task for the recruiter's assessment, so it is not a high-risk AI system. Which statement
BEST describes the tool under the EU AI Act?**

- A. Not high-risk, because preparing a recruiter's assessment is one of the exceptions. *Wrong.* A preparatory task
  is one of the four Article 6(3) conditions, which is why the argument tempts, but an Annex III system that profiles
  people is always high-risk, and ranking applicants on their CVs evaluates them.
- **B. High-risk, because ranking applicants is profiling, so no exception can apply. Correct.** Filtering and
  evaluating job applications is a listed use (Annex III 4(a)); ranking applicants evaluates personal aspects such as
  likely performance at work, which is profiling, so the way out is closed.
- C. Not high-risk, because a recruiter reviews the ranking and makes every decision. *Wrong.* A human's final decision
  does not take a listed system off Annex III; human oversight is one of the high-risk duties the tool must support.
- D. Limited risk, because the only duty is to tell applicants that AI is used. *Wrong.* Article 50 covers chatbots,
  synthetic media, emotion recognition and biometric categorization; a CV-ranking tool is caught by the listed-use
  route, which makes it high-risk.

## Pause and answer

**1. Larkfield Financial's intake reviewers receive a proposal for a model that would set each applicant's premium for
a new life and income cover product. Its sponsor argues that this is a commercial pricing tool, so only the credit
model needs Larkfield's high-risk process. Under the EU AI Act, how is the proposed model BEST classified?**

- A. Minimal risk, because setting a price is a commercial decision outside the lists. *Wrong.* Annex III 5(c) names
  risk assessment and pricing for natural persons in life and health insurance; the commercial label changes nothing,
  because the intended use decides the class.
- B. Limited risk, because applicants only need to be told that AI sets their premium. *Wrong.* A pricing model that
  does not chat or generate media triggers no Article 50 duty by itself, and a listed use is high-risk, with far
  heavier duties than a notice.
- **C. High risk, because life and health insurance pricing is listed in Annex III. Correct.** Pricing each applicant
  evaluates their circumstances, so the way out is closed too.
- D. High risk only if the model is a safety component of a product under Annex I. *Wrong.* The product route is one
  way in; the listed-use route in Annex III is separate and catches this model without any product.

**2. A payment company in Spain uses a machine-learning model that scores each card transaction for fraud, based on
each customer's past spending patterns. Its compliance officer says the model profiles customers, so under the EU AI
Act it must be treated as a high-risk AI system. Which statement BEST describes the model's classification?**

- **A. Not high-risk: the credit-scoring listing carves out fraud detection by name. Correct.** Annex III 5(b) lists
  creditworthiness and credit scoring, except AI used to detect financial fraud. The model is on no list and is no
  safety component of a regulated product; the Act's general duties, such as AI literacy, still apply.
- B. High-risk, because any AI system that profiles people is always high-risk. *Wrong.* The profiling rule only
  closes the way out for systems already listed in Annex III; it never adds a system to the list.
- C. High-risk, because payment services are an essential service under Annex III. *Wrong.* The essential-services
  area names specific uses (public benefits, credit scoring, life and health insurance pricing, emergency call triage);
  working in financial services is not itself a listed use.
- D. Prohibited, because it scores people's behavior across many transactions. *Wrong.* Social scoring (Art. 5(1)(c))
  means rating people over time on social behavior or personal traits, to their detriment in unrelated contexts or out
  of proportion; scoring transactions for fraud within the payment relationship is not that practice.

## Video chapters

00:00 One path · 00:34 A case to start · 01:04 One path, four questions · 03:06 The way out · 04:02 Limited and minimal risk · 05:12 Four walks at Larkfield · 07:06 The exam angle · 07:51 Pause and answer · 09:09 Summary and key terms

## Primary sources

- Regulation (EU) 2024/1689 (the AI Act), Arts. 4, 5, 6, 7, 49, 50, 95, 113 and Annexes I and III, consolidated text
  of 27 July 2026, https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727 ; as published,
  http://data.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2026/1744 (amending the AI Act; the new dates in Art. 113),
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32026R1744
- Regulation (EU) 2016/679 (GDPR), Art. 4(4) (profiling), http://data.europa.eu/eli/reg/2016/679/oj
- European Commission, AI Act page (the risk classes as the Commission presents them),
  https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai
- European Commission, guidelines on high-risk AI systems (draft of 19 May 2026),
  https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-high-risk-systems

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
