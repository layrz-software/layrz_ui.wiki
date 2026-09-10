# LayrzMarkdown

A render-only Markdown view. It parses a Markdown source string and renders it as themed layrz_ui block widgets — never as raw syntax, and never through Material or Cupertino. This is the widget for displaying assistant ("Layo") responses and any other Markdown the backend emits.

**Metadata**
Mirrors: — (new in layrz_ui)
Phase: M6 Data display
Domain: Data
Primitive: `package:markdown` (parse) + hand-rolled render
**Status: Confirmed scope.**

---

## Overview

`LayrzMarkdown` takes a Markdown `data` string and renders it as a `Column` of block widgets — headings, paragraphs, lists, and fenced code — using layrz_ui's own typography and color tokens. Markdown is treated purely as a transport format: the reader always sees rendered rich text, never the `#`/`*`/fence characters. There is no source view and no raw/rendered toggle.

Parsing is delegated to the pure-Dart [`package:markdown`](https://pub.dev/packages/markdown) (zero Flutter or Material coupling), which produces an AST; the AST-to-widget rendering is hand-rolled on `package:flutter/widgets.dart`. Fenced code blocks are rendered through [`LayrzCodeSnippet`](LayrzCodeSnippet), so code inside a document is highlighted by the same engine as a standalone snippet.

### Design Principles

- **Render-only.** Users never see Markdown syntax; the widget exposes no way to view or edit the raw source.
- **Material-free.** Every block is built on `package:flutter/widgets.dart` and `dart:ui`. Public Flutter Markdown renderers descend from the Material-based `flutter_markdown`; this widget shares none of that lineage.
- **Raw HTML is dropped.** Model output is an injection surface, so any raw HTML in the source is discarded rather than rendered as markup — `<b>hi</b>` never becomes bold text and `<img onerror=…>` never becomes an image.
- **Links never launch.** A tapped link invokes the `onTapLink(href, title)` callback and nothing more. The widget takes no routing dependency and never calls `launchUrl` or any platform API itself — what a tap does is entirely the caller's decision.
- **Streaming-aware.** When `isStreaming` is `true`, the trailing block that cannot yet be proven complete (an unclosed code fence, or a line not yet terminated by a newline) is held back rather than committed, so streamed output never flashes half-formed syntax that then reflows.
- **Token-driven styling.** Headings map onto the type scale (`h1` → `typography.headline`, `h2` → `typography.title`, `h3`–`h6` → `typography.body` with descending weight); body text uses `typography.body`; inline and fenced code use the monospace family. Colors, spacing and radii all come from `context.tokens`.

---

## Supported Markdown

- **Headings** `h1`–`h6` (`h1` carries an underline rule).
- **Emphasis** — bold, italic, strikethrough, and combinations.
- **Lists** — ordered and unordered, including nested lists (indented by nesting level).
- **Links** — surfaced through `onTapLink`; empty link text falls back to displaying the href.
- **Inline code** — rendered as a small rounded monospace chip.
- **Fenced code blocks** — rendered through [`LayrzCodeSnippet`](LayrzCodeSnippet). The fence's info string is mapped to a `LayrzCodeLanguage` (`python`/`py`, `lcl`, `lml`); every other language (or none) falls back to `LayrzCodeLanguage.plain`, which renders the code as pure-white, unhighlighted monospace.

Tables, blockquotes and thematic breaks are out of scope in this version and are skipped rather than rendered incorrectly.

---

## API Structure

### Core Constructor

```dart
class LayrzMarkdown extends StatefulWidget {
  /// The Markdown source to render. Plain text in the Markdown transport
  /// format — the same string an LLM or backend would emit. Raw HTML inside
  /// it is parsed but never rendered as markup.
  final String data;

  /// Called when the reader taps a link, with its `href` and optional
  /// `title`. This widget never launches URLs itself; `null` (the default)
  /// renders links as plain styled, non-interactive text.
  final void Function(String href, String? title)? onTapLink;

  /// Whether `data` is still being appended to (e.g. a streaming response).
  /// When `true`, the trailing block that cannot yet be proven complete is
  /// held back rather than committed as final. Defaults to `false`.
  final bool isStreaming;

  /// Overrides the resolved body text style used for paragraphs, list items,
  /// and any heading level without its own dedicated style. `null` (the
  /// default) falls back to `context.tokens.typography.body`.
  final TextStyle? bodyStyleOverride;

  /// Overrides the vertical spacing reserved around block-level elements.
  /// `null` (the default) falls back to `context.tokens.spacing.sp3`.
  final double? blockSpacingOverride;

  /// The horizontal alignment applied to the column of rendered blocks.
  /// Defaults to `CrossAxisAlignment.start`.
  final CrossAxisAlignment crossAxisAlignment;

  const LayrzMarkdown({
    super.key,
    required this.data,
    this.onTapLink,
    this.isStreaming = false,
    this.bodyStyleOverride,
    this.blockSpacingOverride,
    this.crossAxisAlignment = CrossAxisAlignment.start,
  });
}
```

---

## Usage

```dart
LayrzMarkdown(
  data: '# Hello\n\nThis is **bold** and `inline code`.\n\n- a list item\n- another',
  onTapLink: (href, title) {
    // Decide what a link tap means — the widget never navigates itself.
  },
)
```

For a streamed assistant response, pass the accumulated text and set `isStreaming: true` while it is still arriving, then rebuild with `isStreaming: false` once the response is complete.

---

## Related

- [`LayrzCodeSnippet`](LayrzCodeSnippet) — used to render fenced code blocks.
- [`LayrzAiMarker`](LayrzAiMarker) — often paired with `LayrzMarkdown`, since assistant output is exactly the content that needs marking.
