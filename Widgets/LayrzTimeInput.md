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
Opens through [`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to a centered
`LayrzDialog` at `>= 960px` or a `LayrzBottomSheet` below that. Both branches carry a
`LayrzPickerDialogHeader` (the field's `labelText` as the title, plus a single close "X") as the
first thing inside the surface's content.

**Container history (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):**
before DESIGN-98 this widget opened through `LayrzAnchoredPanel` on desktop. DESIGN-98 moved it
onto the now-deleted `LayrzEndDrawer`; the desktop container is now `LayrzResponsiveModal`'s dialog
branch.

## Commit Model — Cancel/Save (no longer live-committing)

`LayrzTimeInput` used to report continuously: every field edit fired `onChanged` live, with no
discrete commit gesture and no Save step at all (D75). **DESIGN-98 retired that**
([D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):
editing a field now only updates the drawer's in-progress draft; `onChanged` fires exactly once,
when the user presses Save, with whatever the fields currently hold. Cancel discards the edits and
reverts to `value`. There is **no Clear action** — same reasoning as `LayrzDateInput`: a single
time value has nothing to reset to empty independently of Cancel.

**Save is always enabled**, unlike every other picker in this family. An unset `value` seeds the
fields to midnight (`00:00`) rather than leaving them blank, and midnight is itself a valid,
committable time — there is no "has the user touched this" gate the way `LayrzDateInput`/
`LayrzMonthInput` gate Save on a genuine selection. Escape and a barrier tap both behave like
Cancel — they discard the draft and close without reporting anything.

## Time Entry — Digital Clock, Not Field Rows

**Digital-clock layout.** The picker surface renders big editable `HH : MM` digit boxes (plus an
optional `: SS` group when `showSeconds` is true), each a bare, chrome-free editable text box —
not `LayrzNumberInput`, not `LayrzTextInput`. In 12-hour mode a horizontal AM/PM toggle renders
below the digit row. This replaced the earlier `LayrzNumberInput`-backed field-row layout this page
used to describe.

- `showSeconds` shows or hides the seconds digit group; when hidden, only the hour and minute
  groups (plus their colon separator) render.
- `use24HourFormat` defaults to `true` — a deliberate reversal of the old layrz_theme picker's
  12-hour default. Setting it to `false` switches the hour group to a `1`–`12` range and renders
  the AM/PM toggle below the digits.
- No interval snapping — any minute/second value 0–59 is accepted; there is no stepping to
  multiples of 5 or similar.
- Each digit group lets the user type freely while it holds focus; the typed value is only clamped
  into range and reported when the field loses focus or the user submits it (Enter / the keyboard's
  "done" action) — not on every keystroke, so typing a second digit is never fought by an
  in-progress clamp.
- Out-of-range typed input is **clamped on blur/submit, not dropped**.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `LayrzTimeOfDay?` | The currently selected time. |
| `onChanged` | `ValueChanged<LayrzTimeOfDay>?` | Called with the drafted time once the user presses Save. |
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

Each digit box accepts direct digit entry (digits only; two characters max) with normal text-caret
movement. `Tab` moves between the hour, minute, (optional) second, and meridiem control in that
order — this is Flutter's own default focus traversal in source order, with no custom
`FocusTraversalPolicy` needed. There is no arrow-key up/down stepping on the digit boxes
themselves. This lands concurrently with this documentation pass (unit `U10`); the shipped
keyboard handler is authoritative if it differs from this summary.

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
- The old picker's clock/dial UI is gone; time entry is now the digital-clock digit-box layout
  described above (an earlier revision of this widget briefly used `LayrzNumberInput` field rows
  instead — that layout is also gone).
- `use24HourFormat` default flipped from 12-hour to 24-hour.
- `pattern` carries over unchanged.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzTimeRangeInput](LayrzTimeRangeInput) — the start/end counterpart
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75, D76
