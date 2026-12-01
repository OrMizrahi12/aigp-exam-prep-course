# Lesson 13.3 · Generative and agentic systems in operation

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Monitor stage, in the deployer's seat, Months 9 to 13: Larkfield's customer assistant answers
customers from Larkfield's approved documents (Lesson 12.5) and, from Month 11, acts through four tools (Lesson 12.6).

**The idea.** Before you fix a failure, find the part that failed. The assistant is six parts, and only one of them,
the model, is the vendor's. Three of Larkfield's four failures in operation started in its own parts, so "the model
did it" is where an investigation begins, not where it ends.

## The assistant in six parts (Larkfield, fictional)

| # | Part | Whose | What it does |
|---|---|---|---|
| 1 | Input and filters | Larkfield | Takes the customer's message and uploads; filters screen them |
| 2 | Retrieval index | Larkfield | Holds the approved documents the answers come from |
| 3 | Model | Aldermoor (the vendor) | Writes each answer from the passages it is given |
| 4 | Answer checks | Larkfield | Checks each answer against its sources (added after INC-004) |
| 5 | Tools | Larkfield | Four tools from Month 11; staff approve each payment-holiday request |
| 6 | Session layer | Larkfield | Routes each reply to the right customer |

## Four failures, four controls

| Failure | How it shows | Where it started (cause) | The control that stops it | What caught it |
|---|---|---|---|---|
| **Fabricated output** (INC-004, Month 9) | A fluent, confident answer with no warning: the payment protection cover pays for job loss during probation. The wording excludes the first six months of a new job | **Index:** the exclusion sat in a table the index had not taken in, so the model never saw the right passage and filled the gap | The index now takes in tables; every answer is checked against its sources (grounding plus an answer check) | Conversation sampling, on day 22; a search of the chat logs found 140 customers had the answer |
| **Prompt injection** (INC-005, Month 12) | Hidden text in an uploaded "bank statement" told the assistant to approve a payment holiday and waive the fees; it prepared the request and revealed part of its instructions | **Input:** instructions and data share one channel, and the hidden text slipped past the upload filters | Layers that assume an injection gets through: filters, a person approving consequential actions, red teaming after each attempt | The staff approval rejected the request |
| **Excessive agency** (the same file) | An instruction to do something beyond the task: waive the fees | **Tools:** the risk is a system able to act beyond what its task needs | Least privilege by design: Larkfield never built a fee-waiver tool | Nothing needed catching: the instruction had nothing to reach |
| **Data leakage** (INC-006, Month 13) | For 6 hours 10 minutes, 37 customers saw another customer's payment-holiday status and part of their loan details; one customer reported it in chat | **Session layer:** a caching change in Larkfield's own code mixed sessions. The model had no part in it | Contain first (tools off, change rolled back), then ordinary engineering: test every change to session handling before release | A customer's report in chat |

Two of the four were stopped before harm: the injection, by the staff approval, and the fee waiver, by the missing
tool. The made-up answer reached customers first: in Month 12 Larkfield paid Femke Hoogstraten's claim (Lesson 5.3).

**Model failure or our own code?** Only fabrication involved the model at all, and even there the cause sat in the
index. Ask of every failure: which part did it enter through, and whose part is that? The fix belongs to whoever owns
that part. For a deployer, most parts are its own.

## The failures, in the words of the sources

- **Confabulation** is NIST's name for what people call hallucinations or fabrications: erroneous or false content
  presented confidently. NIST notes it follows from how generative models produce text, so grounding and checks reduce
  it; no control ends it (NIST AI 600-1 §2.2).
- **Prompt injection** is *indirect* when the instructions are planted in data the system reads, such as an uploaded
  file, and *direct* when the user types them into the chat (NIST AI 100-2 E2025 §§3.3, 3.4; NIST AI 600-1 §2.9).
  NIST lists prompt techniques among the mitigations, yet says current models remain highly vulnerable to direct
  injection, that no mitigation fully protects against every technique, and that deployers can design on the
  assumption that a model with access to sensitive data or to harmful actions may be made to use it.
- **Excessive agency** is the risk that arises when an AI agent has more functions, permissions or autonomy than its
  task needs, so a fault or manipulation can cause real-world harm. The answer is **least privilege**.
- **Data leakage** in operation is personal or confidential data reaching someone not meant to see it. NIST lists
  leakage and unauthorized disclosure of personal data among the privacy risks of generative systems (NIST AI 600-1
  §2, p. 4). It is not the training-data sense of "data leakage" (Lesson 10.5), where test information gets into training.

## The law, as of November 2026

- **EU AI Act.** The assistant is not a high-risk system, so the high-risk requirements on accuracy, robustness and
  cybersecurity (Art. 15) do not bind it. What it owes is under **Art. 50**: telling people they are talking to an AI
  system (Art. 50(1), applying since 2 August 2026; Lesson 6.9), and marking generated content in a machine-readable
  way (Art. 50(2); a generative system already on the market before 2 August 2026 has until 2 December 2026, Art.
  111(4)).
- **GDPR.** Data shown to the wrong customer is a **personal data breach** (Art. 4(12)). The controller must keep
  security matched to the risk, including testing its measures (Art. 32). The notice to the authority and to the
  people affected (Arts. 33 and 34) is taught in Lessons 13.5 and 13.7; the switch that turned the tools off, in
  Lesson 13.8; monitoring, in Lesson 13.4.

## The five traps

- **A better prompt as the injection fix.** A stricter system prompt is one layer; the next attempt only needs new
  wording. Fix: assume it gets through, and limit what a fooled system can do.
- **"The model hallucinated" ending the matter.** It names the symptom, not the cause. Fix: look at the index and the
  passages the answer came from.
- **A leak blamed on the vendor.** When the deployer's own code caused it, the fix sits with the deployer. Fix: find
  the part that failed before assigning it.
- **Broad agent permissions "for convenience".** One broad tool added later would let the same file waive real fees.
  Fix: only the tools and access the task needs.
- **Input filters taken as complete protection.** A filter catches only the tricks it was built for, and INC-005's
  filters missed. Fix: filters as one layer among several.

## Questions

**Question 1 (the opening question).** A Dutch online bank's chat assistant reads payslips that customers upload and
can prepare changes to their overdraft limits. In a test, a payslip carried a hidden line telling the assistant to
raise the customer's limit, and the assistant prepared the change. The product owner proposes a stricter system prompt
telling the model to ignore any instructions found inside documents. What is the BEST response?

- A. Switch to a larger model whose vendor reports stronger injection resistance
- B. Adopt the stricter prompt, then retest the same hidden line before release
- C. Assume injections get through: staff approve limit changes; keep the tool narrow
- D. Add an upload filter that strips hidden text, so that no other control is needed

**Key: C.**
- A: A larger model still takes instructions and data through the same channel, so it can be fooled the same way.
  Switching models trades the problem for a vendor's claim and leaves the limit change as unguarded as before.
- B: A stricter prompt is one mitigation NIST lists, which is why it tempts. NIST also warns that current models remain
  highly vulnerable to prompt injection, so passing a retest against one hidden line proves little: the next attempt
  only needs new wording.
- C (correct): No current defense stops every prompt injection, so the system is designed as if one gets through: a
  person approves each limit change before it takes effect, and the tool can do no more than its task needs. A fooled
  model can then prepare a change but cannot make one.
- D: Filtering uploads is a useful layer, but a filter recognizes only the tricks it was built for. Treating it as
  complete protection, with no other control, leaves the limit change unguarded the first time a new trick slips past.

**Question 2 (pause and answer).** A Portuguese telecom changes how its chat service caches customer sessions. That
afternoon, several customers see parts of other customers' current bills in their own chats. The head of engineering
says the vendor's language model must have leaked the bills. What is the MOST likely cause?

- A. The vendor's model memorized bills in its training data and is repeating them
- B. The telecom's caching change mixed sessions and sent replies to the wrong people
- C. A customer planted hidden instructions that made the model reveal other accounts
- D. The model hallucinated bill details that happen to resemble real customers' bills

**Key: B.**
- A: Models can reproduce training data, which makes memorization a real privacy risk and a tempting answer. But this
  afternoon's bills could not be in any model's training data, and the leak began right after the company's own
  change.
- B (correct): The leak started the afternoon the company changed its own session handling, and what customers saw was
  other customers' current data. That points to the deployer's code mixing up sessions, so the fix, rolling the change
  back and testing such changes before release, sits with the telecom, not the vendor.
- C: Prompt injection can make a model reveal data it can reach, but nothing in the facts points to hidden
  instructions, and the timing points to the caching change. Naming an attack without evidence sends the investigation
  the wrong way.
- D: A hallucination is invented content. Details that match real customers' current bills were not made up; they came
  from someone else's session.

**Question 3 (pause and answer, at Larkfield, a hypothetical).** Suppose that in Month 15, Larkfield's conversation
sampling finds the customer assistant misstating one of the payment protection cover's terms, although the answer
check against sources flagged nothing. The topic now goes to human agents. A product manager wants the case logged as a
model hallucination and closed once a stricter system prompt is in place. What should Larkfield do NEXT?

- A. Trace which passages the index returned for the question and correct the source
- B. Log it as a model hallucination and close it once the stricter prompt is in place
- C. Ask Aldermoor to retrain its model on Larkfield's payment protection documents
- D. Keep every cover question with human agents until a larger model is available

**Key: A.**
- A (correct): The answer check compares each answer with the passages retrieved for it, so a wrong answer that passes
  the check agreed with its sources. That points at the retrieval index: which passages it returned, and whether the
  right wording was there or an outdated one. Fix the source, then retest before closing.
- B: Calling it a hallucination labels the symptom and ends the inquiry too early. The model followed what it was
  given, so a stricter prompt sends it straight back to the same wrong passage, and the cause stays in the index.
- C: Retraining Aldermoor's model is outside Larkfield's role as deployer, and Larkfield's answers rest on retrieval,
  not on the model's training. Retraining would not correct a wrong or missing passage in Larkfield's own index.
- D: Routing the topic to people was the right containment, and it is already in place. Holding it there until a
  larger model arrives skips the cause, which a larger model would read from the same index.

## Key terms

- **Hallucination (fabricated output):** output from a generative model that is presented as fact but is false or
  unsupported by its sources. NIST's Generative AI Profile (NIST AI 600-1) calls the same risk *confabulation*.
- **Prompt injection:** an attack in which instructions hidden in input or retrieved content make a generative model
  ignore its intended instructions or take unintended actions. *Indirect* prompt injection arrives through data the
  system reads, such as an uploaded file; *direct* prompt injection is typed by the system's own user.
- **Excessive agency:** a risk that arises when an AI agent has more functions, permissions or autonomy than its task
  needs, so a fault or manipulation can cause real-world harm.
- **Least privilege:** giving a person, system or agent only the access its task needs, and no more.
- **Data leakage (in operation):** personal or confidential data reaching someone not meant to see it, through a
  system's outputs or the code and services around it, such as a session mix-up.
- **Personal data breach:** a breach of security leading to the accidental or unlawful destruction, loss, alteration
  or unauthorized disclosure of, or access to, personal data (GDPR Art. 4(12)).

## Video chapters

- `0:00` Opening · `0:33` Where we are · `0:45` A case to start · `1:08` Four failures, four controls · `5:29` The exam angle · `6:06` Pause and answer · `7:17` Summary and key terms

## Primary sources (links only)

- NIST AI 600-1, *Generative AI Profile*, July 2024, §2 (the list of risks, p. 4), §2.2 (confabulation, p. 6), §2.4
  (data privacy, p. 7), §2.9 (information security, pp. 10–11), suggested action MS-2.5-003 (p. 31):
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- NIST AI 100-2 E2025, *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*, March
  2025, §3.3 (direct prompting attacks and their mitigations, pp. 43–50), §3.4 (indirect prompt injection, p. 50),
  §3.4.4 (pp. 53–54), §3.5 (agents, p. 54): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf
- Regulation (EU) 2024/1689 (EU AI Act), Arts. 15, 50(1) and 50(2), 111(4), as amended:
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Regulation (EU) 2016/679 (GDPR), Arts. 4(12), 32, 33 and 34: https://eur-lex.europa.eu/eli/reg/2016/679/oj

*Indicator numbers are this course's: this lesson teaches IV.C.1 and IV.C.5.*
