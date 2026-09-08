# LayrzSearchable

The escape hatch that makes custom-painted text findable by [`LayrzFindInPageHost`](LayrzFindInPageHost)'s Ctrl/Cmd+F search — for content that has no `RenderParagraph` or `RenderEditable` of its own.

**Metadata**
Mirrors: — (no `layrz_theme` equivalent; new to `layrz_ui`)
Notion: `DESIGN-109`
Domain: Search & Find
Primitive: `Semantics` + `ExcludeSemantics`
**Status: Confirmed scope.**

---

## Overview

Find-in-page locates matches by walking the **semantics tree** — reading each `SemanticsNode`'s own `label`/`value`, not by inspecting how a widget paints. A plain `Text` or `RichText` gets that label automatically, from its own `InlineSpan` content. Content drawn directly via a `CustomPainter`/`TextPainter` — a chart axis label, a canvas-rendered annotation — paints pixels the semantics tree never learns about on its own, so it is invisible to a find query no matter how legible it is on screen.

`LayrzSearchable` closes that gap: it wraps such content in an explicit `Semantics` node carrying the given text as its `label`, so the walk sees exactly one labelled node for the whole subtree.

### Design Principles

- **Only for content the semantics tree can't already see** — wrap custom-painted text specifically. `Text`, `RichText`, and `EditableText`-backed content (`LayrzTextInput` and everything built on it) already contribute their own semantics and need no wrapper at all; adding one would be redundant, not merely unnecessary.
- **One label, one node** — the wrapped `child` is itself wrapped in `ExcludeSemantics`, so the walk sees exactly the `text` this widget supplies for the whole subtree, never whatever semantics `child` might otherwise contribute alongside it.
- **Whole-node highlight, not word-level** — because no `RenderParagraph`/`RenderEditable` backs this content, word-level highlight geometry can never be resolved for a match found here. The find highlight painted over `LayrzSearchable` content is always a single box around the whole widget, never per-occurrence boxes around individual words within `text` — the same fallback behaviour applied to any other unresolvable match.
- **Caller-declared, unverified correspondence** — `text` is whatever the caller says the content represents; this widget has no way to confirm `child` actually paints exactly that string. A mismatch simply means the query and the on-screen text disagree.

---

## API Structure

### Core Constructor

```dart
class LayrzSearchable extends StatelessWidget {
  /// The text a find query should be able to match against — typically the
  /// exact string [child] paints, though this widget has no way to verify
  /// that; a mismatch just means the query and the on-screen text disagree.
  final String text;

  /// The custom-painted (or otherwise semantics-invisible) content this
  /// widget makes findable. Wrapped in [ExcludeSemantics] so it never
  /// contributes semantics of its own alongside this wrapper's [text] label.
  final Widget child;

  /// Creates a [LayrzSearchable] wrapping [child], making it findable via
  /// [text].
  const LayrzSearchable({super.key, required this.text, required this.child});
}
```

---

## When You Need This

Wrap content in `LayrzSearchable` only when it has **no semantics of its own to find text against** — in practice, this means content painted directly (`CustomPaint` with a `CustomPainter`/`TextPainter`, or any other mechanism that bypasses Flutter's own text-widget semantics contribution):

- Chart axis labels or data-point annotations drawn via a custom painter
- Canvas-rendered text in a game or diagram view
- Any other hand-painted label with no backing `RenderParagraph`/`RenderEditable`

### You do NOT need this for:

| Widget | Why it's already findable |
|---|---|
| `Text` | Contributes its own semantics label automatically from its `InlineSpan` |
| `RichText` | Same — semantics come from the underlying `RenderParagraph` |
| `LayrzTextInput` (and everything built on it) | Backed by `EditableText`/`RenderEditable`, which contributes its own value to the semantics tree |

Wrapping already-findable content in `LayrzSearchable` is redundant — it doesn't break anything, but there is nothing to fix.

---

## Usage

```dart
LayrzSearchable(
  text: 'Revenue by quarter',
  child: CustomPaint(painter: MyChartAxisLabelPainter()),
)
```

### Realistic Example: A Custom Chart Legend

```dart
class RevenueChartLegend extends StatelessWidget {
  const RevenueChartLegend({super.key, required this.seriesLabels});

  final List<String> seriesLabels;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        for (final label in seriesLabels)
          LayrzSearchable(
            text: label,
            child: CustomPaint(
              size: const Size(160, 20),
              painter: LegendEntryPainter(label: label),
            ),
          ),
      ],
    );
  }
}
```

Without the `LayrzSearchable` wrapper, pressing Ctrl+F and typing one of `seriesLabels` would find nothing on this legend — the painter draws pixels, not semantics. With it, each entry becomes a normal find match: it counts toward the "N of M" total, cycles with Next/Previous, and is highlighted (as a single box around the whole entry) when current.

---

## Why the Highlight Is a Whole-Node Box

`resolveWordHighlights` — the mechanism resolving per-word highlight rectangles for a match — needs a `RenderParagraph` or `RenderEditable` to measure word boundaries against. `LayrzSearchable` content has neither; it's whatever `child` happens to be, typically a bare `CustomPaint` with no render-text source at all. When word-level resolution is impossible, the same fallback used for any other unresolvable match applies: the match's whole bounding rect (this widget's own layout box) is painted as the highlight instead of individual word boxes. This is a structural limitation of wrapping non-text-rendering content, not a `LayrzSearchable`-specific bug.

---

## Accessibility

Wrapping previously semantics-invisible content in `LayrzSearchable` is very often also an accessibility fix, not just a find-in-page one: content assistive technology cannot read (because it has no semantics label) is, by construction, exactly the same content find-in-page cannot locate. Adding `LayrzSearchable` gives that content a real `Semantics` label for the first time — anywhere a designer reaches for this widget to satisfy find-in-page, it's worth checking whether the same content was silently unreachable by a screen reader beforehand.

---

## Material-Free Construction

`LayrzSearchable` is built entirely without Material or Cupertino imports:

1. **`Semantics`** (from `package:flutter/widgets.dart`) — supplies the `label` the find walk reads
2. **`ExcludeSemantics`** — suppresses whatever semantics `child` might otherwise contribute

---

## Dependencies

- **[`LayrzFindInPageHost`](LayrzFindInPageHost)** — the consumer of the semantics label this widget supplies; `LayrzSearchable` has no dependency on the host itself and works correctly even outside one (it just has nothing to be found by)

---

**Last updated**: 2026-09-08
**Related documents**: [`Milestone`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)
**See also**: [`LayrzFindInPageHost`](LayrzFindInPageHost) (the search mechanism this widget feeds), [`LayrzFindBar`](LayrzFindBar)
