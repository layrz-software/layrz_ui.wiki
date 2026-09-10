# LayrzCodeSnippet

A read-only, syntax-highlighted block of source code with an optional copy-to-clipboard button. This is the "just show me the code" widget — a static display, not an editor. For the editable counterpart, see [`LayrzCodeEditor`](LayrzCodeEditor).

**Metadata**
Mirrors: `ThemedCodeSnippet` (layrz_theme)
Phase: M7 Code
Domain: Data
Primitive: Hand-rolled
**Status: Confirmed scope.**

---

## Overview

`LayrzCodeSnippet` renders a block of `code` with syntax highlighting for one of three supported languages — Python, LCL (Layrz Compute Language), and LML (Layrz Markup Language) — inside a fixed dark surface. It carries no editing affordance of any kind: no `TextEditingController`, no focus, no selection. It exists purely to display source, documentation snippets, or formula previews.

Internally it is a thin wrapper: all tokenizing, gutter rendering, and scrolling is delegated to the shared internal renderer (`LayrzCodeSurface`), with `LayrzCodeSnippet` adding only the optional copy button on top. `LayrzCodeEditor`'s own read-only/disabled branch renders through that same internal surface, so a read-only `LayrzCodeEditor` and a `LayrzCodeSnippet` showing the same source are pixel-identical.

### Design Principles

- **Always dark.** Every layrz_ui code widget renders in a fixed dark palette — never the app's own light theme — the same way most code editors present source independent of the host UI. See [`LayrzCodeThemeExtension`](LayrzCodeEditor#layrzcodethemeextension) for how to override the palette.
- **Read-only, no selection in v1.** This widget paints a plain `RichText`, not an `EditableText`. Flutter's built-in selectable-text widgets (`SelectableText`, `SelectionArea`) live in the Material library, which layrz_ui cannot import, and are not yet wired to a bare `RichText` here. Callers who need copyable text should rely on the built-in copy button rather than text selection.
- **Three supported languages.** `LayrzCodeLanguage.python`, `.lcl`, and `.lml`, each backed by its own grammar in the shared highlighting engine (also used by `LayrzCodeEditor`).
- **Copy button, not selection.** `showCopyButton` overlays a small affordance in the top-right corner that copies the entire `code` string to the clipboard — the intended way to extract text from this widget.
- **Fixed monospace font.** Code always renders in JetBrains Mono, a variable font, regardless of the app's own typography.

---

## API Structure

### Core Constructor

```dart
class LayrzCodeSnippet extends StatelessWidget {
  /// The source code to display.
  final String code;

  /// The language used to syntax-highlight [code].
  final LayrzCodeLanguage language;

  /// Whether to draw a line-number gutter to the left of the code.
  ///
  /// Defaults to `false`.
  final bool showLineNumbers;

  /// The maximum height of the code area.
  ///
  /// When the rendered code exceeds this height, the surface scrolls
  /// internally rather than growing past it. `null` (the default) leaves the
  /// height unconstrained, sizing to the code's natural height.
  final double? maxHeight;

  /// Whether to show the copy button overlaid in the top-right corner.
  ///
  /// Defaults to `true`.
  final bool showCopyButton;

  /// The font size, in logical pixels, used to render [code].
  ///
  /// Defaults to `14`.
  final double fontSize;

  /// The padding applied around [code] inside the surface.
  ///
  /// `null` defers to the internal renderer's own default padding
  /// (`tokens.spacing.pd3`, 16px on every side).
  final EdgeInsets? padding;

  /// Creates a new [LayrzCodeSnippet].
  ///
  /// [code] and [language] are required; every other parameter has a default
  /// suited to a plain, read-only snippet display.
  const LayrzCodeSnippet({
    super.key,
    required this.code,
    required this.language,
    this.showLineNumbers = false,
    this.maxHeight,
    this.showCopyButton = true,
    this.fontSize = 14,
    this.padding,
  });
}
```

### `LayrzCodeLanguage`

The enum shared with `LayrzCodeEditor` and the highlighting engine:

```dart
enum LayrzCodeLanguage {
  /// Python source code.
  ///
  /// Highlights comments, single- and triple-quoted strings, decorators,
  /// numbers (including hex literals), keywords, and common builtins.
  python,

  /// Layrz Compute Language — the formula language used by Layrz's computed
  /// sensors and triggers (e.g. `GET_SENSOR(...)`, `IF(...)`).
  ///
  /// Highlights its built-in function names, strings, numbers, and the
  /// `True`/`False`/`None` constants (case-insensitive, matching the
  /// language's own runtime).
  lcl,

  /// Layrz Markup Language — the templating language used to render dynamic
  /// text (e.g. case/report templates) with Layrz-provided placeholders.
  ///
  /// Highlights the same function-call surface as `lcl`, plus `{{ mustache }}`
  /// variables, strings, numbers, and constants.
  lml,
}
```

---

## Use Cases

- Showing a computed-sensor formula (`LCL`) inline in a device's configuration screen, read-only.
- Displaying a template preview (`LML`) before it is applied to a report or case.
- Embedding a short Python example in in-app documentation or a help panel.
- Rendering an API response body, a webhook payload, or any other static source-like text with a monospace, highlighted presentation.
- The read-only side of a diff or "before" view, paired with an editable `LayrzCodeEditor` for the "after".

---

## Examples

### Python — with line numbers

```dart
const pythonSnippet = '''
def average_speed(distances, durations):
    # distances in kilometers, durations in hours
    total_distance = sum(distances)
    total_duration = sum(durations)
    if total_duration == 0:
        return 0.0
    return round(total_distance / total_duration, 2)
''';

LayrzCodeSnippet(
  code: pythonSnippet,
  language: LayrzCodeLanguage.python,
  showLineNumbers: true,
)
```

### LCL — nested function calls

LCL is built entirely from nested function calls — there is no infix operator syntax, so even a simple comparison reads as `COMPARE(...)` wrapping its arguments:

```dart
const lclSnippet = '''
COMPARE(
  GET_PARAM(
    CONCAT(
      PRIMARY_DEVICE(),
      ".alarm.event"
    ),
  ),
  CONSTANT(1)
)
''';

LayrzCodeSnippet(
  code: lclSnippet,
  language: LayrzCodeLanguage.lcl,
)
```

`COMPARE`, `GET_PARAM`, `CONCAT`, `PRIMARY_DEVICE`, and `CONSTANT` all highlight as `LayrzHighlightScope.function` — a small sample of the built-in function surface the tokenizer recognizes for `.lcl`.

### LML — prose with `{{ mustache }}` interpolation

LML is mostly plain text, with `{{ variable }}` placeholders interpolated at render time. It can also embed LCL function calls inline, but the common case is prose like this:

```dart
const lmlSnippet = '''
The name of the asset is {{assetName}} and it's a great asset, message sent at {{executedAt}}.
''';

LayrzCodeSnippet(
  code: lmlSnippet,
  language: LayrzCodeLanguage.lml,
)
```

`{{assetName}}` and `{{executedAt}}` highlight as `LayrzHighlightScope.variable` (the mustache rule runs first, so the whole `{{ ... }}` span is captured as one token before the function-name rule can split it) — the surrounding prose renders as plain foreground text.

### Without the copy button, constrained height

```dart
LayrzCodeSnippet(
  code: longLogOutput,
  language: LayrzCodeLanguage.python,
  showCopyButton: false,
  maxHeight: 200,
)
```

### Custom padding and font size

```dart
LayrzCodeSnippet(
  code: shortExpression,
  language: LayrzCodeLanguage.lcl,
  fontSize: 12,
  padding: const EdgeInsets.all(8),
)
```

---

## Responsive Behavior

`LayrzCodeSnippet` has no breakpoint-driven layout of its own — it does not read `context.isCompact` or `context.breakpoint`. It sizes to its content horizontally (long lines scroll horizontally rather than wrapping, so code is never reflowed) and, absent `maxHeight`, sizes to the code's full height vertically. Callers on narrow viewports typically wrap it in a `SizedBox`/`ConstrainedBox` or set `maxHeight` themselves to keep it within the visible area, exactly as they would for any other block of fixed-width content such as a table.

---

## Accessibility

- The widget renders a plain `RichText`, which exposes its text content to assistive technology as static text — there is no interactive semantics node on the code body itself.
- The copy button (`showCopyButton: true`) is a real interactive control with its own accessible name and semantics, independent of the code body.
- Because there is no text selection in v1, screen reader users can still have the full `code` content read to them (via the static text semantics), but cannot select an arbitrary sub-range — the copy button is the supported path to extracting the text.
- Color contrast in the dark palette (`LayrzCodeThemeExtension.dark`) is chosen independently of the app's light-mode tokens, since code widgets never follow the app theme.

---

**Last updated**: 2026-09-09
**Related documents**: [`LayrzCodeEditor`](LayrzCodeEditor), [`Component Catalog`](Component-Catalog), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md)
