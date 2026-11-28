# Lesson 2.4 · Deep learning, foundation models, generative AI and agents

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Legal facts checked 27 November 2026.*

**The idea.** Today's AI systems sit at the end of one road, from a neural network to a model that calls tools. Each
step adds capability, and each step adds a question governance has to answer. Find the step a system has reached, and
you know which questions apply.

## The road

```
 Neural network  --->  Foundation model  --->  Generative           --->  AI agent
 weighted layers,      broad data,             and multimodal              plans and
 learned               many tasks                                          calls tools
 (deep = many layers)  (LLM = the text kind)   (text, images, audio,       (search, database,
                                                code; many kinds of data)   payments...)
```

| Step | What it is | How to recognize it | The question governance adds |
|---|---|---|---|
| Neural network, deep learning | A model made of layers of weighted connections; deep learning uses many layers, each building on the one before | Learns straight from raw data such as faces or text; no rule written for what it detects | The reason for an output is spread across millions of weights, so explaining it takes separate work; it needs a lot of data |
| Foundation model | A large model trained on broad data at scale that can be adapted to many tasks; a large language model is the text kind | Trained once by its maker, then built on by many others for many purposes | You inherit data you never saw and limits you did not set: the maker's documentation becomes part of your evidence, and one flaw can surface in many products at once |
| Generative and multimodal | Generative: it creates new text, images, audio or code. Multimodal: it takes in or creates more than one kind of data | The output is something new; the input or output mixes kinds of data (a photo in, a sentence out) | Generated answers can be false and fluent (hallucination), so answers people rely on are checked against a trusted source; every new kind of input is new data to govern |
| AI agent | A system that pursues a goal by planning steps and acting through tools, in a loop: the model picks a tool, the software around it makes the call, the result comes back for the next step | It acts in other systems (issues a refund, changes a record, opens a claim) with little human direction at each step | The risk moves from what it says to what it does: which tools it may use, with what permissions, which actions need a person's approval, and whether every call is logged and can be stopped |

**The law's word (as of November 2026).** The EU AI Act's term for models of this kind is **general-purpose AI
model**: models, including those trained with a large amount of data using
self-supervision at scale, that display significant generality and can competently perform a wide range of distinct
tasks, and that can be integrated into a variety of downstream systems (Art. 3(63), unchanged by the 2026
amendments). The duties of their providers are taught in lesson 6.10.

**An agent is still an AI system.** The definitions in lesson 2.1 already allow for systems that work with varying
levels of autonomy (EU AI Act, Art. 3(1)). An agent is an AI system with more of it.

**One comparison, and where it breaks.** Each tool is a door into another system. Unlike a person at a door, the agent
decides for itself when to walk through, so the lock has to sit on the door: permissions, approvals and logging set
for each tool.

## Larkfield Financial (fictional) on the road

| Step | Larkfield's customer assistant |
|---|---|
| Foundation model | Built on Aldermoor 5, a large general-purpose model from an outside company, offered through an API. Larkfield did not retrain it |
| Generative and multimodal | Aldermoor 5 reads text and images and writes answers. Before each answer, the system looks up Larkfield's approved documents and gives the relevant passages to the model, so answers rest on Larkfield's own wording |
| AI agent (from Month 11) | Tools: see a signed-in customer's account summary, change contact details after an extra identity check, prepare a payment-holiday request, open a draft insurance claim. Each tool is on an allow-list with its own permissions, limits and logging; one switch turns all tools off. A staff member approves every payment-holiday request, and the assistant never decides on credit or claims. Larkfield moved the assistant to its highest internal risk tier (Tier 1) |

Larkfield's identity check is also deep learning (a deep neural network that compares a selfie with a document photo),
but it does one task, so it is not a foundation model.

## Key terms

- **Neural network:** a kind of machine learning model made of layers of simple connected units, each passing a
  weighted signal to the next; training adjusts the weights so that the outputs fit the examples.
- **Deep learning:** machine learning that uses neural networks with many layers, each layer learning features from
  the one before.
- **Foundation model:** a large model trained on broad data at scale that can be adapted to many different tasks.
- **Large language model (LLM):** a foundation model trained on large amounts of text to predict and generate
  language.
- **Multimodal model:** a model that can take in or create more than one kind of data, such as text, images and audio.
- **Hallucination (fabricated output):** output from a generative model that is presented as fact but is false or
  unsupported by its sources. NIST's Generative AI Profile calls this risk *confabulation*.
- **AI agent:** an AI system that pursues a goal by planning steps and taking actions, such as calling tools, other
  systems or other agents, with limited human direction at each step.

## The trap

Two mix-ups repeat. **Generative is not yet agentic:** a chatbot that only answers is generative; it becomes an agent
when it can act in other systems through tools. **The system is not its foundation model:** the maker answers for the
model, and the company that builds on it answers for the system. Exam stems describe what a system does and rarely use
these labels, so ask three things: was the model trained broadly and adapted, does it create something new, and can it
act through tools?

## The question from the lesson

**Question 1.** Tollaby Home, an online retailer, runs a chat assistant on a vendor's large general-purpose model. The assistant answers customers' questions about their orders. Next month Tollaby will connect it to the payments system so that it can issue refunds of up to 50 euros without a staff member's involvement. Which description fits the assistant BEST after this change?

- A. A generative AI system, because it still answers customers in natural language
- B. A foundation model, because it runs on a vendor's model trained on broad data
- C. An agentic AI system, because it can now take actions itself in another system
- D. A multimodal system, because it now combines chat messages with payment records

**Answer: C.** Correct. Once the assistant can issue refunds through the payments system without a person, it pursues a goal by taking actions through a tool. Acting in other systems is what makes a system agentic.
- **A:** The assistant does still generate its replies, so the label is true but out of date. It describes what the assistant already was, and the change in the stem is about acting, which the qualifier BEST asks you to capture.
- **B:** The vendor's model is a foundation model, and it stays the same before and after the change. The assistant is a system built on that model, so the label names the wrong thing and misses what changed.
- **D:** Multimodal means a model handles more than one kind of data, such as text and images. Reaching payment records through a tool is acting in another system, which makes the assistant agentic; its messages are still text.

## Pause and answer

**Question 2.** Larkfield's credit model and Aldermoor 5, the model behind Larkfield's customer assistant, both learned from data. A new member of Larkfield's AI Governance Committee asks what makes Aldermoor 5 a foundation model when the credit model is not one. Which answer is MOST accurate?

- A. It was trained on broad data at scale and adapts to numerous tasks
- B. It uses a deep neural network with many layers instead of simpler methods
- C. It creates new text in its answers instead of estimating one score
- D. It is supplied by an outside company instead of being built in house

**Answer: A.** Correct. A foundation model is a large model trained on broad data at scale that can be adapted to many different tasks. The credit model was trained for one task on Larkfield's own loan data, so it is not one.
- **B:** Many layers make a network deep, and foundation models are deep networks, but so are many narrow models. Larkfield's identity check is a deep neural network built for one task, so depth alone does not make a foundation model.
- **C:** Most foundation models generate output, but generating is about what comes out, and some foundation models are used for other tasks. The defining features are broad training at scale and adaptability, whatever the output.
- **D:** Who supplies a model is a question of supply, not of what the model is. A company with enough data and compute can train its own foundation model, and vendors sell narrow models too.

**Question 3.** Dunmarsh District Council's planning office uses a model that takes in photos of building sites and writes a short description of the work shown in each one. Inspectors review every description before they decide whether to visit a site. Which term describes this model BEST?

- A. An AI agent, because it carries out inspection work with little direction
- B. A predictive model, because it estimates what each photo most likely shows
- C. A rule-based system, because inspectors review every description it writes
- D. A multimodal generative model, because it takes in images and writes text

**Answer: D.** Correct. The model takes in one kind of data, images, and creates another, new text, so it is multimodal and generative. The inspectors' review is an oversight control that leaves the type unchanged.
- **A:** An agent pursues a goal by taking actions in other systems through tools. This model takes no action: it writes a description, and inspectors decide every visit, so it is not an agent.
- **B:** The model may rely on estimates internally, but what it hands back is new text, and the type follows the output. A system that writes descriptions is generative, not predictive.
- **C:** Human review is an oversight control placed around the model; it does not change how the model works. The descriptions come from a learned model, not from rules that people wrote.

## Primary sources

- EU AI Act, Regulation (EU) 2024/1689: Official Journal text, http://data.europa.eu/eli/reg/2024/1689/oj ; Art. 3(1),
  3(63) and 3(66) on the Commission's AI Act Service Desk (consolidated text of 27 July 2026),
  https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3
- NIST AI 600-1, Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (July
  2024), section 2 (Confabulation; foundation models as single points of failure; multimodal models),
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- Bommasani et al., On the Opportunities and Risks of Foundation Models (2021), the paper that named foundation
  models, https://arxiv.org/abs/2108.07258

*Larkfield Financial, Aldermoor Labs, Tollaby Home and Dunmarsh District Council are fictional. Indicator numbers are
this course's. Questions are original exam-style questions written for this course.*
