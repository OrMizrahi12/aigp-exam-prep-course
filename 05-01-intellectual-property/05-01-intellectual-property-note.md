# Lesson 5.1 · Intellectual property: training data, outputs, ownership

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Follow one work through an AI system: into a training set, through a model, out as an output, into use.
Three questions wait along that path, and each answer becomes a control.

| Station | The question | The rule (as of November 2026) | The control |
|---|---|---|---|
| **A work** | Is it someone's? | **Copyright** gives the author control over copying an original work (text, image, song, code). Free to read online does not mean free to copy | Know your sources |
| **Training set** | 1. May we train on it? | Training copies the work. **EU:** the text and data mining exception allows anyone, commercial developers included, to mine lawfully accessible works unless the rightsholder has expressly reserved that use, for online content by machine-readable means (Directive (EU) 2019/790, Art. 4). Research organizations and cultural heritage institutions have a separate exception with no opt-out (Art. 3). **EU AI Act:** every provider of a general-purpose AI model keeps a policy to identify and honor those reservations and publishes a sufficiently detailed summary of its training content (Art. 53(1)(c)–(d)). These duties apply since 2 August 2025 to models placed on the market from that date; a model already on the market before it must comply by 2 August 2027 (Arts. 111(3), 113(b)). **United States:** no mining exception; training turns on **fair use**, judged case by case on four factors (17 U.S.C. 107) | Map each source's terms and opt-outs; leave out or license reserved works |
| **Model** | (what it learned) | A model can memorize training works and repeat them | License any documents the system looks up while it answers |
| **Output** | 2. Who owns it? | **United States:** copyright protects only human authorship. Purely AI-generated material is not protected; prompts alone generally give too little control; a person's own creative selection, arrangement or modification of the output can be protected (Copyright Office, Part 2, January 2025). A work naming an AI as its only author was refused registration, the refusal was upheld on appeal (Thaler v. Perlmutter, 2025), and the Supreme Court declined review on 2 March 2026. A contract can assign whatever rights exist; it cannot create them | Add human creative work to anything you want to own, and document it |
| **Use** | 3. Does it infringe? | An output that reproduces or is substantially similar to a protected work can infringe, and whoever publishes it can face the claim (17 U.S.C. 501(a)) | Output filters, human review before anything important goes out, an output indemnity in the vendor contract |

**Fair use, the four factors** (17 U.S.C. 107): the purpose and character of the use (commercial or not); the nature
of the work; the amount and substantiality used; the effect on the work's market or value. As of November 2026 the US
Copyright Office's report on training (Part 3) is still a pre-publication version (9 May 2025). It says fair use
depends on the facts of each case, that many training uses are likely transformative, and that commercial use of vast
numbers of works to produce material that competes with them in existing markets, especially through illegal access,
goes beyond established fair use. It is guidance, not binding law.

**Elsewhere: the United Kingdom.** UK law allows copies for computational analysis only for non-commercial research
(Copyright, Designs and Patents Act 1988, s. 29A), and it gives a computer-generated work an author: the person who
made the arrangements needed to create it (s. 9(3)). Same question, different answers: name the jurisdiction before you
answer.

**Other kinds of intellectual property.** Copyright is the one AI questions lean on most. Patents protect inventions,
trademarks protect brand names and logos, and **trade secrets** protect information that is secret, valuable because
it is secret, and kept secret by reasonable steps (EU Directive 2016/943, Art. 2(1)): pasting confidential material
into a public AI tool can end that protection.

## Larkfield Financial (fictional): the customer assistant

| Question | Where it lands | What Larkfield does |
|---|---|---|
| 1. May we train on it? | Larkfield trains nothing for the assistant (no fine-tuning, only retrieval over its own documents), so the question belongs to Aldermoor, which trained Aldermoor 5 | The Month 4 vendor questionnaire asked about training data, rights and copyright policy. As a general-purpose model provider, Aldermoor owes the EU a copyright policy and a public training summary, and Larkfield checks both instead of relying on a sales promise |
| 2. Who owns the output? | The assistant's answers help customers; Larkfield does not need to own them | Where Larkfield wants to own something made with AI, the intellectual-property policy (Month 3, owned by the General Counsel) says people add their own creative work and document it |
| 3. Does it infringe? | Answers go straight to customers | The Month 5 contract gives an intellectual-property indemnity for outputs; the output filters stay on, because an indemnity pays after a claim and moves none of Larkfield's own duties |
| The retrieval index | Larkfield's own product terms and policy wording | Anything licensed from outside needs a license that covers this use; confidential material never goes into public AI tools |

## The exam angle and the trap

Questions on this indicator usually hand you something easy to reach and ask what to do with it. The wrong options
rest on three beliefs:

| Wrong belief | Why it fails |
|---|---|
| Free to read means free to use | Lawful access is one condition; reserved works fall outside the EU exception, and US fair use is decided case by case |
| A contract or a prompt makes you the author | Only human creative work is protected; a contract passes on only the rights that exist |
| An indemnity makes the risk disappear | It pays after a claim lands; it does not stop the copying or move your own duties |

The keyed answer checks the rights and the sources first, then acts: leave out or license, add and document human
work, keep the controls that prevent infringement.

## Key terms

- **Copyright**: the legal right, held first by the human author of an original work, to control its copying,
  adaptation and distribution; it protects the expression, not the idea.
- **Text and data mining exception**: a legal exception that allows automated analysis of lawfully accessed works
  without permission; in the EU, commercial mining is allowed unless the rightsholder has opted out.
- **Fair use**: a US copyright defense that allows limited use of a work without permission, judged case by case on the
  purpose, the nature of the work, the amount used and the effect on its market.
- **Output indemnity**: a contract term in which a vendor agrees to bear the cost of third-party claims that its outputs
  infringe intellectual property, usually within conditions and limits; it pays after a claim and does not prevent
  infringement.

## Questions (original, exam-style, written for this course)

**1. (the opening question)** A Dutch software company is building a model that summarizes the news for banks. Its
engineers plan to train it on articles collected from 400 news websites. Several publishers have reserved their
articles against text and data mining, in machine-readable form on their sites. The engineers point out that anyone can
read the articles online for free. What should the governance team do FIRST?

- A. Go ahead with training, since articles free to read online are lawfully accessible
- B. Ask each publisher for consent under the GDPR before using any article
- C. Check each source's terms and opt-outs, then exclude or license reserved articles
- D. Train on every article now, and remove a publisher's articles if it complains

**Answer: C.**
- A: Being free to read online makes the articles lawfully accessible, which is only the first condition of the EU text
  and data mining exception. The exception applies only where the rightsholder has not reserved the use, and these
  publishers have reserved it in machine-readable form, so their articles fall outside it.
- B: This borrows the wrong law. The GDPR governs personal data, and its consent comes from the people the data is
  about, not from publishers. The publishers' reservation is a copyright matter, settled by honoring the opt-out or by
  obtaining a license.
- C: Correct. Under Article 4 of Directive (EU) 2019/790, text and data mining of lawfully accessible works is allowed,
  commercial mining included, unless the rightsholder has expressly reserved it, for online content by machine-readable
  means. Mapping each source's terms and reservations, then leaving out or licensing the reserved articles, is the step
  the training depends on.
- D: Acting first and fixing later skips the assessment. The copying that copyright controls happens when the training
  set is built and the model is trained, so removing a publisher's articles after a complaint comes too late for that
  copying.

**2. (pause and answer)** In Month 3, Teresa Valadares, Larkfield Financial's General Counsel, is updating the
intellectual-property policy for AI. The marketing team wants campaign material that staff draft with generative AI
tools to be protected against copying by competitors. Which policy rule BEST serves that goal?

- A. Have the vendor's contract assign all rights in AI outputs to Larkfield before use
- B. Require staff to add their own creative work to AI drafts and to document it
- C. Name the AI tool as co-author on each campaign so the work can be registered
- D. Keep every prompt on file as proof that Larkfield authored each AI draft

**Answer: B.**
- A: The vendor's contract can assign to Larkfield whatever rights exist in the outputs, which is worth having, but it
  cannot create copyright. In the United States, material generated purely by AI is not protected, so an assignment
  alone may hand over nothing that competitors are barred from copying.
- B: Correct. US copyright protects only human authorship. The Copyright Office's 2025 report says human creative
  contributions, such as selecting, arranging or modifying AI output, can be protected, so requiring that contribution
  and documenting it gives Larkfield something to protect and the evidence to register or enforce it.
- C: Naming an AI as author defeats protection instead of creating it. The federal appeals court for the District of
  Columbia upheld the refusal to register a work that listed an AI system as its author, and the Supreme Court declined
  to hear the case in March 2026.
- D: The Copyright Office concluded that, with current generally available technology, prompts alone do not give enough
  control over the expressive elements to make the user an author. Keeping prompts on file documents the process but
  does not make a purely generated draft protectable.

**3.** An online retailer in the United States uses a vendor's text generator to write product descriptions, which a
copywriter reviews before publication. The vendor's contract includes an intellectual-property indemnity for outputs.
The marketing director proposes ending the copywriter's review, since the indemnity covers any infringement claim.
Which response is BEST?

- A. Agree, provided every description is labeled as generated by an AI tool
- B. Agree, since the indemnity moves all liability for infringing text to the vendor
- C. Stop using the tool, since any AI-generated description could infringe a work
- D. Keep the review, since the indemnity pays for claims but cannot prevent them

**Answer: D.**
- A: Labeling tells readers that a tool wrote the text, which may be useful, but it is not permission from the
  rightsholder. Copying protected expression infringes whether or not the publisher discloses how the text was made.
- B: An indemnity is a promise between the vendor and the retailer to bear the cost of certain claims, usually within
  conditions and limits. The rightsholder can still bring its claim against the retailer that published the text, and
  the retailer still carries the harm to its reputation and its customers.
- C: An extreme response. The risk of an infringing output is real but manageable with controls such as review and
  filtering; dropping a useful tool entirely is out of proportion when an existing control already addresses the risk.
- D: Correct. The indemnity shifts the cost of a successful claim; it does not stop infringing text from being
  published. Review before publication is the control that catches reproduced or substantially similar text, so it
  stays in place alongside the indemnity.

## Primary sources (links only)

- Directive (EU) 2019/790 on copyright and related rights in the Digital Single Market: Arts. 2(2), 3, 4:
  http://data.europa.eu/eli/dir/2019/790/oj
- Regulation (EU) 2024/1689 (EU AI Act): Art. 53(1)(c)–(d), Art. 111(3), Art. 113(b), recitals 106–107:
  http://data.europa.eu/eli/reg/2024/1689/oj
- US Copyright Office, Copyright and Artificial Intelligence (Parts 1–3, with status): https://www.copyright.gov/ai/
- US Copyright Office, Part 2: Copyrightability (29 January 2025):
  https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-2-Copyrightability-Report.pdf
- US Copyright Office, Part 3: Generative AI Training (pre-publication version, 9 May 2025):
  https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-3-Generative-AI-Training-Report-Pre-Publication-Version.pdf
- 17 U.S.C. 107 (fair use) and 501 (infringement): https://www.copyright.gov/title17/
- Thaler v. Perlmutter, Supreme Court docket No. 25-449 (certiorari denied 2 March 2026):
  https://www.supremecourt.gov/docket/docketfiles/html/public/25-449.html
- Directive (EU) 2016/943 on trade secrets, Art. 2: http://data.europa.eu/eli/dir/2016/943/oj
- Copyright, Designs and Patents Act 1988 (UK), ss. 9(3) and 29A: https://www.legislation.gov.uk/ukpga/1988/48
- NIST AI Risk Management Framework 1.0 (AI 100-1), GOVERN 6.1: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. Larkfield Financial and its people are fictional.*
