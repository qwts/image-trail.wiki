# Agent Feedback And Environment Notes

This page captures operating notes that should not live only in chat.

## Feedback resolution

- Reply directly on GitHub issue comments, PR review comments, and review threads
  when feedback is addressed.
- The reply should say whether the item was fixed, needs no action, was deferred
  to a linked follow-up, or was intentionally rejected with rationale.
- Resolve review threads only after a visible reply or code fix is present.
- If the work changes direction, add a follow-up issue or PR comment before
  continuing.

## Progressive learning

- When an agent hits a repeated repo-specific trap, document the pitfall and fix
  in the active issue, PR, or this wiki.
- Keep recurring lessons short and actionable: include the command, environment,
  failure mode, and preferred next step.
- Do not leave implementation lessons only in chat summaries.

## Storybook and local environment traps

- Use the repo's intended Node/npm environment and run Storybook with:

  ```sh
  npm run storybook
  ```

- If a sandboxed Storybook/dev-server/browser check fails because of environment,
  port, browser, or network restrictions, report that exact failure and the
  command used.
- Do not claim a visual state from a failed Storybook run. Ask for, use, or
  verify the visible local browser state instead.

## Local Playwright E2E traps

- `playwright.config.ts` sets `reuseExistingServer: !CI` for the fixture
  `http-server` on port 4173. Overlapping or rapidly repeated local E2E runs
  can share (or race the teardown of) that server, producing phantom
  `Image failed to load: Network request failed.` errors across unrelated
  specs — including on a clean `main`. Before attributing intermittent local
  E2E failures to a code change, check `lsof -i :4173` for stray servers and
  re-run once in a quiet environment; use CI (isolated per run) as the
  arbiter.
- Spec files with a shared serial context can leak the panel status title
  between tests. A wait like `expectPanelStatusMessage(/Loaded .*asset-one\.svg/)`
  can match a STALE message from an earlier test or iteration and let the test
  race ahead of in-flight loads. Wait on per-action unique signals instead:
  the load's full URL (query string included) or a state change such as the
  Recents row count (see the #422 recents-queue-recall fix).
- `lint-staged` backs up the working tree to a git stash on every commit. If a
  commit chain aborts partway, unstaged edits can be left sitting in
  `stash@{0}` ("WIP on <branch>") while the working tree looks clean — check
  `git stash list` before concluding edits were lost.

- When running Playwright locally, don't trust a bare "N passed" summary from a
  chained or filtered run — verify N against the expected test count (or grep
  the ✓ lines for the specific new test). A locally "passing" run can silently
  not include the test you just added (observed on #440: a role-name locator
  that could never match still "passed" locally because the test never ran),
  while CI runs the full set strictly. CI is the arbiter for both flake and
  coverage.
