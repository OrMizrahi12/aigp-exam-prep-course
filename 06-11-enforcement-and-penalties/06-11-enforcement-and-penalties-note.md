# Lesson 6.11 · Enforcement and penalties

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The EU AI Act is a regulation, so it applies directly in every member state, yet most of its enforcement
is national: each member state names authorities that check AI systems on its market. The EU level supervises the
general-purpose AI models and keeps national enforcement consistent. Fines are set by the member states inside three
tiers of ceilings that the Act fixes; each tier has a fixed amount and a share of turnover, and which of the two
applies depends on the size of the company.

## Who enforces what

| Body | Level | What it does (Regulation (EU) 2024/1689 as amended by Regulation (EU) 2026/1744) |
|---|---|---|
| **Market surveillance authority** | National (at least one per member state) | Checks AI systems on its market, takes complaints, can require a fix, a withdrawal or a recall and take measures itself (Arts. 70, 74, 79, 85). One national authority acts as the **single point of contact** (Art. 70(2)) |
| Sector rules for the market surveillance authority | National | High-risk AI of financial institutions: the **financial supervisor** (Art. 74(6)); law enforcement, migration, justice and democratic processes: usually the **data protection authority** (Art. 74(8)); AI tied to Annex I products: the product's own market surveillance authority (Art. 74(3)) |
| **Notifying authority** | National | Designates, notifies and monitors the notified bodies that carry out third-party conformity assessments (Arts. 28, 70) |
| **AI Office** | EU (part of the European Commission) | Supervises and enforces the rules on general-purpose AI models; the Commission fines their providers (Arts. 88–94, 101). Since the Omnibus it also has exclusive competence for AI systems built on a general-purpose model by the same provider or group, and for AI systems that are or are built into very large online platforms or search engines, with exceptions such as AI used by financial institutions under Art. 74(6) (Arts. 75, 75a–75d) |
| **European AI Board** | EU | One representative per member state (three-year term, renewable once); helps the Commission and the member states apply the Act consistently. The EDPS observes; the AI Office attends without a vote (Arts. 65, 66) |
| Scientific panel and advisory forum | EU | Independent experts and a balanced group of stakeholders who advise (Arts. 67, 68) |
| **European Data Protection Supervisor (EDPS)** | EU | Market surveillance authority for EU institutions, bodies and agencies, and the one that fines them (Arts. 74(9), 100) |
| National bodies protecting fundamental rights (such as equality bodies) | National | Can obtain documentation from the market surveillance authority and are told of serious incidents that breach fundamental rights (Arts. 73(7), 77) |

## Larkfield Financial (fictional), from Dublin

As of November 2026 Ireland has named its authorities in law: the European Union (Artificial Intelligence)
(Designation) Regulations 2025 (S.I. No. 366/2025), as amended by S.I. No. 405/2026, and the Regulation of Artificial
Intelligence Act 2026 (No. 31 of 2026), in operation since 31 July 2026.

| Larkfield system | Who supervises it under the AI Act, and why |
|---|---|
| Credit model (high-risk: credit scoring) | The **Central Bank of Ireland**, Larkfield's financial supervisor, designated as market surveillance authority for high-risk AI placed on the market, put into service or used by a regulated financial service provider in direct connection with financial services (Annex III point 5(b)) |
| Hiring screener, Irish roles (high-risk: employment) | The **Workplace Relations Commission**, which Ireland designated for Annex III point 4 (employment) |
| Customer assistant (transparency duties) | National authorities. The AI Office's own-model competence does not reach it, because Aldermoor built the model and Larkfield built the assistant |
| Coordination | The **AI Office of Ireland** (Oifig IS na hÉireann), a national body despite its name, is Ireland's single point of contact (and also designated a market surveillance authority) |

## After a serious incident

The course story's Month 9 data error (about 410 German applicants wrongly declined) is used here as a *supposition*:
whether it counts as a serious incident is assessed in lesson 11.4.

| Step | What happens | Article |
|---|---|---|
| 1. Report | The provider reports to the market surveillance authority **of the member state where the incident occurred** (here Germany, wherever Larkfield's head office is): immediately once a causal link is established or reasonably likely, and at the latest **15 days** after becoming aware; **10 days** for a death; **2 days** for a widespread infringement or serious and irreversible disruption of critical infrastructure. An incomplete first report may come first | Art. 73(1)–(5) |
| 2. Investigate | The provider investigates, assesses the risk, takes corrective action, and does not alter the system in a way that affects the investigation before telling the authorities | Art. 73(6) |
| 3. The authority acts | Takes appropriate measures **within seven days** of the notification; informs the national bodies protecting fundamental rights where the incident is a breach of fundamental-rights law; the national authorities notify the Commission | Art. 73(7), (8), (11) |
| 4. Correct, withdraw or recall | If the system does not comply, the authority requires corrective action, withdrawal or recall within the period it sets, and at most **15 working days**; if the operator does not act, the authority restricts, withdraws or recalls the system itself and notifies the Commission and the other member states | Art. 79(2), (5) |
| 5. Union safeguard procedure | Other member states or the Commission can object within **three months** (**30 days** for a prohibited practice); an objection sends the measure to the Commission, which decides whether it is justified for the whole Union. With no objection, the measure is deemed justified | Arts. 79(8), 81 |

A **deployer** that identifies a serious incident informs first the provider, then the importer or distributor and
the market surveillance authority (Art. 26(5)). For providers of systems under the AI Office's exclusive competence,
serious incidents go to the AI Office (Art. 75(1a)).

## Two routes for people

- **Complaint (Art. 85):** anyone with grounds to think the Act has been infringed can complain to the relevant market
  surveillance authority.
- **Explanation (Art. 86):** a person subject to a deployer's decision based on the output of a listed (Annex III)
  high-risk system, other than critical infrastructure, with legal or similarly significant adverse effects, can obtain
  clear and meaningful explanations of the AI system's role and the main elements of the decision. It applies only
  where other EU law, such as the GDPR, does not already provide it.

## The three tiers of fines (Art. 99, as of November 2026)

The penalty rules have applied since **2 August 2025**. Member states set the penalties; the Act sets the ceilings.

| Tier | What breaches it | Ceiling | Larkfield (EUR 610 million turnover) |
|---|---|---|---|
| Top | Prohibited practices (Art. 5) | EUR 35 million or 7% of total worldwide annual turnover for the preceding financial year | 7% = EUR 42.7 million, above 35: **EUR 42.7 million** |
| Middle | Obligations of providers (Art. 16), authorized representatives (Art. 22), importers (Art. 23), distributors (Art. 24), Art. 25(2) and (4) (added by the Omnibus), deployers (Art. 26), notified bodies, and the **transparency duties of Art. 50** | EUR 15 million or 3% | 3% = **EUR 18.3 million** |
| Bottom | **Incorrect, incomplete or misleading information** supplied to notified bodies or national competent authorities **in reply to a request** | EUR 7.5 million or 1% | 1% = 6.1 million, below 7.5: **EUR 7.5 million** |

- **For a company, the higher of the two applies** (Art. 99(3)–(5)). Larkfield (1,380 staff) is neither an SME nor a
  small mid-cap.
- **SMEs, including start-ups:** each fine is capped at the **lower** of the two, in all three tiers (Art. 99(6)).
- **Small mid-cap enterprises (SMCs), since the Omnibus:** the lower of the two in the middle and bottom tiers only
  (Art. 99(6a)). Member states must consider the economic viability of SMEs and SMCs (Art. 99(1)).
- **Factors** inside the ceiling (Art. 99(7)): the nature, gravity and duration of the breach and the people affected;
  fines already imposed for the same conduct; size, turnover and market share; benefits gained; cooperation; the degree
  of responsibility; **how the breach became known, including whether the operator reported it**; intent or
  negligence; action taken to mitigate harm. Member states decide whether and how far public authorities can be fined
  (Art. 99(8)).
- **Outside the three tiers:** the Commission fines **general-purpose AI model providers** up to 3% or EUR 15 million,
  whichever is higher, since 2 August 2026 (Art. 101); the **EDPS** fines EU institutions up to EUR 1.5 million for a
  prohibited practice and EUR 750,000 for other breaches (Art. 100).
- In Ireland the Central Bank imposes these fines on the financial firms it supervises through its own administrative
  sanctions procedure (Regulation of Artificial Intelligence Act 2026, s. 133).

## The traps

| Trap | The rule |
|---|---|
| "The fine is the fixed amount" | For a company the higher of the two caps applies; the lower is for SMEs and start-ups (and SMCs in the two lower tiers) |
| "7% for any serious breach" | 7% is for prohibited practices only |
| "Transparency is a minor tier" | Art. 50 transparency duties are in the middle tier, 15 million or 3% |
| "Misleading the regulator is fined with the breach it hides" | A misleading or incomplete reply to a request is its own bottom tier |
| "Report to the home authority" | A serious incident is reported to the authority of the member state where it occurred |
| "The AI Office supervises every system built on a big model" | Only systems where model and system come from the same provider or group (with exceptions), and very large online platforms and search engines |

## Key terms

- **Market surveillance authority:** the national authority that checks AI systems on its market and can order fixes,
  withdrawals or recalls.
- **Notifying authority:** the national authority that designates, notifies and monitors the notified bodies.
- **AI Office:** the European Commission body that supervises and enforces the rules on general-purpose AI models and
  supports the Act's implementation.
- **Union safeguard procedure:** the Commission's review of a national measure against an AI system when another
  member state objects or the Commission doubts it, ending in a decision that applies across the EU.
- **Small mid-cap enterprise (SMC):** a company just above the SME thresholds, as defined in Commission Recommendation
  (EU) 2025/1099; since the Omnibus it shares some SME reliefs, including the lower fine cap in the two lower tiers.

## The question from the lesson

In November 2026, a Belgian online furniture retailer with a worldwide annual turnover of EUR 2 billion builds its own
customer chatbot. The chatbot never tells customers that they are talking to an AI system, and nothing in the setting
makes that obvious. Under the EU AI Act, what is the HIGHEST fine this breach can draw?

- A. EUR 15 million: the fixed amount of the middle tier
- B. EUR 20 million: 1% of turnover, in the bottom tier
- C. EUR 60 million: 3% of turnover, in the middle tier
- D. EUR 140 million: 7% of turnover, in the top tier

**Answer: C.**
- A: EUR 15 million is the right tier's fixed amount, but a company gets the higher cap. The lower one applies only to
  SMEs and start-ups, in every tier, and to small mid-caps in this tier and the bottom one (Article 99(6), (6a)). Each
  test pairs a headcount limit with a turnover or balance-sheet ceiling; a EUR 2 billion retailer is far past the
  turnover ceilings, and at that size the headcount limits.
- B: The bottom tier covers incorrect, incomplete or misleading information supplied to notified bodies or authorities
  in reply to a request. Failing to tell people they are talking to an AI breaks an Article 50 transparency duty, which
  sits in the middle tier.
- C (correct): Article 50 transparency duties are fined in the middle tier (Article 99(4)(g)): up to EUR 15 million or
  3% of total worldwide annual turnover, whichever is higher. 3% of EUR 2 billion is EUR 60 million, above EUR 15
  million, so EUR 60 million is the ceiling.
- D: The 7% tier is reserved for the prohibited practices of Article 5. A chatbot that hides that it is an AI is not a
  prohibited practice; it breaks a transparency obligation, which is fined in the middle tier.

*Pattern:* place the breach in its tier, then pick the cap (higher for a company; lower for an SME or start-up, and
for a small mid-cap in the two lower tiers). HIGHEST asks for
the ceiling, not the likely fine.

## Pause and answer

Consider a thought experiment at Larkfield Financial, which has a worldwide annual turnover of EUR 610 million and 1,380
staff. A market surveillance authority asks Larkfield for the credit model's test results, and a team replies with a
summary that leaves out a failed bias test. Under the EU AI Act, what is the HIGHEST fine for that reply?

- A. EUR 6.1 million: 1% of turnover, in the bottom tier
- B. EUR 7.5 million: the fixed amount of the bottom tier
- C. EUR 15 million: the fixed amount of the middle tier
- D. EUR 18.3 million: 3% of turnover, in the middle tier

**Answer: B.**
- A: 1% of EUR 610 million is EUR 6.1 million, but for a company the higher of the two caps applies, and the fixed
  EUR 7.5 million is higher here. The lower figure is the rule for SMEs and start-ups, and Larkfield is far too large to
  be one or a small mid-cap.
- B (correct): Leaving a failed test out of a reply to an authority's request supplies incomplete or misleading
  information, fined under Article 99(5) up to EUR 7.5 million or 1% of total worldwide annual turnover, whichever is
  higher. For Larkfield 1% is EUR 6.1 million, so the fixed EUR 7.5 million is the ceiling.
- C: EUR 15 million is the fixed cap of the middle tier, which covers operators' substantive duties. The breach in the
  stem is the content of a reply to an authority's request, which the Act fines in its own bottom tier.
- D: 3% of Larkfield's turnover is the middle tier's share cap. The stem asks about the reply itself, and misleading or
  incomplete information given in response to a request is the bottom tier; any separate breach of provider duties
  would be judged on its own.

*Pattern:* for any company with turnover under EUR 750 million, 1% is less than EUR 7.5 million, so the bottom tier's
fixed amount is the ceiling.

## Primary sources

- Regulation (EU) 2024/1689 (AI Act), Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj ; consolidated
  version of 27 July 2026 (reading aid, includes the Omnibus):
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727 (Arts. 26(5), 64–70, 73–75d, 77,
  79–86, 99–101, 113)
- Regulation (EU) 2026/1744 (AI Omnibus): http://data.europa.eu/eli/reg/2026/1744/oj
- Ireland, S.I. No. 366/2025 (designations): https://www.irishstatutebook.ie/eli/2025/si/366/made/en/print
- Ireland, S.I. No. 405/2026 (amended designations): https://www.irishstatutebook.ie/eli/2026/si/405/made/en/print
- Ireland, Regulation of Artificial Intelligence Act 2026 (No. 31 of 2026), Houses of the Oireachtas:
  https://www.oireachtas.ie/en/bills/bill/2026/69/ ; commencement, S.I. No. 403/2026:
  https://www.irishstatutebook.ie/eli/2026/si/403/made/en/print

*Indicator numbers are this course's (II.C.5). Questions are original exam-style questions written for this course.*
