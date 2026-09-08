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
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to a centered `LayrzDialog` at
`>= 960px` or a `LayrzBottomSheet` below that. Both branches carry a `LayrzPickerDialogHeader` (the
field's `labelText` as the title, plus a single close "X") above the month grid.

**Container history (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):**
before DESIGN-98 this widget opened through `LayrzAnchoredPanel` on desktop. DESIGN-98 moved it
onto the now-deleted `LayrzEndDrawer`, briefly making this widget dialog-free on desktop despite
the old layrz_theme `ThemedMonthPicker` having been a dialog. The desktop container is now
`LayrzResponsiveModal`'s dialog branch, so this widget is a dialog on desktop once again — with the
`LayrzPickerDialogHeader` described above rather than the old picker's own dialog chrome.

## Commit Model — Cancel/Save (no longer commit-on-tap)

`LayrzMonthInput` used to be one of three widgets in this family that committed immediately on
tap, with no Save step at all (D75). **DESIGN-98 retired that**
([D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):
tapping a month cell now only updates the drawer's in-progress draft; `onChanged` fires exactly
once, when the user presses Save, with the drafted month. Cancel discards the draft. There is
**no Clear action** — a single month has nothing to reset to empty independently of Cancel, so the
`actions` row is Cancel/Save only.

Escape and a barrier tap both behave like Cancel — they discard the draft and close without
reporting anything. Reopening always re-seeds the grid from the current `value`, not from a year
the user had browsed to without selecting.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `LayrzMonth?` | The currently selected month. |
| `onChanged` | `ValueChanged<LayrzMonth>?` | Called with the drafted month once the user presses Save. |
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
- Composition changed from a Material dialog to `LayrzResponsiveModal`'s dialog/bottom-sheet
  container.
- Value type changed from `DateTime` (with an incidental day component) to the day-free
  `LayrzMonth`.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzMonthRangeInput](LayrzMonthRangeInput) — the range counterpart, the only widget in this
  family that allows non-consecutive selection
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75, D76
