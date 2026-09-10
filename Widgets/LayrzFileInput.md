# LayrzFileInput

A Material-free, drag-and-drop file drop-zone that returns one or more picked/dropped files as `List<LayrzFileInputResult>`.

**Metadata**  
Mirrors: `ThemedFilePicker` (layrz_theme)  
Phase: M4 (Pickers)  
Domain: Pickers  
Primitive: `file_picker` (system picker) + `desktop_drop` (drag-and-drop), hand-rolled box chrome — **not** built on `LayrzInputChrome`  
**Status: Shipped.**

---

## Overview

`LayrzFileInput` is a fixed-height, box-shaped drop-zone. It is deliberately **not** built on `LayrzInputChrome` — unlike every text-shaped field under `lib/src/inputs/`, it has no cursor, no text-editing concerns, and no chrome to share with them; see `input_chrome.dart`'s own freeze notice.

**Click-to-browse is the primary affordance.** The entire box is a single tap/keyboard target that opens the system file picker via `file_picker`. Dragging a file over the box and dropping it is an additive path, wired via a `desktop_drop`-backed drop target; both paths funnel into the same `onChanged` callback with the same `LayrzFileInputResult` shape.

**Multi-file by default.** `value` and `onChanged` both carry `List<LayrzFileInputResult>`. Set `maxFiles` to `1` for a single-file field — picking or dropping a new file then replaces the list wholesale instead of appending, which is what the populated state's "replace" affordance uses.

---

## API Structure

### Core Constructor

```dart
class LayrzFileInput extends StatefulWidget {
  const LayrzFileInput({
    super.key,
    this.value = const [],
    this.onChanged,
    this.maxFiles,
    this.allowedExtensions,
    this.maxFileSizeBytes,
    this.rejectionMessage,
    this.labelText,
    this.hintText,
    this.isRequired = false,
    this.disabled = false,
    this.errors = const [],
    this.hideDetails = false,
    this.focusNode,
    this.height = 160,
  });
}
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `value` | `List<LayrzFileInputResult>` | `const []` | The currently selected files. The field self-displays its own picks/drops immediately via `onChanged`, mirroring `LayrzSelectInput`'s self-display convention — the caller does not need to feed the same value back for the box to show it. |
| `onChanged` | `void Function(List<LayrzFileInputResult>)?` | `null` | Called after a successful pick, successful drop, clear, or replace. Never called for a rejected file — see `rejectionMessage`. |
| `maxFiles` | `int?` | `null` (unlimited) | When `1`, picking or dropping a new file replaces `value` wholesale instead of appending. When set to any other finite number, a pick/drop that would exceed it is truncated to the remaining capacity — files beyond the limit are silently dropped from that batch (not surfaced via `rejectionMessage`). |
| `allowedExtensions` | `List<String>?` | `null` (any type) | File extensions this field accepts, without the leading dot (e.g. `['png', 'jpg']`). Applied to both the system picker (`file_picker`'s `FileType.custom`) and drag-and-drop. |
| `maxFileSizeBytes` | `int?` | `null` (no limit) | The maximum size, in bytes, a single file may have. A file exceeding this is rejected with `rejectionMessage`, same as an extension mismatch. |
| `rejectionMessage` | `String?` | `null` (generic English message) | The message shown, persistently, when a file is rejected. Not localized through `LayrzUiL10n` — pass an explicit string for a localized caller. |
| `labelText` | `String?` | `null` | Label text displayed above the drop-zone box. |
| `hintText` | `String?` | `null` (generic English "Click to browse or drag files here") | Text shown inside the empty-state box, describing what to do. |
| `isRequired` | `bool` | `false` | Whether the field is marked as required. |
| `disabled` | `bool` | `false` | A disabled box does not open the picker on tap, does not accept drops, and its clear/replace affordances are not focusable. |
| `errors` | `List<String>` | `const []` | Error messages to display below the box. |
| `hideDetails` | `bool` | `false` | Whether to hide the error message block. |
| `focusNode` | `FocusNode?` | `null` | Focus node for the drop-zone box itself. If null, a focus node is created and disposed by the widget. |
| `height` | `double` | `160` | Fixed height of the drop-zone box, in logical pixels. The box always occupies this height regardless of state or file count — populated files scroll within it rather than growing the box (decision D15). |

---

## LayrzFileInputResult

The immutable value type returned by `LayrzFileInput` (`lib/src/file_input/src/file_input_result.dart`).

```dart
@immutable
class LayrzFileInputResult {
  LayrzFileInputResult({
    required this.name,
    required this.mimeType,
    required this.bytes,
  });

  /// The original file name, including its extension (e.g. `photo.png`).
  final String name;

  /// The resolved MIME type (e.g. `image/png`), inferred from the file's
  /// extension via [mimeTypeForExtension] when the source does not supply one.
  final String mimeType;

  /// The raw, decoded file bytes.
  final Uint8List bytes;

  /// The file size in bytes — equal to `bytes.length`.
  int get size;

  /// Whether this file is an image, per [isImageMimeType] on [mimeType].
  bool get isImage;

  /// The file encoded as a `data:<mimeType>;base64,<payload>` URI, computed
  /// once at construction time.
  final String dataUri;

  /// Returns [bytes]. An explicit accessor alongside [toDataUri].
  Uint8List toBytes();

  /// Returns [dataUri]. An explicit accessor alongside [toBytes].
  String toDataUri();
}
```

Two results are equal when their `name`, `mimeType`, and `bytes` content are all equal — `dataUri` is derived from those and never compared directly.

`dataUri` mirrors the base64 handling used by `lib/src/images/src/image_source.dart`, so a result's `dataUri` can be passed directly as a `LayrzImage.source`. `bytes` is kept alongside it for callers that need raw bytes (e.g. direct upload) without re-decoding.

### MIME type inference

`mimeTypeForExtension(String? extension)` resolves a lowercase file extension (no leading dot) to a MIME type via the `kFileExtensionMimeTypes` lookup table (covers common image, document, audio, video, and archive formats), falling back to `application/octet-stream` when unrecognized or null. `isImageMimeType(String mimeType)` returns whether a MIME type starts with `image/`.

---

## Behavior

### Four visual states

`LayrzFileInputState` (`lib/src/file_input/src/file_input_style_spec.dart`) — resolved and styled by `LayrzFileInputStyleSpec.resolve`:

- **`empty`** — no files picked yet, pointer not hovering.
- **`hover`** — pointer over the box (desktop/mouse), or the box has keyboard focus.
- **`dragging`** — an OS/browser drag-and-drop operation is currently over the box.
- **`populated`** — at least one file has been accepted.

State precedence when resolving style: `disabled` > `error` (non-empty `errors` or an active rejection) > `dragging` > `hover` > `populated` > `empty`. Per decision D15, transitions vary only fill colour, border colour, and content colour — never the box's size or padding, with one deliberate exception: the `dragging` state's border is drawn at double width (`tokens.border.stroke2 * 2`) for a stronger "drop here now" affordance.

### Click-to-browse and drag-and-drop

The whole box is a single tap/keyboard target in the empty state (wrapped in one `Semantics(button: true)` node). Tapping it, or activating it via Enter/Space when focused, opens the system file picker (`FilePicker.pickFile()` when `maxFiles == 1`, otherwise `FilePicker.pickFiles()` constrained by `allowedExtensions` when set). Dragging a file over the box and dropping it funnels through the same validation and commit path.

### Validation and rejection

Rejections are persistent, not a toast: a rejected or oversized file (extension not in `allowedExtensions`, or exceeding `maxFileSizeBytes`) surfaces `rejectionMessage` as on-screen text below the box that stays until the next successful pick/drop or a clear — it does not auto-dismiss on a timer. A mixed batch of valid and invalid files is rejected as a whole (the first invalid file in the batch stops the whole commit), rather than silently dropping just the bad entries.

### Populated state

Each accepted file renders as a row with a `LayrzFileInputPreview` (an image thumbnail via `LayrzImage` for image files, or a name+icon chip otherwise), the file name, and a keyboard-reachable clear button. Trailing rows follow: an "Add more" row (re-opens the picker) always, and a "Clear all" row when more than one file is selected. Each interactive row wires its own focus/activation — the populated state deliberately carries no single box-level `Semantics` or tap handler, since merging every row into one node would combine their announced labels into an incorrect single string.

### Label and errors render outside the box

Exactly like `LayrzSelectInput` / `LayrzComboBoxInput` / `LayrzDurationInput`: `labelText` is hoisted above the box and `errors` (via the shared footer slot) below it in an outer `Column`, never inside a chrome the box does not have.

---

## Usage Examples

### Basic Single-File Field

```dart
LayrzFileInput(
  labelText: 'Attachment',
  maxFiles: 1,
  value: _files,
  onChanged: (files) => setState(() => _files = files),
)
```

### Multi-File with Extension and Size Constraints

```dart
LayrzFileInput(
  labelText: 'Supporting documents',
  hintText: 'Drop PDFs or images here',
  allowedExtensions: ['pdf', 'png', 'jpg'],
  maxFileSizeBytes: 5 * 1024 * 1024, // 5 MB
  rejectionMessage: 'Only PDF or image files under 5 MB are allowed.',
  value: _documents,
  onChanged: (files) => setState(() => _documents = files),
  errors: _documentErrors,
)
```

### Reading the Result

```dart
LayrzFileInput(
  onChanged: (files) {
    for (final file in files) {
      debugPrint('${file.name} (${file.mimeType}, ${file.size} bytes)');
      if (file.isImage) {
        // file.dataUri is directly usable as a LayrzImage.source
      }
    }
  },
)
```

---

## Dependencies

- **`file_picker`** — system file picker integration
- **`desktop_drop`** — OS/browser drag-and-drop
- **M1 Theme System** (`LayrzTheme`, `LayrzThemeData`) — colors and text styling
- **`LayrzInputFooterSlot`** (`lib/src/inputs/src/shared/input_footer_slot.dart`) — shared error-block rendering below the box

---

**Last updated**: 2026-09-10  
**Related documents**: [`Input Contract`](Input-Contract), [`Dependencies`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/dependencies.md), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)
