# Lesson 5.5 · Clinic: other-laws questions

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Eight exam-style questions written for this course, on Section 5: the laws that existed before AI and
reach it all the same (Domain II, competency II.B). Two questions on each law: intellectual property, non-discrimination,
consumer protection and product liability. Three are set at Larkfield Financial, the course's fictional company; the
others at organizations invented for this note. Each is worked with the same four moves, and every option, right or
wrong, is explained below. Legal facts are stated as of November 2026.

## The four moves

| Move | What you ask | What it rules out |
|---|---|---|
| 1 · Idea and stage | Which law is the question really about? Where is the system on the life cycle, if the story places it? | Options that answer under the wrong law or the wrong jurisdiction |
| 2 · Seat | Who is acting, on whose system: the model's provider, the deployer, the employer, the importer? | Duties pinned on the wrong party (the vendor instead of the employer, only the maker instead of the importer) |
| 3 · Qualifier | Which capitalized word decides: FIRST, BEST, MOST, EXCEPT, Select 3? | Good steps in the wrong order; true statements that are not the most accurate |
| 4 · Eliminate | Which belief about the law is each wrong option built on? | Each wrong option, one belief at a time |

## The order under every answer

The exam tends to key the governance-ideal answer: **assess, involve, document, then act**, within the actor's role.
It has one exception: **when harm is happening now, contain it first** (pause, stop or roll back, within your role),
and then the order resumes with assessing. Question 2 shows the order: nothing is harming anyone yet, so the license is
checked before the guide goes in.

## Eight beliefs behind the traps

| Law | The belief a wrong option rests on | What the law says | Question |
|---|---|---|---|
| Copyright | A detailed summary lists every work | The EU AI Act's public training summary must be sufficiently detailed, but broad in scope: the main data collections, with other sources explained in narrative form | 1 |
| Copyright | The mining exception covers any use | The EU's text and data mining exception covers copies made for automated analysis; it is no exception to communicating a work to the public, so quoting a guide to customers needs a license that covers it | 2 |
| Non-discrimination | A stand-in for sex gets around the rule | EU: sex may not lead to differences in individuals' insurance premiums, whether through a proxy, a customer's choice or an aggregate figure passed on to each person; true risk factors in their own right stay usable | 3 |
| Non-discrimination | A clean audit is a clearance | The four-fifths rule is a rule of thumb; smaller differences can count, and the employer keeps checking | 4 |
| Consumer protection | Deception needs most people fooled | A claim, express or implied, likely to mislead a significant minority of reasonable consumers about something material is enough; buried terms do not cure it | 5 |
| Consumer protection | Unfairness needs a lie or an intent | Substantial injury, not reasonably avoidable, not outweighed by benefits: no claim, no intent and no AI-specific law needed | 6 |
| Product liability | Every loss is covered | Only listed damage; property used only for work is excluded | 7 |
| Product liability | A disclaimer protects | Liability toward the injured person cannot be limited by contract, and an importer answers for a non-EU maker | 8 |

## Key terms

- **Qualifier:** the word in a question stem that decides which defensible option is the answer, such as FIRST,
  BEST, MOST, PRIMARY or LEAST.
- **Negative stem:** a question whose stem asks for the option that does not fit, using a word such as NOT, EXCEPT or
  LEAST. Find the options that belong; the one left over is the answer.
- **Select-N item:** a multiple-choice question that states how many options to choose (for example, "Select 3") and
  gives credit only when exactly the correct set is chosen.
- **Governance-ideal answer:** the option an exam keys when several are defensible: the one that follows governance
  order (assess, involve the right people, document, then act) within the actor's role, unless harm is occurring now
  and must first be contained.
- **Text and data mining exception:** a legal exception that allows automated analysis of lawfully accessed works
  without permission; in the EU, commercial mining is allowed unless the rightsholder has opted out.
- **Four-fifths rule:** a US rule of thumb: a group's selection rate below four-fifths (80 percent) of the highest
  group's rate is generally regarded as evidence of adverse impact; it is not a legal safe harbor in either direction.
- **Deceptive practice:** a representation, omission or practice that is likely to mislead a reasonable consumer about
  something material.
- **Unfair practice:** a business practice that causes or is likely to cause substantial harm to consumers that they
  cannot reasonably avoid and that is not outweighed by benefits.
- **Strict liability:** liability without proof of fault: the injured person proves the defect, the damage and the
  causal link between them.

## The trap

Every wrong option in this clinic is a belief about the law that sounds like common sense, and most are built from
something true: a real exception stretched past its scope, a real disclosure offered as a cure, a real benefit or a real
minority mistaken for the whole test. Name the belief, check it against what the law actually requires, and the option
falls.

## The questions

**Question 1** (intellectual property · hard · scenario · negative stem · Larkfield, Month 4)

In Month 4, Larkfield Financial's legal team checks the answers Aldermoor Labs gave to its vendor questionnaire about
Aldermoor 5, a general-purpose model. The team lists what the EU AI Act requires of Aldermoor, as the model's provider,
about the content the model was trained on. As of November 2026, the Act requires Aldermoor to do each of the
following EXCEPT:

- **A.** Keep a policy for complying with EU copyright law that honors mining opt-outs
- **B.** Document the type and provenance of its training data for the AI Office
- **C.** Name each copyrighted work it trained on, with its rightsholder, in its summary
- **D.** Publish a summary of its training content on the template the AI Office provides

**Answer: C.**

- **A:** A real duty, so it is not the exception: every provider of a general-purpose AI model must put in place a
  policy to comply with EU copyright law that identifies and honors text and data mining reservations made under
  Art. 4(3) of the copyright directive (EU AI Act Art. 53(1)(c)).
- **B:** A real duty, so it is not the exception: the technical documentation the provider keeps for the AI Office and
  national authorities includes information on the training data, its type and provenance (Art. 53(1)(a) and Annex
  XI, section 1, point 2(c)).
- **C:** The exception. The public summary must be sufficiently detailed, but the Act's recitals say it should be
  generally comprehensive rather than technically detailed, for example by listing the main data collections, and the
  AI Office does not assess the training data work by work (recitals 107-108).
- **D:** A real duty, so it is not the exception: the provider must make public a sufficiently detailed summary of the
  content used for training, according to the template the AI Office provides (Art. 53(1)(d)).

*The pattern:* Turn the negative stem around: find the three duties that belong, and the one left over is the answer.
As of November 2026, the provider of a general-purpose AI model placed on the market since 2 August 2025 must keep
technical documentation that describes its training data for the AI Office, keep a copyright policy that honors text
and data mining opt-outs, and publish a sufficiently detailed summary of its training content on the AI Office's
template; a model already on the market before that date has until 2 August 2027 (Art. 111(3)). The trap is reading "sufficiently detailed" as a list of every work: the summary is meant to be comprehensive in scope,
naming the main data collections and explaining other sources in narrative form, so that rightsholders can exercise
their rights. A deployer such as Larkfield checks the policy and the summary instead of taking a sales promise on
trust. Lesson 5.1.

**Question 2** (intellectual property · hard · scenario · Larkfield, Month 8)

In Month 8, Larkfield's assistant team wants to add an outside publisher's guide to budgeting and debt to the customer
assistant's retrieval index, so that answers can quote it. Larkfield bought the guide under a license that allows
reading by its own staff, and the publisher has made no reservation against text and data mining. The team argues
that the EU's mining exception therefore covers the index. What should Larkfield do FIRST?

- **A.** Check that the license covers indexing the guide and quoting it to customers
- **B.** Ask the publisher to confirm in writing that it reserves no rights against mining
- **C.** Index the guide under the mining exception, since no reservation has been made
- **D.** Cap each quotation at two sentences, so no answer reproduces the guide at length

**Answer: A.**

- **A:** Correct. Indexing copies the guide, and quoting it to customers communicates it to the public. The mining
  exception covers copies made for automated analysis and leaves communication to the public alone, so the license's
  scope decides; if it falls short, Larkfield extends the license or leaves the guide out.
- **B:** Confirming the missing opt-out only settles whether the mining exception could apply. That exception covers
  copies made to analyze works for patterns, never the quoting of passages to customers, so the answer would settle
  nothing the planned use depends on.
- **C:** The exception covers reproductions and extractions for text and data mining, automated analysis that
  generates information such as patterns (Directive 2019/790, Arts. 2(2) and 4(1)). An index built so that answers
  can quote the guide passes its text to customers, a communication to the public the exception does not cover.
- **D:** A cap on quotations is a sensible control on outputs, but the guide is still copied whole into the index, and
  quoting even short passages to customers is a use the license may not cover.

*The pattern:* The qualifier FIRST asks for the step every other option depends on: here, the right to use the guide
at all. Copyright covers reproduction of a work, in whole or in part, and its communication to the public. The EU's
text and data mining exception, which applies unless the rightsholder has reserved its rights, covers reproductions
and extractions for automated analysis that generates information such as patterns; it is no exception to the right
of communication to the public, so it cannot cover answers that quote a guide to customers. The cue is the purpose in
the stem: the index exists so that answers can quote. That makes the missing opt-out a distraction and the license's
scope the deciding fact. Check the scope first; then extend the license, add controls such as a quotation cap, or
leave the guide out. Nothing here is harming anyone yet, so there is nothing to contain first. Lesson 5.1.

**Question 3** (non-discrimination · hard · scenario · Design stage, developer)

A car insurer in Germany is redesigning the pricing model for its new policies. Its claims data show that young men
crash more often than young women, and the actuaries want prices to follow the risk as closely as the law allows. They
propose four approaches. Which approach is MOST likely to comply with EU law?

- **A.** Price on a gender estimate that the model infers from each driver's telematics data
- **B.** Price on sex only for customers who choose it in return for a lower premium
- **C.** Use sex in portfolio-level pricing, then load each man's premium by the gap it shows
- **D.** Price on engine power and yearly mileage, true risk factors that correlate with sex

**Answer: D.**

- **A:** An inferred gender is not a risk factor in its own right; it is built to stand in for sex, so individual
  premiums would still differ by sex. A proxy does the excluded factor's job under another name.
- **B:** A customer's choice does not lift the rule: the directive bans differences in individuals' premiums that
  result from using sex, and a discount offered by sex is exactly such a difference, whoever opts into it.
- **C:** Using sex at the aggregate level, for reserving or a portfolio's overall price, remains allowed, but only as
  long as it does not lead to differences between individuals. Loading each man's premium is that difference.
- **D:** Correct. The Commission's guidelines on the Test-Achats ruling say factors that correlate with sex remain
  usable as long as they are true risk factors in their own right, and give the size of a car engine in motor
  insurance as the example.

*The pattern:* In the EU, sex may be used in insurance pricing only at the aggregate level, never so that individuals'
premiums differ by sex, and the exception for accurate actuarial data has been invalid since 21 December 2012
(Test-Achats). What stays allowed is pricing on other factors that are true risk factors in their own right, even when
they correlate with sex, such as engine size; an apparently neutral factor that disadvantages one sex still needs a
legitimate aim and appropriate, necessary means. The traps are the ones a pricing model invites: a proxy built to
recover sex, a customer's choice offered as a cure, and an aggregate use passed on to each individual. Lesson 5.2.

**Question 4** (non-discrimination · medium · scenario · Larkfield, Month 7 · Monitor stage, deployer)

In Month 7, Larkfield's hiring screener goes into use for US roles. The independent bias audit for New York City roles
found every impact ratio at 0.84 or higher. HR now proposes ending Larkfield's own quarterly adverse-impact checks of
the screener for US roles, because every ratio is above four-fifths. Which response to HR is BEST?

- **A.** Agree, since ratios above four-fifths show the screener is lawful under Title VII
- **B.** Keep the checks, since four-fifths is a rule of thumb and impact can still appear
- **C.** Agree, since the vendor built the tool and answers for any adverse impact it causes
- **D.** Keep the checks, but only for the New York City roles that the audit law covers

**Answer: B.**

- **A:** The four-fifths rule is a rule of thumb, not a safe harbor: the federal guidelines say smaller differences may
  still be adverse impact where they are significant in statistical and practical terms.
- **B:** Correct. A ratio above four-fifths is only a rule of thumb, smaller differences can still count, and
  applicants, roles and the tool change over time. The employer's own regular checks are how a later impact gets
  found.
- **C:** Title VII asks whether the employer uses a practice that causes a disparate impact, whoever built the tool.
  The vendor's role does not move the employer's duty.
- **D:** The audit is a New York City rule, but Title VII's disparate impact rule reaches every US role, so stopping
  the checks elsewhere leaves those roles unwatched.

*The pattern:* A clean audit is a snapshot, not a clearance. Under Title VII, an employer that uses a practice causing
a disparate impact must show it is job-related and consistent with business necessity, whoever built the tool. The
four-fifths rule in the federal selection guidelines is a rule of thumb: a ratio under 80 percent is generally treated
as evidence of adverse impact, and smaller differences can still count. So the BEST response keeps the employer's own
monitoring for every US role, because applicant pools, roles and the tool change. In Larkfield's story the quarterly
check stayed, and in Month 14 it found women in technology roles scoring at 0.71 of men's rate. Lesson 5.2.

**Question 5** (consumer protection · hard · scenario)

A US debt-collection agency's AI chatbot appears as 'Jenna from the accounts team', with a smiling photo, and agrees
repayment plans with customers. Asked whether they are talking to a real person, it replies, 'I'm Jenna, and I'm here
to help with your account.' The site's terms of service say some agents may be automated. A survey finds one customer
in five believed Jenna was human. No one lost money. Under the FTC Act, which statement is MOST accurate?

- **A.** It is not deceptive, since the terms of service say agents may be automated
- **B.** It is likely deceptive, since the persona and evasive reply imply a human agent
- **C.** It is not deceptive, since most customers understood that Jenna was automated
- **D.** It is deceptive only if customers agreed to worse plans than a person would offer

**Answer: B.**

- **A:** A disclosure buried in terms of service does not cure a misleading impression: the FTC treats a disclaimer as
  adequate only if it is prominent and unambiguous enough to change the overall impression, and this one sits far from
  the chat.
- **B:** Correct. A human name, a photo and a reply that dodges the question together imply a person, and deception
  covers implied claims and half-truths, not only false statements. Who sits across the table is likely to affect how
  customers negotiate, so the claim is material.
- **C:** Deception does not need most consumers to be misled. Courts accept a significant minority, in some cases
  about 10 percent, and here one customer in five believed a person was answering.
- **D:** Deception needs a claim likely to mislead about something material, meaning likely to affect consumers'
  conduct or decisions. Nobody has to show a loss or a worse deal first.

*The pattern:* Deception under the FTC Act has three elements: a representation, omission or practice likely to
mislead; judged from the view of a consumer acting reasonably; and material, meaning likely to affect the consumer's
conduct or decision. The claim need not be spoken outright: a persona and an evasive answer can imply a human, and the
overall impression decides. Three defenses build the wrong options: a disclosure in the terms of service, which cannot
outweigh the impression the chat creates; the fact that most customers saw through it, when misleading a significant
minority is enough; and the absence of any loss, which deception never requires. Section 5 is a general rule, so it
reaches a chatbot from its first day. Lesson 5.3.

**Question 6** (consumer protection · hard · scenario · select 3)

A US online retailer's AI fraud model freezes customer accounts, store credit included, whenever it flags an order,
and thousands of genuine customers have been flagged. The FTC is considering an unfairness claim, and the retailer
drafts five arguments in its defense. Which THREE arguments are irrelevant to the unfairness test, even if true?
Select 3.

- **A.** We never made any claim to customers about the fraud model or how it works
- **B.** Customers could avoid freezes, since the checkout page warns that orders may be held
- **C.** We never intended the model to flag genuine customers, and we are fixing it
- **D.** No federal law sets specific rules for AI models that screen orders for fraud
- **E.** The freezes stop far more fraud loss than the harm they cause genuine customers

**Answer: A, C and D.**

- **A:** Correct, irrelevant: a claim to consumers is the core of deception, not of unfairness. The unfairness test
  looks at injury, avoidability and benefits, so a practice nobody advertised can still be unfair.
- **B:** Relevant: whether consumers could reasonably avoid the injury is the test's second element. A general warning
  that orders may be held may not let a genuine customer avoid a freeze of the whole account, store credit included,
  so the argument is decided on the facts.
- **C:** Correct, irrelevant: intent appears nowhere in the statute's test. A model that harms people by mistake can be
  an unfair practice, and a fix under way matters to the remedy, not to whether the test is met.
- **D:** Correct, irrelevant: Section 5 bans unfair practices in general terms and reaches AI products as they are
  used, so no AI-specific law is needed before the FTC can act.
- **E:** Relevant: the injury must not be outweighed by countervailing benefits to consumers or to competition. Fraud
  prevention is a real benefit, so this is where the case would be fought.

*The pattern:* The FTC Act lets the Commission call a practice unfair only if it causes or is likely to cause
substantial injury to consumers, the injury is not reasonably avoidable by consumers themselves, and it is not
outweighed by countervailing benefits to consumers or to competition; public policy may be evidence, never the
primary basis. Sort each argument by the element it answers. Arguments about avoidability or benefits go to the test
and are decided on the facts; arguments about claims, intent or the lack of an AI law answer questions the test never
asks. A select-N item gives no partial credit, so decide each option on its own. Lesson 5.3.

**Question 7** (product liability · medium · scenario · negative stem)

A smart-home hub with an AI voice assistant, first sold in Ireland in 2027, overheats and starts a fire in a family's
kitchen. The family claims against the hub's maker under the national law that transposes the EU's revised Product
Liability Directive, and lists its losses. Each loss below is damage the directive's rules can compensate EXCEPT:

- **A.** The burns one parent suffers on both hands while putting out the fire
- **B.** A medically diagnosed anxiety disorder their child develops after the fire
- **C.** Years of family photos, destroyed on a home computer in the kitchen
- **D.** A laptop used only for a parent's consulting business, lost in the fire

**Answer: D.**

- **A:** Compensable, so it is not the exception: personal injury is the first type of damage the directive covers.
- **B:** Compensable, so it is not the exception: personal injury includes medically recognized damage to
  psychological health, and any natural person who suffers damage may claim, not only the buyer.
- **C:** Compensable, so it is not the exception: destroyed property is covered, and so is the destruction of data not
  used for professional purposes, such as family photos.
- **D:** The exception: damage to property used exclusively for professional purposes is left out of the directive, so
  the business laptop has to be claimed under another liability regime.

*The pattern:* Turn the negative stem around: find the three losses the directive covers. As of November 2026, the
revised Product Liability Directive applies to products placed on the market after 9 December 2026 and compensates
only listed damage: death or personal injury, including medically recognized damage to psychological health; damage
to property, except the defective product itself, a product damaged by a defective component built into it, and
property used exclusively for professional purposes; and the destruction or corruption of data not used for
professional purposes. Any natural person who suffers such damage may claim. A loss outside the list is left to other
liability regimes, which the directive does not affect. Lesson 5.4.

**Question 8** (product liability · medium · scenario)

A Dutch company imports e-bikes from a US maker that has no EU establishment or authorized representative, and sells
them in the Netherlands from 2027. The bikes' AI braking assistant misreads wet roads, and a rider is injured. The
importer's terms of sale exclude all liability for software faults. Under the EU's revised Product Liability Directive,
which statement is MOST accurate?

- **A.** Only the US maker is liable, because it designed the braking assistant's software
- **B.** The importer escapes, because its terms of sale exclude liability for software
- **C.** The importer can be liable, and the rider need not prove that anyone was careless
- **D.** The rider can claim only after showing which engineer's error caused the misreading

**Answer: C.**

- **A:** The maker stays liable, yet for a maker outside the EU the directive adds the importer as a liable party, so
  the injured person has someone inside the EU to claim against.
- **B:** Liability toward the injured person cannot be limited or excluded by a contract term. Terms of sale can share
  costs between businesses, never take the claim away from the rider.
- **C:** Correct. With a maker outside the EU, the importer is liable for the defective product, and liability is
  strict: the rider proves the defect, the damage and the causal link between them, not fault.
- **D:** Strict liability asks the rider to prove the defect, the damage and the link between them. Whose error caused
  the defect does not have to be shown.

*The pattern:* Two facts decide this one. The maker is outside the EU, and the directive answers that with the
importer, without prejudice to the maker's own liability, so the injured person always has an operator in the EU to
claim against. And liability is strict, and it cannot be limited or excluded by contract toward the injured person.
The traps are three beliefs: only the designer answers, a disclaimer protects, and the injured person must prove
carelessness. As of November 2026, the directive covers products placed on the market after 9 December 2026, so these
bikes, sold from 2027, are inside it. Lesson 5.4.

## Section 5 on the course map

Domain II now holds, beside the privacy law of Section 4, the older laws that reach AI: intellectual property,
non-discrimination, consumer protection and product liability.

## Primary sources

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 53(1)(a), (c) and (d), 111(3), 113(b), Annex XI section 1 point 2(c),
  and recitals 107-108, http://data.europa.eu/eli/reg/2024/1689/oj
- Directive (EU) 2019/790 (copyright in the Digital Single Market), Arts. 2(2) and 4,
  http://data.europa.eu/eli/dir/2019/790/oj
- Directive 2001/29/EC (copyright in the information society), Arts. 2 and 3(1),
  http://data.europa.eu/eli/dir/2001/29/oj
- Council Directive 2004/113/EC (equal treatment of men and women in goods and services), Arts. 2(b) and 5,
  http://data.europa.eu/eli/dir/2004/113/oj
- Court of Justice, Case C-236/09, Test-Achats, judgment of 1 March 2011,
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62009CJ0236
- European Commission, Guidelines on the application of Directive 2004/113/EC to insurance in the light of
  Test-Achats (2012/C 11/01), https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52012XC0113(01)
- Title VII of the Civil Rights Act of 1964, 42 U.S.C. § 2000e-2(k),
  https://www.govinfo.gov/content/pkg/USCODE-2024-title42/html/USCODE-2024-title42-chap21-subchapVI-sec2000e-2.htm
- Uniform Guidelines on Employee Selection Procedures, 29 CFR 1607.4(D),
  https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XIV/part-1607/section-1607.4
- FTC Act Section 5, 15 U.S.C. § 45(a)(1) and (n),
  https://www.govinfo.gov/content/pkg/USCODE-2024-title15/html/USCODE-2024-title15-chap2-subchapI-sec45.htm
- FTC Policy Statement on Deception (14 October 1983), appended to Cliffdale Associates, Inc., 103 F.T.C. 110, 174
  (1984), https://www.ftc.gov/legal-library/browse/ftc-policy-statement-deception
- FTC, Proposed Policy Statement Concerning the Suppression of Accuracy in Artificial Intelligence Systems, request for
  comments, 91 FR 41638 (7 July 2026), parts III and IV,
  https://www.govinfo.gov/content/pkg/FR-2026-07-07/html/2026-13628.htm
- Directive (EU) 2024/2853 on liability for defective products, Arts. 2, 5, 6, 8, 10 and 15,
  http://data.europa.eu/eli/dir/2024/2853/oj

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
