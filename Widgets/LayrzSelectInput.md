# LayrzSelectInput

Single-value selection field with searchable dropdown list surface.

> **Specification Status**: `LayrzSelectInput` has **shipped** and is implemented at
> `lib/src/inputs/src/select/select_input.dart` (+ `select_input_surface.dart`). The sections
> below marked **Shipped behavior** describe the actual, current implementation and were
> corrected as part of DESIGN-40 (dropdown height rule), DESIGN-144 (focus node wiring), DESIGN-98
> (container change to `LayrzEndDrawer`), and the **BREAKING** field-as-searcher redesign below.
>
> Everything below that, starting at "Deltas from the Input Contract", is the **original
> pre-implementation design sketch** carried over from the `layrz_theme` migration plan. It
> predates the actual implementation and **does not match the shipped API** in several places
> (for example: the shipped surface is [`LayrzEndDrawer`](LayrzEndDrawer) on desktop / `LayrzBottomSheet` on
> mobile, not `RawDialog`; there is no `dialogConstraints`, `itemExtent`, `overrideHeightDialog`,
> `autoclose`, `autoSelectFirst`, or `returnNullOnClose`; `LayrzSelectItem<T>` now has only
> `value`, `child`, and `searchableStrings` — see the item-reduction section below — no `label`,
> `icon`, `leading`, `onTap`, or `isRemoved`). Reconciling the rest of this legacy sketch with the
> shipped widget is out of scope for DESIGN-40/144 and is left for a dedicated documentation pass.

## Shipped behavior: container (DESIGN-98)

**Desktop opens [`LayrzEndDrawer`](LayrzEndDrawer), not `LayrzAnchoredPanel`.** Before DESIGN-98,
the desktop surface opened through `LayrzAnchoredPanel` with `coverAnchor: true` and
`widthPolicy: matchAnchor` (the "elevated field" illusion, DESIGN-145) — the panel appeared exactly
on top of the closed field, same position and width. DESIGN-98 moved the desktop path onto the
drawer instead. **No `actions` row**: unlike the eight date/time pickers, picking an item is itself
the decision — there is no separate value to compose across multiple fields before committing, so
a Save button below the list would be pure friction. `actions: null` also means the drawer's own
`canDismiss` inference stays dismissable (nothing pinned to lose), so no override is needed here
the way every Save-carrying picker needs one.

## Shipped behavior: selection surface height (DESIGN-40)

The desktop selection surface follows one rule: **`height = min(content, 300.0)`, scroll past
300**. Originally enforced via `maxHeight: 300.0` passed to the `LayrzAnchoredPanel` that anchored
the surface; since DESIGN-98's move to `LayrzEndDrawer` (which offers no height cap or scroll view
of its own for its `builder` content), the same 300px cap is re-applied via a `ConstrainedBox` plus
its own `SingleChildScrollView` wrapped around the surface at the `_openDesktopDrawer` call site:

- If the filtered item list plus the search field fit in fewer than 300 logical pixels, the
  surface **shrinks to content** — it is never padded out to a fixed height.
- If content exceeds 300 logical pixels, the surface **clamps to exactly 300 and scrolls**.

The surface itself (`LayrzSelectInputSurface`) applies **no height cap of its own** — a second,
disagreeing cap inside the surface was the original defect (a fixed `SizedBox(height: 300)`
around a list separately limited to `LimitedBox(maxHeight: 300)`, which together overflowed by
the search field's height once enough items were present). The rule is applied exactly once, by
the caller.

On mobile (compact viewports), the surface has no height cap of its own either — it renders
inside `LayrzBottomSheet`, whose own scrollable is the single scroll owner for that path.

## Shipped behavior: focus node wiring (DESIGN-144)

`LayrzSelectInput.focusNode` (optional; an internal node is created and disposed when omitted)
is attached to the focus tree on both platforms:

- **Desktop and mobile alike**: the field's anchor content is wrapped in `Focus(focusNode: ...)`.
  Before DESIGN-98's move to `LayrzEndDrawer`, the desktop path additionally forwarded the same
  node as `LayrzAnchoredPanel.childFocusNode` so focus returned to the field when the panel
  closed — the drawer is a pushed [`Navigator`] route rather than an anchored overlay, so that
  hand-off is no longer needed; popping the route already returns focus the normal way.

A caller-supplied `FocusNode` is therefore genuinely usable — calling `.requestFocus()` on it
results in `.hasFocus == true` — on both platforms.

## Shipped behavior: the error footer is never gated on the label

`errors` renders its footer independent of whether `labelText` is set. An earlier version rendered
the label and the error/counter footer together, conditionally, so a field with `errors` set but no
`labelText` showed no error text at all. The label row alone is now conditional on `labelText`; the
footer always renders when it has something to show.

## Shipped behavior: the field is the searcher (BREAKING spec change)

**This is a deliberate, maintainer-directed change to the contract, not a bug fix.**
`LayrzSelectInput` was behaving correctly as specified before this change: it was a strictly
*controlled* component whose field rendered `value` directly, and a caller that did not feed an
updated `value` back after `onChanged` saw no visible update — the contract working as designed,
not a defect. The maintainer chose to change that contract anyway. See the CHANGELOG for the full
migration note.

**What changed:**

- **The field is now editable and is the searcher**, when `enableSearch` is `true` (the default).
  There is no longer a separate search box inside the opened surface — typing directly into the
  field filters the list live. The panel's own search field and its controllers are gone.
- **The field self-displays from internal state**, on both `enableSearch` values. A pick updates
  the field's own display immediately, whether or not the caller feeds an updated `value` back on
  the next build. A caller-supplied `value` change is still honored — it reconciles the internal
  state — but is no longer required for the pick to be visible.
- **`enableSearch: false` is still a pure picker** — not editable — but it now also self-displays
  from internal state rather than rendering `value` directly. It needs no mode logic of its own
  (not editable ⇒ no query ⇒ no idle/typing distinction), only the same self-display as the
  searchable path.
- **The dropdown chevron moved out of `suffixSlot` to an external sibling**, following
  `LayrzNumberInput`'s step-button composition (chrome with `showBorder: false` /
  `borderRadius: BorderRadius.zero`, plus an outer container drawing the unified border). Before
  this, a caller-supplied `suffixIcon`/`suffix`/`suffixText` silently displaced the chevron (and
  vice versa) — both slots are now always free for the caller, and the chevron always renders
  alongside whatever the caller supplies.
- **`LayrzInputChrome.readOnly` is now always `false`.** It was already inert before this change —
  its only consequence anywhere was the lock icon, itself suppressed via
  `suppressReadOnlyLock: true` — so this is a documentation correction as much as a behavior
  change. Non-editability (for `enableSearch: false`) now comes from the field's own `readOnly`
  configuration, not the chrome's.

**The field's display has four modes** (idle, typing, blur-revert, external-reconcile) when
`enableSearch` is `true`:

1. **Idle** — renders the selected item's own [`LayrzSelectItem.child`](#shipped-behavior-layrzselectitem-reduced-to-three-fields-breaking)
   widget — icon, formatting, and all. Not a degraded plain-text label: whatever the item renders
   in the list, it renders identically in the field.
2. **Typing** — shows the user's query as live `EditableText`, and filters the opened list by it.
3. **Blur with nothing picked** — reverts to rendering the selected item's `child`. This is the
   mode people forget: a query the user abandons without picking anything does not linger in
   the field.
4. **A caller-supplied `value` arriving mid-query** — reconciles the internal selection silently,
   without overwriting what the user is actively typing. The new value's `child` renders once the
   query resolves (a pick, or a blur-revert).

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
| **SDK Primitive** | Composes `LayrzInputChrome` + `LayrzEditableField` directly, with [`LayrzEndDrawer`](LayrzEndDrawer) (desktop) / `LayrzBottomSheet` (mobile) for the selection surface |

## Conformance

`LayrzSelectInput` conforms to the [Input Contract](Input-Contract). It composes `LayrzInputChrome`
and the shared `LayrzEditableField` primitive directly (the same primitive `LayrzComboBoxInput` and
`LayrzNumberInput` use) — editable when `enableSearch` is `true`, read-only when `false` — and opens
a selection surface on tap. The entire contract applies: labels, prefix/suffix, help affordance,
focus management, padding, and validation error display.

## Value Type and Selection Surface

- **Value type**: Generic `T` — any comparable type
- **Selection surface**: A list, filterable by the field's own query when `enableSearch` is true
- **Summary display**: The field self-displays the selected item's `child` widget from its own
  internal state (see the field-as-searcher section above); unselected state shows the hint
- **Item support type**: `LayrzSelectItem<T>` — `value`, `child`, `searchableStrings` (see the
  item-reduction section above; no relation to layrz_theme's `ThemedSelectItem<T>` shape anymore)

## Deltas from the Input Contract

### Item Definition: LayrzSelectItem<T>

`LayrzSelectInput` introduces a support type, `LayrzSelectItem<T>`, to represent each selectable item:

```dart
// Design sketch — illustrative only
class LayrzSelectItem<T> {
  /// Human-readable label displayed in the dropdown list.
  final String label;

  /// The value returned when this item is selected.
  final T? value;

  /// Optional icon displayed in the list and/or prefix.
  final IconData? icon;

  /// Optional custom widget displayed in the list (overrides icon and label).
  final Widget? content;

  /// Optional custom leading widget (e.g., avatar, thumbnail).
  final Widget? leading;

  /// Callback invoked when this item is tapped in the list.
  final VoidCallback? onTap;

  /// Attributes to include in search filtering (e.g., category, code).
  final Set<String> searchableAttributes;

  const LayrzSelectItem({
    required this.label,
    required this.value,
    this.icon,
    this.content,
    this.leading,
    this.onTap,
    this.searchableAttributes = const {},
  });
}
```

### Selection Behavior

```dart
// Design sketch — illustrative only
class LayrzSelectInput<T> extends StatefulWidget {
  /// List of items available for selection.
  final List<LayrzSelectItem<T>> items;

  /// Callback invoked when user selects an item.
  /// Receives the selected item or null if unselected.
  final void Function(LayrzSelectItem<T>?)? onChanged;

  /// Currently selected value (matched against LayrzSelectItem.value).
  final T? value;

  /// Whether to enable search filtering in the dropdown.
  final bool enableSearch;

  /// Whether to automatically close the dropdown after selection.
  final bool autoclose;

  /// Whether the user can deselect the current item (uncheck it).
  final bool canUnselect;

  /// Custom filter function for search.
  /// If null, performs case-insensitive label search.
  final bool Function(String searchText, LayrzSelectItem<T>)? filter;

  /// Text displayed when the filtered list is empty.
  final String? emptyListText;

  /// Constraints for the dropdown dialog size.
  final BoxConstraints dialogConstraints;

  /// Height of each list item (affects scrollable area).
  final double itemExtent;

  const LayrzSelectInput({
    required this.items,
    this.onChanged,
    this.value,
    this.enableSearch = true,
    this.autoclose = true,
    this.canUnselect = false,
    this.filter,
    this.emptyListText,
    this.dialogConstraints = const BoxConstraints(maxWidth: 500, maxHeight: 500),
    this.itemExtent = 50,
    // ... shared contract parameters (label, placeholder, prefix, suffix, etc.)
  });
}
```

### Inherits from Input Contract

All of the following are inherited from `LayrzTextInput`:
- **labelText** and **label** (mutually exclusive)
- **placeholder**
- **prefixIcon**, **prefixWidget**, **onPrefixTap** (mutually exclusive icon and widget)
- **suffixIcon**, **suffixWidget**, **onSuffixTap** (mutually exclusive icon and widget)
- **helpTitleText**, **helpContentText** (two-part help tooltip)
- **readOnly** — no longer accurate as "always true": see the field-as-searcher section above.
  The field is editable when `enableSearch` is true (the default) and read-only when false.
- **onTap** (opens the dropdown; can be overridden by caller if needed)
- **focusNode**, **controller** (focus and value management)
- **dense** (bool, default false) — `pd2`/10px by default, `pd1`/6px when true, identically on every viewport (`isCompact` no longer varies this). No `padding` override (D66)
- **disabled** and error display

## Reference: Current layrz_theme API

`ThemedSelectInput<T>` (source: `lib/src/inputs/src/general/select_input.dart`):

| Parameter | Type | Notes |
|---|---|---|
| `labelText` | `String?` | Label text (or use `label` Widget instead) |
| `label` | `Widget?` | Label widget (mutually exclusive with `labelText`) |
| `items` | `List<ThemedSelectItem<T>>` | List of selectable items |
| `value` | `T?` | Currently selected value |
| `onChanged` | `void Function(ThemedSelectItem<T>?)?` | Callback when item selected |
| `prefixIcon` | `IconData?` | Icon in prefix slot |
| `prefixText` | `String?` | Text in prefix slot |
| `onPrefixTap` | `VoidCallback?` | Prefix tap handler |
| `enableSearch` | `bool` | Enable search in dropdown (default: true) |
| `autoclose` | `bool` | Close after selection (default: true) |
| `canUnselect` | `bool` | Allow deselection (default: false) |
| `disabled` | `bool` | Disable the field (default: false) |
| `errors` | `List<String>` | Error messages (default: []) |
| `hideDetails` | `bool` | Hide error/helper text (default: false) |
| `hideTitle` | `bool` | Hide title in dropdown dialog (default: false) |
| `isRequired` | `bool` | Mark field as required (default: false) |
| `padding` | `EdgeInsets?` | Field padding |
| `filter` | `bool Function(String, ThemedSelectItem<T>)?` | Custom search filter |
| `dialogConstraints` | `BoxConstraints` | Dropdown dialog size |
| `itemExtent` | `double` | Height of each list item (default: 50) |
| `overrideHeightDialog` | `double?` | Override computed dialog height |
| `customChild` | `Widget?` | Replace entire input with custom widget |
| `returnNullOnClose` | `bool` | Return null if dialog closed without selection (default: false) |
| `autoSelectFirst` | `bool` | Auto-select first item on first render (default: false) |
| `translations` | `Map<String, String>` | i18n strings (cancel, save, search, empty messages) |
| `overridesLayrzTranslations` | `bool` | Use custom translations over defaults (default: false) |

`ThemedSelectItem<T>`:
- `label` (String): Item display label
- `value` (T?): Item value
- `icon` (IconData?): Icon to display
- `leading` (Widget?): Custom leading widget
- `content` (Widget?): Custom content (overrides label/icon/leading)
- `onTap` (VoidCallback?): Item tap callback
- `searchableAttributes` (Set<String>): Additional searchable text
- `isRemoved` (bool): Marks item as removed (for `canUnselect` flow)

## Dependencies and Blockers

- **LayrzTextInput** — must ship first; LayrzSelectInput composes it.
- **LayrzTooltip** — required for help affordances if using `helpTitleText` / `helpContentText`.
- **Material-free TextSelectionControls** — if LayrzTextInput requires copy/paste in read-only mode, this blocker applies.

## Open Questions

1. **Naming**: Is `LayrzSelectItem<T>` the correct name, or should it follow a different pattern (e.g., `SelectOption<T>`, `MenuItem<T>`)?

2. **Value update semantics**: When `value` changes externally, does the field automatically find and display the matching `LayrzSelectItem`, or is the caller responsible for keeping the value in sync with the items list?

3. **Dialog positioning**: Should the dropdown be smart-positioned (above/below based on available space), or always below the field?

4. **Custom item rendering**: Does `LayrzSelectItem.content` take precedence over `icon`, `leading`, and `label`, or are there specific rendering priorities?

5. **Search filtering**: If `filter` is not supplied, does it search all attributes (label + searchableAttributes), or label only?

6. **Unselect UI**: When `canUnselect` is true, how is the unselect action presented — a separate button, toggle behavior on the selected item, or both?

7. **Empty state text**: Is there a default empty-list message, or must the caller provide one?

8. **Keyboard navigation**: Are arrow keys, Enter, and Escape supported in the dropdown list for desktop?

---

**Last updated**: 2026-08-25 (DESIGN-142, BREAKING — `LayrzSelectItem<T>` reduced to `value`,
`child`, `searchableStrings`; `labelText` is gone and `child` is now required as the item's only
presentation, rendered in the field itself while idle as well as in the surface's list; search now
matches only `searchableStrings`; also documents the `RichText`-vs-`Text.rich` trap and the radio
accessibility migration note. Field-as-searcher redesign (the field is now the searcher,
self-displays from internal state on both `enableSearch` values, the dropdown chevron moved to an
external sibling, and `LayrzInputChrome.readOnly` is now always `false`) and DESIGN-40 / DESIGN-144's
selection surface height rule and focus node wiring remain as previously corrected; the remaining
pre-implementation sections are unchanged and still need a full documentation pass). **2026-08-26
(v0.0.13)**: documented that the error footer is never gated on `labelText` being non-null.
**2026-09-02 (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values))**:
desktop moved from `LayrzAnchoredPanel` to `LayrzEndDrawer` (no `actions` row — picking an item is
still the decision); the DESIGN-40 height cap is now re-applied at the `LayrzEndDrawer` call site
via `ConstrainedBox`+`SingleChildScrollView` rather than `LayrzAnchoredPanel.maxHeight`; the
DESIGN-144 focus node no longer needs an anchored-panel `childFocusNode` hand-off.  
**Related documents**: [`Input Contract`](Input-Contract), [`LayrzEndDrawer`](LayrzEndDrawer), [`Component Catalog`](Component-Catalog), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Decisions`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D76
