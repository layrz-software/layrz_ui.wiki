# LayrzColorInput

A Material-free single-color input field. Anchors a read-only field with a swatch + hex readout and
opens a two-tab (Palette / Wheel) color picker surface on tap.

## Metadata

- **Replaces**: `ThemedColorPicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/src/color/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)) — **not** `LayrzTextInput`

---

## Composition and Container

`LayrzColorInput` composes `LayrzInputChrome` directly, like every other input in the library — it
never wraps or extends `LayrzTextInput`. The closed field shows a circular swatch of the current
color plus its hex code (e.g. `#FF0000`), truncated with an ellipsis if it overflows.

The selection surface (`LayrzColorSurface`) opens through
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to:

- a centered `LayrzDialog` at viewports `>= 960px`
- a `LayrzBottomSheet` below `960px` (`context.isCompact`)

Both branches carry a `LayrzPickerDialogHeader` — the field's `labelText` as the title, plus a
single close ("X") affordance — rendered above the Palette/Wheel tabs.

## Two Tabs, No `enabledTypes` Parameter

Unlike `ThemedColorPicker`'s `enabledTypes` (a caller-configurable list of picker types),
`LayrzColorSurface` always offers exactly two, fixed tabs:

- **Palette** — a grid of swatches rendered from the caller-supplied `palette` (`Set<Color>`). Hidden
  entirely when `palette` is empty — the surface opens on Wheel instead of showing a dead empty grid.
- **Wheel** — a from-scratch HSV color wheel disc plus a value/brightness slider, hand-rolled because
  `flex_color_picker` (layrz_theme's dependency) is architecturally Material-coupled and cannot be
  used here (see [Dependencies](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/dependencies.md)).

Both tabs, plus a HEX readout and a visible **Paste** button, live in the same surface beneath the
tab switcher.

### Paste — always a visible button, never an ambient read

The surface never reads the clipboard on its own (on open, on tab switch, or on any timer) — only in
direct response to the Paste button being pressed. This is deliberate: a bare icon-only clipboard
affordance is a discoverability problem, so the button always carries a visible text label, not just
an icon. A paste that fails to parse as a `#RRGGBB`/`RRGGBB` hex color is a silent no-op — the draft
and hex readout are left exactly as they were.

## Commit Model — Staged-with-Save

Tapping a palette swatch, dragging the wheel, or a successful paste only updates the surface's own
draft — `onChanged` is **not** called and the surface does not close. Only pressing **Save** commits
the drafted color via `onChanged` and closes the surface. **Cancel** discards the draft entirely.

**No Clear action.** A color field's only content is the one color currently selected — there is no
"nothing selected" state to clear back to (unlike a date, which can be genuinely unset) — so the
`actions` row is Cancel/Save only.

Escape and a barrier tap (tapping outside the drawer/sheet) both behave like Cancel.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `Color` | The currently selected color. |
| `onChanged` | `ValueChanged<Color>?` | Called with the drafted color once the user presses Save. Never called on mount, and never called merely by opening the surface. |
| `palette` | `Set<Color>` | The caller-supplied set of swatches rendered by the Palette tab. Defaults to `{}` (empty), which hides the Palette tab entirely and opens the surface on Wheel. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when no `labelText` describes the field. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `disabled` | `bool` | Whether the field is non-interactive. |
| `controller` | `TextEditingController?` | The anchor field's text controller. Created and disposed internally if omitted. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. Created and disposed internally if omitted. |
| `dense` | `bool` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |

At least one of `labelText`/`hintText` must be non-null.

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  Color _color = const Color(0xFF2196F3);

  static const _brandPalette = <Color>{
    Color(0xFFEF5350),
    Color(0xFF66BB6A),
    Color(0xFF2196F3),
    Color(0xFFFFCA28),
  };

  @override
  Widget build(BuildContext context) {
    return LayrzColorInput(
      labelText: 'Accent color',
      value: _color,
      palette: _brandPalette,
      onChanged: (value) => setState(() => _color = value),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedColorPicker` → `LayrzColorInput`; the `*Picker` suffix is retired.
- `enabledTypes` (a `List<ColorPickerType>`) is **removed**. The surface always shows Palette +
  Wheel, with Palette auto-hidden when `palette` is empty — there is no way to force wheel-only or
  palette-only when a palette is supplied.
- Commit model changed from `ThemedColorPicker`'s Material dialog Save/OK to this family's
  staged-with-Save pattern — behaviorally similar (both gate on an explicit confirm step), and the
  container is now `LayrzResponsiveModal`'s Material-free `LayrzDialog`/`LayrzBottomSheet`, never a
  Material dialog.
- The palette source changed from any theme-provided default swatches to a caller-supplied `Set<Color>`
  — there is no built-in default palette; a caller who wants pre-populated swatches must pass them
  explicitly via `palette`.
- Composition changed from `LayrzTextInput`-based chrome to `LayrzInputChrome` directly.

## Related Documents

- [Input Contract](Input-Contract) — the shared contract every `Layrz*Input` conforms to
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzDateInput](LayrzDateInput) — the canonical reference for this module's staged-with-Save,
  adaptive-surface pattern
- [Dependencies](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/dependencies.md) — the `flex_color_picker` Material-coupling audit that ruled out reusing layrz_theme's picker
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63
