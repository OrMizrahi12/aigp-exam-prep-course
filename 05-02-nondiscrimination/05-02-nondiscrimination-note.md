# Lesson 5.2 · Non-discrimination law: employment, credit, lending, housing, insurance

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Non-discrimination law is older than AI and applies to a model's decisions as to anyone else's. It
protects people from being disadvantaged because of a **protected characteristic** (race, color, sex, religion,
national origin, age, disability, and in some laws more: marital status and public assistance income in US credit,
familial status in US housing). It catches discrimination in two shapes, and each setting where a model is used
(hiring, credit, mortgages, renting, insurance) has its own law and asks something different of the system.

## The two shapes

| | Disparate treatment | Disparate impact |
|---|---|---|
| What it is | People treated differently **because of** a protected characteristic | A practice that **looks neutral** falls more heavily on a protected group |
| Intent | The characteristic is the reason | None needed |
| In a model | The characteristic is an input, or a stand-in (proxy) was chosen to do its job | Neutral-looking features rebuild an old skew learned from past decisions |
| Removing the characteristic from the inputs | Answers it | **Does not answer it** |
| EU name | Direct discrimination | Indirect discrimination: banned unless objectively justified by a legitimate aim, with means that are appropriate and necessary |

Most AI cases are disparate impact cases.

## The disparate impact test (US employment law, Title VII)

| Step | Who must show what |
|---|---|
| 1 · Impact shown | The challenger shows that a particular practice causes a disparate impact, usually by comparing selection rates. US federal agencies treat a group's selection rate **under four-fifths (80%) of the highest group's rate** as evidence of adverse impact: a rule of thumb that gives no safe harbor (29 CFR 1607.4(D)) |
| 2 · Business necessity | The employer must show the practice is **job-related** for the position and **consistent with business necessity** |
| 3 · Less discriminatory alternative | Even then, the employer loses if a less discriminatory alternative practice existed and it refused to adopt it (42 U.S.C. § 2000e-2(k)) |

## One model, five settings: what each law demands (as of November 2026)

| Setting | Main US law | What it demands of an AI system |
|---|---|---|
| **Hiring** | Title VII (disparate impact written into the statute since 1991), the Age Discrimination in Employment Act (40 and over), the Americans with Disabilities Act | The impact test above; the employer stays liable for a vendor's tool. New York City: an independent bias audit within the year before use, a published summary and candidate notice. Illinois (from 1 January 2026): no AI use with a discriminatory effect, no zip codes as a proxy, notice of AI use |
| **Consumer credit** | Equal Credit Opportunity Act and Regulation B (adds marital status, age, public assistance income) | A declined applicant gets the **specific principal reasons** (or notice of the right to them); "did not reach our qualifying score" is not enough, whatever the model type. Since 21 July 2026 Regulation B states that the effects test does not apply; disparate treatment and deliberate proxies stay banned. A lender may not discount income because it is a pension or part-time |
| **Mortgages** | Fair Housing Act and the Equal Credit Opportunity Act | Disparate impact claims stand under the Fair Housing Act (Supreme Court, 2015) |
| **Renting a home** | Fair Housing Act | A landlord's tenant-screening score can be challenged for its impact |
| **Insurance** | State insurance law | No unfair discrimination in rates; Colorado requires insurers to show how they test algorithms, models and outside consumer data for unfair discrimination. **EU**: sex may not lead to different individual premiums and benefits (Court of Justice, *Test-Achats*, from 21 December 2012) |

**Where the federal agencies stand (as of November 2026).** The employment regulator removed its AI guidance in
January 2025, and the consumer credit regulator withdrew its circulars on adverse action notices for complex models in
May 2025; the statutes and the regulations those documents explained did not change, and private suits continue. The
housing regulator proposed removing its own discriminatory-effects rule in January 2026; the proposal is not final, and
the claim rests on the statute anyway.

**In the EU** the equality directives cover employment (race, religion or belief, disability, age, sexual orientation,
sex) and access to goods and services including housing (race; sex). The EU AI Act lists AI used in hiring, in credit
scoring and in life and health insurance pricing as high-risk; Section 6 covers it.

## At Larkfield Financial (fictional)

- **Hiring screener (deployer of a vendor's model).** Month 14: Larkfield's quarterly check found women applying for
  technology roles scoring at 71 percent of the men's rate, under four-fifths, and CVs with a gap of over a year scoring
  11 points lower. Sex is not an input, so this is disparate impact, and a career gap can stand in for time spent caring
  for family. Larkfield cannot retrain Sievewell's model, but as the employer it carries the risk: the next questions
  are whether the ranking is job-related and whether a less discriminatory way to rank exists. For roles in Dublin and
  Amsterdam, the same facts would raise indirect discrimination under EU law.
- **Credit model (developer and deployer).** Month 6: applicants aged 60 and over were approved at 76 percent of the
  rate of younger applicants, under Larkfield's 80 percent trigger. Cause: pension income scored as unstable. Fixing
  the feature brought the ratio to 88 percent. In the United States, Regulation B separately bars discounting income
  because it is a pension. Larkfield US tests its credit model for disparate impact as its own policy, and its decline
  reasons come from a method that finds the factors weighing most in each score.

## The traps

1. **A clean input list.** Leaving the protected characteristic out answers disparate treatment only.
2. **A vendor's name.** The employer (or lender) answers for the tool it chose and uses.
3. **Withdrawn guidance or one changed regulation.** Agency guidance and one setting's regulation can change; the
   statutes, and the other settings' laws, stay. Know which route still carries disparate impact.

## Key terms

- **Protected characteristic**: a personal trait, such as race, sex, religion, national origin, age or disability,
  on the basis of which non-discrimination law forbids disadvantaging a person.
- **Disparate treatment**: discrimination in which people are treated differently because of a protected
  characteristic.
- **Disparate impact**: discrimination in which a practice that looks neutral disproportionately harms a protected group
  and is not justified by a legitimate need that could not be met in a less harmful way.
- **Four-fifths rule**: a US rule of thumb: a group's selection rate below 80 percent of the highest group's rate is
  generally evidence of adverse impact.
- **Less discriminatory alternative**: a different practice that would meet the same legitimate need with less
  disparate impact; in US employment law, refusing one defeats a business-necessity defense.
- **Adverse action notice**: the notice a US creditor gives when it declines or worsens credit, with the specific
  principal reasons for the action or the applicant's right to obtain them.

## The question from the lesson

**A freight company in the United States ranks applicants for dispatcher jobs with a vendor's AI tool. Sex is not one of
the tool's inputs. After a year, women are selected at 61 percent of the rate for men. A rejected applicant sues the
company under Title VII. Which statement BEST describes the company's position?**

- A. It is protected, because sex is not one of the tool's inputs. *Wrong.* A missing input answers disparate treatment
  only; a neutral tool that selects women at a far lower rate can still be unlawful disparate impact, which Title VII
  writes into the statute.
- B. Only the vendor can be liable, because it built and trained the tool. *Wrong.* The selection practice is the
  company's own, so it answers for the tool's impact; a vendor's possible liability does not shield it.
- **C. It may be liable unless it shows the ranking is job-related and necessary. Correct.** A rate at 61 percent of the
  men's is well under four-fifths, so it is evidence of disparate impact; the company must show the practice is
  job-related and consistent with business necessity, and it can still lose if it refused a less discriminatory
  alternative.
- D. It is liable for disparate treatment, because women fared worse than men. *Wrong.* Disparate treatment needs the
  trait, or a deliberate proxy, as the reason; worse outcomes from a tool that never uses sex are disparate impact.

## Pause and answer

**1. Larkfield US declines a loan applicant in Denver using its credit model. The draft adverse action notice says only
that the application did not reach the minimum score of Larkfield's credit scoring system. Which statement BEST
describes this draft under Regulation B?**

- **A. It falls short, because a missed score is not a specific reason for declining. Correct.** Regulation B requires
  specific principal reasons and says that failing a qualifying score on the creditor's scoring system is insufficient;
  the notice names the factors that weighed most, or tells the applicant of the right to ask for them.
- B. It is enough, because a complex model cannot give reasons that people can understand. *Wrong.* The rule names no model
  type and exempts none; a model that cannot produce reasons should not be making this decision.
- C. It is enough, because the agency withdrew its circulars on complex credit models. *Wrong.* The circulars were
  withdrawn in May 2025, but the duty comes from the regulation itself, which is unchanged.
- D. It is enough, provided an underwriter reviewed the decline before it was sent. *Wrong.* A human review is a
  safeguard; it does not change what the notice must contain.

**2. As of November 2026, a US mortgage lender's model approves Black applicants at a far lower rate than white
applicants, and nothing suggests intent. The compliance lead says federal law dropped disparate impact in lending this
year, so the lender need only show that race is not an input. Which statement BEST fits?**

- A. The lead is right, because Regulation B no longer applies the effects test. *Wrong.* That change, in force from
  21 July 2026, reached the credit regulation only; a mortgage is also covered by the Fair Housing Act.
- **B. The lead is wrong, because the Fair Housing Act still supports impact claims. Correct.** The Act covers loans to
  buy a home, the Supreme Court recognized disparate impact claims under it in 2015, and the housing regulator's
  proposal to drop its own rule is not final.
- C. The lead is right, provided the approval rates pass the four-fifths rule. *Wrong.* Four-fifths is a rule of thumb
  from the employee selection guidelines and gives no safe harbor; a far lower approval rate is evidence of impact.
- D. The lead is wrong, because the employment regulator's AI guidance applies here. *Wrong.* That guidance was removed
  in January 2025 and addressed hiring; the claim stays open because of the Fair Housing Act itself.

## Primary sources

- Title VII of the Civil Rights Act of 1964, 42 U.S.C. § 2000e-2 (subsection (k): disparate impact),
  https://www.law.cornell.edu/uscode/text/42/2000e-2
- Age Discrimination in Employment Act, 29 U.S.C. § 631, https://www.law.cornell.edu/uscode/text/29/631
- Uniform Guidelines on Employee Selection Procedures, 29 CFR 1607.4(D),
  https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XIV/part-1607
- Regulation B, 12 CFR 1002.2(z), 1002.6, 1002.9, https://www.ecfr.gov/current/title-12/chapter-X/part-1002
- CFPB final rule on Regulation B (22 April 2026, effective 21 July 2026),
  https://www.federalregister.gov/documents/2026/04/22/2026-07804/equal-credit-opportunity-act-regulation-b
- CFPB withdrawal of guidance, 90 FR 20084 (12 May 2025), https://www.govinfo.gov/content/pkg/FR-2025-05-12/html/2025-08286.htm
- Fair Housing Act, 42 U.S.C. § 3604 and § 3605, https://www.law.cornell.edu/uscode/text/42/3605 ; 24 CFR 100.500,
  https://www.ecfr.gov/current/title-24/subtitle-B/chapter-I/subchapter-A/part-100
- Texas Dept. of Housing and Community Affairs v. Inclusive Communities Project, 576 U.S. 519 (2015),
  https://www.law.cornell.edu/supremecourt/text/13-1371
- HUD proposed rule on the disparate impact standard (10 August 2026),
  https://www.federalregister.gov/documents/2026/08/10/2026-16228/huds-implementation-of-the-fair-housing-acts-disparate-impact-standard-amendments-to-huds-title-vi
- New York City, automated employment decision tools,
  https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page
- Illinois Public Act 103-0804 (Human Rights Act, 775 ILCS 5/2-102(L)),
  https://www.ilga.gov/legislation/publicacts/fulltext.asp?Name=103-0804
- Colorado Division of Insurance, SB21-169,
  https://doi.colorado.gov/for-consumers/sb21-169-protecting-consumers-from-unfair-discrimination-in-insurance-practices
- Council Directive 2000/43/EC, Arts. 2–3, http://data.europa.eu/eli/dir/2000/43/oj ; Council Directive 2000/78/EC,
  http://data.europa.eu/eli/dir/2000/78/oj ; Council Directive 2004/113/EC, http://data.europa.eu/eli/dir/2004/113/oj
- Court of Justice, Case C-236/09, *Association belge des Consommateurs Test-Achats*, 1 March 2011,
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62009CJ0236

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
