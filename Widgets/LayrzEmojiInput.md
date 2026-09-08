# LayrzEmojiInput

A Material-free single-emoji input field. Anchors a read-only field showing the picked emoji
character, and opens a searchable, group-filterable emoji picker surface on tap.

## Metadata

- **Replaces**: `ThemedEmojiPicker` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/src/emoji/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)), through the `pickers/shared/picker_anchor.dart` helpers — **not** `LayrzTextInput`
- **Emoji source**: [`package:emojis`](https://pub.dev/packages/emojis) (`Emoji`/`EmojiGroup`), a pure-Dart package with no Material/Cupertino coupling

---

## Composition and Container

`LayrzEmojiInput` composes `LayrzInputChrome` directly, like every other input in this module. The
selection surface (`LayrzEmojiSurface`) opens through
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to:

- a centered `LayrzDialog` at viewports `>= 960px`
- a `LayrzBottomSheet` below `960px` (`context.isCompact`)

Both branches carry a `LayrzPickerDialogHeader` — the field's `labelText` as the title, plus a
single close ("X") affordance — above the search field and category tabs described below.

## Value Type — Raw `String?` Character

`value` and `onChanged` are `String?` — the raw emoji character (`Emoji.char`, e.g. `'😀'`), **not**
a domain wrapper type. This is deliberately different from this module's MDI icon picker
(`LayrzIconInput`), whose value needs a stable name because a raw `IconData` codepoint is not stable
across package versions — an emoji character, in contrast, is already a stable, portable,
serializable value on its own.

## Commit-on-Tap — No Save Row

**Unlike every other Save-gated picker in this module** (date/time/month/color/multi-select are all
staged-with-Save), tapping an emoji in the surface both fires `onChanged` **and** closes the hosting
surface immediately. There is no in-progress draft, no Cancel/Save actions row at all — the opened
dialog/sheet is passed no `actions`, so Escape, a barrier tap, and the back gesture all simply close
the surface with no value picked, exactly like backing out without choosing. Picking IS the decision
for a single emoji, mirroring [LayrzSelectInput](LayrzSelectInput)'s own commit-on-tap contract for a
single value.

There is no Clear affordance — the only content-changing gesture is picking, and backing out via
Escape/barrier tap already covers "change nothing."

## Selection Surface

The surface renders, top to bottom:

1. The `LayrzPickerDialogHeader` (title + close "X") described above.
2. A **search field**, matched case-insensitively against both `Emoji.shortName` and every entry in
   `Emoji.keywords`. Search narrows within whichever group tab is currently selected.
3. A **`LayrzTabView`** of category tabs — "All emoji" plus one tab per `EmojiGroup` (Smileys &
   Emotion, People & Body, Animals & Nature, Food & Drink, Travel & Places, Activities, Objects,
   Symbols, Flags, Component), in the package's own declaration order, scrollable rather than
   squeezed into equal-width slots. Each tab's content is a grid of emoji glyphs (8 columns),
   keyboard-navigable (arrow keys, Enter/Space to select), filtered by both the active tab's group
   and the search field above.

**No skin-tone variants.** Every cell renders exactly `Emoji.char` as authored by the `emojis`
package — `Emoji.modifiable`/`Emoji.modify` are never consulted. Out of scope for this release.

## Self-Display

The closed field renders `value` directly — a bare emoji character needs no formatting — so there is
no separate formatted-summary cache to reconcile the way date-family pickers need.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `String?` | The currently selected emoji character, or `null` when nothing has been picked yet. |
| `onChanged` | `ValueChanged<String>?` | Called with the newly picked emoji character on commit (a tap in the surface). Never called with `null` — there is no Clear affordance. |
| `labelText` | `String?` | The label text displayed above the field. |
| `hintText` | `String?` | Placeholder shown when the field is empty and no `labelText` describes it. |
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
  String? _emoji;

  @override
  Widget build(BuildContext context) {
    return LayrzEmojiInput(
      labelText: 'Reaction',
      value: _emoji,
      onChanged: (value) => setState(() => _emoji = value),
    );
  }
}
```

## Migration from layrz_theme

- `ThemedEmojiPicker` → `LayrzEmojiInput`; the `*Picker` suffix is retired.
- `enabledGroups` (a caller-filtered subset of groups) is **removed** — every `EmojiGroup` is always
  available via the group-filter row; there is no way to restrict the picker to a subset.
- `translations`/`overridesLayrzTranslations`/`customChild`/`isRequired` handling and
  Material-specific styling parameters are removed — localization goes through `LayrzUiL10n`, and
  there is no arbitrary custom-child escape hatch.
- Composition changed from `LayrzTextInput`-based chrome to `LayrzInputChrome` directly.
- Commit-on-tap is preserved conceptually (both the old and new widget commit immediately on
  picking, with no intermediate Save step) — this is the one picker in the module where the
  behavior did **not** change to staged-with-Save.

## Related Documents

- [Input Contract](Input-Contract) — the shared contract every `Layrz*Input` conforms to
- [LayrzSelectInput](LayrzSelectInput) — shares this widget's commit-on-tap contract for a single value
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63
