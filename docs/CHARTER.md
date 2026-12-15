# Project Charter — TransferLens

**Project:** Development of an Intelligent System for Football Player Selection for Transfers Using Machine Learning  
**Product:** TransferLens | **Team:** SE-2421  
**Members:** Rymbayev Eskendir (`Heb1ks`); Gizatov Diar (`diar06kz`)  
**Supervisor recorded in existing metadata:** Kozhakhmet Zhaksylyk  
**Competition track:** Track B — Engineering Governance & Zero-Defect Challenge

> This charter defines the current assignment iteration. It does not claim pending interviews, supervisor approval or individual contributions have already happened.

## 1. Problem statement
Football recruitment teams compare players across leagues, positions, ages and clubs using incomplete, time-dependent performance information. Raw totals and informal judgement can hide differences in playing time, role and context, and make selection reasoning hard to reproduce. TransferLens helps analysts explore historical transfer candidates, inspect dated model inputs, compare candidates and export a shortlist. It supports human review; it does not make transfer decisions or prove that a transfer will succeed.

## 2. Stakeholders
| Stakeholder | Interest / responsibility | Influence | Engagement |
|---|---|---:|---|
| Supervisor / instructor | Checks academic scope, CLO1/CLO3 evidence and research integrity | High | Review charter, MVP, repository and demo; record actual feedback |
| Rymbayev Eskendir (`Heb1ks`) | Application, integration, repository governance and demo (proposed) | High | Issues, commits, PRs and peer review |
| Gizatov Diar (`diar06kz`) | Data checks, research evidence, evaluation and report review (proposed) | High | Issues, commits, PRs and peer review |
| Scouts / recruitment analysts | Intended users; need interpretable candidate evidence | Medium | 3–5 consent-based discussions; pending |
| Researchers / data providers | Data provenance, definitions, coverage and reuse terms | Medium | Cite sources and preserve provenance |

## 3. Objectives
1. Deliver a reproducible local prototype ranking eligible historical transfer candidates using documented pre-transfer information.
2. Let users filter the historical pool, inspect player profiles and dated inputs, compare a shortlist, explore a destination-club formation scenario and export CSV.
3. Expose model performance and limitations, including comparison with a persistence baseline.
4. Establish traceable collaboration through GitHub Issues, feature branches, PRs, peer review, commits and a shared task board.
5. Provide verifiable CLO1/CLO3 evidence and a concise live demonstration.

## 4. Scope boundaries
### In scope
- Local browser app and read-only HTTP API already in the repository.
- Historical cohort of 781 eligible transfers: 405 training, 134 validation and 242 held-out test rows.
- Candidate filtering by season, age, position, league and player name.
- Individual Random Forest and formation-context RF historical predictions with dated inputs.
- Candidate profile, shortlist/comparison and CSV export.
- Reproducibility checks, tests, documentation, architecture diagrams and GitHub governance.

### Out of scope
- Live/current transfer-market recommendations or claims about the 2026 market.
- Causal claims that changing club/formation causes predicted performance changes.
- Automated final transfer decisions or probability of transfer success.
- Financial/contract optimisation, medical screening, video/NLP scouting, goalkeeper-specific modelling and complete defensive/tactical assessment.
- Production hosting, authentication, enterprise accounts and mobile apps.

## 5. Success criteria and evidence
| Criterion | Target | Evidence |
|---|---|---|
| Charter/MVP agreement | Both members review and confirm scope; record supervisor acceptance only if obtained | Charter, MVP and dated review |
| Reproducible inference | Python suite passes; benchmark predictions match saved outputs | Test logs and source tests |
| Frontend behaviour | Node suite passes; browser walkthrough covers search, profile, shortlist and export | Test output and dated screenshots |
| Honest model evidence | Report held-out metrics and limitations; no accuracy/probability overclaim | results.json and report |
| Repository governance | Issue → branch/commit → PR → review; protect main | Issues, PRs, Actions and settings evidence |
| Accountability | Both members make genuine identifiable contributions and review one another | Commits, PR reviews and ownership log |
| User relevance | 3–5 consent-based user discussions if required by review | Anonymised notes; pending |

**Existing held-out result (n=242):** persistence MAE/RMSE 0.14729/0.20683; individual RF 0.14670/0.20656; RF + formation context 0.14879/0.20778. Formation context did not improve the reported test result. These are errors for GA+assists per 90, not classification accuracy or transfer-success probabilities.
