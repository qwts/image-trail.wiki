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
