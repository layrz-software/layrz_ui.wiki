# LayrzFindBar

The floating, browser-style find bar rendered by [`LayrzFindInPageHost`](LayrzFindInPageHost) while find-in-page is open — a compact query field with a live match counter, previous/next navigation, and a close button, pinned to the top-right corner.

**Metadata**
Mirrors: — (no `layrz_theme` equivalent; new to `layrz_ui`)
Notion: `DESIGN-109`
Domain: Search & Find
Primitive: `LayrzTextInput` + `LayrzButton` + `LayrzProgressBar`
**Status: Confirmed scope.**

---

## Overview

`LayrzFindBar` is the visible UI half of find-in-page. It is rendered as the content of a root-`Overlay` `OverlayEntry` for as long as `LayrzFindInPageController.isOpen` is `true`, and is shown and hidden entirely by [`LayrzFindInPageHost`](LayrzFindInPageHost) — application code does not normally construct one directly.

### Design Principles

- **Browser convention, top-right** — positioned top-right of the viewport, matching the Ctrl+F convention this feature replaces (Chrome's own find bar). It sizes to its own content rather than stretching, shrinking its query field (down to a floor) only when the viewport is narrow enough to need it.
- **`LayrzTextInput`, not a raw `EditableText`** — the query field is a full `LayrzTextInput`. A raw `EditableText` was proven during the DESIGN-109 spike work to fail web text input; `LayrzTextInput` is the widget proven to work reliably there.
- **Local key handling, not app-wide shortcuts** — Enter, Shift+Enter, and Escape are handled by a `Focus` wrapping just this bar, mirroring `LayrzDialog`'s own `onKeyEvent` Escape pattern. Unlike Ctrl/Cmd+F itself (registered app-wide via `LayrzShortcut` by the host), these three keys only ever act while focus is inside the bar.
- **Geometry never changes with search state** — per decision D15, the indeterminate "searching" indicator always reserves its layout slot; only its opacity toggles between searching and settled. The bar's overall height is identical whether a search is in flight or not.
- **Not usually constructed directly** — `LayrzFindInPageHost` owns the bar's lifecycle (creating and removing its `OverlayEntry`, measuring its rect for self-exclusion). Application code interacts with it only through the controller it wraps.

---

## API Structure

### Core Constructor

```dart
class LayrzFindBar extends StatefulWidget {
  /// The controller this bar reads state from and drives.
  final LayrzFindInPageController controller;

  /// Called when the bar's close button (or a local Escape) requests find be
  /// dismissed. The bar itself never calls [LayrzFindInPageController.close]
  /// directly, so [LayrzFindInPageHost] stays the single place deciding what
  /// "closing find" entails (e.g. also removing the bar's own overlay entry).
  final VoidCallback onClose;

  /// Creates a [LayrzFindBar].
  const LayrzFindBar({super.key, required this.controller, required this.onClose});
}
```

`LayrzFindBar` never calls `controller.close()` itself — every close request (the close button, or a local Escape) routes through `onClose`, so `LayrzFindInPageHost` remains the single place deciding everything "closing find" entails, including tearing down its own overlay entry.

---

## Composition

The bar renders as a rounded, `elevation5`-shadowed surface containing:

| Element | Behaviour |
|---|---|
| Query field | A `LayrzTextInput` (`hideDetails: true`) bound to the controller — every keystroke calls `controller.setQuery`, and submitting (Enter) calls `controller.searchNow()`, bypassing the debounce for a deliberate user action. |
| Match counter | A live `"N of M"` text, `"0 of 0"` when there are no matches. Updates on every controller change. |
| Previous button | A `LayrzButtonStyle.textFab` icon button calling `controller.previous()`. Disabled (`isDisabled: true`) whenever there are no matches. |
| Next button | Same, calling `controller.next()`. |
| Close button | Calls `widget.onClose` — never `controller.close()` directly. |
| Searching indicator | A thin (2.0 logical pixel), indeterminate `LayrzProgressBar` reserved along the bottom edge. Always present in layout; only its opacity animates between `isSearching` states. |

---

## Local Keyboard Handling

Handled by a `Focus` wrapping the whole bar, scoped to this widget only:

| Key | Action |
|---|---|
| **Enter** | Advances to the next match (`controller.next()`) |
| **Shift+Enter** | Cycles to the previous match (`controller.previous()`) |
| **Escape** | Calls `widget.onClose` |

Any other key event is returned as `KeyEventResult.ignored`, so it keeps propagating normally rather than being swallowed by the bar.

---

## Responsive Sizing

The bar computes its query field's width explicitly rather than letting a flexible child expand to fill: it targets a comfortable default width on a normal desktop viewport, and shrinks — down to a usability floor — only when the bar's own available width (constrained by `LayrzFindInPageHostState`'s top-right placement) is too narrow for the full row of counter, previous, next, and close controls. On a viewport tight enough that even the non-field controls barely fit, the field accepts a small, deliberate overflow rather than shrinking to an unusable size.

The bar stays anchored top-right at every width; only the query field's own width adapts.

---

## Usage

Application code does not normally construct `LayrzFindBar` — [`LayrzFindInPageHost`](LayrzFindInPageHost) builds and positions it automatically inside a root-`Overlay` `OverlayEntry` whenever `LayrzFindInPageController.isOpen` becomes `true`, and removes that entry the instant it closes. A caller reaches the host's controller (to open/close/query find programmatically) rather than the bar itself:

```dart
// Opens find; LayrzFindInPageHost shows LayrzFindBar automatically.
LayrzFindInPageHost.of(context).controller.open();
```

---

## Material-Free Construction

`LayrzFindBar` is built entirely without Material or Cupertino imports:

1. **`LayrzTextInput`** — the query field
2. **`LayrzButton`** (`LayrzButtonStyle.textFab`) — previous/next/close icon buttons
3. **`LayrzProgressBar`** (`LayrzProgressType.custom`) — the indeterminate searching indicator
4. **`Focus`** (from `package:flutter/widgets.dart`) — local Enter/Shift+Enter/Escape handling
5. **`Container` / `LayoutBuilder` / `Row` / `Column`** — chrome and responsive layout

---

## Dependencies

- **[`LayrzFindInPageHost`](LayrzFindInPageHost)** — owns this bar's overlay lifecycle and measures its rect for self-exclusion (so the bar's own text never appears in its own search results)
- **`LayrzFindInPageController`** — the state object this bar reads from and drives
- **M1 Theme System** (`LayrzTheme`, `LayrzTokens`) — surface color, radius, shadow, and the `selectionColor` swatch driving the searching indicator's color

---

## Accessibility

- The match counter (`"N of M"`) is real text, read by assistive technology on every change — it is the primary channel conveying search progress.
- The decorative searching-indicator strip is wrapped in `ExcludeSemantics`, since the counter already conveys search-in-progress state; it is not announced a second time.
- Previous/next/close are ordinary `LayrzButton` instances, inheriting that component's full keyboard and focus support (reachable via Tab, activatable via Enter/Space).
- The query field auto-focuses on the bar's first frame after opening, matching a browser find bar's own auto-focus convention.

---

**Last updated**: 2026-09-08
**Related documents**: [`Milestone`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md)
**See also**: [`LayrzFindInPageHost`](LayrzFindInPageHost) (owns and positions this bar), [`LayrzSearchable`](LayrzSearchable), [`LayrzTextInput`](LayrzTextInput), [`LayrzButton`](LayrzButton)
