# LayrzImageInput

A Material-free, single-image drop-zone with a live preview. A box-shaped click/drop target —
**not** built on `LayrzInputChrome` — restricted to exactly one image, always outputting base64.

## Metadata

- **New widget** — no direct layrz_theme predecessor (closest relative is `ThemedAvatarPicker`, which
  this widget does not wrap or extend).
- **Milestone**: M4 (Pickers)
- **Module**: `lib/src/pickers/src/image/`
- **Composition**: `LayrzFileInput`-shaped — a box-shaped click/drop target, restricted to
  `maxFiles: 1` semantics, augmented with a live preview. Genuinely different from the plural
  [LayrzFileInput](LayrzFileInput): singular value, singular preview, no gallery.

---

## Value In, Value Out Is Asymmetric By Design

- **`value`** (what this widget *receives*) may be anything `LayrzImage`'s `source` accepts — an
  http(s) URL, a `data:` URI, or bare base64. It is passed straight through to the preview
  unmodified — a URL stays a URL until the user replaces it.
- **`onChanged`** (what this widget *emits*) is **always base64**, carried as a
  `data:<mimeType>;base64,<payload>` string via `LayrzFileInputResult.dataUri` — the same
  eager-encode machinery [LayrzFileInput](LayrzFileInput) already computes at construction time.
- **`onChanged` fires only on a user action** — a successful pick, a successful drop, or a clear. It
  is **never** called on mount, and a URL (or any other non-base64 `value`) passed in and never
  touched by the user is never eagerly re-encoded and re-emitted. A caller that genuinely needs
  "base64 for this URL regardless" should reach for a separate, explicit utility — not this field's
  normal change notification.

## Accepted Input, Mandatory Base64 Output

| | Accepts | Emits |
|---|---|---|
| `value` (in) | http(s) URL, `data:` URI, or bare base64 | — |
| `onChanged` (out) | — | always `data:<mimeType>;base64,<payload>`, or `null` after Clear |

## Single Image, No Gallery

`maxFiles: 1` semantics: picking or dropping replaces whatever image is currently held. A
multi-file drop keeps only the first file dropped — it does not reject the whole drop, and it does
not queue the rest.

## Two Calm Failure States

- **A `value` that fails to load or decode** (a broken URL, a malformed `data:` URI, unparseable
  base64) renders a visible "couldn't load image" fallback — an icon plus localized text — never a
  blank box, which reads as "did my upload even register?" and invites a needless re-upload. The box
  keeps the exact same square footprint in this state as a healthy preview (per
  [D15](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d15) — no
  geometry change between states).
- **A picked or dropped file exceeding `maxFileSizeBytes`** is rejected **before** the base64 encode,
  with a plain-language, persistent message — never a cryptic failure surfacing only after the user
  has waited through an encode that was always going to fail. Extension is checked first, then size.

## Reuses, Does Not Reimplement

Click-to-browse via `file_picker`, drag-and-drop via `LayrzFileInputDropTarget` (`desktop_drop`), and
base64 encoding via `LayrzFileInputResult.dataUri` are the exact same machinery
[LayrzFileInput](LayrzFileInput) already has — this widget is a thin box+preview specialization of
that pattern, not a parallel implementation of it.

## Self-Display

The box renders from its own internal displayed-value state, updated immediately on pick/drop/clear
— mirroring [LayrzSelectInput](LayrzSelectInput)/[LayrzFileInput](LayrzFileInput)'s self-display
convention — independent of whether the caller feeds an updated `value` back on the next build. A
caller-supplied `value` change is still honored and reconciles the box's display.

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `value` | `String?` | The current image value: an http(s) URL, a `data:` URI, or bare base64 — anything `LayrzImage.source` accepts. |
| `onChanged` | `void Function(String?)?` | Called when the image changes as a direct result of user action — a successful pick, a successful drop, or a clear. Always carries base64 (or `null` after Clear). Never called on mount or for an untouched incoming `value`. Never called for a rejected file. |
| `maxFileSizeBytes` | `int?` | The maximum size, in bytes, a picked or dropped image may have. `null` means no limit is enforced. Checked before base64 encoding. |
| `maxFileSizeLabel` | `String?` | A caller-formatted, human-readable label for `maxFileSizeBytes` (e.g. `'5 MB'`), used to fill in the default oversized-rejection message. Formatting bytes into a unit label is the caller's responsibility. Ignored when `maxFileSizeBytes` is `null`, or when `rejectionMessage` is supplied directly. |
| `allowedExtensions` | `List<String>?` | File extensions this field accepts, without the leading dot (e.g. `['png', 'jpg']`). Defaults to `kDefaultImageInputExtensions` (`png, jpg, jpeg, gif, webp, bmp, svg`) — the raster/vector formats `LayrzImage` can render. Applied to both the system picker and drag-and-drop. |
| `rejectionMessage` | `String?` | The message shown, persistently, when a picked or dropped file is rejected (wrong extension or exceeds `maxFileSizeBytes`). Defaults to a localized message when `null`. |
| `labelText` | `String?` | The label text displayed above the drop-zone box. |
| `hintText` | `String?` | Text shown inside the empty-state box, inviting the user to click or drop an image. Defaults to a localized hint when `null`. |
| `isRequired` | `bool` | Whether the field is marked as required. |
| `disabled` | `bool` | Whether the field is disabled. A disabled box does not open the picker on tap, does not accept drops, and its clear/replace affordances are not focusable. |
| `errors` | `List<String>` | Error messages displayed below the box. |
| `hideDetails` | `bool` | Whether to hide the error message block. |
| `focusNode` | `FocusNode?` | The focus node for the drop-zone box itself. Created and disposed internally if omitted. |
| `height` | `double` | The fixed height of the drop-zone box, in logical pixels. Defaults to `200` — taller than `LayrzFileInput`'s `160` default, since the populated state shows a larger square preview rather than a row of small file chips. The box always occupies this height regardless of state (D15). |

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleForm extends StatefulWidget {
  const ExampleForm({super.key});

  @override
  State<ExampleForm> createState() => _ExampleFormState();
}

class _ExampleFormState extends State<ExampleForm> {
  String? _avatarBase64;

  @override
  Widget build(BuildContext context) {
    return LayrzImageInput(
      labelText: 'Profile picture',
      value: _avatarBase64,
      maxFileSizeBytes: 5 * 1024 * 1024,
      maxFileSizeLabel: '5 MB',
      onChanged: (value) => setState(() => _avatarBase64 = value),
    );
  }
}
```

## Failure States and Rejection

Rejection happens before any encode work, in this order:

1. **Extension check** — if the file's extension is not in the effective `allowedExtensions`, it is
   rejected with `rejectionMessage` (or a generic "allowed types are ..." message).
2. **Size check** — if `maxFileSizeBytes` is set and the file exceeds it, it is rejected with
   `rejectionMessage` (or the localized "Image too large. Maximum size is `maxFileSizeLabel`."
   message).

Only after both checks pass is the file base64-encoded and committed, firing `onChanged`.

## Related Documents

- [Input Contract](Input-Contract) — the shared contract every `Layrz*Input` conforms to
- [LayrzFileInput](LayrzFileInput) — the plural file-picker this widget's click/drop/encode
  machinery is shared with
- [Decisions](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D15
