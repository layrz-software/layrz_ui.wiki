# LayrzMultiSelectInput

A Material-free, adaptive multiple-value picker input. Anchors a read-only field showing the
selected items' labels comma-joined, and opens a searchable, checkbox-style selection surface on
tap, resolving to a `List<T>`.

## Metadata

- **Replaces**: `ThemedMultiSelectInput<T>` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/src/multi_select/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)), through the same `pickers/shared/picker_anchor.dart` helpers [LayrzSelectInput](LayrzSelectInput) uses — **not** `LayrzTextInput`

---

## Composition and Container

`LayrzMultiSelectInput<T>` mirrors [LayrzSelectInput](LayrzSelectInput)'s adaptive-surface,
searchable-list pattern — opened via [`LayrzResponsiveModal.show`](LayrzResponsiveModal), which
resolves to a centered `LayrzDialog` (`maxWidth: 600, maxHeight: 760`) at `>= 960px` or a
`LayrzBottomSheet` below that — but resolves to a **`List<T>`** of selected values instead of a
single one. The surface renders a `LayrzPickerDialogHeader` (the field's `labelText` as the title,
a dense inline search field in the same row when `enableSearch` is true, and a single close "X")
pinned above a checkbox-per-row scrolling list.

**Closed field display: comma-joined labels, not a count, not chips.** When one or more items are
selected, the field renders their `LayrzSelectItem.child` text content joined with `", "` (e.g.
`"Apple, Banana, Cherry"`), truncated with an ellipsis when it overflows the field's width. This is
deliberate: a count ("3 selected") loses which three, and per-item chips need unbounded vertical
room this field's fixed height does not have. The label is extracted by inspecting each item's
`child` widget for a `Text`/`RichText` — an item whose `child` renders no text at all (a bare icon
or swatch) contributes an empty string to the joined output rather than being silently dropped; a
caller relying on this display for a non-textual item should supply `searchableStrings` with the
intended label text instead.

## Commit Model — Staged-with-Save (Diverges from layrz_theme's Default)

**This is a deliberate divergence from `ThemedMultiSelectInput`, not an oversight.**
`ThemedMultiSelectInput` commits on every tap by default — `waitUntilClosedToSubmit` is an opt-in
flag to batch changes until close. `LayrzMultiSelectInput` does the **opposite, unconditionally**:
there is no equivalent flag, and the behavior below is the only behavior.

The opened surface carries a Cancel / Select-All (Unselect-All) / Save actions row:

- Tapping a row toggles it in the surface's own internal draft only — `onChanged` is **not** called
  and the surface does **not** close.
- "Select all" / "Unselect all" mutate that same draft only, exactly like a row tap — no callback, no
  close. The middle button's label swaps between the two based on whether the current draft has any
  selection.
- **Save** is the only action that calls `onChanged`, with the full drafted list, and closes the
  surface.
- **Cancel** closes the surface without calling `onChanged` at all, discarding every tap made since
  the surface was opened.

This matches the convention every other `pickers/` widget in this module already follows (date,
time, month all commit on Save, not on tap), rather than the tap-commits default
[LayrzSelectInput](LayrzSelectInput) itself uses for a *single* value — committing on tap is
uncontroversial there because there is nothing left to also decide afterward.

**A caller migrating from `ThemedMultiSelectInput`'s default tap-commit behavior should expect
`onChanged` to fire once, on Save, with the full drafted list — not once per tap.**

## "All (count)" / "Selected (count)" Tabs (DESIGN-43)

The opened surface renders a light tab strip between the header divider and the scrolling list,
switching which partition of the (search-filtered) items the one `ListView` shows:

- **"All (count)"** — every item, or every item matching the current search query. This is the
  default tab.
- **"Selected (count)"** — only the items currently in the draft (see Commit Model above). Search
  still narrows this partition the same way it narrows "All".

Both counts are live and update immediately as the user toggles rows, searches, or uses Select
All/Unselect All. This was added specifically to support [LayrzDualListInput](LayrzDualListInput)'s
compact-viewport delegation: on a narrow screen, a `LayrzDualListInput` renders `LayrzMultiSelectInput`
instead of its own two-panel surface, and these tabs are what let a mobile user still see what
they've already selected without a side-by-side layout.

The strip is a light re-filter of the existing list, not a second content tree — `LayrzTabView` is
deliberately not used here, since it owns and swaps its own content `Column`, which would fight the
surface's pinned-header + single-`Expanded`-list layout.

## Self-Display

The field renders from its own internal displayed-values state, updated immediately when Save
commits, independent of whether the caller feeds an updated `value` back on the next build. A
caller-supplied `value` change is still honored and reconciles the field's internal display.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `items` | `List<LayrzSelectItem<T>>` | The list of items to choose from. Each combines a typed value, a required presentation `child` widget, and search metadata (`searchableStrings`) — shared verbatim with `LayrzSelectItem` used by [LayrzSelectInput](LayrzSelectInput). |
| `value` | `List<T>` | The currently selected values. Defaults to `[]`. May be empty to represent no selection. |
| `onChanged` | `ValueChanged<List<T>>?` | Called once, when the user presses Save, with the full drafted list of selected values (see Commit Model). Never called for a row tap, Select All, Unselect All, or Cancel. |
| `itemExtent` | `double` | **Required.** The expected height of each item in the opened surface's list. |
| `enableSearch` | `bool` | Whether the opened surface renders its own search field. Defaults to `true`. When `false`, arrow keys alone navigate the list. |
| `filter` | `bool Function(String query, LayrzSelectItem<T> item)?` | Optional custom filter for search results. When `null`, uses `LayrzSelectItem.matches`. |
| `emptyListText` | `String?` | Text shown when the search finds no matching items. Defaults to localized `LayrzUiL10n.selectEmpty`. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when the field has no selection. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `helpTitleText` | `String?` | Title text for the help affordance tooltip. |
| `helpContentText` | `String?` | Content text for the help affordance tooltip. |
| `disabled` | `bool` | Whether the field is disabled. A disabled field does not open the selection surface on tap. |
| `errors` | `List<String>` | Error messages displayed below the field. |
| `hideDetails` | `bool` | Whether to hide the error/help detail block. |
| `controller` | `TextEditingController?` | The anchor field's text controller. Never fed the joined label text — the chrome reads it only for its own hint-visibility bookkeeping. Created and disposed internally if omitted. |
| `focusNode` | `FocusNode?` | The anchor field's focus node. Created and disposed internally if omitted. |
| `dense` | `bool` | Whether the field uses the dense density variant. |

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
  List<String> _selected = [];

  static final _fruits = [
    LayrzSelectItem<String>(value: 'apple', child: const Text('Apple')),
    LayrzSelectItem<String>(value: 'banana', child: const Text('Banana')),
    LayrzSelectItem<String>(value: 'cherry', child: const Text('Cherry')),
  ];

  @override
  Widget build(BuildContext context) {
    return LayrzMultiSelectInput<String>(
      labelText: 'Favorite fruits',
      items: _fruits,
      value: _selected,
      itemExtent: 50,
      onChanged: (values) => setState(() => _selected = values),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedMultiSelectInput<T>` → `LayrzMultiSelectInput<T>`.
- **BREAKING — commit model changed unconditionally.** `waitUntilClosedToSubmit` no longer exists as
  a flag; the staged-with-Save behavior it opted into is now the *only* behavior. A caller that
  relied on the tap-commits default (`onChanged` firing per tap) must adapt to `onChanged` firing
  once, on Save, with the whole list.
- `autoclose` is removed — closing behavior is tied to Save/Cancel, not a per-tap auto-close flag.
- `dialogConstraints` is removed — sizing is handled by `LayrzResponsiveModal`'s dialog/bottom-sheet
  hosts, not a caller-supplied `BoxConstraints`.
- `hideTitle`, `translations`, `overridesLayrzTranslations`, `autoselectFirst`, and `customChild` are
  all removed — localization goes through `LayrzUiL10n`, and there is no arbitrary custom-child
  escape hatch.
- `itemExtent` remains, but is now **required** rather than defaulting to `50`.
- Composition changed from `LayrzTextInput`-based chrome to `LayrzInputChrome` directly.

## Related Documents

- [Input Contract](Input-Contract) — the shared contract every `Layrz*Input` conforms to
- [LayrzSelectInput](LayrzSelectInput) — the single-value counterpart this widget mirrors for its
  adaptive surface and `LayrzSelectItem` type, but diverges from on commit timing
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [LayrzDualListInput](LayrzDualListInput) — delegates to this widget on compact viewports, which is
  why the All/Selected tabs exist
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63
