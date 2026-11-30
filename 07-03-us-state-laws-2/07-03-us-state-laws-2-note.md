# Lesson 7.3 · United States, part 2: targeted state laws

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** American state AI law comes in two shapes. A **comprehensive** law, like Colorado's (lesson 7.2), covers
AI used in consequential decisions across many areas and splits duties between developer and deployer. Most states
went the other way: a **targeted** law picks one use, technology or harm and sets one duty for whoever touches it. To
answer a state-law question, find the target first, then the party the law binds, then who can enforce it.

**A third route: privacy rules.** As of November 2026, California regulates automated decision-making technology (ADMT)
through its privacy regulations (CCPA). From 1 January 2027, a business that uses ADMT to make a significant decision
about a consumer (such as a loan, housing, a job, education or health care) must give a notice before use, an
opt-out and access. Lesson 4.4 covers the risk assessment those rules also require.

## The grid: six targets

| Target | Example law | Who it binds | Main duty | Status (as of Nov 2026) |
|---|---|---|---|---|
| Talking to a bot | Utah, Generative AI Consumer Disclosures (Utah Code Title 13, Chapter 77) | The business (supplier) that uses generative AI with consumers | Say it is AI when a person clearly asks; licensed professions say so up front in high-risk interactions, such as financial or medical advice | In force (since 2024; current text from 2025, amended 2026) |
| Synthetic content | California AI Transparency Act (SB 942, as amended) | The maker (covered provider) of a public generative AI system | Hidden (latent) provenance disclosures in AI-generated images, audio and video, and a free tool to check content for them | Operative since 2 August 2026 |
| Hiring decisions | New York City Local Law 144 | The employer or employment agency that uses an automated employment decision tool | Independent bias audit within one year before use, a public summary of results, notice to candidates | Enforced since 5 July 2023 |
| Biometric data | Illinois Biometric Information Privacy Act (BIPA) | Any private entity that collects or obtains biometric identifiers, such as a faceprint or fingerprint | Written release before collection; a public retention and destruction schedule | In force; financial institutions under federal financial privacy law are exempt |
| Frontier models | California SB 53 (Transparency in Frontier AI Act); New York RAISE Act | The frontier developer that trains the model (training compute over 10 to the 26th power operations); heavier duties for large developers (also over USD 500 million revenue) | Publish a safety framework (large developers) and transparency reports; report critical safety incidents (California: within 15 days; New York: within 72 hours) | California in force since 1 January 2026; New York from 1 January 2027 |
| Intended harms | Texas Responsible AI Governance Act (TRAIGA, HB 149) | Anyone who develops or deploys an AI system | No AI developed or deployed with the intent to cause listed harms: manipulation toward self-harm, harm to others or crime; unlawful discrimination; certain sexual content; government social scoring | In force since 1 January 2026 |

Also in the hiring row: Illinois's amended Human Rights Act (from 1 January 2026) bars employers from using AI that has
a discriminatory effect on protected characteristics, or zip codes as a proxy for them, and requires notice of AI use
(lesson 5.2).

**Who it binds, in one line.** The maker carries the duty for synthetic content and frontier models; the business
using the tool carries it for bots and hiring; anyone at all for biometrics and intended harms.

**Texas, in detail.** "A disparate impact is not sufficient by itself to demonstrate an intent to discriminate"
(Bus. & Com. Code § 552.056(c)). Only the attorney general enforces it, after a written notice and a 60-day chance to
cure; there is no private right of action. Most of its disclosure duties fall on government agencies and health-care
providers.

## Who can bring the case

| Law | Enforced by |
|---|---|
| Utah disclosure law | The state Division of Consumer Protection (fines up to USD 2,500 a violation) |
| New York City Local Law 144 | The city's Department of Consumer and Worker Protection (complaints online) |
| Texas TRAIGA | The attorney general only, after a 60-day cure period |
| California SB 53 | The attorney general (civil penalties up to USD 1 million a violation) |
| **Illinois BIPA** | **The person harmed**: a private right of action to sue the company for damages, fees and other relief |

That private right of action is why BIPA produces so many lawsuits, and why exam stems test it.

**Two Seventh Circuit rulings of 2026 (they bind only the federal courts of that circuit: Illinois, Indiana and
Wisconsin; Illinois's own courts have not ruled on either point).**
- *Cisneros v. Nuance Communications* (No. 24-2982, 28 Aug 2026): BIPA's exemption for financial institutions also
  covers a vendor "to the extent that it authenticates the identity" of a financial institution's customers. Anything
  else the vendor does with the biometric data is outside that reasoning.
- *G.T. v. Samsung Electronics America* (No. 25-1120, 7 Aug 2026): BIPA's duties need control over the data; face
  data that a maker's software builds and keeps only on the user's own device, out of the maker's reach, has not been
  collected by the maker. Data sent to a company's servers is another matter.

## At Larkfield (the course's fictional company)

| System | Law that reaches it | Who carries it | Larkfield's move |
|---|---|---|---|
| Hiring screener, New York City roles | NYC Local Law 144 | Larkfield, the employer | Independent bias audit (Month 6), published summary, candidate notices at least 10 business days ahead |
| Hiring screener, Chicago roles | Illinois Human Rights Act | Larkfield, the employer | Applicants told that AI is used; no zip codes as a proxy |
| Customer assistant | New York RAISE Act | Aldermoor Labs, the model's maker | Larkfield only builds on the model; its AI disclosure is Larkfield's own policy |
| Identity check | Illinois BIPA | Not the lender, a financial institution; the vendor, Mirelle, is exempt for the check in the Seventh Circuit | Keep collecting the written release for Mirelle |

**The decision.** I'd keep collecting the release for Mirelle, because *Cisneros* binds only the Seventh Circuit's
federal courts and Illinois's own courts have not ruled. BIPA does not bind Larkfield US; it can still reach anything
Mirelle does with the faceprints beyond verifying customers (training its own models, for example).

## Key terms

- **Comprehensive AI law:** one law setting duties by role for AI used in decisions across many areas (Colorado's).
- **Targeted AI law:** a law aimed at one use, technology or harm of AI, with its own duty and its own bearer.
- **Bias audit:** an independent evaluation of an automated tool's selection or scoring rates across demographic
  groups, required by some US local laws for tools used in hiring or promotion.
- **Frontier model:** a general-purpose model at the leading edge of capability, typically defined in law by its
  training compute or cost.
- **Private right of action:** a person's right to sue under a law directly, without waiting for a public official.

## Exam traps

1. **Maker or business?** Each targeted law names its own bearer. Do not put a maker's duty (frontier frameworks,
   provenance marks) on the business that uses the tool, or a user's duty (bias audit, disclosure) on the maker.
2. **Waiting for an official.** Most state AI laws are enforced by an attorney general or an agency. BIPA lets the
   person harmed sue.
3. **Colorado everywhere.** Colorado's developer and deployer duties apply only under Colorado's law; do not carry
   them into another state's question.

## Practice questions

### Question 1 (opening question)

A gym chain in Chicago lets members check in with a face scan. The scan runs on a vendor's software, and the
faceprints are stored in the vendor's cloud. The chain never asked members for a written release before their first
scan. One member wants to take action over it. Under Illinois's Biometric Information Privacy Act, which statement is
MOST accurate?

- A. Only the state attorney general can act, as under most state AI laws
- B. The member can sue in court for damages without waiting for any official
- C. No one can act, because only the vendor's cloud ever held the faceprints
- D. The member must first give 60 days' notice so the chain can cure the gap

**Answer: B.**
- *Only the attorney general:* most targeted state AI laws work that way, which is why it tempts. BIPA is the
  exception: the person whose biometric data was taken can sue the company directly.
- *The member can sue (correct):* BIPA requires a written release before a private entity collects a faceprint, and a
  person whose data was taken without one can sue for damages, fees and other relief. A gym is not a financial
  institution, so that exemption does not apply.
- *No one can act:* using a vendor does not put the data beyond the law. Data held on a company's servers, which it
  controls, stays within BIPA; the 2026 on-device ruling covers data that never leaves the user's own device.
- *60 days' notice:* a notice-and-cure period belongs to Texas's AI law, where the attorney general must give it
  before suing. BIPA has no such step.

### Question 2

A retailer in New York City starts using a vendor's AI tool that scores applicants for store manager jobs and ranks
them for interviews. The vendor tells the retailer that compliance is its job, since it built the tool. Under the
city's Local Law 144, who must make sure a bias audit exists before use?

- A. The retailer, because the city's law binds the employer or agency using the tool
- B. The vendor, because it built the tool and can test it on all its clients' data
- C. Both of them equally, because state AI laws split duties between the two roles
- D. The city's consumer agency, which audits each tool before any employer may use it

**Answer: A.**
- *The retailer (correct):* the law binds the employer or employment agency that uses the tool: a bias audit within
  one year before use, a public summary and notices to candidates, whoever built the tool.
- *The vendor:* the developer-for-deployer trap. A vendor may pay for the audit and share it, but using only an audited
  tool stays the employer's duty.
- *Both equally:* a split between developer and deployer is Colorado's comprehensive model (lesson 7.2). The city's
  rule is targeted, with one bearer.
- *The city's consumer agency:* the agency enforces the law and takes complaints; it does not audit or approve tools.
  An independent auditor does the audit.

### Question 3

Larkfield's customer assistant runs on Aldermoor 5, a general-purpose model that Aldermoor Labs trained above New
York's compute threshold; Aldermoor's revenue is above the law's revenue threshold too. The assistant serves New York
customers. A board member reads that New York's frontier AI law, the RAISE Act, demands a safety framework and fast
incident reports. Under the RAISE Act, on whom do these duties fall?

- A. Larkfield US, because it offers the assistant to New York customers
- B. Larkfield, because the EU AI Act makes it the assistant's provider
- C. Aldermoor Labs, because the Act binds the developer of the frontier model
- D. Every company building on Aldermoor 5, because the duties follow the model

**Answer: C.**
- *Larkfield US:* serving customers in the state makes it a business that uses the model, not a frontier developer.
- *Larkfield as EU provider:* under the EU AI Act Larkfield provides its assistant, but that role belongs to EU law and
  does not carry into New York's statute.
- *Aldermoor Labs (correct):* as of November 2026, the RAISE Act applies from 1 January 2027 to frontier developers:
  every one reports critical safety incidents within 72 hours, and the large ones also publish a safety framework.
  Aldermoor trained the model. (Larkfield's story is set after that date.)
- *Every company building on it:* frontier-model laws bind the developer that trains the model; companies that build on
  it answer to other laws for what they do with it.

## Primary sources

- Utah Code Title 13, Chapter 77 (Generative Artificial Intelligence: Consumer Disclosures and Enforcement):
  <https://le.utah.gov/xcode/Title13/Chapter77/13-77.html>
- California AI Transparency Act (SB 942) and its 2026 amendment (SB 1000), bill pages:
  <https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202320240SB942>
- California SB 53, Transparency in Frontier Artificial Intelligence Act:
  <https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB53>
- California Privacy Protection Agency, approved CCPA regulations on ADMT and risk assessments:
  <https://cppa.ca.gov/regulations/pdf/ccpa_updates_cyber_risk_admt_appr_text.pdf>
- New York City, Automated Employment Decision Tools (Local Law 144):
  <https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page>
- New York RAISE Act (S8828): <https://www.nysenate.gov/legislation/bills/2025/S8828>
- Illinois Biometric Information Privacy Act (740 ILCS 14):
  <https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=3004&ChapterID=57>
- Illinois Human Rights Act amendment (Public Act 103-0804):
  <https://www.ilga.gov/legislation/publicacts/fulltext.asp?Name=103-0804>
- *Cisneros v. Nuance Communications*, No. 24-2982 (7th Cir. 2026):
  <https://www.govinfo.gov/content/pkg/USCOURTS-ca7-24-02982/pdf/USCOURTS-ca7-24-02982-0.pdf>
- *G.T. v. Samsung Electronics America*, No. 25-1120 (7th Cir. 2026):
  <https://www.govinfo.gov/content/pkg/USCOURTS-ca7-25-01120/pdf/USCOURTS-ca7-25-01120-0.pdf>
- Texas HB 149 (TRAIGA), enrolled text: <https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.htm>

Related lessons: 4.4 (California's risk assessment), 4.6 (biometric data), 5.2 (nondiscrimination: New York City and
Illinois), 6.10 (general-purpose AI models), 7.2 (Colorado's comprehensive model), 7.4 (the federal picture), 7.5
(comparing the regimes).

*Indicator numbers are this course's.*
