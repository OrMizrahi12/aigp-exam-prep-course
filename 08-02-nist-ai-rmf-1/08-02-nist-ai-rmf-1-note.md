# Lesson 8.2 · The NIST AI Risk Management Framework, part 1: Govern, Map, Measure, Manage

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The NIST AI Risk Management Framework (AI RMF 1.0, published as NIST AI 100-1 in January 2023) helps any
organization that designs, develops, deploys or uses AI to manage its risks and build trustworthy AI. Its core has
four functions. Three of them, Map, Measure and Manage, work through one system's risks in a loop; the fourth,
Govern, is in place first and runs through all of them, all the time.

**Status (as of November 2026).** NIST states that AI RMF 1.0 is being revised as part of the White House AI Action
Plan. No revised draft has been published, so version 1.0 is the one to study. This course will flag any change.

## What the framework is, and what it is not

| It is | It is not |
|---|---|
| **Voluntary**: no law requires it on its own; it binds an organization only by its own choice, or when a contract or a law points to it | **A law**: NIST's own FAQ says organizations are not required to use it |
| **Outcome-based**: a catalog of outcomes and approaches, not one-size-fits-all requirements | **A certification**: the framework sets up no certification scheme (certifiable management systems are the subject of Lesson 8.5) |
| **For anyone**: any organization, any sector, any use case ("non-sector-specific, use-case agnostic") | **A checklist**: NIST says the actions are neither a checklist nor an ordered set of steps |
| **Rights-preserving and law-agnostic**: built to work alongside whatever laws apply | **A fixed sequence**: the functions can be applied in any order that adds value |

## What it is for: the seven characteristics of trustworthy AI

You met these as principles in Section 2. In NIST's framework:

| Characteristic | In one line |
|---|---|
| **Valid and reliable** | The base: the system meets the requirements of its intended use and keeps performing as required; a condition for all the others |
| **Accountable and transparent** | Spans all the others: information about the system and its outputs is available to those who interact with it |
| **Safe** | Does not, under defined conditions, endanger human life, health, property or the environment |
| **Secure and resilient** | Withstands attacks and unexpected adverse events, and degrades safely |
| **Explainable and interpretable** | NIST's split: explainability answers *how* the system works; interpretability answers *why* an output means what it means in context (the course's own definitions are in the glossary) |
| **Privacy-enhanced** | Safeguards autonomy, identity and dignity |
| **Fair, with harmful bias managed** | Addresses equality and equity; removing bias alone does not make a system fair |

The characteristics trade off against each other (accuracy against interpretability, privacy against accuracy).
Each trade-off is resolved for the context and justified, and a system is only as trustworthy as its weakest
characteristic.

## The four functions

| Function | What it does | Outcomes that show it (NIST's identifiers) | Cue words in a stem |
|---|---|---|---|
| **Govern** | Builds the culture, policies, roles and accountability for AI risk; sets risk tolerance; keeps the inventory; covers third parties and decommissioning. Applies across the whole organization, at every stage | GOVERN 1.3 risk tolerance · 1.6 inventory · 2.1 roles · 2.3 executive responsibility · 6.1 third parties | "policy", "roles", "who is accountable", "risk tolerance", "training", "inventory", "culture" |
| **Map** | Establishes one system's context: purpose, users, people affected, applicable law, what could go wrong, with views from outside the team. Ends in a first go or no-go decision; it is the basis for Measure and Manage | MAP 1 context is established and understood · MAP 1.5 risk tolerances documented | "intended purpose", "who could be affected", "context of use", "identify risks", "before deciding to build" |
| **Measure** | Analyzes, assesses, benchmarks and monitors the mapped risks with quantitative, qualitative or mixed methods: before deployment and regularly in use, for each trustworthy characteristic, ideally with assessors who did not build the system. A risk that cannot be measured yet is documented | MEASURE 1.1 · 1.3 independent assessors · 2.4 monitored in production · 2.11 fairness and bias evaluated | "test", "metric", "evaluate", "monitor", "benchmark", "validate", "audit the numbers" |
| **Manage** | Allocates resources to mapped and measured risks as Govern defines; prioritizes by impact and likelihood; responds (mitigate, transfer, avoid, accept); plans recovery; communicates incidents to those affected; keeps a way to supersede, disengage or deactivate a system | MANAGE 1.2 prioritized · 1.3 responses · 2.4 deactivate · 4.3 incidents communicated | "prioritize", "respond", "decide whether to proceed", "roll back", "switch off", "notify affected people" |

**How they fit.** Govern is in place first and never stops: NIST calls it cross-cutting, informing and infused
throughout the other three. With a governance structure in place, the functions can be performed in any order that
adds value; most users start with Map and continue to Measure and Manage. The process is iterative: when the
context, the system or the risks change, Map, Measure and Manage run again. Govern applies to the organization as a
whole; Map, Measure and Manage can be applied to one system and one stage at a time.

**Who does the work.** The framework borrows the OECD's term **AI actors**: everyone with an active role across the
AI life cycle, from designers, developers and testers to deployers, operators and end users, with affected
communities consulted. It asks for diverse, multidisciplinary teams, and it places test, evaluation, verification
and validation across the whole life cycle.

## Larkfield Financial (fictional): the credit model around the loop

Larkfield's American arm in Denver kept a risk management program modeled on the NIST framework when Colorado's 2024
AI Act was repealed and replaced by SB 26-189, enacted in May 2026 before its duties were due to start (Lesson 7.2).

| Function | What it looked like for the credit model |
|---|---|
| Govern | Tier 1 rating; named committees with decision rights; written monitoring levels on the stability index (watch at 0.10, action at 0.25) and a fairness trigger (approval-rate ratio 0.80), all set before the model went into use |
| Map | The model placed among American applicants, under Colorado's SB 26-189 and federal lending law; Larkfield US's internal impact assessment named who could be harmed |
| Measure | Independent validation before release (in Month 6 the ratio for applicants aged 60 and over was 0.76, under the trigger; fixed to 0.88); fair-lending self-testing that estimates race from surnames and geography, because race is not collected for these loans; a stability index in use |
| Manage | Month 10: the index reached 0.27, over the action level, and self-employed applicants defaulted at 6.2% against 3.9% predicted. The risk was ranked and owned, and the model went back to the Data stage. Month 16: a recalibrated model, and Larkfield US updated its impact assessment, so Map and Measure ran again |

**The decision.** Set every monitoring and fairness level in Govern before a model goes into use, because Manage can
only act quickly on a line someone drew in advance.

## The exam angle: two traps

1. **Govern as a finished phase.** Govern comes first, but it is never "done": it keeps informing Map, Measure and
   Manage for the system's whole life. An option that completes, signs off or closes Govern before the others is
   wrong.
2. **Voluntary read as mandatory.** The framework is not a law, sets up no certification, and is not a checklist or
   a fixed sequence. An option that treats it as one of those is wrong.

A typical stem describes an activity and asks which function it belongs to. Decide by the activity itself: setting a
threshold is Govern, testing against it is Measure, acting on the result is Manage.

## The three questions

### Question 1 (the case at the start)

A hospital network in Ohio adopts the NIST AI Risk Management Framework for an AI model that helps triage emergency
patients. Its project plan makes Govern "phase one", to be completed and signed off in month two. After that, the
team moves on to Map, Measure and Manage for the model. Which statement BEST describes this plan?

- A. It follows the framework: Govern is a set-up phase finished before the others
- B. It misreads Govern, which comes first but keeps informing the other three
- C. It reverses the order: Map must be finished before any Govern work starts
- D. It is sound only once an accredited body certifies the finished Govern phase

**Answer: B.**
- A: Govern does come first: the framework expects its outcomes to be in place before the other functions start. The
  misconception is that it then ends. NIST calls Govern cross-cutting, informing and infused throughout Map, Measure
  and Manage, so a plan that closes it in month two cuts it off from the work it should steer.
- B (correct): NIST AI 100-1 describes Govern as a cross-cutting function, designed to inform and be infused
  throughout the other three and applying to all stages of the organization's AI risk management. Putting it in place
  first fits the framework; signing it off as a finished phase is the flaw, because policies, roles and risk
  tolerances keep steering the triage model's mapping, measuring and managing.
- C: The framework sets no rule that Map must be finished before Govern. It says that, once a governance structure is
  in place, most users start with Map and continue to Measure or Manage, and that the functions may be performed in
  any order that adds value. Govern informs Map, which reverses this option's order.
- D: The framework is voluntary and sets up no certification scheme, so no accredited body certifies a Govern phase.
  Certification belongs to management-system standards such as ISO/IEC 42001 (Lesson 8.5). The option turns a
  voluntary, outcome-based framework into a conformity scheme.

### Question 2 (pause and answer)

A software vendor based in Texas tells a bank in Spain that its loan-scoring tool is "certified under the NIST AI Risk
Management Framework", and offers the certificate as proof that the tool's risks are managed. What is the BEST
conclusion for the bank's AI governance team?

- A. The claim needs checking: the framework is voluntary and has no certification
- B. The tool meets the EU AI Act's high-risk rules, as the framework is equivalent
- C. The certificate can replace the bank's own assessment of the tool's risks
- D. The certificate counts only in the US, so the vendor must repeat it in the EU

**Answer: A.**
- A (correct): The NIST framework is voluntary and outcome-based, and it sets up no certification scheme, so a claim
  to be certified under it proves nothing by itself. The governance team treats it as a claim to verify, asking which
  outcomes the vendor meets and with what evidence, and still runs its own assessment of the bank's use.
- B: Following the NIST framework does not show compliance with the EU AI Act, which sets its own requirements for
  high-risk systems, such as credit scoring, and its own conformity assessment by the provider. The framework is a
  voluntary US resource, and the Act does not treat it as an equivalent.
- C: Even a genuine independent review would not replace the bank's own assessment of how it uses the tool; relying
  on a vendor's assurance is a classic distractor. Here the certificate cannot even exist, since the framework
  certifies no one.
- D: The option assumes the certificate is real but limited to one country. The framework sets up no certification
  anywhere, in the United States or elsewhere, so there is nothing to repeat in the EU.

### Question 3 (pause and answer)

In Month 6, before credit model v4 is released, Larkfield Financial's model validation team, which did not build the
model, compares approval rates for applicants aged 60 and over with those of younger applicants. The ratio is 0.76,
under the 0.80 trigger set in Larkfield's policy. Under the NIST AI Risk Management Framework, which function does
this testing MAINLY belong to?

- A. Govern, because the 0.80 trigger comes from the organization's policy
- B. Map, because the test identifies a group of applicants the model could harm
- C. Measure, because independent testers evaluate a mapped risk with a metric
- D. Manage, because the result decides whether the release can go ahead

**Answer: C.**
- A: Govern is where the trigger came from: policies and risk tolerances are Govern outcomes. Setting a threshold and
  applying it in a test are different activities, though, and the question asks about the testing. Govern runs
  through the work without being the test itself.
- B: Map is where the risk to older applicants is identified, as part of the system's context and likely impacts.
  That identification came earlier and is what this test builds on; comparing measured approval rates against a
  threshold goes beyond identifying the risk.
- C (correct): Measure uses quantitative or qualitative methods to analyze and assess the risks identified in Map,
  testing before deployment and regularly in use, with assessors who did not build the system (MEASURE 1.3).
  Comparing an age group's approval rates against a fairness trigger before release is exactly that (MEASURE 2.11).
- D: Manage acts on measured risks: it prioritizes them and decides the response, including whether development or
  deployment should proceed. Holding the release for a fix is the decision that follows this result, so it is the
  next step after the testing.

## Key terms

- **NIST AI Risk Management Framework (AI RMF):** a voluntary US framework from the National Institute of Standards and
  Technology for managing the risks of AI across its life cycle, organized in four core functions.
- **Trustworthy AI:** AI that meets a defined set of characteristics; in the NIST framework, valid and reliable, safe,
  secure and resilient, accountable and transparent, explainable and interpretable, privacy-enhanced, and fair with
  harmful bias managed.
- **Govern:** the function that builds the culture, policies, roles and processes for AI risk management; it runs
  through the other three.
- **Map:** the function that establishes a system's context and identifies its risks.
- **Measure:** the function that analyzes, assesses, tracks and tests identified risks with quantitative or
  qualitative methods.
- **Manage:** the function that prioritizes risks and acts on them by allocating resources, responding, recovering and
  communicating.

**Next.** Lesson 8.3 opens one function down to its categories and subcategories, follows a subcategory into NIST's
Playbook, and explains profiles, including the Generative AI Profile (NIST AI 600-1, July 2024).

## Video chapters (8:34)

- `0:00` Opening
- `0:30` A case to start
- `0:54` What the framework is
- `2:05` The four functions
- `4:22` At Larkfield
- `6:02` The exam angle
- `6:51` Pause and answer
- `8:03` Closing

## Primary sources (links only)

- NIST AI 100-1, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, January 2023:
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf (Executive Summary pp. 2–3; Section 3 pp. 12–18; Section 5
  pp. 20–33; Appendix A pp. 35–37; Appendix D p. 42)
- NIST, AI Risk Management Framework page (status and revision notice):
  https://www.nist.gov/itl/ai-risk-management-framework
- NIST, AI RMF FAQs: https://www.nist.gov/itl/ai-risk-management-framework/ai-risk-management-framework-faqs
- NIST AI Resource Center (the framework as web pages): https://airc.nist.gov/airmf-resources/airmf/

*Indicator numbers are this course's: this lesson teaches II.D.2.*
