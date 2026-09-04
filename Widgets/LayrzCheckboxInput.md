# LayrzCheckboxInput

Boolean toggle input rendered as a checkbox with an optional label.

---

## Specification Status

`LayrzCheckboxInput` has **shipped** and is implemented at
`lib/src/inputs/src/checkbox/checkbox_input.dart`. The sections below describe the actual,
current API.

---

## Metadata

| Field | Value |
|---|---|
| Mirrors | `ThemedCheckboxInput` from layrz_theme (in name only — see Conformance) |
| Phase | M3 (Core Inputs) |
| Domain | Inputs |
| Composes | Nothing — does not compose `LayrzTextInput` or `LayrzSelectInput` |
| SDK Primitive | `ToggleableStateMixin` for state/position, hand-rolled `Container`/`Icon` painting |

---

## Conformance

`LayrzCheckboxInput` does **not** compose `LayrzTextInput`, and has no `style` parameter of any
kind — the shipped widget is a single boolean checkbox rendering, not a family of three
(checkbox/switch/field) styles the way `ThemedCheckboxInput` in layrz_theme was. The switch
rendering shipped separately as its own widget, [`LayrzSwitchInput`](LayrzSwitchInput); there is no
`.asField` yes/no-dropdown rendering at all. It does not conform to the shared
[Input Contract](Input-Contract) (no label/prefix/suffix slots, no help affordance) — it follows
only the shared error-footer and disabled-state conventions common to every input.

---

## Value Type and Interaction

- **Value type**: `bool` — always `true` or `false`, never `null`. There is no tristate/indeterminate support.
- **Interaction**: Tap the checkbox or its label to toggle. Space/Enter toggle when focused.
- **Rendering**: A single 20×20 square checkbox with a checkmark glyph when checked, optionally followed by a label.

---

## Constructor Parameters

`LayrzCheckboxInput({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `labelText` | `String?` | Rendered beside the checkbox; tappable to toggle. Null renders the bare control. |
| `value` | `bool` | Required. The current checked state. |
| `onChanged` | `ValueChanged<bool>?` | Fires the new value on toggle. Null disables the control. |
| `focusNode` | `FocusNode?` | Internal one created/disposed when omitted. |
| `errors` | `List<String>` | Default `[]`. Rendered below the control via the shared footer slot. |
| `hideDetails` | `bool` | Default `false`. |
| `disabled` | `bool` | Default `false`. Disabled independently of `onChanged` being null — either makes the control inert. |

There is no `style` enum (`.asCheckbox`/`.asSwitch`/`.asField`/`.asCheckbox2`), no `label` widget
parameter, and no `padding` override — none of those exist on the shipped widget. Padding is fixed
internally at `tokens.spacing.pd2` (`EdgeInsets.all(10)`).

---

## Accessibility

- **Semantics**: `checked`, `enabled`, and a tap action are announced via `Semantics`; the label
  text (when set) is the announced name.
- **Focus-visible**: The border/background colour treatment for keyboard focus only shows when
  focus was gained via keyboard, not via a pointer tap.
- **Non-colour indicator**: The checkmark glyph itself indicates the checked state, not colour alone.

---

**Last updated**: 2026-09-03 (DESIGN-158) — removed the stale "awaits team confirmation" banner and
the entire fictional "Composition Architecture" open-question section: the shipped widget has no
`style` parameter, does not compose `LayrzTextInput` or `LayrzSelectInput`, and the switch rendering
shipped as the separate `LayrzSwitchInput` widget rather than as a style of this one. Replaced the
`ThemedCheckboxInput` reference sketch with the real, shipped constructor:
`labelText`/`value`/`onChanged`/`focusNode`/`errors`/`hideDetails`/`disabled` only.  
**Related documents**: [`Input Contract`](Input-Contract), [`LayrzSwitchInput`](LayrzSwitchInput), [`Flutter 347 Audit`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/flutter-347-audit.md)
