# Lesson 8.1 · The OECD: principles, classification framework, recommended practices

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The OECD Recommendation on Artificial Intelligence (OECD/LEGAL/0449) is one instrument with two lists
for two audiences: five values-based principles that it calls on **AI actors** to apply according to their roles, and
five recommendations to **governments**. It is a political commitment with no legal force. The OECD also builds
practical tools around it, the best known being the Framework for the Classification of AI Systems.

**Dates and status (as of November 2026).** Adopted by the OECD Council at Ministerial level on **22 May 2019**, the
first intergovernmental standard on AI. Its definition of an AI system was revised on **8 November 2023**, and the
whole text on **3 May 2024**. The OECD's legal-instruments record lists **51 adherents**: the 38
OECD members, the European Union and 12 other countries (OECD.AI's page still says 47); the United States and South Korea are among them. G20 leaders welcomed the G20 AI Principles,
drawn from the Recommendation, in June 2019.

**Legal force.** OECD Recommendations are adopted by the Council and are not legally binding: they are a political
commitment, with an expectation that adherents will do their best to implement them. Nobody can be fined under the
Recommendation. Binding duties come from laws that borrowed its words.

## The two sections, as a governance checklist

Section 1 is the part the Recommendation calls on **all AI actors** (anyone with an active role in an AI system's life
cycle, including those who deploy or operate it) to promote and implement according to their roles. The principles
are complementary and are read as a whole. The questions in the right-hand column are this course's own.

| Principle (Section 1) | The governance question it asks | Added or sharpened in 2024 |
|---|---|---|
| 1.1 Inclusive growth, sustainable development and well-being | Who gains from the system, who is left out, and what does it cost the planet? | Explicit environmental sustainability |
| 1.2 Respect for the rule of law, human rights and democratic values, including fairness and privacy | Does it respect non-discrimination, privacy, fairness and labor rights? Is there human agency and oversight? | Misinformation and disinformation; oversight that also addresses misuse and uses outside the intended purpose |
| 1.3 Transparency and explainability | Do people know they are dealing with AI? Can those affected understand the factors behind an output? Can those adversely affected challenge it? | Clearer list of the information to give |
| 1.4 Robustness, security and safety | Does it work safely in normal use, foreseeable use and misuse? Can it be overridden, repaired or safely decommissioned? | Override, repair or decommission; information integrity |
| 1.5 Accountability | Who answers for the system? Are datasets, processes and decisions traceable? Is risk managed in every phase? | Traceability and risk management moved here from 1.4; responsible business conduct |

Section 2 holds five recommendations that adherents implement **in national policies and international co-operation**,
with special attention to small and medium-sized enterprises:

| Recommendation (Section 2) | What governments should do (in our words) |
|---|---|
| 2.1 Investing in AI research and development | Long-term public investment, and encouragement of private investment, including open-source tools and representative open data sets |
| 2.2 Fostering an inclusive AI-enabling ecosystem | Access to data, AI technologies, computing and connectivity, and ways to share AI knowledge (data trusts, for example) |
| 2.3 Shaping an enabling interoperable governance and policy environment for AI | Agile, outcome-based policy, controlled experimentation, interoperable governance across jurisdictions, reviewing regulatory frameworks |
| 2.4 Building human capacity and preparing for labor market transformation | Skills, a fair transition for workers through social dialogue and training, responsible use of AI at work |
| 2.5 International co-operation for trustworthy AI | Co-operation with other governments and stakeholders, shared AI knowledge, consensus-driven global technical standards, comparable indicators |

## Where the OECD's words travel

| Where | What it took from the OECD |
|---|---|
| EU AI Act (Regulation (EU) 2024/1689), Art. 3(1) and recital 12 | Its definition of an AI system was modeled on the OECD's (lesson 2.1) |
| NIST AI Risk Management Framework 1.0 (NIST AI 100-1) | Its definition is adapted from the OECD's 2019 wording (lesson 2.1) |
| G20 AI Principles (June 2019) | Drawn from the Recommendation |
| This course | The AI system life cycle and the term "AI actor" (lesson 2.6) |

## The OECD Framework for the Classification of AI Systems (February 2022)

A tool for describing an AI system along five dimensions, so that a team can see which risks and which principles
apply. It is most useful for a specific application, and it supports inventories, risk assessment and incident
reporting. It describes a system; rating the risk is a separate step.

| Dimension | Main criteria | Larkfield Financial's credit model (fictional company) |
|---|---|---|
| People and planet | Users; impacted stakeholders; optionality and redress; human rights; well-being and the environment; displacement | Used by the decision engine and 85 underwriters; 950,000 applicants a year who cannot opt out of the score but can ask for a human review of a decline |
| Economic context | Sector; business function and model; critical function; breadth of deployment; technical maturity | Consumer lending, for profit, in the EU, the US and South Korea; a critical function, because it decides access to credit |
| Data and input | Collection; provenance; dynamic nature; rights; identifiability; structure and format; scale; quality | Application form, bank transactions shared with the applicant's consent, credit bureau records, Larkfield's repayment history; personal data, pseudonymized for training |
| AI model | Information available; model type; rights in the model; discriminative or generative; how it is built; evolution in the field; how it infers | Gradient-boosted decision trees built in house, learning from data; changes only when retrained; outputs a probability |
| Task and output | Tasks; combined tasks and actions; action autonomy; core application area; evaluation | Forecasts the probability of default; in the EU, 86% of applications are approved or declined with no person involved (52% approved, 34% declined automatically) |

**The decision.** The Task and output row carries the governance weight: the automatic declines are where principle
1.3 (information to understand and challenge a decision) and principle 1.5 (traceability of each decision) must work.

## Two more OECD tools

- **AI incidents and hazards.** The OECD's definitions (May 2024): an **AI incident** is an event in which the
  development, use or malfunction of an AI system directly or indirectly leads to harm to health, to critical
  infrastructure, to human, labor or intellectual property rights, or to property, communities or the environment;
  an **AI hazard** is an event that could plausibly lead to such an incident. Its AI Incidents and Hazards Monitor
  logs both from news reports, and a common reporting framework for AI incidents is being developed.
- **Catalogue of Tools & Metrics for Trustworthy AI.** A searchable collection of tools and metrics that help AI
  actors apply the principles, sorted as technical, procedural or educational tools. Lesson 8.4 visits it.

## The traps

1. **Wrong list.** Principles are addressed to AI actors; recommendations to governments. A company that adopts
   research funding or labor market policy has picked up the governments' list.
2. **No legal force.** Adherence is a political commitment. An option with fines or binding duties "under the OECD"
   is wrong; the duties come from laws such as the EU AI Act.
3. **Describes, does not rate.** The classification framework describes a system; it assigns no risk tier.
4. **Old material.** A 2019 summary misses the 2024 additions: misuse, information integrity, override and
   decommissioning, traceability under accountability, environmental sustainability.

## Key terms

- **OECD AI Principles**: the OECD's intergovernmental recommendation setting five values-based principles for
  trustworthy AI and five recommendations to governments.
- **AI actor**: in the OECD's terms, any organization or person that plays an active role in an AI system's life
  cycle, including those that deploy or operate it; AI actors are a subset of stakeholders.
- **Adherent**: a country, or the European Union, that has formally committed to an OECD legal instrument; for a
  Recommendation the commitment is political and carries no legal force.
- **OECD Framework for the Classification of AI Systems**: an OECD tool that describes an AI system along five
  dimensions (people and planet, economic context, data and input, AI model, task and output) to judge its policy
  implications.
- **AI incident (OECD)**: an event in which the development, use or malfunction of an AI system directly or
  indirectly leads to actual harm.
- **AI hazard (OECD)**: an event in which the development, use or malfunction of an AI system could plausibly lead to
  an AI incident.
- **Catalogue of Tools & Metrics for Trustworthy AI**: the OECD's searchable online collection of tools and metrics
  that help put the OECD AI Principles into practice, sorted as technical, procedural or educational.

## Exam-style questions (written for this course)

**1. (The opening question.)** A software company in Chile, a country that adheres to the OECD Recommendation on
Artificial Intelligence, sells a CV-screening tool to employers. Its new compliance manager drafts an internal policy
titled "Meeting our OECD obligations". The first two commitments it lists are to fund AI research and to prepare
workers for a changing labor market. Which comment on the draft is MOST accurate?

- A. Right: both items are principles that the Recommendation asks AI actors to apply.
- B. Swap in the five principles, which adherence makes legally binding on all AI actors.
- C. Both items address governments; the firm's part is the principles for AI actors.
- D. Swap in the classification framework, the OECD's part addressed to companies.

**Answer: C.**
- A: Funding AI research and preparing workers for labor market change are not among the five principles. They are
  recommendations 2.1 and 2.4 in Section 2, addressed to the governments that adhere, so this comment puts the two
  items in the wrong section and leaves the draft on the wrong list.
- B: This comment gets the audience right, since Section 1's five principles are the part the Recommendation calls on
  AI actors such as this company to implement according to their roles. It fails on force: adherence creates no legal
  duty, so the principles guide the company without binding it.
- C (correct): Investing in AI research (2.1) and building human capacity for labor market transformation (2.4) are
  recommendations in Section 2, which adherents implement in national policies. The company's part is Section 1, the
  principles, which the Recommendation calls on all AI actors to apply according to their roles, as a political
  commitment with no legal force.
- D: The OECD Framework for the Classification of AI Systems is a separate OECD tool that describes a system along
  five dimensions to help assess its policy implications. It is not part of the Recommendation and gives companies no
  list of commitments, so swapping it in would not fix the draft.

**2.** A city council's digital team describes its parking-permit chatbot using the OECD Framework for the
Classification of AI Systems. One finding reads: residents cannot opt out of using the chatbot to apply for a permit,
and they have no way to challenge or correct a refusal it gives. Under which dimension of the framework does this
finding BEST belong?

- A. People and planet: the users and others the system's outputs affect
- B. Economic context: the sector, business function and scale of deployment
- C. Data and input: where the data comes from and who holds rights in it
- D. Task and output: what the system does and how autonomously it acts

**Answer: A.**
- A (correct): People and planet covers the users of a system and the stakeholders it affects, including optionality
  and redress: whether people can opt out and whether they can challenge or correct the output.
- B: Economic context covers the setting of the deployment: sector, business function and model, critical function,
  breadth and maturity. A public-service setting is context; residents' ability to opt out or obtain redress is a
  different criterion.
- C: Data and input covers collection, provenance, rights in the data, identifiability and quality. Rights in the data
  concern who may use the data, a different question from whether residents can opt out or contest a refusal.
- D: Task and output covers what the system does, how autonomously it acts and how its output is evaluated. The
  chatbot acting on its own is tempting, but autonomy describes the system's action; the residents' lack of opt-out
  and redress is a people and planet criterion.

**3.** In Month 9, an applicant whose loan Larkfield Financial's credit model declined automatically asks Larkfield
for the reasons. The reply names one generic factor, "income stability", and gives nothing more about how the decision
was reached. Larkfield's governance team reviews the reply against the OECD AI Principles. Which principle does the
reply fall short of MOST directly?

- A. Robustness, security and safety, so the system works reliably
- B. Human rights and democratic values, including fairness, privacy and oversight
- C. Accountability, including the traceability of data and decisions
- D. Transparency and explainability, including information about outputs

**Answer: D.**
- A: Robustness, security and safety asks that systems function appropriately in normal use, foreseeable use or
  misuse, with ways to override, repair or decommission them safely. The stem describes a gap in what the applicant
  was told, which is a transparency question whatever later proves to be the cause of the decline.
- B: Human rights and democratic values covers non-discrimination, fairness, privacy and human oversight. Nothing in
  the stem shows unfair treatment or misuse of personal data; the shortfall is the missing information about the
  decision.
- C: Accountability asks AI actors to answer for their systems and to keep traceability of datasets, processes and
  decisions so that outputs can be analyzed and inquiries answered. Larkfield's decision logs could trace this
  decision; the gap is in the information given to the person affected, which principle 1.3 addresses.
- D (correct): Principle 1.3 asks AI actors to give, where feasible and useful, plain and easy-to-understand
  information on the factors and logic behind a decision so that those affected can understand it, and information
  that lets those adversely affected challenge it. One generic factor meets neither aim.

## Primary sources (links only; read them at the source)

- OECD, Recommendation of the Council on Artificial Intelligence, OECD/LEGAL/0449:
  https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449
- OECD.AI, OECD AI Principles overview (principles, recommendations, adherents): https://oecd.ai/en/ai-principles
- OECD.AI, Framework for the Classification of AI Systems: https://oecd.ai/en/classification
- OECD, OECD Framework for the Classification of AI Systems, Digital Economy Papers No. 323 (February 2022):
  https://www.oecd.org/en/publications/oecd-framework-for-the-classification-of-ai-systems_cb6d9eca-en.html
- OECD.AI, AI Incidents and Hazards Monitor, methodology and definitions: https://oecd.ai/en/incidents-methodology
- OECD.AI, Catalogue of Tools & Metrics for Trustworthy AI: https://oecd.ai/en/catalogue/overview
- EU AI Act, Regulation (EU) 2024/1689, Art. 3(1) and recital 12: http://data.europa.eu/eli/reg/2024/1689/oj
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. This lesson covers performance indicator II.D.1. Larkfield Financial is a
fictional company.*
