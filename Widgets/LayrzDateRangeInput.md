# LayrzDateRangeInput

A Material-free start/end date-range input field. Anchors a read-only text field and opens a
day-grid range-selection surface on tap.

## Metadata

- **Replaces**: `ThemedDateRangePicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## Composition and Container

Composes `LayrzInputChrome` directly. The label and error text are hoisted outside the chrome so
the chrome's own box stays the anchor's rect. Opens through
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to a centered `LayrzDialog` at
`>= 960px` or a `LayrzBottomSheet` below that. Both branches carry a `LayrzPickerDialogHeader` (the
field's `labelText` as the title, plus a single close "X") above the calendar.

**Container history (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):**
before DESIGN-98 this widget opened through `LayrzAnchoredPanel` on desktop. DESIGN-98 moved it
onto the now-deleted `LayrzEndDrawer`; Cancel/Save were already in-panel before that move. The
desktop container is now `LayrzResponsiveModal`'s dialog branch, which keeps the same Cancel/Save
row and adds the header described above.

## Commit Model — In-Panel Cancel/Save

`LayrzDateRangeInput` is one of the five widgets in this batch that carry an in-panel Cancel/Save
footer, visible from the first frame. `onChanged` fires exactly once, on Save, with the completed
`LayrzDateRange`. The rule that determines this is "one atomic value vs. multiple coordinated
parts," not "single-valued vs. range" — a range is the clearest case of multiple coordinated
parts (two endpoints), so this widget needs Save the same way `LayrzDateTimeInput` needs it for
its date+time parts despite being single-valued by type.

An involuntary close (tap-outside, Escape) **discards the in-panel draft**. Reopening always
starts clean from `value`, never from wherever the user had gotten to mid-selection.

## Range Selection — Endpoint-Adjust Model

The day grid uses the endpoint-adjust selection model shared by every contiguous range widget in
this library. The old layrz_theme "interior locked, only endpoints deselectable" model is
**retired** — it never applied to the old date-range picker's own documentation in the first
place (it was month-specific).

- **Empty** → tap sets the anchor (first endpoint).
- **Anchor** → a second tap completes the range, auto-swapping start/end if the second tap lands
  before the anchor, so the user never has to tap in chronological order.
- **Complete** → re-tapping either endpoint adjusts that edge; the other edge stays fixed.
- **Complete** → a tap on an interior cell is **visibly rejected**. Interior cells are styled
  persistently non-interactive from the moment a range exists — not only after a rejected tap —
  so a keyboard/pointer user reads them as locked before ever tapping one.
- **Complete** → a tap outside the current range extends the nearer endpoint toward the tapped
  cell.

All of this feedback — locked-interior styling and the rejection reaction — is colour/opacity/
cursor only, never a geometry change (D15). `LayrzDateRangeInput` is contiguous-only; it does not
support the non-consecutive (arbitrary) selection that `LayrzMonthRangeInput` alone offers in this
family.

**Visuals: a flat, continuous bar, not per-cell circles.** A completed range renders as one
unbroken `primary`-colored bar behind the row, rounded only at the range's true start/end and
square where the range continues into an adjacent week — endpoints included, so the start and end
days are not visually distinguished from an interior day once the range is complete. This was an
explicit ruling (*"instead of adding the circles, just let's do the row, the circle looks
weird"*), flagged as a usability trade-off but implemented as asked. Day numerals switch to the
primary color's contrasting foreground so they stay legible against the solid fill.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `LayrzDateRange?` | The currently committed range. |
| `onChanged` | `ValueChanged<LayrzDateRange>?` | Called with the new range when the user presses Save. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when empty. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `firstDay` | `DateTime?` | Earliest selectable date, inclusive. |
| `lastDay` | `DateTime?` | Latest selectable date, inclusive. |
| `disabledDays` | `Set<DateTime>` | Individually disabled dates. |
| `firstDayOfWeek` | `int` | Which weekday starts each week. Defaults to `DateTime.monday`. |
| `showWeekNumbers` | `bool` | Whether the ISO week-number gutter renders. |
| `pattern` | `String` | A `strftime`-style pattern used to format each endpoint. Defaults to `'%Y-%m-%d'`. |
| `formatter` | `String Function(LayrzDateRange)?` | A full-control override for formatting `value` into display text. |
| `controller` | `TextEditingController?` | The anchor field's text controller. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

## The `LayrzDateRange` Type

`value` is a `LayrzDateRange` — an immutable class with **non-nullable** `start`/`end` fields,
always ordered (`start <= end`). This replaces the old layrz_theme shape of a `List<DateTime>`
runtime-asserted to have exactly two elements. There is no library-wide generic range type; this
class is scoped to date ranges specifically. Use `LayrzDateRange.fromUnordered(a, b)` when
assembling a range from two possibly-reversed values; the plain constructor takes ordering as a
caller contract.

## Formatting

Each endpoint formats through the house `strftime`-style formatter (Python `datetime` directives,
not `intl`), joined with the localized range separator. Migration continuity: the pattern string
carries over unchanged from `ThemedDateRangePicker`.

## Timezone Handling

Endpoints are constructed via `sameZoneDate` so a `TZDateTime` round-trips in its own zone rather
than being re-anchored to the host's local zone.

## Keyboard Navigation (WCAG 2.1.1 Level A)

Same day-grid contract as [LayrzDateInput](LayrzDateInput): arrow keys move focus, `Home`/`End`
move within the focused row, `PageUp`/`PageDown` step the displayed month, `Enter`/`Space`
selects/adjusts the focused date per the endpoint-adjust rules above. This lands concurrently with
this documentation pass (unit `U10`) — the shipped `grid_keyboard_handler.dart` is authoritative
if it differs from this summary.

## Validation vs. Selection

Range-length limits (e.g. "no more than 30 days") are explicitly out of scope for the picker
surface — that is a validation concern the caller enforces via `errors`, not something
`LayrzDateRangeInput` encodes itself.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  LayrzDateRange? _range;

  @override
  Widget build(BuildContext context) {
    return LayrzDateRangeInput(
      labelText: 'Booking window',
      value: _range,
      onChanged: (value) => setState(() => _range = value),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedDateRangePicker` → `LayrzDateRangeInput`.
- Value type changed from a runtime-asserted `List<DateTime>` to the typed, non-nullable
  `LayrzDateRange`.
- Selection model changed from "interior locked" to endpoint-adjust (see above) — this is a
  genuine behavior change, not just a rename.
- `pattern` (the `strftime` format string) carries over unchanged.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzDateInput](LayrzDateInput) — the single-date counterpart
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D74, D75, D76
