# Lesson 7.2 · United States, part 1: comprehensive state AI laws

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026; the Colorado impact-assessment duty re-checked 28 November 2026.*

**The idea.** Colorado passed the first comprehensive US state AI law in 2024 (SB 24-205, the Colorado AI Act), and it
is the model the AIGP Body of Knowledge reflects: two roles, the developer and the deployer, each owing a duty of
reasonable care against algorithmic discrimination, with the deployer running impact assessments. In May 2026,
before those duties began, Colorado enacted a narrower law (SB 26-189) that repeals and replaces it for decisions made
from 1 January 2027.

**Which version the exam uses.** Older material, and possibly some exam questions, still treat the 2024 Act as in
force. When a question describes the 2024 Act, answer it in that Act's own terms.

## The 2024 model (SB 24-205, as enacted)

**Scope.** The rules attach to a **high-risk AI system**: one that, when deployed, makes, or is a **substantial
factor** in making, a **consequential decision**. A consequential decision has a material legal or similarly
significant effect on the provision or denial to a consumer of, or the cost or terms of:

| Education | Employment | Financial or lending services | Essential government services |
|---|---|---|---|
| **Health care** | **Housing** | **Insurance** | **Legal services** |

- A **substantial factor** assists in making the decision and can change its outcome; any AI output used as a basis
  for the decision counts. A person signing off does not take the system out of scope.
- Not high-risk: systems meant for a narrow procedural task, or to detect patterns in past decisions without replacing
  human assessment; listed everyday technologies (anti-fraud without facial recognition, cybersecurity, spam
  filtering, spreadsheets and others); and chatbots that inform, refer or answer questions under an acceptable use
  policy that bars discriminatory or harmful content, unless any of these makes, or is a substantial factor in, a
  consequential decision.
- **Consumer**: a Colorado resident.

**The harm.** **Algorithmic discrimination**: any condition in which the use of an AI system results in unlawful
differential treatment or impact that disfavors a person or group on the basis of a protected characteristic (age,
color, disability, ethnicity, genetic information, limited English proficiency, national origin, race, religion,
reproductive health, sex, veteran status and others protected by Colorado or federal law). These are the two shapes of discrimination from lesson 5.2: disparate treatment and disparate impact.

**Who owes what.**

| | Developer: builds the system, or intentionally and substantially modifies it | Deployer: uses it to make consequential decisions |
|---|---|---|
| Core duty | Reasonable care to protect consumers from known or reasonably foreseeable risks of algorithmic discrimination | The same duty |
| Documentation | To deployers: foreseeable uses and known harmful uses; training data summary; known limits; purpose and benefits; how the system was evaluated and how discrimination risks were mitigated; enough for the deployer's impact assessment | Keeps impact assessments and records for 3 years |
| Program | | A risk management policy and program, judged against the NIST AI Risk Management Framework, ISO/IEC 42001 or another recognized framework |
| Assessment | | An **impact assessment** for each high-risk system it deploys, then at least annually and within 90 days of an intentional and substantial modification; a yearly review that the system is not causing algorithmic discrimination |
| Public statement | The types of high-risk systems it offers and how it manages the risks; updated within 90 days of a substantial modification | The types of high-risk systems it deploys and how it manages the risks |
| Reports | Likely algorithmic discrimination: to the attorney general and all known deployers within 90 days | Discrimination it discovers: to the attorney general within 90 days |

**Consumer rights (from the deployer).** Notice before the decision that a high-risk system is used. If the decision
is adverse: the principal reasons, including the degree to which the system contributed, the type of data used and
its sources; a chance to correct incorrect personal data; and an appeal with human review if technically feasible.

**Small deployers.** A deployer with fewer than 50 full-time equivalent employees is spared the risk program, the
impact assessment and the public statement only if it does not train the system on its own data, uses it as the
developer intended, and makes the developer's impact assessment available to consumers.

**Enforcement.** Only the attorney general enforces the Act; a violation is an unfair trade practice. There is no
private right of action.
- **Rebuttable presumption of reasonable care**: a developer or deployer that met the Act's duties and the attorney
  general's rules is presumed to have used reasonable care. The attorney general can rebut it with evidence.
- **Affirmative defense**: the party discovered and cured the violation (through feedback it invited, adversarial
  testing or red teaming, or an internal review) *and* complies with the NIST AI RMF and ISO/IEC 42001, another
  recognized framework at least as strict, or a framework the attorney general designates.
- Both apply only in the attorney general's enforcement action under the Act; every other right, claim and defense
  under other laws is untouched.

## The law today (as of November 2026)

| Date | Event |
|---|---|
| 17 May 2024 | SB 24-205 signed; duties from 1 February 2026 |
| 28 Aug 2025 | SB 25B-004 (special session) moves the start to 30 June 2026 |
| 14 May 2026 | SB 26-189 signed: it repeals and reenacts the law as a narrower law on automated decision-making technology (ADMT) |
| 19 Nov 2026 | The attorney general's office (Department of Law) adopts its ADMT and Chatbot Safety Act Rules; they become final twenty days after publication, once the attorney general's formal opinion is received and they are filed |
| 1 Jan 2027 | SB 26-189 takes effect and applies to consequential decisions made from that day |

A federal court order of 27 April 2026, as SB 26-189's final fiscal note reports it, directed the attorney general not
to start enforcement of SB 24-205 or legislation amending it until rulemaking is complete and the court rules in the
pending case X.AI LLC v. Weiser. This note states no outcome of that case.

**What SB 26-189 changes.**

| 2024 model | SB 26-189, from 1 January 2027 |
|---|---|
| High-risk AI system that makes, or is a substantial factor in, a consequential decision | ADMT (processes personal data and produces outputs such as predictions, scores or rankings) that materially influences a consequential decision |
| Duty of reasonable care against algorithmic discrimination | **Gone** |
| Deployer risk program and impact assessments | **Gone** |
| Public statements; 90-day reports to the attorney general | **Gone** |
| Developer documentation to deployers | **Kept**, plus notice of material updates. A business that builds and uses ADMT only for internal purposes, its affiliates included, and does not make it available to another person, is not a developer |
| Records | Developer and deployer keep records for 3 years |
| Notice before the decision | **Kept**: a clear and conspicuous notice at the point of interaction |
| Reasons after an adverse decision | Replaced: within 30 days, a plain-language description of the ADMT's role. A creditor's federal adverse-action notice can satisfy it if it also meets Colorado's requirements |
| Correction; appeal with human review | Correction of personal data (not of opinions, predictions or scores); meaningful human review and reconsideration, to the extent commercially reasonable |
| Attorney general; unfair trade practice; presumption and defense | Attorney general; deceptive trade practice; a 60-day chance to cure before enforcement, until 1 January 2030; no new private right of action; in discrimination claims under existing Colorado law, fault is allocated between developer and deployer, and a contract clause that indemnifies a party for its own acts is void |

Texas and California take other routes; lesson 7.3 compares them.

## At Larkfield (the course's fictional company)

Larkfield US, the group's consumer lender, is based in Denver, so in the story SB 26-189 applies to it.

| System | Built by | Larkfield US | Consequential decision? | What the 2024 model would have required of Larkfield US |
|---|---|---|---|---|
| Credit model | The group's data science team (internal use within the group) | Deployer | Yes: lending | Reasonable care, risk program, impact assessments, notices, reasons and appeal |
| Hiring screener | Sievewell, the developer | Deployer, for Denver roles | Yes: employment | The same, with Sievewell owing documentation and reports |
| Customer assistant | | Not covered | No: it answers questions and decides nothing | Not covered (its AI-interaction disclosure is lesson 7.3's subject) |

Under SB 26-189 Sievewell owes Larkfield US documentation and notice of material updates. The group's data science
team hands Larkfield US the same documentation for the credit model as group practice. Larkfield US gives the notice
at the point of interaction, and for a declined loan its federal adverse-action notice can carry Colorado's
description if it covers the same points. Dana Whitcomb, who runs Larkfield US, kept the impact assessments as
Larkfield policy, and they continue for the Month 16 recalibration, because a person reconsidering a declined loan
needs to know what changed in the model.

## Key terms

- **High-risk AI system (Colorado, 2024):** a system that makes, or is a substantial factor in making, a consequential
  decision.
- **Consequential decision:** a decision materially affecting a person's access to, or the cost or terms of, one of
  the listed services.
- **Substantial factor:** AI output that assists in a consequential decision and can change its outcome, including
  output used as a basis for it.
- **Algorithmic discrimination:** unlawful differential treatment or impact on the basis of a protected
  characteristic, resulting from an AI system's use.
- **Duty of reasonable care:** the 2024 Act's core duty on developers and deployers to guard consumers against known or
  reasonably foreseeable risks of algorithmic discrimination.
- **Rebuttable presumption:** compliance is taken as reasonable care unless the attorney general proves otherwise.
- **Affirmative defense (Colorado, 2024):** a violation found and cured, plus compliance with a recognized AI risk
  framework.
- **ADMT:** automated decision-making technology, which processes personal data to make or assist decisions about
  people; the term of SB 26-189.

## Exam traps

1. **Developer or deployer?** The impact assessment is the deployer's, because the deployer knows how the output is
   used. The developer documents; the deployer assesses.
2. **A person signs off.** A score used as a basis for the decision is a substantial factor, so the system is still
   high-risk.
3. **Presumption as immunity.** The presumption is rebuttable and applies only in the attorney general's case.

## Practice questions

### Question 1 (opening question)

Under the 2024 Colorado AI Act as enacted, a software firm in Austin sells a tenant-screening model to a property
manager in Denver with 300 employees. The property manager uses the model's scores to accept or refuse rental
applicants. The software firm has run its own assessment of the model and shares a summary of it. Which duty does the
Act place on the property manager?

- A. Give deployers documentation of the model's training data and known limits
- B. Complete an impact assessment, then repeat it at least once a year
- C. Obtain an independent bias audit of the model within the year before use
- D. Rely on the developer's impact assessment, since the developer built the model

**Answer: B.**
- *Give deployers documentation:* the right duty for the wrong actor. Documentation is what the developer, the Austin
  firm, owes its deployers; the property manager receives it.
- *Complete an impact assessment (correct):* the property manager uses the model to make a consequential decision
  about housing, so it is the deployer of a high-risk system. A deployer that deploys such a system completes an impact
  assessment for it, then repeats it at least annually and within 90 days of an intentional and substantial
  modification, because it knows how the scores are used.
- *Obtain an independent bias audit:* that is New York City's rule for automated hiring tools, a law from the wrong
  jurisdiction and for a different use.
- *Rely on the developer's impact assessment:* allowed only for a small deployer (fewer than 50 employees, no training
  on its own data, use as intended, the developer's assessment made available to consumers). This one has 300.

### Question 2

Under the 2024 Colorado AI Act as enacted, a university in Colorado uses four AI tools for applicants and students.
Admissions officers make the final decision on every application. Which tool is a high-risk AI system under the Act?

- A. A chatbot that answers prospective students' questions about their deadlines
- B. A tool that schedules campus tours around each visitor's availability
- C. A model that scores applications, the basis for officers' decisions
- D. A system that drafts personalized marketing emails to past applicants

**Answer: C.**
- *Chatbot:* a natural-language chatbot that gives information and answers questions, under an acceptable use policy,
  is excluded unless it makes or is a substantial factor in a consequential decision. Answering questions decides
  nothing.
- *Tour scheduler:* a narrow procedural task, excluded from the definition; it does not affect admission.
- *Scoring model (correct):* admission is a consequential decision (education), and a score used as a basis for the
  decision is a substantial factor, even though officers make the final call.
- *Marketing emails:* they decide nothing about anyone's access to education or its cost or terms.

### Question 3

Larkfield US, a lender in Denver, built its compliance program for the 2024 Colorado AI Act as enacted: a risk program
measured against the NIST framework, impact assessments for its high-risk systems and consumer notices. A board member
asks what full compliance would have given it had the attorney general brought an enforcement action under that Act.
Which answer BEST describes what full compliance would have given Larkfield US?

- A. A presumption of reasonable care that the attorney general could rebut
- B. Full immunity from any enforcement action over algorithmic discrimination
- C. An affirmative defense, even without finding and curing any violation
- D. A safe harbor against discrimination claims that are brought under other laws

**Answer: A.**
- *Presumption (correct):* a deployer that met the Act's duties and the attorney general's rules was presumed to have
  used reasonable care; the attorney general could still rebut it with evidence.
- *Full immunity:* this reads the presumption as immunity, the most common trap; compliance shifts the starting point,
  it does not bar the case.
- *Affirmative defense without a cure:* the defense needs a violation discovered and cured, plus compliance with a
  recognized framework. Compliance alone does not earn it.
- *Safe harbor under other laws:* both shields apply only in the attorney general's action under the Act; claims under
  civil rights or consumer laws are unaffected.

## Primary sources

- Colorado SB 24-205 (Colorado AI Act, 2024), bill page and signed act: <https://leg.colorado.gov/bills/sb24-205>
- Colorado SB 25B-004 (start moved to 30 June 2026): <https://leg.colorado.gov/bills/sb25b-004>
- Colorado SB 26-189 (automated decision-making technology, from 1 January 2027), bill page, session law and fiscal
  note: <https://leg.colorado.gov/bills/sb26-189>
- Colorado Attorney General, AI rulemaking page: <https://coag.gov/ai/>

Related lessons: 3.5 (developer and deployer as tasks), 4.1 (the legal landscape), 5.2 (nondiscrimination: disparate
treatment and disparate impact), 7.3 (targeted state laws), 7.5 (comparing the regimes).
