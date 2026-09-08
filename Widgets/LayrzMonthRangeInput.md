# LayrzMonthRangeInput

A Material-free month-range input field. Supports two mutually exclusive modes: arbitrary
(non-contiguous) multi-select, and consecutive (contiguous) range selection.

## Metadata

- **Replaces**: `ThemedMonthRangePicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## Composition and Container

Composes `LayrzInputChrome` directly, label/error text hoisted outside the chrome. Opens through
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to a centered `LayrzDialog` at
`>= 960px` or a `LayrzBottomSheet` below that. Both branches carry a `LayrzPickerDialogHeader` (the
field's `labelText` as the title, plus a single close "X") above the month grid.

**Container history (DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values)):**
before DESIGN-98 this widget opened through `LayrzAnchoredPanel` on desktop. DESIGN-98 moved it
onto the now-deleted `LayrzEndDrawer`, briefly making this widget dialog-free on desktop despite
the old layrz_theme month-range picker having been a dialog; Cancel/Save were already in-panel
before that move. The desktop container is now `LayrzResponsiveModal`'s dialog branch, so this
widget is a dialog on desktop once again, keeping the same Cancel/Save row and adding the header
described above.

## The Only Non-Contiguous Picker in This Family

`LayrzMonthRangeInput` is the **sole widget in this batch where a discontinuous selection is
reachable.** Every other range widget in the library (date, time, datetime) is contiguous-only —
this was an explicit, direct requirement from the maintainer, not inferred from the old widgets'
behavior.

`consecutive` selects the mode:

- `consecutive: false` (default) — arbitrary multi-select. Any set of months can be selected, in
  any order, with no adjacency requirement.
- `consecutive: true` — consecutive-months mode, behaving like
  [LayrzDateRangeInput](LayrzDateRangeInput)'s endpoint-adjust state machine (empty → anchor →
  complete-with-auto-swap → re-tap adjusts an endpoint → interior tap rejected → outside tap
  extends the nearer endpoint). All feedback is colour/opacity/cursor only (D15).

**Value shape depends on mode.** `onArbitraryChanged` fires a sorted `List<LayrzMonth>` in
arbitrary mode; `onRangeChanged` fires a `LayrzMonthRange` in consecutive mode. Exactly one of
`arbitraryValue`/`rangeValue` and one of `onArbitraryChanged`/`onRangeChanged` is meaningful at a
time, selected by `consecutive`.

`disabledMonths` is **ignored in consecutive mode**, matching old layrz_theme behavior.

**Visuals differ by mode.** In `consecutive: true` mode, a completed range renders as one flat,
continuous `primary`-colored bar behind the row — no per-cell card or shape, endpoints included,
mirroring `LayrzDateRangeInput`'s identical "no circles" ruling. In `consecutive: false` (arbitrary)
mode, each selected month is unaffected by that ruling and keeps its own individually filled,
rounded-rectangle pill — there is no contiguous run to draw a bar under, since arbitrary selection
has no adjacency concept at all.

## Commit Model — In-Panel Cancel/Save

This is one of the five widgets in the batch that coordinate multiple parts rather than
committing on a single tap — Cancel/Save live inside the panel, visible from the first frame, in
both modes. Involuntary close discards the draft; reopening always starts clean from
`arbitraryValue`/`rangeValue`.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `consecutive` | `bool` | Whether this widget operates in consecutive (contiguous) mode rather than the default arbitrary mode. |
| `arbitraryValue` | `List<LayrzMonth>` | The currently selected months in arbitrary mode. Ignored when `consecutive` is `true`. |
| `rangeValue` | `LayrzMonthRange?` | The currently committed range in consecutive mode. Ignored when `consecutive` is `false`. |
| `onArbitraryChanged` | `ValueChanged<List<LayrzMonth>>?` | Called with the new sorted month list when the user presses Save in arbitrary mode. |
| `onRangeChanged` | `ValueChanged<LayrzMonthRange>?` | Called with the new range when the user presses Save in consecutive mode. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when empty. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `minimum` | `LayrzMonth?` | Earliest selectable month, inclusive. |
| `maximum` | `LayrzMonth?` | Latest selectable month, inclusive. |
| `disabledMonths` | `Set<LayrzMonth>` | Individually disabled months. **Ignored in consecutive mode.** |
| `arbitraryFormatter` | `String Function(List<LayrzMonth>)?` | A full-control override for formatting the arbitrary selection. Takes precedence over `arbitraryPattern`. |
| `rangeFormatter` | `String Function(LayrzMonthRange)?` | A full-control override for formatting the consecutive range. Takes precedence over `rangePattern`. |
| `arbitraryPattern` | `String` | A `strftime`-style pattern for each month in the arbitrary comma-joined summary. Defaults to `'%b %Y'` (abbreviated month name). |
| `rangePattern` | `String` | A `strftime`-style pattern for each endpoint of the consecutive-mode summary. Defaults to `'%B %Y'` (full month name). |
| `controller` | `TextEditingController?` | The anchor field's text controller. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

## Arbitrary-Mode Summary Overflow

In arbitrary mode, the anchor shows a comma-joined list of formatted months (e.g. "Jan, Mar, Apr,
Sep"). Once the selection exceeds 4 months, the summary collapses to a localized count instead of
listing every month — this threshold is not a firm ruling; it is flagged for maintainer review.

## The `LayrzMonthRange` Type

Mirrors `LayrzDateRange`: an immutable class with non-nullable `start`/`end` `LayrzMonth` fields,
always ordered. It models only the contiguous case — arbitrary mode uses a plain
`List<LayrzMonth>` instead, since a discontinuous selection has no single start/end pair.

## Formatting

Month names resolve through the house `strftime` formatter's `%B`/`%b` directives (localized via
`LayrzUiL10n`) in both modes — never a hardcoded English switch statement.

## Keyboard Navigation (WCAG 2.1.1 Level A)

Same month-grid contract as `LayrzMonthInput`: arrow keys move focus, `PageUp`/`PageDown` change
the displayed year, `Enter`/`Space` selects/adjusts the focused month per whichever mode is
active. This lands concurrently with this documentation pass (unit `U10`); the shipped handler is
authoritative if it differs.

## Validation vs. Selection

Anything shaped like "is this selection valid" (e.g. a maximum span in consecutive mode) is a
validation concern for the caller via `errors`, not something the widget encodes.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  List<LayrzMonth> _months = const [];

  @override
  Widget build(BuildContext context) {
    return LayrzMonthRangeInput(
      labelText: 'Reporting months',
      arbitraryValue: _months,
      onArbitraryChanged: (value) => setState(() => _months = value),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedMonthRangePicker` → `LayrzMonthRangeInput`.
- Composition changed from a Material dialog to `LayrzResponsiveModal`'s dialog/bottom-sheet
  container.
- Consecutive-mode value type changed from a runtime-asserted `List<DateTime>` to the typed,
  non-nullable `LayrzMonthRange`.
- Selection model in consecutive mode changed from "interior locked, only endpoints deselectable"
  to endpoint-adjust — a genuine behavior change, not just a rename.

## Related Documents

- [Input Contract](Input-Contract)
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzMonthInput](LayrzMonthInput) — the single-month counterpart
- [LayrzDateRangeInput](LayrzDateRangeInput) — the contiguous-only date-range sibling this
  widget's consecutive mode mirrors
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D75, D76
