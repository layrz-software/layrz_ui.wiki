# LayrzWorkspaceTabs

A Material-free, browser-style workspace — a connected tab strip and content panel where each tab owns its own content, tabs open/close/reorder at runtime, and a tab can put its content into a resizable two-pane split.

**Metadata**
Mirrors: n/a (new component, no `layrz_theme` equivalent)
Domain: Navigation
Primitive: Hand-rolled (`CustomPaint` single-silhouette outline + `LayrzTappable` + `Focus` + `Semantics`)
**Status: Implemented (v2 — tab-owns-content).**

---

## Overview

`LayrzWorkspaceTabs` renders **both** the chrome-style tab strip and the content panel for the active tab, as one visually connected piece. Each `LayrzWorkspaceTab` now carries its own content through two named slots — `left` (required) and `right` (optional) — so the widget itself renders whichever tab is active, rather than the caller rendering a body externally and keying it by id.

This is a deliberately different component from [`LayrzTabView`](LayrzTabView), which owns a fixed, author-defined set of pill tabs and swaps its own child content. `LayrzWorkspaceTabs` models a browser's tab strip *and* the document/content area below it: tabs are opened, closed, and reordered at runtime by the user, and each one owns whatever content it shows.

**v1 scope, now implemented**: per-tab close (×), a pinned new-tab (+) affordance, hand-rolled drag-to-reorder, and a resizable two-pane split per tab. Overflow beyond the strip's width scrolls horizontally rather than collapsing into an overflow menu; there is no context menu, no middle-click-to-close, and no tab groups/pinning beyond `LayrzWorkspaceTab.closable`.

> **This is a breaking change from the original bar-only design.** `LayrzWorkspaceTab.left` is a new *required* field — every existing construction needs one. The widget now renders the content panel itself; a caller that previously rendered its own body below the strip should remove that and move the content into `left`/`right` instead.

### Design Principles

- **Tab-owns-content model**: `left` and (optionally) `right` live on `LayrzWorkspaceTab` itself. The widget renders the active tab's content in a connected panel below the strip — there is no separate body the caller wires up and keys by id.
- **Connected chrome, connected panel**: the active tab and the content card are drawn as **one shape** — a single `LayrzWorkspaceSilhouettePainter` traces the whole `[active tab + card]` outline as one continuous `Path`, fills it once with `sf1`, and strokes it once. The active tab's interior flows into the card with no line between them (its bottom is simply never drawn). See [Connected Border](#connected-border) below.
- **Full-screen / expanding layout**: the widget is a `Column` of `[strip, Expanded(panel)]` — the panel fills whatever height its ancestor gives it. See [Layout](#layout).
- **Resizable split per tab**: a tab whose `right` is non-null renders in split view, `left` and `right` side-by-side behind a draggable divider. See [Split View](#split-view).
- **The close (×) affordance is always visible, not hover-revealed**: every closable tab — active or inactive — shows its close button at a fixed position in the tab's layout.
- **Per-tab opt-out of closability**: `LayrzWorkspaceTab.closable` lets a specific tab (e.g. a pinned "home" tab) never render a close affordance.
- **Labels are not selectable body text**: a tab's label sits under a `SelectionContainer.disabled` ancestor so it can't be drag-selected.
- **Geometry never changes with interaction state (D15)** — hover, focus, and active states vary only fill colour, label colour, and border.
- **Accessibility**: each tab is a `Semantics(button: true, selected: ...)` node; the close (×) and new-tab (+) affordances are independently labeled and focusable; the split divider exposes an adjustable (`slider: true`) semantics node. The strip supports arrow-key traversal (Left/Right) between tabs and Enter/Space to activate the focused one.

---

## API Structure

### `LayrzWorkspaceTabs`

```dart
class LayrzWorkspaceTabs extends StatefulWidget {
  /// The tabs to render, in display order.
  final List<LayrzWorkspaceTab> tabs;

  /// The id of the currently active tab. Must match one of `tabs`' `id`
  /// values for a tab to render as active.
  final String activeId;

  /// Called with a tab's id when the user activates it, by tap or keyboard.
  final ValueChanged<String> onTabSelected;

  /// Called with a tab's id when the user presses its close (×) affordance.
  /// `null` hides every tab's close affordance regardless of `closable`.
  final ValueChanged<String>? onTabClosed;

  /// Called when the user presses the new-tab (+) affordance.
  /// `null` hides the affordance entirely.
  final VoidCallback? onNewTab;

  /// Called with `(oldIndex, newIndex)` when the user drags a tab to a new
  /// position. `null` disables drag-to-reorder.
  final void Function(int oldIndex, int newIndex)? onReorder;

  const LayrzWorkspaceTabs({
    super.key,
    required this.tabs,
    required this.activeId,
    required this.onTabSelected,
    this.onTabClosed,
    this.onNewTab,
    this.onReorder,
  });
}
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tabs` | `List<LayrzWorkspaceTab>` | required | The tabs to render, in display order. |
| `activeId` | `String` | required | The id of the currently active tab. If it matches none of `tabs`, no tab renders as active and the panel renders empty with an unbroken border. |
| `onTabSelected` | `ValueChanged<String>` | required | Called with a tab's id when the user activates it, by tap or by Enter/Space on the focused tab. |
| `onTabClosed` | `ValueChanged<String>?` | `null` | Called with a tab's id when the user presses its close (×). `null` hides every tab's close affordance regardless of each tab's own `closable` value. |
| `onNewTab` | `VoidCallback?` | `null` | Called when the user presses the new-tab (+) affordance. `null` hides the affordance entirely. |
| `onReorder` | `void Function(int oldIndex, int newIndex)?` | `null` | Called when the user drags a tab to a new position. `null` disables drag-to-reorder — tabs remain tappable but not draggable. |

### `LayrzWorkspaceTab`

The immutable descriptor for a single tab. It now owns its own content through `left`/`right`, in addition to identity and presentation data.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `id` | `String` | required | Stable unique identity, passed back through every callback. Never derive this from `label`. |
| `label` | `String` | required | The tab's visible label text. |
| `left` | `Widget` | required | **New.** The tab's primary content pane, rendered in the connected panel whenever this tab is active. |
| `icon` | `IconData?` | `null` | An optional leading icon before `label`, acting as a favicon-equivalent. |
| `closable` | `bool` | `true` | Whether this tab shows a close (×) affordance. `false` means this specific tab never renders one and never emits `onTabClosed`, even when the strip's own handler is set. |
| `right` | `Widget?` | `null` | **New.** An optional secondary content pane. Non-null puts this tab into split view — `left` and `right` side-by-side behind a resizable divider. `null` (default) means `left` fills the panel alone. |

`LayrzWorkspaceTab` also provides `copyWith(...)`, an `isSplit` getter (`right != null`), and value equality (`==`/`hashCode`) over all six fields.

---

## Layout

`LayrzWorkspaceTabs` builds:

```dart
Column(
  children: [
    /* strip -- intrinsic height */,
    Expanded(child: /* connected panel */),
  ],
)
```

The strip takes its natural height; the panel **expands to fill whatever height remains**. This means `LayrzWorkspaceTabs` expects a bounded-height ancestor — typically a full page body (itself inside a `Column`'s own `Expanded`, or any layout that gives its child a fixed or constrained height) — the same way a browser's own tab/content region fills its window. Placing it inside an unbounded-height ancestor (a bare `SingleChildScrollView`, for instance) is the caller's responsibility to avoid, exactly as for any other `Expanded`-based widget.

```dart
// A typical full-screen host:
Scaffold-equivalent-body: SizedBox.expand(
  child: LayrzWorkspaceTabs(/* ... */),
)
```

---

## Connected Border

The active tab and the content card read as **one connected surface with a single continuous outline** — not two shapes that abut. A single painter, `LayrzWorkspaceSilhouettePainter`, owns the whole thing:

- It builds **one `Path`** = the card's rounded-rectangle perimeter with the active tab's bump spliced into its top edge (`extendWithPath`). The tab bump segment comes from the same `buildWorkspaceTabBumpPath` helper an inactive tab's own `LayrzWorkspaceTabChromePainter` uses, so the active bump and every inactive tab share one geometry.
- The whole path is **filled once** with `sf1` and **stroked once** with `tokens.colors.primary.shade500` at `1.5`px — so the outline is one clear line marking the active content, and the tab's interior is continuous with the card's (nothing is drawn across the tab's open bottom).
- **Straight sides, no outward shoulder** (`shoulderRadius: 0`): the tab's sides run straight down to meet the card's top edge. An outward-flaring shoulder produced an awkward "ear" at the junction, so it was dropped.
- The whole silhouette is inset by half the stroke width so the outline paints at a **consistent width on every edge** (a path drawn at the canvas edge would clip half its stroke).

**Two layers, so nothing crops the border.** `LayrzWorkspaceTabs` paints the silhouette **twice**: a fill-and-stroke copy *beneath* the tab strip (so the `sf1` fill sits behind the tab labels and card content), and a `strokeOnly` copy *above* the strip. The top stroke-only layer keeps the active tab's border from being covered by an adjacent inactive tab's opaque fill. Both layers build the identical path, so the strokes coincide exactly.

`LayrzWorkspaceTabs` resolves the active tab's on-screen position via the tab strip's `RenderBox` (reported after every layout pass) and translates it into the silhouette's local coordinates (`tabLeft`/`tabRight`/`tabTop`/`tabHeight`). When no tab is active, the silhouette falls back to an unbroken rounded-rectangle card with no bump. The strip itself paints **no background of its own** — the `sf2` browser frame (an outer rounded `DecoratedBox`) shows behind the tabs, and the silhouette shows through beneath the active tab.

---

## Split View

Give a tab a non-null `right` to put it into split view:

```dart
LayrzWorkspaceTab(
  id: 'report-1',
  label: 'Q3 Report',
  left: ReportDocumentPane(),
  right: ReportNotesPane(),
)
```

The panel then renders `left` and `right` side-by-side (`LayrzWorkspaceSplitView`), separated by a **draggable vertical divider** the user can drag to resize the split ratio (default 50/50). The divider clamps every drag so neither pane shrinks below `kLayrzWorkspaceSplitMinPaneExtent` (160px) — a fast or large drag cannot collapse a pane past its minimum in one jump.

The divider is pointer-driven (`Listener`, not a Material slider) and exposes an adjustable semantics node: `Semantics(slider: true, label: 'Resize split', value: '<n>%', onIncrease, onDecrease)`. Per D15, only the divider's fill colour changes on hover/drag — never its size.

**Split ratio scope**: the ratio is a single value held by `LayrzWorkspaceTabs`' own state, **not persisted per tab id** — switching the active tab away and back resets it to 50/50. This is a deliberate v1 scope choice; per-tab ratio memory is a natural future enhancement.

A tab with `right == null` renders no divider — `left` fills the whole panel.

---

## The Close (×) Affordance

Unchanged from the prior revision. The close button is controlled by two independent things:

1. **The strip's own `onTabClosed`** — `null` hides the close affordance on every tab, full stop.
2. **Each tab's own `closable`** — `false` hides the close affordance on that one tab only, even while `onTabClosed` is set for the rest of the strip.

When both allow it, the × renders **always**, at a fixed position in the tab's layout.

```dart
LayrzWorkspaceTabs(
  tabs: [
    LayrzWorkspaceTab(id: 'home', label: 'Home', closable: false, left: HomePane()), // never shows a ×
    LayrzWorkspaceTab(id: 'doc-1', label: 'Report.pdf', left: DocumentPane(id: 'doc-1')),
  ],
  activeId: 'home',
  onTabSelected: (id) => setState(() => activeId = id),
  onTabClosed: (id) => setState(() => tabs.removeWhere((t) => t.id == id)),
)
```

---

## Chrome Shape

Unchanged from the prior revision. `LayrzWorkspaceTabChromePainter` paints each tab as a classic browser-tab silhouette:

- **Top-left and top-right corners curve inward** by a token-driven radius (`tokens.radius.r2`).
- **Bottom-left and bottom-right corners** run straight down to the baseline (`shoulderRadius: 0`) — the active tab's sides meet the card's top edge directly, sharing one geometry with the silhouette (see [Connected Border](#connected-border)).
- **The active tab's fill matches the content panel** (`tokens.colors.sf1`).
- Inactive tabs use a quieter fill (`tokens.colors.sf2`, or `tokens.colors.sf3` on hover).

---

## Reordering

Unchanged from the prior revision. Set `onReorder` to enable hand-rolled drag-to-reorder: pressing and dragging a tab reports `(oldIndex, newIndex)` live, as soon as the dragged tab's pointer position crosses a neighbour's centre. Leave `onReorder` as `null` to keep tabs tappable but not draggable.

---

## Keyboard Navigation

Unchanged from the prior revision:

- **Left / Right arrow**: moves a focus highlight between tabs without activating them.
- **Enter / Space**: activates whichever tab currently holds the focus highlight.

---

## Complete Usage Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class WorkspaceExample extends StatefulWidget {
  @override
  State<WorkspaceExample> createState() => _WorkspaceExampleState();
}

class _WorkspaceExampleState extends State<WorkspaceExample> {
  List<LayrzWorkspaceTab> _tabs = [
    LayrzWorkspaceTab(
      id: 'home',
      label: 'Home',
      closable: false,
      left: const HomePane(),
    ),
    LayrzWorkspaceTab(
      id: 'doc-1',
      label: 'Report.pdf',
      icon: MdiIcons.filePdfBox,
      // A non-null `right` puts this tab into a resizable split view.
      left: const ReportDocumentPane(),
      right: const ReportNotesPane(),
    ),
  ];
  String _activeId = 'home';

  @override
  Widget build(BuildContext context) {
    // LayrzWorkspaceTabs expands its panel to fill available height, so it
    // expects a bounded-height ancestor -- here, the page body itself.
    return SizedBox.expand(
      child: LayrzWorkspaceTabs(
        tabs: _tabs,
        activeId: _activeId,
        onTabSelected: (id) => setState(() => _activeId = id),
        onTabClosed: (id) => setState(() {
          _tabs = _tabs.where((t) => t.id != id).toList();
          if (_activeId == id && _tabs.isNotEmpty) _activeId = _tabs.first.id;
        }),
        onNewTab: () => setState(() {
          final id = 'doc-${_tabs.length}';
          _tabs = [..._tabs, LayrzWorkspaceTab(id: id, label: 'Untitled', left: const Placeholder())];
          _activeId = id;
        }),
        onReorder: (oldIndex, newIndex) => setState(() {
          final tab = _tabs.removeAt(oldIndex);
          _tabs.insert(newIndex, tab);
        }),
      ),
    );
  }
}
```

---

## Related

- [LayrzTabView](LayrzTabView) — the fixed, author-defined pill-tab component; use it instead when the tab set doesn't open/close/reorder at runtime
- [LayrzButton](LayrzButton) — related tappable-affordance conventions
- [LayrzTappable](LayrzTappable) — the hover/press primitive each tab item is built on
- [Design Tokens](Design-Tokens) — `radius.r1`/`r2`/`r3`, `colors.sf1`–`sf4`, `spacing.sp1`–`sp3` referenced above

---

**Last updated**: 2026-09-09
**Related documents**: [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), [`LayrzWorkspaceTabs spec`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/layrz-workspace-tabs-spec.md)
