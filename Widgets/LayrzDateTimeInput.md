# LayrzDateTimeInput

A Material-free single-datetime input field. Combines a day grid and a digital-clock time panel as
two `LayrzTabView` tabs ("Date" / "Time") inside a single dialog/bottom-sheet surface.

## Metadata

- **Replaces**: `ThemedDateTimePicker` **and** `ThemedDateTimeSteppedPicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## `LayrzDateTimeInputPresentation` — Deprecated and Fully Inert (DESIGN-98)

**There is no separate `LayrzDateTimeSteppedInput` class**, and as of DESIGN-98 the `presentation`
parameter itself no longer changes anything. `LayrzDateTimeInputPresentation` is marked
`@Deprecated` and accepted-but-ignored by `LayrzDateTimeSurface`; passing either value compiles
but has no visible effect.

Historically (DESIGN-51 collapsed into DESIGN-49, then superseded by DESIGN-98):

- `LayrzDateTimeInputPresentation.tabbed` (default) — the date grid and time fields sat behind two
  selectable tab headers inside the same panel.
- `LayrzDateTimeInputPresentation.stepped` — the date grid was shown first; selecting a date
  advanced to a separate time step.

Both arrangements existed because the old `LayrzAnchoredPanel` container was too cramped to show
the date grid and the time panel at once. The now-deleted `LayrzEndDrawer`'s extra vertical room
removed that constraint, and for a time `LayrzDateTimeSurface` rendered both parts stacked in one
scroll — that stacked layout has since been replaced in turn by a `LayrzTabView` with two tabs,
"Date" and "Time" (see Composition and Container below), because the stacked column read as
visually heavy once the picker header was added on top of it. Either way, this is a distinct,
later layout choice, unrelated to this deprecated, fully-inert `presentation` (tabbed/stepped)
split — that split was about *separate screens*, this is about tabs within one screen. The enum is
kept, not removed, purely so an existing caller passing `presentation:` explicitly does not hit a
breaking removal with no migration signal.

## Composition and Container

Composes `LayrzInputChrome` directly, label/error text hoisted outside the chrome. Opens through
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to a centered `LayrzDialog` at
`>= 960px` or a `LayrzBottomSheet` below that. Both branches carry a `LayrzPickerDialogHeader` (the
field's `labelText` as the title, plus a single close "X") above the "Date"/"Time" `LayrzTabView`.

**Container history (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):**
before DESIGN-98 this widget opened through `LayrzAnchoredPanel` on desktop. DESIGN-98 moved it
onto the now-deleted `LayrzEndDrawer`; Cancel/Save were already in-panel before that move and are
unchanged by later changes. The desktop container is now `LayrzResponsiveModal`'s dialog branch,
which keeps the same Cancel/Save row and adds the header described above. The drawer's extra
vertical room is what first let the `tabbed`/`stepped` `presentation` split above collapse into a
single stacked layout, which was itself later replaced by the "Date"/"Time" tabs described above.

## Commit Model — In-Panel Save, Despite Being Single-Valued

This is the widget most likely to be misread from its value type. `LayrzDateTimeInput` is
single-valued *by type* — its value is one `DateTime?` — and yet it carries a Save button exactly
like the range widgets. The reason: committing a `DateTime` requires the date part and the time
part to both be genuinely set by the user, which is a two-part coordinated commit exactly like a
range's two endpoints. The rule that decides Save-vs-commit-on-tap is **"one atomic value vs.
multiple coordinated parts," not "single-valued vs. range."** A reader who infers the commit model
from the value type alone gets this widget wrong.

Committing on the date tap (as `LayrzDateInput` does) would close the drawer before the user ever
reached the time fields. `onChanged` fires only once, on Save, with both parts combined — never
before the date part is set (see the midnight note below for what "both parts" now actually
requires).

**Midnight is a valid, committable value.** The time part seeds from `value`'s own time when
`value` is non-null; when `value` is `null`, the time part seeds to midnight (`00:00`) rather than
staying unset. Save's enablement follows the **date** part alone
(`LayrzDateTimeSurfaceState.canSave => _date != null`) — it never checks whether the time was
independently touched. This reverses D75's original "no midnight default, Save disabled until both
parts are genuinely set" ruling, superseded by
[D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values):
picking a date and pressing Save without ever touching the time fields commits that date at
midnight, which is a genuine, intentional value, not a placeholder for "unset."

Each picker is visually self-consistent about its commit model from the first frame — a user never
has to guess whether a tap already committed a value.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `DateTime?` | The currently selected datetime. |
| `onChanged` | `ValueChanged<DateTime>?` | Called with the combined date and time once the user presses Save. Never called before the date part is set; the time part may be the seeded midnight default if the user never touched it. |
| `presentation` | `LayrzDateTimeInputPresentation` | **Deprecated, fully inert (DESIGN-98).** Accepted for migration continuity only — see the section above. |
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

Date grid (the "Date" tab): same arrow/`Home`/`End`/`PageUp`/`PageDown`/`Enter`/`Space` contract as
[LayrzDateInput](LayrzDateInput). Time panel (the "Time" tab): each digit box accepts direct digit
entry, clamped on blur/submit, with `Tab` moving through hour → minute → optional second →
meridiem in source order — see [LayrzTimeInput](LayrzTimeInput)'s own keyboard section for the full
digit-box contract. The two tabs themselves are switched via the `LayrzTabView` tab headers, not by
tabbing through one continuous scroll. This lands concurrently with this documentation pass (unit
`U10`); the shipped handler is authoritative if it differs from this summary.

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
      onChanged: (value) => setState(() => _value = value),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedDateTimePicker`/`ThemedDateTimeSteppedPicker` → `LayrzDateTimeInput`. `presentation` still
  accepts either enum value but is fully inert (DESIGN-98) — there is no separate widget class for
  the stepped variant, and no remaining tabbed/stepped layout distinction either.
- The time part now seeds to midnight (`00:00`) when unset, and Save is gated on the date part
  alone — see the Commit Model section above. This reverses the D75-era "Save disabled until both
  parts are genuinely set" behavior.
- `pattern` carries over unchanged.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzDateInput](LayrzDateInput) — date-only variant
- [LayrzTimeInput](LayrzTimeInput) — time-only variant
- [LayrzDateTimeRangeInput](LayrzDateTimeRangeInput) — the range counterpart
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75, D76
