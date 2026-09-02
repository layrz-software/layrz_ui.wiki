# LayrzBadge

A notification indicator overlaid on a corner of any widget.

**Metadata**
Predecessor: None — no `ThemedBadge` exists in `layrz_theme`
Phase: M6 (pulled forward as an M4/M5 prerequisite)
Domain: Feedback
Primitive: Hand-rolled (`Stack`/`Positioned`, no Material `Badge`)
**Status: Merged · Review required.**

---

## Overview

`LayrzBadge` overlays a small indicator on a corner of `child` without changing `child`'s layout
footprint — the badge paints on top via `Positioned`, so wrapping any widget with a badge never
reflows the surrounding layout.

```dart
LayrzBadge(
  label: 'Notifications',
  count: 3,
  child: LayrzButton(icon: MdiIcons.bell, style: LayrzButtonStyle.text, onTap: openNotifications),
)
```

Content follows three forms, in priority order:

1. **`count`** — a number, formatted via `formatCount`.
2. **`icon`** — an icon glyph, used only when `count` is null.
3. **Bare dot** — when both `count` and `icon` are null, the badge renders as a plain presence dot.

`LayrzBadgeVisual` is the bare, unpositioned form used directly by `LayrzBadge`; use it standalone
when a badge needs to sit inline in a `Row` rather than overlapping another widget (e.g.
`LayrzLayoutRailItem` places one inline next to a label, not overlapping it).

The bare-dot form (both `count` and `icon` omitted) is the conventional connection/presence
indicator — online/away/busy/offline — and is demonstrated in the example showroom both standalone
(one dot per `LayrzBadgeType`) and overlaid on an avatar, its real use case.

## Overflow: counts above 99 render as `99+`

`kLayrzBadgeMaxCount` is `99`. Any `count` from 0–99 renders as its literal decimal form; anything
above 99 renders as exactly `99+` — never a raw large number, and not a configurable cap. Two
digits keeps the badge narrow enough to sit over an icon without distorting it. Negative values
clamp to `0` — a badge has no concept of negative count.

## `label` is required, deliberately

`LayrzBadge.label` forces every caller to supply a human-readable description of what the badge
signifies (e.g. `'Notifications'`, `'Unread messages'`) — not the raw count, which the widget
appends itself. This exists because a bare "3" read aloud next to an unlabelled icon is
meaningless; `label` is what turns it into "Notifications, 3 unread."

`LayrzBadge` merges `child`'s semantics with the badge's own into a single announced node — the
child's own semantics (and the badge visual's auto-generated text/icon semantics) are excluded so
nothing duplicates into the merged announcement.

`LayrzBadgeVisual`, by contrast, intentionally does **not** attach its own `Semantics` node — a
caller placing it directly in a `Row` (rather than via `LayrzBadge`) is responsible for merging its
own semantics the same way.

## API

### `LayrzBadge`

| Parameter | Type | Notes |
|---|---|---|
| `child` | `Widget` | Required. The widget the badge overlays. Never affects `child`'s layout size. |
| `label` | `String` | Required. Human-readable description of what the badge signifies — never the raw count, which is appended automatically. See above. |
| `count` | `int?` | The number to display. Formatted via `LayrzBadgeVisual.formatCount`. When both this and `icon` are null, renders as a bare dot. |
| `icon` | `IconData?` | Icon glyph. Ignored when `count` is non-null. |
| `type` | `LayrzBadgeType` | Defaults to `LayrzBadgeType.danger` (the conventional color for notification counts). |
| `color` | `Color?` | Explicit background color, overriding `type`'s resolved token. |
| `alignment` | `LayrzBadgeAlignment` | Defaults to `LayrzBadgeAlignment.topRight`. Which corner of `child` the badge anchors to. |
| `isVisible` | `bool` | Defaults to `true`. When `false`, only `child` renders — the badge visual and its overlay are not painted at all, but the widget tree stays stable (e.g. for toggling based on an unread count dropping to zero). |

### `LayrzBadgeVisual`

The bare, standalone visual — no positioning, no host sizing.

| Parameter | Type | Notes |
|---|---|---|
| `count` | `int?` | Same semantics as `LayrzBadge.count`. Takes precedence over `icon` if both are set. |
| `icon` | `IconData?` | Same semantics as `LayrzBadge.icon`. |
| `type` | `LayrzBadgeType` | Defaults to `LayrzBadgeType.danger`. |
| `color` | `Color?` | Explicit background color override. |

`LayrzBadgeVisual.formatCount(int count)` is a `static` helper: 0–99 render literally, values
above 99 render as `99+`, negative values clamp to `0`.

### `LayrzBadgeType` (enum)

`info` · `success` · `warning` · `danger` (default) · `context` · `custom` — mirrors
`LayrzChipType`'s vocabulary exactly, so semantic-color selection reads the same way across chips
and badges. `custom` honors the constructor's `color` parameter, falling back to
`tokens.colors.primary.shade500` if both are unset.

### `LayrzBadgeAlignment` (enum)

`topRight` (default) · `topLeft` · `bottomRight` · `bottomLeft` — names the four corners rather
than exposing a raw `Alignment`, so a call site reads as intent.

### `LayrzBadgeStyleSpec`

An immutable, paint-only spec (`backgroundColor`, `contentColor`) resolved via
`LayrzBadgeStyleSpec.resolve(type:, color:, tokens:)`. `contentColor` is always derived from the
resolved background via `contrastColor`, so number/icon content has adequate contrast regardless
of the chosen accent.

## Design tokens used

- **Colors**: `info`/`success`/`warning`/`danger`/`contextual` (background by type), `primary`
  (custom-type fallback).
- **Spacing**: `sp4` (count/icon badge diameter, 20px), `sp2` (bare presence dot diameter, 10px —
  see below), `sp1` (padding for count/icon content — scaled `×0.6` horizontally, `÷2` vertically).
- **Typography**: `label` (count text, 12px by default, weight 600).

## The bare presence dot is smaller than a count/icon badge (DESIGN-172)

A contentless presence dot (online/away/busy/offline) carries no glyph to keep legible, so it uses
its own, smaller diameter — `tokens.spacing.sp2` (10px) rather than the `sp4` (20px) diameter every
count/icon badge uses. `sp2` is exactly half of `sp4`, landing in the conventional
~8–10px-against-a-40px-avatar proportion for a presence indicator while staying proportional to the
count/icon diameter as the spacing scale is retuned, rather than drifting independently of it. Only
the contentless form uses the smaller size; `count` and `icon` content keep the full `sp4` diameter.
`FractionalTranslation`'s corner-overlay offset in `LayrzBadge` scales to the badge's own size, so
the smaller dot still positions correctly at the corner without any separate tuning.

## Count content is centered via an inner `Center` AND `textAlign: TextAlign.center`

Getting the count's glyph ink to visually land on center took two independent fixes, not one —
each addresses a different box in the render tree, and both were required:

1. **The outer box.** Symmetric padding alone only centers the number/icon when the padded content
   happens to measure exactly the badge's diameter. Whenever the badge's `minWidth`/`minHeight`
   constraint forces the box wider or taller than `padding + content` — true for every count form
   at the current diameter, and worse for single digits, which also fall short horizontally — plain
   `Padding` still anchors its child at `(padding.left, padding.top)` and dumps all the extra slack
   on the right/bottom. The fix is a `Center(widthFactor: 1.0, heightFactor: 1.0, ...)` wrapped
   **around the content only**, placed inside the padding/decoration chain — not `Container`'s own
   `alignment` parameter. `Container.build` inserts its `alignment`-driven `Align` as the
   *outermost* widget, before the diameter constraint is ever applied, so under `LayrzBadge`'s
   overlay (`Positioned.fill` -> `Align` -> `FractionalTranslation`, which still hands the badge
   bounded-but-loose constraints) that outer `Align` expands to fill the decorated child's own box —
   the original "badges are too big" defect. The inner `Center` only ever sees constraints already
   floored by the diameter, and the explicit `widthFactor`/`heightFactor: 1.0` keep it shrink-wrapped
   instead of filling those (unbounded-above) constraints, so it re-centers without reintroducing
   the ballooning.

2. **The text's own box.** Independently of (1): `RenderParagraph` sizes itself the same way every
   other box in this chain does (`size = constraints.constrain(textSize)`), so the count's own text
   box *also* gets widened past its intrinsic width whenever the `minWidth` floor exceeds it — true
   for every single/double-digit count. Centering that widened box (step 1) is not the same as
   centering the *ink inside it*: without an explicit `textAlign: TextAlign.center` on the `Text`,
   the default `TextAlign.start` paints the glyphs flush-left inside that widened-but-now-centered
   box, so the box's center lands correctly while the visible ink sits measurably left of it.
   Measured directly against real glyph ink bounds (not the text's layout box) for a single digit:
   3px left of true center — large enough to read as visibly off-center on a real device. Fixed by
   adding `textAlign: TextAlign.center` to the count `Text`.

A regression suite that measures only the outer `Container` rect against the `Text` *widget's* rect
(rather than the actual painted glyph ink) cannot distinguish a badge with fix (1) but not (2) from
one with both — the widened, `TextAlign.start`-painted text box is still centered by (1) even though
its ink is not. `test/badges/badge_visual_centering_test.dart` measures ink bounds via
`RenderParagraph.getBoxesForSelection` against a real loaded font for exactly this reason — Flutter's
default widget-test fallback font renders every glyph as a uniform box with no side bearing, so it
cannot reveal this class of defect no matter what is measured.

The bare presence dot (no `count`, no `icon`) has an analogous fix to (1): it renders with a
zero-size `SizedBox.shrink()` child rather than a literal `null`, because `Container.build`
special-cases `child == null` together with non-tight constraints by substituting a widget that
fills whatever bounded space it is handed — the same ballooning class of bug, triggered by the dot
form instead of by `alignment`.

## Related documents

[`Component Catalog`](Component-Catalog),
[`Milestone 6`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-6.md)

---

**Last updated**: 2026-09-02 (DESIGN-167 follow-up: corrected the count-centering fix's actual root
cause — a second, independent text-alignment defect the maintainer caught after the first pass, plus
the matching bare-dot ballooning fix; DESIGN-172: documented the bare-indicator showroom section and
its smaller, dedicated dot diameter)
