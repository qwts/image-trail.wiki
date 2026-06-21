# Docs Migration Plan

Tracking issue: [#71](https://github.com/qwtm/image-trail/issues/71)

## Goal

Move long-lived planning, operating procedures, retrospectives, and narrative
project documentation into this wiki while keeping source-adjacent documentation
versioned in the repository.

## Repo Docs Policy

Keep these in the repo:

- Architecture contracts
- Acceptance tests
- Milestone and user-story criteria until milestone tracking is redesigned
- Migration, schema, and storage notes that must change with code

Move these to the wiki:

- Retrospectives
- Debugging notes
- Manual testing narratives
- Planning archives
- Operating procedures

## Batch 1

Moved to wiki:

- `docs/2026-06-20-regression-fixes.md` -> [June 20 2026 Regression Fixes](June-20-2026-Regression-Fixes)
- `docs/extension-port-use-cases.md` -> [Extension Port Use Cases](Extension-Port-Use-Cases)
- `docs/plans/milestone_zero_baseline_fd2e7653.plan.md` -> [Milestone Zero Baseline Plan](Milestone-Zero-Baseline-Plan)
- `docs/plans/user_story_split_a437f424.plan.md` -> [User Story Split Plan](User-Story-Split-Plan)

Repo handling:

- Keep pointer stubs for likely linked notes.
- Delete archived plan files after copying them to the wiki.

## Later Batches

- Batch 2 moved archived top-level milestone planning notes:
  - `docs/milestone-user-stories.md` -> [Milestone User Story Plan](Milestone-User-Story-Plan)
  - `docs/milestone-user-stories.updated.md` -> [Milestone User Story Plan Updated](Milestone-User-Story-Plan-Updated)
- Evaluate whether `docs/brave-extension-port-plan.md` should move once its
  remaining architecture constraints are reflected in milestone/source docs.
- Keep `docs/acceptance-tests/` in repo.
- Keep `docs/user-stories/` and `docs/milestones.md` in repo until milestone
  tracking has a separate migration plan.
- Review schema/storage drafts individually before moving them.
