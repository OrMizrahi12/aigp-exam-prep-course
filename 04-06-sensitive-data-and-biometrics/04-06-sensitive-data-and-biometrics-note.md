# Lesson 4.6 · Sensitive data and biometrics

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**The idea.** Most personal data needs one thing before it is used: a lawful basis. A short, closed list of
categories needs more, because misusing it can lead to discrimination, exclusion or worse. Judge data by what it
reveals as well as by what it says.

## The special categories (GDPR Art. 9(1))

| Category | Note |
|---|---|
| Racial or ethnic origin | Data revealing it counts |
| Political opinions | Data revealing them counts |
| Religious or philosophical beliefs | Data revealing them counts |
| Trade union membership | Data revealing it counts |
| Genetic data | |
| Biometric data used to uniquely identify a person | A photo alone is not; a faceprint used to identify or verify is |
| Data concerning health | Physical or mental |
| Sex life or sexual orientation | |

Not on the list: income, debts, age, or financial data in general. They are personal data and may be private, but the
ordinary rules apply. (Data on criminal convictions has its own, separate rule, Art. 10.)

## Two keys (ordinary data against special data)

| | Ordinary personal data | Special category |
|---|---|---|
| Starting point | Allowed with a lawful basis | Banned, unless an exception applies (Art. 9(1)) |
| Key 1 | A lawful basis (Art. 6(1)) | The same: a lawful basis (Art. 6(1)) |
| Key 2 | none | One of the ten exceptions in Art. 9(2): for a company's AI system usually **explicit consent** for a specified purpose (Art. 9(2)(a)), or a specific law that allows the processing (for example Art. 9(2)(b), (g), (h)) |
| Assessment | A DPIA when the processing is likely to be high-risk | A DPIA is always required for large-scale processing of special categories (Art. 35(3)(b)) |

Member States may add conditions for genetic, biometric and health data (Art. 9(4)). Consent must be freely given:
a real alternative, at no cost, keeps it free (Arts. 4(11), 7(4)).

## Inferred special-category data: the main trap

Data can be special without saying anything special. Purchases, payments and locations can reveal health, faith or
union membership. In *Meta Platforms v Bundeskartellamt* (C-252/21, 4 July 2023) the EU Court of Justice held that
collecting and linking data that may allow such information to be revealed is processing special-category data,
whether the information concerns the user or anyone else. It also held that merely visiting websites or apps does not
"manifestly make public" such data (the Art. 9(2)(e) exception). So a model that turns shopping baskets into a guess
about someone's health produces health data: sort what the system can conclude as well as what goes into it.

## Biometric data: verification and identification

A face photo is ordinary personal data. It becomes **biometric data** when specific technical processing turns it into
a faceprint that allows or confirms the person's unique identification (Art. 4(14); recital 51).

| | Verification (authentication) | Identification |
|---|---|---|
| Comparison | One to one: a claim, checked against the claimed person's stored data | One to many: no claim, a search of a database for whoever matches |
| GDPR | Special-category data | Special-category data |
| EU AI Act (as of November 2026; the high-risk list applies from 2 December 2027) | Excluded from the listed biometric uses when its sole purpose is to confirm identity | Remote biometric identification is a listed high-risk use; some uses are prohibited (Section 6) |

The European Data Protection Board treats both functions alike as processing of special categories under Art. 9
(Opinion 11/2024, paras. 21–22). A proposal to amend the GDPR (the Digital Omnibus) would add an exception for
one-to-one verification under the person's sole control; as of November 2026 it is still before the European
Parliament and is not law.

## Larkfield Financial (fictional): ordinary or special?

| Data | Ordinary or special | What Larkfield does |
|---|---|---|
| Identity document photo (identity check) | Ordinary personal data | Kept under the anti-money-laundering rules |
| Faceprints from the selfie and the document photo | Special category (biometric data used to identify) | A lawful basis plus explicit consent, asked before the face check; a real alternative, a video call with an agent, so consent stays free; DPIA done; selfies and faceprints deleted after 30 days |
| Bank transactions (credit model) | Ordinary personal data | Brought in only with the applicant's consent to connect the account |
| Payments to pharmacies, churches or unions | Can reveal health, religion or union membership | Merchant categories that can reveal them are blocked as the data arrives, before any training |

The narrator's decision: keep the video call even though onboarding pushes for speed, because if refusing the face
check meant no account, the consent would not be free and the exception would fall away.

**Elsewhere: the United States.** Illinois's Biometric Information Privacy Act (BIPA) requires a written release before
a biometric identifier such as face geometry is collected, a public retention and destruction schedule, and gives
people a private right of action. As of November 2026 it exempts financial institutions subject to Title V of the
Gramm-Leach-Bliley Act (740 ILCS 14/25(c)), so it does not bind Larkfield US, a lender. Colorado's Privacy Act treats
biometric data as sensitive and adds biometric rules, but exempts the same financial institutions at entity level.
Larkfield's contract still requires Mirelle, the vendor that collects and holds the faceprints, to follow the Illinois
rules. Section 7 covers US state law.

## The exam angle and the trap

Questions on this indicator hide special data inside something ordinary: a basket, a payment, a selfie. The wrong
options rest on three beliefs:

| Wrong belief | Why it fails |
|---|---|
| Only the inputs count | Data or outputs that reveal a special category are special-category data |
| Verification is not biometric processing | Under the GDPR, "allows or confirms" covers both; only the AI Act separates them |
| A lawful basis alone is enough | Special data needs a lawful basis and an Art. 9(2) exception; legitimate interests is only a lawful basis |

## Key terms

- **Special categories of personal data**: personal data that privacy laws protect more strictly because its use can
  cause serious harm, such as data on health, ethnic origin, religion, sex life, union membership, and genetic or
  biometric data used to identify a person.
- **Inferred special-category data**: information about a special category deduced from other data or from a model's
  output; it counts as special-category data.
- **Biometric data**: personal data resulting from technical processing of a person's physical, physiological or
  behavioral characteristics (such as a face image or fingerprint) that allows or confirms their identification.
- **Explicit consent**: consent given by an express statement for a specified purpose; one of the exceptions that allow
  special-category data to be processed.
- **Biometric verification**: one to one; confirming that a person is who they claim to be.
- **Biometric identification**: one to many; searching stored biometric data to find out who a person is.

## Questions (original, exam-style, written for this course)

**1. (the opening question)** A supermarket chain in the EU wants to train a model on its loyalty-card purchase
histories to spot shoppers who are probably pregnant or managing diabetes, so that it can send them tailored offers.
Its marketing team says no sensitive data is involved, because the model uses only shopping baskets, which members
agreed to share under the loyalty program's terms. Which statement BEST describes the model under the GDPR?

- A. Its inputs are ordinary purchase data, so the program's lawful basis covers it
- B. Its predictions reveal health, so it needs an Article 9 exception and a basis
- C. Its predictions are only probabilities, so they are not personal data at all
- D. Health data rules bind health care providers only, so a retailer falls outside them

**Answer: B.**
- A: It looks only at the inputs. Any model that infers pregnancy or diabetes produces data concerning health, so the
  processing is special-category processing whatever the inputs were. The loyalty program's lawful basis is one key;
  the Article 9 ban still needs an exception of its own.
- B: Correct. Data that allows a special category to be revealed counts as special-category processing (CJEU,
  C-252/21). Any guess that a named shopper is pregnant or diabetic is health data, so the chain needs an Article 6
  lawful basis and an Article 9(2) exception, in practice explicit consent for this specified purpose.
- C: An inference about an identifiable shopper is information relating to that person, so it is personal data whether
  or not it is certain. Treating a probability as harmless is the misconception the inferred-data rule exists to stop.
- D: The GDPR binds every controller that processes special-category data, retailers included. Health data is defined
  by what the data concerns or reveals, not by who holds it, so a supermarket that infers health conditions is
  processing health data.

*Why:* a model is judged by what it can conclude as well as by its inputs. Cue: a stem that stresses ordinary inputs
while the output is a health, belief or ethnicity inference. The BEST statement names both keys.

**2. (pause and answer)** Larkfield Financial's identity check matches each EU applicant's selfie against the photo on
their identity document at sign-up, using faceprints made by its vendor, Mirelle. Applicants give explicit consent
first, or choose a video call with an agent instead. A product manager wants to remove the consent step to speed up
sign-up, arguing that the check only compares one selfie with one photo, so no special-category data is involved.
Which advice from the Data Protection Officer is BEST?

- A. Remove it, since the AI Act leaves one-to-one verification off its high-risk list
- B. Replace it with legitimate interests, recorded in the impact assessment
- C. Keep it, since faceprints confirming someone's identity are special-category data
- D. Remove it once the privacy notice describes the face check before it starts

**Answer: C.**
- A: It mixes two laws. The AI Act's high-risk list does exclude verification whose sole purpose is to confirm
  identity, but that list decides AI Act duties. Under the GDPR, faceprints that confirm identity are still biometric
  data used to identify a person, so the Article 9 ban applies.
- B: Legitimate interests is an Article 6 lawful basis. It cannot lift the Article 9 ban on special-category data,
  which needs one of the exceptions in Article 9(2); for a lender's face check that is explicit consent, given freely
  with a real alternative.
- C: Correct. The GDPR defines biometric data as data that allows or confirms unique identification, and the EDPB treats
  one-to-one verification and one-to-many identification alike as special-category processing (Opinion 11/2024).
  Larkfield's exception is explicit consent, so the consent step must stay.
- D: Transparency is a separate duty. The notice tells people what happens but is neither a lawful basis nor an Article
  9 exception, so describing the face check cannot replace the explicit consent the processing relies on.

*Why:* an argument that borrows the AI Act's verification exclusion to escape a GDPR duty, or an Art. 6 basis offered
in place of an Art. 9 exception, is the pattern to spot.

## Primary sources (links only)

- GDPR, Regulation (EU) 2016/679: Arts. 4(11), 4(14), 6(1), 7(4), 9, 10, 35(3)(b); recital 51:
  http://data.europa.eu/eli/reg/2016/679/oj
- Court of Justice of the EU, C-252/21 *Meta Platforms and Others v Bundeskartellamt*, judgment of 4 July 2023 (press
  release 113/23): https://curia.europa.eu/jcms/upload/docs/application/pdf/2023-07/cp230113en.pdf
- EDPB, Opinion 11/2024 on the use of facial recognition to streamline airport passengers' flow (23 May 2024):
  https://www.edpb.europa.eu/system/files/2024-05/edpb_opinion_202411_facialrecognitionairports_en.pdf
- EU AI Act, Regulation (EU) 2024/1689, Annex III point 1, as amended by Regulation (EU) 2026/1744:
  http://data.europa.eu/eli/reg/2024/1689/oj and http://data.europa.eu/eli/reg/2026/1744/oj
- Digital Omnibus proposal, procedure 2025/0360(COD), Legislative Observatory:
  https://oeil.secure.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD)
- Illinois Biometric Information Privacy Act, 740 ILCS 14: https://www.ilga.gov/legislation/ilcs/ilcs3.asp?ActID=3004&ChapterID=57
- Colorado Privacy Act biometric amendments, HB 24-1130: https://leg.colorado.gov/bills/hb24-1130

*Indicator numbers are this course's. Larkfield Financial and its people are fictional.*
