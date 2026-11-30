# Lesson 3.8 · Updating the policies you already have

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Policies written before AI still apply to it, because AI runs on the same personal data, systems and
contracts. What they lack are the questions AI adds. So the work is to **evaluate, then update**: put each existing
policy beside what AI changes (a **gap analysis**), with the person who owns and enforces it, then write each new rule
into that policy. The organization's AI policy points to them and repeats none of their rules, because two copies of
one rule drift apart.

The review follows the course's order: **assess** the gap, **involve** the owner, **document** the change, **then act**
(publish it and train the people the policy binds).

## Four policies, marked up

Larkfield Financial (fictional) updated four existing policies for AI in Month 3. Most clauses stayed as they were;
these are the lines AI changed.

| Policy (owner) | What AI changes | Larkfield's markup |
|---|---|---|
| **Privacy** (data protection officer) | New personal data and new ways to disclose it | A public AI tool counts as a third party, so personal data stays out of it (after a contact center agent pasted a customer's name and arrears into one in Month 1) · training a model on personal data is a new use, checked first · requests to access or erase data reach prompts, chat logs and sometimes the model, because a model can memorize what it learned · new clause: what a model infers about a person is personal data |
| **Information security** (CISO) | New assets and new attacks | Models, training sets, prompts and logs join the asset list · threat models add attacks only AI invites: data poisoning, copying a model through repeated queries, prompt injection · testing before go-live also attacks the model's behavior |
| **Data governance** (CTO) | New data sets to own and trace | Training, validation and test sets and model scores each get an owner and a class · lineage runs from the source, through the training set, to the model version that used it · for buying new data, the policy points to the data acquisition standard (lesson 3.6) |
| **Intellectual property** (General Counsel) | Both ends: what goes in, what comes out | Licenses must cover training and the documents an assistant looks up · confidential material never goes into public AI tools · work Larkfield wants to own gets recorded human creative work · model vendors are asked for an output indemnity |

The same incident in Month 1 also started a staff acceptable-use policy (lesson 3.9).

**The law, as of November 2026.**
- EU AI Act (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744), Art. 15(5): high-risk AI systems must
  resist attempts to alter their use, outputs or performance, with measures against data poisoning, model poisoning,
  adversarial examples (model evasion), confidentiality attacks and model flaws. For Annex III uses such as credit
  scoring this applies from 2 December 2027 (older material says 2 August 2026).
- United States: NIST AI 100-2 E2025 (March 2025) is a taxonomy of attacks on machine learning and their mitigations,
  for security teams.
- United States: the Copyright Office's report on copyrightability (Part 2, January 2025) concludes that copyright does
  not extend to purely AI-generated material; *Thaler v. Perlmutter* held that the Copyright Act requires human
  authorship, and the Supreme Court denied review on 2 March 2026.

## The exam angle and the trap

Questions on this indicator give you a new AI use and policies written before it. The wrong options pull two ways:

| Wrong pull | Why it fails |
|---|---|
| Write a separate AI rulebook that replaces parts of the old policies | Two copies of a rule drift apart, the owners lose track of which binds, and it is written before anyone has assessed |
| Declare the old policies good enough ("they now cover AI too") | Changes the scope on paper and finds none of the gaps |
| Fix one visible item first (a notice, a ban) | Acts before the gaps are known |

The keyed answer evaluates what exists, with each policy's owner, then updates it.

## Key terms

- **Gap analysis:** a structured comparison of what an existing policy, process or control covers with what a new
  technology, risk or legal requirement now demands, made to find what must be added or changed.
- **Prompt injection:** an attack in which instructions hidden in input or retrieved content make a generative model
  ignore its intended instructions or take unintended actions.
- **Data lineage:** the record of data's path through a system: where it moved, how it was transformed and combined,
  and which models and outputs used it.
- **Memorization:** a model storing specific training examples and reproducing them in its outputs, which can expose
  personal or copyrighted data.
- **Data governance:** the policies, roles and controls that ensure data is lawfully obtained, of suitable quality, fit
  for its purpose, documented and protected throughout its use.

## The question from the lesson

**Question 1.** A regional water utility has privacy, information security and records management policies, all
approved years before it used any AI. Its customer service team now wants a generative AI assistant to draft replies to
customer complaints, and the IT team has already chosen a vendor. The board asks the head of governance to make sure the
utility's policies are ready for it. What should the head of governance do FIRST?

- A. Write a standalone AI policy that replaces the AI-related parts of the old policies
- B. Review each existing policy with its owner to find the gaps this AI use creates
- C. Add a clause to each policy stating that it also applies to AI systems from now on
- D. Update the customer privacy notice to say that replies may be drafted with AI

**Answer: B.** Correct. Existing policies still apply to AI, because it runs on the same personal data, systems and
contracts; what they lack are the questions AI adds. Reviewing each policy with the person who owns and enforces it is
the gap analysis every later update depends on: assess and involve first, then document and act.
- **A:** Writing a standalone AI policy feels thorough, but it sets up a second rulebook beside policies that already
  govern the same data, systems and contracts, so the two drift apart and owners lose track of which rule binds. It also
  writes rules before anyone has assessed what this AI use changes, which the FIRST qualifier rules out.
- **C:** Declaring in a clause that every policy now covers AI changes the scope on paper but finds none of the gaps:
  nothing says how prompts, model outputs, vendor terms or AI-specific attacks are handled. It acts before assessing and
  treats AI as ordinary software.
- **D:** Telling customers that replies may be drafted with AI may well be needed later, but it is one visible step in
  one policy, taken before anyone knows what the assistant changes across privacy, security, records and contracts.

## Pause and answer

**Question 2.** In Month 3, Greg Wilk, Larkfield Financial's chief information security officer, reviews the
information security policy for AI. The policy lists systems, databases and customer records as assets, requires a
threat model and a penetration test for every new system, and grants access on least privilege. The credit model scores
every loan application made online. Which addition BEST reflects what AI changes in this policy?

- A. Ban staff from using AI tools on any device that can reach the scoring servers
- B. Limit access to the credit model's servers to the data science team alone
- C. Ask the cloud provider to confirm that its data centers meet the security policy
- D. List models and training data as assets and test them against AI-specific attacks

**Answer: D.** Correct. AI adds assets the policy never listed, the models and their training data, and attacks only AI
invites: data poisoning, model extraction through repeated queries, adversarial inputs and prompt injection. The update
lists those assets and tests them against those attacks before release, alongside the penetration test the policy
already requires.
- **A:** Keeping staff from putting data into AI tools matters, but that is workforce use, governed by an acceptable-use
  policy. It does nothing for the credit model itself, which can be attacked through the applications it scores.
- **B:** Narrowing server access is ordinary least privilege, which the policy already requires. The attacks that target
  a model, such as copying it through repeated applications or gaming its inputs, arrive through the online
  application, past any lock on the servers.
- **C:** Relying on a supplier's confirmation means trusting someone else's word about its data centers. It names no
  AI-specific attack, so the gap that AI opens in the policy stays open.

## Primary sources

- EU AI Act, Regulation (EU) 2024/1689, Art. 15 and Art. 113(c), https://eur-lex.europa.eu/eli/reg/2024/1689/oj ; as
  amended by Regulation (EU) 2026/1744, http://data.europa.eu/eli/reg/2026/1744/oj
- NIST AI 100-2 E2025, Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations,
  https://csrc.nist.gov/pubs/ai/100/2/e2025/final
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Table 1, GOVERN 1.2 (p. 22): trustworthy
  characteristics built into an organization's policies, https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- US Copyright Office, Copyright and Artificial Intelligence, Part 2: Copyrightability (29 January 2025),
  https://www.copyright.gov/ai/
- *Thaler v. Perlmutter*, No. 25-449, Supreme Court docket (petition denied 2 March 2026),
  https://www.supremecourt.gov/docket/docketfiles/html/public/25-449.html

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
