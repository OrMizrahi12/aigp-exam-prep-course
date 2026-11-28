# Lesson 2.1 · What counts as AI: the accepted definitions

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Definitions and legal facts checked 27 November 2026.*

**Why the definition matters.** A law's duties reach only the systems its definition catches, so every system meets
two gates: **1. Is it an AI system?** (the definition decides; if not, this law stops, though privacy and other laws
still apply) → **2. Which risk tier?** (the tier decides the duties; the European Commission notes that most AI
systems fall under none of the EU AI Act's prohibitions, high-risk rules or transparency duties). A company policy
works the same way: its definition decides what goes on the AI inventory and gets reviewed.

## The four definitions, aligned (paraphrased; as of November 2026)

| Part of the definition | OECD (2019, updated 2023) | EU AI Act, Art. 3(1) | ISO/IEC 22989:2022 | NIST AI RMF 1.0 (2023) |
|---|---|---|---|---|
| Machine-based system | Yes | Yes | Yes ("engineered system") | Yes ("engineered or machine-based") |
| Objectives | Explicit or implicit | Explicit or implicit | Set by people | A given set |
| Infers how to produce outputs | Yes | Yes | Not stated: "generates" outputs | Not stated: "generates" outputs |
| Content named among the outputs | Yes | Yes | Yes | No (predictions, recommendations, decisions) |
| Autonomy | Varies between systems | Required to some degree | Not in the definition | Varying levels |
| Adapts after deployment | Varies between systems | Optional ("may") | Not in the definition | Not in the definition |

The skeleton is shared: a machine, objectives, outputs. The EU follows the OECD's 2023 wording almost word for word;
NIST adapted the OECD's older (2019) wording and ISO's. For the law, the element that decides is the **capability to
infer**.

**The line.** In: systems that learn patterns from data (machine learning) or reason over knowledge that people
encoded (logic- and knowledge-based systems, such as an expert system for diagnosis). Out: systems built only on rules
that people defined in full and that run automatically; basic data processing (a spreadsheet formula, a database
filter, descriptive statistics); simple averages used as forecasts. Acting without a person (autonomy) does not by
itself make a system AI. The guidelines also place some systems that only apply or approximate established
mathematical or statistical methods outside the definition; they are not binding, so where a simple statistical model
sits is not settled.

**Larkfield Financial (fictional), inventory in Month 2.** In: credit model (trained on repayment history), hiring
screener (ranking model trained on past hiring), identity check (neural network), customer assistant (generates
answers with a general-purpose model). Out: affordability calculator (fixed spreadsheet formula), fraud rules engine
(if-then rules written by analysts), kept on the inventory as "reviewed, out of scope" and re-checked if it ever
starts to learn.

## Key terms

- **AI system:** a machine-based system that, for explicit or implicit objectives, infers from the input it receives
  how to generate outputs such as predictions, content, recommendations or decisions that can influence physical or
  virtual environments; systems differ in how autonomous and how adaptive they are.
- **Capability to infer:** working out how to produce outputs, either by learning from data or by reasoning over
  knowledge that people encoded, rather than only carrying out steps that people wrote out in full.
- **Basic data processing:** in the Commission's guidelines on the AI Act's definition, software that follows fixed
  instructions written by people, such as sorting, filtering or calculating with a formula, without learning,
  reasoning or modeling; it falls outside the definition of an AI system.

**The trap.** Wrong options lean on three mix-ups: autonomy taken for inference ("it decides on its own, so it is
AI"); adaptiveness treated as required (the EU text says a system *may* adapt); and the risk tier asked before the
definition (a tier exists only for an AI system).

## The question from the lesson

Larkfield Financial's AI inventory lists a fraud rules engine. Fraud analysts write if-then rules, and the engine applies them
to every transaction on its banking platform, blocking any transaction that matches a rule. Nobody reviews each block
before it happens, and the engine has never been trained on data. Which classification is MOST accurate under the EU
AI Act?

- A. An AI system, because it blocks transactions automatically with no person reviewing each block
- B. Not an AI system, because it only executes rules that analysts wrote and infers nothing
- C. An AI system of minimal risk, because fraud checks on transactions are not a listed high-risk use
- D. Not an AI system, because the Act covers only systems that keep learning after deployment

**B is correct.** The capability to infer is the element the EU definition cannot do without. A system that only
executes rules written in full by people neither learns from data nor reasons over encoded knowledge, so the Act's
recital 12 and the Commission's guidelines place it outside the definition.
**A:** acting without a person is autonomy, and autonomy alone is not enough; a system that only executes rules
people wrote stays outside however independently it runs.
**C:** a risk tier applies only to systems that are AI systems in the first place; this skips the first gate.
**D:** right label, wrong reason. Adapting after deployment is optional ("may"); a model trained once and then frozen
can still be an AI system. The engine is out because it infers nothing.

## Pause and answer

A hospital group's new AI policy applies to "any system that learns from data." Its diagnosis support tool suggests
likely conditions by reasoning over a knowledge base of rules that specialist doctors encoded; it was never trained on
patient records. The tool is used in the group's clinics in the EU. What is the MOST significant consequence of the
policy's definition?

- A. The tool falls outside the policy, yet the EU AI Act likely treats it as an AI system
- B. The tool falls inside the policy, because applying encoded rules is a form of learning from data
- C. The tool would become an AI system under the EU AI Act only once it adapts after deployment
- D. The policy's wording has no effect, because the EU AI Act alone decides which systems are governed

**A is correct.** The EU AI Act counts logic- and knowledge-based approaches that infer from encoded knowledge as AI
techniques, and the Commission's guidelines name expert systems for medical diagnosis as an example. A policy limited
to learning systems leaves the tool off the inventory and outside every control the policy sets.
**B:** reasoning over encoded rules is inference, but it is not learning from data, so under the policy's own wording
the tool is outside: that is the gap.
**C:** adaptiveness is optional in the definition; a tool that reasons over encoded knowledge can be an AI system from
its first day in use.
**D:** the law sets legal duties, but the organization's policy decides what enters its inventory, assessments and
approvals; a narrow internal definition can leave a regulated system without internal governance.

## Primary sources (read the originals; nothing is copied here)

- OECD Recommendation on Artificial Intelligence (OECD/LEGAL/0449), definition in Section I:
  https://legalinstruments.oecd.org/en/instruments/OECD-LEGAL-0449 · OECD AI Principles page: https://oecd.ai/en/ai-principles
- OECD, *Explanatory memorandum on the updated OECD definition of an AI system* (March 2024): https://doi.org/10.1787/623da898-en
- Regulation (EU) 2024/1689 (EU AI Act), Article 3(1) and recital 12: http://data.europa.eu/eli/reg/2024/1689/oj
- European Commission, *Guidelines on the definition of an artificial intelligence system* (non-binding; final
  version C(2025) 5053, July 2025): https://ai-act-service-desk.ec.europa.eu/en
- ISO/IEC 22989:2022, *Artificial intelligence concepts and terminology*, catalogue page: https://www.iso.org/standard/74296.html
- NIST AI 100-1, *AI Risk Management Framework 1.0* (January 2023): https://www.nist.gov/itl/ai-risk-management-framework
  (NIST has announced a revision; as of November 2026 no draft is published, so 1.0 is current.)

*Indicator I.A.1 · Indicator numbers are this course's.*
