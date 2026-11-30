# Template · The development file for one AI model

*Independent course: not affiliated with, endorsed by or sponsored by the IAPP. AIGP and IAPP are trademarks of the
International Association of Privacy Professionals, Inc. Companion to lesson 11.7; checked 27 November 2026.*

One row per part, in life-cycle order. Name a keeper for every part before work on it starts, and date every sign-off:
the dates are what show that the controls ran. The monitoring plan is written before release, not after it.

## The file

| Part | Stage | Keeper (named) | Signed by · date | What it must prove | Done |
|---|---|---|---|---|---|
| Use case | Plan | | | The purpose, the people affected and the pass marks, set before any data | |
| Design record | Design | | | Each decision with its reasons, the options rejected, who decided and when; links to the impact assessment and any DPIA | |
| Data sheet (one per data set) | Data | | | The right to use, then the fit, checked before training; known limits; the decision and its approver | |
| Build log | Build | | | Every version's code, data and settings, so any result can be traced and repeated | |
| Test plan | Test | | | Tests, data, signers and pass marks, signed before training by people who did not build the model | |
| Test report | Test | | | Every result against its pass mark, failures included, kept by the validators | |
| Technical documentation | Release | | | That the system meets the requirements that apply to it; includes the change plan and the monitoring plan | |
| Model card | Release | | | Intended use, performance by group, limits, the version it describes | |
| Instructions for use | Release | | | What deployers need to use, oversee and monitor the system, the same figures and limits as the card | |
| Conformity steps (where the law requires them) | Release | | | The assessment, declaration, marking and registration, finished before release | |
| Release-gate record | Release | | | The decision (go, no-go or go with conditions), who took it, and the evidence it rested on | |
| Post-market monitoring plan | Release, for Monitor | | | What is watched, how often, by segment and market; each trigger with its next step and owner | |

## After release, the file keeps growing

| Record | Keeper (named) | What it must show |
|---|---|---|
| Monitoring results | | Each period's figures against the written triggers |
| Incident log | | Each incident from the first alert to its closing |
| Changes under the change plan | | Each new version validated, with its card, instructions and documentation updated, and deployers told before they rely on it |

## Opening the file as an auditor

1. Start with the gate record: the decision, who took it, and the evidence it rested on.
2. Check the dates: each sign-off comes before the step it governs.
3. Check the keepers: every part has one, and no team keeps the record that judges its own work.
4. Check the match: the process and the monitoring that really ran are consistent with what the file says.

*Larkfield Financial, the company in the lesson, is fictional. This template is a learning aid, not legal advice.*
