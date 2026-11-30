# Lesson 6.4 · Prohibited AI practices

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** The EU AI Act puts a short list of AI practices in its top tier, **unacceptable risk**, and bans them
outright (Article 5). Each ban covers placing such a system on the EU market, putting it into service and using it, so
it binds **providers and deployers alike**. A practice is prohibited only when every fact on its card is there; one
missing fact, or an exception that applies, takes it outside the ban, and the system then goes on to the high-risk and
transparency checks (lessons 6.5 and 6.9).

**When the bans apply (as of November 2026).** Practices 1 to 8 have applied since **2 February 2025**. The ninth,
added by the amending Regulation (EU) 2026/1744 (the "AI Omnibus"), applies from **2 December 2026**. Breaching any
of them falls in the top fine tier: up to **EUR 35 million or 7% of total worldwide annual turnover**, whichever is
higher (Art. 99(3)).

## The nine cards

| # | Practice (Art. 5(1)) | The fact that makes it prohibited | Outside the ban, or the exception |
|---|---|---|---|
| 1 | Harmful manipulation (a) | Subliminal, purposefully manipulative or deceptive techniques that materially distort a decision and cause, or are reasonably likely to cause, significant harm | Ordinary persuasion with no such distortion and harm |
| 2 | Exploiting vulnerabilities (b) | Exploits a vulnerability due to age, disability or a specific social or economic situation, with the same distortion and significant-harm test | As for card 1 |
| 3 | Social scoring (c) | Scores people over time on social behavior or personal traits, and the score leads to detrimental treatment in an unrelated context, or treatment out of proportion to the behavior. Public and private actors alike | Scoring for a legitimate purpose on relevant data, such as credit scoring on income and repayment history in line with consumer credit law (Commission guidelines) |
| 4 | Crime prediction (d) | Predicts a person's risk of committing a crime based **solely** on profiling or personality traits | A tool that supports a human assessment already based on objective, verifiable facts linked to a crime |
| 5 | Face scraping (e) | Creates or expands a facial recognition database by **untargeted** scraping of faces from the internet or CCTV footage | |
| 6 | Emotion recognition (f) | Infers emotions or intentions from biometric data **in the workplace or in education institutions** (job candidates included, in the Commission's reading) | Systems intended for **medical or safety** reasons, read narrowly: safety means life and health, not stress monitoring, general well-being, property or fraud prevention. Physical states such as fatigue or pain are not emotions |
| 7 | Biometric categorization (g) | Categorizes individuals from biometric data to deduce or infer **race, political opinions, trade union membership, religious or philosophical beliefs, sex life or sexual orientation** | Labelling or filtering lawfully acquired biometric data sets, including in law enforcement. Age or sex are not on the list (that categorization is high-risk) |
| 8 | Real-time remote biometric identification (h) | Used **in real time**, in **publicly accessible spaces**, **for law enforcement** | Only where national law allows, and only when strictly necessary for one of three aims (below) |
| 9 | From 2 Dec 2026 (ba), (bb) | AI that generates or manipulates realistic intimate images, video or audio of an identifiable person without their explicit consent; AI that generates child sexual abuse material | For a provider, it bites where that output is the intended purpose, or is foreseeable and reproducible without significant modification and the system lacks adequate safeguards; for a deployer, where it uses the system for that purpose. Edits that add no exposure are not "manipulation" |

## Card 8: the police exceptions (Art. 5(1)(h), 5(2)–(5))

| Condition | What it requires |
|---|---|
| National law | The member state must have chosen to allow the use, with detailed rules |
| One of three aims, strictly necessary | (1) a targeted search for specific victims of abduction, trafficking or sexual exploitation, or for missing persons; (2) preventing a specific, substantial and imminent threat to life or physical safety, or a genuine threat of a terrorist attack; (3) locating or identifying a suspect of an offense listed in Annex II and punishable by at least four years |
| Authorization | Prior authorization by a judicial authority or an independent administrative authority; in a duly justified emergency the use may start and authorization must be requested within 24 hours (if refused: stop and delete everything) |
| Limits and safeguards | Only to confirm the identity of the person sought; a completed fundamental rights impact assessment and registration in the EU database; each use notified to the market surveillance and data protection authorities; no decision with adverse legal effect based solely on the output |

Use after the event (post-remote identification), or real-time identification that is not for law enforcement, is not
banned by card 8; remote biometric identification is a listed high-risk use. Verification (one face against one claimed
identity) is neither card 7 nor card 8.

## Screening a use case: three questions

| Question | If no | If yes |
|---|---|---|
| 1. Does it match a card's practice? | Outside Article 5: go to the high-risk and transparency checks | Ask question 2 |
| 2. Is every fact on that card there? | Outside Article 5 | Ask question 3 |
| 3. Does an exception apply? | **Prohibited** | Allowed, with the exception's conditions |

## At Larkfield Financial (fictional)

- **Nothing in use is prohibited.** The credit model scores income and repayment history, data relevant to
  creditworthiness, so it falls outside social scoring (it is a high-risk use instead). The identity check compares one
  face with one document: verification, which is neither biometric categorization nor remote identification.
- **Month 8, at intake.** A tool that detects emotion in voices on collections calls: aimed at customers, it is a
  high-risk use with a notice to the people exposed, and no ban applies; aimed at the agents, it is emotion recognition
  at work and prohibited. Every call carries both voices, so a customer-only version must leave the agents' side
  unanalyzed. Mirelle's add-on estimating age, sex and ethnicity from faces: ethnicity is race inferred from biometric
  data (card 7). The lesson rejects the whole add-on: using it as sold would be Larkfield's own breach as deployer, and
  without the ethnicity field it would still be high-risk categorization with no purpose at Larkfield.

## The traps

1. **"Anything biometric is banned."** The cards ban specific uses; most biometric systems are high-risk or carry
   transparency duties instead.
2. **"Consent cures a ban."** It does not. Consent is part of the trigger of one card only, the ninth.
3. **"Safety covers any business aim."** The emotion-recognition exception means medical reasons or protecting life and
   health.
4. **One fact decides.** Workers or customers; race or age; real time or after the event; profiling alone or backed by
   facts. A high-risk listing never makes a prohibited practice lawful.
5. **Old material.** It names eight prohibitions; since the AI Omnibus there are nine (the ninth from 2 December 2026).

## Key terms

- **Prohibited AI practice**: a use of AI that the EU AI Act bans outright because its risk to people's rights or
  safety is unacceptable (the unacceptable-risk tier).
- **Social scoring**: evaluating or classifying people over time on their social behavior or personal traits, where
  the score leads to detrimental treatment in an unrelated context or treatment out of proportion to the behavior.
- **Emotion recognition system**: an AI system that identifies or infers people's emotions or intentions from their
  biometric data; physical states such as pain or fatigue are not emotions.
- **Biometric categorization system**: an AI system that assigns people to categories (such as age, sex or ethnicity)
  on the basis of their biometric data, unless purely ancillary to another commercial service and strictly necessary.
- **Real-time remote biometric identification system**: a system that identifies people without their active
  involvement, typically at a distance, by matching their biometric data against a reference database without
  significant delay.

## The question from the lesson

**A delivery company in the Netherlands fits dashboard cameras that analyze its drivers' faces. The AI system flags
drivers who seem angry or anxious so that supervisors can coach them, and it sounds an alarm when a driver looks
drowsy. Under the EU AI Act, as of November 2026, which statement BEST describes the plan?**

- A. All of it is allowed, because the system is installed for road safety reasons. *Wrong.* The exception covers
  medical or safety reasons, read narrowly as life and health; flagging anger and anxiety for coaching is performance
  management, so that function stays prohibited.
- **B. The anger and anxiety flags are prohibited, while the drowsiness alarm is not. Correct.** Inferring workers'
  emotions from biometric data is card 6, and coaching is not a medical or safety reason. Drowsiness is fatigue, a
  physical state, so the alarm is not emotion recognition at all.
- C. All of it is prohibited, because it analyzes the faces of workers at work. *Wrong.* The ban targets inferring
  emotions or intentions; a system that alerts drivers to tiredness is the Commission's own example of something that
  is not emotion recognition.
- D. All of it is allowed once every driver has given explicit written consent. *Wrong.* Consent does not lift an
  Article 5 ban, and consent at work is rarely free; consent matters to the ninth card only.

## Pause and answer

**1. Police in an EU member state plan to use real-time remote biometric identification on the crowds at a busy train
station. National law allows such use, and a court can authorize it. For which purpose could the EU AI Act permit this
use?**

- A. Spotting people who have unpaid fines for minor traffic offenses. *Wrong.* The third aim covers suspects of serious
  offenses listed in Annex II, punishable by at least four years; a crowd sweep for minor fines is not strictly
  necessary for any aim.
- B. Inferring the political views of people heading to a protest. *Wrong.* Deducing political opinions from biometric
  data is prohibited categorization (card 7), and no aim of card 8 covers it.
- **C. Searching for one specific child reported abducted earlier that morning. Correct.** A targeted search for a
  specific victim of abduction is one of the three aims. The use still needs national law, prior authorization (within
  24 hours in an emergency), a fundamental rights impact assessment and registration, and it may only confirm the
  identity of the person sought.
- D. Adding every passing face to a database for future searches. *Wrong.* Building or expanding a face database by
  untargeted scraping of faces from CCTV footage is prohibited outright (card 5).

**2. Suppose a team at Larkfield Financial proposed an AI system that scores customers on what they post on social
media and uses the score to set their loan prices and how fast their service requests are handled. Larkfield's existing
credit model scores applicants on income and repayment history. Under the EU AI Act, which statement BEST describes the
two?** (A thought experiment: no such proposal exists in Larkfield's story.)

- **A. The proposal is prohibited social scoring; the credit model falls outside that ban. Correct.** Social-media
  behavior is used to worsen prices and service, a context unrelated to where the data arose (card 3). Scoring
  creditworthiness on relevant financial data falls outside the ban, and the credit model is a high-risk use instead.
- B. Both are lawful, because the social-scoring ban binds public authorities only. *Wrong.* The ban binds anyone who
  places such a system on the market or uses it, companies included; the Commission's guidelines give a private credit
  agency as an example.
- C. Both are prohibited, because each one evaluates people over a period of time. *Wrong.* Scoring over time is only
  one condition; the ban also needs harm in an unrelated context or out of proportion, which relevant financial data
  used for lending does not cause.
- D. The proposal is only high-risk, because credit scoring is a listed high-risk use. *Wrong.* Article 5 is checked
  first, and a high-risk listing never makes a prohibited practice lawful; scoring social-media posts is not a
  creditworthiness assessment on relevant data.

## Primary sources

- Regulation (EU) 2024/1689 (AI Act), Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj ; consolidated
  version of 27 July 2026 (reading aid): https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- AI Act Service Desk, Article 5 (prohibited practices, as amended): https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-5
- Regulation (EU) 2026/1744 (AI Omnibus), Art. 1 points (7) and (40): http://data.europa.eu/eli/reg/2026/1744/oj
- Commission Guidelines on prohibited artificial intelligence practices, C(2025) 5052 final, 29 July 2025
  (non-binding; not yet updated for the ninth practice as of 27 November 2026):
  https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-prohibited-artificial-intelligence-ai-practices-defined-ai-act
- European Commission, AI Act page (the nine prohibited practices):
  https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai

*Indicator numbers are this course's (II.C.1). Questions are original exam-style questions written for this course.*
