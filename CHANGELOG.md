# Changelog

All notable changes to **AID-QoL-Tool** are documented in this file.

## [3.9.2] — 2026-12-08
### Fixed
- **Script Selection & Modal Resize/Drag Reliability:**
  - Excluded resize handles from `.aid-qol-script-modal > div` full-width layout overrides and switched `attachResizeHandles()` handles to `<span>` elements with explicit `display: block` / `width: auto` / `height: auto` rules so handles cannot stretch across modal headers or interiors.
  - Enabled flex column layout on `.aid-qol-script-modal`, improved Script modal header detection (`[data-slot="platform-dialog-header"]` / `[data-slot="aid-dialog-header"]`) with React re-render re-attachment, and deduplicated drag listener binding.
  - Aligned JS `minHeight` (`200px`) with modal CSS rules, clamped `attachResizeHandles()` against computed `minWidth`/`minHeight`/`maxWidth`/`maxHeight` bounds, and added `window` `blur` cleanup for both resize and header drag.

## [3.9.1] — 2026-12-08
### Added
- **8-Way Modal Resizing (All 4 Corners + All 4 Edges):**
  - Replaced single bottom-right resizing with a shared `attachResizeHandles()` utility supporting `n`, `s`, `e`, `w`, `nw`, `ne`, `sw`, and `se` drag resizing across Story Card modals, Context Viewer & subdialogs, Script picker modals, the Popup Log window, and the `🛠️` AID-QoL Settings modal.
  - Added opposite-edge anchoring so North and West edge/corner drags clamp cleanly at `minWidth`/`minHeight` without drifting the modal.
  - Added matching diagonal orange mouseover/active corner highlights on all four corners and tightened corner radii (`4px`–`6px`) for crisp handle alignment.

## [3.9.0] — 2026-12-08
### Added
- **Cross-Tab Popup Log Viewer (`Alt+Ctrl+L`):**
  - Added a non-blocking, draggable, resizable log window capturing AI Dungeon native status/alert popups, AID-QoL toasts, and `Logger.warn`/`Logger.error` events.
  - Persists up to 250 entries across page reloads (`GM_getValue`/`GM_setValue`) and syncs live across tabs via `GM_addValueChangeListener`.
  - Includes filter pills (**Popups**, **All**, **AID**, **QoL**, **Errors**), text search, smart auto-scroll, **Copy**, **Clear**, and optional **Auto-open on load**.
- **Hide Toast Popups Mode:** Added an option (in Settings and Popup Log footer) to visually suppress on-screen AID and QoL toast popups while still capturing every message into the Popup Log cleanly alongside React 19.
- **Bottom-Left Floating `📋 Log` Pill:** Added a compact, draggable bottom-left corner pill with a live unread badge so the Popup Log stays reachable even when scrolled back in a story (toggleable in Settings).
- **Distinct `🛠️` Toolbar Icon:** Replaced the top-bar Settings `⚙` icon with `🛠️` to distinguish QoL Tool Settings from AI Dungeon’s own Gear menu, and added a Greasy Fork Additional Info blurb (`docs/GREASYFORK.md`).

### Fixed
- **Top-Bar Button Cloning:** Switched `ActionToggleModule` to shallow cloning (`cloneNode(false)`) and stripped `_pe-none` / `aria-disabled` from wrappers and buttons so `A+`, `🛠️`, and `📋` stay clickable without duplicating AI Dungeon’s Redo button.

## [3.8.9] — 2026-12-02
### Fixed
- **Script Editor / Monaco IDE Hang Resolved:** Fixed an infinite `MutationObserver` microtask loop caused by unconditional `classList.remove()` calls, excluded the full Monaco Script Editor (`Library` / `Input` / `Context` / `Output` tabs) from modal overrides, fixed `unsafeWindow.fetch` WebIDL receiver binding, and excluded Monaco’s internal `<textarea class="inputarea">` and keys from textarea resizers and dialog hotkeys.

## [3.8.8] — 2026-12-01
### Added
- **Companion Bridge (`__AID_QOL_BRIDGE__`):** Exposed token, active context, and open-editor checks for **Schemanix Terminal** (`Alt+Ctrl+\``) alongside a companion status badge in the Dev Bridge tab.

## [3.8.7] — 2026-11-23
### Fixed
- Decoupled *Add Scripts* / *Browse Scripts* picker modals from Context Viewer styling and restored inline token badge wrapping inside Context subdialogs.
