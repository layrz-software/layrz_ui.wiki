# LayrzTimeRangeInput

A Material-free start/end time-range input field, built from two coordinated time-fields clusters.

## Metadata

- **Replaces**: `ThemedTimeRangePicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## Composition and Container

Composes `LayrzInputChrome` directly, label/error text hoisted outside the chrome. Opens through
`LayrzAnchoredPanel` at `>= 960px` or `LayrzBottomSheet` below that — no dialog variant.

## Commit Model — In-Panel Cancel/Save

`LayrzTimeRangeInput` carries an in-panel Cancel/Save footer, despite being built from two
single-time field clusters rather than a grid. This follows the "one atomic value vs. multiple
coordinated parts" rule: a start time and an end time are two coordinated parts, so the same rule
that puts range widgets on Save applies here even though there is no grid tap to defer. `onChanged`
fires exactly once, on Save, with both `start` and `end`.

**No silent default.** The old layrz_theme picker defaulted an untouched range to `9:00`–`17:00`.
That default was removed: Save stays disabled until the user has genuinely set both the start and
end time themselves. A time part the user never touched is never committed on their behalf.

An involuntary close discards the in-panel draft; reopening starts clean from `startValue`/
`endValue`.

## Time Entry — Fields Only

Same text-fields-only discipline as [LayrzTimeInput](LayrzTimeInput): no clock, dial, or spinner.
`showSeconds` toggles the seconds fields without layout reflow. `use24HourFormat` defaults to
`true`. No interval snapping. Out-of-range typed input is clamped, not dropped.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `startValue` | `LayrzTimeOfDay?` | The currently committed start time. |
| `endValue` | `LayrzTimeOfDay?` | The currently committed end time. |
| `onChanged` | `void Function(LayrzTimeOfDay start, LayrzTimeOfDay end)?` | Called with the new pair when the user presses Save. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when empty. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `showSeconds` | `bool` | Whether the seconds fields are shown. |
| `use24HourFormat` | `bool` | Whether the hour fields use 24-hour form. Defaults to `true`. |
| `pattern` | `String` | A `strftime`-style pattern used to format each endpoint. Defaults to `'%H:%M'`. |
| `formatter` | `String Function(LayrzTimeOfDay start, LayrzTimeOfDay end)?` | A full-control override for formatting the pair. |
| `controller` | `TextEditingController?` | The anchor field's text controller. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

## Formatting

Each endpoint formats through the house `strftime`-style formatter, joined with the localized
range separator. Migration continuity: pattern strings carry over unchanged from
`ThemedTimeRangePicker`.

## Keyboard Navigation (WCAG 2.1.1 Level A)

Same field-level contract as `LayrzTimeInput`, applied to both the start and end field clusters:
`Up`/`Down` step the focused field, `Left`/`Right` retain caret movement, `Tab` moves through hour
→ minute → (optional) second → meridiem → the next cluster. This lands concurrently with this
documentation pass (unit `U10`); the shipped handler is authoritative if it differs.

## Validation vs. Selection

Whether `end` must be after `start`, and any restricted time windows, are validation concerns
owned by the caller via `errors` — not something the widget enforces or encodes on the selection
surface itself.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  LayrzTimeOfDay? _start;
  LayrzTimeOfDay? _end;

  @override
  Widget build(BuildContext context) {
    return LayrzTimeRangeInput(
      labelText: 'Shift window',
      startValue: _start,
      endValue: _end,
      onChanged: (start, end) => setState(() {
        _start = start;
        _end = end;
      }),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedTimeRangePicker` → `LayrzTimeRangeInput`.
- The `9:00`–`17:00` default value is gone — Save stays disabled until both times are genuinely
  set by the user.
- The old clock/dial UI is gone entirely — text fields only.
- `pattern` carries over unchanged.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzTimeInput](LayrzTimeInput) — the single-time counterpart
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75
