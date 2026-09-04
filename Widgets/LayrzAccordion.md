# LayrzAccordion

A single, Material-free disclosure panel that expands and collapses to reveal its body content.

**Metadata**
Predecessor: None — no `ThemedAccordion` exists in `layrz_theme`
Phase: M6
Domain: Layout
Primitive: SDK `Expansible` (`package:flutter/widgets.dart`)
**Status: Merged · Review required.**

---

## Overview

`LayrzAccordion` renders a fixed header — an optional leading icon, a title, and a trailing
chevron that rotates with the expansion progress — followed by a body that is only present in the
widget tree while expanded. It is a styling and interaction wrap around the SDK's `Expansible`
primitive, which supplies the expand/collapse animation and height interpolation, not a
ground-up implementation.

```dart
bool _expanded = false;

LayrzAccordion(
  titleText: 'Shipping details',
  leadingIcon: MdiIcons.truckOutline,
  expanded: _expanded,
  onExpansionChanged: (value) => setState(() => _expanded = value),
  body: Text('Delivered within 3–5 business days.'),
)
```

## Controlled, not stateful

`LayrzAccordion` holds no expansion state of its own. `expanded` is the single source of truth,
and `onExpansionChanged` is the only way the widget asks its caller to change it — mirroring
every other controlled input in this design system. There is no internal toggle that can drift
from what the caller believes is showing.

**This is a single panel, not a group.** Group behavior — multiple accordions coordinating so
only one stays open, nesting one accordion inside another's body, or a free-form header slot
replacing the fixed leading-icon/title/chevron layout — is an explicit v1 non-goal. A caller
needing several of these to behave like a group composes that coordination themselves, driving
each instance's `expanded` from shared state.

## Whole-header hit target

The entire header row — leading icon, title, and chevron alike — is a single tap and keyboard
target. This is a hard requirement, not a convenience: a chevron-only hit target is the most
common real-world complaint about disclosure widgets, since users expect to tap or click anywhere
on a visually cohesive row. Keyboard activation via Space or Enter toggles the panel the same way
a tap does.

## Collapsed body is genuinely absent from the tree

`Expansible` is configured with `maintainState: false`, so once the collapse animation finishes,
the body subtree is not merely hidden (as an `Offstage` or zero-height box would do) — it is not
built at all. A screen reader walking the tree while collapsed never encounters the body's
content.

## Motion and the header/body sync

The reveal animation always uses `LayrzMotionTokens.easingEmphasized` (`Curves.easeInOutCirc` by
default) rather than the standard, subtler `LayrzMotionTokens.easing` — a height change this large
reads as too abrupt under the default curve.

The header's own expand-state geometry — bottom corners collapsing to `Radius.zero` and the
bottom border fading out once the body attaches — is driven by that same eased animation, not by
a separately-timed `AnimatedContainer` on the hover duration. Coupling both concerns to one
`AnimatedContainer` previously forced a choice between a sluggish hover and a header whose corners
snapped to their expanded state before the body finished revealing — visible as a "blink" on both
expand and collapse. Driving geometry from the reveal's own animation keeps the two in lockstep.
The header's hover/press/focus color transition still animates independently, on the snappier
`LayrzMotionTokens.dHover`, since that concern is unrelated to the expand/collapse timeline.

## Interaction states

Per [decision D15](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md),
hovering, focusing, or pressing the header only ever changes colour — never its size, padding, or
border width. The header's own height change on expand/collapse is the widget's *function*, not an
interaction state, and is not subject to that rule.

## Non-goals in v1

- Group / multi-panel coordination (only one panel open at a time)
- Nesting one `LayrzAccordion` inside another's body
- A free header slot — the leading-icon/title/chevron layout is fixed

## API

| Parameter | Type | Notes |
|---|---|---|
| `titleText` | `String` | Required. The title text displayed in the header. |
| `body` | `Widget` | Required. The content revealed below the header while expanded. Only present in the tree while `expanded` is true or the reveal animation is still in flight — see above. |
| `expanded` | `bool` | Required. Whether the panel is currently expanded. The single source of truth; `LayrzAccordion` never mutates it itself. |
| `onExpansionChanged` | `ValueChanged<bool>?` | Called with the new desired expansion state when the header is tapped or activated via keyboard (Space/Enter). When null, the header is disabled — no tap, no keyboard activation, no hover/press visuals, though its label and expanded state are still announced. |
| `leadingIcon` | `IconData?` | An optional icon displayed before the title in the header. When null, no placeholder space is reserved for it. |

## Related documents

[`Component Catalog`](Component-Catalog),
[`Decisions (D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md),
[`Milestone 6`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-6.md)

---

**Last updated**: 2026-09-04
