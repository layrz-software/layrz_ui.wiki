# LayrzSkeleton

A loading placeholder that drives one shared shimmer sweep over a caller-composed tree of
skeleton shape primitives.

**Metadata**
Predecessor: None — no equivalent exists in `layrz_theme`
Phase: M6
Domain: Feedback
Primitive: Hand-rolled (`AnimationController` + shared shimmer via `InheritedWidget`)
**Status: Merged · Review required.**

---

## Overview

`LayrzSkeleton` is deliberately **not** a "wrap your real widget and we'll silhouette it for you"
component, and it does not know how to render any particular shape itself. Instead, the caller
builds the loading boilerplate of their widget out of three shape primitives —
`LayrzSkeletonBox`, `LayrzSkeletonCircle`, `LayrzSkeletonLine` — arranged in whatever layout
(`Row`, `Column`, nested, …) matches the real content that will eventually replace them.

A realistic profile-card skeleton:

```dart
LayrzSkeleton(
  child: Padding(
    padding: const EdgeInsets.all(16),
    child: Row(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        const LayrzSkeletonCircle(diameter: 48),
        const SizedBox(width: 12),
        Expanded(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              LayrzSkeletonLine(width: 140, matchTextStyle: context.tokens.typography.title),
              const SizedBox(height: 6),
              const LayrzSkeletonLine(width: 200),
              const SizedBox(height: 12),
              const LayrzSkeletonBox(width: double.infinity, height: 80, borderRadius: 8),
            ],
          ),
        ),
      ],
    ),
  ),
)
```

## One shared shimmer, not one per shape

`LayrzSkeleton` owns exactly one `AnimationController` and exposes its animation to every
descendant primitive via `LayrzSkeletonScope`, an `InheritedWidget`. Every primitive in `child`
therefore shimmers in phase — there is no per-primitive drift, because there is only one ticker
driving the whole subtree.

Used standalone, outside any `LayrzSkeleton` ancestor, a primitive still shimmers via a
self-owned fallback ticker, so it renders sensibly in isolation (a widget catalog page, a unit
test) rather than sitting static.

## No-reflow

`LayrzSkeleton` itself imposes no sizing — it defers entirely to `child`'s intrinsic size, which
in turn is whatever the caller's primitives declare via their own explicit `width`/`height`. Get
those dimensions right and the loading state occupies exactly the box the real content will
occupy, so the page does not jump when the real content arrives. Every primitive honours its
explicit dimensions exactly — none imposes a minimum size or clamps.

## `LayrzSkeletonLine.matchTextStyle`

When the real content a line stands in for is text rendered with a known `TextStyle` (e.g.
`context.tokens.typography.body`), pass it as `matchTextStyle` instead of guessing a `height`. The
line's height is derived from that style's line-box metrics (`fontSize * height`, falling back to
a `1.2` line-height multiplier when the style does not specify one — the same default
`package:flutter` itself uses), so the placeholder's vertical footprint matches the real text's
rendered line height. An explicit `height` always takes precedence over `matchTextStyle` when both
are supplied.

## Reduced motion

When `MediaQuery.disableAnimationsOf` reports that the user has requested reduced motion, no
`AnimationController` is created at all and `child` renders as a static block — no shimmer, no
scheduled frames. This is re-evaluated on every rebuild and on `didUpdateWidget`, so toggling the
OS setting at runtime starts or stops the ticker without needing to remount.

## Semantics

The entire `child` subtree is wrapped in `ExcludeSemantics` and then in one outer
`Semantics(label: 'Loading')` node, so a screen reader announces "Loading" exactly once for the
whole placeholder rather than once per shape primitive underneath it — a tree of a dozen
`LayrzSkeletonBox`/`LayrzSkeletonLine` instances would otherwise read as a dozen indistinguishable,
meaningless announcements.

## API

### `LayrzSkeleton`

| Parameter | Type | Notes |
|---|---|---|
| `child` | `Widget` | Required. The tree of skeleton shape primitives, arranged by the caller into the shape of the real widget being loaded. Its exact composition is entirely up to the caller, not inferred from any real widget. |

### `LayrzSkeletonBox`

The loading placeholder for a block of content with an explicit, known size, such as an image, a
card, or a button.

| Parameter | Type | Notes |
|---|---|---|
| `width` | `double` | Required. The width of the box, in logical pixels. |
| `height` | `double` | Required. The height of the box, in logical pixels. |
| `borderRadius` | `double` | Defaults to `0.0` (sharp corners). Set this to match the border radius of the real content this primitive stands in for. |

#### `LayrzSkeletonBox.input`

A named factory that presets `height` and `borderRadius` to match a standard `LayrzInput`, so a
form's loading state doesn't require guessing those two numbers by hand:

```dart
LayrzSkeleton(
  child: LayrzSkeletonBox.input(width: double.infinity),
),
```

| Parameter | Type | Notes |
|---|---|---|
| `width` | `double` | Required. The width of the box, in logical pixels — skeletons have no way to know the width of the real input they stand in for. |
| `borderRadius` | `double?` | Optional override. Defaults to `kLayrzSkeletonInputRadius` (`10.0`), matching `LayrzInput`'s container radius (`tokens.radius.br2`). |

`height` is fixed at `kLayrzSkeletonInputHeight` (`43.0`u), derived from the non-dense, regular
(viewport ≥ 960px) input chrome: `contentHeight` (20) + two vertical paddings of `pd2` (10 each) +
two borders of `border.base` (1.5 each) = 43.0u — an honest geometric value with no fractional-pixel
adjustment. A faint hairline seam that used to appear alongside every skeleton shape (box, circle,
and line alike) is fixed at its source instead: the shape's own fill now paints without
antialiasing, so its edge agrees exactly with the hard-edged mask the shimmer's `ShaderMask`
composites it through.

**Known limitation:** this preset does not cover the dense `LayrzInput` variant (~35u tall) or the
compact-viewport variant (~51u tall). A skeleton standing in for either of those should use the
default `LayrzSkeletonBox` constructor with an explicit `height` instead.

### `LayrzSkeletonCircle`

The loading placeholder for a round element such as an avatar or a circular icon button.

| Parameter | Type | Notes |
|---|---|---|
| `diameter` | `double` | Required. The diameter of the circle (both width and height), in logical pixels. |

### `LayrzSkeletonLine`

The loading placeholder for one line of real text.

| Parameter | Type | Notes |
|---|---|---|
| `width` | `double` | Required. The width of the line, in logical pixels. |
| `height` | `double?` | The explicit height of the line, in logical pixels. When null, derived from `matchTextStyle` if provided, or falls back to `12.0` otherwise. Takes precedence over `matchTextStyle` when both are supplied. |
| `matchTextStyle` | `TextStyle?` | A `TextStyle` to derive this line's height from, so it matches the line-box height of the real text it stands in for. Ignored when `height` is explicitly supplied. |
| `borderRadius` | `double` | Defaults to `4.0` — text-line placeholders read best with a soft, pill-leaning rounding rather than sharp corners, unlike the general-purpose `LayrzSkeletonBox`. |

## Related documents

[`Component Catalog`](Component-Catalog),
[`LayrzAiMarker`](LayrzAiMarker),
[`Milestone 6`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-6.md)

---

**Last updated**: 2026-09-04
