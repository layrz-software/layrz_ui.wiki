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

The selection surface (`LayrzDateSurface`) opens through:

- `LayrzAnchoredPanel` at viewports `>= 960px`
- `LayrzBottomSheet` below `960px` (`context.isCompact`)

There is **no dialog variant** — every picker in this family uses the same adaptive
anchored-panel/bottom-sheet container.

## Commit Model — Commit on Tap

`LayrzDateInput` is one of the three widgets in this batch that commit immediately: `onChanged`
fires the moment a day cell is tapped, and the panel/sheet closes on that same gesture. There is
no Save button and no in-panel draft state. This works for `LayrzDateInput` because a single date
is one atomic value with nothing else to coordinate — contrast this with `LayrzDateTimeInput`,
which is also single-valued by type but still requires a Save step because it must coordinate a
date part and a time part together (see that page's own commit-model section).

Closing the panel involuntarily (tap-outside, Escape) never commits a value — it simply closes.
Reopening always shows the calendar seeded from the current `value`, not from wherever the user
last browsed to.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `DateTime?` | The currently selected date. |
| `onChanged` | `ValueChanged<DateTime>?` | Called with the newly selected date on commit (tap). |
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
- [LayrzDateRangeInput](LayrzDateRangeInput) — the range counterpart
- [LayrzDateTimeInput](LayrzDateTimeInput) — combined date+time, single-valued but Save-gated
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D74, D75
