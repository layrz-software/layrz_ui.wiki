# LayrzAlert

A Material-free inline status callout that communicates information, success, warnings, or errors with semantic color, icons, and flexible visual styles.

**Metadata**  
Mirrors: `ThemedAlert` (layrz_theme)  
Phase: M2 (Core primitives)  
Domain: Feedback  
Primitive: Hand-rolled (Container + BoxDecoration + Row + Column + Icon)  
**Status: Confirmed scope.**

---

## Overview

`LayrzAlert` is a non-interactive widget that displays a semantic message via color, icon, title text, and body text. It supports multiple visual styles and semantic types to fit different contexts — from informational hints to critical error callouts.

### Design Principles

- **Semantic type mapping** — the `type` parameter maps to a semantic color (info, success, warning, danger, context, or custom), automatically selecting both the icon and color without explicit parameters.
- **Fixed content structure** — `title` and `description` are both required; there are no optional variants. This enforces a consistent information hierarchy and prevents incomplete callouts.
- **Five visual styles** — `layrz` (default), `filledTonal`, `filled`, `outlined`, and `filledIcon`, each with a distinct visual treatment suited to different container contexts.
- **Responsive layout** — no fixed heights on text-bearing elements, supporting WCAG 1.4.4 (Text Scaling, AAA) — text scales with the system font size without causing layout issues.
- **Non-interactive** — alerts are read-only callouts; there are no dismiss buttons, action links, or interactive elements. A containing view manages the alert's lifecycle.
- **Geometry consistency** — per decision D15, only color and opacity change; size, padding, and radius remain constant across all states (though alerts have no interactive states, this principle applies to their static design).

---

## API Structure

### Core Constructor

```dart
class LayrzAlert extends StatelessWidget {
  /// The semantic type of the alert.
  ///
  /// Determines the default icon and colour. Defaults to [LayrzAlertType.info].
  /// If [type] is [LayrzAlertType.custom], the [color] and [icon] parameters
  /// control appearance; otherwise they are ignored.
  final LayrzAlertType type;

  /// The title text of the alert.
  ///
  /// Required. Displays as bold title text. Scales with system text scale factor.
  final String title;

  /// The description text of the alert.
  ///
  /// Required. Displays as body text. Limited to [maxLines] lines before ellipsis.
  /// Scales with system text scale factor.
  final String description;

  /// The maximum number of lines for [description] text.
  ///
  /// If the description exceeds this many lines, it is truncated with an ellipsis.
  /// Defaults to 3.
  final int maxLines;

  /// The visual style of the alert.
  ///
  /// Determines background, border, icon chip, and text colours.
  /// Defaults to [LayrzAlertStyle.layrz].
  final LayrzAlertStyle style;

  /// The custom colour of the alert, used only when [type] is [LayrzAlertType.custom].
  ///
  /// If [type] is not custom, this parameter is ignored.
  /// If null and [type] is custom, defaults to [LayrzTokens.colors.primary].
  final Color? color;

  /// The custom icon glyph, used only when [type] is [LayrzAlertType.custom].
  ///
  /// If [type] is not custom, this parameter is ignored.
  /// If null and [type] is custom, defaults to [LayrzIcons.solarOutlineInfoSquare].
  final IconData? icon;

  /// The size of the icon glyph.
  ///
  /// If null, defaults to [kLayrzAlertFilledIconSize] for [LayrzAlertStyle.filledIcon],
  /// or [kLayrzAlertIconSize] for all other styles.
  final double? iconSize;

  /// Creates a [LayrzAlert].
  const LayrzAlert({
    super.key,
    this.type = LayrzAlertType.info,
    required this.title,
    required this.description,
    this.maxLines = 3,
    this.style = LayrzAlertStyle.layrz,
    this.color,
    this.icon,
    this.iconSize,
  });
}
```

---

## LayrzAlertType

Semantic type classification that determines the alert's accent color and icon:

```dart
enum LayrzAlertType {
  /// Informational semantic type — use `tokens.colors.info` for neutral messages.
  ///
  /// Associated icon: [LayrzIcons.solarOutlineInfoSquare].
  info,

  /// Success semantic type — use `tokens.colors.success` for positive/affirmative messages.
  ///
  /// Associated icon: [LayrzIcons.solarOutlineCheckSquare].
  success,

  /// Warning semantic type — use `tokens.colors.warning` for cautionary messages.
  ///
  /// Associated icon: [LayrzIcons.solarOutlineDangerSquare].
  warning,

  /// Danger semantic type — use `tokens.colors.danger` for destructive/critical messages.
  ///
  /// Associated icon: [LayrzIcons.solarOutlineCloseSquare].
  danger,

  /// Contextual semantic type — use `tokens.colors.contextual` for context-dependent messages.
  ///
  /// Associated icon: [LayrzIcons.solarOutlineMenuDotsSquare].
  context,

  /// Custom type — use explicit `icon` and `color` values from the [LayrzAlert] constructor.
  ///
  /// The `color` and `icon` parameters are only honoured when `type == custom`.
  /// Defaults to `tokens.colors.primary` and [LayrzIcons.solarOutlineInfoSquare] if
  /// `color` and `icon` are null, respectively.
  custom,
}
```

| Type | Token Color | Icon | Use Case |
|---|---|---|---|
| **info** | `tokens.colors.info` (blue) | `solarOutlineInfoSquare` | Neutral, informational messages |
| **success** | `tokens.colors.success` (green) | `solarOutlineCheckSquare` | Confirmation, successful operations |
| **warning** | `tokens.colors.warning` (orange) | `solarOutlineDangerSquare` | Cautionary, attention-needed messages |
| **danger** | `tokens.colors.danger` (red) | `solarOutlineCloseSquare` | Critical, destructive, error messages |
| **context** | `tokens.colors.contextual` | `solarOutlineMenuDotsSquare` | Context-dependent, custom application logic |
| **custom** | Provided via `color` parameter | Provided via `icon` parameter | Any other semantic meaning |

---

## LayrzAlertStyle

Visual style classification that determines appearance:

```dart
enum LayrzAlertStyle {
  /// Default Layrz style with neutral surface, severity-tinted border, and tinted icon chip.
  layrz,

  /// Tonal fill style with muted semantic color and matching text.
  filledTonal,

  /// Solid fill style with semantic color and contrasting text.
  filled,

  /// Outlined style with semantic border and matching text.
  outlined,

  /// Split-panel style with semantic color on left, neutral surface on right.
  filledIcon,
}
```

### Style Rendering Guide

Each style resolves background, border, icon chip, title, and body colors independently. The table below shows how each style handles color rendering:

| Style | Background | Border | Icon Chip Background | Title Color | Body Color | Icon Color |
|---|---|---|---|---|---|---|
| **layrz** | `surface` | Tonal accent | Tonal accent | `fg1` | `fg2` | Accent |
| **filledTonal** | Tonal accent | None | None | Accent | Accent | Accent |
| **filled** | Solid accent | Solid accent | None | Contrast | Contrast | Contrast |
| **outlined** | Transparent | Accent | None | Accent | Accent | Accent |
| **filledIcon** | `surface` (right) | None | Solid accent (left) | `fg1` | `fg2` | Contrast |

**Tonal opacity:** The tonal accent is computed as `accent.withOpacityValue(tokens.colors.tonalOpacity)`.  
**Contrast color:** For solid-colored backgrounds, the text and icon use `contrastColor` to ensure readability (white or black depending on accent brightness).

### `.layrz` — The Flagship Style

The `.layrz` style is the default and most versatile. It was newly specified for layrz_ui and represents the design system's preferred alert appearance:

- **Background**: neutral surface (white in light mode), matching the container it sits within
- **Border**: tonal accent (semi-transparent severity color), providing semantic emphasis without overwhelming
- **Icon chip**: tonal accent with circular background, positioning the semantic icon as a visual anchor
- **Text**: neutral foreground colors (`fg1` for title, `fg2` for body), ensuring strong readability

This style works universally on neutral backgrounds and is the safe choice for inline alerts in forms, cards, and dialogs.

---

## Layout Variants

### Standard Layout (all styles except `filledIcon`)

A single-row container with:
- Left: circular icon chip (fixed size `kLayrzAlertIconBoxSize` = 34.0 logical pixels)
- Center: 12 logical pixels gap
- Right: text column with bold title and body description

```
┌────────────────────────────────────┐
│ ⊕ │  Title Bold              │
│   │  Description text...      │
└────────────────────────────────────┘
```

### Split-Panel Layout (`filledIcon`)

A row split into two panels:
- **Left panel**: solid accent background with a larger centered icon (`kLayrzAlertFilledIconSize` = 25.0 logical pixels)
- **Right panel**: neutral surface background with title and description

```
┌────────────┬────────────────────────┐
│  ⊕ accent  │ Title Bold             │
│  color     │ Description text...    │
└────────────┴────────────────────────┘
```

---

## Content Requirements

Both `title` and `description` are required. Providing neither or only one triggers a constructor assertion error.

- **`title`** (String, required): Bold, single-line header text. Displays in `tokens.typography.titleMedium` with `fontWeight.bold`.
- **`description`** (String, required): Body text. Displays in `tokens.typography.bodyMedium`. Limited to `maxLines` (default 3) before ellipsis truncation.

This strict 1:1 structure is a deliberate port of `ThemedAlert` — every alert has a title and body, preventing incomplete or ambiguous callouts.

---

## Sizing and Spacing

| Property | Value |
|---|---|
| **Container padding** | `tokens.spacing.sp16` (16 logical pixels all sides) |
| **Border radius** | `tokens.radius.r12` (12 logical pixels) |
| **Icon box size** (standard styles) | `kLayrzAlertIconBoxSize` = 34.0 logical pixels |
| **Icon glyph size** (standard styles) | `kLayrzAlertIconSize` = 22.0 logical pixels |
| **Icon glyph size** (`filledIcon` style) | `kLayrzAlertFilledIconSize` = 25.0 logical pixels |
| **Gap between icon and text** | `tokens.spacing.sp12` (12 logical pixels) |
| **Gap between title and description** | `tokens.spacing.sp4` (4 logical pixels) |
| **Max description lines** | `maxLines` parameter (default 3) |

**No fixed heights on text:** Title and description elements have no explicit height constraints, allowing them to scale with the system font size (WCAG 1.4.4, AAA).

---

## LayrzAlertIcon

A standalone circular icon chip widget that renders a semantic alert icon. It is NOT directly used by `LayrzAlert` — instead, `LayrzAlert` builds its own icon chips internally. This widget is provided as a reusable building block for other contexts.

### API

```dart
class LayrzAlertIcon extends StatelessWidget {
  /// The semantic type of the alert icon.
  ///
  /// Determines the default icon and colour if [icon] or [color] are not provided.
  /// Defaults to [LayrzAlertType.info].
  final LayrzAlertType type;

  /// The outer size of the icon chip container (width and height in logical pixels).
  ///
  /// Defaults to [kLayrzAlertIconWidgetSize].
  final double size;

  /// The size of the icon glyph inside the chip.
  ///
  /// Defaults to [kLayrzAlertIconWidgetIconSize].
  final double iconSize;

  /// Padding between the chip edge and the icon glyph.
  final EdgeInsetsGeometry? padding;

  /// The colour of the icon chip, used only when [type] is [LayrzAlertType.custom].
  ///
  /// If null and [type] is [LayrzAlertType.custom], defaults to
  /// [LayrzTokens.colors.primary]. Ignored for non-custom types.
  final Color? color;

  /// The icon glyph, used only when [type] is [LayrzAlertType.custom].
  ///
  /// If null and [type] is [LayrzAlertType.custom], defaults to
  /// [LayrzIcons.solarOutlineInfoSquare]. Ignored for non-custom types.
  final IconData? icon;

  /// Creates a [LayrzAlertIcon].
  const LayrzAlertIcon({
    super.key,
    this.type = LayrzAlertType.info,
    this.size = kLayrzAlertIconWidgetSize,
    this.iconSize = kLayrzAlertIconWidgetIconSize,
    this.padding,
    this.color,
    this.icon,
  });
}
```

**Standalone usage:**

```dart
// Info icon chip
LayrzAlertIcon(
  type: LayrzAlertType.info,
  size: 40,
  iconSize: 24,
)

// Custom icon chip
LayrzAlertIcon(
  type: LayrzAlertType.custom,
  color: Colors.purple,
  icon: LayrzIcons.solarOutlineHeartLinear,
)
```

---

## Material-Free Construction

`LayrzAlert` is built entirely without Material or Cupertino imports, using only `package:flutter/widgets.dart` primitives:

1. **Container** — background and border rendering
2. **Row** — horizontal layout for icon and text
3. **Column** — vertical layout for title and description
4. **Icon** — semantic icon rendering
5. **Text** — text rendering with styling
6. **ClipRRect** — corner radius clipping for `filledIcon` style
7. **IntrinsicHeight** — height matching between panels in `filledIcon` style

---

## Usage Examples

### Basic Info Alert

```dart
LayrzAlert(
  type: LayrzAlertType.info,
  title: 'Information',
  description: 'This is an informational message for the user.',
)
```

### Success Alert

```dart
LayrzAlert(
  type: LayrzAlertType.success,
  title: 'Operation Successful',
  description: 'Your changes have been saved.',
  style: LayrzAlertStyle.filledTonal,
)
```

### Warning Alert with Custom Max Lines

```dart
LayrzAlert(
  type: LayrzAlertType.warning,
  title: 'Warning',
  description: 'This action requires your confirmation. Please review carefully before proceeding.',
  maxLines: 4,
  style: LayrzAlertStyle.outlined,
)
```

### Danger (Error) Alert

```dart
LayrzAlert(
  type: LayrzAlertType.danger,
  title: 'Error',
  description: 'An unexpected error occurred. Please try again later.',
  style: LayrzAlertStyle.filled,
)
```

### Context (Custom Semantic) Alert

```dart
LayrzAlert(
  type: LayrzAlertType.context,
  title: 'Context-Dependent',
  description: 'This alert\'s meaning depends on the surrounding application state.',
  style: LayrzAlertStyle.filledIcon,
)
```

### Custom Type with Explicit Color and Icon

```dart
LayrzAlert(
  type: LayrzAlertType.custom,
  title: 'Custom Alert',
  description: 'Using a custom color and icon.',
  color: Colors.purple,
  icon: LayrzIcons.solarOutlineHeartLinear,
)
```

### Inside a Form or Container

```dart
Container(
  padding: EdgeInsets.all(16),
  child: Column(
    children: [
      LayrzAlert(
        type: LayrzAlertType.info,
        title: 'Form Instructions',
        description: 'Please fill in all required fields marked with an asterisk (*).',
      ),
      SizedBox(height: 24),
      // Form fields follow...
    ],
  ),
)
```

---

## Styling by Context

Choose the alert style based on the context where it appears:

| Context | Recommended Style | Rationale |
|---|---|---|
| **Inside a form on neutral background** | `.layrz` (default) | Tonal border and icon chip provide semantic emphasis without overwhelming |
| **Inside a card or elevated container** | `.filledTonal` or `.filledIcon` | Solid fill ensures the alert stands out against the container background |
| **Dismissible alert in a banner or overlay** | `.filled` | Solid color commands attention for critical messages |
| **Inline hint or secondary message** | `.outlined` | Minimal visual weight, suitable for supplementary information |
| **Split-screen or two-panel layout** | `.filledIcon` | Left panel with icon, right panel with text; strong visual separation |

---

## Dependencies

- **M1 Theme System** (`LayrzTheme`, `LayrzThemeData`, `LayrzTokens`) — colors, typography, spacing, radius, and border tokens
- **Flutter primitives** (`Container`, `Row`, `Column`, `Icon`, `Text`, `ClipRRect`) — from `package:flutter/widgets.dart`
- **layrz_icons** (^2.0.0) — icon constants (bare `IconData`, not wrapped)

---

## Accessibility

- **Non-interactive**: alerts are read-only callouts; there are no buttons, links, or tap targets.
- **Semantics**: wrapped in `Semantics(container: true, label: '<title>. <description>')`, making the full content available to screen readers.
- **Color not the sole cue**: the icon is a non-colour severity cue, satisfying WCAG 1.4.1 (Use of Color, A).
- **Text scaling**: no fixed heights on text elements support WCAG 1.4.4 (Text Scaling, AAA) — alerts remain usable at 2x system font size.
- **Contrast**: title and body text colors are resolved with sufficient contrast against their backgrounds per WCAG 1.4.3 (Contrast, AA).

---

**Last updated**: 2026-08-16  
**Related documents**: [`Milestone 2`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-2.md), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), [`Roadmap`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/roadmap.md)
