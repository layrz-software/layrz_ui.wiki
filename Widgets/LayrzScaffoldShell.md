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
- **Caller-owned row tap, caller-driven detail content**: the shell does not open anything on tap by itself. `onItemTap` fires when a row is tapped and the caller decides what happens next — typically calling `LayrzScaffoldController.open` with a builder for that item's detail content. A row with no `onItemTap` is inert (no detail pane, no highlight change).
- **State is caller-owned**: `LayrzScaffoldController` (non-generic) holds the opened item's key and its detail content builder. The consumer creates, owns, and disposes the controller.
- **Foldable-hinge awareness**: on a device reporting a genuine vertical fold/hinge, the shell can force a side-by-side split at the seam, independent of the breakpoint band — see [Foldable (hinge-aware)](#foldable-hinge-aware) below.

---

## API Structure

### Core Constructor

```dart
class LayrzScaffoldShell<T> extends StatefulWidget {
  /// The items to display in the list.
  final List<LayrzScaffoldItem<T>> items;

  /// Called when a list row is tapped.
  ///
  /// The shell does not open the detail pane on tap by itself — the caller
  /// decides what happens, typically by opening the detail pane for the
  /// tapped item's own content:
  ///
  /// ```dart
  /// onItemTap: (item) => controller.open(key: item.key, builder: (_) => Detail(item.item)),
  /// ```
  ///
  /// Leaving this null makes rows inert on tap (no detail pane, no highlight
  /// change) — useful for a purely informational list. Defaults to null.
  final void Function(LayrzScaffoldItem<T> item)? onItemTap;

  /// Controller for managing the opened item.
  ///
  /// The consumer creates, owns, and disposes this controller. Detail
  /// content is opened via [LayrzScaffoldController.open] (which takes the
  /// content `builder` and an optional `key`) and closed via
  /// [LayrzScaffoldController.close].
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
    this.onItemTap,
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

  /// The builder for the currently opened detail content, or null when the
  /// detail pane is closed. Rendered directly by the shell's detail pane
  /// (both the wide-layout side-by-side pane and the narrow-layout modal
  /// sheet) instead of the shell resolving [openedKey] against its items.
  WidgetBuilder? get openedBuilder => _openedBuilder;

  /// Whether the detail pane is currently open.
  ///
  /// Defined by [openedBuilder], not [openedKey]: since [key] is optional on
  /// [open], a "create new item" flow can open with a builder and no key at
  /// all (nothing to highlight in the list) and still read as open.
  bool get isOpen => _openedBuilder != null;

  /// The number of items in the unfiltered item list, as a [ValueListenable].
  ///
  /// The length of the shell's full `items` list, independent of any search
  /// filter. `0` until the shell has completed its first filter computation.
  ValueListenable<int> get totalCount => _totalCount;

  /// The number of items currently shown after the active search filter, as
  /// a [ValueListenable].
  ///
  /// With no search text this equals [totalCount]; with a search active it
  /// is the count of matching items. Useful for an "N of M" results label —
  /// wrap it in a `ValueListenableBuilder` to rebuild only on count changes.
  ValueListenable<int> get filteredCount => _filteredCount;

  /// Opens the detail pane with the given detail content [builder],
  /// optionally highlighting the list row at [key].
  ///
  /// [key] is optional and need not match any item in `items` — omitting it
  /// opens a detail pane with no row highlighted, which is what a
  /// "create new item" flow needs.
  void open({required WidgetBuilder builder, Key? key}) { /* ... */ }

  /// Closes the detail pane. No-op if already closed.
  void close() { /* ... */ }

  /// Creates a new [LayrzScaffoldController] with an optional initial opened key.
  LayrzScaffoldController({Key? initialOpenedKey});
}
```

**Ownership:** the consuming app creates and disposes the controller; the shell listens and rebuilds. The shell does **not** dispose the controller it receives.

**Item counts:** `totalCount` and `filteredCount` mirror `LayrzTableController`'s `totalCount`/`visibleCount` pair, driven by the shell's list panel as it filters. There is no "selected count" here — `LayrzScaffoldShell` has no multiselect, only a single opened item.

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
    onItemTap: (item) => _controller.open(
      key: item.key,
      builder: (_) => LayrzDetailScaffold(
        title: Text(item.item.name, style: context.tokens.typography.headline),
        body: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text('Email: ${item.item.email}'),
            Text('Phone: ${item.item.phone}'),
          ],
        ),
      ),
    ),
  );
}
```

[LayrzDetailScaffold](LayrzDetailScaffold) is the recommended widget to return from `builder` — it
gives detail content the same pinned-title/scrollable-body/pinned-actions shape as `LayrzDialog`, and
adapts on its own between the wide side-by-side pane and the narrow modal sheet. Returning any other
widget from `builder` works too; the shell's detail pane does not require `LayrzDetailScaffold`
specifically.

### Tapping a Row

Tapping a row calls `onItemTap` with the tapped `LayrzScaffoldItem<T>` — the shell itself does not
open anything. The caller decides what happens, typically calling `LayrzScaffoldController.open` with
a `builder` for that item's detail content and (optionally) its `key` to highlight the row:

```dart
final controller = LayrzScaffoldController();

LayrzScaffoldShell<User>(
  controller: controller,
  onItemTap: (item) => controller.open(
    key: item.key,
    builder: (_) => LayrzDetailScaffold(
      title: Text(item.item.name),
      body: Text('Email: ${item.item.email}'),
    ),
  ),
  // ...
);

// Elsewhere, e.g. to know the opened item without waiting for the builder to run:
ListenableBuilder(
  listenable: controller,
  builder: (context, _) {
    final openedKey = controller.openedKey;
    // ...
  },
);
```

Leaving `onItemTap` null makes every row inert on tap — no detail pane opens, no row highlights.
A row with `onItemTap` set but that calls something other than `controller.open` (e.g. only a
side-effect, no detail content) is equally valid; the shell has no opinion on what `onItemTap` does.

### "Create New" Detail (No List Item)

Because `key` is optional on `LayrzScaffoldController.open`, a detail pane can be opened with no
corresponding row — the canonical shape for a "create new item" flow, usually triggered from
somewhere other than a row tap (e.g. a toolbar button):

```dart
LayrzButton.save(
  labelText: 'New User',
  onTap: () => controller.open(
    // No `key:` — no row highlights, since there is no item yet to key against.
    builder: (_) => LayrzDetailScaffold(
      title: const Text('New User'),
      body: _NewUserForm(onSave: (user) { /* ... */ }),
    ),
  ),
),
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

## Migration: `onDetailsBuild` → `onItemTap` + `open(builder:)`

The shell's detail API changed from a shell-driven callback to a caller-owned tap + open model:

| Before | After |
|---|---|
| `onDetailsBuild: (T item) => Widget` | `onItemTap: (LayrzScaffoldItem<T> item) => void` |
| Shell resolved `openedKey` back to an item and called `onDetailsBuild` internally | Caller calls `controller.open(builder: ..., key: item.key)` explicitly from `onItemTap` |
| `LayrzScaffoldController.open(Key key)` | `LayrzScaffoldController.open({required WidgetBuilder builder, Key? key})` |
| No way to open a detail pane with no matching row | `key` is optional — omit it for a "create new" detail with no list item |

To migrate:

```dart
// Before
LayrzScaffoldShell<User>(
  controller: controller,
  onDetailsBuild: (user) => UserDetail(user),
  // ...
)

// After
LayrzScaffoldShell<User>(
  controller: controller,
  onItemTap: (item) => controller.open(
    key: item.key,
    builder: (_) => UserDetail(item.item),
  ),
  // ...
)
```

Wrapping the migrated builder's content in [LayrzDetailScaffold](LayrzDetailScaffold) is recommended
but not required — see [Basic List-Detail](#basic-list-detail) above.

---

## Related

- [Component Catalog](Component-Catalog) (Maps Layrz scaffolds across all components)
- [Input Contract](Input-Contract) (Search field styling)
- [Theming](Theming) (Token system and customization)
- [LayrzBottomSheet](LayrzBottomSheet) (The narrow-band detail sheet's underlying surface)
- [LayrzDetailScaffold](LayrzDetailScaffold) (The recommended three-slot layout for detail content returned from `onItemTap`'s `open(builder:)`)
- **Repo**: [D37 — LayrzLayout and LayrzScaffoldShell Scope](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d37)
- **Repo**: [D8 — LayrzLayout Ships Exactly One Layout Design](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d8)
- **Repo**: [D73 — Foldable-Hinge-Aware LayrzScaffoldShell](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d73)

---

**Last updated**: 2026-09-11 — updated for the breaking detail API change: `onDetailsBuild` was
replaced by `onItemTap` (caller-owned row tap) plus `LayrzScaffoldController.open({required builder,
key})` (caller-driven detail content, with `key` now optional for a "create new" flow); documented the
new `totalCount`/`filteredCount` notifiers on `LayrzScaffoldController` and added a migration note.  
**Status**: Shipped
