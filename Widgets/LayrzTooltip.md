# LayrzTooltip

A Material-free tooltip widget that displays styled text on hover (desktop) or long-press (touch), with automatic positioning and viewport-aware flipping.

**Metadata**  
Mirrors: `ThemedTooltip` (layrz_theme)  
Phase: M2 (Core primitives)  
Domain: Feedback  
Primitive: `RawTooltip`  
**Status: Confirmed scope.**

---

## Overview

`LayrzTooltip` wraps any child widget and shows a styled text surface on long-press (touch) or hover (desktop), positioned relative to the child. The tooltip surface has no customizable color or widget content parameters — the styling is standardized with `fg1` background and `background` text to ensure visual consistency across the system.

### Design Principles

- **Fixed surface styling** — background color, text color, padding, and radius are controlled by tokens and not exposed as parameters, ensuring a uniform tooltip appearance across the application.
- **Text content only** — supports plain text via `contentText` or rich text via `contentRichText`. Widget content is deliberately not supported, mirroring the design principle applied to `LayrzButton`.
- **Pass-through interaction** — while the tooltip surface is visible, it does not intercept pointer events (`ignorePointer: true`), so the wrapped child remains interactive. This enables tooltips on interactive elements without breaking their functionality.
- **Automatic positioning** — positions on a preferred side of the anchor (top, bottom, left, right) and flips to the opposite side if it would overflow the viewport.
- **Graceful degradation** — if no `Overlay` ancestor exists in the widget tree, the tooltip silently degrades to returning the child unchanged instead of crashing.

---

## API Structure

### Core Constructor

```dart
class LayrzTooltip extends StatelessWidget {
  /// The widget to be wrapped with the tooltip.
  final Widget child;

  /// Plain-text content for the tooltip.
  ///
  /// Mutually exclusive with [contentRichText]. Exactly one of the two must be non-null.
  /// The text is rendered in [tokens.typography.labelSmall] with color [tokens.colors.background].
  final String? contentText;

  /// Rich-text content for the tooltip with optional per-span styling.
  ///
  /// Mutually exclusive with [contentText]. Exactly one of the two must be non-null.
  /// The base style is [tokens.typography.labelSmall] with color [tokens.colors.background].
  /// Per-span overrides in this [TextSpan] tree take precedence.
  final TextSpan? contentRichText;

  /// The preferred position of the tooltip relative to its anchor.
  ///
  /// Defaults to [LayrzTooltipPosition.bottom]. If the tooltip would overflow the
  /// overlay bounds on the preferred side, it automatically flips to the opposite side.
  final LayrzTooltipPosition position;

  /// Creates a new [LayrzTooltip] with the given properties.
  ///
  /// Exactly one of [contentText] or [contentRichText] must be non-null.
  /// Providing both or neither triggers an assertion error.
  const LayrzTooltip({
    super.key,
    required this.child,
    this.contentText,
    this.contentRichText,
    this.position = LayrzTooltipPosition.bottom,
  }) : assert(
         (contentText == null) != (contentRichText == null),
         'Provide exactly one of contentText or contentRichText.',
       );
}
```

---

## Surface Styling

The tooltip surface is standardized with the following fixed properties:

| Property | Value |
|---|---|
| **Background color** | `tokens.colors.fg1` |
| **Text color** | `tokens.colors.background` |
| **Text style** | `tokens.typography.labelSmall` |
| **Horizontal padding** | `tokens.spacing.sp12` |
| **Vertical padding** | `tokens.spacing.sp6` |
| **Border radius** | `tokens.radius.r8` |
| **Max width** | 80% of viewport width |

**Why surface styling is fixed:** Allowing caller-configurable colors would fragment the visual language across the application. Centralizing the surface appearance ensures all tooltips read as one system. Callers needing different text styling (bold, colored spans, etc.) use `contentRichText` with per-span style overrides; the surface background and text base color remain constant.

---

## LayrzTooltipPosition

Specifies the preferred position of the tooltip relative to its anchor:

```dart
enum LayrzTooltipPosition {
  /// Position the tooltip above the anchor.
  top,

  /// Position the tooltip below the anchor (default).
  bottom,

  /// Position the tooltip to the left of the anchor.
  left,

  /// Position the tooltip to the right of the anchor.
  right,
}
```

**Automatic flipping behavior:** If the tooltip would overflow the overlay bounds on the preferred side, it automatically flips to the opposite side (top ↔ bottom, left ↔ right). The cross-axis position (horizontal for top/bottom, vertical for left/right) is clamped to keep the tooltip on screen.

**Gap:** Each position maintains a consistent gap (`kLayrzTooltipOffset` = 10.0 logical pixels) between the anchor edge and the tooltip surface.

---

## Content Parameters: `contentText` vs. `contentRichText`

Exactly one of these must be provided; both or neither trigger an assertion error.

### `contentText`

Plain-text content. Renders in `tokens.typography.labelSmall` with `tokens.colors.background` color.

```dart
LayrzTooltip(
  contentText: 'Click to copy',
  child: MyButton(),
)
```

### `contentRichText`

Rich-text content with optional per-span styling. The base style is `labelSmall` with `background` text color; per-span overrides take precedence.

```dart
LayrzTooltip(
  contentRichText: TextSpan(
    text: 'Click ',
    children: [
      TextSpan(
        text: 'to copy',
        style: TextStyle(fontWeight: FontWeight.bold),
      ),
    ],
  ),
  child: MyButton(),
)
```

---

## Trigger and Dismiss Behavior

- **Trigger**: 
  - **Desktop**: hover over the child widget
  - **Touch**: long-press on the child widget
- **Dismiss**: automatic on pointer exit; tap-to-dismiss is enabled by default (SDK behavior)

---

## Pass-Through Interaction: Surface vs. Anchor

`LayrzTooltip` uses `RawTooltip`, which employs `ignorePointer: true` for the tooltip surface — meaning the visible hint does not consume pointer events. However, **the anchor (the space surrounding the child) is opaque to hit-testing**. This distinction matters only in overlapping layouts:

- **Tooltip surface**: Does not intercept pointers; `ignorePointer: true` ensures the floating hint is always click-through
- **Anchor area**: Is opaque (`RawTooltip` wraps the child in `Listener(behavior: HitTestBehavior.opaque)`), so it absorbs taps and prevents pointers from reaching layers beneath it in a `Stack`

**Practical impact**: In normal column/row/wrap layouts where widgets do not overlap, this is invisible. In overlapping `Stack` layouts, wrapping a widget in `LayrzTooltip` changes its hit-test behaviour — a transparent, non-interactive child becomes an opaque blocker for what is painted behind it.

```dart
// In a Stack with overlapping widgets:
Stack(
  children: [
    Container(color: Colors.blue), // backdrop
    LayrzTooltip(                  // wraps SizedBox
      contentText: 'Hint',
      child: SizedBox(width: 50, height: 50),
    ),
  ],
)
// Tapping the SizedBox works. Tapping the empty space around it
// (but inside the anchor bounds) hits the anchor's opaque Listener,
// not the blue backdrop beneath. In non-overlapping layouts, this is
// never observable.
```

A rebuild on `OverlayPortal` is tracked as **issue #39** (https://github.com/goldenm-software/layrz_ui/issues/39) to make the anchor transparent while preserving positioning and gesture capture.

---

## Known Constraint: Interaction with Child's `onLongPress`

**If the child has an `onLongPress` handler, the child's gesture takes precedence in the gesture arena and the tooltip will not show.** This affects only the touch/long-press trigger path; hover-triggered tooltips on desktop are unaffected.

```dart
// On touch: tap is consumed by button's onTap, tooltip does not show.
// On desktop: hover triggers tooltip normally.
LayrzTooltip(
  contentText: 'Tooltip hint',
  child: LayrzButton(
    labelText: 'Action',
    onTap: () => _performAction(),
  ),
)
```

This is a fundamental limitation of Flutter's gesture arena — the long-press from the tooltip competes with the child's long-press handler. For buttons, use the `hintText` parameter of `LayrzButton` instead of wrapping in a tooltip.

---

## Overlay Requirement and Graceful Degradation

`LayrzTooltip` uses `RawTooltip` internally, which requires an `Overlay` ancestor in the widget tree. In normal applications, `LayrzApp` provides an `Overlay` via its `WidgetsApp` base.

**Graceful degradation:** If no `Overlay` is found via `Overlay.maybeOf(context)`, the widget simply returns its child unchanged — the tooltip silently does not appear instead of crashing. This allows tooltips to work in test harnesses and custom widget trees that do not provide a full ancestor hierarchy.

```dart
// In a full app tree with LayrzApp: tooltip shows normally.
// In a minimal test scaffold without Overlay: tooltip silently skips, child renders.
LayrzTooltip(
  contentText: 'Tooltip',
  child: MyWidget(),
)
```

---

## SDK Implementation Detail: `positionDelegate` and `verticalOffset`

When a custom `positionDelegate` is supplied to `RawTooltip`, the SDK hardcodes `TooltipPositionContext.verticalOffset` to `0.0` (see `packages/flutter/lib/src/widgets/raw_tooltip.dart:925`). This means the gap between the anchor and tooltip cannot come from the SDK's built-in vertical offset — it must be computed by the `positionDelegate` itself.

`LayrzTooltip` accounts for this by defining `kLayrzTooltipOffset = 10.0` and baking it into the position computation for each direction.

---

## Material-Free Construction

`LayrzTooltip` is built entirely without Material or Cupertino imports, using only `package:flutter/widgets.dart` primitives:

1. **RawTooltip** (Flutter 3.47, `package:flutter/widgets.dart`) — for the tooltip overlay and positioning
2. **Container** — surface rendering with padding and decoration
3. **Text / Text.rich** — content rendering
4. **MediaQuery** — viewport width measurement for max-width constraint
5. **ConstrainedBox** — width constraint if viewport is available

---

## Usage Examples

### Basic Plain-Text Tooltip

```dart
LayrzTooltip(
  contentText: 'Save your work',
  child: LayrzButton.save(
    labelText: 'Save',
    onTap: () => _save(),
  ),
)
```

### Rich-Text Tooltip with Mixed Styles

```dart
LayrzTooltip(
  contentRichText: TextSpan(
    text: 'Click to view ',
    children: [
      TextSpan(
        text: 'details',
        style: TextStyle(fontWeight: FontWeight.bold),
      ),
    ],
  ),
  child: Container(
    width: 100,
    height: 40,
    color: Colors.blue,
    child: Text('Info'),
  ),
)
```

### Positioned Above the Anchor

```dart
LayrzTooltip(
  position: LayrzTooltipPosition.top,
  contentText: 'More information',
  child: Icon(LayrzIcons.solarOutlineInfoSquare),
)
```

### Positioned to the Right

```dart
LayrzTooltip(
  position: LayrzTooltipPosition.right,
  contentText: 'Tooltip on the right',
  child: Container(
    width: 80,
    height: 80,
    color: Colors.green,
  ),
)
```

---

## Dependencies

- **M1 Theme System** (`LayrzTheme`, `LayrzThemeData`, `LayrzTokens`) — colors, typography, spacing, radius, and motion tokens
- **Flutter 3.47+** — `RawTooltip` and stable `@Preview` API
- **M1 Extensions** (`BuildContext.tokens`) — for accessing theme tokens

---

## Accessibility

- The tooltip content is announced via the `semanticsTooltip` parameter of `RawTooltip`, making the hint available to screen readers.
- Keyboard navigation does not trigger tooltips; they appear only on hover or long-press.
- The fixed surface styling ensures sufficient color contrast between the `fg1` background and `background` text.

---

## Relationship to Other Components

- **LayrzButton hintText**: `LayrzButton` consumes `LayrzTooltip` internally to render tooltips for the `hintText` parameter. Buttons with `hintText` use this component's surface styling and positioning.
- **Standalone tooltips**: Use `LayrzTooltip` directly to add hint text to non-button interactive elements like icons, badges, or custom widgets.

---

**Last updated**: 2026-08-16  
**Related documents**: [`Milestone 2`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-2.md), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), [`Roadmap`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/roadmap.md)
