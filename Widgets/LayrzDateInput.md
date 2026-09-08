# LayrzDateInput

A Material-free single-date input field. Anchors a read-only text field and opens a day-grid
selection surface on tap.

## Metadata

- **Replaces**: `ThemedDatePicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## Composition and Container

`LayrzDateInput` composes `LayrzInputChrome` directly, exactly like every other input in the
library — it never wraps or extends `LayrzTextInput`. The label and footer (error text) are
hoisted into a `Column` around the chrome, so the chrome's own box stays the anchor's rect; the
selection surface anchors to that rect, not to the label above it.

The selection surface (`LayrzDateSurface`) opens through [`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to:

- a centered `LayrzDialog` at viewports `>= 960px`
- a `LayrzBottomSheet` below `960px` (`context.isCompact`)

Both branches carry a `LayrzPickerDialogHeader` — the field's `labelText` as the title, plus a
single close ("X") affordance — rendered as the first thing inside the surface's own content, so
it appears identically on the dialog and the sheet.

**Container history (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):**
before DESIGN-98 this widget opened through `LayrzAnchoredPanel` on desktop. DESIGN-98 moved every
date/time picker onto the now-deleted `LayrzEndDrawer`, which made Cancel/Save (below) possible in
the first place — an anchored panel had nowhere to pin a persistent action row. `LayrzEndDrawer`
has since been removed entirely; the desktop container is now `LayrzResponsiveModal`'s dialog
branch, which keeps the same Cancel/Save action row and adds the header described above.

## Commit Model — Cancel/Save (no longer commit-on-tap)

`LayrzDateInput` used to be one of three widgets in this family that committed immediately on tap,
with no Save step at all (D75). **DESIGN-98 retired that** ([D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):
tapping a day cell now only updates the drawer's in-progress draft; `onChanged` fires exactly once,
when the user presses Save, with the drafted date. Cancel discards the draft and closes without
reporting anything. There is **no Clear action** — a single date has nothing to reset to empty
independently of Cancel, so the `actions` row is Cancel/Save only.

Escape and a barrier tap (tapping outside the drawer) both behave exactly like Cancel — they
discard the draft and close, never committing a value. Reopening always re-seeds the drawer from
the current `value`, not from wherever the user last browsed to or drafted without saving.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `DateTime?` | The currently selected date. |
| `onChanged` | `ValueChanged<DateTime>?` | Called with the drafted date once the user presses Save. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when empty and no `labelText` is set. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `firstDay` | `DateTime?` | Earliest selectable date, inclusive. `null` means no lower bound. |
| `lastDay` | `DateTime?` | Latest selectable date, inclusive. `null` means no upper bound. |
| `disabledDays` | `Set<DateTime>` | Individually disabled dates, in addition to `firstDay`/`lastDay`. |
| `firstDayOfWeek` | `int` | Which `DateTime` weekday constant starts each week. Defaults to `DateTime.monday`. |
| `showWeekNumbers` | `bool` | Whether the ISO week-number gutter renders. Defaults to `true`. |
| `pattern` | `String` | A `strftime`-style pattern used to format `value` for display. Defaults to `'%Y-%m-%d'`. |
| `formatter` | `String Function(DateTime)?` | A full-control override for formatting `value`, taking precedence over `pattern`. |
| `controller` | `TextEditingController?` | The anchor field's text controller. Created and disposed internally if omitted. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. Created and disposed internally if omitted. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

At least one of `labelText`/`hintText` must be non-null; `firstDayOfWeek` is asserted to be within
`DateTime.monday..DateTime.sunday`.

## Formatting

Formatting goes through the library's house `strftime`-style formatter
(`lib/src/formatting/`), which takes Python `datetime` directives — `%Y %y %m %d %H %I %M %S %B
%b %A %a %p %j %%` — **not** `intl`/`DateFormat` patterns. Malformed or unsupported directives
pass through literally rather than throwing.

**Migration continuity**: this is the one place this batch preserves the old API rather than
breaking it. `ThemedDatePicker` already used `strftime`-style patterns (`pattern: '%Y-%m-%d'`), so
a caller migrating to `LayrzDateInput` keeps their existing pattern string unchanged.

`strptime`-style parsing is deliberately not provided — the field is read-only and commits only
from a tap, so there is no free-text input to parse back into a `DateTime`.

## Timezone Handling

`value` and every date reported through `onChanged` are constructed via the calendar module's
`sameZoneDate` (exported for picker use, see
[D74](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d74-amendment-to-d72--samezonedatesamezonedatetime-exported-for-picker-use-s5)),
so a caller passing a `package:timezone` `TZDateTime` gets a `TZDateTime` back in the same zone,
never silently re-anchored to the host's local zone.

## Keyboard Navigation (WCAG 2.1.1 Level A)

In the day grid: arrow keys move focus by one day (`ArrowUp`/`ArrowDown` move by one week),
`Home`/`End` move to the first/last day of the focused cell's own row, `PageUp`/`PageDown` step
the displayed month, and `Enter`/`Space` select the focused day. Disabled cells are skipped by
arrow/paging navigation rather than landed on inert.

This contract is landing concurrently with this documentation pass (unit `U10`,
`lib/src/pickers/src/shared/`); if a keyboard behavior above has changed by the time you are
reading this, the shipped `grid_keyboard_handler.dart` is authoritative over this page.

## Validation vs. Selection

Restricting *which* dates are selectable (`firstDay`, `lastDay`, `disabledDays`) is a
selection-surface concern and is supported directly. Anything shaped like "is this already-chosen
value valid" — e.g. a business-rule check on the committed date — is a validation concern, owned
by the caller via `errors`, not something the picker itself encodes.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  DateTime? _date;

  @override
  Widget build(BuildContext context) {
    return LayrzDateInput(
      labelText: 'Start date',
      value: _date,
      onChanged: (value) => setState(() => _date = value),
      firstDay: DateTime.now(),
      pattern: '%Y-%m-%d',
    );
  }
}
```

## Migration from layrz_theme

- `ThemedDatePicker` → `LayrzDateInput`; the `*Picker` suffix is retired.
- Composition changed from a Material dialog to the anchored-panel/bottom-sheet container shared
  by the whole picker family — there is no dialog variant.
- `pattern` (the `strftime` format string) carries over unchanged — the one continuity in an
  otherwise-breaking migration.
- `padding` is **not** a parameter — the M1-token-based per-caller padding described by older
  drafts of this page was removed; every input uses the same padding regardless of viewport (see
  [D66](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)).

## Related Documents

- [Input Contract](Input-Contract) — the shared contract every `Layrz*Input` conforms to
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzDateRangeInput](LayrzDateRangeInput) — the range counterpart
- [LayrzDateTimeInput](LayrzDateTimeInput) — combined date+time, single-valued but Save-gated
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D74, D75, D76
