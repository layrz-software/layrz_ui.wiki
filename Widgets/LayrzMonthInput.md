# LayrzMonthInput

A Material-free month+year input field. Anchors a read-only text field and opens a month grid laid out as 3 rows of 4 columns
with year navigation on tap.

## Metadata

- **Replaces**: `ThemedMonthPicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## Composition and Container

Composes `LayrzInputChrome` directly, label/error text hoisted outside the chrome. Opens through
`LayrzAnchoredPanel` at `>= 960px` or `LayrzBottomSheet` below that. **No dialog variant** —
despite the old layrz_theme month picker (`ThemedMonthRangePicker`'s sibling single-month
`ThemedMonthPicker`) having been a dialog, the dialog chrome (rounded panel, header) is read as
"the grid and its container," not as "must be a dialog route."

## Commit Model — Commit on Tap

One of the three commit-on-tap widgets in this family. `onChanged` fires the moment a month cell
is tapped, and the panel/sheet closes on that same gesture — no Save footer. A single month is one
atomic value with nothing else to coordinate.

An involuntary close never commits; reopening always re-seeds the grid from the current `value`,
not from a year the user had browsed to without selecting.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `LayrzMonth?` | The currently selected month. |
| `onChanged` | `ValueChanged<LayrzMonth>?` | Called with the newly selected month on commit (tap). |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when empty. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `minimum` | `LayrzMonth?` | Earliest selectable month, inclusive. |
| `maximum` | `LayrzMonth?` | Latest selectable month, inclusive. |
| `disabledMonths` | `Set<LayrzMonth>` | Individually disabled months. |
| `formatter` | `String Function(LayrzMonth)?` | A full-control override for formatting `value`. Defaults to `"<Full month name> <year>"` (`'%B %Y'`) when not supplied. |
| `controller` | `TextEditingController?` | The anchor field's text controller. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

Note: `LayrzMonthInput` has no `pattern` parameter — only `formatter`. Its default display format
(`'%B %Y'`, e.g. "September 2026") is fixed internally and resolved through the house `strftime`
formatter, not a caller-tunable pattern string.

## The `LayrzMonth` Type

`value` is a `LayrzMonth` — a pure `(year, month)` pair, unlike `DateTime`. It carries no day,
hour, or timezone component, so a caller picking "September 2026" gets exactly that, with no
incidental day-of-month value to accidentally rely on. Comparable via `compareTo` and the
`<`/`<=`/`>`/`>=` operators.

## Formatting

Month names resolve through the house `strftime` formatter's `%B`/`%b` directives (localized via
`LayrzUiL10n`), never a hardcoded English switch statement.

## Keyboard Navigation (WCAG 2.1.1 Level A)

The month grid shares the day grid's keyboard seam: arrow keys move focus between cells,
`PageUp`/`PageDown` change the displayed year, `Enter`/`Space` selects the focused month. This
lands concurrently with this documentation pass (unit `U10`); the shipped handler is authoritative
if it differs from this summary.

## Validation vs. Selection

`minimum`/`maximum`/`disabledMonths` are selection-surface concerns and are supported directly.
Anything shaped like "is this already-chosen month valid" is a validation concern for the caller
via `errors`.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  LayrzMonth? _month;

  @override
  Widget build(BuildContext context) {
    return LayrzMonthInput(
      labelText: 'Billing period',
      value: _month,
      onChanged: (value) => setState(() => _month = value),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedMonthPicker` → `LayrzMonthInput`.
- Composition changed from a Material dialog to the anchored-panel/bottom-sheet container — no
  dialog variant.
- Value type changed from `DateTime` (with an incidental day component) to the day-free
  `LayrzMonth`.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzMonthRangeInput](LayrzMonthRangeInput) — the range counterpart, the only widget in this
  family that allows non-consecutive selection
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75
