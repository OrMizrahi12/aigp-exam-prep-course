# Lesson 12.3 · Model types and what each means for governance

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Decide stage, in the deployer's seat. Larkfield Financial (fictional) has said go to a customer
assistant (lesson 12.2), and in Month 4 it chooses the model the assistant will run on. Every model choice is a
pair of options, and each option brings risks and duties of its own.

## 1. Four pairs, one trade-off each

| Pair | The first brings | The second brings | What the deployer adds |
|---|---|---|---|
| **Classic or generative** | Predictable outputs, easy to test: a score, a class or a likelihood from a fixed set | Open-ended answers that can state made-up facts with confidence | Test on your own questions, ground the answers in your own documents, keep a person within reach |
| **Proprietary or open weights** | The maker's documentation and contract promises, with lock-in: when the maker changes or retires the model, you follow | Control and inspection: you run the weights, test them deeply, keep data in house, and carry security, updates and testing yourself | Contract terms for a proprietary model; your own security, testing and update routine for an open-weight one |
| **Small or large** | Cheaper, faster, fewer ways to fail, easier to test | More capable across many kinds of request, harder to evaluate | Let a test on your own task decide; never assume bigger is safer or more accurate |
| **Text only or multimodal** | One kind of input to filter | Photos, documents or voice: new personal data and new ways in | Extend the data protection impact assessment and the input filters to each new channel before it opens |

**Classic or generative.** A classic model is predictive AI (lesson 2.2): it estimates a value, class or likelihood,
like Larkfield's credit model, so you can measure how often it is wrong on data it never saw. A generative model
produces new text, images, audio or code each time, so it can answer questions nobody listed, and it can also state a
false fact fluently. NIST's Generative AI Profile calls that risk *confabulation* (NIST AI 600-1, July 2024). Governing
a generative system like a scoring model, with one accuracy figure and nothing after, misses it. In the EU, as of
November 2026, the provider of a system that generates synthetic text, images, audio or video must also mark the
output as machine-generated, in a machine-readable and detectable way (EU AI Act Art. 50(2), applying since 2 August
2026).

**Proprietary or open weights.** A proprietary model's owner keeps its weights and code private and licenses access
on its own terms, usually through an API. You get the maker's documentation and contract assurances, and you depend on
the maker: lock-in is the price. An open-weight model's trained weights are published for anyone to download and run,
so you can inspect and test it and keep data in your own infrastructure, but its security, updates and testing become
yours. NIST's Generative AI Profile treats proprietary and open-source models alike as third-party components that
need due diligence (Appendix A.1.3, p. 48).

**Open weights are not automatically open source.** In the general sense, an open-source model is released under a
license that lets anyone use, study, modify and share it, with its weights and enough information to rebuild it (the
Open Source Initiative's Open Source AI Definition asks for the training code and detailed information about the
training data). The EU AI Act asks for less: a free and open-source license plus public weights, architecture and usage
information, but not the training data. Public weights alone meet neither. Under the EU AI Act, as of November 2026:

- The maker of a general-purpose AI model released under a **free and open-source license** whose parameters
  (including the weights), architecture information and usage information are public is spared two documentation
  duties: the technical documentation for the AI Office and authorities, and the information for companies that build
  on the model (Art. 53(2)); and a non-EU maker need not appoint an EU representative (Art. 54(6)).
- The **copyright policy and the public summary of training content still apply** (Art. 53(1)(c)–(d); recital 104).
- **None of this applies to a model with systemic risk** (Arts. 53(2), 54(6)).
- A license still counts as free and open-source when it requires crediting the original provider and identical or
  comparable terms of distribution (recital 102). Public weights under a license that does not let users freely use,
  change and share the model do not meet the condition.
- **AI systems** released under free and open-source licenses are outside the Act unless they are placed on the
  market or put into service as high-risk systems, as prohibited practices, or as systems covered by Article 50, such
  as chatbots (Art. 2(12)).

The practical consequence for a company building on an open-source model: the information it would otherwise receive
from the maker may be thinner, so more of the testing falls to it. Lesson 6.10 teaches the general-purpose model duties
in full.

**Small or large.** A small model costs less per answer, replies faster and, because it does fewer things, fails in
fewer ways and is easier to test. A large model handles far more kinds of request, but that range makes it harder to
evaluate, because nobody can test every task it might attempt. As of November 2026, a general-purpose AI model is
presumed to have high-impact capabilities, and so systemic risk, when its training used more than 10²⁵ floating-point
operations (Art. 51(2)); the extra duties that follow (Art. 55(1): evaluation including adversarial testing, assessing
and mitigating systemic risks, reporting serious incidents, cybersecurity) fall on the model's provider, not on the
companies that use it.

**Text only or multimodal.** A multimodal model can take in or create more than one kind of data, such as text,
images and audio (lesson 2.4). Each new kind of input is new personal data (a photo of a letter can show health
details) and a new way in (a file can hide instructions the model follows). NIST's Generative AI Profile names both
risks: data privacy and information security. Under the GDPR, a data protection impact assessment comes before
processing likely to carry a high risk, in particular with new technologies (Art. 35(1)).

**Quick check.** Which pair moves the security work in house? Proprietary or open weights: once the weights run on
your own servers, guarding them is your job.

**Who owes what.** The model's maker carries the general-purpose model duties, and more with systemic risk. Whatever
the model, the deployer assesses its own use and tests on its own cases; where the model type adds risk, a contract or
the deployer's own controls cover it.

## 2. At Larkfield (fictional), Month 4

Three candidates for the customer assistant: Aldermoor 5 through Aldermoor's API, an open-weight model run in
Larkfield's own cloud, and a small model fine-tuned on Larkfield's own documents.

| Pair | Larkfield's choice and why |
|---|---|
| Classic or generative | Generative: the assistant must answer questions nobody listed. Its answers rest on Larkfield's approved documents, a method lesson 12.5 explains |
| Proprietary or open weights | Aldermoor 5 by API. The open-weight model would keep chats in Larkfield's cloud, but Larkfield would carry its security, testing and updates alone. Aldermoor offers documentation for companies building on its model, no training on Larkfield's data and 60 days' notice before retiring a model; lock-in is handled in the contract's exit terms (lesson 12.8) |
| Small or large | Large: the small model is cheaper and quicker, but customers ask about every term of their cover. The condition from lesson 12.2 stands: the assistant must be as accurate as Larkfield's own agents on Larkfield's own questions before launch |
| Text only or multimodal | Aldermoor 5 reads images and customers upload documents, so the data protection impact assessment covers uploads and the input filters check files as well as messages. In Month 12 a PDF with hidden instructions tested that line (lesson 13.3) |

Where each candidate would run is lesson 12.4; how a model is adapted (as is, fine-tuned or with retrieval) is lesson
12.5.

## The four traps

1. **"Open source" taken to mean no duties under the AI Act.** A model's license changes some of its maker's duties;
   it never lifts the duties of the system built on it.
2. **Open weights mistaken for open source.** Under the EU AI Act, open source needs a free and open-source license to
   use, change and share the model, plus public weights, architecture and usage information; public weights alone never
   qualify.
3. **A bigger model assumed safer or more accurate for the task.** Only a test on your own task shows the fit.
4. **A generative system governed like a classic scoring model.** One accuracy figure on a test set misses made-up
   facts, open-ended outputs and new inputs.

## The three questions

**Q1 (the opening case).** A Dutch city council wants a chatbot that will answer residents' questions about city
services. Its IT manager picks a model released with open weights under a free and open-source license, and argues
that the EU AI Act therefore asks nothing of the city. What is the BEST response?

- A. Agree, since the Act leaves out AI released under free and open-source licenses
- B. Check that the license is truly open source, since open weights alone don't qualify
- C. Plan the chatbot's own duties, like an AI notice to residents, whatever the license
- D. Ask the model's developer to take on the Act's duties, since it released the model

**Answer: C.**
- A is wrong, and the most tempting: as of November 2026, the Act leaves out AI systems released under free and
  open-source licenses, but not those covered by Article 50, and a chatbot that talks to residents is. Here only the
  model is open source anyway: the chatbot is the city's own system.
- B is wrong: checking the license is sensible, because public weights alone do not make a model open source in the
  Act's sense, yet even a true free and open-source license only lightens what the model's maker owes. It changes
  nothing about the chatbot the city builds and runs.
- C is right: the license decides some of the model maker's documentation duties, never the duties of the system built
  on the model. A chatbot that interacts with people must be designed so they are told they are dealing with an AI,
  unless that is obvious (Art. 50(1)), and the city, which builds, names and runs it, plans that duty with its own
  assessment and testing.
- D is wrong: the model's maker can owe duties of its own as the provider of a general-purpose model, but it cannot
  take over the duties that come from the city's chatbot and the way the city uses it.

**Q2.** A hospital network in Spain wants an AI system to route incoming patient letters to the right department. Its
digital team proposes the largest general-purpose model available, arguing that a bigger model is safer and more
accurate. What should governance ask for FIRST?

- A. The largest model's public benchmark scores, which show how accurate it will be
- B. Tests of each candidate on a sample of its letters, against the accuracy needed
- C. A contract that makes the model's provider liable for every misrouted letter
- D. A person who checks every routed letter during the first month after the launch

**Answer: B.**
- A is wrong, and the most tempting: public benchmarks measure a model on other people's tasks and data, and size alone
  says nothing about fitness for this one. Benchmarks can help draw up a shortlist, never decide.
- B is right: performance has to be shown in conditions like the setting where the system will be used (NIST AI RMF,
  MEASURE 2.3). Testing each candidate, smaller and classic models included, on the hospital's own letters against the
  accuracy the job needs is the step every later choice depends on. Routing letters is a sorting job, so a small or
  classic model may well win.
- C is wrong: a liability clause moves part of the cost of an error; it does not show which model routes letters well.
- D is wrong: reviewing every routed letter is a control for the first weeks in use, after a model has been chosen,
  and cannot make up for choosing one that does not fit.

**Q3.** Suppose that in Month 4, Callum Reyes, who owns Larkfield's customer assistant, proposes letting customers send
photos of their documents in the chat, since Aldermoor 5 reads images. What should Larkfield do FIRST?

- A. Extend the DPIA and the input filters to cover the photos and files customers send
- B. Rely on the filters built into Aldermoor 5, since its maker built the image reading
- C. Add a second AI notice beside the upload button, so customers know it's an AI
- D. Retest the assistant's text answers, since a photo is only another way to ask

**Answer: A.**
- A is right: a new kind of input brings new personal data (health details on a document) and a new way in
  (instructions hidden in a file), so the data protection impact assessment and the input filters cover photos and
  files before the channel opens.
- B is wrong, and the most tempting: relying on the model maker's safeguards is blind reliance. Larkfield is the
  assistant's provider, so the checks on what customers send are Larkfield's to design and test.
- C is wrong: the assistant has not launched yet, and an AI notice on its first screen is already a condition of the
  launch; a second notice does nothing about the data the photos carry or what they might smuggle in.
- D is wrong: retesting text answers misses the change. Photos are a new kind of input with their own data and attacks,
  and testing has to cover them once the assessment has said what to test for.

## Key terms

| Term | Definition |
|---|---|
| Predictive AI ("classic" AI) | AI that estimates a value, class or likelihood from input data, such as a credit score or a fraud flag |
| Generative AI | AI that produces new content, such as text, images, audio, video or code, that resembles the data it was trained on |
| Proprietary model | A model whose owner keeps its weights and code private and licenses access to it on its own terms |
| Open-source model | A model released under a license that lets anyone use, study, modify and share it, with its weights and enough information to rebuild it |
| Open-weight model | A model whose trained weights are published for anyone to download and run, whatever its license allows |
| Multimodal model | A model that can take in or create more than one kind of data, such as text, images and audio |
| Hallucination (confabulation) | Output from a generative model that is presented as fact but is false or unsupported by its sources |
| General-purpose AI model | An AI model, typically trained on large amounts of data at scale, that shows significant generality and can competently perform a wide range of distinct tasks |

## Primary sources (links, not copies)

- Regulation (EU) 2024/1689 (EU AI Act), Official Journal text: http://data.europa.eu/eli/reg/2024/1689/oj ·
  consolidated version including Regulation (EU) 2026/1744: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
  (Arts. 2(12), 3(63), 50(1)–(2), 51, 53, 54(6), 55; recitals 102 and 104)
- Open Source Initiative, The Open Source AI Definition 1.0 (October 2024): https://opensource.org/ai/open-source-ai-definition
- NIST AI 600-1, Generative AI Profile (July 2024): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- NIST AI 100-1, AI Risk Management Framework 1.0 (MAP 2.1, MAP 4.1, MEASURE 2.3): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- Regulation (EU) 2016/679 (GDPR), Art. 35: http://data.europa.eu/eli/reg/2016/679/oj

*Indicator numbers are this course's. This lesson: IV.A.2.*
