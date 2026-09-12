# LayrzBottomSheet

A Material-free modal or persistent bottom sheet for presenting content above the page, draggable to resize and dismiss, respecting the system bars and the on-screen keyboard.

**Metadata**
Mirrors: None (new component for layrz_ui)
Phase: M5 (Layout, navigation, feedback)
Domain: Overlays and Pickers
Primitive: `RawDialogRoute` + `DraggableScrollableSheet`
**Status: Shipped (0.0.14).**

---

## Overview

`LayrzBottomSheet` is a static-method surface — there is no widget to construct, only `LayrzBottomSheet.show<T>()`, which pushes a route and returns a `Future<T?>` that completes with whatever value the sheet's content passes to `Navigator.pop`, or `null` if the sheet is dismissed without one. It is the presentation layer picker inputs (`LayrzSelectInput`, `LayrzDurationInput`, `LayrzComboBoxInput`) fall back to on compact viewports, and it is what `LayrzScaffoldShell` uses for its narrow-band detail sheet.

It can be either:
- **Modal** (`isPersistent: false`, default): a semi-transparent barrier appears, the page beneath is not interactive, and pressing Escape dismisses the sheet.
- **Persistent** (`isPersistent: true`): no barrier, the page beneath stays interactive. Useful for supplementary UI that coexists with the main content rather than blocking it.

Uses `DraggableScrollableSheet` internally rather than hand-rolling the drag/scroll handoff — dragging the handle (or, with `showDragHandle: true`, the entire header region above the content) resizes the sheet across `minSize`, `snapSizes`, and `maxSize`, and dragging past the lowest snap point dismisses it, exactly as dragging the sheet's own scrollable content does.

---

## API Structure

### `LayrzBottomSheet.show<T>()`

```dart
class LayrzBottomSheet {
  /// Shows a bottom sheet and returns the result.
  ///
  /// Returns a `Future<T?>` that completes with the value passed to
  /// [Navigator.pop] in the sheet, or `null` if the sheet is dismissed
  /// without a value.
  static Future<T?> show<T>(
    BuildContext context, {
    /// The build context from which to show the sheet. Must contain a Navigator.
    required BuildContext context,

    /// Builder function that constructs the sheet's content. Receives the
    /// sheet's own context as an argument.
    required WidgetBuilder builder,

    /// Optional list of widgets (typically `LayrzButton`s), rendered in a row
    /// at the bottom of the sheet, right-aligned with spacing between them —
    /// matching `LayrzDialog.show`'s own `actions` slot. `null` (the default)
    /// renders nothing and changes no layout. See **`actions`** below for the
    /// full contract, including how it stays pinned above scrollable content
    /// and the keyboard.
    List<Widget>? actions,

    /// Whether the sheet is persistent (no barrier, page stays interactive)
    /// or modal (barrier present, page not interactive). Defaults to `false`
    /// (modal).
    bool isPersistent = false,

    /// Whether the sheet can be dismissed by any route other than an
    /// explicit caller action (e.g. a tap on one of `actions`, or a button
    /// inside `builder` that pops the sheet itself). Gates three routes
    /// together — the barrier tap (meaningless when `isPersistent` is
    /// `true`, since a persistent sheet paints no barrier at all), the
    /// Escape key, and the system/Android back gesture — and additionally
    /// gates drag-to-dismiss (see **`canDismiss`** below for how that
    /// composes with `isPersistent`, and for why it does not infer its
    /// default from `actions` the way the dialog does). Defaults to `true`,
    /// preserving this method's original behaviour exactly.
    bool canDismiss = true,

    /// Optional semantic label for screen readers announcing the sheet.
    /// For modal sheets, this should describe the purpose and exit mechanism
    /// (e.g., "Choose an option. Press Escape to close."). Required when
    /// [isPersistent] is `false` to announce the modal dialog role and
    /// communicate the exit path — if not provided, no dialog semantics are
    /// added, preventing a focus trap without announcement. Ignored for
    /// persistent sheets. Must be localized by the caller. Defaults to `null`.
    String? semanticLabel,

    /// Optional list of snap point fractions (0.0 to 1.0) in ascending order.
    /// Constraints are enforced by assertion at the call site: the list must
    /// not be empty, every value must lie within [minSize]..[maxSize], and
    /// values must be strictly ascending. Defaults to `[0.5, 0.95]`.
    List<double>? snapSizes,

    /// The fraction of the screen height the sheet initially occupies.
    /// Must be between [minSize] and [maxSize]. Defaults to `0.5`.
    double initialSize = 0.5,

    /// The minimum fraction of screen height the sheet can be dragged down
    /// to. Useful for showing a minimum indicator or handle. Defaults to
    /// `0.25`.
    double minSize = 0.25,

    /// The maximum fraction of screen height the sheet can occupy. Defaults
    /// to `0.95`, leaving minimal space for the status bar / app bar.
    double maxSize = 0.95,

    /// Whether to render a visual drag handle above the content. When `true`
    /// (default), the entire header region — not just the visible pill — is
    /// the drag target, more forgiving than a handle-only hit area on touch.
    bool showDragHandle = true,

    /// Whether the sheet wraps [builder]'s content in its own
    /// `SingleChildScrollView`. Defaults to `true`. Set to `false` when
    /// [builder] returns its own scrollable (a `ListView`/`GridView`) — see
    /// **`scrollable: false`** below.
    bool scrollable = true,
  });
}
```

---

## Usage Examples

### Simple Picker (Modal)

```dart
final selected = await LayrzBottomSheet.show<String>(
  context,
  semanticLabel: 'Choose an option. Press Escape to close.',
  builder: (context) => Column(
    mainAxisSize: MainAxisSize.min,
    children: options.map((o) => LayrzTappable(
      onTap: () => Navigator.of(context).pop(o),
      child: Text(o),
    )).toList(),
  ),
);
```

### Persistent, Non-Blocking Panel

```dart
LayrzBottomSheet.show<void>(
  context,
  isPersistent: true,
  showDragHandle: true,
  builder: (context) => _buildSupplementaryPanel(),
);
```

### An Actions Row

```dart
final confirmed = await LayrzBottomSheet.show<bool>(
  context,
  semanticLabel: 'Delete item? Press Escape to cancel.',
  builder: (context) => const Text('This cannot be undone.'),
  actions: [
    LayrzButton.cancel(labelText: 'Cancel', onTap: () => Navigator.of(context).pop(false)),
    LayrzButton.delete(labelText: 'Delete', onTap: () => Navigator.of(context).pop(true)),
  ],
);
// actions renders as a right-aligned row pinned below builder's content --
// it stays reachable even if builder scrolls, and does not on its own
// change canDismiss: this sheet is still dismissible by barrier/Escape/
// drag/back gesture unless canDismiss: false is also passed.
```

### Non-Dismissible (Answered Only Through `actions`)

```dart
// Barrier tap, Escape, drag-to-dismiss, and the back gesture are all
// blocked; the drag handle still renders and still resizes the sheet.
// The only way out is a tap on one of actions (or a button inside builder).
final confirmed = await LayrzBottomSheet.show<bool>(
  context,
  canDismiss: false,
  semanticLabel: 'Confirm the action.',
  builder: (context) => const Text('This action cannot be undone.'),
  actions: [
    LayrzButton.confirm(
      labelText: 'Confirm',
      onTap: () => Navigator.of(context).pop(true),
    ),
  ],
);
```

### A Caller-Owned Scrollable (`scrollable: false`)

```dart
LayrzBottomSheet.show<void>(
  context,
  scrollable: false,
  builder: (context) => ListView.builder(
    // No explicit controller — it inherits the sheet's drag/scroll handoff
    // via PrimaryScrollController automatically.
    itemCount: items.length,
    itemBuilder: (context, i) => Text(items[i]),
  ),
);
```

---

## Behavior

### Safe Area

The sheet's surface — its fill, rounded top corners (`r4`), and elevation shadow — paints edge-to-edge under the status bar and the Android navigation bar, matching the modern full-bleed Android look. Only the **content** is inset clear of those system bars, via a `SafeArea(left: false, right: false, ...)` wrapped around the content column, not the surface. `left`/`right` are left unhandled because the sheet is always full-width with no side notches to avoid.

This composes with the keyboard for free: `SafeArea`'s default `bottom: true` reads `MediaQuery.paddingOf`, which the engine already reports as zero for any edge the keyboard currently covers — unlike `viewPadding`, which holds the device's permanent inset regardless of the keyboard. So once the keyboard is up and covers the navigation bar, the bottom inset this `SafeArea` applies collapses to zero on its own; nothing here needs to know about the keyboard to avoid double-insetting on top of the keyboard handling described next.

### Keyboard Handling

When the on-screen keyboard opens, the sheet shrinks to the space remaining above it and pins itself there:

- The route's available height is reduced by `viewInsets.bottom`, and the inset is zeroed for the sheet's own subtree via `MediaQuery.removeViewInsets` — the same pattern `LayrzLayout` uses for keyboard handling (see [decision D65](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d65-layrzlayout-resizes-its-body-for-the-keyboard-scaffold-style)) — so a nested widget reading `viewInsets` itself does not double-count the same inset the sheet already consumed.
- The sheet is then pinned to fill that reduced space (`minChildSize == maxChildSize == 1.0` for as long as the keyboard is up), rather than staying at whatever fraction it happened to be at when the keyboard opened.
- **Expansion controls go inert while the keyboard is up** — there is nothing left to expand into, and `snapSizes` collapses to a single `[1.0]` point.
- **Drag-to-dismiss keeps working.** Suppressing expansion has nothing to do with taking away the ability to swipe the sheet away while typing: the drag handle switches to a separate dismiss-only gesture path (a raw pixel-distance threshold, since the sheet's own size is pinned and has no range left to drag within), so a deliberate downward swipe still closes the sheet.
- **Closing the keyboard restores the sheet's exact previous size** — not a snap to `maxSize`. The sheet's fractional size is captured the moment the keyboard opens (before pinning), and reapplied once the keyboard closes.

**Applies to persistent sheets too.** The keyboard handling has nothing to do with the barrier — it applies identically whether `isPersistent` is `true` or `false`.

### Dismissal and the Double-Pop Guard

A modal, dismissible sheet is dismissed by dragging the handle down past the lowest snap point, a barrier tap, Escape, or the system/Android back gesture — all of which call `Navigator.of(context).pop()`.

**Every one of those pop sites is guarded by `ModalRoute.of(context)?.isCurrent`** (via the shared `LayrzModalRoute.popIfCurrent` helper). The barrier stays mounted and hit-testable for the entire exit transition, including the slide-out animation — so a second fast tap during that window would otherwise call `pop()` on a route that is already popping. Under `go_router`, that throws (`currentConfiguration.isNotEmpty` trying to remove the last page off the stack, or `!_debugLocked` re-entering the Navigator mid-pop); in a plain `Navigator`, the unguarded version **silently dismissed the caller's own page underneath the sheet** in a release build, with no error to signal it. The same guard covers the barrier tap, the Escape key handler, both drag-to-dismiss paths (ordinary and keyboard-pinned), and the back-gesture `PopScope` below, for consistency across every pop site in the widget.

**Does not apply to persistent sheets** — there is no barrier, so there is nothing for a second tap to race against.

### `actions`

An optional `List<Widget>?` (typically `LayrzButton`s), rendered as a right-aligned row at the bottom of the sheet with spacing between them — matching `LayrzDialog.show`'s own `actions` slot's spacing, alignment, and position so the two components' action rows read as siblings rather than cousins. `null` (the default) renders nothing and changes no layout: the sheet's `Column` simply has no third child, identical to every existing caller before this parameter existed. An empty list (`actions: []`) behaves identically to `null`.

**Pinned below the scrollable content, never inside it.** `actions` is a sibling of the `Expanded` content area in the sheet's own `Column` — a third child, after the drag handle and the content — not nested inside whatever scroll view wraps `builder` (see `scrollable` below). A tall `builder` scrolls independently while `actions` stays fixed at the bottom and fully reachable, exactly mirroring how `LayrzDialog.show`'s own `title`/`actions` stay pinned outside its content's scroll view. Scrolling the `builder` content does not move the action row at all.

**Never pushed behind the on-screen keyboard.** The sheet's existing keyboard choreography — the shrink-and-pin behaviour described under **Keyboard Handling** above — operates on the whole `Column`, this row included, not only on the `Expanded` content. No actions-specific logic was needed to keep the row above the keyboard; it falls out of the sheet already treating its outer bounds as the thing to keep clear of the keyboard.

**Right-aligned**, matching the dialog's own treatment: buttons lay out left-to-right with spacing between them, the last one landing furthest right.

**Does not change `canDismiss`'s default.** See `canDismiss` below for why `actions` being present does not, on its own, make the sheet non-dismissible — unlike the dialog, where the equivalent inference does happen.

**An action's own callback dismisses the sheet even when `canDismiss: false`.** This is the "answered, not escaped" path — the deliberate, sole way out of a locked sheet, exactly as it is for a locked dialog's own `actions`.

### `canDismiss`

`canDismiss` governs whether the sheet can be dismissed by any route **other** than an explicit caller action (e.g. a tap on one of `actions`, or a button inside `builder` that pops the sheet itself). It gates three routes together — the barrier tap, the Escape key, and the system/Android back gesture (a real `PopScope`, described below) — and additionally gates drag-to-dismiss, described in its own subsection.

Defaults to `true`, preserving this method's original behaviour exactly: every existing caller keeps a freely-dismissible sheet with no change. Pass `false` for a sheet that must be answered through its own content (typically one of `actions`, or a button inside `builder`) rather than escaped, mirroring [LayrzDialog.show](LayrzDialog)'s `canDismiss` contract as closely as this component's shape allows.

**Unlike the dialog, `canDismiss` does not infer its default from `actions`.** `LayrzDialog.show` infers `canDismiss: false` whenever `actions` is non-null, because its `title`/`content`/`actions` slots (or the mutually-exclusive `child` escape hatch) are the *only* way to compose its body — `actions` being present is a strong, unambiguous signal that the dialog is decision-bearing. The sheet's `builder` is unconditionally present and freeform: a caller can already put buttons inside it whether or not they also pass `actions`, so "actions is non-null" is a much weaker signal here. Inferring `canDismiss: false` from it would surprise a caller who passed `actions` purely for the built-in right-aligned row styling, with no intention of locking every other exit. `canDismiss` therefore stays an explicit, caller-set flag on the sheet — defaulting to `true` rather than inferring `false` from anything: an opt-in flag, not an opt-out one.

**Composes with `isPersistent` on a separate axis, not collapsed into it.** `isPersistent` decides whether a barrier exists at all; `canDismiss` decides whether the routes that remain (Escape, the back gesture, and the barrier tap when one exists) are allowed to act:

| | `canDismiss: true` (default) | `canDismiss: false` |
|---|---|---|
| `isPersistent: false` (modal) | Barrier tap, Escape, drag, and back gesture all dismiss | Barrier still paints (page reads as non-interactive) but does not itself handle taps; Escape, drag, and back gesture are all blocked |
| `isPersistent: true` | No barrier to gate in the first place; Escape, drag, and back gesture still dismiss | No barrier; Escape, drag, and back gesture are all blocked — the sheet behaves like a fixed panel only its own content can close |

**Drag-to-dismiss is gated by this flag too.** A sheet marked non-dismissible would otherwise be trivially escaped by a downward swipe — the same problem `LayrzDialog.show`'s `canDismiss` solves for its close ("X") icon. When `false`, dragging past the lowest snap point (or, with the keyboard open, past the dismiss-only threshold) snaps the sheet back instead of dismissing it.

**The drag handle still renders — and still resizes the sheet — when `canDismiss: false`.** Unlike the dialog's X icon, which is suppressed entirely when non-dismissible, the handle's primary job is resizing across `snapSizes`/`minSize`/`maxSize`, which stays fully available; only the drag-past-the-end *dismissal* is disabled. Hiding a handle that still resizes correctly would remove a working affordance to avoid a secondary one — the visible-but-inert failure mode the dialog's X was avoiding does not apply here, since the handle-as-a-resize-control is not being aimed at anything it silently declines.

**The system/Android back gesture is gated by a real `PopScope`.** Prior to this parameter, the sheet had no back-gesture handling at all — despite an earlier version of this page's own doc comment claiming otherwise — so the back gesture always dismissed a modal sheet unconditionally. `canDismiss` now wires an actual `PopScope`: `canPop: canDismiss` lets the framework pop normally when `true` (identical to there being no `PopScope` at all), and intercepts the pop attempt with no side effect when `false` — the sheet simply stays open, exactly as a blocked barrier tap or Escape press already leaves it. This gate is read from `canDismiss` alone, **not** composed with `isPersistent`: a persistent, non-dismissible sheet still has no barrier to tap, but the back gesture is a keyboard/system-level route action independent of the barrier, so it is blocked the same way it would be for a modal sheet.

**There is no close ("X") button on a sheet, by design — non-dismissible or not, and regardless of `actions`.** A sheet is dismissed by swiping it down or tapping the barrier; an X icon is a dialog-shaped affordance ([LayrzDialog](LayrzDialog) grew one specifically because a centered panel has no edge to swipe), and it would be unnatural bolted onto a bottom-anchored sheet. `actions` is not a substitute for one either — it is an optional row the caller populates deliberately, not an automatic dismiss affordance, so a sheet with no `actions` and no builder-side button still has no icon rendered on its behalf. When `canDismiss` is `false`, the sheet is closed only through its own content (a tap on one of `actions`, or a button inside `builder`) — there is no icon to suppress, because none is ever rendered in the first place.

### `isPersistent`

| | Modal (`false`, default) | Persistent (`true`) |
|---|---|---|
| Barrier | Semi-transparent, blocks page interaction (when `canDismiss`) or painted-but-inert (when not) | None — page stays interactive |
| Escape dismisses | Only when `canDismiss` | No (there is no dismiss route to trigger) |
| Barrier tap dismisses | Only when `canDismiss` | N/A (no barrier) |
| Back gesture dismisses | Only when `canDismiss` | Only when `canDismiss` (independent of the barrier) |
| Double-pop guard | Applies | N/A (no barrier to double-tap) |
| Route semantics (`scopesRoute`/`namesRoute`) | Applied when `semanticLabel` is set | Never applied — persistent sheets are supplementary UI, not a modal route |
| Keyboard shrink/pin/restore | Applies | Applies |
| Drag-to-resize | Applies | Applies |
| Drag-to-dismiss | Only when `canDismiss` | Only when `canDismiss` |

### Always the Root Navigator

`LayrzBottomSheet.show` always pushes on the root navigator (`Navigator.of(context, rootNavigator: true)`) — this is intrinsic, not caller-configurable. There used to be a `useRootNavigator` parameter (mirroring the one `LayrzDialog.show` also used to have), but it was removed entirely: only one value was ever correct here. A sheet shown from a context whose nearest navigator is nested inside the page body — the canonical case being a `go_router` `ShellRoute`, which builds a `Navigator` for the routes it hosts, nested inside the page body — would otherwise land inside that page's own layout instead of covering the whole screen, with a barrier that does not cover chrome (such as a top bar) living outside the nested navigator. Every real call site needed the root navigator — every one of the showroom's own `.show()` call sites passed `useRootNavigator: true` before the removal — so there was no configuration left to get wrong.

`LayrzScaffoldShell` no longer has anything to pass for this when presenting its narrow-band detail sheet — see [LayrzScaffoldShell](LayrzScaffoldShell) for the consumer-side account of the same change.

### `scrollable`

Defaults to `true`, which wraps `builder`'s content in the sheet's own `SingleChildScrollView` and attaches the drag/scroll-handoff `ScrollController` to that wrapper — a non-scrolling `builder` (e.g. a `Column`) needs no changes to work under this default.

Set to `false` when `builder` returns its own scrollable (a `ListView` or `GridView`): a same-axis scrollable nested inside the sheet's own `SingleChildScrollView` is given unbounded height by its parent and asserts (`Vertical viewport was given unbounded height`). With `scrollable: false`, the sheet instead hands its `ScrollController` down via `PrimaryScrollController` (covering every platform, not just mobile) — a **vertical** scrollable in `builder` that sets no `controller` of its own picks it up automatically, giving it the sheet's drag/scroll handoff without an explicit wire-up. A caller that wants a different controller (e.g. to also read its own scroll offset) passes one explicitly, which opts that scrollable out of inheriting the sheet's. A **horizontal** scrollable never inherits it regardless of this flag. If `builder` nests a second vertical scrollable inside the first, only the outer one inherits — the inner one scrolls independently, with no drag handoff of its own.

### Accessibility

- Focus moves into the sheet on open (`FocusScope.of(context).autofocus`) and returns to the invoker on close.
- Escape dismisses modal, dismissible sheets (guarded the same way as every other pop site — see above); blocked when `canDismiss` is `false`.
- The system/Android back gesture dismisses a dismissible sheet via a real `PopScope`; blocked the same way when `canDismiss` is `false` — see `canDismiss` above.
- Reduce-motion is respected: the slide transition is shortened or skipped entirely when `MediaQuery.of(context).disableAnimations` is `true`.
- The drag is never the only route to content — the initial size shows the primary content, and content scrolls independently of the drag.
- When `isPersistent` is `false` and `semanticLabel` is supplied, the sheet is wrapped in `Semantics(scopesRoute: true, namesRoute: true, explicitChildNodes: true)`, announcing the modal dialog role to screen readers. With no `semanticLabel`, no dialog semantics are added at all, rather than announcing an unlabeled route — this avoids a focus trap with nothing to announce.

---

## Placement in the UI

`LayrzBottomSheet` is used by:
- `LayrzScaffoldShell` — the narrow-band (sm/xs) detail sheet
- `LayrzSelectInput`, `LayrzDurationInput`, `LayrzComboBoxInput` — the compact-viewport (`context.isCompact`) presentation of their selection surface, in place of `LayrzAnchoredPanel` on desktop

---

## LayrzBottomSheetScope

`LayrzBottomSheetScope` is a public `InheritedWidget`, automatically installed by `LayrzBottomSheet` around its own content — consumers rarely construct it directly.

```dart
class LayrzBottomSheetScope extends InheritedWidget {
  const LayrzBottomSheetScope({super.key, required super.child});

  /// Returns the nearest [LayrzBottomSheetScope] above [context], or `null`
  /// when [context] is not inside a [LayrzBottomSheet].
  static LayrzBottomSheetScope? maybeOf(BuildContext context);
}
```

`LayrzBottomSheetScope.maybeOf(context)` returns non-null exactly when the calling context sits somewhere inside a `LayrzBottomSheet` — it is how a descendant widget adapts its own layout for the sheet's unbounded height, without `LayrzBottomSheet`'s caller having to thread a flag down through every intermediate wrapper by hand.

**Why it exists:** `LayrzBottomSheet` hands its `builder` an *unbounded* height (its content sits inside a `SingleChildScrollView`), while other presentations of the same content — e.g. `LayrzScaffoldShell`'s wide/folded side-by-side detail pane — hand it a *bounded* box instead. A widget that needs to lay out differently in the two cases calls `LayrzBottomSheetScope.maybeOf` to tell them apart. [LayrzDetailScaffold](LayrzDetailScaffold) is the primary consumer of this: it switches between an `Expanded` (bounded pane) and a `Flexible` (unbounded sheet) body wrap based on this exact check.

Because this is an `InheritedWidget`, `dependOnInheritedWidgetOfExactType` walks up the element tree regardless of how many wrapper widgets sit in between — detection still works even when a caller's own `builder` returns some other widget (e.g. a form) that itself builds the widget that cares, one or more levels down.

`updateShouldNotify` always returns `false`: whether a given subtree is inside a sheet never changes across that subtree's own lifetime, so the scope never triggers a rebuild on its own.

---

## Related

- [LayrzAnchoredPanel](LayrzAnchoredPanel) — the desktop counterpart used by the same picker inputs
- [LayrzDialog](LayrzDialog) — the sibling modal surface sharing `LayrzModalRoute`; its `canDismiss` contract is the model this sheet's own `canDismiss` mirrors as closely as its shape allows
- [LayrzScaffoldShell](LayrzScaffoldShell) — the narrow-band detail sheet consumer
- [LayrzLayout](LayrzLayout) — shares the keyboard-resize pattern (D65)
- **Repo**: [D65 — LayrzLayout Resizes Its Body for the Keyboard, Scaffold-Style](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d65-layrzlayout-resizes-its-body-for-the-keyboard-scaffold-style)

---

**Last updated**: 2026-08-27
**Status**: Shipped (0.0.14)
