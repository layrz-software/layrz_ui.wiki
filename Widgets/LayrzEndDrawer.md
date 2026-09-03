# LayrzEndDrawer

A Material-free, right-edge, fixed-width modal drawer for presenting content that needs more room than an anchored panel, with an optional pinned action row and an optional visible title.

**Metadata**
Mirrors: None (new component for layrz_ui)
Phase: M4 (Pickers)
Domain: Overlays and Pickers
Primitive: `LayrzModalRoute` (the same base `LayrzBottomSheet` and `LayrzDialog` build on)
**Status: Shipped.**

---

## Overview

`LayrzEndDrawer` is a static-method surface — there is no widget to construct, only `LayrzEndDrawer.show<T>()`, which pushes a route and returns a `Future<T?>` that completes with whatever value the drawer's content passes to `Navigator.pop`, or `null` if the drawer is dismissed without one.

It is the **desktop container** (`>= 960px`) for every date/time picker in the library (`LayrzDateInput`, `LayrzDateRangeInput`, `LayrzTimeInput`, `LayrzTimeRangeInput`, `LayrzDateTimeInput`, `LayrzDateTimeRangeInput`, `LayrzMonthInput`, `LayrzMonthRangeInput`), plus `LayrzDurationInput`, `LayrzSelectInput`, and `LayrzComboBoxInput`. Below `960px`, every one of those widgets falls back to [`LayrzBottomSheet`](LayrzBottomSheet) instead — `LayrzEndDrawer` is the desktop-only half of that pairing. [`LayrzSearchInput`](LayrzSearchInput) is the one holdout in the input family that stays on [`LayrzAnchoredPanel`](LayrzAnchoredPanel).

**Origin (DESIGN-98).** `LayrzEndDrawer` is the public promotion of what was briefly a picker-only, library-private `LayrzPickerDrawer` (DESIGN-49). The maintainer's own words, against the picker drawer's Cancel/Clear/Save footer sitting inside a container too short for it: *"Be like the BottomSheet and Dialog, place actions slot, this way we can set sticked to end."* His screenshot showed the calendar and its footer both crammed into the top ~35% of the drawer with a large empty gap below — the footer was composed as an ordinary trailing child of the scrolling body, so it only ever sat directly under short content instead of at the drawer's own bottom edge. `actions` fixes that structurally: it is a sibling of the scrollable body, not nested inside it, so it always renders flush with the drawer's bottom edge regardless of how short the content is, exactly like `LayrzDialog`'s and `LayrzBottomSheet`'s own action rows.

A previous revision of the picker-private drawer argued against promoting it to a public component at all: *"nothing outside the picker family needs an end-drawer yet, and shipping a public component nobody has reviewed for the general case is a bigger commitment than this fix calls for."* DESIGN-98 reverses that call explicitly, asking that every date-related input — including the three that previously committed on tap through `LayrzAnchoredPanel` and had no footer at all (`LayrzDateInput`, `LayrzTimeInput`, `LayrzMonthInput`) — move onto it with an actions row. See [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values) for the full record of what changed across the picker family as a result.

**Built from `LayrzModalRoute`**, exactly as `LayrzBottomSheet` and `LayrzDialog` are — this gets barrier handling, reduce-motion support, and the double-pop guard for free, keeping this drawer's own code limited to what genuinely differs (slide-from-right transition, fixed width, no drag handle, no snap sizes).

---

## API Structure

### `LayrzEndDrawer.show<T>()`

```dart
class LayrzEndDrawer {
  /// The drawer's fixed width in logical pixels.
  static const double width = 420.0;

  /// Shows the drawer and returns the result.
  ///
  /// Returns a `Future<T?>` that completes with the value passed to
  /// [Navigator.pop] in the drawer, or `null` if the drawer is dismissed
  /// without a value (barrier tap, Escape, or the system/Android back
  /// gesture).
  static Future<T?> show<T>(
    BuildContext context, {
    /// Builds the drawer's scrolling content. The builder receives the
    /// drawer's own [BuildContext].
    required WidgetBuilder builder,

    /// Optional list of widgets (typically `LayrzButton`s), rendered in a
    /// row pinned to the drawer's bottom edge, right-aligned with spacing
    /// between them — matching `LayrzDialog`'s and `LayrzBottomSheet`'s own
    /// `actions` slot's spacing, alignment, and position. `null` (the
    /// default) renders nothing and changes no layout.
    List<Widget>? actions,

    /// Whether the drawer can be dismissed by any route other than one of
    /// its own [actions] — the barrier tap, the Escape key, and the
    /// system/Android back gesture all read this single value. `null` (the
    /// default) infers from [actions]: dismissable when [actions] is `null`
    /// or empty, not dismissable when [actions] is a non-empty list.
    bool? canDismiss,

    /// Names the drawer's route for screen readers. Required in practice —
    /// without it no dialog/route semantics are added at all. Must be
    /// localized by the caller.
    String? semanticLabel,

    /// Optional visible title, rendered above the scrolling [builder]
    /// content — styled with `LayrzTextTheme.headline` and left-aligned,
    /// mirroring `LayrzDialog`'s own `title` slot. `null` (the default)
    /// renders nothing.
    Widget? title,
  });
}
```

---

## Usage Examples

### A Save/Cancel Picker

```dart
await LayrzEndDrawer.show<void>(
  context,
  semanticLabel: 'Choose a date',
  title: Text('Start date'),
  builder: (context) => MyPickerSurface(),
  // `actions` is a separate parameter from `builder`, built at the SAME
  // call site as `show` itself -- so a naive `onTap: () =>
  // Navigator.pop(context)` here would close over the CALLER's own
  // `context` (e.g. the anchor field's), not one inside this drawer's
  // route. `Builder` below supplies a `context` genuinely inside this
  // drawer's route.
  actions: [
    Builder(
      builder: (drawerContext) => Row(
        mainAxisSize: MainAxisSize.min,
        children: [
          LayrzButton.cancel(
            labelText: 'Cancel',
            onTap: () => LayrzModalRoute.popIfCurrent(drawerContext),
          ),
          LayrzButton.save(
            labelText: 'Save',
            onTap: () => LayrzModalRoute.popIfCurrent(drawerContext),
          ),
        ],
      ),
    ),
  ],
);
```

### No Actions (Tap-to-Commit Selection)

```dart
// LayrzSelectInput's desktop path: picking an item IS the decision, so
// there is no Save to gate behind -- `actions: null` also means the
// drawer's own `canDismiss` inference stays dismissable.
final result = await LayrzEndDrawer.show<LayrzSelectItem<T>?>(
  context,
  title: widget.labelText != null ? Text(widget.labelText!) : null,
  builder: (context) => LayrzSelectInputSurface(/* ... */),
);
```

---

## Behavior

### Fixed 420px Width

`LayrzEndDrawer.width` is `420.0` — chosen to comfortably fit a calendar grid alongside two time-field clusters without either needing to shrink, the same requirement that drove `LayrzPickerDrawer`'s original DESIGN-49 sizing, carried over unchanged by this promotion. This is narrower than the pre-DESIGN-98 anchored panels used to render on a wide field (which tracked the anchor's own width, sometimes 900px+) — several pickers' shared field layouts (e.g. the time-fields panel) now solve to **one field per row** at this width rather than fitting three or four side by side; see [`LayrzTimeInput`](LayrzTimeInput)'s and [`LayrzDurationInput`](LayrzDurationInput)'s own pages for the specifics.

### `actions` — Pinned to the Bottom Edge, Never Inside the Scrolling Content

`actions` is a sibling of the `Expanded` scroll view wrapping `builder`, not composed into `builder`'s own returned widget tree. This is the structural fix for the maintainer's original report: a short `builder` no longer leaves an empty gap below the action row, because the row is anchored to the drawer's own bottom edge rather than to the bottom of whatever content happens to render above it. A tall `builder` scrolls independently above the row without ever pushing it off-screen.

### `canDismiss` — Inferred from `actions`, Unless Overridden

`canDismiss ?? (actions == null || actions.isEmpty)` — computed once as a single source of truth for every non-action dismissal route (barrier, Escape, and the system/Android back gesture), mirroring `LayrzDialog.show`'s identical inference: dismissable (`true`) when `actions` is `null` or empty (nothing to lose), not dismissable (`false`) when `actions` is a non-empty list (a decision-bearing surface should be answered through its actions, not escaped around them).

**Every picker in this batch overrides this back to `true` explicitly, even with `actions` present.** A picker's Cancel/Escape/barrier tap are all equally safe "discard the draft" gestures — distinct from `LayrzDialog`'s "answered, not escaped" contract, which is about a *decision* being skipped. Escape=Cancel specifically is required by every picker test in this batch, so `LayrzDateInput`, `LayrzTimeInput`, `LayrzMonthInput`, and every range/datetime/duration picker all pass `canDismiss: true` explicitly at their own `_openDesktopDrawer` call sites, reopening the barrier/Escape/back-gesture routes that the default inference would otherwise have closed off.

### `title` — a Real, Separate Slot, Not a Restyle of `semanticLabel`

`semanticLabel` only ever reaches a screen reader, as `Semantics.label` — no caller had any way to put visible title text in the drawer before this parameter existed. `title` renders above the scrolling `builder` content, styled with `LayrzTextTheme.headline`, left-aligned, mirroring `LayrzDialog`'s own title row in both styling and spacing.

**A caller that previously relied on some other widget's own caption-styled `labelText` rendering inside its `builder` content to stand in for a title should switch to this slot instead of stacking both** — passing both usually reads as a duplicate title, not a title plus a caption. Every picker in this batch passes `title: widget.labelText != null ? Text(widget.labelText!) : null`, falling back to `semanticLabel: hintText` only when there is no visible title to announce (avoiding a doubled screen-reader announcement).

### Escape Reverts a Pending Save

Pressing Escape dismisses the drawer exactly like the barrier tap or `Navigator.pop` does — the surface never treats Escape as "confirm", only as "cancel", mirroring `LayrzBottomSheet`'s and `LayrzAnchoredPanel`'s identical contract.

### Involuntary Close Discards the Draft

`Navigator.push` always builds a fresh content subtree (and therefore a fresh `builder` subtree) on every call to `show` — unlike `LayrzAnchoredPanel`'s `RawMenuAnchor`, which keeps a single overlay entry alive and merely toggles its visibility, a route push tears the whole subtree down on pop and builds an entirely new one on the next push. So the surfaces this drawer hosts need no `ValueKey`/generation-counter trick to force reconstruction — every open already starts a fresh `State`, the same guarantee `LayrzBottomSheet` already relies on for its own callers.

### `<960px` Still Uses `LayrzBottomSheet`

This drawer is the desktop container only — every caller keeps its own `context.isCompact` branch that opens a bottom sheet unchanged. That branching lives in each input widget, not here.

### Accessibility

- Focus moves into the drawer on open (`FocusScope.of(context).autofocus`).
- Escape dismisses when `canDismiss` is `true` (see above); blocked otherwise.
- The system/Android back gesture is gated by a real `PopScope`, mirroring `canDismiss` exactly.
- Reduce-motion is respected via `LayrzModalRoute.resolveAnimation`.
- When `semanticLabel` is supplied, the drawer is wrapped in `Semantics(scopesRoute: true, namesRoute: true, explicitChildNodes: true)`.

---

## Placement in the UI

`LayrzEndDrawer` is used by:
- `LayrzDateInput`, `LayrzDateRangeInput`, `LayrzTimeInput`, `LayrzTimeRangeInput`, `LayrzDateTimeInput`, `LayrzDateTimeRangeInput`, `LayrzMonthInput`, `LayrzMonthRangeInput` — the desktop (`>= 960px`) presentation of every date/time picker's selection surface
- `LayrzDurationInput` — the desktop presentation of its unit-field panel, with a pinned Cancel/Reset/Save row
- `LayrzSelectInput` — the desktop presentation of its item list, with no `actions` row
- `LayrzComboBoxInput` — the desktop presentation of its suggestion surface, with no `actions` row

---

## Related

- [LayrzBottomSheet](LayrzBottomSheet) — the compact-viewport (`context.isCompact`) counterpart every one of these same callers falls back to
- [LayrzDialog](LayrzDialog) — the sibling modal surface sharing `LayrzModalRoute`; this drawer's `title`/`actions` slots and `canDismiss` inference mirror its contract
- [LayrzAnchoredPanel](LayrzAnchoredPanel) — the desktop container this drawer replaced for the picker family; still used by `LayrzSearchInput`
- [LayrzDateInput](LayrzDateInput), [LayrzSelectInput](LayrzSelectInput), [LayrzDurationInput](LayrzDurationInput), [LayrzComboBoxInput](LayrzComboBoxInput) — consumer-side accounts of this container's adoption
- **Repo**: [D76 — Amendment to D75: DESIGN-98 Promotes `LayrzEndDrawer`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)

---

**Last updated**: 2026-09-02
**Status**: Shipped
