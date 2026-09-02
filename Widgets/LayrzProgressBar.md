# LayrzProgressBar

A standardized linear progress bar with determinate and indeterminate modes.

**Metadata**
Predecessor: None — no direct `ThemedProgressBar` exists in `layrz_theme`
Phase: M6 (pulled forward as an M4/M5 prerequisite)
Domain: Feedback
Primitive: `CustomPaint` (no Material `LinearProgressIndicator`)
**Status: Merged · Review required.**

---

## Overview

`LayrzProgressBar` renders a rounded-capsule track with a filled indicator, in one of two modes
selected entirely by whether `value` is null:

- **Determinate** (`value` non-null, `[0.0, 1.0]`): a filled bar growing from the leading edge as
  `value` increases — `1.0` is a full bar.
- **Indeterminate** (`value == null`): a capsule that sweeps back and forth across the track,
  looping for as long as the widget is mounted.

```dart
// Determinate — upload progress
LayrzProgressBar(value: 0.42, semanticLabel: 'Upload progress')

// Indeterminate — unknown-duration operation
LayrzProgressBar(semanticLabel: 'Loading')
```

`null` always means indeterminate, never zero progress — a caller wanting to show "no progress
yet" passes `0.0` explicitly.

## Determinate direction is the opposite of `LayrzButtonIndicator`

`LayrzButtonIndicator`'s internal determinate mode *depletes* from full to empty (correct for a
button countdown). `LayrzProgressBar` is the opposite: it *fills* from empty to full as `value`
rises. This is a deliberate divergence, not an inconsistency — the two components serve different
semantics and neither replicates the other's direction.

## Non-goals

This widget is **display-only** — it is not interactive. A draggable variant is `LayrzSlider`'s
responsibility, not this widget's. It also has **no circular/ring variant** — a future
`LayrzProgressRing` would be a separate component, not an option on this one.

## Colors follow the `LayrzChipType` semantic convention

`LayrzProgressBarType` (`info` / `success` / `warning` / `danger` / `context` / `custom`) mirrors
`LayrzChipType`'s vocabulary exactly, rather than inventing a second semantic-color enum. When
`type` is `custom`, the explicit `color` parameter is honored instead of a token color, falling
back to `tokens.colors.primary.shade500` if both are unset.

## Value label (`showLabel` / `decimals`)

Setting `showLabel: true` on a linear, determinate bar paints the current value as a percentage
label (e.g. `'68%'`). It is opt-in (defaults to `false`) and applies only to the linear,
determinate case — ignored for circular format and for indeterminate mode, where a percentage is
meaningless. `decimals` (default `0`) controls the label's precision via `num.toStringAsFixed` —
`intl` is not a dependency of this package, so decimal formatting stays deliberately simple.

**Placement — right-aligned inside the bar, not centred.** The label sits flush to the right edge
of the *bar* (the filled/coloured portion), inset by a small padding (`tokens.spacing.sp1`), not at
the horizontal centre of the whole component. At `value: 0.68`, the label lands just left of the
68% boundary, inside the coloured fill.

**Overflow flip — onto the track.** When the filled region is too narrow to hold the label (its
measured text width, via `TextPainter.layout`, exceeds the space available inside the bar), the
label flips to just *outside* the bar instead — onto the track (the unfilled remainder) — inset
from the fill boundary by the same padding. A very low value (e.g. `3%`) or exactly `0.0` (a
zero-width bar) triggers this flip; `value: 1.0` never does, since the bar's own width at 100% is
never narrower than the label.

**Colour always matches whichever region the label sits on.** Inside the bar, the label uses the
indicator (fill) colour's own contrast colour (`Color.contrastColor`); once flipped onto the track,
it uses the *track* colour's contrast colour instead. Both are derived at paint time, never
hardcoded, so a future change to a semantic accent's shade (e.g. a darker warning orange) is picked
up automatically — a label that stayed in a stale, hardcoded colour would eventually paint
illegibly against its own background.

```dart
// Right-aligned inside the fill, colour derived from the indicator colour
LayrzProgressBar(value: 0.68, showLabel: true)

// Too narrow to hold the label — flips onto the track automatically
LayrzProgressBar(value: 0.03, showLabel: true)
```

The percentage is always exposed via `Semantics.value` regardless of `showLabel` — turning the
visible label off never removes the accessible announcement (see Accessibility below).

**Rounding never claims a state the value hasn't reached.** A plain `toStringAsFixed(decimals)`
can round a genuinely-started value down to all-zero digits — e.g. `value: 0.001` at the default
`decimals: 0` would naively format as `'0%'`, indistinguishable from a bar that never started.
Symmetrically, a value just short of `1.0` can round up past it — `value: 0.999` at `decimals: 0`
would naively read `'100%'`, claiming a completion that hasn't happened. `formatLayrzProgressValue`
(`lib/src/progress/src/progress_value_format.dart`) guards both edges:

- `value == 0.0` exactly always formats as `'0%'` — a truly empty bar must still read as empty.
- Any `value > 0.0` never formats as all-zero digits — it floors up to the smallest positive step
  representable at `decimals` instead: `'1%'` at `decimals: 0`, `'0.1%'` at `decimals: 1`, `'0.01%'`
  at `decimals: 2`.
- `value == 1.0` exactly always formats as `'100%'`.
- Any `value < 1.0` never rounds up to `'100%'` — it ceils down to the largest value below `100` at
  that precision instead: `'99%'` at `decimals: 0`, `'99.9%'` at `decimals: 1`, `'99.99%'` at
  `decimals: 2`.

Every other value formats exactly as `toStringAsFixed` already produces it — only the two edges are
ever adjusted. This same function backs both the visible label and the `Semantics.value`
announcement, so what's painted and what's announced never disagree.

```dart
// Naive toStringAsFixed(0) would read '0%' — this reads '1%' instead
LayrzProgressBar(value: 0.001, showLabel: true)

// Naive toStringAsFixed(0) would read '100%' — this reads '99%' instead
LayrzProgressBar(value: 0.999, showLabel: true)
```

### `LayrzProgressLabelPainter`

The `CustomPainter` backing the value label, exported independently (`lib/src/progress/src/
progress_label_painter.dart`) in case a caller needs to compose it directly. Takes the determinate
`value` (not a precomputed pixel offset) and derives the fill boundary itself at paint time against
the real, resolved `Size` — `CustomPaint.size` is only a preferred-size hint, and `LayrzProgressBar`
hints `Size(double.infinity, height)` for the linear format since its true width is resolved by its
parent's constraints, not known upfront.

### `LayrzLabeledProgressBar`

The `StatelessWidget` (`lib/src/progress/src/progress_labeled_bar.dart`) that stacks a painted
bar with `LayrzProgressLabelPainter` on top via a `Stack`. Extracted out of `LayrzProgressBar`'s own
state class purely to keep `progress_bar.dart` under this repository's file-size guidance — ordinary
use goes through `LayrzProgressBar.showLabel`, not this widget directly.

## Accessibility

The bar wraps its content in a live-region `Semantics` node. `semanticLabel` supplies the
human-readable description (e.g. `'Upload progress'`); when null, a generic label is used —
`'Progress'` for determinate mode, `'Loading'` for indeterminate. The percentage (determinate) or
busy state (indeterminate) is always announced in addition to the label, never in its place.

Reduced motion (`MediaQuery.disableAnimationsOf`) freezes the indeterminate sweep at its start
position instead of looping — the sweep controller is torn down entirely rather than merely
left unstarted while reduce-motion is active, and is recreated the next time it's needed.

## API

### `LayrzProgressBar`

| Parameter | Type | Notes |
|---|---|---|
| `value` | `double?` | The determinate fraction in `[0.0, 1.0]`. `null` selects indeterminate mode. Asserted to be null or within range. |
| `type` | `LayrzProgressBarType` | Defaults to `LayrzProgressBarType.info`. Selects the indicator's semantic accent color. |
| `color` | `Color?` | Explicit indicator color, honored only when `type` is `custom`. |
| `height` | `double` | The bar's height in logical pixels. Defaults to `8.0`. |
| `borderRadius` | `double?` | Border radius for track and indicator. Defaults to `tokens.radius.full` (a pill shape) when null. |
| `semanticLabel` | `String?` | Accessibility description of what this bar represents. See the Accessibility section above for the fallback behavior when null. |
| `showLabel` | `bool` | Defaults to `false`. Paints the value as a percentage label, right-aligned inside the bar (flipping to the track when the fill is too narrow). Linear, determinate mode only. See the Value label section above. |
| `decimals` | `int` | Defaults to `0`. Decimal places in the value label and the `Semantics.value` announcement. Rounding never lets a positive value read as `0%` nor a sub-1.0 value read as `100%` — see the Value label section above. |

### `LayrzProgressBarType` (enum)

`info` · `success` · `warning` · `danger` · `context` · `custom` — matches `LayrzChipType`'s
vocabulary. `custom` honors the constructor's `color` parameter; every other value resolves its
own token color via `colorToken(LayrzTokens tokens)`.

### `LayrzProgressStyleSpec`

An immutable, paint-only spec (`trackColor`, `indicatorColor`) resolved once per build via
`LayrzProgressStyleSpec.resolve(type:, color:, tokens:)`. No interaction states are involved —
a progress bar is not tappable, so there is nothing to resolve beyond type and tokens.

### `LayrzProgressPainter`

The `CustomPainter` backing both modes. Exported independently in case a caller needs to
compose it directly, though ordinary use goes through `LayrzProgressBar`.

## Design tokens used

- **Colors**: `info`/`success`/`warning`/`danger`/`contextual` (indicator accent by type), `sf3`
  (track background), `primary` (custom-type fallback accent).
- **Motion**: `dDialog` for the indeterminate sweep's animation duration.

## Related documents

[`Component Catalog`](Component-Catalog),
[`Milestone 6`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-6.md)

---

**Last updated**: 2026-09-02 (documented `formatLayrzProgressValue`'s rounding rule: a positive
value never displays as `0%` and a sub-1.0 value never displays as `100%`, applied identically to
the visible label and the `Semantics.value` announcement; also documented `showLabel`/`decimals`
and the DESIGN-169 label redesign: right-aligned-inside-the-bar placement with a flip to the track
on overflow, replacing the earlier centered, two-tone label)
