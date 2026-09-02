# LayrzDateTimeInput

A Material-free single-datetime input field. Combines a day grid and a time-fields panel inside
one anchored panel, in either of two arrangements selected by `presentation`.

## Metadata

- **Replaces**: `ThemedDateTimePicker` **and** `ThemedDateTimeSteppedPicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## `LayrzDateTimeInputPresentation` — DESIGN-51 Collapsed In

There is no separate `LayrzDateTimeSteppedInput` class. DESIGN-51 (the old layrz_theme
"stepped" picker — calendar first, then a separate time dialog) collapsed into DESIGN-49 as a
`presentation` enum on this widget:

- `LayrzDateTimeInputPresentation.tabbed` (default) — the date grid and time fields sit behind two
  selectable tab headers inside the same panel. Only one half is visible at a time; switching tabs
  never commits or closes the panel.
- `LayrzDateTimeInputPresentation.stepped` — the date grid is shown first; selecting a date
  advances to the time step within the same panel. A back affordance returns to the date step
  without discarding the chosen date. There is no way to reach the time step before a date has
  been picked.

Both values share the **identical commit model** (in-panel Cancel/Save) and fire `onChanged` at
the same moment — on Save. What differs between them is purely *how the two parts are reached*,
not what happens when they are.

## Composition and Container

Composes `LayrzInputChrome` directly, label/error text hoisted outside the chrome. Opens through
`LayrzAnchoredPanel` at `>= 960px` or `LayrzBottomSheet` below that — no dialog variant, in either
presentation.

## Commit Model — In-Panel Save, Despite Being Single-Valued

This is the widget most likely to be misread from its value type. `LayrzDateTimeInput` is
single-valued *by type* — its value is one `DateTime?` — and yet it carries a Save button exactly
like the range widgets. The reason: committing a `DateTime` requires the date part and the time
part to both be genuinely set by the user, which is a two-part coordinated commit exactly like a
range's two endpoints. The rule that decides Save-vs-commit-on-tap is **"one atomic value vs.
multiple coordinated parts," not "single-valued vs. range."** A reader who infers the commit model
from the value type alone gets this widget wrong.

Committing on the date tap (as `LayrzDateInput` does) would emit a datetime whose time half the
user never chose, and in `stepped` presentation it would close the panel before the time step was
even reached. `onChanged` fires only once, on Save, with both parts combined — never with a
half-chosen datetime.

**No midnight default.** The time part seeds from `value`'s own time when `value` is non-null.
When `value` is `null`, the time part starts genuinely unset, never defaulted to `00:00` — the old
layrz_theme midnight default was removed for the same reason the `LayrzTimeRangeInput` `9:00`–
`17:00` default was removed: defaulting a value the user never chose defeats the purpose of the
Save boundary.

Each picker is visually self-consistent about its commit model from the first frame — a user never
has to guess whether a tap already committed a value.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `DateTime?` | The currently selected datetime. |
| `onChanged` | `ValueChanged<DateTime>?` | Called with the combined date and time once the user presses Save. Never called with a value whose time half the user never touched. |
| `presentation` | `LayrzDateTimeInputPresentation` | `tabbed` (default) or `stepped` — see above. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when empty. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `firstDay` | `DateTime?` | Earliest selectable date, inclusive. |
| `lastDay` | `DateTime?` | Latest selectable date, inclusive. |
| `disabledDays` | `Set<DateTime>` | Individually disabled dates. |
| `firstDayOfWeek` | `int` | Which weekday starts each week in the date grid. Defaults to `DateTime.monday`. |
| `showWeekNumbers` | `bool` | Whether the date grid's ISO week-number gutter renders. |
| `showSeconds` | `bool` | Whether the seconds field is shown. |
| `use24HourFormat` | `bool` | Whether the hour field uses 24-hour form. Defaults to `true`. |
| `pattern` | `String` | A `strftime`-style pattern used to format `value` for display. Defaults to `'%Y-%m-%d %H:%M'`. |
| `formatter` | `String Function(DateTime)?` | A full-control override for formatting `value`. |
| `controller` | `TextEditingController?` | The anchor field's text controller. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

## Formatting

Formats through the house `strftime`-style formatter. Migration continuity: pattern strings carry
over unchanged from `ThemedDateTimePicker`/`ThemedDateTimeSteppedPicker`.

## Timezone Handling

The committed value is built via `sameZoneDateTime`, threaded through `value` (or, when `value` is
`null`, through whichever date the surface reports first), so a `TZDateTime` round-trips in its
own zone.

## Keyboard Navigation (WCAG 2.1.1 Level A)

Date grid: same arrow/`Home`/`End`/`PageUp`/`PageDown`/`Enter`/`Space` contract as
[LayrzDateInput](LayrzDateInput). Time fields: `Up`/`Down` step the value, `Left`/`Right` keep
caret behavior, `Tab` moves between fields — and, in `tabbed` presentation, between the tab
headers. This lands concurrently with this documentation pass (unit `U10`); the shipped handler is
authoritative if it differs from this summary.

## Validation vs. Selection

Range bounds on the date part (`firstDay`/`lastDay`/`disabledDays`) are selection-surface concerns
and are supported directly. Restricted time windows are not — that is a validation concern for the
caller via `errors`.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  DateTime? _value;

  @override
  Widget build(BuildContext context) {
    return LayrzDateTimeInput(
      labelText: 'Appointment',
      value: _value,
      presentation: LayrzDateTimeInputPresentation.stepped,
      onChanged: (value) => setState(() => _value = value),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedDateTimePicker` → `LayrzDateTimeInput` with `presentation: LayrzDateTimeInputPresentation.tabbed` (the default).
- `ThemedDateTimeSteppedPicker` → `LayrzDateTimeInput` with `presentation: LayrzDateTimeInputPresentation.stepped`. There is no separate widget class for the stepped variant — see the collapse note above.
- The midnight (`00:00`) default for an unset time part is gone — Save stays disabled until both
  parts are genuinely set.
- `pattern` carries over unchanged.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzDateInput](LayrzDateInput) — date-only variant
- [LayrzTimeInput](LayrzTimeInput) — time-only variant
- [LayrzDateTimeRangeInput](LayrzDateTimeRangeInput) — the range counterpart
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75
