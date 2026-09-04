# LayrzNumberInput

Numeric input field with configurable bounds, step controls, and decimal formatting.

---

## Specification Status

`LayrzNumberInput` has **shipped** and is implemented at
`lib/src/inputs/src/number/number_input.dart` (+ `decimal_separator.dart`, `number_field_edge.dart`,
`numeric_input_formatter.dart`). The sections below describe the actual, current API.

---

## Metadata

| Field | Value |
|---|---|
| Mirrors | `ThemedNumberInput` from layrz_theme |
| Phase | M3 (Core Inputs) |
| Domain | Inputs |
| Composes | Nothing — like every other input, it composes `LayrzInputChrome`/`LayrzEditableField` directly (D63), not `LayrzTextInput` |
| SDK Primitive | The shared `LayrzEditableField`, with flanking `+`/`−` step buttons |

---

## Conformance

`LayrzNumberInput` composes the shared `LayrzInputChrome` + `LayrzEditableField` primitives directly
(the same primitives `LayrzTextInput` uses), with flanking increment/decrement (`+`/`−`) buttons at
the trailing and leading edges of the field.

---

## Value Type and Interaction

- **Value type**: `num?` — `null` renders empty and means "no value yet", not a distinct state like `0`
- **Selection surface**: None (inline entry via keyboard or the step buttons)
- **Step buttons**: Flanking `+`/`−` buttons inside the field, shown by default; clamp at `minimum`/`maximum` (the relevant button disables) but do not block typed input at those bounds
- **Numeric enforcement**: By default only numeric characters are accepted at the keystroke, based on `decimalSeparator`, `minimum`, and `maximumDecimalDigits`. Supplying `inputFormatters` **fully replaces** the built-in formatter — the caller then owns keystroke filtering entirely.

---

## Constructor Parameters

`LayrzNumberInput({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `value` | `num?` | Current value. Null renders empty. |
| `onChanged` | `ValueChanged<num?>?` | Fires `null` on unparseable/empty input, or the parsed `num` on valid input. Not called from internal formatting. |
| `decimalSeparator` | `LayrzDecimalSeparator` | Default `.dot`. `.comma` uses `"3,14"`. Explicit, does not respond to device locale. |
| `format` | `String Function(num)?` | Formats the parsed value for display, e.g. `(n) => n.toStringAsFixed(2)`. Not a `NumberFormat` from `package:intl`. |
| `inputFormatters` | `List<TextInputFormatter>?` | When null (default), the built-in numeric formatter applies. When set, it **fully replaces** the built-in formatter and its constraints. |
| `minimum`, `maximum` | `num?` | Disable the decrement/increment button at the corresponding bound. Typed input is not blocked by either. |
| `step` | `num` | Default `1`. Amount changed per step-button press; may be fractional. |
| `maximumDecimalDigits` | `int` | Default `4`. Must be 0–15 (debug assertion). |
| `hideStepButtons` | `bool` | Default `false`. When `true`, renders as a plain text field with prefix/suffix intact but no `+`/`−` buttons. |
| `prefixIcon`/`prefix`/`prefixText`, `onPrefixTap` | — | Mutually exclusive prefix slot, rendered after the `−` button. |
| `suffixIcon`/`suffix`/`suffixText`, `onSuffixTap` | — | Mutually exclusive suffix slot, rendered before the `+` button. |
| `labelText`, `hintText`, `isRequired` | — | Standard [Input Contract](Input-Contract) fields. |
| `disabled` | `bool` | Default `false`. Hides the step buttons entirely. |
| `readOnly` | `bool` | Default `false`. Disables (but does not hide) the step buttons. |
| `errors` | `List<String>` | Default `[]`. |
| `hideDetails` | `bool` | Default `false`. |
| `helperText` | `String?` | Hidden whenever `errors` is non-empty. |
| `helpTitleText`, `helpContentText` | `String?` | Two-part help tooltip. |
| `onFocusChanged` | `ValueChanged<bool>?` | — |
| `onTap` | `VoidCallback?` | — |
| `onSubmit` | `ValueChanged<String>?` | — |
| `controller` | `TextEditingController?` | Internal one created/disposed when omitted. |
| `focusNode` | `FocusNode?` | Internal one created/disposed when omitted. |
| `dense` | `bool` | Default `false`. `pd2`/10px compact, `pd1`/6px when `true`, identically on every viewport. |
| `autofocus` | `bool` | Default `false`. |

There is no `keyboardType` parameter (the field always uses the built-in numeric formatter's own
keystroke filtering, unless `inputFormatters` is overridden), no `hidePrefixSuffixActions` (the real
name is `hideStepButtons`), and `format`/`decimalSeparator` are not `NumberFormat`/
`ThemedDecimalSeparator` from `package:intl` — `format` is a plain `String Function(num)` callback
and `decimalSeparator` is the layrz_ui-native `LayrzDecimalSeparator` enum. None of the
`intl`-coupled types exist on the shipped widget.

---

**Last updated**: 2026-09-03 (DESIGN-158) — removed the stale "awaits team confirmation" banner and
the `ThemedNumberInput`/`package:intl` reference sketch. Replaced with the real, shipped
constructor: `format` is `String Function(num)?`, `decimalSeparator` is the native
`LayrzDecimalSeparator` enum, `hideStepButtons` (not `hidePrefixSuffixActions`), and no
`keyboardType` parameter exists.  
**Related documents**: [`Input Contract`](Input-Contract), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md)
