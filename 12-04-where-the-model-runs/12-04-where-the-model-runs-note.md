# Lesson 12.4 · Where the model runs: cloud, on premises, edge

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Sources checked 27 November 2026.*

**Where we are.** The Decide stage, in the deployer's seat, in Month 4 of Larkfield's story. Lesson 12.2 set the
conditions of a go for the customer assistant and lesson 12.3 chose its model (Aldermoor 5). This lesson decides where
a model runs. Lessons 12.5 (as is, fine-tuned or with retrieval) and 12.6 (when the system acts) cover the other
deployment options; lesson 12.8 marks up the vendor contract clause by clause.

**The idea.** The same model can run in three places. Each place is judged on four factors, and each one hands the
deployer a different governance job. Where a model runs decides who has to guard it.

## One model, three places, four factors

| Factor | Vendor's cloud | On premises | Edge device |
|---|---|---|---|
| **Control:** who can change, inspect and log it | The vendor runs and updates it; you steer it through the contract | Yours: you change, inspect and log everything | Spread over copies on devices you don't hold |
| **Data location:** where prompts and customer data go | The vendor's region, and whoever can reach it from there | Stays in your building | Can stay on the device |
| **Cost:** up front or per use | Little up front, pay per use | Hardware and staff up front | No fee per answer; only a small model fits |
| **Latency:** how long the answer takes | A network round trip | Fast, inside your network | Fastest; works offline |
| **The governance job** | The vendor is your processor: a GDPR Art. 28 contract, and a transfer check wherever data can be reached from outside the EEA (lesson 4.4) | The GDPR's security duty (Art. 32) now covers the model and its servers, with no one to share patching, access control, logging and testing | Every copy needs updates and monitoring; anyone holding a device can probe or copy the model (attacks: lesson 10.4) |

**Renting is still cloud.** A model you run yourself in your own tenancy on a public cloud gives you more control than
a vendor's API, but the cloud company still runs the building and acts as your processor.

**Quick check.** Which place keeps data nearest, yet makes a fix slowest? The edge: each device holds its own copy,
and each one must update.

## Larkfield's choice (customer assistant, Month 4, fictional)

- **The factors.** Aldermoor offers Aldermoor 5 only through its API, so choosing the model already pointed to the
  cloud. The four factors agree: the job needs a large model, which no phone can hold; a chat can wait a second; and
  paying per use suits a launch.
- **Where each part runs.** The chat front end is in Larkfield's app and website. The approved documents the
  assistant looks up (retrieval), its orchestration and its filters run in Larkfield's own cloud tenancy. Model
  inference runs in Aldermoor's EU region for EU customers, its US region for US customers and its Asia-Pacific
  region for Korean customers.
- **Control bought back by contract (Month 5).** Aldermoor acts as processor, does not train on Larkfield's data and
  keeps prompts no longer than 30 days, for abuse monitoring.
- **The transfer an EU region does not remove.** Aldermoor's support staff in the United States can view chats, and
  remote access from outside the EEA counts as a transfer even when nothing is copied. As of November 2026, Larkfield
  relies on the EU-US Data Privacy Framework (Aldermoor is certified; the adequacy decision is in force and under
  appeal at the Court of Justice), with standard contractual clauses in the contract as the fallback (lesson 4.4).
- **A reasoned choice.** Keep the parts you must change and inspect yourself (the approved documents and the
  filters) in your own tenancy, and buy the model as a service.
- **Larkfield's other systems, by the same factors.** The credit model runs in Larkfield's own cloud tenancy (EU
  region in Ireland for EU data). The identity check's liveness test runs on the customer's phone, at the edge; the
  face match itself runs in the vendor's cloud.

**Beyond the EU.** The NIST AI Risk Management Framework asks for policies on risks from third-party entities
(GOVERN 6.1), contingency processes for failures in third-party systems deemed high-risk (GOVERN 6.2), and documented
approaches for mapping the technology and legal risks of every component, third-party software included (MAP 4.1). A
deployment location is one of those components.

## Four traps

1. **The cloud moves responsibility to the vendor.** The vendor becomes your processor; you stay the controller, and
   your duties as deployer stay yours.
2. **An EU region settles every transfer question.** It settles where data is stored. Access from outside the EEA,
   such as a vendor's support staff, is still a transfer that needs adequacy or another approved tool.
3. **On premises is safer by default.** It is as safe as the controls you run yourself: patching, access, logs and
   testing.
4. **An edge rollout that forgets updates and monitoring.** Every copy on every device must be updated and watched,
   and a model on a device can be probed or copied by whoever holds it.

## Key terms

- **Cloud deployment:** running a model on computing that a provider operates in its own data centers and offers over
  the internet, either as a service you call or as capacity you rent and manage.
- **On-premises deployment:** running a model on hardware an organization owns or controls, in its own facilities.
- **Edge deployment:** running a model on or near the device where data is produced, such as a phone or a sensor.
- **Latency:** the delay between a request to a system and its response.
- **Data residency:** the place, usually a country or region, where data is stored and processed.
- **Processor:** an organization that processes personal data on behalf of a controller and on its instructions.

## Questions (original exam-style questions written for this course)

### 1. A case to start

A supermarket chain in Belgium wants a model that reads shelf-camera video to flag empty shelves within seconds, in
400 stores whose internet links often drop. The video also shows shoppers. The project manager favors the vendor's
cloud API, because it costs the least to start. Which deployment choice is BEST?

- A. Run it in the vendor's cloud API, since that option costs the least to start
- B. Run it in the head-office data center, because the chain's own servers are safer
- C. Run small models in the stores, and plan updates and monitoring for each copy
- D. Run it in the vendor's EU region, since that keeps the shoppers' video local

**Key: C.**

- A (wrong): the tempting option, because cost is one of the four factors. But it is weighed with the others: an
  answer due within seconds cannot depend on links that often drop, and every frame of video showing shoppers would
  leave the store. A low start-up cost does not outweigh latency and data location here.
- B (wrong): moving the model to the chain's own data center still sends every frame over the same failing store
  links, so it fixes neither the delay nor the data leaving the store. Own servers are not safer by default either:
  the chain would carry all the security work, from patching to logs.
- C (right): a small model on devices in each store answers fast, keeps working when the link drops, and keeps the
  video in the store. Edge deployment brings its own governance job: every copy must receive updates and be
  monitored, so planning both is part of choosing the edge.
- D (wrong): an EU region is still the vendor's cloud: the video leaves each store and crosses links that often drop,
  so the answer is late whenever a link fails. A region settles where data is stored, not latency, and it does not
  settle who can reach the data from abroad.

### 2. Pause and answer

A health insurer in Portugal moves its claims assistant from a vendor's cloud API to an open-weight model running on
its own servers, so that claim files stay in its building. The project manager says the move makes the assistant
secure by default. Which statement BEST describes the move?

- A. It ends most security work, since the claim files no longer leave the building
- B. It brings security for the model and servers in house, from patching to logs
- C. It leaves model security with its maker, since the maker still supplies the weights
- D. It removes the need for a data protection impact assessment of the assistant

**Key: B.**

- A (wrong): the tempting option, because the files no longer travel. But keeping data in the building only changes
  who guards it: the insurer's own team now secures the servers, the model and its access. On premises is not safer
  by default; it is as safe as the controls the organization runs.
- B (right): running the model on its own servers gives the insurer full control, and with it the whole security
  job: under GDPR Art. 32 the controller takes measures appropriate to the risk and tests them regularly. Patching,
  access control, logging and testing the model and servers are now its own work, with no vendor to share them.
- C (wrong): an open-weight model's maker publishes the weights; it does not run or guard the copy the insurer
  installs. Whoever runs the model secures it, so after the move the security of that copy and of the servers is the
  insurer's.
- D (wrong): a change of where the processing runs changes its risks, so the existing data protection impact
  assessment is reviewed against the new setup; under GDPR Art. 35(11) a review is due at least when the risk
  changes. The move does not remove it.

## Sources (links to the originals; nothing is copied)

- GDPR, Regulation (EU) 2016/679: Art. 28 (processors), Art. 32 (security of processing), Art. 35(11) (review of the
  data protection impact assessment), Arts. 44–46 (transfers). https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Commission Implementing Decision (EU) 2023/1795 on the EU-US Data Privacy Framework (in force; under appeal in case
  C-703/25 P as of November 2026). https://eur-lex.europa.eu/eli/dec_impl/2023/1795/oj
- EDPB Guidelines 05/2021 on the interplay between Article 3 and Chapter V of the GDPR (remote access counts as a
  transfer).
  https://www.edpb.europa.eu/system/files/documents/2023-02/edpb_guidelines_05-2021_interplay_between_the_application_of_art3-chapter_v_of_the_gdpr_v2_en_0.pdf
- NIST AI Risk Management Framework 1.0 (NIST AI 100-1): GOVERN 6.1 and 6.2 (p. 24), MAP 4.1 (p. 27).
  https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

*Indicator numbers are this course's.*
