# LayrzScaffoldShell

A generic, adaptive list-detail shell supporting two-pane desktop and single-pane mobile presentations. Container-driven via `LayoutBuilder` breakpoints. The shell owns list rendering and search filtering internally; the consumer owns the detail content and the opened-item state.

**Metadata**  
Mirrors: `ThemedScaffoldView` (layrz_theme)  
Phase: M5 (Layout, navigation, feedback)  
Domain: Scaffolds  
Primitive: Hand-rolled (two columns on desktop, single pane + modal sheet on mobile)  
**Status: Shipped.**

---

## Overview

`LayrzScaffoldShell<T>` is a generic scaffold for displaying a list and a detail view side-by-side (desktop) or as a modal sheet layered over the list (mobile). It is **not** a router or navigator; the consumer owns routing and the detail content, and owns the opened-item state via `LayrzScaffoldController`.

### Design Principles

- **Generic over item type `T`**: the list and detail view work with any domain object.
- **Container-driven presentations**: breakpoints resolve via `LayoutBuilder` constraints, not viewport dimensions. Allows responsive nesting in sub-windows.
- **Shell-owned filtering**: each `LayrzScaffoldItem` carries its own `searchableStrings`; the shell's internal list panel renders a search field (when `searchable` is true) and filters against those strings itself. The consumer does not filter and is not notified of the search text.
- **Item abstraction**: `LayrzScaffoldItem<T>` pairs an identity `key`, the underlying data `item`, a pre-built `tile` widget, and `searchableStrings` for filtering. There is no separate rich-text tile base class — the caller supplies any widget as `tile`.
- **Keyed selection**: rows are tracked by `LayrzScaffoldItem.key`, not by item instance, so selection survives the list being rebuilt with new instances (e.g. refetched from an API) as long as keys match.
- **State is caller-owned**: `LayrzScaffoldController` (non-generic) holds the opened item's key. The consumer creates, owns, and disposes the controller.
- **Foldable-hinge awareness**: on a device reporting a genuine vertical fold/hinge, the shell can force a side-by-side split at the seam, independent of the breakpoint band — see [Foldable (hinge-aware)](#foldable-hinge-aware) below.

---

## API Structure

### Core Constructor

```dart
class LayrzScaffoldShell<T> extends StatefulWidget {
  /// The items to display in the list.
  final List<LayrzScaffoldItem<T>> items;

  /// Callback to build the detail content for an opened item.
  ///
  /// Called with the opened item's underlying data [T] (resolved from
  /// [LayrzScaffoldController.openedKey] back to its item). The detail
  /// area is opaque to the shell; the consumer owns the entire layout.
  final Widget Function(T) onDetailsBuild;

  /// Controller for managing the opened item.
  ///
  /// The consumer creates, owns, and disposes this controller. It holds
  /// [LayrzScaffoldController.openedKey], which the shell sets when a list
  /// row is tapped, and exposes [LayrzScaffoldController.isOpen],
  /// [LayrzScaffoldController.open], and [LayrzScaffoldController.close].
  final LayrzScaffoldController controller;

  /// Optional footer widget for the list panel.
  final Widget? footer;

  /// Whether the search field is visible.
  ///
  /// Defaults to true. Filtering against [LayrzScaffoldItem.searchableStrings]
  /// happens inside the shell's own list panel — the consumer is not notified
  /// of the search text and does not filter [items] itself.
  final bool searchable;

  /// Optional title widget rendered above the search field in the list panel.
  final Widget? title;

  /// The item extent for the list panel, i.e. the height of each row.
  final double itemExtent;

  /// Optional widget to display when the list is empty.
  ///
  /// If null, a localized default message is displayed.
  final Widget? emptyState;

  /// Creates a new [LayrzScaffoldShell].
  const LayrzScaffoldShell({
    super.key,
    required this.items,
    required this.onDetailsBuild,
    required this.controller,
    this.footer,
    this.searchable = true,
    this.title,
    required this.itemExtent,
    this.emptyState,
  });

  @override
  State<LayrzScaffoldShell<T>> createState() => _LayrzScaffoldShellState<T>();
}
```

---

## LayrzScaffoldItem

Each entry in `items` wraps the caller's domain object with an identity key, a pre-built tile widget, and search metadata.

```dart
class LayrzScaffoldItem<T> {
  /// The unique identity key for this item.
  ///
  /// Used to track selection state independently of the item's data instance.
  /// When the list is rebuilt with new item instances (e.g. refetched from an
  /// API), the selection state persists if the key remains the same.
  final Key key;

  /// The underlying data item represented by this scaffold item.
  final T item;

  /// The widget to display for this scaffold item in the list.
  final Widget tile;

  /// The set of strings that can be searched to find this item.
  ///
  /// Matched case-insensitively as substrings. An empty set makes the item
  /// unsearchable. Defaults to the empty set.
  final Set<String> searchableStrings;

  const LayrzScaffoldItem({
    required this.key,
    required this.item,
    required this.tile,
    this.searchableStrings = const {},
  });
}
```

There is no separate rich-text tile base class (`LayrzScaffoldTile`) — `tile` accepts any widget, so the caller builds its own row presentation directly.

---

## LayrzScaffoldController

A non-generic `ChangeNotifier` tracking selection **by item key**, not by item instance — so selection survives the list being rebuilt with new instances (e.g. refetched from an API) as long as the keys match.

```dart
class LayrzScaffoldController extends ChangeNotifier {
  /// The key of the currently opened item, or null when the detail pane is closed.
  Key? get openedKey => _openedKey;

  /// Whether the detail pane is currently open (i.e. [openedKey] is non-null).
  bool get isOpen => _openedKey != null;

  /// Opens the detail pane with the item at the given key. No-op if already open on that key.
  void open(Key key) { /* ... */ }

  /// Closes the detail pane. No-op if already closed.
  void close() { /* ... */ }

  /// Creates a new [LayrzScaffoldController] with an optional initial opened key.
  LayrzScaffoldController({Key? initialOpenedKey});
}
```

**Ownership:** the consuming app creates and disposes the controller; the shell listens and rebuilds. The shell does **not** dispose the controller it receives.

---

## Presentations

### Expanded (md/lg/xl)

- **List pane**: Left side, a fixed **300px** width (`ListPanel`'s `width` parameter, `list_panel.dart`; defaults to `300` when not overridden — a fold-aware split is the one caller that overrides it, sizing the leading pane to the mapped hinge position instead, see [Foldable (hinge-aware)](#foldable-hinge-aware) below)
- **Detail pane**: Right side, grows to fill remaining space
- **Both panes visible simultaneously**
- **Selecting a row in the list updates the detail pane without navigation**

### Foldable (hinge-aware)

On a device reporting a usable `DisplayFeature` (a physical fold or hinge), the shell may split its
panes **on that seam** instead of following `md`/`sm` band rules — see decision
[D73](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d73) for the
full reasoning. `resolveFoldSplit` (`lib/src/scaffold/src/fold_split.dart`) decides through exactly
**three gates**, all of which must pass before the shell's layout changes at all:

1. **Axis.** Only a **vertical** seam (taller than it is wide, splitting content left/right) ever
   produces a split. A horizontal seam is classified and then unconditionally rejected —
   `resolveFoldSplit` returns `null` for it, and the shell falls through to its ordinary
   `bandAt(constraints.maxWidth)` behavior exactly as if no `DisplayFeature` had been reported at all.
   The seam's axis follows device rotation, which this feature never locks.
2. **Minimum shell height.** `kLayrzFoldMinSplitHeight = 480.0`. A vertical seam only splits when the
   shell's own height clears this threshold — a distinct, main-axis concern from `minPaneExtent`'s
   cross-axis pane-width guard. A deliberate side effect: the keyboard opening shrinks the shell below
   480dp, so **the split disappears on its own** the moment the keyboard opens, with no keyboard-aware
   code anywhere in the fold path.
3. **Seam selection.** When several vertical seams qualify at once (the Galaxy Z TriFold, shipped
   hardware, reports two), the one whose leading extent lands nearest `kLayrzFoldPreferredListFraction
   = 1/3` of the shell's width wins; the remaining seam is absorbed into the detail pane and only one
   divider is ever drawn. Ties break toward the leading-most seam, deterministically — the result is
   order-independent by construction, not a first-match.

| Device / orientation | Seam axis | Outcome |
| --- | --- | --- |
| Z Fold, portrait (unfolded) | Vertical | Splits — this is what fixes the ~904dp width sitting below the 960dp `sm`→`md` threshold |
| Z Flip, landscape (rotated) | Vertical | Splits — panes measured genuinely asymmetric, 282.9dp / 502.9dp |
| Z Flip, portrait (flat-open) | Horizontal | No split — falls through to `bandAt`'s narrow list+sheet |
| Z Fold, landscape (rotated) | Horizontal | No split — falls through to `bandAt`'s wide side-by-side or narrow presentation |

- **Panes may be asymmetric — the divider sits at the true mapped seam, not the midpoint.** Hinge
  bounds are reported in whole-view coordinates, already in **logical pixels** (never divide by device
  pixel ratio), and are mapped into the shell's own local box via a `RenderBox` walk before anything is
  measured against them. Under `LayrzLayout`'s 178px rail plus its top bar, treating view-space bounds
  as already local misplaces the divider by a measured **49.9dp** in portrait and **110.0dp** in
  landscape on a Galaxy Z Flip 3 — and in that landscape case the correct split is genuinely **282.9dp
  / 502.9dp**, not 50/50, because the rail has already consumed part of the physical leading pane. The
  list pane is not forced to its usual fixed width in this mode.
- **`cutout` features are always ignored.** A real Galaxy Z Flip 3 reports a camera cutout as its own
  `DisplayFeature` (measured at `LTRB(192, 0, 219, 36)`); splitting the shell's content there would be
  a bug, not a fold-aware layout, so only `fold` and `hinge` feature types are ever considered.
- **`postureHalfOpened` is supported, treated exactly like `postureFlat`.** `resolveFoldSplit` does not
  filter on posture at all. A Pixel 10 Pro Fold emulator boots directly into `postureHalfOpened` with a
  viewport identical to `postureFlat` in every measured respect but the enum value; excluding it would
  have silently sent that device back to the narrow layout.
- **A horizontal seam never stacks the panes.** An earlier design stacked list above detail on a
  horizontal seam and promoted the detail into a `LayrzBottomSheet` when the keyboard opened — both
  were built, tested on real hardware, and deleted: the promotion destroyed the focus that had opened
  the keyboard, closing it, reverting the promotion, and reopening the keyboard in an endless loop. See
  D73 for the full account, including why the height gate above made that mechanism unnecessary.
- **Selection survives every presentation change**, fold-driven or not — appearing, disappearing, or
  changing axis never loses `LayrzScaffoldController.openedKey`, following the same discipline that
  already preserves selection across an ordinary narrow↔wide breakpoint crossing.
- This presentation is fully live: it re-resolves on every rebuild and reacts to a fold appearing or
  disappearing, a posture change, or a rotation, the same as the shell already reacts to `bandAt`.

### Narrow (sm/xs)

- **List pane always visible**: The list is never hidden or replaced
- **Detail in modal sheet**: Opening an item presents the detail in a [LayrzBottomSheet](LayrzBottomSheet) layered over the still-visible list
- **Dismissing the sheet**: A barrier tap, drag-to-dismiss, or system back all close the controller, de-highlighting the list row — unless the shell itself initiated the dismissal for a band-transition reason (see below), in which case the selection is preserved
- **Selection persistence**: Selection survives a breakpoint crossing (narrow → wide pops the sheet but keeps the detail; wide → narrow auto-opens the sheet for the already-selected item)
- **Navigator requirement**: The narrow band pushes a route on the **root** Navigator (`useRootNavigator: true`), so the shell requires a `Navigator` ancestor (e.g. inside `LayrzApp`). A debug assert fires if missing; no release crash. Presenting on the root navigator (rather than the nearest one) matters under a `go_router` `ShellRoute`, which builds its own nested `Navigator` for the routes it hosts — pushing to the root instead keeps the sheet's `Overlay` entry genuinely outside the page's own `LayrzLayout` chrome and selection scope

---

## Usage Examples

### Basic List-Detail

```dart
@override
Widget build(BuildContext context) {
  return LayrzScaffoldShell<User>(
    controller: _controller,
    itemExtent: 56,
    items: _users
        .map(
          (user) => LayrzScaffoldItem<User>(
            key: ValueKey(user.id),
            item: user,
            tile: ListTileLikeRow(title: user.name, subtitle: user.email),
            searchableStrings: {user.name, user.email},
          ),
        )
        .toList(),
    onDetailsBuild: (user) => Column(
      children: [
        Text(user.name, style: tokens.typography.h6),
        Text('Email: ${user.email}'),
        Text('Phone: ${user.phone}'),
      ],
    ),
  );
}
```

### Tapping a Row

The shell does not expose an `onTap`/`onBuild` callback for row selection — tapping a row calls
`LayrzScaffoldController.open(key)` internally, driven by the item's own `key`. The consumer reacts
to selection changes by listening to the controller (e.g. via `ListenableBuilder` or `AnimatedBuilder`)
if it needs to know which item is open outside of `onDetailsBuild`.

```dart
final controller = LayrzScaffoldController();

// Elsewhere, e.g. to know the opened item without waiting for onDetailsBuild:
ListenableBuilder(
  listenable: controller,
  builder: (context, _) {
    final openedKey = controller.openedKey;
    // ...
  },
);
```

---

## Accessibility

- **Screen readers**: Each row's semantics come from whatever `Widget` the caller supplies as `tile` — the shell adds no separate announcement layer of its own beyond the tappable row semantics.
- **Detail pane content is independently selectable**: `DetailPane` wraps its content in its own `SelectableRegion`, scoped so a selection there cannot reach the page behind it — in both the side-by-side (expanded) layout and the narrow sheet presentation alike.

---

## Constraints and Limitations

- **No automatic grouping**: Consumer provides a flat list; grouping is done externally.
- **No built-in sorting**: Consumers sort before passing `items`.
- **No detail-pane tabs, docked inspector, or breadcrumbs**: Consumer owns the entire detail area.
- **Navigator requirement**: Narrow band (sm/xs) requires a `Navigator` ancestor; missing one fires a debug assert and renders only the list without detail capability.
- **No automatic state restoration**: App backgrounding does not preserve sheet scroll or selection; consumer owns restoration via its own persistence layer.
- **Search is shell-owned and not customizable**: filtering matches `LayrzScaffoldItem.searchableStrings` with a fixed case-insensitive substring rule; there is no `filter` callback and no way for the consumer to intercept the query.

---

## Related

- [Component Catalog](Component-Catalog) (Maps Layrz scaffolds across all components)
- [Input Contract](Input-Contract) (Search field styling)
- [Theming](Theming) (Token system and customization)
- [LayrzBottomSheet](LayrzBottomSheet) (The narrow-band detail sheet's underlying surface)
- **Repo**: [D37 — LayrzLayout and LayrzScaffoldShell Scope](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d37)
- **Repo**: [D8 — LayrzLayout Ships Exactly One Layout Design](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d8)
- **Repo**: [D73 — Foldable-Hinge-Aware LayrzScaffoldShell](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d73)

---

**Last updated**: 2026-09-03 (DESIGN-158) — rewrote the API sections to match the shipped code: removed the fictional `onBuild`/`onSearch` callbacks and the generic `LayrzScaffoldController<T>`, the fictional `LayrzScaffoldTile`/`LayrzScaffoldValueTile` rich-text abstraction, and corrected the constructor to `onDetailsBuild` + non-generic `LayrzScaffoldController`; documented the real `LayrzScaffoldItem` shape (`key`, `item`, `tile`, `searchableStrings`) and that filtering is shell-owned, not consumer-owned.  
**Status**: Shipped
