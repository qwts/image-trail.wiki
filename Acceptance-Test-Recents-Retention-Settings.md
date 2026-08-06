> Migrated from repository path: `docs/acceptance-tests/recents-retention-settings.md`. Update this wiki page as the canonical source.

# Recents Retention Settings

Purpose: verify that recent history stays transient while the extension-owned settings control how many recent rows are shown and how overflow is handled.

## Product Rules

- Recents are transient browser-session state, not durable memory. They survive
  MV3 service-worker suspension through `chrome.storage.session` and clear when
  the browser session ends.
- The visible recent-row limit and max kept recent-row limit are stored in extension-owned settings.
- Overflow behavior is explicit:
  - `Drop oldest` removes overflow rows from transient session recents.
  - `Keep hidden this session` keeps overflow rows only in browser-session storage, hides rows after the visible limit, and drops rows past `Max kept recents`.
- `Review recent session` temporarily reveals retained overflow up to `Max kept recents`. `Finish review` returns to the configured visible limit. Review mode is not a persisted setting.
- Pinning, bookmarking, and captured-original semantics remain separate from recents retention.

## Manual Acceptance

1. Open the panel and add several images to Recent history.
2. Open Settings, set `Visible recents` to a smaller number, choose `Drop oldest`, and apply.
3. Verify only that many recent rows remain visible.
4. Reload the panel and add another recent.
5. Verify the oldest overflow rows do not return.
6. Change overflow to `Keep hidden this session`, set a smaller visible limit, set `Max kept recents` higher than the visible limit, and add more recents.
7. Verify only the configured number is shown.
8. Increase `Visible recents` during the same extension session.
9. Verify hidden session recents can reappear up to the new visible limit.
10. Set `Visible recents` smaller again, then click `Review recent session`.
11. Verify hidden session recents reappear without reloading the browser extension, but never beyond `Max kept recents`. Verify no row is pinned, bookmarked, captured, or added to Recall by entering review mode.
12. Click `Finish review` and verify the list returns to `Visible recents`. Reopen Settings and verify both retention limits and the overflow behavior are unchanged.
13. Navigate to another site and verify the same setting value applies there and review mode is no longer active.
14. Stop or idle out the extension service worker, reopen the panel, and verify
    the retained Recents and their order are unchanged.
15. End the browser session, start a new one, and verify Recents are empty while
    durable pins/bookmarks/originals remain.

## Expected Result

- Recents remain site-scoped transient rows.
- The visible and max kept settings are extension-owned and apply consistently across sites.
- Overflow rows are either dropped or hidden in-session according to the selected setting.
- Hidden rows kept for the current session can be reviewed without an extension reload, up to the max kept setting, and `Finish review` restores the visible limit.
- Session review neither changes retention settings nor creates durable queue, Recall, or original records.
- Service-worker suspension does not end the browser session or clear Recents.
- A new browser session starts with no Recents.
- Durable pins/bookmarks/originals are not created or deleted by changing recents retention.
