# Lesson 6.9 · Transparency duties: chatbots, synthetic content, emotion recognition

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Article 50 of the EU AI Act (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744) holds
five transparency duties. The split between them follows control: the **provider** designs the system, so it owes
what must be built in; the **deployer** decides how the system is used, so it owes what depends on that use. These
duties stand alone: they apply whether or not a system is high-risk, and a high-risk system that chats with people
owes both sets of rules. Older study material calls this tier "limited risk"; the Commission's page says
"transparency risk".

**When (as of November 2026).** Article 50 has applied since **2 August 2026**; the AI Omnibus did not delay it.
Generative systems already on the market before 2 August 2026 were given until **2 December 2026** to add the
machine-readable marking of Article 50(2) (Art. 111(4), added by the Omnibus).

## The five duties on one table

| Duty | Who owes it | Who is told, and how | Exception |
|---|---|---|---|
| **1. Say it's an AI** (Art. 50(1)) | Provider of a system that interacts directly with people | The people it talks with: designed in, so they are informed they are interacting with an AI system | It is obvious to a reasonably well-informed, observant and circumspect person in the context. Read narrowly: a customer helpdesk chatbot does not qualify; a code assistant used only by trained developers may. (Also: systems authorized by law to fight crime) |
| **2. Mark generated output** (Art. 50(2)) | Provider of a system, general-purpose ones included, that generates audio, images, video or text | Software: each output is marked in a machine-readable format and detectable as AI-generated or manipulated (watermarks, metadata and similar techniques, with a means of detection) | Assistive standard editing (grammar, formatting) or no substantial change to the deployer's input; crime-fighting authorized by law |
| **3. Emotion recognition or biometric categorization** (Art. 50(3)) | Deployer | The people exposed to the system are informed that it operates; personal data is processed under the GDPR | Systems permitted by law to detect, prevent or investigate crime. A notice never makes a prohibited use lawful: inferring emotions at work or in education stays banned (Lesson 6.4) |
| **4. Deepfakes** (Art. 50(4), first subparagraph) | Deployer that generates or manipulates the image, audio or video | Everyone who sees it: disclosure that it is artificially generated or manipulated | Evidently artistic, creative, satirical or fictional works: a lighter disclosure that does not spoil the work, never none; crime-fighting authorized by law |
| **5. AI text on matters of public interest** (Art. 50(4), second subparagraph) | Deployer that publishes the text to inform the public | The public: disclosure that the text is AI-generated or manipulated | The text underwent human review or editorial control **and** a person or organization holds editorial responsibility (both needed); crime-fighting authorized by law |

**For all five (Art. 50(5)).** Clear and distinguishable, meeting accessibility requirements, at the latest at the
first interaction or exposure. A **deepfake** is AI-generated or manipulated image, audio or video that resembles
existing persons, objects, places, entities or events and would falsely appear to be authentic (Art. 3(60)).

**Around Article 50.** These notices sit beside the GDPR's privacy notice (Lesson 4.2): that notice says what happens
to personal data; Article 50 tells people a machine is involved. Complying with Article 50 does not make a use lawful
under any other rule (recital 137), and hiding an AI where it matters can also be a misleading practice under consumer
law (Lesson 5.3). High-risk systems carry a further notice of their own, the deployer's duty to tell people that a
listed system makes or helps make decisions about them (Art. 26(11), Lesson 6.7). Breaching Article 50 falls in the
fine tier of up to EUR 15 million or 3% of worldwide annual turnover, whichever is higher (Art. 99(4)(g), Lesson 6.11).

**Guidance (as of November 2026).** The Commission has published Guidelines on the transparency obligations of
Article 50 (C(2026) 7702). It and the AI Board assessed the voluntary Code of Practice on Transparency of AI-generated
Content (section 1: providers' marking and detection; section 2: deployers' labelling of deepfakes and text) as
adequate for Article 50(2), (4) and (5). Signing is voluntary; adherence helps show compliance but is not conclusive
proof, and non-signatories must show their own measures are adequate.

## At Larkfield (fictional)

Larkfield built its **customer assistant** on Aldermoor's general-purpose model and offers it under its own name, so
it is the assistant's **provider** (Lesson 6.3) and owes duties 1 and 2. The deployer duties barely reach it: in
Month 8 it turned down a tool that would infer emotion from voices on collections calls, and it makes no deepfakes.

| The assistant's first screen | Pilot, Month 6 | Launch, Month 7 |
|---|---|---|
| Who greets you | "Robin", with a smiling photo | An AI icon, no photo |
| What it calls itself | "Your Larkfield assistant" | "This is an AI system", in the first line |
| Where it says AI | Only in the terms and conditions | The first line, and a badge by the reply box all through the chat |
| Mark on replies | None | Machine-readable mark on every stored reply |

Why: the Commission's guidelines treat a vague word such as "assistant", a human-looking picture and a mention only in
the terms as not enough. The "obvious" exception does not help: the pilot already included 2,000 invited customers,
and a help chat is where people expect a human. Model-level marking from the model's maker can help, but the Article
50(2) duty stays with Larkfield as the assistant's provider.

## The trap

Exam stems hide the seat. Four traps repeat:
1. **The wrong seat.** The provider builds in the notice and the mark; the deployer discloses what it uses or makes
   (emotion recognition, biometric categorization, deepfakes, public-interest text).
2. **"It's obvious."** The exception is read narrowly; a customer-facing chatbot still says it is an AI.
3. **"It's art."** Evidently artistic, satirical or fictional work gets a lighter disclosure, never none.
4. **"We edited it."** The text exception needs real human review or editorial control *and* editorial
   responsibility. A spell-check or a cursory approval is not review, and a substantive AI rewrite after sign-off
   makes the text AI-generated again.

## Key terms

- **Transparency obligations**: duties to tell people that they are interacting with an AI system, that content was
  generated or manipulated by AI, or that an emotion recognition or biometric categorization system is in use; the EU
  AI Act's limited-risk tier.
- **Machine-readable marking**: the provider's duty to embed in each generated output a mark that software can
  identify and extract (a watermark, metadata or similar), with a means of detecting it.
- **Deepfake**: image, audio or video content generated or manipulated by AI that resembles real people, objects,
  places or events and would falsely appear authentic.
- **Emotion recognition system**: an AI system that identifies or infers people's emotions or intentions from their
  biometric data.
- **Biometric categorization system**: an AI system that assigns people to categories (such as age, sex or ethnicity)
  on the basis of their biometric data, unless purely ancillary to another commercial service and strictly necessary
  for objective technical reasons.
- **Editorial responsibility**: ultimate legal responsibility for publishing a text, including its human review,
  held by an identifiable person or organization.

## Questions

**Question 1 (the case at the start).** A bank in Belgium buys an AI video tool from a software company in Spain. The
bank's marketing team uses it to make an online ad in which a realistic AI-generated likeness of a well-known cyclist
praises the bank's savings account. The cyclist never said any of it, and the ad gives no sign that the video is
artificial. Under the EU AI Act, which statement BEST describes the duty to disclose that the video is AI-generated?

- A. The software company must label the video, because it provides the tool
- B. The bank must disclose it, because as deployer it made the deepfake
- C. No one must label it, because an ad counts as a creative work
- D. No one must label it until the high-risk rules apply in December 2027

**Answer: B.**
- A: The software company provides a system that generates video, so Article 50(2) makes it mark the output in a
  machine-readable, detectable way. Disclosing a deepfake to the people who see it is a separate duty in Article
  50(4), and it falls on the deployer that uses the tool to make one, here the bank.
- B: Correct. The ad shows a real person saying words they never said and would falsely appear authentic, so it is a
  deepfake under Article 3(60). Article 50(4) requires the deployer that generates or manipulates such a video to
  disclose that it is artificially generated or manipulated. The bank uses the tool under its own authority for its
  own marketing, so the disclosure is the bank's.
- C: Evidently artistic, creative, satirical or fictional works still carry a disclosure under Article 50(4), only a
  lighter one that does not spoil the work. An ad built to pass as a real endorsement is not evidently fiction, and
  the Commission's guidelines read the lighter rule strictly and treat ads case by case.
- D: Article 50 has applied since 2 August 2026, and the AI Omnibus did not delay it. It covers the systems it lists
  whether or not they are high-risk. As of November 2026, 2 December 2027 is the date for the Annex III high-risk
  rules, a different part of the Act.

**Question 2 (pause and answer).** A regional newspaper in Austria uses an AI system to draft short reports on its
town council's budget meetings. A reporter checks every fact and figure in each draft, and the editor-in-chief
approves each report before the newspaper publishes it under its own name, as the publisher legally responsible for
it. Which statement BEST describes the newspaper's duty under Article 50 of the EU AI Act?

- A. It must label each report as AI-generated, since it informs the public
- B. It must mark each report in a machine-readable way before it is published
- C. It needs no AI label, since a person reviewed it under editorial responsibility
- D. It needs no AI label, since council budgets are not a matter of public interest

**Answer: C.**
- A: Reports on a council's budget inform the public on a matter of public interest, so the disclosure duty in
  Article 50(4) would normally apply. It is lifted here because both conditions of the exception are met: the text
  underwent human review or editorial control, and the newspaper holds editorial responsibility for publishing it.
- B: Machine-readable marking under Article 50(2) is a duty of the provider of the generative AI system, built into
  the system's outputs. The newspaper uses the system as a deployer; its own duty under Article 50 is the disclosure
  in Article 50(4), which the exception lifts here.
- C: Correct. Article 50(4) requires deployers to disclose AI-generated text published to inform the public on matters
  of public interest, unless the text has undergone human review or editorial control and a natural or legal person
  holds editorial responsibility for the publication. The reporter's fact-check, the editor's approval and the
  paper's responsibility meet both conditions.
- D: The budget of a town council is a plain matter of public interest, so the duty does apply in principle. The
  newspaper needs no label for another reason: people reviewed the reports, and the paper holds editorial
  responsibility for them.

## Primary sources (links only)

- EU AI Act, Regulation (EU) 2024/1689, Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj
  (Article 3(39), (40) and (60); Article 26(11); Article 50; Article 99(4)(g); Article 113; recitals 132–137)
- Regulation (EU) 2026/1744 (the AI Omnibus), Official Journal text: http://data.europa.eu/eli/reg/2026/1744/oj
  (Article 1(20): Article 50(7) replaced; Article 1(39): Article 111(4) added)
- Commission, Guidelines on the transparency obligations for providers and deployers of AI systems (Article 50):
  https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems
- Commission, Code of Practice on Transparency of AI-generated Content:
  https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content
- Commission opinion and AI Board assessment of that code:
  https://digital-strategy.ec.europa.eu/en/library/commission-opinion-assessment-code-practice-transparency-ai-generated-content

*Indicator numbers are this course's: this lesson teaches II.C.3.*
