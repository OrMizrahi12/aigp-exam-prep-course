# Template · A data sheet and a test plan for one AI model

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Companion to lesson 10.7; checked 27 November 2026.*

Fill one data sheet for every data set you consider, including data your organization already holds and data you
reject. Write the test plan before any training starts. Then read the two side by side.

## Data sheet (one per data set)

| Part | Write here | Prompt |
|---|---|---|
| Data set and version | | What is it, and which extract or snapshot? |
| Source and terms (provenance) | | Who collected it, from whom, when and why? Which license or contract terms apply? Who acquired it? |
| Lawful basis and original purpose | | For personal data: which basis, and is training compatible with the purpose it was collected for? |
| Contents | | What records and fields, over what period? Any special-category data, including data that can be inferred? |
| Checks, in order | | Right to use first (basis and compatibility; license and contract; special-category data). Then fit for purpose (quality, quantity, integrity, representativeness for the people the model will score) |
| Known limits | | Thin groups, missing outcomes, coverage gaps, settings the data does not cover |
| Conditions of use | | What must happen before or while the data is used (for example, a blocklist or a filter) |
| Decision | | Accepted, accepted with conditions, or rejected, with the reasons |
| Prepared by · consulted · decided by · date | | Who prepared it, who was consulted (privacy for the right to use, validation for fitness), who decided (the accountable owner, outside the requesting team) and when |
| Lineage record | | Where the record of every step from this source to the model version is kept |

## Test plan (written and signed before training)

| Part | Write here | Prompt |
|---|---|---|
| Written by · signed by · date | | Signed before training, by people who did not build the model |
| Data and split | | Training, validation and test data; any out-of-time set; who holds the sealed test set |
| Tests in order, each with its signer | | Unit, integration, validation, performance |
| Fairness tests | | Which metric, which groups, which attribute data (kept apart from the inputs), which trigger and what it starts |
| Security tests | | Which attacks are tried, who designs them, who signs the result |
| Pass marks | | Each threshold, where it comes from (the use case) and the rule that it is never moved after the results |
| Limits answered | | For every limit on a data sheet: the test that reaches it, or the limit the test report will state |

## Read them side by side

| Limit or condition on a data sheet | Test in the plan, or limit stated in the report | Linked? |
|---|---|---|
| | | |
| | | |
| | | |

An auditor checks the links first, then the dates: each sheet approved and the plan signed before training.
