# LayrzCodeEditor

An editable, syntax-highlighted code editor with Tab/Shift+Tab indent preservation, a line-number gutter with current-line and error highlighting, and live highlighting as the user types. This is the writable counterpart to [`LayrzCodeSnippet`](LayrzCodeSnippet); a read-only or disabled `LayrzCodeEditor` renders pixel-identical to it.

**Metadata**
Mirrors: `ThemedCodeEditor` (layrz_theme)
Phase: M7 Code
Domain: Inputs
Primitive: Hand-rolled (raw `EditableText`, not `LayrzInputChrome`)
**Status: Confirmed scope.**

---

## Overview

`LayrzCodeEditor` hosts a raw `EditableText` over a `LayrzHighlightingController` so keystrokes are colored live as the user types, adds a line-number gutter synced to the same scroll position as the code, and preserves Tab/Shift+Tab as indent/outdent instead of letting focus traversal swallow them. It supports the same three languages as `LayrzCodeSnippet` — Python, LCL, and LML — via the shared `LayrzCodeLanguage` enum and highlighting engine.

It is deliberately **not** built on `LayrzInputChrome`. Code editing needs a monospace, multi-line, syntax-colored surface with its own gutter and scroll behavior that does not fit the shared chrome's anchor/label/error model, so `LayrzCodeEditor` composes `labelText`/`helperText` itself around a raw `EditableText` using the Material-free `LayrzTextSelectionControls`, keeping the whole widget Material-free.

### Design Principles

- **Always dark.** Like `LayrzCodeSnippet`, this editor always renders in `LayrzCodeThemeExtension.dark` (or whatever `LayrzCodeThemeExtension` is registered on the active theme) — never the app's own light palette.
- **Read-only degrades to the shared surface.** When `readOnly` or `disabled` is `true`, the widget does not build an `EditableText` at all — it delegates entirely to the same internal renderer `LayrzCodeSnippet` uses, so a read-only editor is visually indistinguishable from a snippet showing the same source. `disabled` additionally dims the surface at 50% opacity.
- **Tab is never swallowed.** Tab and Shift+Tab are intercepted by an ancestor `Focus.onKeyEvent` (the same interception pattern `LayrzNumberInput` uses for arrow-key stepping) so they indent/outdent the current selection instead of moving focus to the next widget.
- **Live highlighting while typing.** The internally-created `LayrzHighlightingController` re-tokenizes on every `buildTextSpan` call, so syntax colors update as the user types, not only on blur or an explicit re-render.
- **Per-line, per-column error markers.** `errors` (a `List<LayrzCodeError>`) drives gutter markers keyed to 1-based line/column positions, independent of any validation the caller performs elsewhere.
- **Gutter/scroll sync.** The gutter and the code live inside one shared vertical `SingleChildScrollView`, side by side in a `Row`, so line `N` in the gutter always stays aligned with line `N` of the code — the gutter never introduces a scrollable of its own.
- **Controller/focus ownership mirrors `LayrzNumberInput`.** When `controller`/`focusNode` is `null`, the widget creates and disposes its own; when supplied, the caller owns disposal.

---

## API Structure

### Core Constructor

```dart
class LayrzCodeEditor extends StatefulWidget {
  /// The current source text displayed in the editor.
  ///
  /// When [controller] is supplied, this is only used to seed it; ongoing
  /// edits are read from the controller. When `null`, the field starts empty.
  final String? value;

  /// Callback fired whenever the edited text changes, including edits made
  /// via Tab/Shift+Tab indentation.
  final ValueChanged<String>? onChanged;

  /// The language used to syntax-highlight the edited text.
  final LayrzCodeLanguage language;

  /// Diagnostics to mark in the gutter (and, per-line, underline in the
  /// code), each keyed to a 1-based line/column.
  ///
  /// Defaults to `const []` (no errors marked).
  final List<LayrzCodeError> errors;

  /// Whether to draw the line-number gutter to the left of the code.
  ///
  /// Defaults to `true`.
  final bool showLineNumbers;

  /// The number of spaces a Tab keystroke inserts when [useSpaces] is `true`.
  ///
  /// Also the maximum number of leading spaces a Shift+Tab keystroke removes
  /// per selected line. Defaults to `4`. Ignored (no effect on Tab's own
  /// insertion) when [useSpaces] is `false`, but Shift+Tab always removes at
  /// most this many leading spaces before falling back to removing a single
  /// leading tab character.
  final int tabSpaces;

  /// Whether Tab inserts [tabSpaces] literal space characters (`true`,
  /// default) or a single `\t` character (`false`).
  final bool useSpaces;

  /// Whether the editor is read-only.
  ///
  /// A read-only editor renders via the shared internal surface instead of
  /// an `EditableText` — see the "Read-only rendering" design principle.
  final bool readOnly;

  /// Whether the editor is disabled.
  ///
  /// Like [readOnly], a disabled editor renders via the shared surface, with
  /// the surface additionally dimmed.
  final bool disabled;

  /// Whether the editor should request focus as soon as it is built.
  final bool autofocus;

  /// The text editing controller backing the editable text.
  ///
  /// When `null`, the widget creates and owns a [LayrzHighlightingController]
  /// internally, so live syntax highlighting works out of the box. When
  /// supplied, it is used as-is: if it happens to already be a
  /// [LayrzHighlightingController], its own highlighting keeps working, but a
  /// plain `TextEditingController` renders with no highlighting at all — the
  /// widget never wraps or replaces a caller-supplied controller.
  final TextEditingController? controller;

  /// The focus node backing the editable text.
  ///
  /// When `null`, a `FocusNode` is created and disposed by this widget,
  /// mirroring [controller]'s ownership rule.
  final FocusNode? focusNode;

  /// The label text displayed above the editor.
  final String? labelText;

  /// Hint text displayed as placeholder when the editor is empty.
  final String? hintText;

  /// Helper text displayed below the editor.
  final String? helperText;

  /// Whether to overlay a copy button in the top-right corner.
  ///
  /// Defaults to `true`. Shown in both the editable and read-only branches.
  final bool showCopyButton;

  /// The maximum height of the code area before it scrolls internally.
  ///
  /// `null` (the default) leaves the height unconstrained.
  final double? maxHeight;

  /// The font size, in logical pixels, used to render the code.
  ///
  /// Defaults to `14`.
  final double fontSize;

  /// Whether the editor uses the dense density variant, reducing outer
  /// padding by one spacing level.
  final bool dense;

  /// Callback fired when the editor is tapped.
  final VoidCallback? onTap;

  /// Callback fired when the editor gains or loses focus.
  final ValueChanged<bool>? onFocusChanged;

  /// Creates a new [LayrzCodeEditor].
  const LayrzCodeEditor({
    super.key,
    this.value,
    this.onChanged,
    required this.language,
    this.errors = const [],
    this.showLineNumbers = true,
    this.tabSpaces = 4,
    this.useSpaces = true,
    this.readOnly = false,
    this.disabled = false,
    this.autofocus = false,
    this.controller,
    this.focusNode,
    this.labelText,
    this.hintText,
    this.helperText,
    this.showCopyButton = true,
    this.maxHeight,
    this.fontSize = 14,
    this.dense = false,
    this.onTap,
    this.onFocusChanged,
  });
}
```

### `LayrzCodeError`

The public error model that drives gutter markers, shared by every caller reporting backend/compiler diagnostics against a snippet of source:

```dart
@immutable
class LayrzCodeError {
  /// The 1-based line number the error is reported against.
  final int line;

  /// The 1-based column number the error is reported against.
  final int column;

  /// The human-readable diagnostic message describing the error.
  final String message;

  /// Creates a new [LayrzCodeError].
  ///
  /// All fields are required: [line] and [column] are 1-based positions,
  /// and [message] is the human-readable text to display for it.
  const LayrzCodeError({
    required this.line,
    required this.column,
    required this.message,
  });

  /// Returns a copy of this error with the given fields replaced.
  LayrzCodeError copyWith({int? line, int? column, String? message});
}
```

`line` and `column` are **1-based**, matching how compilers, linters, and most editors report positions — not 0-based indices.

---

## The Shared Highlight Engine

Both `LayrzCodeSnippet` and `LayrzCodeEditor` sit on top of the same public highlighting engine, exported from layrz_ui alongside the widgets:

- **`LayrzCodeLanguage`** — the `python` / `lcl` / `lml` enum (see [`LayrzCodeSnippet`](LayrzCodeSnippet#layrzcodelanguage) for the full doc).
- **`LayrzSyntaxHighlighter`** — the stateless tokenizer (`LayrzSyntaxHighlighter.tokenize(source, language)`) that both widgets call to turn raw text into a list of scoped tokens.
- **`LayrzHighlightingController`** — a `TextEditingController` subclass that tokenizes its own `text` on every `buildTextSpan` call and asks a `resolveStyle` callback for a `TextStyle` per `LayrzHighlightScope`, merging it onto `EditableText`'s base style. It has no dependency on any layrz_ui theme (it imports only `package:flutter/widgets.dart`), so it is reusable by any other widget — such as a future `LayrzMarkdown` — that wants live-highlighted, editable text. `LayrzCodeEditor` creates one of these internally whenever `controller` is left `null`.

### `LayrzCodeThemeExtension`

The palette behind every code widget is a [`LayrzThemeExtension`](LayrzTheme) — `LayrzCodeThemeExtension` — with a built-in `LayrzCodeThemeExtension.dark()` default. It carries one color per syntax scope (`keyword`, `builtin`, `function`, `string`, `number`, `comment`, `constant`, `decorator`, `variable`) plus surface colors (`background`, `foreground`, `gutterBackground`, `gutterForeground`, `currentLineBackground`, `errorColor`).

Both `LayrzCodeSnippet` and `LayrzCodeEditor` resolve it the same way — `context.maybeThemeExtension<LayrzCodeThemeExtension>() ?? const LayrzCodeThemeExtension.dark()` — so registering a custom instance recolors every code widget in the app at once:

```dart
LayrzThemeData(
  extensions: [
    const LayrzCodeThemeExtension(
      background: Color(0xFF0D1117),
      foreground: Color(0xFFC9D1D9),
      gutterBackground: Color(0xFF161B22),
      gutterForeground: Color(0xFF6E7681),
      currentLineBackground: Color(0xFF161B22),
      errorColor: Color(0xFFF85149),
      keyword: Color(0xFFFF7B72),
      builtin: Color(0xFF79C0FF),
      function: Color(0xFFD2A8FF),
      string: Color(0xFFA5D6FF),
      number: Color(0xFF79C0FF),
      comment: Color(0xFF8B949E),
      constant: Color(0xFFFFA657),
      decorator: Color(0xFF7EE787),
      variable: Color(0xFF56D4DD),
    ),
  ],
)
```

`LayrzHighlightScope.function` always renders **bold** (the font's `display` weight rather than `body`) regardless of which palette is active — it is the only bold scope, matching layrz_theme's own syntax highlighting.

---

## Use Cases

- Editing a computed-sensor formula (LCL) with live validation feedback surfaced as gutter error markers.
- Authoring or editing an LML report/case template with mustache variables and embedded LCL calls, highlighted as the user types.
- A Python scripting field in an advanced/developer settings screen.
- Presenting the same field read-only (`readOnly: true`) once a formula has been saved, without swapping to a different widget.

---

## Examples

### Basic editable Python editor

```dart
const editableSample = '''
import statistics

def average(values):
    count = len(values)
    total = sum(values)
    return total / (count - 1)
''';

String _value = editableSample;

LayrzCodeEditor(
  labelText: 'Editable Python',
  helperText: 'Try Tab and Shift+Tab on a line -- indentation is preserved, not swallowed by focus.',
  language: LayrzCodeLanguage.python,
  value: editableSample,
  onChanged: (value) => setState(() => _value = value),
  maxHeight: 220,
)
```

Tab inserts `tabSpaces` (default `4`) literal spaces at the caret or before every selected line; Shift+Tab removes up to that many leading spaces per line (falling back to removing a single leading tab character). Pass `useSpaces: false` to insert a literal `\t` instead.

### With `LayrzCodeError` gutter markers

```dart
final errors = [
  const LayrzCodeError(line: 1, column: 1, message: "Unused import 'statistics'"),
  const LayrzCodeError(line: 6, column: 21, message: 'Possible division by zero when count == 1'),
];

LayrzCodeEditor(
  labelText: 'Python with diagnostics',
  language: LayrzCodeLanguage.python,
  value: editableSample,
  errors: errors,
  maxHeight: 220,
)
```

Each `LayrzCodeError` marks its `line` in the gutter (using `errorColor` from the active `LayrzCodeThemeExtension`); `column` and `message` are carried for consumers that want to render an inline annotation or tooltip on top of the marker.

### Read-only — degrades to the same rendering as `LayrzCodeSnippet`

```dart
const readOnlySample = '''
def is_moving(speed_kmh, threshold=2.0):
    return speed_kmh > threshold
''';

const LayrzCodeEditor(
  labelText: 'Read-only Python',
  language: LayrzCodeLanguage.python,
  value: readOnlySample,
  readOnly: true,
)
```

Note this needs no `onChanged` at all — a `readOnly: true` editor never emits edits, so it can safely be `const`.

### LCL formula editor

LCL is built entirely from nested function calls — there is no infix operator syntax:

```dart
LayrzCodeEditor(
  labelText: 'Computed sensor formula',
  language: LayrzCodeLanguage.lcl,
  value: '''
COMPARE(
  GET_PARAM(
    CONCAT(
      PRIMARY_DEVICE(),
      ".alarm.event"
    ),
  ),
  CONSTANT(1)
)
''',
  onChanged: (value) => _formula = value,
  showLineNumbers: false,
)
```

`COMPARE`, `GET_PARAM`, `CONCAT`, `PRIMARY_DEVICE`, and `CONSTANT` all highlight as `LayrzHighlightScope.function` — a small sample of the built-in function surface the tokenizer recognizes for `.lcl`.

### LML template editor

LML is mostly plain text with `{{ variable }}` interpolation; it can also embed LCL function calls inline, but the common case is prose like this:

```dart
LayrzCodeEditor(
  labelText: 'Report template',
  language: LayrzCodeLanguage.lml,
  value: "The name of the asset is {{assetName}} and it's a great asset, message sent at {{executedAt}}.",
  onChanged: (value) => _template = value,
)
```

### Disabled

```dart
const LayrzCodeEditor(
  labelText: 'Formula (locked)',
  language: LayrzCodeLanguage.lcl,
  value: 'CONSTANT(1)',
  disabled: true,
)
```

`disabled` behaves like `readOnly` for rendering purposes (delegates to the shared surface) but additionally dims the whole surface to 50% opacity, signaling non-interactivity rather than a saved/locked value.

---

## Responsive Behavior

`LayrzCodeEditor` has no breakpoint-driven layout of its own. The editable surface measures its own width from the nearest bounded ancestor (falling back to the `MediaQuery` viewport width only when no ancestor bounds it), so it naturally fills whatever width a form, dialog, or card gives it on any screen size — narrow or wide. As with `LayrzCodeSnippet`, `maxHeight` is the caller's tool for keeping a long editor within the visible viewport on small screens; without it, the editor grows to fit its content.

---

## Accessibility

- The editable branch wraps its `EditableText` in a `Semantics(enabled: ...)` node reflecting `!readOnly && !disabled`, kept tight around the gesture detector so its semantics stay distinct from the ancestor scrollable's own scroll-container node.
- `labelText` and `helperText` render as plain `Text` above/below the editor (wrapped in `ExcludeSemantics` for the label, since the field's own semantics already carries the accessible name) rather than through `LayrzInputChrome`'s shared label/error slots — because this widget is not built on that chrome.
- Focus is fully keyboard-navigable like any `EditableText`-based field; Tab/Shift+Tab are intentionally repurposed for code indentation rather than focus traversal while the editor has focus, which is the expected behavior for a code-editing surface (matching most IDEs and code editors) but differs from a plain text field.
- The Material-free `LayrzTextSelectionControls` back the selection handles and context menu, keeping selection/copy/cut/paste accessible without any Material dependency.
- Copy button semantics are independent of the code body, identical to `LayrzCodeSnippet`.

---

**Last updated**: 2026-09-09
**Related documents**: [`LayrzCodeSnippet`](LayrzCodeSnippet), [`LayrzNumberInput`](LayrzNumberInput), [`LayrzTextSelectionControls`](LayrzTextSelectionControls), [`Input Contract`](Input-Contract), [`Component Catalog`](Component-Catalog), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md)
