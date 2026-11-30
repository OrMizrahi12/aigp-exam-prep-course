# Lesson 7.5 · Comparing the regimes

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Section 7 taught three bodies of AI law beyond the EU, and Section 6 taught the EU AI Act. This lesson
adds no new law: it lays the four regimes side by side on the questions the exam asks, so that a "which regime?" stem
can be answered row by row. The one rule to keep: **every law runs its own test.** A label from one law (high-risk,
high-impact, consequential decision) never settles a question under another.

## Study sheet: the four regimes side by side (status as of November 2026)

| Question | EU AI Act | South Korea's AI Basic Act | US states | US federal |
|---|---|---|---|---|
| **Reach** | Providers placing a system on the EU market or putting it into service there, wherever based; deployers in the EU; providers and deployers abroad when the output is used in the EU | Conduct in Korea and conduct abroad that affects Korea's market or users; AI used only for defense or national security is out | Each state's own law. Colorado's 2026 law binds any person doing business in Colorado; its 2024 Act protected Colorado residents | No AI statute of general reach; existing laws reach the lending, hiring and selling they already govern |
| **Banned uses** | A list of prohibited practices (social scoring among them), applying since 2 Feb 2025 | None | Texas TRAIGA bans developing or deploying AI with intent to cause listed harms; disparate impact alone does not show intent | No AI ban list |
| **Risk label and its test** | **High-risk AI system**: a listed use (Annex III, credit scoring included) or a safety component of a regulated product; the Art. 6(3) way out, closed for profiling | **High-impact AI**: a listed area (hiring, loan screening, health care, energy and others) **plus** a possible significant effect on life, safety or fundamental rights; self-assessed, ministry confirmation optional | **Consequential decision** (Colorado): a decision with a material effect on education, a job, lending, housing, insurance, health care or government services. The 2024 Act called a system that is a substantial factor in one a "high-risk AI system"; the 2026 law speaks of technology that materially influences one | No federal risk class |
| **Who owes duties** | Provider, deployer, importer, distributor, authorized representative | AI business operators (development and use); a domestic representative for large foreign operators | Developer and deployer (Colorado); targeted laws name their own bearer: the employer, the maker, whoever collects | Whoever the statute covers: the lender, the employer, the business |
| **Core duty** | Requirements for high-risk systems (risk management, data governance, documentation, logs, human oversight, accuracy) | Five measures for high-impact AI: risk management, explanation as far as feasible, user protection, human oversight, documents | 2024 model: reasonable care against algorithmic discrimination. 2026 law: transparency duties only | Existing law: specific reasons for a credit decline (Regulation B), no unfair or deceptive practices (FTC Act), no discrimination in hiring (Title VII) |
| **Assessments** | Conformity assessment by the provider before the market; fundamental rights impact assessment (FRIA) by certain deployers, credit scoring included, before first use | Impact assessment on fundamental rights: an effort duty ("shall endeavor") | 2024 model: deployer impact assessment for each high-risk system deployed, then yearly and after a substantial modification. 2026 law: none. New York City: an independent bias audit for hiring tools | No federal statute requires an AI impact assessment from a company |
| **Transparency** | Tell people they are dealing with an AI system; machine-readable marking of generated output; deepfakes labelled (since 2 Aug 2026) | Notice **in advance** for high-impact or generative AI; generated output marked; realistic synthetic media flagged | Colorado 2026: notice at the point of interaction, the technology's role described within 30 days of an adverse decision, correction, human review. Utah: say it is AI when clearly asked | Adverse-action notice with the specific principal reasons, whatever the model |
| **Largest models** | General-purpose AI models: duties for all providers; systemic risk presumed above 10²⁵ FLOP | Safety duties at 10²⁶ FLOP plus two further criteria | California SB 53 and New York's RAISE Act: frontier developers above 10²⁶ operations | No binding duty; a voluntary framework (EO 14409) |
| **Who enforces** | National market surveillance authorities (for a bank's credit model, the financial supervisor); the Commission's AI Office for general-purpose AI models | Ministry of Science and ICT: data requests, investigation, stop or correction orders | Usually the attorney general or a state agency; Colorado's attorney general alone | Agencies applying existing law: FTC, CFPB, EEOC |
| **Top penalty** | EUR 35 million or 7 % of worldwide turnover (prohibited practices), whichever is higher; EUR 15 million or 3 %; EUR 7.5 million or 1 % | KRW 30 million, for three failures only (no advance notice, no domestic representative, an ignored order); fines deferred at least a year from 22 Jan 2026 | Set law by law: Colorado through its consumer protection act, after a 60-day chance to cure until 2030; Utah up to USD 2,500 a violation; California SB 53 up to USD 1 million a violation | Set by each statute |
| **Can a person sue?** | The AI Act gives a complaint to a market surveillance authority and, for some decisions, an explanation; claims for damages go through national law | Enforcement is by the ministry | Not under Colorado's law or Texas TRAIGA; **yes under Illinois BIPA** (a private right of action) | Yes under some statutes, such as Title VII for job discrimination |
| **In force** | Entered into force 1 Aug 2024; prohibitions 2 Feb 2025; general-purpose AI rules 2 Aug 2025; transparency 2 Aug 2026; high-risk listed uses 2 Dec 2027; products 2 Aug 2028 | Since 22 Jan 2026 | Colorado's 2026 law from 1 Jan 2027 (the 2024 Act was replaced before its duties began); Texas since 1 Jan 2026 | The existing laws apply now; executive orders bind agencies, and an order cannot preempt a state law; Congress had not preempted state AI laws |

**Answer stems about the 2024 Colorado AI Act in its own terms.** The Body of Knowledge reflects the 2024 Act; the law
in force from 1 January 2027 is SB 26-189 (lesson 7.2).

## One system across four regimes: Larkfield's credit model (fictional company)

| Where | Law | Label | What Larkfield owes |
|---|---|---|---|
| Dublin (EU bank) | EU AI Act | High-risk (credit scoring, Annex III 5(b); profiling closes the way out) | As provider: conformity assessment by internal control, declaration, CE marking, registration, post-market monitoring. As deployer: FRIA before first use. From 2 Dec 2027 |
| Seoul (Larkfield Korea) | AI Basic Act | High-impact AI (loan screening; declines in the automatic band with no person) | Advance notice that AI is used; the five measures; main points posted online; records kept five years; an impact assessment as an effort |
| Denver (Larkfield US) | Colorado SB 26-189 | Technology that materially influences a consequential decision (lending) | Notice at the point of interaction; the model's role described within 30 days of a decline; correction; human review and reconsideration; records three years. Impact assessments kept as Larkfield policy, not a legal duty |
| All US markets | Regulation B, FTC Act | No AI label | Specific principal reasons on every decline; no deceptive claims about the model |

**Decision in the lesson:** keep one group file on the model and classify it under each law separately, because
each label brings its own test, its own duties and its own enforcer.

## All four Larkfield systems by market (where each law applies)

| System | EU | South Korea | United States |
|---|---|---|---|
| Credit model (built in house) | High-risk; provider and deployer | High-impact AI | Colorado SB 26-189 (lending); Regulation B reasons |
| Hiring screener (bought from Sievewell) | High-risk; Larkfield deployer, Sievewell provider | Not used | New York City bias audit (NYC roles); Illinois Human Rights Act notice and no discriminatory effect (Chicago roles); Colorado SB 26-189 (Denver roles); Title VII |
| Customer assistant (on Aldermoor 5) | Transparency duties; Larkfield provides the assistant | Generative AI: advance notice and labels | No Colorado duty (it decides nothing); AI disclosure as Larkfield policy; FTC Act |
| Identity check (bought from Mirelle) | Minimal risk under the AI Act (verification is carved out); the GDPR still guards the faceprints | Not used | BIPA does not bind the lender. Since 2026 the Seventh Circuit also exempts the vendor to the extent it verifies the lender's customers; that ruling binds only that circuit's federal courts, and anything else Mirelle does with the faceprints is still BIPA's business. No Colorado SB 26-189 duty (identity verification is excluded) |

## Key terms

- **High-risk AI system:** under the EU AI Act, a system that is a safety component of, or is itself, a product
  covered by listed EU product laws requiring third-party conformity assessment, or that is used in one of the areas
  listed in Annex III, unless an exception shows it poses no significant risk.
- **High-impact AI:** South Korea's category of AI used in listed areas, such as health care, energy, hiring, lending
  and public services, that can significantly affect people's lives, safety or fundamental rights.
- **Consequential decision:** in Colorado's AI laws, a decision with a material legal or similarly significant effect
  on a person's access to, or the cost or terms of, education, employment, financial or lending services, essential
  government services, health care, housing or insurance.
- **Private right of action:** a right a law gives individuals to sue in court for its violation themselves, without
  waiting for a public official.

## The traps

1. **One label everywhere.** High-risk, high-impact and consequential decision sound alike; each has its own test.
   Korea's high-impact finding does not make a system high-risk in the EU, or the reverse.
2. **The wrong enforcer.** EU: national authorities (the AI Office for general-purpose AI models). Korea: the
   ministry. Colorado: the attorney general alone. Federal: the agency that enforces the existing statute.
3. **Anyone can sue.** Most AI laws are enforced by officials. Illinois's BIPA and federal job discrimination law let
   the person harmed go to court.

## The two questions, every option explained

**Question 1 (the opening case).** A lender based in Singapore, with no office anywhere else, scores online loan
applications from people in Spain, South Korea and Colorado with one AI model. Its compliance lead proposes to
classify the model once, as high-risk, and to use that label in all three markets. Which statement is MOST accurate?

- A. One label serves all three, because each law uses the EU AI Act's risk tiers
- B. Only Colorado's law applies, because the lender has no office in the EU or Korea
- C. Each law classifies the model by its own test and label, market by market
- D. Only the EU AI Act applies, because the strictest law displaces the other two

**Key: C.**
- **A (wrong).** This carries one law's label into another. The EU AI Act sorts systems into its own tiers; Korea's
  Act asks whether AI is high-impact (a listed area plus a possible significant effect); Colorado's 2026 law asks
  whether technology materially influences a consequential decision. Neither of the other two laws uses the EU's tiers.
- **B (wrong).** Reach does not depend on an office. The EU AI Act covers a provider or deployer outside the EU when
  the system's output is used in the EU, and Korea's Act covers conduct abroad that affects Korea's market or users.
  Colorado's law applies too, because it binds any person doing business in Colorado.
- **C (right).** Each regime applies its own test: credit scoring is a listed high-risk use in the EU, loan screening
  is a listed high-impact area in Korea, and a lending decision is a consequential decision in Colorado. The model is
  classified three times, with three sets of duties and three enforcers.
- **D (wrong).** No regime displaces another in its own market. Each law applies where its own reach test is met, so
  the lender owes the duties of all three at once.

**Question 2 (pause and answer).** Larkfield Financial uses its in-house credit model in Ireland through its bank, in
Colorado through Larkfield US and in South Korea through Larkfield Korea. As of November 2026, its board asks who
could take action over the model in each market if a duty were missed. Which statement is MOST accurate?

- A. In the EU, the AI Office supervises the credit model, as it supervises every high-risk AI system
- B. In Colorado, the attorney general enforces the state's AI law, and applicants cannot sue under that law
- C. In South Korea, any breach of the Act's duties brings an administrative fine without an order first
- D. In the United States, no federal agency can act on the model, because Congress passed no AI statute

**Key: B.**
- **A (wrong).** The AI Office enforces the rules on general-purpose AI models and, since the AI Omnibus, some systems
  built on a provider's own model, with financial-institution uses left out. For a bank's high-risk credit model, the
  market surveillance authority is the national financial supervisor.
- **B (right).** Colorado's 2026 law is enforced exclusively by the attorney general as a deceptive trade practice,
  with a 60-day chance to cure until 2030, and the law states that it creates no new private right of action. An
  applicant can complain to the attorney general but cannot sue under that law.
- **C (wrong).** Korea's Act allows direct administrative fines, up to KRW 30 million, for only three failures: no
  advance notice, no domestic representative, or an ignored stop or correction order. Other duties are enforced
  through orders first, and the ministry has deferred fines for at least a year from 22 January 2026.
- **D (wrong).** No comprehensive federal AI statute exists, yet agencies apply the laws they already have:
  Regulation B requires specific reasons for every credit decline whatever the model, and the FTC Act reaches unfair or
  deceptive practices.

## Primary sources (links, checked 27 November 2026)

- EU AI Act, Regulation (EU) 2024/1689 (consolidated text of 27 July 2026) — https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- South Korea's AI Basic Act (Framework Act on the Development of Artificial Intelligence and the Creation of a
  Foundation for Trust), official English translation — https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=73499
- Ministry of Science and ICT, English press releases — https://www.msit.go.kr/eng/
- Colorado SB 26-189 (Session Laws 2026, ch. 131) — https://leg.colorado.gov/bills/sb26-189
- Colorado SB 24-205 (the 2024 Colorado AI Act) — https://leg.colorado.gov/bills/sb24-205
- Texas HB 149 (TRAIGA) — https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.htm
- New York City, automated employment decision tools — https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page
- Regulation B, 12 CFR 1002.9 — https://www.ecfr.gov/current/title-12/chapter-X/part-1002/section-1002.9
- FTC Act Section 5, 15 U.S.C. 45 — https://www.govinfo.gov/link/uscode/15/45?link-type=html

Each fact above was taught, with its own sources, in lessons 6.1, 6.5, 6.8, 6.9, 6.10, 6.11 and 7.1 to 7.4; their
notes carry the full list.

*Indicator numbers are this course's (II.C.1, II.C.2, II.C.5, II.C.6).*
