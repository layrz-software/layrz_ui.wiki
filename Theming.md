# Theming

The layrz_ui theme system provides semantic access to all design tokens — colors, typography, spacing, shadows, borders, and motion. This page explains how the theme is structured and how to use it in widgets.

---

## Overview

The theme system consists of three layers:

1. **`LayrzTheme`** — the `InheritedTheme` widget that propagates theme data down the widget tree
2. **`LayrzThemeData`** — an immutable container holding all tokens and icon theme settings
3. **`LayrzTokens`** — the complete set of design values (colors, spacing, radius, shadows, etc.)

Every layrz_ui app installs a `LayrzTheme` via `LayrzApp`. Once installed, widgets access the theme via `BuildContext.theme`, `BuildContext.tokens`, or `BuildContext.tokenizer`.

---

## LayrzTheme: Inheritance and Overlays

`LayrzTheme` extends `InheritedTheme` (not plain `InheritedWidget`) for a specific reason: **to survive route and overlay boundaries**.

### Why InheritedTheme?

When Flutter crosses an overlay boundary (dialogs, tooltips, dropdowns, menus) or a route boundary, it creates a new widget tree context. Without special handling, an `InheritedWidget` would be lost, and `LayrzTheme.of(context)` would fail inside dialogs.

`InheritedTheme` implements a `wrap()` method that re-installs the theme below the boundary. This means:

```dart
showDialog(
  context: context,
  builder: (dialogContext) {
    // LayrzTheme is accessible here, even though it's in an overlay
    final theme = LayrzTheme.of(dialogContext);
    return MyDialog();
  },
);
```

This works because `LayrzApp` wraps the app's root, and `InheritedTheme` ensures the theme survives every route and overlay.

### Accessing the Theme

Two static methods provide access:

```dart
// Throws if no LayrzTheme is found
final theme = LayrzTheme.of(context);

// Returns null if no LayrzTheme is found
final theme = LayrzTheme.maybeOf(context);
```

---

## LayrzThemeData: The Container

`LayrzThemeData` is an immutable holder of all design values. It is typically not used directly — widgets use the convenience extensions on `BuildContext` instead.

### Structure

```dart
@immutable
class LayrzThemeData {
  /// All color, typography, spacing, radius, shadow, border, and motion tokens.
  final LayrzTokens tokens;

  /// Icon theme (color, size) applied at the root.
  final IconThemeData iconTheme;

  // Delegating getters:
  Color get primaryColor => tokens.colors.primary;
  Color get backgroundColor => tokens.colors.sf1;
  Color get surfaceColor => tokens.colors.sf1;
  TextStyle get textStyle => tokens.typography.body;
  // ... and more
}
```

### Creating a Theme

Use the factory constructor:

```dart
LayrzThemeData.light({
  Color primaryColor = kLightPrimaryColor,
  LayrzFont titleFont = kLayrzFont,
  LayrzFont bodyFont = kLayrzFont,
  LayrzFontHandler? fontHandler,
})
```

This wires all derived tokens consistently:
- Color tokens are created first
- Spacing and radius are independent
- Shadow tokens are seeded with the surface color and base radius
- Typography is seeded with the text color and font specifications
- Motion tokens are independent

### Customizing the Theme

```dart
// Create a light theme with a custom primary color
final theme = LayrzThemeData.light(
  primaryColor: const Color(0xFF0077BE), // Custom brand blue
);

// Or modify an existing theme
final customTheme = theme.copyWith(
  tokens: theme.tokens.copyWith(
    colors: theme.tokens.colors.copyWith(
      primary: const Color(0xFF0077BE),
    ),
  ),
);
```

### Customizing the Selection Color

Text selection (`EditableText`/`SelectableRegion`) and the [find-in-page](Widgets/LayrzFindInPageHost) highlight both derive from the same `LayrzColorTokens.selectionColor` swatch, so overriding it changes both consumers together:

```dart
final theme = LayrzThemeData.light(
  // Overrides tokens.colors.selectionColor and re-derives the selection/cursor
  // defaults that depend on it.
  selectionColor: const Color(0xFF7E57C2).withValues(alpha: 0.2),
  cursorColor: const Color(0xFF7E57C2),
);
```

`LayrzThemeData.selectionColor` and `LayrzThemeData.cursorColor` are the two first-class fields `LayrzApp` installs as the app-wide `DefaultSelectionStyle` — `selectionColor` paints behind selected text (and defaults to `tokens.colors.selectionColor.shade500` tinted by `tokens.colors.tonalOpacity`, so selected text stays legible underneath it), while `cursorColor` paints the blinking caret (defaulting to `tokens.colors.primary.shade500`). Overriding the token swatch itself, instead — via `tokens.colors.copyWith(selectionColor: ...)` — additionally changes the find-in-page highlight's tint, since both derive from the same swatch's `shade500`/`shade100`.

---

## LayrzTokens: The Complete Token Set

`LayrzTokens` is the aggregate of all semantic design values:

| Member | Type | Contents |
|--------|------|----------|
| `colors` | `LayrzColorTokens` | Brand, surface, foreground, semantic, and structural colors |
| `typography` | `LayrzTextTheme` | Five text styles (display, headline, title, body, label) |
| `spacing` | `LayrzSpacingTokens` | Five semantic levels (sp1–sp5: 4, 8, 16, 24, 32 logical pixels) plus derived `pdN`/`mgN` getters |
| `radius` | `LayrzRadiusTokens` | Five semantic levels (r1–r5: 4, 8, 16, 24, 32 logical pixels) plus `full` (999, pill), derived `brN` getters, and `innerRadius()` |
| `shadow` | `LayrzShadowTokens` | Elevation levels 0–5 with computed blur and opacity |
| `border` | `LayrzBorderTokens` | Stroke widths and pre-built border sides |
| `motion` | `LayrzMotionTokens` | Durations and easing curves for animations |

Access these directly:

```dart
final colors = context.tokens.colors;
final spacing = context.tokens.spacing;
final textStyle = context.tokens.typography.body;
final shadow = context.tokens.shadow.elevation2;
```

---

## Using the Theme in Widgets

### Pattern 1: Via BuildContext Extensions (Recommended)

The cleanest pattern uses extension methods on `BuildContext`:

```dart
class MyCard extends StatelessWidget {
  const MyCard({super.key});

  @override
  Widget build(BuildContext context) {
    return Container(
      decoration: BoxDecoration(
        color: context.theme.surfaceColor,
        borderRadius: BorderRadius.circular(context.theme.borderRadius),
        boxShadow: context.tokens.shadow.elevation1,
      ),
      padding: context.tokens.spacing.pd3,  // sp3 = 16 logical pixels
      child: Text(
        'Card content',
        style: context.theme.textStyle,
      ),
    );
  }
}
```

### Pattern 2: Direct Access

You can also access the theme directly if you prefer:

```dart
final theme = LayrzTheme.of(context);
final primaryColor = theme.primaryColor;
```

### Pattern 3: The Tokenizer Facade

For common values, the tokenizer provides flat shortcuts:

```dart
final primary = context.tokenizer.primary;
final spacing = context.tokenizer.spacing; // 8.0 (base unit)
final allSpacing = context.tokenizer.spacingTokens; // Full set
```

See [`LayrzTokenizer`](LayrzTokenizer) for all available shortcuts.

---

## Delegating Getters: Backwards Compatibility

`LayrzThemeData` provides delegating getters for the most-used values, maintained for backwards compatibility with layrz_theme:

| Getter | Returns | Equivalent |
|--------|---------|------------|
| `primaryColor` | `Color` | `tokens.colors.primary` |
| `backgroundColor` | `Color` | `tokens.colors.sf1` |
| `surfaceColor` | `Color` | `tokens.colors.sf1` |
| `textColor` | `Color` | `tokens.colors.fg1` |
| `hintColor` | `Color` | `tokens.colors.fg3` |
| `borderColor` | `Color` | `tokens.colors.divider` |
| `dangerColor` | `Color` | `tokens.colors.danger` |
| `successColor` | `Color` | `tokens.colors.success` |
| `warningColor` | `Color` | `tokens.colors.warning` |
| `textTheme` | `LayrzTextTheme` | `tokens.typography` |
| `textStyle` | `TextStyle` | `tokens.typography.body` |
| `borderRadius` | `double` | `tokens.radius.r2` (8.0 pixels) — deprecated getter; use `tokens.radius.br2` for `BorderRadius` directly |
| `iconTheme` | `IconThemeData` | The icon theme (color, size) |

New code should access `tokens` directly. These getters exist to prevent breaking existing call sites.

---

## Icons

Every layrz_ui app installs an `IconTheme` via `LayrzApp`. The default icon theme uses:
- **Color**: `tokens.colors.fg1` (primary text color)
- **Size**: 24 logical pixels

Icons render in this color and size unless overridden:

```dart
Icon(Icons.star) // Renders at 24px in fg1 color (dark navy text)
Icon(Icons.star, size: 32, color: context.theme.primaryColor) // Override
```

---

## Text Styling

The theme provides five core text styles via `tokens.typography`. Each style serves a specific purpose and does not offer size variants — developers needing a variant use `copyWith(fontSize:)` to be explicit:

| Style | Size | Weight | Use Case |
|-------|------|--------|----------|
| `display` | 30px | w700 | Hero text and splash screens |
| `headline` | 24px | w600 | Page-level headings |
| `title` | 18px | w600 | Dialog and card titles |
| `body` | 14px | w400 | Body text and reading passages |
| `label` | 12px | w400 | Labels, buttons, tooltips, badges |

```dart
Text(
  'Section Heading',
  style: context.tokens.typography.headline,
)
```

---

## Advanced: Customizing Tokens at Runtime

To change the theme at runtime, rebuild `LayrzApp` with a new `theme`:

```dart
class MyApp extends StatefulWidget {
  const MyApp({super.key});

  @override
  State<MyApp> createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  Color _brandColor = kLightPrimaryColor;

  void _changeBrandColor(Color newColor) {
    setState(() {
      _brandColor = newColor;
    });
  }

  @override
  Widget build(BuildContext context) {
    return LayrzApp(
      title: 'My App',
      theme: LayrzThemeData.light(primaryColor: _brandColor),
      home: HomePage(onChangeColor: _changeBrandColor),
    );
  }
}
```

When you call `setState`, `LayrzApp` rebuilds with the new theme, and all descendants receive the updated tokens.

---

## Dark Mode (Beta)

layrz_ui ships a **beta** dark mode. It is wired end-to-end — a dark token set, a dark theme factory, and a `LayrzApp` switch to move between them — but it is not yet the production-signed-off posture that light mode is. A handful of components still hardcode light-only colors (see [Beta Limitations](#beta-limitations) below), and high-contrast mode remains deferred. See [D78](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) for the full scope of what shipped and what didn't.

### Creating a Dark Theme

`LayrzThemeData.dark()` mirrors `LayrzThemeData.light()` exactly, but builds its tokens from `LayrzTokens.dark()` and sets `brightness` to `Brightness.dark`. Its default primary color is the Layrz brand orange, `kDarkPrimaryColor` (`#FF9800`):

```dart
// The default dark theme
final darkTheme = LayrzThemeData.dark();

// With a custom primary color
final darkTheme = LayrzThemeData.dark(
  primaryColor: const Color(0xFF7E57C2),
);
```

`LayrzThemeData.dark()` accepts the same parameters as `.light()` — `primaryColor`, `font`, `breakpointTokens`, `extensions`, `selectionColor`, `cursorColor` — with the same defaulting rules, just seeded from the dark color set instead.

### Enabling Dark Mode in LayrzApp

`LayrzApp` and `LayrzApp.router` both take a `darkTheme` and a `themeMode`:

```dart
LayrzApp(
  title: 'My App',
  theme: LayrzThemeData.light(),
  darkTheme: LayrzThemeData.dark(),
  themeMode: LayrzThemeMode.system, // light | dark | system
  home: const HomePage(),
)
```

`themeMode` is a `LayrzThemeMode` with three values:
- `LayrzThemeMode.light` — always use `theme`
- `LayrzThemeMode.dark` — always use `darkTheme`
- `LayrzThemeMode.system` (default) — follows `MediaQuery.platformBrightness`, switching automatically when the OS-level light/dark setting changes

If `darkTheme` is omitted, `LayrzApp` falls back to `LayrzThemeData.dark()` whenever `themeMode` resolves to dark, so passing just `themeMode: LayrzThemeMode.dark` is enough to see the default dark palette without constructing one yourself.

### Detecting the Active Brightness

Use `context.isDark` to branch on whichever theme is currently active:

```dart
final isDark = context.isDark;

return Container(
  color: isDark ? context.tokens.colors.sf2 : context.tokens.colors.sf1,
);
```

`context.isDark` is **brightness-based** — it reads `LayrzTheme.of(context).brightness == Brightness.dark`. This is a completely different axis from `context.isCompact`, which is **width-based** (viewport < 960px). The two must never be substituted for each other: a narrow window in light mode is compact but not dark, and a wide window in dark mode is dark but not compact.

`LayrzThemeData.brightness` is the underlying field both `context.isDark` and the app's internal light/dark resolution read from — access it directly (`context.theme.brightness`) when you need the raw `Brightness` value rather than a boolean.

### Beta Limitations

Dark mode is usable today, but the following are known, deliberate gaps — not silent bugs — tracked against a real-device visual pass before dark mode is called production-ready:

- A handful of components still hardcode light-mode colors and have not yet been audited for dark: the avatar's background fill, the snackbar module, the AI marker, the skeleton loading fill, and the day/month picker range-hover lerps (which assume a light ground).
- The color-wheel picker's chrome is also still light-only.
- The code module (`lib/src/code/`) is **intentionally** always-dark by design, independent of this theme system — it is out of scope for this initiative, not an oversight.
- Semantic swatches (`danger`, `success`, `warning`, `info`, `contextual`, `selectionColor`) are shared unchanged between light and dark for the beta; a dark-tuned semantic palette is future work.
- High-contrast mode remains deferred, unaffected by this beta.

---

## Related Decisions

- **[D7: Light Mode First, Dark Mode Dropped for Now](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)** — The original light-only decision, including its 2026-09-09 update recording that its Review Trigger fired and the multi-mode initiative was formally undertaken.
- **[D78: Dark Mode (Beta)](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)** — What shipped: the dark token set, the `LayrzThemeData.dark()`/`LayrzApp` API, the `#FF9800` dark primary, and the beta limitations listed above.

---

**Last updated**: 2026-09-09  
**Related pages**: [`Design-Tokens`](Design-Tokens), [`LayrzTokenizer`](LayrzTokenizer), [`LayrzApp`](LayrzApp), [`Getting-Started`](Getting-Started), [`LayrzFindInPageHost`](Widgets/LayrzFindInPageHost)
