# LayrzTimeInput

A Material-free single-time-of-day input field, backed entirely by text fields — no clock face,
dial, or spinner of any kind.

## Metadata

- **Replaces**: `ThemedTimePicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## Composition and Container

Composes `LayrzInputChrome` directly, with the label/error text hoisted outside the chrome.
Opens through `LayrzAnchoredPanel` at `>= 960px` or `LayrzBottomSheet` below that — no dialog
variant.

## Commit Model — Live Edits, No Discrete Commit Gesture

`LayrzTimeInput` is one of the three commit-on-interaction widgets (alongside `LayrzDateInput` and
`LayrzMonthInput`), but its commit shape is different from a day-grid tap: the time-fields surface
has no single "tap to commit" gesture. Fields report continuously via `onChanged` as the user
types or steps a value — every field edit **is** the commit, and there is no separate "commit"
event distinct from editing. The surface stays open until the user dismisses it (tap-outside,
Escape, or the mobile sheet's own dismissal); it never closes itself on an edit.

## Time Entry — Fields Only

**Zero clock, dial, or spinner affordance anywhere in this widget.** Hour, minute, and (when
`showSeconds` is true) second are each a plain text field (`LayrzNumberInput` under the hood).
This was an explicit, emphatic requirement from the maintainer: "fields, not a clock, fields
please."

- `showSeconds` toggles the seconds field's visibility **without any layout reflow** — the
  seconds column is always present in the layout and rendered as an invisible placeholder of the
  same size when hidden.
- `use24HourFormat` defaults to `true` — a deliberate reversal of the old layrz_theme picker's
  12-hour default. Setting it to `false` adds a meridiem (AM/PM) toggle control.
- No interval snapping — any minute/second value 0–59 is accepted; there is no stepping to
  multiples of 5 or similar.
- Below roughly 280px per field, the shared time-fields panel switches each field's full label
  (e.g. "Hours") to a short form (e.g. "h"). At extreme narrow widths, the meridiem control wraps
  to a second row below the three time fields rather than the fields themselves reflowing.
- Out-of-range typed input is **clamped, not dropped** — the field's own `LayrzNumberInput` bounds
  enforce this.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `LayrzTimeOfDay?` | The currently selected time. |
| `onChanged` | `ValueChanged<LayrzTimeOfDay>?` | Called with the new time on every field edit. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when empty. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `showSeconds` | `bool` | Whether the seconds field is shown, without layout reflow. |
| `use24HourFormat` | `bool` | Whether the hour field uses 24-hour form. Defaults to `true`. |
| `pattern` | `String` | A `strftime`-style pattern used to format `value` for display. Defaults to `'%H:%M'`. |
| `formatter` | `String Function(LayrzTimeOfDay)?` | A full-control override for formatting `value`. |
| `controller` | `TextEditingController?` | The anchor field's text controller. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

## The `LayrzTimeOfDay` Type

`value` is a `LayrzTimeOfDay` — an immutable `(hour, minute, second)` value, distinct from
Flutter's Material `TimeOfDay` (which this library cannot depend on) and from `Duration` (an
elapsed span, not a wall-clock reading). No interval snapping is applied at the type level either.

## Formatting

Formats through the house `strftime`-style formatter — `%H`, `%I`, `%M`, `%S`, `%p`, etc. — not
`intl`. Migration continuity: `ThemedTimePicker`'s pattern strings carry over unchanged.

## Keyboard Navigation (WCAG 2.1.1 Level A)

Inside the time text fields: `Up`/`Down` step the focused field's value; `Left`/`Right` retain
normal text-caret movement (the fields already own standard text-field key handling —
`LayrzNumberInput` — so only the vertical arrows are overridden). `Tab` moves between the hour,
minute, (optional) second, and meridiem fields in that order. This lands concurrently with this
documentation pass (unit `U10`); the shipped keyboard handler is authoritative if it differs from
this summary.

## Validation vs. Selection

Restricted or blacked-out time windows are explicitly out of scope for the picker surface — a
caller enforcing "no bookings before 9am" does so via `errors`, not by asking the widget to
disable part of its own range.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  LayrzTimeOfDay? _time;

  @override
  Widget build(BuildContext context) {
    return LayrzTimeInput(
      labelText: 'Departure time',
      value: _time,
      onChanged: (value) => setState(() => _time = value),
      showSeconds: false,
    );
  }
}
```

## Migration from layrz_theme

- `ThemedTimePicker` → `LayrzTimeInput`.
- The old picker's clock/dial UI is gone entirely — text fields only.
- `use24HourFormat` default flipped from 12-hour to 24-hour.
- `pattern` carries over unchanged.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzTimeRangeInput](LayrzTimeRangeInput) — the start/end counterpart
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75
