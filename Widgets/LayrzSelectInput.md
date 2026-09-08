# LayrzSelectInput

Single-value selection field with searchable dropdown list surface.

> **Specification Status**: `LayrzSelectInput` has **shipped** and is implemented at
> `lib/src/inputs/src/select/select_input.dart` (+ `select_input_surface.dart`,
> `select_item.dart`). Every section below describes the actual, current implementation.

## Shipped behavior: container (DESIGN-98, superseded by a later dialog/header redesign)

**Desktop opens a dialog via [`LayrzResponsiveModal.show`](LayrzResponsiveModal), not the
now-deleted `LayrzEndDrawer`.** Before DESIGN-98, the desktop surface opened through
`LayrzAnchoredPanel` with `coverAnchor: true` and `widthPolicy: matchAnchor` (the "elevated field"
illusion, DESIGN-145) — the panel appeared exactly on top of the closed field, same position and
width. DESIGN-98 first moved the desktop path onto `LayrzEndDrawer`; that drawer has since been
removed entirely, and the desktop path now opens `LayrzResponsiveModal`'s `LayrzDialog` branch (the
maintainer reported the "elevated field" overlay "kinda weird" after live usage). The surface
renders a `LayrzPickerDialogHeader` (the field's `labelText` as the title, an inline dense search
field, and a single close "X") above the item list — see the search section below. **No `actions`
row**: unlike the eight date/time pickers, picking an item is itself the decision — there is no
separate value to compose across multiple fields before committing, so a Save button below the
list would be pure friction. `actions: null` also means `LayrzResponsiveModal.show`'s own
`canDismiss` inference stays dismissable (nothing pinned to lose), so no override is needed here
the way every Save-carrying picker needs one.

## Shipped behavior: selection surface height and layout (supersedes DESIGN-40's 300px cap)

**Bigger dialog, pinned header, scrolling list only.** The desktop dialog uses an enlarged
`LayrzDialogConfig(maxWidth: 600, maxHeight: 760)` (roomier than the `480×640` default), and
`LayrzSelectInputSurface` no longer imposes any height cap or `SingleChildScrollView` of its own —
its root `Column` is exactly: the pinned header row (title, inline search, close — never scrolls),
a divider, and an `Expanded`-wrapped `ListView` that is the only scrolling region, bounded by the
dialog's own `maxHeight`. This replaces the earlier DESIGN-40 rule (`height = min(content, 300.0)`,
enforced via a `ConstrainedBox`/`SingleChildScrollView` pairing at the drawer call site) entirely —
there is no remaining 300px cap anywhere in this widget.

On mobile (compact viewports), the sheet branch is configured with
`LayrzBottomSheetConfig(scrollable: false)` so the same pinned-header/scrolling-list shape applies
there too, rather than the sheet's own default scrollable being a second, competing scroll owner.

## Shipped behavior: focus node wiring (DESIGN-144)

`LayrzSelectInput.focusNode` (optional; an internal node is created and disposed when omitted)
is attached to the focus tree on both platforms:

- **Desktop and mobile alike**: the field's anchor content is wrapped in `Focus(focusNode: ...)`.
  Before DESIGN-98 moved the desktop path off `LayrzAnchoredPanel` (first onto the now-deleted
  `LayrzEndDrawer`, and since onto `LayrzResponsiveModal`'s dialog), the desktop path additionally
  forwarded the same node as `LayrzAnchoredPanel.childFocusNode` so focus returned to the field
  when the panel closed — both the drawer and the dialog are pushed [`Navigator`] routes rather
  than an anchored overlay, so that hand-off is no longer needed; popping the route already
  returns focus the normal way.

A caller-supplied `FocusNode` is therefore genuinely usable — calling `.requestFocus()` on it
results in `.hasFocus == true` — on both platforms.

## Shipped behavior: the error footer is never gated on the label

`errors` renders its footer independent of whether `labelText` is set. An earlier version rendered
the label and the error/counter footer together, conditionally, so a field with `errors` set but no
`labelText` showed no error text at all. The label row alone is now conditional on `labelText`; the
footer always renders when it has something to show.

## Shipped behavior: the field is never the searcher, on either `enableSearch` value (DESIGN-145)

**This revises and supersedes an earlier DESIGN-40/144 design** in which the field itself became
editable and hosted the search query directly. That design shipped briefly and was reverted:
DESIGN-98's move of the desktop surface from an "elevated field" `LayrzAnchoredPanel` overlay to a
(now also superseded) drawer removed the reason the field needed to double as the searcher in the
first place, and DESIGN-145 reverted the field to read-only across the board.

**Current, shipped behavior:**

- **The field is always read-only**, on both `enableSearch: true` and `enableSearch: false`. It
  never accepts typed input and never hosts a query itself.
- **Search lives entirely in the opened surface** (`LayrzSelectInputSurface`), not in the field.
  When `enableSearch` is `true` (the default), the surface renders a dense, borderless search field
  inline in its own header row (title | search | close "X"), pinned above the item list — always
  visible while only the list scrolls; typing there filters the list live. When `enableSearch` is
  `false`, the header row has no search field at all — arrow keys alone navigate the list.
- **The field self-displays from internal state.** A pick updates the field's own displayed value
  (`_displayedValue`) immediately, whether or not the caller feeds an updated `value` back on the
  next build. A caller-supplied `value` change is still honored — it reconciles the internal
  display state — but is no longer required for a pick to be visible.
- **The dropdown chevron renders as an external sibling to the chrome**, never inside `suffixSlot`,
  following `LayrzNumberInput`'s step-button composition (chrome with `showBorder: false` /
  `borderRadius: BorderRadius.zero`, plus an outer container drawing the unified border). A
  caller-supplied `suffixIcon`/`suffix`/`suffixText` never displaces the chevron and vice versa —
  both always render together.
- **When `canUnselect` is true and an item is selected**, a clear ("unselect") affordance
  renders between the field's content and the dropdown chevron. Tapping it clears the selection
  directly and calls `onChanged` with `null`, independent of whether `items` contains an explicit
  null-value entry.

**The field's display has exactly two states:**

1. **Nothing selected** — renders `hintText` (if set) via the shared chrome's own hint rendering.
2. **An item selected** — renders the selected item's own [`LayrzSelectItem.child`](#shipped-behavior-layrzselectitem-reduced-to-three-fields-breaking)
   widget — icon, formatting, and all. Not a degraded plain-text label: whatever the item renders
   in the list, it renders identically in the field. This is overlaid on top of the (always-empty)
   `LayrzEditableField`, which stays present only because the shared chrome plumbing requires a
   controller; it is never fed the item's text.

## Shipped behavior: `LayrzSelectItem` reduced to three fields (BREAKING)

**DESIGN-142.** `LayrzSelectItem<T>` is reduced to exactly three fields:

```dart
class LayrzSelectItem<T> {
  final T? value;
  final Widget child;
  final Set<String> searchableStrings;
}
```

- **`labelText` is gone entirely.** There is no string anywhere on this type anymore.
- **`child` is now required**, not optional — it is the item's **only** presentation, in every
  surface that renders it (the dropdown list, a bottom sheet, and the field itself while idle —
  see mode 1 above). A caller migrating from `labelText` supplies `child: Text('...')` instead.
- **`searchableAttributes` is renamed `searchableStrings`**, same shape and semantics, and now the
  **only** thing search matches against — there is no `labelText` fallback to match on anymore.
  A caller that wants the visible text to also be searchable must put it in `searchableStrings`
  explicitly (it is no longer implied by what `child` happens to render).

This is the same principle already established for the surface's presentation, taken to its
conclusion: the item defines its own look, in the list and in the field alike, and search is a
fully separate concern driven only by explicit strings — which means an item can be found by text
that never appears on screen at all (an internal code, an alternate spelling, a category tag).

**The item's `child` renders under the theme's body text style, forced explicitly** (via
`DefaultTextStyle(style: tokens.typography.body, ...)`) at every render site — both the surface's
list row and the field's idle display. This matters because `child` is now the *only* way an item
presents itself, so it must render correctly regardless of what ambient `DefaultTextStyle` happens
to be in scope at that exact point in the tree (a real risk in test harnesses, embedded previews,
or any future context that isn't a full `LayrzApp`).

**A trap this reduction creates — read this before building a `child`:** the forced
`DefaultTextStyle` only reaches widgets that actually *inherit* it. `Text` and `Text.rich` do;
the raw `RichText` widget does not — it paints its `TextSpan`'s own style only, and a `TextSpan`
with no explicit color renders with no color, which the rendering engine then paints solid white
regardless of theme. **Use `Text.rich`, never `RichText` directly**, whenever a `child` needs
multiple styled runs (e.g. an icon glyph plus a name) — same `TextSpan` API, but it applies the
ambient style the way a plain `Text` does. The showroom's select demo (`Custom Item Child` section)
demonstrates the correct pattern.

**Accessibility migration note:** `LayrzRadioInput`'s options previously announced
`LayrzSelectItem.labelText` as an explicit `Semantics(label: ...)`, with the presentation `Text`
excluded from semantics to avoid double-announcing. With `labelText` gone, the explicit label and
the exclusion are both removed — `child`'s own semantics (a plain `Text`, in the common case) now
merge upward into the option's semantics node instead, producing the identical single
announcement. **A `child` with no inherent text semantics (icon-only, a color swatch, etc.) now
announces with no name at all**, unless the caller wraps that `child` in its own
`Semantics(label: '...')`. This is a real reduction in default accessibility coverage for that
case — it does not affect any shipped demo or test today, but any new icon-only item needs an
explicit label from its own `child` to stay announced.

**The whole chrome stays tappable, matching pre-redesign behavior.** `LayrzEditableField`'s own tap
handling only claims the text content's own hit region (the same limitation documented on
`LayrzComboBoxInput`, which shares the underlying editable-field primitive) — left alone, that would
have narrowed the field's clickable area to the text strip, so tapping the floating label or any
other chrome padding would silently do nothing. A `LayrzTappable` fallback wraps the chrome region
(fully transparent, so it adds no visual tint on top of the chrome's own state-driven styling) and
opens the surface for a tap anywhere else in the chrome, while a tap on the text itself still places
the cursor, a drag across it still selects a range, and a long-press still shows touch selection
handles.

## Metadata

| Property | Value |
|---|---|
| **Mirror** | `ThemedSelectInput<T>` |
| **Phase** | M3 Inputs |
| **Domain** | Inputs |
| **SDK Primitive** | Composes `LayrzInputChrome` + `LayrzEditableField` directly, with [`LayrzResponsiveModal`](LayrzResponsiveModal) resolving to `LayrzDialog` (desktop) / `LayrzBottomSheet` (mobile) for the selection surface |

## Conformance

`LayrzSelectInput` conforms to the [Input Contract](Input-Contract). It composes `LayrzInputChrome`
and the shared `LayrzEditableField` primitive directly (the same primitive `LayrzComboBoxInput` and
`LayrzNumberInput` use) — always read-only, on every `enableSearch` value — and opens a selection
surface on tap. The entire contract applies: labels, prefix/suffix, help affordance, focus
management, padding, and validation error display.

## Value Type and Selection Surface

- **Value type**: Generic `T` — any comparable type
- **Selection surface**: A list, filterable by the surface's own internal query when `enableSearch`
  is true (see the read-only-field section above — search never lives in the field itself)
- **Summary display**: The field self-displays the selected item's `child` widget from its own
  internal state; unselected state shows the hint
- **Item support type**: `LayrzSelectItem<T>` — `value`, `child`, `searchableStrings` (see the
  item-reduction section above; no relation to layrz_theme's `ThemedSelectItem<T>` shape anymore)

## Constructor Parameters

`LayrzSelectInput<T>({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `items` | `List<LayrzSelectItem<T>>` | Required. |
| `value` | `T?` | Currently selected value. |
| `onChanged` | `void Function(LayrzSelectItem<T>?)?` | Fires on pick or clear. |
| `enableSearch` | `bool` | Default `true`. See the read-only-field section above. |
| `canUnselect` | `bool` | Default `false`. Shows a clear affordance when true and something is selected. |
| `filter` | `bool Function(String query, LayrzSelectItem<T> item)?` | Overrides `LayrzSelectItem.matches`. |
| `emptyListText` | `String?` | Falls back to `LayrzUiL10n.selectEmpty`. |
| `labelText`, `hintText`, `isRequired` | — | Standard [Input Contract](Input-Contract) fields. |
| `prefixIcon`/`prefix`/`prefixText`, `onPrefixTap` | — | Mutually exclusive prefix slot. |
| `suffixIcon`/`suffix`/`suffixText`, `onSuffixTap` | — | Mutually exclusive suffix slot — always free of the dropdown chevron (see above). |
| `helpTitleText`, `helpContentText` | `String?` | Two-part help tooltip. |
| `disabled` | `bool` | Default `false`. |
| `errors` | `List<String>` | Default `[]`. |
| `hideDetails` | `bool` | Default `false`. |
| `focusNode` | `FocusNode?` | Internal node created/disposed when omitted. |
| `dense` | `bool` | Default `false`. 10px padding compact / 6px otherwise; drops one level when `true`. |
| `itemExtent` | `double` | **Required.** Expected height of each row in the opened list. |

There is no `dialogConstraints`, `overrideHeightDialog`, `autoclose`, `autoSelectFirst`, or
`returnNullOnClose` — none of those parameters exist on the shipped widget.

---

**Last updated**: 2026-09-03 (DESIGN-156) — deleted the entire fictional pre-implementation
legacy section (the old "Deltas from the Input Contract" sketch's `LayrzSelectItem` fields `label`/
`icon`/`content`/`leading`/`onTap`/`searchableAttributes`, the constructor's `dialogConstraints`/
`itemExtent`/`overrideHeightDialog`/`autoclose`/`autoSelectFirst`/`returnNullOnClose`, and the
`ThemedSelectItem<T>` reference table) — none of it exists in the shipped widget. Also corrected the
"field is the searcher" section, which documented a DESIGN-40/144 design that DESIGN-145 reverted:
the field is always read-only on every `enableSearch` value; search lives entirely in the opened
surface, never in the field. **2026-08-25 (DESIGN-142, BREAKING)**: `LayrzSelectItem<T>` reduced to
`value`, `child`, `searchableStrings`; `labelText` is gone and `child` is now required as the item's
only presentation, rendered in the field itself while idle as well as in the surface's list; search
now matches only `searchableStrings`; also documents the `RichText`-vs-`Text.rich` trap and the radio
accessibility migration note. **2026-08-26 (v0.0.13)**: documented that the error footer is never
gated on `labelText` being non-null.
**2026-09-02 (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values))**:
desktop moved from `LayrzAnchoredPanel` to `LayrzEndDrawer` (no `actions` row — picking an item is
still the decision); the DESIGN-40 height cap is re-applied at the drawer call site via
`ConstrainedBox`+`SingleChildScrollView` rather than `LayrzAnchoredPanel.maxHeight`; the DESIGN-144
focus node no longer needs an anchored-panel `childFocusNode` hand-off.
**2026-09-07**: `LayrzEndDrawer` removed; desktop now opens `LayrzResponsiveModal`'s `LayrzDialog`
branch (`maxWidth: 600, maxHeight: 760`) with a `LayrzPickerDialogHeader` (title, inline dense
search, close "X") pinned above an `Expanded` scrolling list — the DESIGN-40 300px cap and its
`ConstrainedBox`/`SingleChildScrollView` pairing are both gone entirely.  
**Related documents**: [`Input Contract`](Input-Contract), [`LayrzResponsiveModal`](LayrzResponsiveModal), [`Component Catalog`](Component-Catalog), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Decisions`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D76
