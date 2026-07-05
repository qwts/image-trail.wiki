> Canonical source for the repository pointer stub `docs/acceptance-tests/detachable-sections.md`. Update this wiki page, not the stub.

# Detachable Sections

Purpose: verify the detachable-section pattern (issue #215, epic #393) — eligible panel subsections can move into a floating extension-owned window and back, without changing what the section does.

## Behavior Rules

- Detached state lives in `PanelState.detachedSections`; window geometry is session-transient, extension-owned (`PanelLayoutState`). Nothing is written to host-page `localStorage`.
- A detached section keeps dispatching its existing actions through the panel reducer — the window is chrome only; no parallel state channel.
- The panel keeps a stable placeholder in the section's slot so the surrounding layout does not jump.
- Detach and restore are keyboard accessible; the floating window is `role="dialog"` with a descriptive label; Escape restores.
- The window header carries standard chrome (#397): a minimize toggle (collapses to the title bar, `aria-expanded`, session-transient) and a close (X) whose action restores the section into the panel.
- Settings is detachable (#217): the header gear keeps toggling `settingsOpen` wherever Settings lives (open ⇒ window + placeholder, closed ⇒ neither; duplicates impossible), the Settings window uses the wider 420px default, and privacy masking / advanced-migration affordances are unchanged because the same component renders in both hosts.
- Escape originating inside an editable control (input/textarea/select) belongs to that control — it never restores the window mid-edit. Text committed on change/blur behaves the same detached as attached.
- Detached window geometry does not persist across browser sessions (explicitly out of scope for the first slices).

## Manual Script (Recent History Pilot)

1. Load images so Recent history has rows. Click the `⧉` control beside the "Recent history" heading (or focus it and press Enter).
   - The section leaves the panel; a placeholder ("Recent history is open in a floating window." with **Restore to panel**) holds its slot; a floating "Recent history (detached)" window opens beside the panel and receives focus on its Restore control.
2. In the window: select rows, pin, remove, preview — behavior identical to the attached section; new loads appear in the window's list.
3. Drag the window by its title: it moves, clamps to the viewport, and keeps its position across later panel re-renders (e.g. loading more images). Scroll the list, trigger a re-render — scroll position survives.
4. Click the window's minimize (`-`) control (or press Enter on it).
   - The window collapses to its title bar, stays draggable, and the control toggles back; the collapsed state survives panel re-renders (new loads, privacy toggle).
5. Press Escape inside the window (works even while minimized or with focus on a row action), or click the window's close (`X`), or the placeholder's **Restore to panel**.
   - The section returns to its original slot; focus lands on the section's detach control.
6. Minimize the main panel — the window disappears; expand — it returns at its last position.
7. Privacy mode on: detached rows mask exactly like attached rows.

## Manual Script (Settings)

1. Open Settings with the header gear, then click the detach control beside the "Settings" heading.
   - Settings moves into a wider floating window; a placeholder holds its panel slot.
2. Change a harmless setting in the window (e.g. privacy mode) — the change routes through the normal settings path and the panel reflects it.
3. Click the header gear: the window (and placeholder) disappear; click again: they return. `aria-pressed` on the gear tracks open state throughout; no duplicate Settings surface can appear.
4. With privacy masking active, inspect masked values in the window — masking is identical to attached Settings; advanced/migration actions stay behind the advanced surface.
5. Focus a text input in the window and press Escape — the window stays; press Escape from a button or the window itself — Settings restores to the panel.
6. Restore Settings (X, Escape, or placeholder) and confirm changed settings persist.

## Automated Coverage

- Reducer: `tests/detachable-sections.test.ts` (detach/restore idempotence).
- DOM: `tests/dom/detachable-section.test.ts` (control/placeholder/window rendering, dispatches, Escape, drag position, scroll preservation, minimized clearing).
- Storybook: `Extension UI/Detachable sections` (window, narrow, placeholder, control; play tests for detach/restore dispatch) and `Extension UI/Panel layout → HistoryDetachedPlaceholder`.
