# Lesson 12.8 · Vendor and licensing agreements: the terms that matter

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 28 November 2026.*

**Where we are.** The Decide stage, in the deployer's seat, in Month 5 of Larkfield's story. The committee has
approved the customer assistant (lesson 12.2), its model is chosen (12.3), where it runs and how it is built are
settled (12.4, 12.5), and the deployer's impact assessment is under way (12.7). Before the pilot, the vendor's contract
must be signed. Lesson 3.9 placed the contract on a vendor's path from request to renewal; this lesson opens it clause
by clause. Running the system and leaving it in practice are taught in Section 13.

**The idea.** A vendor owes you only what it signs. Your assessment tells you what you need from the vendor; the
contract is where that need becomes the vendor's duty. Read every clause with two questions: what does it let the
vendor do, and what do we need that it does not give?

## The eight terms, marked up

The draft below is Aldermoor's (fictional) for Larkfield's customer assistant, which runs on Aldermoor 5 by API with
retrieval from Larkfield's own approved documents.

| Clause | The vendor's draft said | Why it matters | What to ask for |
|---|---|---|---|
| **1. Use of your data** | No training on customer data; prompts kept 30 days for abuse monitoring, in the customer's region; sub-processors listed on a web page | Many vendors' standard terms allow training on your prompts unless you opt out. A vendor that sets its own purposes for your data stops acting only on your instructions. Sub-processors handle your data too | Training, retention and location fixed in the contract; notice before any new sub-processor, with a right to object (GDPR Art. 28(2)); the processor terms of Art. 28(3) (lesson 4.4) |
| **2. Intellectual property** | The customer keeps its inputs and gets the outputs; an output indemnity that excludes outputs combined with the customer's content | Copyright may protect no purely AI-generated answer (in the United States, as of November 2026, it covers only human authorship; lesson 5.1), so "owning" outputs is about who may use them. An exclusion for combined content would empty the cover, because retrieval builds every answer from Larkfield's documents. Many indemnities also drop fine-tuned or modified models | Cover for the system as it is actually built (retrieval included); if you fine-tune, cover for the fine-tuned model, and clarity on who may use the fine-tune |
| **3. Warranties** | Service and outputs "as is" | No vendor will promise every answer is right, so the deployer tests answers itself. But its impact assessment and its own duties rest on the vendor's documentation (a general-purpose model's provider must give downstream providers information on capabilities and limits, EU AI Act Art. 53(1)(b)) | A warranty that the service works as documented and that the documentation is accurate and kept current; a service level for availability, with credits |
| **4. Limitation of liability** | All liability capped at 12 months of fees | An indemnity under the same cap can be used up by one large claim | The indemnity, data protection and confidentiality breaches carved out of the cap |
| **5. Audit and information** | A security certificate on request; no audits | A certificate shows how the vendor ran its own security when it was checked; it shows nothing about your data or your system | Audits by you or an auditor you mandate, and the information you need to show compliance (GDPR Art. 28(3)(h)), including what your own assessments and duties need |
| **6. Incident notice** | Security incidents notified "promptly" | "Promptly" sets no time. As of November 2026, a controller must tell the supervisory authority about a personal data breach without undue delay and, where feasible, within 72 hours of becoming aware of it (unless it is unlikely to result in a risk to people), and a processor must tell the controller without undue delay (GDPR Art. 33(1), (2)) | A time limit (without undue delay, at most 72 hours), covering model failures as well as breaches, with the facts needed to act |
| **7. Changes** | The vendor may update the model and the terms at any time; 60 days' notice before retiring a model version | A changed model sends the deployer back to the Decide stage. A silent update means your tests and assessment describe a model you no longer use | Advance notice of material updates, a window to test them before customers see them, and the right to leave over a change you cannot accept; changes to the terms only with notice |
| **8. Exit** | Customer data deleted 30 days after termination | Complaints and investigations can arrive after you have left. A processor contract lets the controller choose return or deletion (GDPR Art. 28(3)(g)) | Return of data and the records you need (logs included) first, then deletion with a certificate, and transition help to move to another supplier, which is how lock-in is handled |

**Quick check.** Which clauses only pay after the harm lands? The indemnity and the liability cap: they move the
cost. Notice, testing and audits let you catch a problem before customers do.

## What Larkfield signed (Month 5, fictional)

- Aldermoor accepted Larkfield's asks with one change: audits run through an independent auditor that Larkfield
  mandates, once a year and after a serious incident, which the GDPR allows (an auditor mandated by the controller).
- The signed contract includes no training on Larkfield's data, prompts kept at most 30 days, an output indemnity, and
  incident notice within 72 hours (the terms other lessons have already named), plus the asks in the table above.
- **A reasoned choice.** Had Aldermoor refused one more ask, the higher cap is the one to give up before the test
  window: a cap pays after customers are hurt, while a test window can keep the harm from reaching them.
- **The cost of a missing term.** The identity check's vendor, Mirelle, had no change-notice term. In Month 8 its
  silent model swap reached customers before Larkfield knew, and the Month 10 renewal added notice, test access and a
  rollback right (lesson 3.9).

## Beyond the contract: where law writes the term

- **United States, Colorado.** SB 26-189 requires a developer of automated decision-making technology used in
  consequential decisions (such as employment or lending) to give each deployer notice of material updates within a
  reasonable time, for decisions made on or after 1 January 2027 (checked November 2026).
- **EU AI Act.** For a **high-risk** system, the provider and each third party supplying an AI system, model, tool or
  component used in it must agree in writing on the information, capabilities and technical access the provider needs
  to comply (Art. 25(4), as amended in 2026; it applies with the high-risk rules; lesson 3.9). Larkfield's assistant
  is not high-risk, so its contract carries these terms by choice.
- **NIST AI Risk Management Framework.** Policies and procedures for risks from third parties, including infringement
  of others' intellectual property (GOVERN 6.1), and contingency processes for failures or incidents in third-party
  data or AI systems deemed high-risk (GOVERN 6.2).
- **EU financial-sector and data law (context for Larkfield; not exam content).** Larkfield's bank and insurer are
  financial entities under DORA, the Digital Operational Resilience Act (applying since 17 January 2025). They stay
  fully responsible for what they outsource, and every contract for ICT services must state at least where the
  services run and data is processed (with advance notice of a change), how data is accessed, recovered and returned
  when the contract ends, the provider's help in an ICT incident, cooperation with the supervisors and termination
  rights; contracts for services that support a critical or important function add unrestricted audit rights and exit
  strategies with a transition period. The EU Data Act's switching rules (applying since 12 September 2025) give
  customers of cloud computing services switching and exit terms by law; whether a model offered only through an API
  is such a service is not settled. Both checked November 2026.

## Five traps

1. **A vendor that trains on your data by default**, unless you opt out in a setting it controls.
2. **An indemnity that excludes fine-tuned or modified models** (or outputs combined with your own material), so the
   system you actually built is not covered.
3. **No audit, because a certificate exists.** A certificate describes the vendor's own security at one point in
   time; it gives you no right to check your data or your system.
4. **Silent model updates.** Without change notice and a test window, the first sign of a changed model is harm in
   use.
5. **An exit that returns your data but not the logs** an investigation or a late complaint needs.

## Key terms

- **Indemnification:** a contract term under which one party agrees to cover the other's losses from specified
  claims, such as intellectual property infringement.
- **Output indemnity:** a contract term in which the vendor of an AI system or model agrees to bear the cost of
  third-party claims that its outputs infringe intellectual property, usually within conditions and limits; it pays
  after a claim and does not prevent infringement.
- **Warranty:** a contractual promise that a product or service meets stated conditions, such as working as its
  documentation describes, with a remedy for the buyer if it does not.
- **Limitation of liability:** a contract clause that caps what one party must pay the other for losses, usually with
  listed exceptions (carve-outs) that stay outside the cap.
- **Audit right:** a customer's contractual right to check, itself or through an auditor it mandates, that a vendor
  keeps its terms.
- **Service level:** a measurable standard a vendor commits to for its service, such as availability, usually with
  credits or other remedies when it is missed.
- **Change notice:** a contract term requiring a vendor to tell the customer in advance about changes to its product,
  model, service or terms, so the customer can assess, test or leave before the change applies.
- **Exit assistance** (transition assistance): help a vendor gives at the end of a contract so the customer can move
  to another supplier or bring the service in house, including return of data and records in a usable form.
- **Data processing agreement:** the contract, or part of a contract, that binds a processor to a controller with the
  terms data protection law requires, such as the list in GDPR Art. 28(3).

## Questions (original exam-style questions written for this course)

### 1. A case to start

An online retailer in Italy will answer customer chats with a vendor's generative model. The chats carry names,
addresses and order histories. The vendor's standard terms let it use prompts to train its models unless the retailer
opts out, and offer its security certificate in place of audits. The retailer's buyer says the certificate is enough
and the terms can be signed as they stand. Which response to the terms is BEST?

- A. Sign the terms as they stand, since the certificate shows the data is protected
- B. Put a ban on training in the contract, and add audit and information rights
- C. Opt out of training in the vendor's settings, and sign the terms as they stand
- D. Raise the liability cap, so the vendor pays if customer data is misused

**Key: B.**

- A (wrong): blind reliance on a certificate. It describes how the vendor runs its own security at the time it was
  assessed; it says nothing about whether prompts are used for training and gives the retailer no right to check.
  Under GDPR Art. 28(3)(h), a processor must allow for and contribute to audits by the controller or an auditor it
  mandates.
- B (right): training on customers' chats is a purpose the retailer never chose, so the ban belongs in the binding
  contract, and GDPR Art. 28(3)(a) and (h) require processing only on documented instructions and audits by the
  controller or its auditor. The term turns what the assessment needs into duties the retailer can check.
- C (wrong): the tempting option. An opt-out in a settings page the vendor controls is weaker than a contract term:
  the setting can change with the vendor's terms, and signing the terms as they stand still leaves the retailer with
  no audit or information rights to check what happens to the chats.
- D (wrong): a higher cap only changes how much the vendor pays after customer data has been misused. It prevents
  nothing and leaves training on the chats allowed. Liability terms matter, but they come after the terms that stop
  the harm.

### 2. Pause and answer

An engineering firm in Austria fine-tunes a vendor's general-purpose model on its own product manuals so that it
drafts product guides for customers. The vendor's output indemnity covers only outputs of the model's weights exactly
as the vendor delivered them. The firm's legal team tells the product owner that the firm is covered against copyright
claims about the guides. Which statement BEST describes the firm's position?

- A. It is covered, since the vendor still owns and supplies the model underneath
- B. It needs no cover, since guides drafted by a model are not protected by copyright
- C. It has no cover for these guides, so it negotiates cover or carries the risk
- D. It is covered as long as a person reviews every guide before it is published

**Key: C.**

- A (wrong): the tempting option. Who owns or supplies the base model does not decide the cover: the condition turns
  on the weights being as the vendor delivered them, and fine-tuning changes the weights. Relying on the indemnity's
  headline without reading its conditions is blind reliance.
- B (wrong): this confuses two questions. Whether text a model drafts is itself protected by copyright is open; whether
  it infringes someone else's work is not. Generated text can reproduce or closely imitate protected works, so claims
  about it are possible, which is why vendors offer output indemnities at all.
- C (right): fine-tuning trains the model further and changes its weights, so the guides do not come from the weights
  the vendor delivered and fall outside the cover. The firm either negotiates cover that extends to its fine-tuned
  model or manages the infringement risk itself, with controls such as review and filtering.
- D (wrong): human review is a good control that lowers the chance of publishing infringing text, but it does not
  bring back cover the contract excludes. The scope of an indemnity is set by its wording, not by the controls the
  customer runs.

### 3. Pause and answer

A university in Ohio is about to sign for a vendor's student help chatbot. The vendor's exit clause deletes all the
university's data, conversation logs included, 30 days after the contract ends. Complaints about wrong answers on fees
and deadlines sometimes reach the university months after the conversation. Which change to the exit clause is BEST?

- A. Return of the data and logs at the university's choice, then certified deletion
- B. Deletion within seven days instead of 30, so less data is held after the end
- C. Storage of all the data by the vendor for six years, in case a claim arrives
- D. A promise that the vendor will answer the university's questions about past chats

**Key: A.**

- A (right): an exit clause should let the customer take back what it needs before the vendor deletes it, here the
  conversation logs that a late complaint about a wrong answer must be checked against. Deletion with a certificate
  then ends the vendor's copy, so nothing is lost too early or kept by the vendor too long.
- B (wrong): faster deletion reduces what the vendor holds, but it destroys the logs even sooner, so a complaint that
  arrives months later could not be investigated. It treats the exit as a question of minimizing data only.
- C (wrong): keeping everything at the vendor for six years goes beyond what the university needs, leaves the records
  outside its control and keeps students' conversations exposed for longer. Once the data is returned, the university
  can keep what it needs under its own retention rules.
- D (wrong): a promise to answer questions later leaves the evidence in the vendor's hands, with nothing the
  university can enforce once the contract has ended. To investigate a complaint, the university needs the records
  themselves under its own control.

## Sources (links to the originals; nothing is copied)

- GDPR, Regulation (EU) 2016/679: Art. 28(2) and (3) (processors and their contract), Art. 33(1) and (2) (breach
  notification). https://eur-lex.europa.eu/eli/reg/2016/679/oj
- EU AI Act, Regulation (EU) 2024/1689: Art. 53(1)(b) (information for downstream providers); Art. 25(4) as amended by
  Regulation (EU) 2026/1744 (written agreements along a high-risk system's supply chain).
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj and https://eur-lex.europa.eu/eli/reg/2026/1744/oj
- DORA, Regulation (EU) 2022/2554: Arts. 28 and 30 (ICT third-party risk and key contract terms).
  https://eur-lex.europa.eu/eli/reg/2022/2554/oj
- EU Data Act, Regulation (EU) 2023/2854: Chapter VI, Arts. 23 and 25 (switching between data processing services).
  https://eur-lex.europa.eu/eli/reg/2023/2854/oj
- Colorado SB 26-189, session law (notice of material updates to deployers; decisions from 1 January 2027).
  https://leg.colorado.gov/bills/sb26-189
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1): GOVERN 1.7 (p. 23), GOVERN 6.1 and 6.2 (p. 24).
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's. This lesson covers IV.B.2.*
