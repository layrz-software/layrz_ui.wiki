# LayrzButton

A Material-free button component supporting ten style variants, icon rendering, loading and cooldown states, and six semantic factories.

**Metadata**  
Mirrors: `ThemedButton` (layrz_theme)  
Phase: M2 (Core primitives)  
Domain: Buttons  
Primitive: Hand-rolled (no Material ButtonStyle, RawButton, or equivalent outside Material)  
**Status: Confirmed scope.**

---

## Overview

`LayrzButton` is the sole button primitive in layrz_ui. It is **not** an input component and does not participate in the input contract defined in [`Input Contract`](Input-Contract). It renders an interactive, semantically meaningful button with text, icon, or both.

### Design Principles

- **Simple label only**: `labelText` (String) only. A `label` Widget parameter is explicitly **not supported**.
- **Icon as first-class parameter**: Required for FAB variants; optional for regular button variants.
- **Ten style variants in five pairs**: each style has a standard and FAB variant.
- **Stateful affordances**: loading indicator and cooldown timer, both externally driven.
- **Semantic factories**: six pre-configured buttons for common actions (save, cancel, info, show, edit, delete).

---

## API Structure

### Core Constructor

```dart
class LayrzButton extends StatefulWidget {
  /// The human-readable label displayed on the button.
  ///
  /// This is the only label representation; a Widget label parameter is not supported.
  final String labelText;

  /// Icon displayed on the button (from layrz_icons 2.0.0).
  ///
  /// Type is `IconData` (bare constant, not wrapped).
  /// For FAB variants, this icon is the only visible element.
  /// For regular variants, the icon appears to the left of the text.
  /// Optional for all styles.
  final IconData? icon;

  /// Callback invoked when the button is tapped.
  ///
  /// When null, the button is disabled (unresponsive to taps).
  /// Also respects the [isDisabled] flag — either signals disable.
  final VoidCallback? onTap;

  /// Whether the button is disabled.
  ///
  /// When true, the button does not respond to taps, regardless of [onTap].
  /// Either [onTap] being null OR [isDisabled] being true disables the button.
  final bool isDisabled;

  /// Externally-owned loading state.
  ///
  /// A `ValueListenable<bool>` that the caller owns and updates.
  /// When the listenable's value is true:
  /// - A single indeterminate progress bar/spinner is shown
  /// - The button is disabled (interaction blocked)
  /// - No countdown is displayed
  /// Nullable for callers that do not need loading state.
  final ValueListenable<bool>? isLoading;

  /// Externally-owned cooldown state.
  ///
  /// A `ValueListenable<bool>` that the caller owns and updates.
  /// When the listenable's value is true:
  /// - A single indeterminate progress bar/spinner is shown (with different tint than loading)
  /// - The button is disabled (interaction blocked)
  /// - No countdown timer or remaining duration is displayed
  /// - The caller is responsible for deciding when the cooldown ends and setting this to false
  /// Nullable for callers that do not need cooldown state.
  final ValueListenable<bool>? isCooldown;

  /// Visual style of the button.
  ///
  /// One of ten variants: filled, filledFab, filledTonal, filledTonalFab,
  /// elevated, elevatedFab, outlined, outlinedFab, outlinedTonal, outlinedTonalFab.
  /// Determines appearance and interaction affordances.
  final LayrzButtonStyle style;

  /// Custom color override (typically a semantic color).
  ///
  /// If not supplied, color is determined by the theme and button style.
  /// Usually `tokens.colors.primary` (default accent).
  final Color? color;

  /// Tooltip text displayed on hover or long-press.
  ///
  /// Only shown if [tooltipEnabled] is true. Requires Overlay ancestor
  /// (provided by LayrzApp via WidgetsApp).
  final String? hintText;

  /// Whether tooltips are enabled.
  ///
  /// Defaults to true. If false, [hintText] is ignored.
  final bool tooltipEnabled;

  /// Custom width override in logical pixels.
  ///
  /// If null, width is calculated from content (labelText and icon).
  final double? width;

  /// Button height in logical pixels.
  ///
  /// Defaults to 40.
  final double height;

  /// Icon size in logical pixels.
  ///
  /// Defaults to 22.
  final double iconSize;

  /// Spacing between icon and text in logical pixels.
  ///
  /// Defaults to 8. Only relevant when both icon and text are present.
  final double iconSeparatorSize;

  /// Font size of the label text in logical pixels.
  ///
  /// Defaults to 14.
  final double fontSize;

  LayrzButton({
    required this.labelText,
    required this.style,
    this.icon,
    this.onTap,
    this.isDisabled = false,
    this.isLoading,
    this.isCooldown,
    this.color,
    this.hintText,
    this.tooltipEnabled = true,
    this.width,
    this.height = 40,
    this.iconSize = 22,
    this.iconSeparatorSize = 8,
    this.fontSize = 14,
  });

  // Semantic factories omitted below for brevity
}
```

### Semantic Factories

Six named constructors provide pre-configured buttons for common actions. Each factory supplies an appropriate icon from `layrz_icons` (2.0.0), applies a semantic color, and renders as either a regular or FAB style based on the `isMobile` parameter.

| Factory | Icon | Semantic Color | Regular Style | FAB Style |
|---|---|---|---|---|
| `.save()` | `solarOutlineInboxIn` | `success` (green) | `filledTonal` | `filledTonalFab` |
| `.cancel()` | `solarOutlineCloseSquare` | `danger` (red) | `outlined` | `outlinedFab` |
| `.info()` | `solarOutlineInfoSquare` | `info` (blue) | `filledTonal` | `filledTonalFab` |
| `.show()` | `solarOutlineEyeScan` | `info` (blue) | `filledTonal` | `filledTonalFab` |
| `.edit()` | `solarOutlinePenNewSquare` | `warning` (orange) | `outlined` | `outlinedFab` |
| `.delete()` | `solarOutlineTrashBinMinimalisticN2` | `danger` (red) | `filledTonal` | `filledTonalFab` |

```dart
factory LayrzButton.save({
  required VoidCallback onTap,
  required String labelText,
  ValueListenable<bool>? isLoading,
  ValueListenable<bool>? isCooldown,
  bool isDisabled = false,
  bool isMobile = false,
}) → LayrzButton

factory LayrzButton.cancel({
  required VoidCallback onTap,
  required String labelText,
  ValueListenable<bool>? isLoading,
  ValueListenable<bool>? isCooldown,
  bool isDisabled = false,
  bool isMobile = false,
}) → LayrzButton

factory LayrzButton.info({
  required VoidCallback onTap,
  required String labelText,
  ValueListenable<bool>? isLoading,
  ValueListenable<bool>? isCooldown,
  bool isDisabled = false,
  bool isMobile = false,
}) → LayrzButton

factory LayrzButton.show({
  required VoidCallback onTap,
  required String labelText,
  ValueListenable<bool>? isLoading,
  ValueListenable<bool>? isCooldown,
  bool isDisabled = false,
  bool isMobile = false,
}) → LayrzButton

factory LayrzButton.edit({
  required VoidCallback onTap,
  required String labelText,
  ValueListenable<bool>? isLoading,
  ValueListenable<bool>? isCooldown,
  bool isDisabled = false,
  bool isMobile = false,
}) → LayrzButton

factory LayrzButton.delete({
  required VoidCallback onTap,
  required String labelText,
  ValueListenable<bool>? isLoading,
  ValueListenable<bool>? isCooldown,
  bool isDisabled = false,
  bool isMobile = false,
}) → LayrzButton
```

When `isMobile = true`, the factory renders as a FAB style; otherwise it renders as the regular style listed above.

---

## Variants

Ten style variants organize into five pairs. The legacy `.text` and `.fab` fully-transparent styles from `ThemedButton` are **not** ported to layrz_ui. As a result, `.cancel` semantic factory maps to `.outlined` / `.outlinedFab` instead of a transparent style.

| Pair | Regular Style | FAB Style | Appearance |
|---|---|---|---|
| 1 | `.filled` | `.filledFab` | Solid background, no shadow |
| 2 | `.filledTonal` | `.filledTonalFab` | Semi-transparent background (20% opacity on semantic color) |
| 3 | `.elevated` | `.elevatedFab` | Solid background with drop shadow |
| 4 | `.outlined` | `.outlinedFab` | Transparent background with border (constant border width per style) |
| 5 | `.outlinedTonal` | `.outlinedTonalFab` | Transparent background with semi-transparent border (constant border width per style) |

### FAB Rendering

FAB variants (suffixed with `Fab`):
- Render icon-only (no label text).
- `labelText` supplies the tooltip and accessible name (shown via `RawTooltip` if `tooltipEnabled = true`).
- Typically 40 × 40 logical pixels (or configured via `width` and `height`).
- Used for floating action buttons and icon-only toolbar buttons.

---

## Loading and Cooldown States

Both states are externally driven via `ValueListenable<bool>`. The button **does not manage timers or durations** — the caller owns the state object and decides when the state should change.

### Loading State

```dart
final isLoading = ValueNotifier<bool>(false);

LayrzButton(
  labelText: 'Save',
  isLoading: isLoading,  // Button listens to this listenable
  onTap: _save,
)

// Caller manages the state:
void _save() async {
  isLoading.value = true;
  await _performSaveAsync();
  isLoading.value = false;
}
```

When `isLoading` listenable's value is true:
- A single indeterminate progress bar or spinner is shown.
- The button is disabled (interaction blocked).
- No countdown or remaining duration is displayed.
- The caller is responsible for setting the listenable to false when the operation completes.

### Cooldown State

```dart
final isCooldown = ValueNotifier<bool>(false);

LayrzButton(
  labelText: 'Submit',
  isCooldown: isCooldown,  // Button listens to this listenable
  onTap: _submit,
)

// Caller manages both state and duration:
void _submit() async {
  isCooldown.value = true;
  
  // Caller decides the cooldown duration and when it ends
  await Future.delayed(Duration(seconds: 5));
  
  isCooldown.value = false;
}
```

When `isCooldown` listenable's value is true:
- A single indeterminate progress bar or spinner is shown (with different tint than loading).
- The button is disabled (interaction blocked).
- **No countdown timer or remaining duration is displayed** — the caller manages the timer externally.
- The caller is responsible for deciding when the cooldown ends and setting the listenable to false.

**Key differences from `ThemedButton`**:
- `isLoading` and `isCooldown` are `ValueListenable<bool>?`, not simple `bool` parameters.
- There is **no** `cooldownDuration`, `showCooldownRemainingDuration`, or `onCooldownFinish` callback.
- The caller owns the state object and the timer logic entirely.
- Both states share a single indeterminate progress indicator, differing only in tint/colour.

---

## Interaction States

The button responds to user interaction (hover, press, focus, disabled) with visual affordances. Per [decision D15](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), interaction states vary only:

- **Colour** (background and text)
- **Border colour**
- **Shadow** (elevation)
- **Opacity**
- **Cursor** (hover → hand, disabled → not-allowed)

They do **not** vary:

- **Geometry** (width, height, padding, margin) — computed once, outside state resolution
- **Border width** — constant per style, varies only in colour

This prevents reflow and visual flicker during state transitions.

---

## Material-Free Construction

LayrzButton is built entirely without Material or Cupertino imports, using only `package:flutter/widgets.dart` primitives:

1. **Semantics** — accessibility annotations
2. **RawTooltip** (Flutter 3.47, package:flutter/widgets.dart) — for `hintText` tooltips
3. **FocusableActionDetector** — focus handling and keyboard navigation
4. **MouseRegion** — cursor and hover detection
5. **GestureDetector** — tap and gesture handling
6. **AnimatedContainer** — smooth state transitions (colour, shadow, opacity, border)

This layer stack ensures the button can cross `Overlay` boundaries and route transitions while maintaining theme context via `LayrzTheme.wrap()` (M1 InheritedTheme fix).

## RawTooltip Caveat

The button uses `RawTooltip` to display `hintText`. `RawTooltip` requires an `Overlay` ancestor, which is provided automatically by `LayrzApp` (via `WidgetsApp`). If LayrzButton is used outside LayrzApp's widget tree, tooltips will fail at runtime. This is temporary until `LayrzTooltip` lands in M2.3.

## Dependencies

- **M1 Theme System** (`LayrzTheme`, `LayrzThemeData`) — colors, text styles, and theme tokens
- **M1 State resolution** (`WidgetState`, `WidgetStateProperty`) — for interaction state handling
- **Flutter 3.47** — `RawTooltip` and `@Preview` API
- **layrz_icons** (^2.0.0) — icon constants (bare `IconData`, not wrapped)

---

---

## Usage Examples

### Basic Button

```dart
LayrzButton(
  labelText: 'Save',
  style: LayrzButtonStyle.filledTonal,
  onTap: () => _save(),
)
```

### Floating Action Button (FAB)

```dart
LayrzButton(
  labelText: 'Add Item',
  icon: LayrzIcons.solarOutlinePlus,  // Icon from layrz_icons 2.0.0
  style: LayrzButtonStyle.filledFab,
  onTap: () => _addItem(),
)
```

### Semantic Factory

```dart
LayrzButton.save(
  labelText: 'Save',
  onTap: () => _save(),
  isMobile: isCompactLayout,  // Renders as FAB if true
)
```

### With Loading State

```dart
final isLoading = ValueNotifier<bool>(false);

LayrzButton(
  labelText: 'Submit',
  style: LayrzButtonStyle.filled,
  onTap: () => _submit(),
  isLoading: isLoading,
)

void _submit() async {
  isLoading.value = true;
  try {
    await _performAction();
  } finally {
    isLoading.value = false;
  }
}
```

### With Cooldown State

```dart
final isCooldown = ValueNotifier<bool>(false);

LayrzButton(
  labelText: 'Send',
  style: LayrzButtonStyle.elevated,
  onTap: () => _send(),
  isCooldown: isCooldown,
)

void _send() async {
  isCooldown.value = true;
  await Future.delayed(Duration(seconds: 10));
  isCooldown.value = false;
}
```

### With Tooltip

```dart
LayrzButton(
  labelText: 'Copy',
  icon: LayrzIcons.solarOutlineCopy,
  style: LayrzButtonStyle.outlined,
  hintText: 'Copy to clipboard',
  tooltipEnabled: true,
  onTap: () => _copy(),
)
```

---

**Last updated**: 2026-08-15  
**Related documents**: [`Milestone 2`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-2.md), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D7, D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), [`Roadmap`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/roadmap.md)
