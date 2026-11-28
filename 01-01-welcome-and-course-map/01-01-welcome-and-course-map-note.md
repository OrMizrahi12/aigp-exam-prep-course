# Lesson 1.1 · Welcome: what AI governance is and how this course works

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Exam facts checked 27 November 2026.*

**The job.** An AI governance professional makes sure an organization's AI is lawful, safe, fair and accountable for
its whole life. The work is a loop: **assess** what could go wrong and for whom → **involve** the right people →
**document** what was decided and why → **act**, and keep watching. Any change sends you back to assessing.

## The course map

The exam: 100 multiple-choice questions, 2 h 45 min of testing time, an optional break halfway. Four domains
(question ranges from the official blueprint, version 2.1):

| Domain | In short | Questions | Sections |
|---|---|---|---|
| I · Foundations | What AI is, why it needs governance, the governance program | 16–20 | 2–3 |
| II · Laws, standards and frameworks | Privacy and other existing laws, AI laws, standards | 19–23 | 4–8 |
| III · Governing development | The system while it is designed, trained, tested, released | 21–25 | 9–11 |
| IV · Governing deployment and use | The system once an organization decides to use it, runs and retires it | 21–25 | 12–13 |

**Life cycle across the map:** Plan → Design → Data → Build → Test → Release (mainly Domain III) · Decide → Deploy →
Monitor → Retire (Domain IV). Domains I and II apply at every stage. You are here: Section 1, the start.

**Larkfield Financial (fictional):** a lender and insurer in the European Union with customers in the United States
and South Korea. It built its **credit model** (developer, Domain III; it also uses it, Domain IV) and deploys a
bought **hiring screener**, a **customer assistant** on another company's model, and a face-match **identity check**
(deployer, Domain IV).

**Each lesson:** a question you can't answer yet → a diagram → Larkfield → the exam angle and its trap → questions to
pause and answer. **The ladder:** diagnostic quiz (20 questions, taken cold) → pause and answer → section quiz →
domain checkpoint (25 questions) → two mock exams (100 questions each).

## Key terms

- **AI governance:** the rules, roles, processes and checks an organization uses to keep its AI systems lawful, safe,
  fair and accountable across their whole life cycle, from the first plan to retirement.
- **Domain:** one of the four parts of the exam blueprint, each covering one area of the Body of Knowledge and
  carrying its own minimum and maximum number of questions.
- **AI life cycle:** the stages an AI system passes through from planning to retirement; in this course Plan, Design,
  Data, Build, Test, Release, Decide, Deploy, Monitor and Retire. The stages repeat and loop.
- **Developer:** the organization that designs, builds, trains or substantially changes an AI model or system.
- **Deployer:** an organization or person that uses an AI system under its own authority in a professional capacity.
  One organization can be both developer and deployer.

## The question from the lesson

Larkfield plans to retrain its credit model on two more years of loan data before the next release. What should the
AI governance team do FIRST?

- A. Approve the retraining, since newer data usually makes the credit model more accurate.
- B. Confirm Larkfield may use the new data for credit decisions and that it fits the purpose.
- C. Run a bias test on the retrained model and compare its results with the current one.
- D. Update the notice telling loan applicants how the model is used in their decisions.

**B is correct.** Retraining starts at the Data stage (Domain III). Before data goes into training, governance
confirms the right to use it for this purpose (loan data was collected to run loans; which law decides is Domain II)
and that it fits the purpose (relevant, accurate, representative). Every later step depends on it.
**A** skips the assessment: whether newer data helps is something to test, never a reason to approve first.
**C** is a real duty at the wrong moment: bias testing comes after retraining, at the Test stage. **The trap is the
word FIRST:** every option is a sensible step, and only the order decides.
**D** is also too early: applicants are told when the changed system is ready for release.

## Pause and answer

**1.** Larkfield buys a hiring screener from a vendor and uses it to rank job applicants. Which domain MOST directly
covers how Larkfield governs the screener while it is in use?
A. Domain I, because the company's AI policies are set there. B. Domain II, because employment law applies to
hiring decisions. C. Domain III, because the screener is an AI system that was built. D. Domain IV, because Larkfield
is the deployer putting it to work.

**D.** Larkfield uses a system another company built, so it is the deployer, and governing a system in use is
Domain IV. **A:** Domain I sets the program and its policies; the running system is governed under IV. **B:** Domain
II says which laws apply; it informs the work at every stage. **C:** the vendor built it, so development is the
vendor's side.

**2.** On the course map, when does the governance of an AI system end?
A. At release, once the system has passed its tests. B. At deployment, once the system is put into service.
C. At retirement, which is itself a stage to be governed. D. After the first monitoring review finds no problems in
use.

**C.** The life cycle runs to Retire, and retiring a system (switching it off, deciding what happens to its data,
telling the people who relied on it) is itself governed. **A** ignores everything after development. **B** stops
just as use begins. **D** treats one clean review as the end; monitoring lasts as long as the system runs.

## Sources (read the originals)

- IAPP, AIGP certification page: https://iapp.org/certify/aigp
- IAPP, AIGP Body of Knowledge and exam blueprint, version 2.1: https://iapp.org/certify/body-of-knowledge-aigp
- IAPP, Certification FAQs (number of questions, testing time): https://iapp.org/certify/faqs
- NIST AI 100-1, AI Risk Management Framework 1.0 (the AI life cycle): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- OECD Recommendation on Artificial Intelligence (definition of the AI system life cycle):
  https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449

*Questions are original, written for this course. Indicator numbers used in later notes are this course's.*
