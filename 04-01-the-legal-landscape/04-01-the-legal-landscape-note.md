# Lesson 4.1 · The legal landscape: how law is tested on this exam

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Most of the law that governs AI was written before anyone pictured AI. It regulates what is done
(processing personal data, lending, hiring, selling, making products), so it reaches an AI system without naming it.
AI-specific law adds duties on top, and standards and frameworks sit beside the law as voluntary tools. Domain II of the
exam covers all four families, and this map stays with you for Sections 4 to 8.

## The map: four families of law

| Family | Binding? | Examples (as of November 2026) | Taught in |
|---|---|---|---|
| **1 · Privacy and data protection law** | Binding | The EU's GDPR (applies since 25 May 2018); South Korea's privacy law; US state privacy laws | Section 4 |
| **2 · Other existing law** | Binding | Non-discrimination (equal treatment), consumer protection, intellectual property, product liability, and each sector's own rules | Section 5 |
| **3 · AI-specific law** | Binding | The EU AI Act; South Korea's AI Basic Act (in force since 22 January 2026); US state and city laws, such as New York City's rule for AI hiring tools | Sections 6–7 |
| **4 · Standards and frameworks** | Voluntary | OECD AI Principles, NIST AI Risk Management Framework, ISO/IEC standards such as 42001 | Section 8 |

**Families 1 and 2 are technology-neutral and apply already.** Two examples from lending, a sector with its own rules:
- EU: under the new Consumer Credit Directive, which applies from 20 November 2026, a person whose creditworthiness
  assessment involves automated processing can ask the lender for human intervention: an explanation, a chance to give
  their view, and a review.
- United States: under Regulation B, a lender that refuses credit must give the applicant specific principal reasons,
  whatever model produced the refusal.

**Family 4 binds only by choice.** A standard or framework binds an organization when it chooses to adopt it (for
example, by seeking ISO/IEC 42001 certification) or when a contract requires it.

**The families stack.** The EU AI Act states that it does not affect the GDPR (Art. 2(7)). So, as of November 2026, an
AI hiring tool used in the EU answers to data protection law and non-discrimination law today, and to the AI Act's
high-risk rules from 2 December 2027 (older material says 2 August 2026, the date before the 2026 amendment).

## Three privacy words

| Word | What it means | Example |
|---|---|---|
| **Personal data** | Any information relating to an identified or identifiable living person | A job applicant's CV |
| **Controller** | Decides why and how personal data is processed, and carries the main legal responsibility | The employer using a CV-ranking tool |
| **Processor** | Processes personal data on behalf of a controller and on its instructions | The vendor running the tool for that employer |

**Each law has its own role words.** The GDPR has controllers and processors; the EU AI Act has providers and deployers.
One company can hold a role in each at the same time. When a question names a law, answer with that law's word.

## Larkfield on the map (fictional company)

| Party | GDPR role | EU AI Act role |
|---|---|---|
| Larkfield Financial | Controller of its applicants' and customers' data: it decides what its credit model, hiring screener, customer assistant and identity check are for | Deployer of its systems (and provider of the ones it builds or puts into service under its own name, taught in Section 6) |
| Aldermoor (the assistant's model) | Processor | Provider of a general-purpose AI model |
| Sievewell (the hiring screener) | Processor | Provider of the screener |
| Mirelle (the face-match identity check) | Processor | Provider of the identity check |

**Who enforces.** In Month 10, Johanna Brehm, an applicant refused in Germany, complains to a German data protection
authority. Her complaint goes to Ireland, because Larkfield's main establishment in the EU is in Dublin, which makes
Ireland's authority the lead supervisory authority for Larkfield's cross-border processing (GDPR Arts. 4(16), 56).
Lesson 4.4 covers the details.

## How the exam tests law: three questions, in order

Legal questions rarely ask for an article number. They give a scenario with a place, a date and an actor, and you apply
the rule.

| Question | What you check |
|---|---|
| 1 · Which law? | Which family is in play: privacy, other existing law, AI-specific law, or a voluntary standard |
| 2 · Does it reach this case? | Territory (where the system is placed or the people are), subject (personal data? an AI system? a listed use?), date (in force yet?) |
| 3 · Who holds the duty? | The role in that law: controller or processor, provider or deployer |

Ask them in that order: a wrong family makes every later step wrong.

**The traps.** Most wrong options fail one of the three questions:
- **Waiting for an AI law** (fails question 2): existing law already reaches the case.
- **One law cancels another** (fails question 1): the families stack.
- **The wrong law's role** (fails question 3): a deployer is not a GDPR role; a processor is not an AI Act role.
- **A voluntary framework treated as binding**, or a binding law treated as optional (fails question 1).

## Key terms

- **Personal data:** any information relating to an identified or identifiable living person.
- **Controller:** the organization that decides why and how personal data is processed, and that carries the main
  legal responsibility for that processing.
- **Processor:** an organization that processes personal data on behalf of a controller and on its instructions.
- **Technology-neutral law:** a law written in terms of what is done (processing personal data, lending, hiring,
  selling, making a product) rather than the technology that does it, so that it applies to AI systems without naming
  them.

## The question from the lesson

**Question 1.** In November 2026, Tarrowby Foods, a food producer in Spain, starts using a vendor's AI tool that reads
job applicants' CVs and ranks them for its recruiters. Its operations director tells the board: "The EU AI Act's rules
for hiring tools apply only from 2 December 2027, so until then no law governs how we use this tool." Which statement
BEST describes Tarrowby's legal position?

- A. Data protection law applies now, with Tarrowby as controller of applicants' data
- B. No binding duty applies until December 2027, so a voluntary framework suffices
- C. The vendor carries the legal duties, because it built the tool that Tarrowby uses
- D. The AI Act will replace data protection law for hiring tools once its rules apply

**Answer: A.** Correct. Data protection law is technology-neutral and already in force: the GDPR has applied since 25 May
2018. The applicants' CVs are personal data, and Tarrowby decides why and how they are processed, so it is the
controller and owes the GDPR's duties now, whatever the AI Act's later dates.
- **B:** This repeats the director's mistake. The date is right for the AI Act's high-risk rules on hiring tools
  (2 December 2027, as of November 2026), but privacy and non-discrimination law already bind this use. Voluntary
  frameworks can help; they cannot stand in for binding law.
- **C:** Building the tool does not make the vendor responsible for Tarrowby's use of the applicants' data. Tarrowby
  decides why the CVs are processed, so it is the controller; a vendor that runs the tool on Tarrowby's instructions is
  most likely a processor, with narrower duties of its own.
- **D:** The AI Act states that it does not affect the GDPR (Art. 2(7)), so when its high-risk rules apply they add
  duties on top of data protection law. Families of law stack; one does not cancel another.

## Pause and answer

**Question 2.** Larkfield Financial (fictional) uses a hiring screener bought from Sievewell Talent. For each job
opening, Sievewell's service scores applicants' CVs for Larkfield's recruiters, under a contract that limits its use of
the data to Larkfield's documented instructions. Under the EU AI Act, Sievewell is the screener's provider. Under the
GDPR, which role does Sievewell MOST likely hold for this data?

- A. Controller, because it designed the model that decides how CVs are scored
- B. Processor, because it handles the data for Larkfield and on its instructions
- C. No GDPR role, because its duties as the screener's provider come from the AI Act
- D. Deployer, because its own service runs the scoring for every application it gets

**Answer: B.** Correct. Sievewell handles the applicants' data on Larkfield's behalf, under a contract that limits its
use of the data to Larkfield's documented instructions. That makes it a processor (GDPR Art. 4(8)); Larkfield, which
decides why the data is processed, is the controller.
- **A:** Designing the model is a different thing from deciding why this data is processed. Under the GDPR the
  controller decides the purposes and means of processing the applicants' data, and Larkfield decides why the CVs are
  scored and who sees the results; Sievewell processes them within Larkfield's instructions.
- **C:** The AI Act states that it does not affect the GDPR (Art. 2(7)), so being the screener's provider under the AI
  Act leaves Sievewell's data protection role in place. One company can hold a role in each law at the same time.
- **D:** Deployer is an EU AI Act role, and it belongs to the organization that uses the system under its own authority:
  Larkfield. The question asks for the role under the GDPR, so the answer must use that law's vocabulary.

## One more to try

**Question 3.** As of November 2026, Halvenna Software, based in Texas with no office outside the United States,
licenses an AI system that scores consumer loan applications to lenders in Ireland and in South Korea. Its general
counsel argues that, because Halvenna is established only in Texas, no foreign AI law can reach it. Which statement is
MOST accurate?

- A. Only US law can apply, because a law reaches a company only in the place it is established
- B. The EU AI Act can reach Halvenna, but South Korea's AI Basic Act covers only Korean firms
- C. Neither law applies until Halvenna opens a local office or names a local representative
- D. Both laws can reach it, since each covers foreign providers whose systems serve its market

**Answer: D.** Correct. Both laws follow the market. The EU AI Act applies to providers placing AI systems on the EU
market, wherever they are established (Art. 2(1)(a)); South Korea's AI Basic Act, in force since 22 January 2026,
applies to conduct abroad that affects the Korean market or users (Art. 4(1)).
- **A:** Many laws reach past their borders by following the market or the people affected. The EU AI Act covers
  providers that place AI systems on the EU market wherever they are established (Art. 2(1)(a)), and South Korea's AI
  Basic Act applies to conduct abroad that affects its market or users (Art. 4(1)).
- **B:** South Korea's AI Basic Act reaches abroad too: it applies to conduct outside Korea that affects the Korean
  market or users (Art. 4(1)). Lenders scoring Korean applicants with Halvenna's system affect that market, so the Korean
  law can reach Halvenna as well.
- **C:** Naming a local representative is a duty that may follow once a law applies, not a condition for it applying.
  Both laws reach the provider through the market it serves; appointing a representative can then be one of its duties.

Reach is about scope; each duty still applies from its own date (the EU's high-risk rules for credit scoring from
2 December 2027, as of November 2026).

## Primary sources

- GDPR, Regulation (EU) 2016/679, Arts. 3, 4(1), 4(7), 4(8), 4(16), 56 and 99, http://data.europa.eu/eli/reg/2016/679/oj
- EU AI Act, Regulation (EU) 2024/1689, Arts. 2(1), 2(7), 3(3), 3(4), 113(c) and Annex III points 4 and 5,
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj ; as amended by Regulation (EU) 2026/1744,
  http://data.europa.eu/eli/reg/2026/1744/oj
- Consumer Credit Directive, Directive (EU) 2023/2225, Arts. 18(8) and 48, http://data.europa.eu/eli/dir/2023/2225/oj
- Regulation B, 12 CFR 1002.9 (notifications and statement of specific reasons),
  https://www.consumerfinance.gov/rules-policy/regulations/1002/9/
- South Korea, Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for Trust
  (Act No. 20676, as amended), Art. 4 and Addenda Art. 1, official English translation (KLRI),
  https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=73499
- New York City, Automated Employment Decision Tools (Local Law 144 of 2021), Department of Consumer and Worker
  Protection, https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
