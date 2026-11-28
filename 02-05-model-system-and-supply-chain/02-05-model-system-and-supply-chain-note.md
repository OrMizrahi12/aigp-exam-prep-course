# Lesson 2.5 · Model, system and the AI supply chain

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Legal facts checked 27 November 2026.*

**The idea.** A model is one part of an AI system. The system is the model plus everything built around it so it can
do a job, and the system stands on a stack of layers that other organizations often supply. When something goes
wrong, find its layer first: that tells you who can fix it.

## Model and system

| | What it is | What it can do on its own |
|---|---|---|
| **Model** | What training produces: a function with learned parameters that turns an input into an output | Nothing for a customer: it cannot take a question, show an answer or know what the business allows |
| **AI system** | The model plus its data feeds, rules and thresholds, filters, human review, logs and interface | The job: it takes the input, applies the rules and produces the decision or answer people meet |

Larkfield Financial's credit model (fictional) shows the difference. Data feeds bring in the application and the
applicant's bank transactions; the model returns a probability of default; decision rules turn that number into
approve (3.5% or less), refer to an underwriter (above 3.5% up to 8%) or decline (above 8%); underwriters review the
referred band; logs record each decision. A 6% score goes to an underwriter because of the system's rule, which sits
around the model, not inside it.

**The law draws the same line (as of November 2026).** The EU AI Act says that models are essential components of AI
systems but are not AI systems on their own: they need further components, such as a user interface, to become one
(recital 97). The Act therefore has rules of their own for general-purpose AI models (Chapter V) beside the rules for
AI systems. South Korea's AI Basic Act likewise distinguishes a business that develops and provides AI from a business
that provides products or services using AI another business developed (Art. 2). The roles these create are taught in
lesson 3.5 and in Sections 6 and 7.

## The AI stack, bottom up

| Layer | What it is | Who usually sits there |
|---|---|---|
| 6 · Use | An organization puts the system to work for a purpose; it reaches users and affected people | The organization using the system |
| 5 · Application | The AI system: the model with its feeds, rules, filters and interface | Whoever builds the system (the organization itself or a vendor) |
| 4 · Platform | How the model is reached: through an API, or hosted in-house | Model makers, cloud platforms, or a company running a model itself |
| 3 · Model | Trained from scratch or adapted from an existing model | Model developers |
| 2 · Data | Collected, bought or labeled | The builder, data suppliers |
| 1 · Compute | The chips and data centers that train and run models | Cloud companies (mostly rented) |

Read across the layers and you have the **AI supply chain**. What sits below you is **upstream**; whoever builds on or
uses what you supply is **downstream**.

- **Information has to flow downstream.** A builder cannot see inside the layers below it. That is why, as of November 2026,
  the EU AI Act requires the makers of general-purpose AI models to give the companies that integrate those models into
  AI systems information and documentation on the model's capabilities and limitations (Art. 53(1)(b), applying since
  2 August 2025).
- **Problems flow downstream too.** A new model version or a supplier's changed data format reaches every system above it.
  NIST's Generative AI Profile lists "value chain and component integration" as a risk of its own: with many
  third-party parts, a fault can be hard to attribute to any one of them. The NIST AI Risk Management Framework asks
  for policies on third-party risks (GOVERN 6) and notes that a supplier's risk tolerances may differ from the
  deployer's.

## Larkfield's four systems on the stack

| Layer | Credit model | Customer assistant | Hiring screener | Identity check |
|---|---|---|---|---|
| Use | Larkfield | Larkfield | Larkfield | Larkfield |
| Application | Larkfield | Larkfield (approved documents, filters, chat window) | Sievewell | Mirelle's kit inside Larkfield's app |
| Platform | Larkfield (in its own cloud tenancy) | Aldermoor (Aldermoor 5, reached through its API) | Sievewell | Mirelle (its matching service) |
| Model | Larkfield (built in house) | Aldermoor (Aldermoor 5) | Sievewell (its ranking model) | Mirelle (its face-match models) |
| Data | Larkfield, credit bureaus, an open-banking aggregator | Aldermoor | Sievewell, from its client companies | Mirelle |
| Compute | A public cloud (Larkfield's tenancy) | A public cloud and Aldermoor's regions | Sievewell's cloud | Mirelle's cloud and the customer's phone |

The one layer Larkfield holds in all four is **use**. Where it holds little else, as with the hiring screener, which
it subscribes to as a service, it sees only what the contract and the vendor's documentation show it, so those
become its main governance tools (lessons 3.9 and 12.8).

## Key terms

- **Model:** the artifact a learning algorithm produces from data: a mathematical function with learned parameters
  that maps inputs to outputs.
- **AI system:** a machine-based system that, for explicit or implicit objectives, infers from the input it receives
  how to generate outputs such as predictions, content, recommendations or decisions that can influence physical or
  virtual environments.
- **AI stack:** the layers of technology an AI system depends on, from compute and data through the model and its
  platform to the application and its use.
- **AI supply chain:** the chain of organizations and components that an AI system depends on, from compute and data
  through models and platforms to the application that reaches people.
- **Upstream and downstream:** upstream parties and components are those a system depends on; downstream parties are
  those that build on, integrate or use what an upstream party supplies.
- **API (application programming interface):** a defined way for one program to send requests to another and receive
  its results; the usual way a company reaches a model that another company hosts.

## The trap

Exam stems describe an AI product and a failure, then ask which party or part is involved. Two wrong answers repeat:
**treating the model as the whole system** (reviewing or blaming only the model when the rules, data feeds, filters or
interface shaped the outcome), and **assuming the party upstream answers for how others use its model** (a model maker
or a cloud company cannot see, or decide, how a downstream organization puts the system to work).

## The question from the lesson

**Question 1.** A city council buys a chatbot for residents from a software company. The company built it on another
firm's general-purpose model and added the council's own documents for look-up, written instructions, input and output
filters, and a chat window. Before approving it, the council reviewed only the model's published test results. Which
gap in that review matters MOST?

- A. Whether the documents, instructions and filters the company added produce sound answers for residents
- B. Whether the model's maker accepts responsibility for every answer the chatbot gives residents
- C. Whether the model's training data covers every topic that residents might ask about
- D. Whether the cloud provider that runs the model has approved the chatbot for public use

**Answer: A.** Correct. The council bought an AI system, and its behavior comes from the model plus everything the
software company built around it. Test results for the model say nothing about the documents it looks up, its
instructions or its filters, which shape every answer residents get.
- **B:** The model's maker cannot see how the software company or the council uses its model, so it cannot answer for
  every output of a system it neither built nor put to this use. Expecting the party upstream to carry the whole
  responsibility is blind reliance.
- **C:** Training data sits in the data layer below the model, which the model's published test results already speak
  to in part. No training set covers every possible question, and the larger gap in the review lies in the layers built
  on top of the model.
- **D:** The cloud provider supplies compute: it runs the hardware and plays no part in approving how a customer's
  chatbot answers. Deciding whether the system is fit for residents is the council's own decision, made on evidence
  about the whole system.

## Pause and answer

**Question 2.** Suppose Larkfield finds that its customer assistant, built on Aldermoor's general-purpose model
Aldermoor 5, sometimes answers questions about mortgages as if Larkfield offered them, which it does not. Which fix
sits MOST directly within Larkfield's own control?

- A. Ask Aldermoor to retrain Aldermoor 5 so that the model stops discussing mortgages for any client
- B. Update the approved documents the assistant looks up and the filters it applies to answers
- C. Move the assistant's model inference to an Aldermoor region that has stricter default settings
- D. Ask the public cloud provider to block answers about mortgages inside Larkfield's tenancy

**Answer: B.** Correct. Larkfield builds the assistant's application layer around Aldermoor's model: it chooses the
approved documents the assistant looks up and runs the filters on what goes in and comes out. Changing them is in its
own hands and targets the wrong answers directly.
- **A:** Retraining belongs to the model layer, which is Aldermoor's. The model serves many clients, so whether and when
  it changes is Aldermoor's decision, and Larkfield controls neither. It is the right idea at a layer Larkfield does
  not hold.
- **C:** The region decides where the model runs, which matters for data location but leaves its answers the same.
  Regions are part of Aldermoor's platform, and moving traffic between them would not stop the assistant from
  describing products Larkfield does not sell.
- **D:** The cloud provider supplies compute and storage and does not read or filter the assistant's answers. Asking
  the bottom layer of the stack to fix behavior that arises at the top places the control at the wrong layer.

## Primary sources

- EU AI Act, Regulation (EU) 2024/1689: Official Journal text, http://data.europa.eu/eli/reg/2024/1689/oj ; recital 97
  and Art. 53 on the Commission's AI Act Service Desk, https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-97 ,
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53
- South Korea, Framework Act on the Development of Artificial Intelligence and the Creation of a Foundation for Trust
  (AI Basic Act), official English translation, Art. 2, https://elaw.klri.re.kr/eng_service/lawViewContent.do?hseq=73499
- NIST AI 100-1, AI Risk Management Framework 1.0, section 1.2.1 and the Core (GOVERN 6, MAP 4.2),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- NIST AI 600-1, Generative AI Profile, section 2.12, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
