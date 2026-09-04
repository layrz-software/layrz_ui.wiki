# LayrzSwitchInput

A Material-free, accessible boolean toggle rendered as a horizontal pill-shaped track with a
sliding thumb.

**Metadata**  
Mirrors: `ThemedCheckboxInput` (`.asSwitch` style) from layrz_theme, shipped as its own widget  
Phase: M3 (Core Inputs)  
Domain: Inputs  
Primitive: `ToggleableStateMixin`/`ToggleablePainter`-style state via `TickerProviderStateMixin` + hand-rolled `Container`/`Stack` painting  
**Status: Shipped.**

---

## Overview

`LayrzSwitchInput` is a boolean toggle displayed as a track with a moving thumb. When toggled, the
thumb slides to the opposite end of the track and the track color changes to indicate the new
state. It does not compose `LayrzTextInput` or any other input — it is a bare toggleable, the same
architectural shape as [`LayrzCheckboxInput`](LayrzCheckboxInput).

- **State management**: when `value` changes, the thumb animates over `tokens.motion.dTransition`
  (200ms by default).
- **Disabled**: the control is disabled and unresponsive whenever `onChanged` is null, independent
  of the `disabled` flag — either one makes it inert.
- **Boolean only**: no tristate/indeterminate support. `value` is always `true` or `false`.
- **Accessibility**: announces its role and toggled state via semantics. The thumb's position is a
  non-colour indicator of on/off, satisfying WCAG colour-contrast requirements independent of the
  track's colour.

---

## Constructor Parameters

`LayrzSwitchInput({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `labelText` | `String?` | Rendered beside the switch; tappable to toggle. Null renders the bare control. |
| `value` | `bool` | Required. The current toggled state. `true` = thumb on the right. |
| `onChanged` | `ValueChanged<bool>?` | Fires the new value on toggle. Null disables the control. |
| `focusNode` | `FocusNode?` | Internal one created/disposed when omitted. |
| `errors` | `List<String>` | Default `[]`. Rendered below the control via the shared footer slot. |
| `hideDetails` | `bool` | Default `false`. |
| `disabled` | `bool` | Default `false`. |

There is no `label` widget parameter, and no `padding` override — padding is fixed internally at
`tokens.spacing.pd2` (`EdgeInsets.all(10)`).

---

## Interaction

- Tapping the track or the label toggles the switch.
- Space and Enter toggle when focused.
- Track dimensions: 52×28 track, 20×20 thumb, 4px inset on all sides (24px of horizontal travel).

## Colour states (precedence: disabled > error > pressed/hover/focused > default)

| State | Off track | On track |
|---|---|---|
| Disabled | `sf3` | `sf3` |
| Error | `danger.shade50` | `danger` |
| Hovered / focus-visible / pressed | `sf4` | `primary` |
| Default | `sf3` | `primary` |

The thumb itself is `sf1` (white surface) normally, `fg4` when disabled.

---

## Accessibility

- **Semantics**: `toggled`, `enabled`, and a tap action are announced; the label text (when set) is
  the announced name.
- **Focus-visible**: keyboard-only focus treatment — a pointer tap does not leave the focus ring
  visually "stuck".
- **Non-colour indicator**: the thumb's own left/right position indicates state, not colour alone.

---

**Last updated**: 2026-09-03 (DESIGN-158) — first documentation of this widget; it previously had no
wiki page despite having shipped.  
**Related documents**: [`Input Contract`](Input-Contract), [`LayrzCheckboxInput`](LayrzCheckboxInput), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md)
