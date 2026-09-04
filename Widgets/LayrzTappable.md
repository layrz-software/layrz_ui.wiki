# LayrzTappable

A Material-free wrapper that applies the standard Layrz hover and press treatment to any child
widget — the role `InkWell` plays in Material, without Material and without an ink splash.

**Metadata**  
Mirrors: No direct `layrz_theme` predecessor (Material's `InkWell` was used directly there)  
Phase: M2 (foundational primitive, used across nearly every interactive component)  
Domain: Tappable / interaction primitive  
Primitive: `MouseRegion` + `Listener` + `GestureDetector` + `AnimatedContainer`/`DecoratedBox`  
**Status: Shipped.**

---

## Overview

`LayrzTappable` wraps its child with a `MouseRegion` for hover detection, a `GestureDetector` for
tap/long-press/secondary-tap, and a `DecoratedBox` for state-driven surface painting. It is the
building block nearly every interactive widget in layrz_ui composes for its hover/press treatment.

### Surface painting

- **Idle is `tokens.colors.sf1` by default, not transparent.** `sf1` is an **opaque** surface
  colour — with no `color:` supplied, an idle `LayrzTappable` paints that colour underneath its
  child, filling its full `borderRadius` region. This reads as invisible when compositing over a
  plain page background (`sf1` matches it closely), but is not actually transparent — compositing
  over anything else (e.g. a solid-colour bar) shows an opaque disc/card painted over it. **Pass
  `color: const Color(0x00000000)` explicitly** (or any colour matching your own background)
  whenever idle must genuinely read as transparent.
- **A transparent idle colour must share its hover/pressed colour's hue, not be literal
  black-at-zero-alpha.** `Color(0x00000000)`'s RGB channels are black regardless of alpha;
  animating from it to an opaque, lighter hover colour makes `AnimatedContainer`'s `Color.lerp` ramp
  those black channels upward alongside the alpha, visibly darkening the surface mid-transition
  before it settles at the lighter hover tone (a "black blink" on hover). Prefer
  `hoverColor.withValues(alpha: 0)` as the idle `color` instead, paired with that same `hoverColor`
  passed explicitly.
- **Hover** paints a tint using `hoverColor` or the default hover token (`tokens.colors.sf3`).
- **Pressed** paints a tint using `pressedColor` or the default pressed token (`tokens.colors.sf4`).
- **Disabled** disables all gestures and paints a disabled-state tint (`fg3` at 12% alpha).

### States

- **Hovered** — the pointer is over the widget (desktop/mouse only).
- **Pressed** — the pointer is down within the widget.
- **Disabled** — when `disabled` is true, gestures are not wired and the widget reflects the
  disabled visual state.

**Note:** `LayrzTappable` does **not** own focus. No `FocusNode`, `Focus` widget, or keyboard
activation is provided — focus remains with whatever real control wraps this widget. This prevents
unintended tab stops in, e.g., list rows that already manage their own focus.

**Hit area**: the entire `borderRadius` region is tappable via `HitTestBehavior.opaque`, so even
transparent areas of the painted surface respond to taps.

**Interaction states per decision D15**: only colour, opacity, and cursor change across states;
geometry (size, padding, margin, border width) remains constant. No ripple, splash, or scale
animation.

### Double-tap collapsing

`onTap` fires at most once per `kDoubleTapTimeout` window by default, so a double-tap invokes it
exactly once rather than once per physical tap — implemented as a post-resolution `Timer` cooldown
on the callback itself (not a `DoubleTapGestureRecognizer`, which would add ~300ms of latency to
every single tap in the design system). There is no public `onDoubleTap`. Set
`collapseDoubleTap: false` when re-tapping the *same* target in quick succession is itself a
legitimate, distinct gesture — for example, a date-range picker calendar cell where a second tap on
an already-picked cell should pick it back up as the movable endpoint.

A side effect of the cooldown: double-tap-to-select on text inside an active `LayrzTappable` (via an
ancestor `SelectableRegion`) is not restored by it — the `GestureDetector`'s tap recognizer still
wins the gesture arena over `SelectableRegion`'s own recognizer regardless of what the callback does
afterward.

---

## Constructor Parameters

`LayrzTappable({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `child` | `Widget` | Required. The widget to wrap. |
| `onTap` | `VoidCallback?` | Called on tap. Null makes the widget inert — no cursor change, no hover/press feedback. Not wired at all if `disabled` is true. |
| `onLongPress` | `VoidCallback?` | Ignored if `disabled` is true. |
| `onSecondaryTap` | `VoidCallback?` | Right-click / secondary-tap. Ignored if `disabled` is true. |
| `disabled` | `bool` | Default `false`. Disables all gestures and paints the disabled tint. |
| `borderRadius` | `BorderRadius?` | Default `BorderRadius.zero`. Should match the child's own shape. |
| `color` | `Color?` | Idle surface colour. Default (when null) is `tokens.colors.sf1` — **opaque, not transparent**. See "Surface painting" above. |
| `hoverColor` | `Color?` | Default (when null) is `tokens.colors.sf3`. |
| `pressedColor` | `Color?` | Default (when null) is `tokens.colors.sf4`. |
| `collapseDoubleTap` | `bool` | Default `true`. See "Double-tap collapsing" above. |

---

## Accessibility

`LayrzTappable` paints no semantics of its own — the caller's `child` (or an outer `Semantics`
widget) supplies the announced role and label. Because it does not own focus, callers that need
keyboard activation must wrap or compose with their own `Focus`/`FocusNode`.

---

**Last updated**: 2026-09-03 (DESIGN-158) — first documentation of this widget; it previously had no
wiki page despite being the shared interaction primitive behind nearly every tappable surface in
the library.  
**Related documents**: [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Decisions`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D15
