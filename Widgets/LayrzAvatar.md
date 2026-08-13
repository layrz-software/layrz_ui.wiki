# LayrzAvatar

A display component that renders a circular avatar in one of several modes: image (URL or base64), icon, emoji, or initials generated from a name. **Specification status: derived from `ThemedAvatar` in layrz_theme, not yet confirmed by the team.** The actual implementation details recorded below come from layrz_theme source; team confirmation is pending.

**Metadata**  
Status: Derived (from layrz_theme; awaiting team confirmation)  
Phase: M2 (Core primitives)  
Domain: Display  
Primitive: Hand-rolled (no Material `CircleAvatar` or equivalents outside widgets)  
Source reference: `ThemedAvatar` in layrz_theme helpers  

---

## Overview

`LayrzAvatar` renders a circular avatar container with elevation and optional tap/long-press/secondary-tap interaction. It is a **display component only**; input-side avatar selection is handled by [LayrzAvatarInput](LayrzAvatarInput) and [LayrzDynamicAvatarInput](LayrzDynamicAvatarInput), which may choose to render this component as a prefix affordance.

### Display Priority

The component resolves what to display using a strict fallback order:

1. **Dynamic avatar** (`dynamicAvatar` parameter) — if supplied, use it and ignore all other sources.
2. **Image URL or base64** (`avatarText` parameter) — if a non-empty string, render as an image.
3. **Icon** (`icon` parameter) — if supplied, render this icon at computed size.
4. **Initials from name** (default) — if no image, icon, or dynamic avatar is provided, generate a 2-character string from the `nameText` parameter.

### Avatar Types (Dynamic Avatar)

When `dynamicAvatar` is supplied, it is an `Avatar` object with a `type` field that determines rendering:

- **`.emoji`** — Render the avatar's emoji field, or fall back to initials from `nameText`. Default background is white; text color is derived from theme.
- **`.icon`** — Render the avatar's icon field (must be an `IconData`). Color is theme-driven.
- **`.base64`** — Render the avatar's base64-encoded image data as an image.
- **`.url`** — Render the avatar's URL as an image (background colour transparent to allow image to show through).
- **Default (none)** — Render initials from `nameText`.

### Initials Generation

The `_cleanName` algorithm:
- Strips all non-alphanumeric characters from the input name.
- If the result is empty, returns `"NA"`.
- If the result is a single character, returns it in lowercase.
- If two or more characters, returns the first two in uppercase.

**Open Question**: Is initials generation locale-sensitive? (e.g., non-Latin scripts, combining characters)

---

## API Structure (from layrz_theme Source)

### Core Constructor

```dart
// Design sketch — illustrative only, based on ThemedAvatar
class LayrzAvatar extends StatelessWidget {
  /// A dynamic avatar object containing type, image data, icon, or emoji.
  ///
  /// If supplied, this takes precedence over all other avatar sources.
  /// See Overview section for Avatar type resolution.
  final Avatar? dynamicAvatar;

  /// Avatar image as a URL string or base64-encoded data.
  ///
  /// Ignored if [dynamicAvatar] is supplied.
  /// If non-empty, rendered as an image inside the circular container.
  /// Empty strings are treated as "no image".
  final String? avatarText;

  /// Icon displayed inside the avatar.
  ///
  /// Ignored if [dynamicAvatar] or [avatarText] is supplied.
  /// If null, falls back to initials from [nameText].
  final IconData? icon;

  /// User name, used to generate a two-character initials fallback.
  ///
  /// When no image, icon, or dynamic avatar is present, this is cleaned
  /// (non-alphanumeric characters removed) and condensed to up to 2 characters.
  /// If the name is empty or contains no alphanumerics, displays "NA".
  final String? nameText;

  /// Width and height of the avatar container in logical pixels.
  ///
  /// Defaults to 30.
  final double size;

  /// Border radius applied to the circular container.
  ///
  /// Defaults to 10. A value of 0 produces a square; half of [size] produces
  /// a perfect circle. The actual shape is circular regardless; radius controls
  /// the rounding.
  final double radius;

  /// Fill colour of the avatar background.
  ///
  /// If not supplied, defaults to the theme's primary colour.
  /// For `.emoji` type avatars, the default is white (not theme-dependent).
  /// For `.base64` and `.url` image types, the default is transparent.
  /// Only applies when not rendering an image (to avoid obscuring the image).
  final Color? color;

  /// Elevation applied to the avatar, resolved from the shadow token layer.
  ///
  /// Defaults to 1.
  /// Must be between 0 and 5 (inclusive).
  /// Controls drop shadow depth.
  final double elevation;

  /// Shadow colour used in the drop shadow.
  ///
  /// If not supplied, defaults to black with 20% opacity.
  final Color? shadowColor;

  /// Whether to reverse the shadow direction.
  ///
  /// Defaults to false. When true, shadow is rendered in the opposite direction
  /// (used for inset or lifted effects).
  final bool reverse;

  /// Callback invoked when the avatar is tapped.
  ///
  /// If null, tap interaction is disabled.
  /// Tap affordance (e.g., InkWell ripple) is only visible when not rendering an image.
  final VoidCallback? onTap;

  /// Callback invoked on long-press.
  ///
  /// If null, long-press is not recognized.
  /// Tap affordance is only visible when not rendering an image.
  final VoidCallback? onLongPress;

  /// Callback invoked on secondary (right-click) tap.
  ///
  /// If null, secondary tap is not recognized.
  /// Tap affordance is only visible when not rendering an image.
  final VoidCallback? onSecondaryTap;

  /// Size of the icon when [icon] is rendered.
  ///
  /// If not supplied, defaults to 70% of [size].
  /// If explicitly set, this value overrides the default calculation.
  final double? iconSize;

  // Constructor omitted for brevity
}
```

### Constructor Assertions

- `elevation` must be between 0 and 5 (inclusive).
- `radius` must be >= 0.

---

## Image Loading and Caching

**Open Question**: layrz_theme's `ThemedAvatar` uses `ThemedImage` internally to render image content. Will a `LayrzImage` counterpart exist in layrz_ui? If so, does it share the same image-loading and caching layer? This may affect how image URLs and base64 data are resolved and cached.

---

## Relationship to Input Components

- **[LayrzAvatarInput](LayrzAvatarInput)** — Input-side component for selecting an avatar from a system image picker.
- **[LayrzDynamicAvatarInput](LayrzDynamicAvatarInput)** — Input-side component for selecting an avatar from multiple sources (URL, base64, icon, emoji). May render `LayrzAvatar` as a prefix affordance to display the current selection.

---

## Open Questions

- **Fallback order confirmation**: Is the priority (dynamicAvatar → image string → icon → initials) correct and final?
- **Initials locale sensitivity**: Does initials generation need to handle combining characters, diacritics, or non-Latin scripts?
- **Image loading**: How are image URLs resolved and cached? Does a `LayrzImage` component exist, and does it share caching with other display components?
- **Sizing semantics**: Should `size` be fixed, or should the component support a free width/height? (Currently fixed to width × height = size × size.)
- **Shape options**: Beyond circular, should there be shape variants (square, rounded square)?
- **Material interaction**: Currently uses Material `InkWell` for tap feedback. Will layrz_ui replace this with hand-rolled `WidgetState` handling to avoid Material imports?
- **Tap affordance when image is shown**: When rendering an image, tap feedback is currently hidden. Should taps still be interactive (e.g., with a transparent overlay affordance)?

---

## Dependencies

- **Avatar model** (from layrz_models or equivalent) — defines the `Avatar` type and its enum cases (`.emoji`, `.icon`, `.base64`, `.url`).
- **Image loading layer** (TBD) — may be `LayrzImage` if ported to layrz_ui.
- **Theme system** (`LayrzTheme`, `LayrzThemeData`) — for default colors and text styles.
- **Elevation and shadow tokens** — for elevation resolution (likely M1 system).

---

**Last updated**: 2026-08-13  
**Related documents**: [LayrzAvatarInput](LayrzAvatarInput), [LayrzDynamicAvatarInput](LayrzDynamicAvatarInput), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md)
