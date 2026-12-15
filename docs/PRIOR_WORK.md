# Prior-Work Snapshot — TransferLens

**Snapshot prepared:** 15 December 2026  
**Supplied archive:** `Football-Player-Selection-for-Transfers-testing-mvp-eskeN.zip` (ZIP entries timestamped 24 October 2026 09:12)  
**Repository:** https://github.com/Heb1ks/Football-Player-Selection-for-Transfers  
**Inspected branch:** `testing-mvp-eskeN`  
**Assignment branch:** `assignment/capstone-initiation`

> The supplied ZIP contains no `.git` directory. Its original Git commit SHA cannot be recovered from this archive; do not invent a baseline SHA. Record the actual GitHub branch commit shown in GitHub when capturing final evidence.

## Baseline assets
- `app/core.py`, `app/server.py`: inference engine and local read-only HTTP API.
- `app/static/`: candidate discovery interface and task-board view.
- `data/cohort.csv`, `data/results.json`, `data/reproduction_log.txt`: cohort and experiment outputs.
- `models/individual_rf.joblib`, `models/formation_rf.joblib`, `models/manifest.json`: saved RF pipelines and provenance/hash manifest.
- `research/rmt/`: reused research pipeline, outputs and reuse manifest.
- `tests/test_app.py`, `tests/frontend.test.cjs`, `.github/workflows/tests.yml`: automated checks and CI.
- `docs/report.md`, demo script, interview guide, supervisor feedback log, task definitions, screenshots and architecture diagrams.

## Existing implementation
The archive describes TransferLens v0.1: historical candidate filtering, individual and formation-context predictions, profiles, shortlist/comparison, CSV export and local task board. The dataset has 781 eligible historical transfers: 405 train, 134 validation, 242 test. The project documents a local Python 3.12 setup.

## Existing held-out results (n=242)
| Comparator | MAE | RMSE |
|---|---:|---:|
| Training mean | 0.21925 | 0.28589 |
| Persistence (prior GA90) | 0.14729 | 0.20683 |
| Individual RF | 0.14670 | 0.20656 |
| RF + formation context | 0.14879 | 0.20778 |

Interpretation: individual RF is practically tied with persistence; nominal formation features did not improve the held-out result. Preserve this finding.

## Verification performed for this assignment
- `python -m unittest discover -s tests -v`: **11 passed** in the available runtime.
- `node --test tests/frontend.test.cjs`: **6 passed**.
- Runtime was Python 3.13 / scikit-learn 1.8.0 / pandas 2.2.3, while the project lock file specifies Python 3.12 and scikit-learn 1.9.1 / pandas 3.0.1. Scikit-learn emitted model-version warnings. This is a successful smoke run, not exact pinned-environment reproduction. Re-run under Python 3.12 and `requirements-lock.txt` before final submission.

## Existing CI evidence
Archive `output/ci-status.json` records two completed successful GitHub Actions runs for commit `e3f0d72e491975a8d258fa07aa06dfbdbe16fb86`. Re-check live Actions before submission.

## Risks / gaps at snapshot
1. A ZIP of shared files does not establish individual authorship; both members need genuine identifiable commits and peer reviews.
2. Existing `docs/team.json` marks role allocation proposed and individual contributions pending confirmation.
3. User interviews and substantive supervisor feedback are pending in existing project notes.
4. Repository default branch is `main`; branch protection requires repository-admin rights. Connected `diar06kz` has write but not admin permission.
5. Local task board is not proof of a configured shared GitHub Projects board.
6. Research limitations include historical coverage, GA90 target limitations, no causal interpretation and no live market feed.
