# QA and Release Checklist — TransferLens

## Automated checks
- [ ] Python: `python -m unittest discover -s tests -v` (11 tests expected in the archived baseline).
- [ ] Frontend: `node --test tests/frontend.test.cjs` (6 tests expected in the archived baseline).
- [ ] Use Python 3.12 and the pinned `requirements-lock.txt` for release reproduction.
- [ ] Check GitHub Actions on the exact commit submitted.

## Manual functional checks
- [ ] Open the local app using the documented start command.
- [ ] Search and filter candidates by season, age, position, league and name.
- [ ] Open a candidate profile and verify dated inputs are visible.
- [ ] Compare Individual RF and Formation RF outputs.
- [ ] Add multiple players to shortlist; reload and verify persistence.
- [ ] Export filtered/selected candidates to CSV and inspect columns.
- [ ] Change destination formation context and verify the UI labels the output as an associative scenario, not a causal effect.
- [ ] Confirm observed outcome is distinct from a scenario prediction.
- [ ] Confirm invalid inputs are rejected and private files/models are not exposed by HTTP routes.

## Repository governance checks (Track B)
- [ ] `main` protected by repository admin; direct pushes blocked.
- [ ] One approving review required before merge.
- [ ] Required CI checks selected and passing.
- [ ] PR template and task Issue template are active.
- [ ] Every PR references an Issue; commits reference the same Issue number.
- [ ] Reviewer is a different team member from the author.
- [ ] Board has Charter & Setup, To Do (MVP), In Progress, Review / QA and Done columns.
- [ ] Fields include Assignee, Priority (P1/P2), CLO (CLO1/CLO3), Due Date and evidence/PR link.
- [ ] WIP limit is 1–2 tasks per person; blockers are recorded.

## Evidence and integrity
- [ ] Both students confirm RACI and record actual contributions under their own accounts.
- [ ] No interviews, supervisor feedback, approval, screenshots or contribution records are fabricated.
- [ ] Any uncompleted requirement is labelled pending rather than Done.