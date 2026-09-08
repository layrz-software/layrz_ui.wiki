# LayrzIconInput

A Material-free single-icon input field, sourced from the `flutter_mdi_remap`
package's ~7,447-entry Material Design Icons registry. Anchors a read-only
field showing the picked icon's glyph and name, and opens a searchable icon
grid picker surface on tap.

## Metadata

- **Replaces**: `ThemedIconPicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/src/icon/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)), through the `pickers/shared/picker_anchor.dart` helpers — **not** `LayrzTextInput`
- **Icon source**: [`package:flutter_mdi_remap`](https://pub.dev/packages/flutter_mdi_remap) (`MdiRemapIcon`, `findMdiRemapIconByName`, `allMdiRemapIcons`, `searchMdiRemapIcons`) — a ~7,447-entry Material Design Icons registry, rendered via `flutter_material_design_icons`'s `Icon(icon.data, ...)`

---

## Composition and Container

`LayrzIconInput` composes `LayrzInputChrome` directly, like every other
input in this module. The selection surface (`LayrzIconSurface`) opens
through [`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves
to:

- a centered `LayrzDialog` at viewports `>= 960px`
- a `LayrzBottomSheet` below `960px` (`context.isCompact`), configured with
  `LayrzBottomSheetConfig(scrollable: false, initialSize: 0.6, maxSize: 0.9,
  snapSizes: [0.6, 0.9])`

Both branches carry a `LayrzPickerDialogHeader` — the field's `labelText` as
the title, plus a single close ("X") affordance — above the search field and
icon grid described below. The dialog branch's own floating close icon is
suppressed (`showCloseIcon: false`) since the header already renders one,
avoiding a redundant second "X".

## Value Type — Stable `String?` `'mdi-...'` Name

`value` and `onChanged` are `String?` — the icon's stable `'mdi-...'` name
(e.g. `'mdi-account'`), **not** an `MdiRemapIcon` and **not** a raw
`IconData`. This mirrors [LayrzEmojiInput](LayrzEmojiInput)'s own "store
what a caller actually persists" contract, but resolves the opposite way for
the opposite reason:

- An emoji's `String` character **is** the stable, portable value on its
  own.
- An MDI icon's renderable `IconData` carries a codepoint that is **not**
  stable across `flutter_material_design_icons` package versions — only
  `MdiRemapIcon.name` is guaranteed stable, since it is the registry's own
  lookup key (`findMdiRemapIconByName`).

Storing the name string (rather than the `MdiRemapIcon` value type) keeps
this widget's public contract a plain, directly-serializable `String` —
exactly what a caller round-trips through a form model, a GraphQL mutation,
or local storage — while `findMdiRemapIconByName` resolves it back to a
renderable icon whenever this widget (or any other caller) needs to display
it.

**Round-trip contract:** a name a caller feeds back in from persisted
storage (that this widget never itself produced) resolves correctly as long
as it is a valid `flutter_mdi_remap` name recognized by
`findMdiRemapIconByName`. If `findMdiRemapIconByName` cannot resolve the
name, the field falls back to its empty/hint display rather than crashing.

## Commit-on-Tap — No Save Row

**Unlike every other Save-gated picker in this module** (date/time/month/
color/multi-select are all staged-with-Save), tapping an icon in the surface
both fires `onChanged` **and** closes the hosting surface immediately (via
`LayrzModalRoute.popIfCurrent`). There is no in-progress draft, no
Cancel/Save actions row at all — the opened dialog/sheet is passed no
`actions`, so Escape, a barrier tap, and the back gesture all simply close
the surface with no value picked, exactly like backing out without
choosing. Picking IS the decision for a single icon, mirroring
[LayrzEmojiInput](LayrzEmojiInput)'s identical commit-on-tap contract.

There is no Clear affordance — the only content-changing gesture is picking,
and backing out via Escape/barrier tap already covers "change nothing."

## Selection Surface

The surface (`LayrzIconSurface`) renders, top to bottom:

1. The `LayrzPickerDialogHeader` (title + close "X") described above.
2. A **search field**, matched case-insensitively against both
   `MdiRemapIcon.name` and `MdiRemapIcon.tags` via `searchMdiRemapIcons`. An
   empty query resolves to the full `allMdiRemapIcons()` registry
   (~7,447 entries).
3. A **virtualized grid** of icon glyphs, 8 columns wide, 44×44 logical
   pixel cells, keyboard-navigable (arrow keys, Enter/Space to select).

**Virtualization is required at this item count.** The grid is hosted with
`shrinkWrap: false` inside an `Expanded` section of the surface's own
bounded `Column`, so only the cells within (and slightly beyond) the visible
viewport are ever built — an eager/shrink-wrapped layout pass would need to
lay out all ~7,447 cells up front. The filtered icon list is memoized and
only recomputed when the search text actually changes, since re-running
`searchMdiRemapIcons` against ~7,447 entries on every unrelated rebuild
(e.g. the search field's own focus-state change) would be needlessly
expensive.

Each grid cell renders only the icon glyph, centered, at 24 logical pixels,
in `tokens.colors.fg1`; the icon's name is exposed as the cell's semantic
label rather than printed on-screen.

## Self-Display

The closed field resolves its displayed name via `findMdiRemapIconByName`
from the anchor's own `_controller.text` on every build — kept synchronized
with `value` via `initState`/`didUpdateWidget`, and updated immediately via
`setState` on a fresh pick — so the closed field reflects a freshly
committed pick immediately even when the caller does not immediately feed an
updated `value` back in. When a name is set and resolves, the field shows
the icon glyph (`tokens.typography.body.fontSize`, `tokens.colors.fg1`)
followed by the icon's name, ellipsized on overflow. When nothing is
selected, the field shows `hintText`.

## Icon Affordance

The field's picker affordance icon (rendered via `buildPickerAffordanceIcon`,
alongside the standard help/error iconography every picker in this module
shares) is `MdiIcons.shapeOutline`.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `value` | `String?` | `null` | The currently selected icon's stable `'mdi-...'` name, or `null` when nothing has been picked yet. Round-trips through `findMdiRemapIconByName` to resolve back to a renderable `MdiRemapIcon`. |
| `onChanged` | `ValueChanged<String>?` | `null` | Called with the newly picked icon's stable `'mdi-...'` name on commit (a tap in the surface). Never called with `null` — there is no Clear affordance. |
| `labelText` | `String?` | `null` | The label text displayed above the input field. |
| `hintText` | `String?` | `null` | Hint text displayed as placeholder when the field is empty and no `labelText` describes it. |
| `isRequired` | `bool` | `false` | Whether the field is marked as required. |
| `errors` | `List<String>` | `[]` | The list of error messages to display below the field. |
| `hideDetails` | `bool` | `false` | Whether to hide the error message block and other detail text. |
| `disabled` | `bool` | `false` | Whether the field is disabled (not interactive). Tapping the field while disabled does nothing. |
| `controller` | `TextEditingController?` | `null` | The text editing controller for the anchor field. If `null`, one is created and disposed by the widget. |
| `focusNode` | `FocusNode?` | `null` | The focus node for the anchor field. If `null`, one is created and disposed by the widget. |
| `dense` | `bool` | `false` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | `null` | The title text for the help affordance tooltip. |
| `helpContentText` | `String?` | `null` | The content text for the help affordance tooltip. |

At least one of `labelText`/`hintText` must be non-null — an assertion
enforces this at construction.

There is no `allowedIcons`, `translations`, or `overridesLayrzTranslations`
parameter on the shipped widget — localization goes through `LayrzUiL10n`
(`iconPickerSearch`, `iconPickerEmpty`), and there is no way to restrict the
picker to a subset of the registry.

---

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  String? _iconName;

  @override
  Widget build(BuildContext context) {
    return LayrzIconInput(
      labelText: 'Icon',
      hintText: 'Pick an icon',
      value: _iconName,
      onChanged: (value) => setState(() => _iconName = value),
    );
  }
}
```

To render a previously-persisted name elsewhere in the UI (e.g. a summary
card), resolve it back to a renderable icon with `findMdiRemapIconByName`:

```dart
final icon = _iconName == null ? null : findMdiRemapIconByName(_iconName!);
if (icon != null) Icon(icon.data, size: 24);
```

---

## Migration from layrz_theme

- `ThemedIconPicker` → `LayrzIconInput`; the `*Picker` suffix is retired.
- **Icon source changed entirely.** `ThemedIconPicker` sourced icons from
  `layrz_icons` (`LayrzIcon` value type, 14,572 icons across 8 families:
  Material Design Icons, Font Awesome Brands/Solid/Regular, Solar
  Outline/Bold/Broken/Linear). `LayrzIconInput` sources exclusively from
  `flutter_mdi_remap`'s ~7,447-entry Material Design Icons registry. There is
  no family/tab selector — the picker is a single searchable grid.
- **Value type changed.** `ThemedIconPicker.value` was a `LayrzIcon`.
  `LayrzIconInput.value` is a plain `String?` stable name — see the Value
  Type section above for why.
- `allowedIcons` (a caller-filtered subset of icons) is **removed** — the
  full registry is always searchable; there is no way to restrict the picker
  to a subset.
- `translations`/`overridesLayrzTranslations`/`customChild`/Material-specific
  color/focus/splash parameters are all removed — localization goes through
  `LayrzUiL10n`, and there is no arbitrary custom-child escape hatch.
- Composition changed from a Material-based field to `LayrzInputChrome`
  directly.
- Commit-on-tap is a behavior change: `ThemedIconPicker` used a Cancel/OK
  dialog; `LayrzIconInput` commits immediately on tap, with no confirmation
  step, mirroring [LayrzEmojiInput](LayrzEmojiInput)'s identical contract.

## Related Documents

- [Input Contract](Input-Contract) — the shared contract every `Layrz*Input` conforms to
- [LayrzEmojiInput](LayrzEmojiInput) — shares this widget's commit-on-tap contract, virtualized-grid surface shape, and "store a stable string, not the raw value type" reasoning
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63

---

**Last updated**: 2026-09-08 — rewritten to describe the shipped
implementation. The previous version of this page was a pre-implementation
planning sketch built from `ThemedIconPicker` analysis (`layrz_icons`
source, `LayrzIcon` value type, family tabs, Cancel/OK dialog); none of that
matches the shipped widget, which sources from `flutter_mdi_remap`, stores a
plain `String` stable name, and commits on tap with no confirmation step.
