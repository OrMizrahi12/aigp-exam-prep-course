# Lesson 9.2 · Defining the business context and the use case

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Plan stage, in the developer's seat: the organization that will build the system is still
deciding what it is for, before any data is gathered or any model is chosen.

**The idea.** Before anyone builds, the business writes down its use case: a specific business purpose for AI, in a
defined context, with defined users and people affected. The use-case sheet below is the developer's side of the
intake step from Section 3 (Lesson 3.6). It ends in a recorded go or no-go, and one of its lines, the intended
purpose, later fixes legal duties.

## The use-case sheet, line by line

| Line | What it must say | The governance check |
|---|---|---|
| **Problem** | What goes wrong today, for whom, at what cost, in the business's own words | Owned by the business owner: only the business can say what is broken. No problem named = no project yet |
| **Intended purpose** | The one job the system does, in its setting and conditions | The line with legal weight (next section) |
| **Users and people affected** | Who operates it, and everyone its output lands on, including people who never touch it | Name the groups who may fare worse |
| **Success measures** | Numbers agreed before anything is built, each against a baseline (how today's process performs) | Set first, so nobody moves the goalposts after the results |
| **Why AI? Against the alternatives** | A rule, a simpler model, people doing the work, or no change | AI earns its place only by beating the simplest option on the measures |
| **Go or no-go** | Who decides, with the reasons, on the record | NIST's framework ends its Map function with a first go or no-go decision on whether to design, develop or deploy |

## Why the intended purpose carries legal weight

Under the EU AI Act (Regulation (EU) 2024/1689), as of November 2026, the **intended purpose** is the use the
provider intends for the system, including its context and conditions of use, as stated in its instructions for use,
promotional or sales material and technical documentation (Art. 3(12)). So it:

1. **sets the class:** systems intended to evaluate people's creditworthiness or set their credit score are listed as
   high-risk (Annex III point 5(b)); the high-risk rules for listed uses apply from **2 December 2027** (moved from
   2 August 2026);
2. **scopes the risks to test:** risks are analyzed for use in line with the intended purpose and under reasonably
   foreseeable misuse (Art. 9(2)), and testing checks that the system performs consistently for it (Art. 9(6));
3. **goes into the instructions for use** (Art. 13(3)(b)(i)), which bind the deployer (Art. 26(1)).

A narrow line on paper fails when the sales pitch promises more, because marketing counts too. Beyond the EU:
Colorado's SB 26-189 has developers give deployers documentation of intended uses from **1 January 2027**, and South
Korea's AI Basic Act treats AI as high-impact when it may significantly affect rights and is used in a listed area,
loan screening included.

## At Larkfield (fictional): UC-005, Month 4

| Line | Larkfield's entry |
|---|---|
| Owner | Proposed by Yuki Tanabe-Ross (data science); owned by Luca Benedetti (lending) |
| Problem | The version in use (v3.2) was trained without the last two years of loan outcomes |
| Intended purpose | Each applicant's chance of default within 12 months, to decide whether to lend and on what terms |
| Users and people affected | 85 underwriters; 950,000 applicants a year; groups to watch: older applicants, the self-employed |
| Success measures | Out-of-time AUC (how well it ranks risk) at least 0.81, above v3.2's 0.79; approval-rate ratio at least 0.80 for every monitored group; predicted defaults within 20% of observed ones in every segment |
| Alternatives | By hand (950,000 applications a year is too many); keep v3.2 (the problem stays); a points scorecard, whose decisions carry the same data-protection and credit-law duties |
| Go or no-go | Go at Tier 1: the AI Governance Committee recommends, the Executive Risk Committee approves |

The lesson's recommendation: keep the scorecard on the sheet as the bar to beat, because if version 4 cannot
outperform the simple model on these measures, its extra complexity is not worth explaining.

## The two traps

- **An AI solution looking for a problem.** The tool is chosen first (a demo, a conference, "use AI on X") and the
  team wants to start building. The governance-ideal first step is the use-case definition; a pilot, a data check and
  an impact assessment all need it.
- **An intended purpose treated as paperwork.** Its wording later sets the class, the risks to test and the
  instructions for use; vague wording does not keep options open, it leaves every later duty without a boundary.

## Questions

**Question 1 (the opening question).** An online retailer's chief executive returns from a conference and asks the
data science team to build "an AI system for customer returns" this quarter. The request says nothing more specific.
The team has a budget, a cloud platform and three years of returns records, and plans to start training a model next
week. What should the AI governance lead do FIRST?

- A. Run a short pilot on the records so the business can see what a model would find
- B. Have the business owner state the problem, success measures and options without AI
- C. Commission an impact assessment of the planned model before training begins
- D. Confirm the company may use the records for training and that they fit the task

**Key: B.**
- A: Piloting before anyone has named the problem is an AI solution looking for a problem: it shows what a model can
  find, not whether it fixes anything the business needs. Pilots come later, to test a defined use case against its
  success measures, so FIRST rules this out.
- B (correct): The request names a technology, not a problem. The use-case definition comes first: the business owner
  states the problem, how success will be measured against today's baseline, and the options without AI. Every later
  step, from the data check to the impact assessment, depends on that definition.
- C: An impact assessment is a real step, but it assesses a defined system used for a defined purpose on defined
  people. With no problem or intended purpose written down yet, there is nothing to assess, so it cannot come FIRST.
- D: Checking the right to use the data and whether it fits the task is sound practice at the Data stage, but fitness
  can only be judged against a purpose. Here no purpose exists yet, so the check has no standard to meet.

**Question 2 (pause and answer).** In Month 4, Larkfield drafts the use-case sheet for version 4 of its in-house credit
model, which it will put into service in the EU under its own name. A reviewer suggests writing the intended purpose
vaguely, as "support lending decisions", so that the team keeps its options open. Under the EU AI Act, why does this
line's wording matter MOST?

- A. It must repeat Annex III's own words, or the model escapes the high-risk class
- B. It binds only the deployers, who must copy it into their own impact assessments
- C. It is the use that the provider's risks, tests and instructions are judged against
- D. It can change freely until release, so a vague early draft carries no weight

**Key: C.**
- A: The class follows what the system is intended to do, as the provider's instructions, marketing and technical
  documentation state it. Scoring the creditworthiness of people is listed in Annex III point 5(b) whatever words the
  sheet uses, so matching or avoiding the Annex's wording changes nothing.
- B: The intended purpose is the provider's own statement (Art. 3(12)), and the provider's risk management, testing
  and instructions for use are built on it. Deployers must use the system in line with those instructions (Art.
  26(1)), but defining the purpose is not their duty.
- C (correct): The intended purpose is the use the provider intends, with its context and conditions, as its
  instructions, marketing and documentation state (Art. 3(12)). Risks are analyzed for that use and foreseeable misuse
  (Art. 9(2)), tests check the system performs for it (Art. 9(6)), and the instructions for use must state it (Art.
  13(3)(b)).
- D: The wording can still change before the model is put into service, but design and testing are built on the
  draft now, and the final version fixes the provider's duties. Treating it as carrying no weight is the paperwork
  trap: a vague draft leads to vague risks, tests and instructions.

## Key terms

- **Use case:** a specific business purpose for which an AI system is or would be used, in a defined context and with
  defined users and affected people.
- **Intended purpose:** the use for which the provider designs an AI system, including its context and conditions, as
  stated in its instructions, documentation and promotional material.
- **Success measure:** a measurable result, agreed before an AI system is built and set against the baseline, that
  shows whether the use case achieves its purpose; later tests and monitoring check the system against it.
- **Go or no-go decision:** the recorded decision, taken by the body that policy names, on whether a proposed AI use
  goes ahead, goes ahead with conditions or stops.

## Primary sources (links only)

- Regulation (EU) 2024/1689 (EU AI Act), Arts. 3(12), 3(13), 9(2), 9(6), 13(3)(b), 26(1) and Annex III:
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- NIST AI 100-1, *AI Risk Management Framework (AI RMF 1.0)*, January 2023, § 5.2 (p. 25) and Tables 2 and 4 (MAP 1,
  MAP 3, MANAGE 1.1, MANAGE 2.1): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Colorado SB 26-189: https://leg.colorado.gov/bills/sb26-189
- ISO/IEC 42001:2023 (requirements start with the organization's context, clause 4; the standard is sold by ISO):
  https://www.iso.org/standard/42001

*Indicator numbers are this course's: this lesson teaches III.A.1.*
