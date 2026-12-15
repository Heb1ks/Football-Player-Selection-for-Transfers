# Agreed MVP — TransferLens

**Team:** Rymbayev Eskendir (`Heb1ks`) and Gizatov Diar (`diar06kz`)  
**Priority:** Must Have = required; Should Have = if time permits; Won't Have = deferred.

## MVP objective
A user defines a historical recruitment brief, inspects ranked eligible candidates, understands the dates and assumptions behind predictions, compares saved candidates and exports a shortlist. This is a research decision-support prototype, not a live scouting oracle.

| ID | Feature | Priority | Definition of Done |
|---|---|---|---|
| MVP-01 | Historical cohort and provenance | Must Have | Eligibility, time split and data provenance documented; no live-market claim |
| MVP-02 | Search and filters | Must Have | Filter by season, age, position, origin league and player name; invalid inputs safely rejected |
| MVP-03 | ML inference | Must Have | Individual and formation RF rank candidates using allowlisted pre-transfer features; target/post-transfer fields are not predictors |
| MVP-04 | Candidate profile and dates | Must Have | Profile shows prior statistics, prediction and dated inputs; observed outcome distinguished from prediction |
| MVP-05 | Shortlist/comparison | Must Have | Save multiple candidates, retain shortlist after reload and compare metrics |
| MVP-06 | CSV export | Must Have | Export filtered/selected candidates with context/date fields; no observed target presented as a predictor |
| MVP-07 | Model evidence | Must Have | Held-out MAE/RMSE and limitations disclosed, including formation model result |
| MVP-08 | Automated checks/run guide | Must Have | Python and frontend checks pass; documented setup reproducible |
| MVP-09 | GitHub governance | Must Have | Issues, owners, statuses, acceptance criteria, branches, PRs and reviews traceable |
| MVP-10 | User discovery and supervisor feedback | Should Have / pending | 3–5 consent-based discussions and actual feedback recorded; never fabricate |
| MVP-11 | Live transfer-market ingestion | Won't Have | Needs reliable permitted timestamped feed |
| MVP-12 | Fee, salary and contract optimisation | Won't Have | Outside validated dataset and target |
| MVP-13 | Injury/medical risk, video and NLP reports | Won't Have | Needs separate data, permissions and validation |
| MVP-14 | Production hosting, auth and mobile apps | Won't Have | Current app is local-only |
| MVP-15 | Causal tactical fit / transfer-success probability | Won't Have | Historical association does not establish causality or success probability |

## Interpretation and non-goals
- Target: goals plus assists per 90 in the first destination season, conditional on the cohort minutes threshold; not an overall player-quality score.
- Test sample covers historical 2023–2024 transfers, not the current market.
- Formation context did not outperform individual RF/persistence on reported test metrics.
- Role-specific targets, richer event data, financial variables and broader tactical indicators are future research, not MVP requirements.
