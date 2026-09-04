# LayrzSearchInput

Text search field with optional inline or overlay presentation.

> **Specification Status**: `LayrzSearchInput` has **shipped** and is implemented at
> `lib/src/inputs/src/search/search_input.dart`. The sections below describe the actual,
> current API.

## Metadata

| Property | Value |
|---|---|
| **Mirror** | `ThemedSearchInput` |
| **Phase** | M3 Inputs |
| **Domain** | Inputs |
| **SDK Primitive** | `LayrzInputChrome` directly (see D63); `LayrzAnchoredPanel` for the icon-mode overlay |

## Conformance

`LayrzSearchInput` composes `LayrzInputChrome` directly (not `LayrzTextInput` — see D63) and offers
**three distinct presentation modes** via `LayrzSearchInputMode`, chosen at construction time:

- **`LayrzSearchInputMode.auto`** (default) — picks between field and icon based on viewport width:
  icon mode below 960px, field mode at or above it.
- **`LayrzSearchInputMode.field`** — always renders as an inline field with a magnifier prefix and
  a clear suffix.
- **`LayrzSearchInputMode.icon`** — always renders as a magnifier button that opens an anchored
  panel containing the field.

## Value Type and Selection Surface

- **Value type**: `String` — the search query text
- **Interaction pattern**: **icon mode** shows a magnifying-glass trigger button; tapping it opens
  an anchored panel containing the field. **field mode** shows a full-width inline field with a
  magnifier prefix and a clear suffix that appears once text is present.
- **Summary display**: The field displays the current search query (or empty if not searching)

## Constructor Parameters

`LayrzSearchInput({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `mode` | `LayrzSearchInputMode` | Default `.auto`. |
| `value` | `String?` | Starting query; null starts empty. |
| `onSearch` | `ValueChanged<String>?` | Fires per [debounce] timing. Ignored when disabled. |
| `debounce` | `Duration?` | Default `300ms`. Null fires on every keystroke instead. |
| `hintText` | `String?` | Falls back to a localized "Search" string. |
| `disabled` | `bool` | Default `false`. |
| `readOnly` | `bool` | Default `false`. Renders a lock affordance; the clear button is driven solely by whether the field has text. |
| `errors` | `List<String>` | Default `[]`. |
| `helpTitleText`, `helpContentText` | `String?` | Two-part help tooltip. |
| `controller` | `TextEditingController?` | Internal one created/disposed when omitted. |
| `focusNode` | `FocusNode?` | Internal one created/disposed when omitted. |
| `dense` | `bool` | Default `false`. See below. |
| `maxWidth` | `double?` | Field-mode only; ignored in icon mode. |
| `preferredSide` | `LayrzPreferredSide` | Default `.right`. Icon-mode panel side — see DESIGN-143 below. |

There is no `labelText`, `position`, `asField`, `customChild`, or `inputPadding` — none of those
parameters exist on the shipped widget. `isRequired` was also removed: `LayrzSearchInput` never had
a `labelText`, so a required marker had nothing to mark.

`LayrzSearchInput` exposes a `bool dense` (default `false`) that selects the chrome's density ramp,
same as every other chrome-owning input. Default padding is `pd2`/10px; `dense: true` gives
`pd1`/6px — identically on every viewport (`isCompact` no longer varies this). There is no public
`padding` override — density is expressed only through `dense` (D66).

## layrz_ui Additions Beyond the Mirror

DESIGN-142 moved `LayrzSearchInput` off wrapping `LayrzTextInput` and onto composing
`LayrzInputChrome` directly (see [decision D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)).
Going through the chrome directly gave the field four parameters `ThemedSearchInput` never had —
before this, `LayrzSearchInput` could not display a validation error at all:

| Parameter | Type | Notes |
|---|---|---|
| `errors` | `List<String>` | Error messages shown below the field. Non-empty renders a danger-colored border, a trailing error icon, and the messages themselves. Defaults to `const []`. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. Ignored unless `helpContentText` is also set. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. When set (and non-empty), a help icon appears in the trailing icon cluster. |
| `readOnly` | `bool` | Field is not editable but still fires tap callbacks, and renders a lock affordance in the trailing icon cluster. Does not affect the clear button. Defaults to `false`. |

All four are additive and non-breaking — they were not part of the `ThemedSearchInput` mirror table above. `isRequired` was also added here at one point but has since been removed: `LayrzSearchInput` never had a `labelText` parameter, so `isRequired` (which only ever rendered a required marker next to a label) had nothing to mark and was already a no-op before it was deleted.

### `preferredSide` — DESIGN-143

`LayrzSearchInput` gained a sixth addition, `preferredSide`, when the tooltip's four-value side
vocabulary (`LayrzPreferredSide`) was extracted into its own module and taught to
[`LayrzAnchoredPanel`](LayrzAnchoredPanel), the overlay icon mode opens:

| Parameter | Type | Notes |
|---|---|---|
| `preferredSide` | `LayrzPreferredSide` | The preferred side on which the search panel opens relative to the trigger button. Flips to the opposite side when it does not fit, and is clamped into the overlay if neither fits. Only applies in icon mode (including `auto` on a compact viewport) — ignored in field mode, where there is no panel. Defaults to `LayrzPreferredSide.right`. |

**This default deliberately differs from `LayrzAnchoredPanel`'s own default of `bottom`.** A global
`right` default on the panel would put every picker-style dropdown (`LayrzSelectInput`, etc.) on top
of its own field; `right` was chosen for `LayrzSearchInput` specifically, because its trigger is a
compact icon button rather than an inline field. `alignment` is not forwarded — the panel keeps its
own default there.

### Behavioral fix — clear icon now appears while typing

Before DESIGN-142, the clear affordance in field mode only appeared when the field was **seeded**
with an initial `value` — typing into an initially-empty field never made it show up, because the
widget read the controller's text once but never listened for changes on it. The controller now
carries a listener that triggers a rebuild on the empty/non-empty transition (not on every
keystroke), so the clear icon correctly appears as soon as the user types a character and
disappears again once the field is cleared. The listener is removed in `dispose` before the
widget's own conditional controller disposal, so a caller-supplied `controller` is still never
disposed by this widget.

## Dependencies

- **`LayrzAnchoredPanel`** — hosts the icon-mode overlay.
- **`LayrzPreferredSide`** — the four-value side vocabulary shared with tooltips (DESIGN-143).

## Implementation Notes

- **Debounce**: If `debounce` is null, `onSearch` is invoked immediately on every keystroke. Otherwise, it fires once after the debounce duration elapses, regardless of keystroke count.
- **Escape key handling**: In icon mode, the panel closes via its own dismissal handling.
- **A pending debounce timer is always cancelled in `dispose`** to prevent a fire after unmount.

---

**Last updated**: 2026-09-03 (DESIGN-158) — removed the stale "NOT YET CONFIRMED" banner (the widget
has long shipped) and replaced the fictional constructor sketch and `ThemedSearchInput` reference
table with the real, shipped `LayrzSearchInput` API: `mode` (`LayrzSearchInputMode`), not
`position`/`asField`; no `labelText`, `customChild`, or `inputPadding`. The "layrz_ui Additions Beyond
the Mirror" and `preferredSide` sections below were already accurate and are unchanged.  
**Related documents**: [`Input Contract`](Input-Contract), [`Component Catalog`](Component-Catalog), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md)
