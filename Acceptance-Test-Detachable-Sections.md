> Canonical source for the repository pointer stub `docs/acceptance-tests/detachable-sections.md`. Update this wiki page, not the stub.

# Detachable Sections

Purpose: verify the detachable-section pattern (issue #215, epic #393) — eligible panel subsections can move into a floating extension-owned window and back, without changing what the section does.

## Behavior Rules

- Detached state lives in `PanelState.detachedSections`; window geometry is session-transient, extension-owned (`PanelLayoutState`). Nothing is written to host-page `localStorage`.
- A detached section keeps dispatching its existing actions through the panel reducer — the window is chrome only; no parallel state channel.
- The panel keeps a stable placeholder in the section's slot so the surrounding layout does not jump.
- Detach and restore are keyboard accessible; the floating window is `role="dialog"` with a descriptive label; Escape restores.
- Detached window geometry does not persist across browser sessions (explicitly out of scope for the first slices).

## Manual Script (Recent History Pilot)

1. Load images so Recent history has rows. Click the `⧉` control beside the "Recent history" heading (or focus it and press Enter).
   - The section leaves the panel; a placeholder ("Recent history is open in a floating window." with **Restore to panel**) holds its slot; a floating "Recent history (detached)" window opens beside the panel and receives focus on its Restore control.
2. In the window: select rows, pin, remove, preview — behavior identical to the attached section; new loads appear in the window's list.
3. Drag the window by its title: it moves, clamps to the viewport, and keeps its position across later panel re-renders (e.g. loading more images). Scroll the list, trigger a re-render — scroll position survives.
4. Press Escape inside the window, or click either Restore control.
   - The section returns to its original slot; focus lands on the section's detach control.
5. Minimize the panel — the window disappears; expand — it returns at its last position.
6. Privacy mode on: detached rows mask exactly like attached rows.

## Automated Coverage

- Reducer: `tests/detachable-sections.test.ts` (detach/restore idempotence).
- DOM: `tests/dom/detachable-section.test.ts` (control/placeholder/window rendering, dispatches, Escape, drag position, scroll preservation, minimized clearing).
- Storybook: `Extension UI/Detachable sections` (window, narrow, placeholder, control; play tests for detach/restore dispatch) and `Extension UI/Panel layout → HistoryDetachedPlaceholder`.
