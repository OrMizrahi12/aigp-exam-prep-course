# Lesson 6.2 · Finding your way in the official text

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Facts checked 27 November 2026.*

## Three places, one legal text

| Where | What it is | Legal force |
|---|---|---|
| **Official Journal** (on EUR-Lex: Regulation (EU) 2024/1689, and the amending Regulation (EU) 2026/1744, the AI Omnibus) | The texts as the EU published them. On the act's EUR-Lex page, the formats table marks the PDF as the authentic Official Journal | **Yes**: these are the authentic texts |
| **Consolidated version** on EUR-Lex (dated 27 July 2026, as of November 2026) | One readable text with the amendment folded in. Amended passages carry the label of their amendment (M1 = the AI Omnibus). It has no recitals | No: a reading aid ("no legal effect", in its own notice) |
| **AI Act Explorer** on the Commission's AI Act Service Desk | A browsing tool built on the same consolidated text, with chapters, articles, annexes and recitals by number | No: its own note sends you to the Official Journal for the authentic text |

**How I'd use them.** Read the consolidated version, because it is current. Use the explorer to reach a recital by its
number. When a decision depends on the exact words, check them in the Official Journal.

## Where things sit in the Act

| You need | Where to look | Example from the lesson |
|---|---|---|
| A definition | Article 3, a numbered list of terms | Article 3, point 4: the deployer |
| An article | The table of contents (chapters, sections, articles), or your browser's find (Ctrl+F) | Article 113 found by searching for its title, "Entry into force and application" |
| A list | The annexes, each named after the article that uses it | Annex III, "High-risk AI systems referred to in Article 6(2)": eight areas, including employment and essential services such as credit scoring |
| The reason behind a rule | The recitals, numbered, printed before the articles (in the Official Journal text and the explorer) | Recital 13 explains the notion of a deployer; the explorer links it to Article 3 |
| A date of application | The last article, Article 113 | See the claim below |

**How to cite.** Art. 6(2) is Article 6, paragraph 2; Art. 3(4) is Article 3, point 4; Art. 113(c) is point (c) of
Article 113's third paragraph. A recital explains and helps interpretation; it creates no obligation of its own.

## Checking a claim: three moves

1. **The right article.** Find the provision the claim depends on (dates: Article 113; roles: Article 3).
2. **The whole paragraph, exceptions included.** Read past the general rule to every "However".
3. **The version date.** Check which version you are reading and whether an amendment label marks the passage.

**The claim tested in the lesson.** An older training slide says the high-risk rules for hiring tools apply from
2 August 2026. Article 113 still gives 2 August 2026 as the general date, but point (c), changed by the AI Omnibus,
moves the high-risk rules to **2 December 2027** for Annex III uses (such as hiring) and **2 August 2028** for AI in
products under Annex I. As of November 2026 the slide is out of date.

## Key terms

- **Official Journal:** the EU's official publication of its legal acts; the texts published there are the authentic,
  binding ones.
- **Consolidated version:** a single text of a law with its later amendments folded in, published for convenience;
  it is not itself binding: in the EU, the texts published in the Official Journal are.
- **Annex:** a part of the Act after the articles that holds a list or detail an article refers to (Annex III: the
  high-risk uses referred to in Article 6(2)).
- **Recital:** a numbered statement of reasons printed before the articles; it helps interpret them but creates no
  obligation.
- **Deployer:** an organization or person that uses an AI system under its own authority in a professional capacity;
  under the EU AI Act, purely personal, non-professional use does not make someone a deployer.

## The trap

Older material still uses the AI Act's original dates and the word "user" from the Commission's 2021 proposal. The
adopted Act says "deployer", and the AI Omnibus (in force 27 July 2026) moved the high-risk dates. Check such claims
in the current text.

## Pause and answer

**Question 1.** Larkfield Financial's recruiters now work with a vendor's CV-screening tool that scores and ranks
every applicant. Noor Haddad, Larkfield's Head of AI Governance, wants to confirm in the text of the EU AI Act whether
this use makes the tool a high-risk AI system. Which part of the Act should she open FIRST?

- A. Annex I, which lists the EU product safety laws behind the product route
- B. Annex III, which lists the areas of use that Article 6(2) brings in
- C. Article 5, which lists the AI practices that the Act prohibits outright
- D. The recitals, which explain the reasons behind the Act's rules on risk

**Key: B.**
- A. Annex I is a real route to high risk, but it lists EU product safety laws, such as those on toys, lifts and
  medical devices. A CV-screening tool is not a product under those laws, so this list cannot settle the question.
- B. Article 6(2) makes the systems listed in Annex III high-risk, and area 4 of Annex III covers recruitment and
  selection, including analysing and filtering applications. That list is where a listed-use question is settled,
  before any exception under Article 6(3).
- C. Article 5 lists the prohibited practices, the tier above high risk. It is worth knowing, but it does not say
  whether a recruitment tool is high-risk: that answer sits in the list of uses.
- D. Recitals explain why the rules exist and help interpret them, but they create no obligations and do not list
  high-risk uses. They are also left out of the consolidated version most people read.

*Why:* when the question is whether a use makes a system high-risk, open the list that Article 6(2) points to:
Annex III, with its eight areas. Annex I serves the other route, for AI in products covered by EU product safety law.
FIRST asks for the part that settles the question directly.

**Question 2.** Sievewell, the vendor of Larkfield Financial's CV-screening tool, sends a summary saying that under
the EU AI Act Larkfield is only a 'user' of the tool, so every obligation falls on Sievewell. Noor Haddad, Larkfield's
Head of AI Governance, checks the claim against the current text of the Act. What will she find?

- A. Larkfield is a user, a role the Act keeps for anyone running a vendor's system
- B. Larkfield is a provider, because it puts the vendor's tool into service in-house
- C. Larkfield is a deployer, a role defined in Article 3 with obligations of its own
- D. Larkfield is a distributor, because it makes the vendor's tool available to staff

**Key: C.**
- A. The Commission's 2021 proposal used the word user for this role, which is why the claim sounds familiar. The
  adopted Act replaced it with deployer, and deployers have obligations of their own, so the summary rests on an
  outdated term.
- B. A provider develops a system, or has it developed, and places it on the market or puts it into service under its
  own name or trademark. Larkfield bought the tool and runs it in-house under Sievewell's name, so Sievewell is the provider.
- C. Article 3(4) defines a deployer as anyone using an AI system under its authority outside purely personal use.
  Larkfield uses the tool in its own hiring, so it is the deployer, and the Act gives deployers their own
  obligations, such as Article 26 for high-risk systems.
- D. A distributor is a party in the supply chain, other than the provider or importer, that makes a system available
  on the EU market. Letting its own recruiters use the tool is use, not supply to the market, so Larkfield is not a
  distributor.

*Why:* check a role claim against Article 3, where the Act defines its roles. The duties of each role are taught in
lesson 6.3.

*Larkfield Financial and Sievewell are fictional. The questions are original, written for this course.*

## Links (the originals; nothing is copied here)

- EUR-Lex, Regulation (EU) 2024/1689, the AI Act (Official Journal text and formats):
  https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng
- EUR-Lex, the consolidated version of 27 July 2026:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02024R1689-20260727
- EUR-Lex, Regulation (EU) 2026/1744, the AI Omnibus: http://data.europa.eu/eli/reg/2026/1744/oj
- European Commission, AI Act Service Desk, AI Act Explorer: https://ai-act-service-desk.ec.europa.eu/en/ai-act-explorer
- AI Act Explorer, recital 13: https://ai-act-service-desk.ec.europa.eu/en/ai-act/recital-13
- EUR-Lex, the Commission's 2021 proposal, COM(2021) 206 final:
  https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52021PC0206

*The consolidated version's date changes whenever the EU publishes a new consolidation; check the "Current
consolidated version" line on the act's EUR-Lex page.*
