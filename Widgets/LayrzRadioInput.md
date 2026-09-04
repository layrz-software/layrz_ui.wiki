# LayrzRadioInput

Radio button group input with generic type support and a responsive grid layout.

---

## Specification Status

`LayrzRadioInput` has **shipped** and is implemented at
`lib/src/inputs/src/radio/radio_input.dart` (+ `radio_option.dart`). The sections below describe
the actual, current API.

---

## Metadata

| Field | Value |
|---|---|
| Mirrors | `ThemedRadioInput<T>` from layrz_theme |
| Phase | M3 (Core Inputs) |
| Domain | Inputs |
| Composes | Nothing — a bare radio group, not `LayrzTextInput` |
| SDK Primitive | `RawRadio<T>` + `RadioGroup<T>` (design-agnostic, used by both Material and Cupertino) |

---

## Conformance

`LayrzRadioInput` does **not** compose `LayrzTextInput`, as a radio group is not a text field. It
follows the same spirit as the Input Contract for label and error display, but the contract does
not apply directly.

---

## Value Type and Interaction

- **Value type**: Generic `T` — matched against each option's `LayrzSelectItem<T>.value`
- **Selection surface**: Inline radio button group (no dialog or popup)
- **Layout**: A responsive 12-column grid ([`LayrzRow`](LayrzRow)/[`LayrzCol`](LayrzCol)) — options
  reflow per breakpoint via integer column spans (1–12), not a `Sizes` enum
- **Item type**: [`LayrzSelectItem<T>`](LayrzSelectInput#shipped-behavior-layrzselectitem-reduced-to-three-fields-breaking)
  — the same type `LayrzSelectInput` uses (`value`, `child`, `searchableStrings`; the group ignores
  `searchableStrings`, since there is no search in a radio group)

---

## Constructor Parameters

`LayrzRadioInput<T>({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `labelText` | `String?` | Rendered above the grid. Null renders no label. |
| `isRequired` | `bool` | Default `false`. Renders a `*` beside the label. |
| `items` | `List<LayrzSelectItem<T>>` | Required. Values must be unique — a duplicate triggers a debug assertion (the underlying `RadioGroup` enforces single-selection semantics). |
| `value` | `T?` | Currently selected value. Null or a non-matching value renders no option selected. |
| `onChanged` | `ValueChanged<T?>?` | Fires the selected item's value. Ignored when disabled. |
| `disabled` | `bool` | Default `false`. All options render grayed-out and inert. |
| `errors` | `List<String>` | Default `[]`. |
| `hideDetails` | `bool` | Default `false`. |
| `xs` | `int` | Default `12` (1 option per row). Column span, 1–12. |
| `sm` | `int?` | Default `6` (2 per row). Null cascades to `xs`. |
| `md` | `int?` | Default `4` (3 per row). Null cascades to `sm`/`xs`. |
| `lg` | `int?` | Default `3` (4 per row). Null cascades to `md`/`sm`/`xs`. |
| `xl` | `int?` | Default `2` (6 per row). Null cascades to `lg`/`md`/`sm`/`xs`. |

There is no `xsSize`/`smSize`/`mdSize`/`lgSize`/`xlSize` `Sizes` enum, no `label` widget parameter,
and item options are `LayrzSelectItem<T>` (`value` + `child` + `searchableStrings`), not a
`{value, label}` pair — none of those exist on the shipped widget. Padding around the group is
fixed internally at `tokens.spacing.pd2` (`EdgeInsets.all(10)`) and is not configurable; like
`LayrzCheckboxInput`, there is no `dense` flag either, since there is no chrome for it to act on
(D66).

---

## Interaction

- Tapping an option's radio button or its label selects it and fires `onChanged`.
- Tapping the currently-selected option again leaves it selected — there is no toggle-to-null.
- Arrow keys (Up/Down/Left/Right) move focus within the group, via the underlying `RadioGroup`.
- Disabled blocks all interaction; `onChanged` never fires.

---

## Accessibility

- Each option announces role (radio) and selected state via `Semantics(inMutuallyExclusiveGroup:
  true, checked: ...)`.
- The group announces `labelText` as a container label.
- Selection is indicated by the filled radio dot, not colour alone (WCAG 1.4.1).
- An option's `LayrzSelectItem.child` supplies its own semantics (typically a plain `Text`'s
  implicit label) — there is no separate label string on the item. A `child` with no inherent text
  semantics (icon-only, a colour swatch) announces with no name unless it wraps itself in its own
  `Semantics(label: ...)`.

---

**Last updated**: 2026-09-03 (DESIGN-158) — removed the stale "awaits team confirmation" banner and
the fictional `Sizes`-enum column-span API and `{value, label}` item shape. Replaced with the real,
shipped constructor: integer `xs`/`sm`/`md`/`lg`/`xl` column spans (1–12, cascading), and
`items: List<LayrzSelectItem<T>>` — the same item type `LayrzSelectInput` uses.  
**Related documents**: [`Input Contract`](Input-Contract), [`LayrzSelectInput`](LayrzSelectInput), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md)
