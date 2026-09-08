# LayrzDurationInput

Time span selection field with day, hour, minute, and second components.

> **Specification Status**: `LayrzDurationInput` has **shipped** and is implemented at
> `lib/src/inputs/src/duration/duration_input.dart` (+ `duration_picker_panel.dart`). The
> section below marked **Shipped behavior** describes the actual, current implementation.
>
> Everything below that, starting at "Metadata", is the **original pre-implementation design
> sketch** carried over from the `layrz_theme` migration plan. It predates the actual
> implementation and **does not match the shipped API** in several places (for example: the
> shipped surface opens via [`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to
> a `LayrzDialog` on desktop / `LayrzBottomSheet` on mobile, not a `RawDialog`; `visibleUnits` is a
> `Set<LayrzDurationUnit>`, not `List<LDurationUnit>`; the summary format is controlled by the
> `LayrzDurationFormat` enum (`long`/`short`), not a fixed "and"-joined humanization; there is no
> `label` widget parameter, `suffixIcon`, or `prefixIcon` — the field exposes no prefix/suffix
> parameters at all). Reconciling the rest of this legacy sketch with the shipped widget is out of
> scope for this unit and is left for a dedicated documentation pass.

## Shipped behavior: container and actions (DESIGN-98, superseded by a later dialog move)

**Desktop opens a dialog via [`LayrzResponsiveModal.show`](LayrzResponsiveModal), not the
now-deleted `LayrzEndDrawer`.** DESIGN-98 first moved this widget from `LayrzAnchoredPanel` (which
used `LayrzAnchoredPanelWidthPolicy.matchAnchor` to cover the field itself, with Reset as the
panel's only pinned action) onto `LayrzEndDrawer`, whose `actions` row sat flush with the drawer's
bottom edge regardless of content height. `LayrzEndDrawer` has since been removed entirely: the
desktop surface is now `LayrzResponsiveModal`'s `LayrzDialog` branch (the maintainer reported the
anchored overlay "kinda weird" for this field after live usage), carrying a
`LayrzPickerDialogHeader` (the field's `labelText` as the title, plus a single close "X") above the
unit fields. The compact (mobile) branch is unaffected — it still opens a `LayrzBottomSheet`.

**The two branches now keep genuinely different commit models — this is not container-only.**
- **Wide (dialog)**: draft-then-Save. Field edits update an in-dialog draft only;
  `widget.onChanged` fires exactly once, when the user presses Save. Cancel discards the draft.
  Reset remains its own "clear and I'm done" gesture, distinct from Save: it zeroes the draft,
  reports the zeroed duration immediately, and closes the dialog in one action. The dialog's
  `actions` row is Cancel/Reset/Save.
- **Compact (sheet)**: live-commit, unchanged from the pre-DESIGN-98 mobile contract. Every field
  edit forwards straight to `onChanged` with no buffered draft and no discrete commit gesture;
  Reset is the sheet's only closing action, as its own inline button inside the panel rather than a
  pinned `actions` row.

**Save is always enabled** on the wide (dialog) branch, unlike the eight date/time pickers (whose
Save is gated on "has the user actually chosen something"). A non-null `value` equal to
`Duration.zero` is a genuine, displayable, committable value in its own right — there is no "has
the user touched this" gate to apply, so Save never needs to be disabled.

## Shipped behavior: external clock affordance

`LayrzDurationInput` renders a clock-style icon (`MdiIcons.clockOutline`) that identifies the
field as a duration picker. Added because the field previously had **no visual affordance at
all** distinguishing it from a plain read-only text field.

- **External sibling, not a slot.** The icon is *not* placed in the chrome's `prefixSlot` or
  `suffixSlot` — both remain completely empty (`LayrzInputPrefixSlot()` /
  `LayrzInputSuffixSlot()`, no icon/widget/text) and free for a caller to use, the same way
  every other slot-bearing input in this package keeps its slots free of its own chrome. The
  icon instead sits beside the chrome, inside one outer bordered container — the same
  composition `LayrzNumberInput` uses for its increment/decrement step controls: a `Row` of
  `[chrome, icon]`, with the inner `LayrzInputChrome` given `showBorder: false` and
  `borderRadius: BorderRadius.zero` so its own box never paints a competing border, and the
  outer `Container` drawing the single unified border and radius. `LayrzInputChrome` needed no
  change to support this — `showBorder` and `borderRadius` already existed on it for exactly
  this purpose.
- **Present on both bands.** The icon renders identically whether the field opens the desktop
  anchored panel or the mobile bottom sheet — it is part of the shared anchor composition both
  bands render, not duplicated per band.
- **State-matched color, no separate tracking.** The icon's color is read from the same
  `LayrzInputStyleSpec` the chrome itself resolves for its text color — `fg1` at rest, `fg4`
  when `disabled`, and the danger color when `errors` is non-empty — so it always agrees with
  the field's current state without the icon tracking hover/focus/disabled on its own. A left
  divider (the same error-aware color logic as `NumberFieldControl`'s cap divider) separates it
  visually from the chrome.
- **Decorative — excluded from semantics.** The icon carries no accessible name and is wrapped
  in `ExcludeSemantics`; the field's own `Semantics` node (label, `button: true`, enabled
  state) already describes the control, so the icon is never announced as a second, unlabeled
  element.

## Shipped behavior: dialog width and field layout

**The dialog's default 480px width ([`LayrzDialogConfig.maxWidth`](LayrzDialog)) forces two fields
per row, using short-form unit labels, superseding the drawer's own one-field-per-row layout.**
Before DESIGN-98, the desktop panel used `LayrzAnchoredPanelWidthPolicy.matchAnchor` to track the
anchor field's own rendered width, which on a wide field could exceed 900px and fit all four unit
fields on one row with long-form labels; the drawer that DESIGN-98 introduced in turn forced one
field per row at its own fixed 420px width. With `LayrzEndDrawer` removed and the desktop surface
now `LayrzResponsiveModal`'s dialog branch, `LayrzDurationPickerPanel`'s own `sp2` padding leaves
roughly 432px of measured width inside the dialog's 480px default (minus `LayrzDialog`'s own panel
padding) for its `LayoutBuilder` — solving the panel's own minimum-field-width math against that
budget yields two fields per row, each rendering at roughly half that width (~213px), which is
**below** the narrow-label threshold — so the **short-form** unit labels are what actually render
at the dialog's default width, not the long-form ones the drawer's single-column layout allowed.
The user-visible change is a more compact, two-column picker rather than either of the previous
one-row or one-column layouts.

**Field edits update an in-dialog draft only (wide branch) — Save commits it, Cancel discards it,
Reset zeroes-and-closes in one gesture.** See the "Container and actions" section above for the
full commit-model history and the compact branch's separate live-commit contract.

**Unit fields are integers, not decimals.** Day/hour/minute/second values render as whole numbers
(e.g. `2`, not `2.0`) and reject a typed decimal separator at the formatter level.

**The field now styles itself as errored.** With one or more `errors`, the field renders the
danger border and fill, matching every other input in the package. It previously could not: the
field passed `readOnly: true` into its own style resolution, and the resolver's precedence ranks
`readOnly` above `error`, so the danger styling was silently suppressed regardless of how many
errors were supplied. `LayrzDurationInput` exposes no `readOnly` parameter of its own — the flag
described an internal fact about the field (it never accepts typed input, see the read-only anchor
note above), not a caller-supplied state, and fixing this did not add one.

## Metadata

| Property | Value |
|---|---|
| **Mirror** | `ThemedDurationInput` |
| **Phase** | M3 Inputs |
| **Domain** | Inputs |
| **SDK Primitive** | Composes `LayrzInputChrome` directly (D63) — **not** `LayrzTextInput` — with [`LayrzResponsiveModal`](LayrzResponsiveModal) resolving to `LayrzDialog` (desktop) / `LayrzBottomSheet` (mobile) hosting `LayrzNumberInput` controls |

## Conformance

`LayrzDurationInput` conforms to the [Input Contract](Input-Contract). Like every other input in this library, it composes `LayrzInputChrome` directly (per [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)), never `LayrzTextInput`, and opens a selection surface on tap. The entire contract applies: labels, prefix/suffix, help affordance, focus management, padding, and validation error display.

## Value Type and Selection Surface

- **Value type**: `Duration` — represents a time span (days, hours, minutes, seconds)
- **Selection surface**: Dialog with numeric input fields for each time unit
- **Summary display**: The field displays the duration in human-readable format (e.g., "2 days 3 hours 15 minutes"); unselected state shows placeholder or empty
- **Formatting**: Duration is formatted using human-readable language (e.g., "2 days, 3 hours, and 15 minutes")

## Deltas from the Input Contract

### Duration Composition

```dart
// Design sketch — illustrative only
class LayrzDurationInput extends StatefulWidget {
  /// The currently selected duration.
  final Duration? value;

  /// Callback invoked when user changes the duration.
  final void Function(Duration?)? onChanged;

  /// Which time units are visible in the picker.
  /// Supported: day, hour, minute, second.
  /// Defaults to all four.
  final List<LDurationUnit> visibleUnits;

  const LayrzDurationInput({
    required this.value,
    this.onChanged,
    this.visibleUnits = const [
      LDurationUnit.day,
      LDurationUnit.hour,
      LDurationUnit.minute,
      LDurationUnit.second,
    ],
    // ... shared contract parameters (label, placeholder, prefix, suffix, etc.)
  });
}

enum LDurationUnit {
  /// Day unit (24-hour increment)
  day,

  /// Hour unit (0–23 range; wraps when combined with days)
  hour,

  /// Minute unit (0–59 range; wraps when combined with hours)
  minute,

  /// Second unit (0–59 range; wraps when combined with minutes)
  second,
}
```

### Dialog Layout

Inside the dialog:
- Each visible unit is rendered as a numeric input field with a label and suffix (e.g., "Days: [2]")
- Numeric inputs display step buttons (+/−) or spin controls
- Minimum value for all units is 0; no maximum constraints

### Formatting

The field displays the duration as human-readable text, e.g.:
- `"2 days, 3 hours, and 15 minutes"` (with localized "and")
- `"1 hour 30 minutes"` (short format if only two units)
- `"45 seconds"` (single unit)

The format depends on which units are visible; hidden units are omitted from the summary.

### Inherits from Input Contract

All of the following are inherited from `LayrzTextInput`:
- **labelText** and **label** (mutually exclusive)
- **placeholder**
- **prefixIcon**, **prefixWidget**, **onPrefixTap** (mutually exclusive icon and widget)
- **suffixIcon**, **suffixWidget**, **onSuffixTap** (mutually exclusive icon and widget)
- **helpTitleText**, **helpContentText** (two-part help tooltip)
- **readOnly** (always true for duration input)
- **onTap** (opens the duration picker dialog)
- **focusNode**, **controller** (focus and value management)
- **dense** (bool, default false) — `pd2`/10px by default, `pd1`/6px when true, identically on every viewport (`isCompact` no longer varies this). No `padding` override (D66)
- **disabled** and error display

## Reference: Current layrz_theme API

`ThemedDurationInput` (source: `lib/src/inputs/src/general/duration_input.dart`):

| Parameter | Type | Notes |
|---|---|---|
| `value` | `Duration?` | Currently selected duration |
| `onChanged` | `Function(Duration?)?` | Callback when duration changes |
| `errors` | `List<String>` | Error messages (default: []) |
| `labelText` | `String?` | Label text (or use `label` Widget instead) |
| `label` | `Widget?` | Label widget (mutually exclusive with `labelText`) |
| `suffixIcon` | `IconData?` | Icon in suffix slot |
| `prefixIcon` | `IconData?` | Icon in prefix slot |
| `disabled` | `bool` | Disable the field (default: false) |
| `padding` | `EdgeInsets?` | Field padding |
| `visibleValues` | `List<ThemedUnits>` | Which units to display (default: day, hour, minute, second) |

`ThemedUnits` enum:
- `year` (not supported in duration picker; mentioned for reference)
- `month` (not supported)
- `week` (not supported)
- `day`
- `hour`
- `minute`
- `second`
- `millisecond` (not typically used)

Supported units for `ThemedDurationInput`:
```dart
const kThemedDurationSupported = [
  ThemedUnits.day,
  ThemedUnits.hour,
  ThemedUnits.minute,
  ThemedUnits.second,
];
```

## Dependencies and Blockers

- **LayrzTextInput** — must ship first; LayrzDurationInput composes it.
- **LayrzNumberInput** — required for numeric controls inside the picker dialog.
- **LayrzTooltip** — required for help affordances if using `helpTitleText` / `helpContentText`.
- **Material-free TextSelectionControls** — if LayrzTextInput requires copy/paste in read-only mode, this blocker applies.
- **i18n Support** — humanized duration formatting requires localization strings for unit names (days, hours, minutes, seconds).

## Implementation Notes from layrz_theme

- **Step controls**: The numeric input controls inside the dialog include +/− step buttons for easy adjustment.
- **Reset button**: The dialog includes a "Reset" button to set all units to 0.
- **Field value update**: When the dialog closes, the field's display text is updated with the newly formatted duration.
- **Humanized formatting**: The duration is formatted using a humanization library; the format respects the visible units and the current locale.

## Open Questions

1. **Additional time units**: Should year, month, and week be added as optional visible units? Currently, only day/hour/minute/second are supported.

2. **Unit constraints**: Should there be maximum values for each unit (e.g., hours capped at 23, minutes at 59)? Or should overflow be allowed and calculated into days?

3. **Formatting options**: Should there be a `valueFormatter` callback to customize the human-readable summary display? Or is localized humanization the only option?

4. **Keyboard entry**: Can users type values directly into the numeric input fields, or only use step buttons?

5. **Negative durations**: Should negative durations be supported, or are all values constrained to ≥ 0?

6. **Dialog height/constraints**: Is the dialog height fixed, or does it adapt based on the number of visible units?

7. **Millisecond precision**: Should millisecond duration component be supported if needed (e.g., for timeout values)?

---

**Last updated**: 2026-09-07 — desktop moved from the (by-then-deleted) `LayrzEndDrawer` to
`LayrzResponsiveModal`'s `LayrzDialog` branch; the dialog's default 480px width now forces two
fields per row with short-form labels; the wide (dialog) and compact (sheet) branches now keep
genuinely different commit models (wide: Cancel/Reset/Save over a buffered draft; compact:
live-commit with Reset only) — see the two "Shipped behavior" sections above. **2026-09-02**
(DESIGN-98, [D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values) — desktop moved from `LayrzAnchoredPanel` to the (since-deleted) `LayrzEndDrawer`, forcing one field per row at the drawer's fixed 420px width; the drawer carried Cancel/Reset/Save with field edits buffered to an in-drawer draft until Save, replacing the earlier `onChanged`/`onReset` live-commit split; Save is always enabled on that branch and `Duration.zero` is a valid committed value; corrected the Metadata/Conformance sections' stale "composes `LayrzTextInput`" claim to `LayrzInputChrome` directly, per D63). **2026-08-26 (v0.0.13)**: documented integer-only unit fields and the field's error styling fix; duration-external-affordance's external clock affordance icon note from 2026-08-25 remains; the remaining pre-implementation sections are unchanged and still need a full documentation pass.  
**Related documents**: [`Input Contract`](Input-Contract), [`LayrzResponsiveModal`](LayrzResponsiveModal), [`Component Catalog`](Component-Catalog), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Decisions`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D76
