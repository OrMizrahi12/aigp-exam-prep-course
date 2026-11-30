# Lesson 7.4 · United States, part 3: the federal picture

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The United States has no comprehensive federal AI statute. That does not leave AI unregulated: the
federal picture comes in four layers, and each has its own legal force. Most of the weight sits in the second layer,
where agencies apply the laws they already enforce to decisions made with AI.

## The four layers (status as of November 2026)

| Layer | What it is | Whom it binds | Examples |
|---|---|---|---|
| **1. Statutes from Congress** | Laws Congress passes | Everyone | Two address AI directly: the **National AI Initiative Act of 2020** (the federal definition of AI, 15 U.S.C. 9401(3); told NIST to develop a *voluntary* risk management framework, 15 U.S.C. 278h-1) and the **Take It Down Act** (Pub. L. 119-12, signed 19 May 2025: a federal crime to knowingly publish non-consensual intimate images, AI-generated "digital forgeries" included; covered platforms must remove such an image within **48 hours** of a valid request, a duty that applies since 19 May 2026 and that the FTC enforces) |
| **2. Agencies applying existing law** | Regulators using the statutes they already enforce | The companies those laws cover | FTC (FTC Act Section 5), CFPB (Equal Credit Opportunity Act and Regulation B), EEOC (Title VII and other job laws) |
| **3. Executive policy** | The president's executive orders; memos of the Office of Management and Budget (OMB) | Federal agencies and officials | EO 14179, EO 14365, OMB M-25-21 and M-25-22 (below) |
| **4. Voluntary frameworks** | Guidance a company may adopt | No one, unless a contract or another law adopts it | The NIST AI Risk Management Framework (Section 8 of this course) |

## Layer 2: the agencies and their powers

| Agency | The law it uses | What it means for AI |
|---|---|---|
| **Federal Trade Commission (FTC)** | Section 5 of the FTC Act bans unfair or deceptive acts or practices (15 U.S.C. 45) | AI claims and practices are judged by the two tests of Lesson 5.3; remedies include deleting models built on data obtained unlawfully (algorithmic disgorgement). Its priorities move: in December 2025 it set aside its own 2024 order against an AI review tool |
| **Consumer Financial Protection Bureau (CFPB)** | Regulation B under the Equal Credit Opportunity Act (12 CFR part 1002) | A declined applicant gets the **specific principal reasons** (12 CFR 1002.9); "failed to reach our score" is not specific enough, and no rule exempts a complex model. Two CFPB circulars that said so expressly (2022-03 and 2023-03) were **withdrawn on 12 May 2025** (90 FR 20084); the regulation did not change. From **21 July 2026** Regulation B no longer contains the disparate-impact "effects test" (91 FR 21620); disparate treatment stays banned |
| **Equal Employment Opportunity Commission (EEOC)** | Title VII, the ADA and the ADEA | They apply to any hiring tool, AI included; Title VII itself codifies disparate impact. The EEOC removed its AI technical assistance in January 2025; the statutes did not change |

**Guidance against law.** When an agency withdraws guidance, what changes is its explanation and its priorities. The
duty stays wherever it lives in a statute or a regulation.

## Layer 3: executive orders and memos

| Instrument | Date | Status (Nov 2026) | What it does |
|---|---|---|---|
| EO 14110, *Safe, Secure, and Trustworthy Development and Use of AI* | 30 Oct 2023 | **Revoked** on 20 Jan 2025 by EO 14148 | History. Its OMB memos M-24-10 and M-24-18 were replaced |
| EO 14179, *Removing Barriers to American Leadership in AI* | 23 Jan 2025 | In force | Policy of "global AI dominance"; review of actions taken under EO 14110; called for the AI Action Plan (July 2025) |
| OMB M-25-21 and M-25-22 | 3 Apr 2025 | In force | How federal agencies use and buy AI; M-25-21 rescinds and replaces M-24-10 |
| OMB M-26-04 (implementing EO 14319 of 23 Jul 2025) | 11 Dec 2025 | In force | New federal contracts for large language models must carry terms on the order's "Unbiased AI Principles" |
| EO 14365, *Ensuring a National Policy Framework for AI* | 11 Dec 2025 | In force; implementation under way | Aims at state AI laws: a Justice Department AI Litigation Task Force (set up 9 Jan 2026) to challenge them in court; a Commerce evaluation naming "onerous" laws; funding conditions; an FCC proceeding; an FTC policy statement (proposed July 2026, not final); a legislative recommendation for a preemptive federal framework |
| EO 14409, *Promoting Advanced AI Innovation and Security* | 2 Jun 2026 | In force | A **voluntary** framework for giving the government access to "covered frontier models" before release; it states it creates no licensing or pre-clearance |

**How an order reaches a company.** An executive order directs the executive branch. A company feels it only through
what an agency then does within the powers Congress gave it: a contract term (M-26-04), a rule, or an enforcement
choice.

**Preemption.** A state law is set aside only by federal law: an act of Congress, or a federal rule adopted within
powers Congress gave, with the courts deciding whether it applies. An executive order cannot preempt a state law by
itself. As of November 2026 Congress has not preempted state AI laws: the Senate struck a 10-year moratorium on state
AI laws from the 2025 budget bill by 99 to 1 (1 July 2025), and later bills have not been enacted. So the state laws
of Lessons 7.2 and 7.3 still stand.

**Searching agency sites.** Since EO 14434 (29 September 2026), federal agencies use "Super Intelligence (SI)" for
"AI" in their own communications and websites. Statutes and regulations keep "artificial intelligence", and the
definition still points to 15 U.S.C. 9401(3).

## At Larkfield US (fictional)

| Agency | What it means for Larkfield US |
|---|---|
| CFPB · Regulation B | Every decline by the credit model's US variant carries the specific principal reasons, taken from the model's top reasons for each score |
| FTC · Section 5 | What Larkfield US tells applicants about its AI must be true and backed by evidence |
| EEOC · Title VII | The hiring screener for Denver, Chicago and New York City roles answers to Title VII, where disparate impact is in the statute |

After 21 July 2026 Regulation B no longer contains the effects test. Larkfield US keeps testing its credit model for
disparate impact as company policy: a rule that changed in one year can change back, and the test shows an unfair
pattern before an applicant does.

## The traps

1. "No AI statute" read as "no law": agencies apply existing law to AI decisions.
2. An executive order read as binding a company directly: it directs agencies.
3. A revoked order taught as current: EO 14110 is history since 20 January 2025.
4. An order read as wiping out state laws: preemption needs Congress, or a rule it authorized.

## Key terms

- **Executive order:** a written directive the US president issues to manage the federal executive branch; it binds
  federal agencies and reaches private organizations only through what those agencies do within the powers the law
  gives them.
- **Preemption:** the setting aside of a state law by federal law that conflicts with it or occupies its field; it
  comes from an act of Congress, or a federal rule adopted within powers Congress gave, and courts decide whether it
  applies.
- **Adverse action notice:** the notice a US creditor must give an applicant when it declines credit or offers worse
  terms, stating the specific principal reasons or the applicant's right to obtain them.
- **Algorithmic disgorgement:** a regulatory remedy that requires a company to delete models or algorithms built with
  data it obtained or used unlawfully.

## Questions

### Question 1 (the opening case)

As of November 2026, an online lender in Ohio starts approving and declining personal loans with a machine learning
model. Its compliance lead writes in a memo that Congress has passed no AI law and the 2023 executive order on AI was
revoked, so the model owes no federal duty beyond the lender's internal AI policy. Which statement BEST describes the
lender's position?

- A. It must follow the NIST AI RMF, which a federal order now makes binding on lenders
- B. It owes nothing federal until Congress passes an AI statute that covers lending
- C. Its model already answers to existing law, such as Regulation B and the FTC Act
- D. It still owes the 2023 order's duties until a court reviews their revocation

**Answer: C.**
- **A (wrong).** The NIST AI Risk Management Framework is voluntary: the statute that told NIST to develop it calls it
  a voluntary framework, and no executive order makes it binding on private lenders. A company is bound by it only
  where a contract or another law adopts it.
- **B (wrong).** This is the memo's own error. Both of its facts are true as of November 2026, yet neither removes a
  law the model was already under: the Equal Credit Opportunity Act and Regulation B govern every credit decision,
  and the FTC Act bans unfair or deceptive practices, whatever tool decides.
- **C (right).** Existing law regulates what the lender does, so it reaches the model's decisions: Regulation B
  requires the specific principal reasons for each adverse action, with no exemption for complex models, and Section 5
  of the FTC Act bans unfair or deceptive practices. Neither needs an AI statute to apply.
- **D (wrong).** The 2023 order (EO 14110) was revoked on 20 January 2025 by EO 14148, so it binds no one, and even
  while in force it directed federal agencies rather than placing duties on lenders. A revocation by a later order
  takes effect without any court review.

### Question 2 (pause and answer)

As of November 2026, Larkfield US is preparing the consumer notices that Colorado's SB 26-189 requires from
1 January 2027 for its credit model. After reading the December 2025 executive order on state AI laws, a product
manager proposes pausing the work until Washington settles which state laws survive. Which response by the AI
governance lead is BEST?

- A. Keep preparing, because an executive order cannot itself set a state law aside
- B. Pause until the Commerce Department lists the onerous state AI laws
- C. Stop the work, because the order already preempts conflicting state AI laws
- D. Send notices only to applicants who ask, since federal enforcement is now uncertain

**Answer: A.**
- **A (right).** EO 14365 directs federal bodies: a Justice Department task force to challenge state AI laws, a
  Commerce evaluation, funding conditions and policy proposals. It sets no state law aside by itself; that takes
  federal law Congress enacts or authorizes, as a court decides. SB 26-189 still applies from 1 January 2027.
- **B (wrong).** The Commerce evaluation names state laws the administration considers onerous and may refer them for
  challenge. It is a list of targets, not a ruling: a listed law still binds until it is preempted or struck down, so
  pausing would leave Larkfield US unprepared on 1 January 2027.
- **C (wrong).** An executive order cannot preempt state law by its own force. EO 14365 itself asks for legislation to
  create a preemptive federal framework, which shows preemption is not in place, and as of November 2026 Congress had
  passed no such law.
- **D (wrong).** Under SB 26-189 the deployer gives clear notice at the point of interaction to the consumers affected,
  not only to those who ask, and uncertainty about federal policy does not change a state law's terms. Notices on
  request would breach the law from 1 January 2027.

## Primary sources (links, checked 27 November 2026)

- National AI Initiative Act of 2020: 15 U.S.C. 9401 — https://www.govinfo.gov/link/uscode/15/9401?link-type=html ;
  15 U.S.C. 278h-1 — https://www.govinfo.gov/link/uscode/15/278h-1?link-type=html
- Take It Down Act, Pub. L. 119-12 — https://www.govinfo.gov/content/pkg/PLAW-119publ12/html/PLAW-119publ12.htm
- FTC Act Section 5, 15 U.S.C. 45 — https://www.govinfo.gov/link/uscode/15/45?link-type=html
- Regulation B, 12 CFR 1002.9 — https://www.ecfr.gov/current/title-12/chapter-X/part-1002/section-1002.9
- CFPB withdrawal of guidance, 90 FR 20084 — https://www.govinfo.gov/content/pkg/FR-2025-05-12/html/2025-08286.htm
- CFPB Regulation B final rule (effects test), 91 FR 21620 —
  https://www.federalregister.gov/documents/2026/04/22/2026-07804/equal-credit-opportunity-act-regulation-b
- EO 14148 (revokes EO 14110) — https://www.govinfo.gov/content/pkg/FR-2025-01-28/html/2025-01901.htm
- EO 14179 — https://www.federalregister.gov/d/2025-02172
- EO 14365 — https://www.govinfo.gov/content/pkg/FR-2025-12-16/html/2025-23092.htm
- EO 14409 — https://www.federalregister.gov/d/2026-11415
- EO 14434 — https://www.federalregister.gov/d/2026-20321
- OMB memoranda (M-25-21, M-25-22, M-26-04) — https://www.whitehouse.gov/omb/information-resources/guidance/memoranda/
- Attorney General memorandum, AI Litigation Task Force (9 Jan 2026) — https://www.justice.gov/ag/media/1422986/dl
- FTC proposed policy statement on AI accuracy, 91 FR 41638 — https://www.federalregister.gov/d/2026-13628
- Colorado SB 26-189 — https://leg.colorado.gov/bills/sb26-189

*Indicator numbers are this course's (II.C.5).*
