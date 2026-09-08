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
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to a centered `LayrzDialog` at
`>= 960px` or a `LayrzBottomSheet` below that. Both branches carry a `LayrzPickerDialogHeader` (the
field's `labelText` as the title, plus a single close "X") above the Start/End clusters.

**Container history (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):**
before DESIGN-98 this widget opened through `LayrzAnchoredPanel` on desktop. DESIGN-98 moved it
onto the now-deleted `LayrzEndDrawer`; Cancel/Save were already in-panel before that move. The
desktop container is now `LayrzResponsiveModal`'s dialog branch, which keeps the same Cancel/Save
row and adds the header described above.

## Commit Model — In-Panel Cancel/Save

`LayrzTimeRangeInput` carries an in-panel Cancel/Save footer, despite being built from two
single-time field clusters rather than a grid. This follows the "one atomic value vs. multiple
coordinated parts" rule: a start time and an end time are two coordinated parts, so the same rule
that puts range widgets on Save applies here even though there is no grid tap to defer. `onChanged`
fires exactly once, on Save, with both `start` and `end`.

**Midnight is a valid value; Save is always reachable.** An unset `startValue`/`endValue` seeds its
cluster to midnight (`00:00`) rather than leaving it blank, and there is no gate on Save requiring
the user to have edited either cluster first — this reverses D75's original "no silent default,
Save disabled until touched" ruling for this widget (superseded by
[D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)).
Saving without touching either cluster commits `00:00`–`00:00` as a genuine, intentional value, the
same way the old layrz_theme picker's `9:00`–`17:00` default worked, just with a different default
pair.

An involuntary close (Escape, a barrier tap) discards the in-panel draft; reopening starts clean
from `startValue`/`endValue`.

## Time Entry — Digital Clock, Not Field Rows

Same digital-clock digit-box layout as [LayrzTimeInput](LayrzTimeInput), rendered once for the
Start cluster and once for the End cluster: big editable `HH : MM` (plus `: SS` when `showSeconds`
is true) digit boxes, with an AM/PM toggle below each cluster in 12-hour mode — no clock, dial, or
spinner, and no `LayrzNumberInput` field rows. `use24HourFormat` defaults to `true`. No interval
snapping. Each digit box clamps out-of-range typed input on blur/submit, not on every keystroke.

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

Same digit-box contract as `LayrzTimeInput`, applied to both the start and end clusters: each box
accepts direct digit entry (clamped on blur/submit), `Tab` moves through hour → minute → (optional)
second → meridiem → the next cluster in source order. This lands concurrently with this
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
- The `9:00`–`17:00` default is gone; an untouched range now defaults to `00:00`–`00:00` and is
  saveable as-is (see the Commit Model section above).
- The old clock/dial UI is gone; time entry is now the digital-clock digit-box layout described
  above.
- `pattern` carries over unchanged.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzTimeInput](LayrzTimeInput) — the single-time counterpart
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75, D76
