# LayrzText

A Material-free, selectable text widget that wraps `SelectableRegion` to provide drag-select and keyboard copy (Ctrl+C) without additional UI.

**Metadata**  
Mirrors: `Text` (Flutter)  
Phase: M2 (Core primitives)  
Domain: Display  
Primitive: `SelectableRegion` (Flutter 3.47), `emptyTextSelectionControls`  
**Status: Confirmed scope.**

---

## Overview

`LayrzText` is a **drop-in replacement for Flutter's `Text` widget** that makes text selectable and copyable. It mirrors `Text`'s full API including both constructors (`LayrzText` and `LayrzText.rich`) and all parameters (`style`, `strutStyle`, `textAlign`, `textDirection`, `locale`, `softWrap`, `overflow`, `textScaler`, `maxLines`, `semanticsLabel`, `semanticsIdentifier`, `textWidthBasis`, `textHeightBehavior`, `selectionColor`).

Internally, `LayrzText` wraps the rendered text in a `SelectableRegion` with `emptyTextSelectionControls`, enabling users to drag-select the text and use keyboard shortcuts (Ctrl+A to select all, Ctrl+C to copy). Drag handles and context menus are not included and are deferred as optional enhancements.

### Design Principles

- **Drop-in compatibility with `Text`**: All `Text` parameters are supported. Swapping `Text` for `LayrzText` requires only an import change in most cases.
- **One deliberate divergence**: When `style` is null, `LayrzText` defaults to `tokens.typography.body` instead of inheriting from `DefaultTextStyle`. This ensures consistent styling across the design system but breaks the inheritance chain. **Pass an explicit style to override.**
- **Optional selectable toggle**: Set `selectable: false` to render as a plain `Text` (useful in hot lists for performance).
- **FocusNode ownership**: Supply a caller-owned `FocusNode` via `focusNode`, or let the widget create and manage an internal one (default).
- **Selection callback**: Receive notifications when the user's selection changes via `onSelectionChanged`.

---

## API Structure

### Constructors

#### `LayrzText` — Plain text

```dart
const LayrzText(
  String data, {
  TextStyle? style,
  StrutStyle? strutStyle,
  TextAlign? textAlign,
  TextDirection? textDirection,
  Locale? locale,
  bool? softWrap,
  TextOverflow? overflow,
  TextScaler? textScaler,
  int? maxLines,
  String? semanticsLabel,
  String? semanticsIdentifier,
  TextWidthBasis? textWidthBasis,
  TextHeightBehavior? textHeightBehavior,
  Color? selectionColor,
  bool selectable = true,
  FocusNode? focusNode,
  ValueChanged<SelectedContent?>? onSelectionChanged,
  Key? key,
})
```

- **`data`** (String, required) — The plain text to display.
- All `Text` parameters — passed directly to the inner `Text` widget.
- **`selectable`** (bool, default true) — When false, renders as a plain `Text` without `SelectableRegion` (better performance for non-interactive text in lists).
- **`focusNode`** (FocusNode?, default null) — Caller-owned focus node for the selection region. When null, the widget creates an internal node and disposes it. When non-null, the caller retains ownership and must dispose.
- **`onSelectionChanged`** (ValueChanged<SelectedContent?>?, default null) — Called when the user's text selection changes. Receives `SelectedContent` (containing `plainText`) when text is selected, or null when the selection is cleared. (`SelectedContent` comes from `package:flutter/rendering.dart`.)

#### `LayrzText.rich` — Styled inline spans

```dart
const LayrzText.rich(
  InlineSpan textSpan, {
  TextStyle? style,
  // ... all other parameters same as above
})
```

- **`textSpan`** (InlineSpan, required) — The rich text tree. Must be non-null.
- All other parameters match the default constructor.

---

## Style Resolution

### Default Style Behavior

When `style` is null, `LayrzText` defaults to `tokens.typography.body` instead of inheriting from `DefaultTextStyle`. This is a **deliberate divergence from `Text`** and ensures consistent styling:

- **`Text` behavior**: `null` style → inherit from `DefaultTextStyle.of(context)`
- **`LayrzText` behavior**: `null` style → resolve to `tokens.typography.body` (typically 14px, weight 300, body font family)

To use a different style, pass an explicit `TextStyle`:

```dart
LayrzText(
  'Hello',
  style: context.tokens.typography.headline,  // Override default
)
```

---

## Interaction States

`LayrzText` does not have hover, press, or focus states. Selection is passive — the user initiates it by dragging or using keyboard shortcuts.

**Selection mechanics**:
- **Drag-select**: Click and drag to select text.
- **Ctrl+A / Cmd+A**: Select all text in the region.
- **Ctrl+C / Cmd+C**: Copy selected text to clipboard.
- **Click elsewhere**: Clear selection.

**When `selectable: false`**: The widget renders as a plain `Text` with no selection capability.

---

## Examples

### Basic Selectable Text

```dart
LayrzText('This text is selectable and copyable.')
```

### With Custom Style

```dart
LayrzText(
  'Headline text',
  style: context.tokens.typography.headline,
)
```

### Rich Text

```dart
LayrzText.rich(
  TextSpan(
    text: 'This is ',
    children: [
      TextSpan(
        text: 'bold',
        style: TextStyle(fontWeight: FontWeight.bold),
      ),
      TextSpan(text: ' text.'),
    ],
  ),
)
```

### Non-Selectable (For Performance)

```dart
ListView.builder(
  itemCount: 1000,
  itemBuilder: (context, index) {
    return LayrzText(
      'Item $index',
      selectable: false,  // No SelectableRegion wrapping
    );
  },
)
```

### With Selection Callback

```dart
LayrzText(
  'Monitor selection changes',
  onSelectionChanged: (SelectedContent? content) {
    if (content != null) {
      print('Selected: ${content.plainText}');
    } else {
      print('Selection cleared');
    }
  },
)
```

---

## Notes

- **FocusNode lifecycle**: When you supply a `focusNode`, the widget does not dispose it. You are responsible for disposal. When you don't supply a `focusNode`, the widget creates and disposes an internal node automatically.
- **Selection is DOM-aware**: Only text inside the `SelectableRegion` participates in selection. Overlapping widgets (like tooltips or floats) are not selectable.
- **No custom selection controls yet**: The widget ships with `emptyTextSelectionControls` (a no-op). Drag handles and context menus are deferred and may be added in a future release when a Material-free `TextSelectionControls` implementation is available.
- **Keyboard accessibility**: The selection region is keyboard-focusable and responds to Ctrl+A and Ctrl+C, meeting WCAG 2.1 Level AA requirements for text accessibility.

---

## See Also

- [Input Contract](Input-Contract) — for input-focused text fields
- [LayrzTextInput](LayrzTextInput) — for editable text
