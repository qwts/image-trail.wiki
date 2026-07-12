# Docs Migration Plan

Tracking issues:

- [#71](https://github.com/qwts/image-trail/issues/71): original long-lived docs migration
- [#213](https://github.com/qwts/image-trail/issues/213): strict repo-docs-as-pointers migration

## Goal

Make Image Trail documentation wiki-first.

Repository markdown documentation should be a short pointer to a canonical wiki
page, not the long-form source of truth. The only standing repo exceptions are:

- `AGENTS.md`, because agent instructions need a compact repo-local orientation
  layer;
- `CONTRIBUTING.md`, as a GitHub-discoverable pointer to this wiki guide;
- root `README.md`, as a compact project entrypoint and wiki pointer.

## Repo Docs Policy

Keep canonical documentation in the wiki:

- acceptance tests;
- ADRs;
- milestone and user-story criteria;
- migration, schema, and storage notes;
- planning archives;
- operating procedures;
- retrospectives and debugging notes.

Keep repository paths as pointer stubs where they may already be linked from
issues, PRs, comments, or external notes. Update the linked wiki page, not the
stub.

## Batch 2

Moved all existing repository markdown documentation into wiki pages and
replaced repo files with pointer stubs. The canonical mapping is:

- [Repo Documentation Pointer Map](Repo-Documentation-Pointer-Map)

This batch includes:

- `docs/*.md`
- `docs/acceptance-tests/*.md`
- `docs/adr/*.md`
- `docs/user-stories/*.md`
- `deprecated/bookmarklet/**/*.md`

The migration also updates agent workflow guidance so issue and review feedback
gets answered directly instead of being fixed only in code or summarized only in
chat.

## Batch 1 Archive

Moved to wiki:

- `docs/2026-06-20-regression-fixes.md` -> [June 20 2026 Regression Fixes](June-20-2026-Regression-Fixes)
- `docs/extension-port-use-cases.md` -> [Extension Port Use Cases](Extension-Port-Use-Cases)
- `docs/plans/milestone_zero_baseline_fd2e7653.plan.md` -> [Milestone Zero Baseline Plan](Milestone-Zero-Baseline-Plan)
- `docs/plans/user_story_split_a437f424.plan.md` -> [User Story Split Plan](User-Story-Split-Plan)

Repo handling:

- Keep pointer stubs for likely linked notes.
- Delete archived plan files after copying them to the wiki.

## Prior Later-Batch Notes

- Batch 2 moved archived top-level milestone planning notes:
  - `docs/milestone-user-stories.md` -> [Milestone User Story Plan](Milestone-User-Story-Plan)
  - `docs/milestone-user-stories.updated.md` -> [Milestone User Story Plan Updated](Milestone-User-Story-Plan-Updated)
