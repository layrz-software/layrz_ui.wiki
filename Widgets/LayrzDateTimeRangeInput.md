# LayrzDateTimeRangeInput

A Material-free start/end datetime-range input field. Combines a day grid and two digital-clock
time clusters as two `LayrzTabView` tabs ("Date" / "Time") inside one dialog/bottom-sheet surface.

## Metadata

- **Replaces**: `ThemedDateTimeRangePicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## Composition and Container

Composes `LayrzInputChrome` directly, label/error text hoisted outside the chrome. Opens through
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to a centered `LayrzDialog` at
`>= 960px` or a `LayrzBottomSheet` below that. Both branches carry a `LayrzPickerDialogHeader` (the
field's `labelText` as the title, plus a single close "X") above the "Date"/"Time" `LayrzTabView` —
Tab 1 is the range calendar, Tab 2 holds *both* the Start and End time clusters together. Splitting
the content into tabs keeps each tab's own content within the dialog's default height; before this,
the calendar plus both time clusters stacked in one scrolling column ran taller than the dialog's
default max height before any date was even selected.

**Container history (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):**
before DESIGN-98 this widget opened through `LayrzAnchoredPanel` on desktop. DESIGN-98 moved it
onto the now-deleted `LayrzEndDrawer` (the maintainer ruled a shared drawer/sheet container here,
over a dialog, for uniformity across the whole range-widget batch); Cancel/Clear/Save were already
in-panel before that move and are unchanged by later changes. The desktop container is now
`LayrzResponsiveModal`'s dialog branch, which keeps the same Cancel/Clear/Save row and adds the
header and tabs described above.

## Commit Model — In-Panel Cancel/Clear/Save

`LayrzDateTimeRangeInput` coordinates four parts — start date, start time, end date, end time —
inside a single Save. `onChanged` fires exactly once, on Save, with both complete `DateTime`
endpoints. Clear resets the in-progress date range back to empty (available once a selection
exists); Cancel discards the whole draft and closes without reporting anything.

**Midnight is a valid, committable value.** Each endpoint's time part seeds from
`startValue`/`endValue`'s own time when that value is non-null; when it is `null`, the
corresponding time part seeds to midnight (`00:00`) rather than staying unset. Save's enablement
follows the **date range's completeness alone**
(`LayrzDateTimeRangeSurfaceState.canSave => _draft.isComplete`) — it never checks whether either
endpoint's time was independently touched. This reverses D75's original "no midnight default, Save
disabled until every part is genuinely set" ruling, superseded by
[D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values).

An involuntary close (Escape, a barrier tap) discards the in-panel draft; reopening starts clean
from `startValue`/`endValue`.

## Range Selection

The date grid inside this widget uses the same endpoint-adjust contiguous-range model as
[LayrzDateRangeInput](LayrzDateRangeInput): empty → anchor → complete-with-auto-swap →
re-tapping an endpoint adjusts that edge → interior tap visibly rejected → outside tap extends the
nearer endpoint. All feedback is colour/opacity/cursor only (D15). This widget is contiguous-only.

Visually, a completed date range renders identically to `LayrzDateRangeInput`'s own grid: a flat,
continuous `primary`-colored bar behind the row, rounded only at the true start/end, with no
per-cell circle marking either endpoint.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `startValue` | `DateTime?` | The currently committed start datetime. |
| `endValue` | `DateTime?` | The currently committed end datetime. |
| `onChanged` | `void Function(DateTime start, DateTime end)?` | Called with the new pair when the user presses Save. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when empty. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `firstDay` | `DateTime?` | Earliest selectable date, inclusive. |
| `lastDay` | `DateTime?` | Latest selectable date, inclusive. |
| `disabledDays` | `Set<DateTime>` | Individually disabled dates. |
| `firstDayOfWeek` | `int` | Which weekday starts each week in the day grid. Defaults to `DateTime.monday`. |
| `showWeekNumbers` | `bool` | Whether the day grid's ISO week-number gutter renders. |
| `showSeconds` | `bool` | Whether the seconds fields are shown. |
| `use24HourFormat` | `bool` | Whether the hour fields use 24-hour form. Defaults to `true`. |
| `pattern` | `String` | A `strftime`-style pattern used to format each endpoint. Defaults to `'%Y-%m-%d %H:%M'`. |
| `formatter` | `String Function(DateTime start, DateTime end)?` | A full-control override for formatting the pair. |
| `controller` | `TextEditingController?` | The anchor field's text controller. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

## Formatting

Each endpoint formats through the house `strftime`-style formatter, joined with the localized
range separator. Migration continuity: pattern strings carry over unchanged from
`ThemedDateTimeRangePicker`.

## Timezone Handling

Committed endpoints are built via `sameZoneDateTime`, so a caller passing `TZDateTime` values gets
`TZDateTime` values back in the same zone.

## Keyboard Navigation (WCAG 2.1.1 Level A)

Same day-grid contract as `LayrzDateRangeInput` on the "Date" tab, and the same digital-clock
digit-box contract as `LayrzTimeRangeInput` on the "Time" tab (both Start and End clusters render
together there), applied across four coordinated parts. Switching between the "Date" and "Time"
tabs is via the `LayrzTabView` tab headers. This lands concurrently with this documentation pass
(unit `U10`); the shipped handler is authoritative if it differs.

## Validation vs. Selection

Range-length limits and restricted time windows are explicitly out of scope for the picker
surface — enforce them via `errors` in the caller.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  DateTime? _start;
  DateTime? _end;

  @override
  Widget build(BuildContext context) {
    return LayrzDateTimeRangeInput(
      labelText: 'Event window',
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

- `ThemedDateTimeRangePicker` → `LayrzDateTimeRangeInput`.
- An unset time part now seeds to midnight (`00:00`) and Save is gated on date-range completeness
  alone — see the Commit Model section above. This reverses the D75-era "Save disabled until every
  part is genuinely set" behavior.
- Selection model changed to endpoint-adjust (see above).
- `pattern` carries over unchanged.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzDateTimeInput](LayrzDateTimeInput) — the single-valued counterpart
- [LayrzDateRangeInput](LayrzDateRangeInput)
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75, D76
