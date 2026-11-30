# Lesson 2.9 · Bias: where it enters and what it does

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Bias in AI is a systematic error: it keeps landing on the same people or groups, decision after
decision. It can enter a system at four points of its life cycle, and the place where you **see** it (a skewed
ranking, a score, a decline) is usually **later** than the place where it **entered**. Name the kind of bias and the
stage where it got in, and you know where to look and what to fix.

## The track: where each kind of bias enters

| Stage | Kind of bias | How it gets in | Larkfield example |
|---|---|---|---|
| **Design** | Measurement bias | A feature or label measures the quality you want inaccurately, or unevenly across groups | Credit model: pension income counted as unstable income, so older applicants looked riskier (found in testing, Month 6; fixed) |
| **Design** | Proxy variable | A harmless-looking feature stands in for a protected characteristic (a postal code for ethnicity) | Hiring screener: CVs with a gap of over a year scored 11 points lower on average (Month 14); such gaps often mark time spent caring for family |
| **Data** | Historical bias | The records are accurate, but the world they describe made unfair decisions | Credit model: learns from past approvals. Hiring screener: learned from past hiring outcomes at many companies |
| **Data** | Representation bias | A group is a small slice of the data, so the model learns little about it and its errors pile up there | (any group under-represented in the training data) |
| **Build** | Training enlarges the skew | The algorithm fits whatever patterns the data holds, unfair ones included; tuned to be right on average, it is shaped most by the largest groups | Credit model: training learned the pension-income pattern faithfully |
| **Use** (Deploy, Monitor) | Automation bias | People over-rely on the output and accept it without enough scrutiny | Credit model: underwriters reviewing referred applications overrode the model in about two of every hundred cases |
| **Use**, back to **Data** | Feedback loop | Today's outputs become tomorrow's training data; people turned down never get to prove the model wrong, so the next version learns the same skew | Hiring screener: low-ranked applicants are rarely opened, and hiring outcomes go back to the vendor for tuning |

- **One organization, two seats.** Larkfield built the credit model and uses it, so it can fix a design choice
  itself. It only deploys the hiring screener: it can question the vendor, monitor results and pause its own use,
  but it cannot retrain the vendor's model.
- **Leaving out protected attributes is not enough.** Other features can carry the same pattern (proxies), and the
  history in the records carries it too.

## Three categories (NIST)

The NIST AI Risk Management Framework (AI RMF 1.0, section 3.7) names three major categories of AI bias, and says
each can occur without prejudice, partiality or discriminatory intent:

| Category | Where it lives | On the track, mainly |
|---|---|---|
| **Systemic** | Society, institutions, and an organization's own norms, practices and processes | Data (history), and across the whole life cycle |
| **Computational and statistical** | Data sets and algorithms, often from samples that do not represent the population | Data (representation), Build |
| **Human-cognitive** | How people perceive a system's information and decide with it, and how they think about its purpose | Design choices, and use (automation bias) |

The right-hand column is this course's reading, for orientation; NIST itself does not assign the categories to
stages. NIST Special Publication 1270 (March 2022) treats the three categories in depth.

## What the EU AI Act says about it (checked November 2026)

For **high-risk** AI systems, Regulation (EU) 2024/1689 requires:
- training, validation and testing data to be examined for possible biases, with measures to detect, prevent and
  mitigate them (Art. 10(2)(f) and (g));
- systems that keep learning after release to be built so that biased outputs feeding future inputs ("feedback
  loops") are eliminated or reduced as far as possible (Art. 15(4));
- the people assigned to oversee them to be able to remain aware of automation bias (Art. 14(4)(b)).

## The trap

Exam stems describe a skewed outcome and ask which kind of bias it is, or where it entered. The tempting answer names
the stage where the bias **shows** (training, the model's output, the reviewers). Ask instead: where did this pattern
first exist? In the records (historical, representation), in a feature or label (measurement, proxy), in the
training, or in how people use the output (automation bias, feedback loop)?

## Key terms

- **Bias (in AI):** a systematic error in a system's data, design or use that produces outcomes that are skewed for
  or against certain people or groups.
- **Historical bias:** bias already present in the world the data records, which a model learns even when the data
  is measured accurately.
- **Representation bias:** bias that arises when the data under- or over-represents some groups compared with the
  population the system will serve.
- **Measurement bias:** bias that arises when a feature or label measures the intended quality inaccurately, or
  unequally across groups.
- **Proxy variable:** a feature that is not a protected characteristic itself but correlates with one closely enough
  to reproduce its effect (for example, a postal code standing in for ethnicity).
- **Automation bias:** the tendency of people to over-rely on a system's output and to accept it without enough
  scrutiny.
- **Feedback loop:** a cycle in which a system's outputs shape the data it later learns from, so that a skew in its
  decisions is repeated and can grow.

## Practice questions

Original exam-style questions written for this course.

**1. (Asked at the start of the lesson.)** Fernhollow Logistics, a warehouse operator, trains a model to rank shift
workers for promotion. It uses ten years of past promotion decisions, which mostly favored full-time day staff, and
leaves sex and age out of the inputs. After launch, the model rarely ranks part-time workers near the top, and most of
them are women. Where did this bias MOST likely enter the system?

- A. At Data: the past decisions it learned from already favored full-time day staff
- B. At Build: the training algorithm developed its own preference for full-time staff
- C. At Test: the test set held too few part-time workers to reveal the pattern
- D. In use: managers accepted the rankings without questioning them enough

**Answer: A.**
- A (correct): the training records are accurate, but the decisions they describe favored one group, so the model
  learned that pattern: historical bias, entering at the Data stage. Part-time status then carried the pattern as a
  proxy, which is why leaving out sex and age did not help.
- B: training learns whatever patterns the data holds, so the skew shows in the model's output, but the algorithm did
  not invent it. Blaming the stage where the bias becomes visible is the trap.
- C: weak testing can fail to reveal a bias, but testing does not put bias into a model. The pattern was in the ten
  years of decisions before any test was run.
- D: over-reliance by managers is automation bias, a real risk in use, but the stem describes the model's own
  rankings being skewed, not people's use of them.

**2. (Pause and answer in the lesson.)** Larkfield's recruiters open mostly the top-ranked applicants that its hiring
screener produces. The outcomes of their hiring decisions are sent back to the screener's vendor, which uses them to
tune the ranking model. Which risk does sending these outcomes back MOST likely create?

- A. Automation bias, because recruiters accept the ranking without enough scrutiny
- B. A feedback loop, with the ranking's choices becoming its future training labels
- C. Representation bias, because only Larkfield's own applicants are added to the data
- D. Measurement bias, because the hiring decisions sent back are recorded inaccurately

**Answer: B.**
- A: recruiters leaning on the ranking is automation bias, and it may be present, but it describes how people use the
  output. The question asks what feeding the outcomes back into training creates.
- B (correct): low-ranked applicants are rarely opened, so they are rarely hired, and the outcomes sent back teach the
  next version that its own ranking was right. Outputs becoming future training data is a feedback loop, which can
  entrench and enlarge a skew.
- C: representation bias comes from a group being under-represented in the data. Adding one client's applicants does
  not by itself leave a group out; the problem is which applicants ever get a chance to succeed.
- D: nothing suggests the outcomes are recorded wrongly. They may be accurate and still be shaped by the ranking that
  decided who was considered, which is the loop.

**3. (Extra practice.)** At Kestrin Valley Hospital, a triage tool flags patients for a specialist review. A year
after rollout, an audit finds that nurses accept the tool's flags in almost every case, even when their own
observations point the other way. Which kind of bias does this MOST directly describe?

- A. Measurement bias, in how the tool's features capture patient risk
- B. Historical bias, in the past records the tool was trained on
- C. Representation bias, in which patients the training data covers
- D. Automation bias, in how heavily nurses rely on the tool's output

**Answer: D.**
- A: measurement bias sits in how a feature or label captures the quality it stands for; the stem is about how people
  treat the flags.
- B: historical bias comes from training records that carry past unfair decisions; nothing in the stem concerns the
  training data.
- C: representation bias comes from groups being under-represented in the data; the stem describes the nurses'
  behavior.
- D (correct): over-relying on a system's output and accepting it without enough scrutiny, even against one's own
  evidence, is automation bias. It enters at use; NIST counts it among human-cognitive biases.

## Sources (read the originals)

- NIST AI 100-1, *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, January 2023, section 3.7, pp.
  17–18: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST Special Publication 1270, *Towards a Standard for Identifying and Managing Bias in Artificial Intelligence*,
  March 2022: https://doi.org/10.6028/NIST.SP.1270
- Regulation (EU) 2024/1689 (AI Act), Art. 10, 14 and 15, consolidated text of 27 July 2026, on the Commission's AI
  Act Service Desk: https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-10 ,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-14 ,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-15

Larkfield Financial, Fernhollow Logistics and Kestrin Valley Hospital are fictional. Indicator numbers are this
course's. Performance indicator I.A.2.
