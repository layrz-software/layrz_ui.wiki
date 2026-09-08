# LayrzFindInPageHost

The invisible, app-wide host behind browser-style Ctrl/Cmd+F find-in-page — installed automatically by `LayrzApp` and never constructed directly by application code.

**Metadata**
Mirrors: — (no `layrz_theme` equivalent; new to `layrz_ui`)
Notion: `DESIGN-109`
Domain: Search & Find
Primitive: `Overlay` (root) + `SemanticsOwner` walk + `LayrzShortcut`
**Status: Confirmed scope.**

---

## Overview

`LayrzFindInPageHost` gives every `layrz_ui` app a Chrome-style Ctrl+F (Cmd+F on macOS) find feature with zero setup. `LayrzApp` installs exactly one instance around the app's content whenever `enableFindInPage` is `true` — which is the default — so application code never constructs a `LayrzFindInPageHost` itself; it reaches the running instance, if it ever needs to, via `LayrzFindInPageHost.of`/`.maybeOf`.

### In-page, not navigation

Opening find overlays a bar on top of the **current** page and searches only what is already on screen — nothing here pushes, pops, or otherwise touches a `Navigator` or any router. Closing (via the bar's close button, Escape, or toggling the shortcut again) leaves the user exactly where they were, with no route change of any kind.

### Design Principles

- **On by default, opt-out per app** — `LayrzApp.enableFindInPage` defaults to `true`. A caller sets it to `false` to disable the feature entirely for a specific app or customer build.
- **Idle cost is effectively zero** — the most expensive resource involved is a `SemanticsHandle`, which forces Flutter to build and maintain a full semantics tree for the whole app for as long as it is held. `LayrzFindInPageController` (the state object this host owns) acquires that handle only between `open()` and `close()` — never for the app's whole lifetime. An app that never opens find pays nothing for having the feature installed.
- **Root-overlay painting** — both the highlight layer and the find bar are inserted into the app's **root** `Overlay` (`Overlay.of(context, rootOverlay: true)`), not a page-local `Stack`. The highlights carry global (screen) rects, and only the root overlay is guaranteed to share the screen's true origin regardless of what chrome — a sidebar, an app bar — the current page sits behind.
- **Two capture paths for Ctrl/Cmd+F** — a `LayrzShortcut` registration (native Flutter key handling, all platforms) and, on web only, a browser-level JS `keydown` capture installed ahead of it. Both are necessary on web: without the JS-level interception, the browser's own native find dialog opens underneath this one before Flutter's key handling ever sees the event.
- **Ancestry-resolved, never global-key-based** — `.of(context)`/`.maybeOf(context)` resolve through an `InheritedWidget`, mirroring `LayrzShortcut.of` and `LayrzSnackbarMessenger.of`. There is no `GlobalKey` anywhere in this mechanism.
- **Graceful degradation** — the host registers its shortcut via `LayrzShortcut.maybeOf`, not `.of`, so a tree with no `LayrzShortcut` ancestor (a bare host under test, for instance) simply cannot open find via keyboard rather than crashing.

---

## How Content Becomes Findable

Find-in-page locates matches by walking the **semantics tree** — reading each `SemanticsNode`'s own `label`/`value` — not by inspecting how a widget paints.

- **`Text` and `RichText` are found automatically.** Both contribute their content to the semantics tree on their own, so no wrapper or opt-in is required.
- **Custom-painted text is invisible to find by default.** A label drawn directly via `CustomPainter`/`TextPainter` — a chart axis label, for example — paints pixels the semantics tree never learns about, no matter how legible it is on screen. Wrap that content in [`LayrzSearchable`](LayrzSearchable) to make it findable; see that page for the full contract.

Once a match is located, highlight geometry is resolved separately over the **render tree** (restricted to matches currently visible on screen), so the highlight painted under a match is a tight, word-level box whenever the underlying render object supports it, falling back to a whole-node box for content — like `LayrzSearchable`-wrapped content — that has no `RenderParagraph`/`RenderEditable` of its own.

---

## API Structure

### Core Constructor

```dart
class LayrzFindInPageHost extends StatefulWidget {
  /// The subtree this host wraps — the app's real content, sitting
  /// underneath the find bar and highlight overlay whenever find is open.
  final Widget child;

  /// Creates a [LayrzFindInPageHost] wrapping [child].
  ///
  /// Application code should not normally construct this directly —
  /// [LayrzApp] installs it automatically when `enableFindInPage` is `true`
  /// (the default).
  const LayrzFindInPageHost({super.key, required this.child});

  @override
  State<LayrzFindInPageHost> createState() => LayrzFindInPageHostState();
}
```

### Static Resolution

```dart
/// Returns the [LayrzFindInPageHostState] from the nearest ancestor
/// [LayrzFindInPageHost].
///
/// Throws (via assert) if no ancestor is found — use [maybeOf] when the
/// ancestor's presence is not guaranteed.
static LayrzFindInPageHostState of(BuildContext context);

/// Returns the [LayrzFindInPageHostState] from the nearest ancestor
/// [LayrzFindInPageHost], or `null` if there is none.
///
/// Resolution is by tree ancestry only — an O(1),
/// `dependOnInheritedWidgetOfExactType` lookup. There is no [GlobalKey]
/// fallback.
static LayrzFindInPageHostState? maybeOf(BuildContext context);
```

### `LayrzFindInPageHostState`

The `State` backing `LayrzFindInPageHost`. Its one public surface is the controller driving all search behaviour:

```dart
class LayrzFindInPageHostState extends State<LayrzFindInPageHost> {
  /// The controller owning all search state for this host.
  final LayrzFindInPageController controller;
}
```

`LayrzFindInPageController` exposes the imperative API — `open()`, `close()`, `toggle()`, `next()`, `previous()`, `setQuery(String)`, `searchNow()`, plus read-only state (`isOpen`, `query`, `isSearching`, `matches`, `currentIndex`, `highlights`, `visibleMatches`). Application code driving find programmatically (e.g. a custom "Find" menu item) reaches it via:

```dart
LayrzFindInPageHost.of(context).controller.open();
```

Most callers never need this — `LayrzApp` wires the whole feature up automatically, and users interact with it purely through the Ctrl/Cmd+F shortcut and the find bar's own controls.

---

## Installed by `LayrzApp`

`LayrzApp` exposes one parameter controlling this feature:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enableFindInPage` | `bool` | `true` | Whether the browser-style, in-page Ctrl/Cmd+F find feature is installed. Opt-**out**, not opt-in — set to `false` to disable the feature for a specific app or customer build. |

```dart
LayrzApp(
  title: 'My App',
  theme: LayrzThemeData.light(),
  home: const HomePage(),
  enableFindInPage: false, // Opt this build out of find-in-page entirely
)
```

When `enableFindInPage` is `true` (the default), `LayrzApp` wraps the app's content in a `LayrzFindInPageHost`, which:

1. Registers Ctrl+F (Cmd+F on macOS) against the ambient [`LayrzShortcut`](LayrzShortcut) registry via `LayrzShortcut.maybeOf` — see that page for the registry `LayrzApp` already installs underneath this one.
2. On web only, additionally installs a browser-level JS `keydown` capture so the browser's own native find dialog never opens underneath the themed one. On every other platform this capture resolves to a no-op and `LayrzShortcut` alone handles the chord.

---

## Ctrl/Cmd+F Trigger

The keyboard shortcut is registered through [`LayrzShortcut`](LayrzShortcut) — the app-wide keyboard-shortcut registry `LayrzApp` also installs. `LayrzFindInPageHostState` resolves it with `LayrzShortcut.maybeOf(context)`, deliberately `maybeOf` rather than `of`, so a tree with no `LayrzShortcut` ancestor (a bare host pumped in a widget test, for instance) simply cannot open find via keyboard rather than throwing — the rest of the feature (a caller driving `controller.open()` directly) still works.

The modifier key is resolved the same way `LayrzShortcut`'s own usage examples recommend: `LogicalKeyboardKey.meta` on macOS, `LogicalKeyboardKey.control` everywhere else (see `LayrzPlatform.isMacOS`). Pressing the chord calls `controller.toggle()` — opening find if it is closed, closing it if it is already open.

---

## Making Custom-Painted Text Findable: `LayrzSearchable`

The semantics-tree walk this host runs finds any `Text`/`RichText` content automatically — no action needed. Content painted directly via `CustomPainter` (chart labels, canvas-drawn text, etc.) contributes nothing to the semantics tree on its own and is therefore invisible to a find query no matter how legible it is on screen.

Wrap that content in [`LayrzSearchable`](LayrzSearchable) to make it findable:

```dart
LayrzSearchable(
  text: 'Revenue by quarter',
  child: CustomPaint(painter: MyChartAxisLabelPainter()),
)
```

See that page for the full contract, including why the resulting highlight is always a whole-widget box rather than a per-word one.

---

## Idle Cost

Because find-in-page is on by default for every app, its cost when nobody is searching matters more than its cost while searching. `LayrzFindInPageController` — the state object this host owns for the app's whole lifetime — holds a `SemanticsHandle` (the single most expensive resource involved, since holding one forces Flutter to build and maintain a full semantics tree for the entire app) only between `open()` and `close()`, never for longer. The overlay entries hosting the find bar itself are likewise inserted only while find is open and removed the instant it closes. An app that never opens find pays exactly zero semantics-tree cost, and zero extra overlay entries, from having this feature installed.

---

## Material-Free Construction

`LayrzFindInPageHost` is built entirely without Material or Cupertino imports:

1. **`StatefulWidget` / `State`** — the widget and its overlay/controller bookkeeping
2. **`InheritedWidget`** (private `_LayrzFindInPageScope`) — ancestry-based exposure of `LayrzFindInPageHostState`, mirroring `LayrzShortcut` and `LayrzSnackbarMessenger`
3. **`Overlay` / `OverlayEntry`** (from `package:flutter/widgets.dart`) — root-overlay hosting for both the highlight painter and the find bar
4. **`CustomPaint`** — the highlight layer, driven by `FindHighlightPainter`
5. **`SemanticsOwner` / `SemanticsHandle`** (from `package:flutter/rendering.dart`) — the mechanism behind locating matches and holding the semantics tree open only while find is active

---

## Dependencies

- **[`LayrzShortcut`](LayrzShortcut)** — the Ctrl/Cmd+F key registration, resolved via `maybeOf` for graceful degradation outside a `LayrzApp` subtree
- **[`LayrzSearchable`](LayrzSearchable)** — the escape hatch for content this host's semantics walk cannot see on its own
- **[`LayrzFindBar`](LayrzFindBar)** — the floating UI this host shows and hides as `LayrzFindInPageController.isOpen` changes
- **M1 Theme System** (`LayrzTheme`, `LayrzTokens`) — the highlight painter reads `tokens.colors.selectionColor` for both the current-match and other-matches tint

---

## Accessibility

- The find bar itself carries its own semantics (a live "N of M" counter, focusable controls) — see [`LayrzFindBar`](LayrzFindBar).
- The highlight overlay is painted `IgnorePointer`-wrapped, so it never intercepts taps or gestures over the underlying page content.
- Locating matches through the semantics tree means content that is already accessible to assistive technology is, by construction, already findable — a gap in one usually signals a gap in the other. Unfindable custom-painted text is the same content assistive technology cannot read either, which is the accessibility angle behind `LayrzSearchable` existing at all: wrapping content to satisfy find-in-page also gives it a semantics label it previously lacked.

---

**Last updated**: 2026-09-08
**Related documents**: [`Milestone`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Roadmap`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/roadmap.md)
**See also**: [`LayrzShortcut`](LayrzShortcut) (the Ctrl/Cmd+F trigger), [`LayrzFindBar`](LayrzFindBar) (the floating UI), [`LayrzSearchable`](LayrzSearchable) (the escape hatch for custom-painted text), [`LayrzApp`](LayrzApp) (installs this host via `enableFindInPage`)
