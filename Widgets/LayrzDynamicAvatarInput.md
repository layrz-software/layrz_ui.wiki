# LayrzDynamicAvatarInput

A Material-free, composed avatar picker field. Presents as a 100px tappable avatar tile — mirroring
[LayrzImageInput](LayrzImageInput)'s tile ergonomics — previewing the current selection via
`LayrzAvatar`, and opens a single tabbed dialog on tap offering four fixed avatar types — URL,
Upload, Icon, and Emoji — in one surface.

## Metadata

- **Replaces**: `ThemedDynamicAvatarInput` from layrz_theme
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/src/dynamic_avatar/`
- **Composition**: `LayrzInputChrome` directly (see [D63](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d63-no-input-wraps-another-input--every-field-composes-layrzinputchrome-directly)), through the `pickers/shared/picker_anchor.dart` helpers — **not** `LayrzTextInput`
- **Composed of**: [LayrzIconInput](LayrzIconInput)'s icon registry (`flutter_mdi_remap`), [LayrzEmojiInput](LayrzEmojiInput)'s emoji source (`package:emojis`), and [LayrzImageInput](LayrzImageInput) hosted inline for the Upload tab — see [Composition and Container](#composition-and-container) for why these are re-implemented as tabs rather than the standalone input widgets embedded wholesale

---

## Composition and Container

`LayrzDynamicAvatarInput` composes `LayrzInputChrome` directly, like every other input in this
module. The selection surface (`LayrzDynamicAvatarSurface`) opens through
[`LayrzResponsiveModal.show`](LayrzResponsiveModal), which resolves to:

- a centered `LayrzDialog` at viewports `>= 960px`
- a `LayrzBottomSheet` below `960px` (`context.isCompact`), configured with
  `LayrzBottomSheetConfig(scrollable: false, initialSize: 0.75, maxSize: 0.95, snapSizes: [0.75,
  0.95])`

**One dialog, one header — not four nested pickers.** The surface does not embed the standalone
`LayrzIconInput`/`LayrzEmojiInput`/`LayrzImageInput` *input* widgets (each of which would open its
own nested dialog on tap), and it does not reuse `LayrzIconSurface`/`LayrzEmojiSurface` wholesale
(both carry their own header and close ("X"), which would double up with this surface's single
header). Instead:

- The **Icon** and **Emoji** tabs render their grids **inline**, via the same shared
  `LayrzGlyphGrid` primitive `LayrzIconInput`/`LayrzEmojiInput` use internally, each with its own
  search field (and, for Emoji, a group-filter chip row) reimplemented locally for this surface.
- The **Upload** tab hosts `LayrzImageInput` directly — it already renders its own drop/tap tile
  inline without opening a modal of its own, so nesting it here is safe.

A single `LayrzPickerDialogHeader` (the field's `labelText` as the title, plus one close ("X")
affordance) sits above a `LayrzTabView` with four tabs: URL, Upload, Icon, Emoji.

## Value Type — `LayrzAvatarSource?`

`value` and `onChanged` are typed as [`LayrzAvatarSource?`](LayrzAvatar) — the same sealed value
type [`LayrzAvatar`](LayrzAvatar) renders — **not** a bespoke `AvatarInput`/`AvatarType` pair.
`LayrzAvatarSource` is a sealed hierarchy with exactly four variants:

| Variant | Carries | Selected by tab |
|---|---|---|
| `LayrzAvatarUrl(String url)` | An `http(s)` URL, data-URI, or bare base64 string | URL |
| `LayrzAvatarBase64(String base64)` | A raw base64-encoded image string | Upload |
| `LayrzAvatarIcon(MdiRemapIcon icon)` | An `MdiRemapIcon` from the `flutter_mdi_remap` registry | Icon |
| `LayrzAvatarEmoji(String emoji)` | A Unicode emoji character (or grapheme sequence) | Emoji |

**`null` means "no avatar."** There is no separate "none" variant in the sealed hierarchy — a
`null` source already expresses that state, both for this field's own `value`/`onChanged` and for
what `LayrzAvatar` falls back to (initials, or the field's own `hintText` for this widget's closed
preview).

Because switching on `LayrzAvatarSource` is exhaustive (it is `sealed`), a caller pattern-matching
on the value gets a compile error if a new variant is ever added, rather than a silent fallthrough.

## The Four Tabs Are Fixed — No `enabledTypes`

**Unlike a caller-configurable subset, every `LayrzDynamicAvatarSurface` always offers all four
tabs.** There is no `enabledTypes` parameter. A picker built from a narrower subset of
`LayrzAvatarSource` variants would be a different widget, not a configuration of this one.

## Commit Behavior — Different Per Tab

Each tab commits differently, and every commit path closes the hosting surface immediately via
`LayrzModalRoute.popIfCurrent` — there is no separate Save/Cancel footer on the surface as a whole:

- **Icon and Emoji commit on tap**, mirroring [LayrzIconInput](LayrzIconInput)/
  [LayrzEmojiInput](LayrzEmojiInput)'s own "picking IS the decision" contract for a single glyph.
  Tapping a cell in either grid fires the commit and closes the surface immediately — there is no
  intermediate staged state.
- **URL commits on submit.** The inline `LayrzTextInput` on the URL tab commits when the user
  presses Enter/Done (or the field's own submit action), not on every keystroke.
- **Upload commits on emit.** `LayrzImageInput` on the Upload tab commits the moment it emits a
  non-null base64 string — a clear (`null`) emission from the tile's own clear badge only resets
  that tile's local preview and is **not** forwarded as a commit to this field.

**Clearing emits `null`.** A None/clear text affordance renders beneath the header on every tab
(styled in `tokens.colors.danger`); tapping it calls `onChanged(null)` and closes the surface —
this is the only way `onChanged` is ever called with `null`.

**Opening on the matching tab.** When the surface opens, it selects the tab matching the current
`value`'s variant (`LayrzAvatarUrl`/`LayrzAvatarBase64`/`LayrzAvatarIcon`/`LayrzAvatarEmoji` → URL/
Upload/Icon/Emoji respectively); a `null` value opens on the URL tab, since there is no "None" tab
to select instead.

## Upload Constraint

The Upload tab constrains `LayrzImageInput` more tightly than that widget's own configurable
defaults: only **`.gif`, `.png`, `.jpg`** extensions are accepted, and the file must be **at most
1 MiB** (`1024 * 1024` bytes). This constraint is specific to this surface, not a change to
`LayrzImageInput` itself.

## Self-Display

`_LayrzDynamicAvatarInputState` keeps its own `_displayedValue` synchronized with `value` (via
`initState`/`didUpdateWidget`, and via `setState` immediately on a fresh commit or clear), so the
closed field reflects a freshly committed pick immediately even when the caller does not
immediately feed an updated `value` back in — the same self-display convention every other picker
in this module follows.

## Closed Field / Trigger

The closed field is a 100px square tappable avatar tile, matching
[LayrzImageInput](LayrzImageInput)'s avatar-style tile presentation rather than a compact
field-row anchor:

- **Populated state**: the tile renders the current selection via `LayrzAvatar`, filling the tile.
  An independently tappable, focusable circular clear ("X") badge sits top-right — a second, separate
  tap target from the tile's own "open dialog" tap — and calls `onChanged(null)` when pressed.
- **Empty state** (`value` is `null`): the tile shows an "add avatar" affordance icon
  (`accountPlusOutline`) in place of a preview. No clear badge is shown, since there is nothing to
  clear.
- **Tapping the tile** anywhere outside the clear badge — in either state — opens the same four-tab
  (URL / Base64 / Icon / Emoji) dialog described above; the dialog itself is unchanged by the tile
  presentation.

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `value` | `LayrzAvatarSource?` | `null` | The currently selected avatar source, or `null` for "no avatar". |
| `onChanged` | `ValueChanged<LayrzAvatarSource?>?` | `null` | Called when the selection changes as a direct result of user action — a commit on any of the four tabs, or the None/clear affordance. Carries `null` only from the None/clear affordance; every tab commit carries a non-null `LayrzAvatarSource`. Never called on mount, and never called for an incoming `value` the user has not touched. |
| `labelText` | `String?` | `null` | The label text displayed above the input field. |
| `hintText` | `String?` | `null` | Hint text displayed as placeholder when the field is empty and no `labelText` describes it. |
| `isRequired` | `bool` | `false` | Whether the field is marked as required. |
| `errors` | `List<String>` | `[]` | The list of error messages to display below the field. |
| `hideDetails` | `bool` | `false` | Whether to hide the error message block and other detail text. |
| `disabled` | `bool` | `false` | Whether the field is disabled (not interactive). Tapping the field while disabled does nothing. |
| `controller` | `TextEditingController?` | `null` | The text editing controller for the anchor field. If `null`, one is created and disposed by the widget. Display-only — the anchor never accepts direct text entry; it exists only so the shared chrome machinery, which keys off a controller's state, behaves consistently with every sibling picker anchor in this module. |
| `focusNode` | `FocusNode?` | `null` | The focus node for the anchor field. If `null`, one is created and disposed by the widget. |
| `dense` | `bool` | `false` | Whether the field uses the dense density variant. |
| `helpTitleText` | `String?` | `null` | The title text for the help affordance tooltip. |
| `helpContentText` | `String?` | `null` | The content text for the help affordance tooltip. |

At least one of `labelText`/`hintText` must be non-null — an assertion enforces this at
construction.

There is no `enabledTypes`, `heightFactor`, or `maxHeight` parameter — the four tabs are always all
present (see above), and sizing goes through `LayrzResponsiveModal`'s own dialog/sheet
configuration rather than a caller-supplied height factor.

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
  LayrzAvatarSource? _avatar;

  @override
  Widget build(BuildContext context) {
    return LayrzDynamicAvatarInput(
      labelText: 'Avatar',
      hintText: 'Pick an avatar',
      value: _avatar,
      onChanged: (value) => setState(() => _avatar = value),
    );
  }
}
```

To render a persisted `LayrzAvatarSource` elsewhere in the UI (e.g. a summary card or list row),
pass it directly to [`LayrzAvatar`](LayrzAvatar):

```dart
LayrzAvatar(source: _avatar, size: 40);
```

---

## Migration from layrz_theme

- `ThemedDynamicAvatarInput` → `LayrzDynamicAvatarInput`; the `*Input` suffix on `layrz_ui` names
  replaces layrz_theme's inconsistent naming.
- **Value type changed.** `ThemedDynamicAvatarInput.value` was a bespoke `AvatarInput` bundling an
  `AvatarType` enum and a `dynamic` value. `LayrzDynamicAvatarInput.value` is the sealed
  [`LayrzAvatarSource?`](LayrzAvatar) shared with `LayrzAvatar` — see [Value
  Type](#value-type--layrzavatarsource) above.
- `enabledTypes` (a caller-filtered subset of avatar types) is **removed** — all four tabs are
  always present; there is no way to restrict the picker to a subset. See [The Four Tabs Are
  Fixed](#the-four-tabs-are-fixed--no-enabledtypes) above.
- `heightFactor`/`maxHeight` are **removed** — surface sizing goes through
  `LayrzResponsiveModal`/`LayrzBottomSheetConfig` instead of a caller-supplied height factor.
- The Icon tab's underlying source changed along with [LayrzIconInput](LayrzIconInput)'s own
  migration: `flutter_mdi_remap`'s ~7,447-entry Material Design Icons registry
  (`MdiRemapIcon`/`LayrzAvatarIcon`) rather than layrz_theme's `layrz_icons`-backed `LayrzIcon`.
- The URL tab no longer fetches and previews the image inline before commit — it commits the typed
  URL directly on submit; any invalid-URL/broken-image handling is the same as
  [`LayrzAvatar`](LayrzAvatar)'s own rendering of a `LayrzAvatarUrl`, not a separate validation step
  in this field.
- Composition changed from a Material-based field to `LayrzInputChrome` directly.
- Commit-on-tap for Icon/Emoji, commit-on-submit for URL, and commit-on-emit for Upload replace
  layrz_theme's single dialog-wide Cancel/Save footer — see [Commit Behavior](#commit-behavior--different-per-tab)
  above.

## Related Documents

- [Input Contract](Input-Contract) — the shared contract every `Layrz*Input` conforms to
- [LayrzAvatar](LayrzAvatar) — renders `LayrzAvatarSource`; the same value type this field edits
- [LayrzIconInput](LayrzIconInput) — the standalone icon picker; shares the Icon tab's registry and commit-on-tap contract
- [LayrzEmojiInput](LayrzEmojiInput) — the standalone emoji picker; shares the Emoji tab's source and commit-on-tap contract
- [LayrzImageInput](LayrzImageInput) — hosted inline for the Upload tab, constrained to `.gif`/`.png`/`.jpg` and 1 MiB for this surface specifically
- [LayrzResponsiveModal](LayrzResponsiveModal) — the dialog/bottom-sheet container this widget opens
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63

---

**Last updated**: 2026-09-08 — rewritten to describe the shipped implementation. The previous
version of this page was a pre-implementation planning sketch built from `ThemedDynamicAvatarInput`
analysis (a bespoke `AvatarInput`/`AvatarType` value type, `enabledTypes`/`heightFactor`/`maxHeight`
parameters, image-fetch preview and caching on the URL tab, a single Cancel/Save dialog footer);
none of that matches the shipped widget, which reuses the sealed `LayrzAvatarSource` value type
already shared with `LayrzAvatar`, always offers all four tabs, and commits per-tab with no
dialog-wide footer.
