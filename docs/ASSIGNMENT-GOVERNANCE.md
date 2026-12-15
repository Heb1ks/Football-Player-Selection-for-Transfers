# Assignment Governance — Track B

## Selected track
**Track B: Engineering Governance & Zero-Defect Challenge.** The project already has GitHub Issues and CI, so the track evaluates traceability and review discipline without adding unrelated product scope.

## Branching and review rules
- `main`: stable submission branch; no direct pushes after protection is enabled.
- `assignment/capstone-initiation`: assignment documentation branch.
- `feat/<issue-id>-<short-name>`: one focused feature/change per branch.
- `fix/<issue-id>-<short-name>`: one focused correction per branch.
- PRs reference a GitHub Issue and include summary, tests, screenshots where relevant and risk notes.
- Require one approval from the other student and successful CI before merge. The author cannot approve their own PR.
- No force-push or protection bypass for assessed work. A repository administrator must configure protection/rulesets.

## Board workflow
Charter & Setup → To Do (MVP) → In Progress → Review / QA → Done.

Fields: Assignee, Priority (P1/P2), CLO tag (CLO1/CLO3), Due date and Evidence/PR URL. WIP limit: one active implementation task per person unless justified.

## Traceability
Charter/MVP requirement → GitHub Issue → feature branch → commit referencing #issue → Pull Request → peer review → CI → merge → evidence.

Suggested commits: `feat: add candidate export (#16)`, `docs: define project scope (#14)`, `test: verify candidate ranking (#15)`.

## Current status disclosure
An assignment branch and five assignment Issues were created. Shared GitHub Projects board creation and branch protection are not claimed complete: the connected account has write but not repository-admin permission. A repository administrator must enable protection and confirm board access. Issue assignees are proposed work allocation, not proof of completed contributions.
