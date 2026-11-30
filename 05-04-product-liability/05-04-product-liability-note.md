# Lesson 5.4 · Product liability: when an AI system is a defective product

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** **Product liability** is the legal responsibility of those who make or supply a product for harm caused
by a defect in it. Most of it is **strict liability**: the injured person proves the defect, the damage and the link
between them, and need not prove that anyone was careless. **Negligence** (a failure of reasonable care) is usually
claimed alongside it. When an AI system hurts someone, the question is whether it was defective, and who answers.

## One injury, three possible defects (the US frame)

Example: a robot lawn mower's camera model fails to stop for a person at dusk, and a neighbor's foot is cut.

| Kind of defect | Where it sits | The mower | In an AI system |
|---|---|---|---|
| **Manufacturing defect** | One unit departs from its intended design | A batch with crooked cameras | One deployment running the wrong model file or a corrupted build |
| **Design defect** | Every unit: the design itself is the problem, and a reasonable alternative design would have reduced the foreseeable risk | The model saw few people at dusk in training; a bump sensor would have cut the risk | Training data, guardrails, thresholds chosen for every copy |
| **Failure to warn** | Missing or inadequate instructions or warnings about the product's risks | The manual never mentions trouble at dusk | Undisclosed limits, missing instructions for use |

An update that pushes one flawed model to every unit creates a **design** defect: every copy shares it.

*Source of the frame:* Restatement (Third) of Torts: Products Liability §§ 1–2 (American Law Institute, 1998), adopted
in different ways by different states. **In the United States, whether software is a "product" is still unsettled**:
the Restatement (§ 19) treats products as tangible personal property. In *Garcia v. Character Technologies* (M.D. Fla.,
order of 21 May 2025, at the motion-to-dismiss stage) a federal court treated a chatbot app as a product for claims
about defects in its design, but not for the ideas and words it produced. A federal bill, the AI LEAD Act (S. 2937),
would treat AI systems as products; as of November 2026 it has been in committee since September 2025.

## Europe's new rules: the revised Product Liability Directive

Directive (EU) 2024/2853, as of November 2026:

| Rule | What it says | Where |
|---|---|---|
| **When** | In force 8 December 2024. Applies to products placed on the market or put into service **after 9 December 2026**; national laws due the same day. The old Directive 85/374/EEC still covers earlier products | Arts. 2(1), 21, 22, 23 |
| **Software is a product** | Software, AI systems included, is a product however it is supplied (installed, in the cloud, as a service); AI system providers are treated as manufacturers. Plain information (the content of files) is not a product, and free and open-source software supplied outside a commercial activity is excluded. A digital service the product needs to work (a "related service") is a component | Arts. 2(2), 4(1), 4(3)–(4); recital 13 |
| **One test, not three kinds** | A product is defective when it does not provide the safety a person is entitled to expect or that law requires. Factors include its presentation and instructions, reasonably foreseeable use, its ability to keep learning or gain features after release, other products used with it, the moment it left the maker's control, safety-relevant cybersecurity, recalls, and the needs of its intended users. A better later product or update does not by itself make the earlier one defective | Art. 7 |
| **Only these harms** | Death or personal injury, including medically recognized psychological harm; damage to property (not the product itself, not property used only for work); destruction or corruption of data not used for work. A wrongly refused loan is none of these: it belongs to credit, consumer protection or non-discrimination law | Art. 6(1) |
| **Easier proof** | Once a claim is plausible, a court can order the defendant to disclose relevant evidence (trade secrets protected). A defect is presumed when the defendant does not disclose, when the product breaks mandatory safety rules, or when an obvious malfunction caused the harm; causation is presumed when the damage typically fits the defect. Where technical or scientific complexity (machine learning is the recitals' example) makes proof excessively difficult, a defect or causation that the claimant shows to be likely is presumed. Every presumption can be rebutted | Arts. 9, 10; recital 48 |
| **Who answers** | The manufacturer (including whoever puts its name on the product); the manufacturer of a defective component, software included; for a manufacturer outside the EU, the importer and the authorized representative (then the fulfilment service provider); distributors and online platforms only if they cannot name a responsible operator within one month. Whoever substantially modifies a product outside the manufacturer's control becomes its manufacturer. Several liable operators answer jointly and severally | Arts. 8, 12 |
| **No contracting out** | Liability toward the injured person cannot be limited or excluded by a contract term. Between businesses, contracts and national rules on recourse share the cost | Arts. 14, 15 |
| **After release** | A maker can escape by proving the defect probably arose after the product was placed on the market, **except** when the defect is due to a related service, software (including updates or upgrades), a missing software update needed for safety, or a substantial modification, while within the maker's control. A maker that designs a product able to develop unexpected behavior stays liable for it; a substantial change through continuous learning counts as a new placing on the market | Arts. 11(1)(c), 11(2); recitals 32, 40, 50 |
| **Time limits** | Three years from when the injured person knew of the damage, the defect and who is liable; claims expire ten years after the product (or the substantially modified product) was placed on the market, 25 years for latent personal injury | Arts. 16, 17 |

**The AI Liability Directive is gone.** The Commission's 2022 proposal for fault-based AI liability rules was
withdrawn (withdrawal published in the Official Journal on 6 October 2025). Fault-based claims about AI stay with each
country's national tort law; the revised Product Liability Directive covers strict liability for defective products.

## At Larkfield Financial (fictional)

A lender's harms are mostly about money (a declined loan, a long wait), so they are rarely on the directive's list.
Larkfield's app carries Larkfield's name, so for a version placed on the market after 9 December 2026 Larkfield is the
app's manufacturer, and the face-match kit that Mirelle supplies and Larkfield embeds is a component, with Mirelle as
its manufacturer. *Hypothetically*, if a kit update corrupted photos on customers' phones (data not used for work),
both could answer. In Month 8, Mirelle switched its matching model without telling Larkfield; failed matches rose, no
one was injured and no data was destroyed, so no product claim arose. The Month 10 renewal added change notice, test
access and a rollback right.

## The governance response

| Control | Why the liability rules call for it |
|---|---|
| **Document** design choices, training data and tests | A court can order disclosure, and a refusal to disclose makes the defect presumed; a good file is also how a maker rebuts a presumption |
| **Test** for reasonably foreseeable use and misuse, before release | Foreseeable use and the needs of intended users are part of the safety test |
| **Control updates** as changes to the product, with monitoring after release | Software and updates within the maker's control are judged as part of the product; missing safety updates count too |
| **Allocate liability by contract** with suppliers (warranties, indemnities, cooperation with disclosure, update and change-notice terms) | Contracts share the cost between businesses; they cannot limit what the injured person can claim |
| **Warn and instruct**: state limits and instructions for use | Presentation and instructions are part of the safety test; in the US, a missing warning is a defect of its own |

## The exam angle and the traps

Wrong options usually rest on one of these beliefs:
1. **Software is outside product law.** In the EU it is a product, AI systems included (in the US, still unsettled).
2. **A disclaimer protects the maker.** No contract term can limit liability toward the injured person.
3. **A defect is judged only at the sale.** Software and updates within the maker's control count, and so do missing
   safety updates.
4. **The AI Liability Directive is pending law.** It was withdrawn in 2025.

Also watch: not every AI harm is product-liability damage (a refused loan is not on the list); the injured person need
not be the buyer; a component maker answers alongside the manufacturer, not in its place; the three kinds of defect
are the US frame, while the EU uses one test.

## Key terms

- **Product liability**: the legal responsibility of those who make or supply a product for harm caused by a defect in
  it.
- **Strict liability**: liability that does not depend on proof of fault; the injured person proves the defect, the
  damage and the causal link.
- **Negligence**: a failure to take the care a reasonable person or organization would take in the circumstances,
  causing harm.
- **Manufacturing defect**: a flaw in a particular unit that departs from its intended design.
- **Design defect**: a flaw in a product's design that makes every unit unreasonably dangerous, even when made exactly
  as designed.
- **Failure to warn**: a defect consisting of missing or inadequate instructions or warnings about a product's risks.

## The question from the lesson

**A Dutch company has sold robot lawn mowers in the EU since 2027. A camera model bought from a software supplier stops
each mower when a person is near. The company later pushes the supplier's model update to every mower, and the mowers
then miss people at dusk. A neighbor's foot is badly cut. The company argues that the mower was not defective when it
was sold. Under the EU's revised Product Liability Directive, which statement is MOST accurate?**

- **A. The company remains liable, as the update was software within the company's control. Correct.** The usual defense that a
  defect arose after the product was placed on the market (Art. 11(1)(c)) does not apply when the defect is due to
  software, including updates, within the maker's control (Art. 11(2)). The company pushed the update, and the mowers
  went on sale after the directive's start date.
- B. The company escapes, because the mower was not defective when it was sold. *Wrong.* That defense covers only
  defects arising outside the maker's control; an update the maker pushed is part of the product it still controls.
- C. Only the supplier is liable, because it built the camera model that failed. *Wrong.* The supplier can be liable as
  the maker of a defective component (Art. 8(1)(b)), but alongside the manufacturer, which also answers for components
  it integrated; liable operators answer jointly and severally (Art. 12).
- D. The neighbor cannot claim, because only the mower's buyer may bring a claim. *Wrong.* Any natural person who
  suffers damage from a defective product may claim (Art. 5(1)); a cut foot is personal injury (Art. 6(1)(a)).

## Pause and answer

**A US company sells smart ovens that use a camera model to recognize food and set the heat. Every oven reads a frozen
pizza left in its cardboard box as an unboxed pizza, because no boxed food was in the training images, and several
boxes catch fire. A simple cardboard check would have prevented the fires. Under US product liability law, which kind
of defect is this MOST likely?**

- A. A manufacturing defect: the ovens that caught fire departed from their design. *Wrong.* Every oven behaves the same
  way because all were built to the same design; no unit departed from it.
- B. A failure to warn: the oven never explains why it picks each temperature. *Wrong.* A warning claim concerns risks
  and limits users were not told about; not explaining each output is an explainability point, not a missing warning.
- **C. A design defect: every oven shares the flaw, and a safer design existed. Correct.** The flaw sits in the
  design shared by every unit (training images with no boxed food), and a reasonable alternative design, a cardboard
  check, would have reduced the foreseeable risk.
- D. No defect: the model performed exactly as its developers designed it to. *Wrong.* Performing as designed is what
  makes a design defect possible: the claim is that the design itself is unreasonably dangerous.

## Primary sources

- Directive (EU) 2024/2853 on liability for defective products (Official Journal, 18 November 2024),
  http://data.europa.eu/eli/dir/2024/2853/oj
- Withdrawal of Commission proposals, including COM(2022) 496 (AI Liability Directive), OJ C/2025/5423 of 6 October
  2025, http://data.europa.eu/eli/C/2025/5423/oj
- Restatement (Third) of Torts: Products Liability (American Law Institute, 1998), https://www.ali.org
- *Garcia v. Character Technologies, Inc.*, No. 6:24-cv-1903 (M.D. Fla.), order of 21 May 2025 (Doc. 115),
  https://www.courtlistener.com
- AI LEAD Act, S. 2937, 119th Congress, https://www.congress.gov/bill/119th-congress/senate-bill/2937

*Indicator numbers are this course's. Questions are original exam-style questions written for this course.*
