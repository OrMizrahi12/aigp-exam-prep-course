# Lesson 3.9 · Third-party risk: procurement, supply chain, people, acceptable use

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** **Third-party risk** is what an organization takes on when AI comes from outside: a system, a model, data,
or people acting for it. The decision to use it stays with the organization, so the accountability does too, while the
vendor keeps the model and most of what you would need to check it. Three tools manage it, in this order:

| Tool | What it does |
|---|---|
| **Policy** | Says what must happen and who decides |
| **Assessment** | Finds the risk in this vendor and this use |
| **Contract term** | Makes the vendor deliver what the assessment needs |

## A vendor's path, request to renewal

The three tools line up along a path, with a control at each step. Larkfield Financial (fictional) took its hiring
screener down the whole path, from Month 3 to Month 18.

| Step | Control | Larkfield's hiring screener |
|---|---|---|
| 1 · Request | Policy: every AI tool, model or feature goes through intake, even a free one | Month 2: the inventory found HR trying the screener on click-through terms, a trial nobody had approved. Month 3: the trial is paused and the new third-party AI standard sends it through intake |
| 2 · Due diligence | Assessment: an AI vendor questionnaire before signing (training and data use, testing by group, documents, the vendor's own suppliers, notice of changes and incidents) | Month 4: Sievewell offers bias results on pooled client data only, and no audit right; each gap goes to the contract |
| 3 · Contract | Contract terms on top of the standard license | Month 5: a right to audit, cooperation with an independent bias audit, 30 days' notice of model changes, limits on how recruiters' feedback trains the model. Procurement wanted the standard software terms; the General Counsel wanted AI terms |
| 4 · Onboard | Policy: notices, training, rules of use | Workers' representatives informed, candidates notified, the 14 recruiters trained on what the score can't see; before New York City roles, an independent bias audit |
| 5 · Monitor | Assessment: your own checks; every change notice logged | Larkfield checks the screener's scores by group every quarter; the vendor's model sits upstream of every ranking |
| 6 · Renew or exit | Assessment first, then new terms or a clean exit | Larkfield's own checks found unfair scores, so in Month 18 it left, with Sievewell's deletion certificate and its own records kept |

**Why AI terms on top of a standard license?** A standard software license assumes the product stays the same. A model
can change under you with an update nobody at your organization made, so the contract has to say who tells whom, and
when, and what you may test.

**The supply chain runs further up.** A vendor has suppliers of its own (models, cloud, data), and a change anywhere up
there reaches you.

**The law, as of November 2026.**
- EU AI Act (Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744), Art. 25(4): the provider of a
  high-risk AI system and a third party that supplies an AI system, an AI model, tools, services, components or processes
  used in it must agree in writing on the information, capabilities, technical access and other help the provider needs
  to comply. Free and open-source suppliers are exempt, except for general-purpose AI models. It applies with the
  high-risk rules: for Annex III uses such as hiring tools and credit scoring from 2 December 2027 (older material says
  2 August 2026). Larkfield's story is set after that date.
- New York City, Local Law 144 (enforced since 5 July 2023): an employer or employment agency may use an automated
  employment decision tool only after an independent bias audit within the year before use, with the results published
  and candidates notified at least 10 business days ahead. The duty sits with the employer, whoever built the tool.
- EU AI Act, Art. 4 (wording since 27 July 2026): providers and deployers take measures to support the AI literacy of
  their staff and of other people operating AI systems on their behalf, contractors included.
- NIST AI Risk Management Framework 1.0: GOVERN 6.1 asks for policies and procedures that address AI risks from third
  parties, including infringement of intellectual property or other rights; GOVERN 6.2 for contingency processes for
  failures or incidents in high-risk third-party data or AI systems; MANAGE 3.1 for regular monitoring of third-party
  risks, with controls applied and documented.

## Four risks, three tools each

| Risk | Policy | Assessment | Contract term |
|---|---|---|---|
| **Procurement**: AI slips in through a gap in buying | Every AI tool, trial or feature goes to intake, whatever it costs | Vendor due diligence | Use of your data, audit and testing rights |
| **Supply chain**: change upstream | Vendors name their own suppliers | Reassess on any upstream change | Notice of model changes and incidents |
| **People**: HR's AI tools and contractors acting for you | Contractors follow your AI rules | Independent bias audit of tools that judge applicants or staff | The vendor cooperates with audits; contractors are bound to your rules |
| **Acceptable use**: every public chat tool is a vendor nobody signed | The acceptable use policy | Each tool assessed before it joins the approved list | Business terms that keep what staff type out of training |

**Larkfield's acceptable use policy (Month 3).** Larkfield learned the risk in Month 1, when a contact center agent
pasted a customer's name and arrears into a public AI chat tool. Its policy covers staff and contractors; allows approved
tools on work accounts only; keeps customer, staff and confidential data out of public tools; has a person check every
output before use, and that person stays accountable; reports mistakes and near misses; and requires training.

## The exam angle and the trap

Questions on this indicator hand you AI that arrived through a side door (free, by a click, or switched on inside
software the organization already licenses), then offer controls that look strict.

| Wrong pull | Why it fails |
|---|---|
| A control keyed to money (a lower spending threshold) | A free tool or trial never reaches any threshold |
| A control for one vendor (a written promise, after the fact) | Fixes nothing for the next tool and relies on the vendor's word |
| Awareness alone | Creates no gate before use |
| Trusting the vendor's assurance | Blind reliance: it never tells you when a change lands |

The keyed answer puts a gate on the AI itself, assesses before use, writes what the assessment needs into the contract,
and, where the contract has a gap, covers it with your own monitoring until the terms can change.

## Key terms

- **Third-party risk:** the risk an organization takes on when AI systems, models, data, components or services come
  from outside it, or when people outside it act on its behalf, while the accountability for using them stays with the
  organization.
- **Vendor due diligence:** the assessment of a vendor and its AI product before a contract is signed, and again before it
  is renewed: what the product does, how it was trained and tested, what it does with your data, its security, its
  regulatory status, its own suppliers, and how it gives notice of changes and incidents.
- **Acceptable use policy:** a policy that tells employees and other users which AI tools and uses are allowed, which
  are not, and on what conditions.

## The question from the lesson

**Question 1.** A city's public transport authority sends every purchase above EUR 10,000 through procurement, where
legal and security staff review it. Its marketing team signs up for a free AI tool that drafts and translates passenger
notices, accepting click-through terms that let the vendor keep uploaded text to train its models. The governance team
learns of the tool three months later. Which policy change would BEST have prevented this?

- A. Lower the procurement threshold so that purchases over EUR 1,000 are also reviewed
- B. Send every AI tool, free or paid, through intake and vendor review before use
- C. Give the marketing team awareness training on the risks of public AI tools
- D. Require each AI vendor to confirm in writing that it will delete uploaded text

**Answer: B.** Correct. AI reaches an organization free, by a click or inside existing software, so the trigger for
review has to be the AI, whatever it costs. Intake decides whether the use goes ahead, and vendor due diligence checks
the terms, including what the vendor keeps and trains on, before anyone uses the tool.
- **A:** Lowering the threshold tempts because the policy that failed was keyed to money, but the new one is still keyed
  to money. Free tools, trials and AI features switched on inside software already owned cost nothing, so they never
  reach any threshold, however low.
- **C:** Awareness training helps people recognize the risk, but it creates no gate: nothing in it stops a team from
  accepting a vendor's terms, and nobody with authority assesses the tool before use.
- **D:** Getting a written deletion promise is a contract term for one vendor, obtained after the tool is already in
  use. It fixes nothing for the next free tool, and it relies on the vendor's word instead of an assessment.

## Pause and answer

**Question 2.** In Month 4, a questionnaire sent to Mirelle Identity, the vendor of Larkfield Financial's face-match
identity check, shows that its contract gives no notice of model changes. In Month 5, Mirelle refuses to amend the
contract before it renews in Month 10. The check handles about 400,000 sign-ups a year, and failed checks go to
Larkfield's review team. Which control BEST manages this gap until renewal?

- A. Track the check's failure rates by customer group and escalate unexplained shifts
- B. Rely on Mirelle's written statement that it tests every model update before release
- C. End the contract at once and move every sign-up check to video calls with agents
- D. Ask Mirelle's other customers to report problems they see after updates

**Answer: A.** Correct. When the contract cannot make the vendor warn you, your own monitoring has to detect an upstream
change. Tracking failure rates by group catches a silent model swap and its uneven effect, and escalation brings it to
the people who can act. Larkfield's monitoring caught such a swap in Month 8, on day 9, and the renewal in Month 10
added change notice, test access and a rollback right.
- **B:** Relying on the vendor's statement tempts because it costs nothing, but it is blind reliance: the statement does
  not tell Larkfield when a change happens or how it affects Larkfield's customers.
- **C:** Ending the contract at once is an extreme response to a gap that has caused no harm yet. It drops a working
  control for 400,000 sign-ups a year, when monitoring can cover the gap until renewal.
- **D:** Other customers have no duty to tell Larkfield anything, they use the system on different people, and their
  reports would come late and by chance. It hands Larkfield's detection to third parties.

## One more to try

**Question 3.** A software company hires contractors through a staffing agency to answer customer support tickets. The
contractors will use the company's approved AI drafting tool and will see customer account data. The company already
has an acceptable use policy and AI training for its own staff. Which term in the contract with the agency BEST manages
the risk the contractors bring?

- A. The agency must carry insurance that covers the losses caused by any of its contractors
- B. Contractors must sign the agency's own code of conduct before their first shift
- C. The agency's managers decide which AI tools its contractors may use on the job
- D. Contractors must follow the company's acceptable use policy and take its AI training

**Answer: D.** Correct. Contractors act for the company, so the company's rules must reach them: the contract binds them
to its acceptable use policy and its AI training. As of November 2026, the EU AI Act also asks providers and deployers to
support the AI literacy of others operating AI on their behalf (Art. 4).
- **A:** Insurance moves the cost of a loss to someone else after it happens. It does nothing to make contractors handle
  customer data or the AI tool the way the company's own rules require.
- **B:** The agency's code of conduct is written for every client and says nothing about this company's AI tools, its
  customer data or its rules for using them.
- **C:** Letting the agency's managers choose the tools takes the decision away from the company, whose name and
  customers are at stake, and bypasses its own assessment of which tools are approved.

## Primary sources

- EU AI Act, Regulation (EU) 2024/1689, Art. 4, Art. 25(4) and Art. 113(c), https://eur-lex.europa.eu/eli/reg/2024/1689/oj ;
  as amended by Regulation (EU) 2026/1744, http://data.europa.eu/eli/reg/2026/1744/oj
- New York City, Automated Employment Decision Tools (Local Law 144 of 2021), Department of Consumer and Worker
  Protection, https://www.nyc.gov/site/dca/about/automated-employment-decision-tools.page
- NIST AI 100-1, AI Risk Management Framework 1.0 (January 2023), Table 1, GOVERN 6.1 and 6.2 (p. 24); Table 4, MANAGE
  3.1 and 3.2 (p. 32), https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
- ISO/IEC 42001:2023 (paid standard): its Annex A has a control objective for third-party and customer relationships
  (A.10), as ISO describes the standard, https://www.iso.org/standard/42001

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
