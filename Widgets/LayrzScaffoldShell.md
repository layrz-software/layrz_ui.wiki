# LayrzScaffoldShell

A generic, adaptive list-detail shell supporting two-pane desktop and single-pane mobile presentations. Container-driven via `LayoutBuilder` breakpoints. Consumer owns filtering, detail header, and state management.

**Metadata**  
Mirrors: `ThemedScaffoldView` (layrz_theme)  
Phase: M5 (Layout, navigation, feedback)  
Domain: Scaffolds  
Primitive: Hand-rolled (two columns on desktop, single pane with back affordance on mobile)  
**Status: Confirmed scope (D37).**

---

## Overview

`LayrzScaffoldShell<T>` is a generic scaffold for displaying a list and a detail view side-by-side (desktop) or toggled (mobile). It is **not** a router or navigator; the consumer owns routing, state management, and filtering.

### Design Principles

- **Generic over item type `T`**: Lists and detail views work with any domain object.
- **Container-driven presentations**: Breakpoints resolve via `LayoutBuilder` constraints, not viewport dimensions. Allows responsive nesting in sub-windows.
- **Consumer-owned filtering**: The shell reports search text via `onSearch(String)` callback; the consumer filters and returns the new list. The shell does not filter.
- **Tile abstraction**: `LayrzScaffoldTile` is an abstract base class with `titleRichText`, `subtitleRichText`, and `actions` getters. Consumers subclass it or use the provided `LayrzScaffoldValueTile` for simple cases.
- **No tile keying**: Rows are not keyed by tile; consumer owns key strategy.
- **State is caller-owned**: `LayrzScaffoldController<T>` holds the opened item. Consumer creates, owns, and disposes the controller.

---

## API Structure

### Core Constructor

```dart
class LayrzScaffoldShell<T> extends StatefulWidget {
  /// The items to display in the list. Each entry wraps the caller's domain
  /// object [T] with a key and the searchable strings the list panel filters
  /// against — see [LayrzScaffoldItem].
  final List<LayrzScaffoldItem<T>> items;

  /// Callback to build the detail content for an opened item.
  ///
  /// Called with the currently selected item's value (resolved from
  /// [LayrzScaffoldController.openedKey] back to its item). The detail area
  /// is opaque to the shell; the consumer owns the entire layout.
  final Widget Function(T) onDetailsBuild;

  /// Controller for managing the opened item.
  ///
  /// The consumer creates, owns, and disposes this controller. It holds
  /// [LayrzScaffoldController.openedKey], which the shell toggles when a list
  /// row is tapped, and exposes [LayrzScaffoldController.isOpen],
  /// [LayrzScaffoldController.open], and [LayrzScaffoldController.close].
  final LayrzScaffoldController controller;

  /// Optional footer widget for the list panel.
  final Widget? footer;

  /// Whether the search field is visible.
  ///
  /// Defaults to true.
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

## LayrzScaffoldController

A `ChangeNotifier` tracking selection **by item key**, not by item instance — so selection survives
the list being rebuilt with new instances (e.g. refetched from an API) as long as the keys match.

```dart
class LayrzScaffoldController extends ChangeNotifier {
  /// The key of the currently opened item, or null when the detail pane is closed.
  Key? get openedKey => _openedKey;

  /// Whether the detail pane is currently open (i.e. [openedKey] is non-null).
  bool get isOpen => _openedKey != null;

  /// Opens the detail pane with the item at the given key. No-op if already open.
  void open(Key key) { /* ... */ }

  /// Closes the detail pane. No-op if already closed.
  void close() { /* ... */ }
}
```

**Ownership:** the consuming app creates and disposes the controller; the shell listens and rebuilds.
The shell does **not** dispose the controller it receives, and remains functional (does not throw) if
the controller is disposed out from under it.

---

## LayrzScaffoldTile Abstraction

An abstract base class describing a list row.

```dart
abstract class LayrzScaffoldTile {
  /// The primary text for this row, rendered as a [RichText].
  RichText get titleRichText;

  /// Secondary text for this row, rendered as a [RichText]. Nullable.
  RichText? get subtitleRichText => null;

  /// Optional action buttons or icons to display on the right side of the row.
  /// List of [LayrzButton] or similar.
  List<Widget> get actions => const [];
}
```

### LayrzScaffoldValueTile

A concrete implementation for simple cases.

```dart
class LayrzScaffoldValueTile extends LayrzScaffoldTile {
  /// Primary text.
  final String title;

  /// Secondary text (optional).
  final String? subtitle;

  /// Action buttons (optional).
  final List<Widget> actions;

  /// Equality override for precise change detection.
  @override
  bool operator ==(Object other) => identical(this, other) ||
      other is LayrzScaffoldValueTile &&
          title == other.title &&
          subtitle == other.subtitle &&
          actions.length == other.actions.length;

  @override
  int get hashCode => Object.hash(title, subtitle, actions.length);

  const LayrzScaffoldValueTile({
    required this.title,
    this.subtitle,
    this.actions = const [],
  });

  @override
  RichText get titleRichText => RichText(
    text: TextSpan(text: title),
  );

  @override
  RichText? get subtitleRichText => subtitle == null
      ? null
      : RichText(text: TextSpan(text: subtitle));
}
```

---

## Presentations

### Expanded (md/lg/xl)

- **List pane**: Left side, a fixed **300px** width (`ListPanel`'s `width` parameter, `list_panel.dart:117`; defaults to `300` when not overridden — a fold-aware split is the one caller that overrides it, sizing the leading pane to the mapped hinge position instead, see [Foldable (hinge-aware)](#foldable-hinge-aware) below)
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
- **Detail in modal sheet**: Opening an item presents the detail in a [LayrzBottomSheet](LayrzBottomSheet) layered over the still-visible list, initially occupying half the screen
- **Sheet defaults**: 50% initialSize, snaps to 50% and 95%, maxSize 95%, drag handle on
- **Dismissing the sheet**: Dragging the handle down past the 50% snap point, a barrier tap, Escape, or system back all call `controller.close()`, de-highlighting the list row
- **Selection persistence**: Selection survives a breakpoint crossing (narrow → wide pops the sheet but keeps the detail; wide → narrow auto-opens the sheet for the already-selected item)
- **Navigator requirement**: The narrow band now pushes a route, so the shell requires a `Navigator` ancestor (e.g. inside `LayrzApp`). A debug assert fires if missing; no release crash
- **Detail sheet is presented on the root navigator (`useRootNavigator: true`), not the nearest one.** This matters under a `go_router` `ShellRoute`, which builds its own nested `Navigator` for the routes it hosts. Presenting on that nested Navigator instead put the sheet's `Overlay` entry inside the page's own `LayrzLayout` `SelectableRegion` and bounded by `LayrzLayout`'s body rather than the full screen — with two consequences: a gesture on the sheet's own text could resolve against a list row on the page behind it instead of the sheet, and the sheet's barrier could not cover `LayrzLayout`'s own chrome (e.g. the narrow-mode top bar), so a tap there reached the chrome's controls instead of being blocked. Pushing to the root navigator puts the sheet genuinely above the app's chrome and outside the page's selection scope, fixing both.
- **Detail pane content is independently selectable.** `DetailPane` wraps its content in its own `SelectableRegion`, scoped so a selection there cannot reach the page behind it — in both the side-by-side (expanded) layout and the narrow sheet presentation alike.

---

## Usage Examples

### Basic List-Detail

```dart
@override
Widget build(BuildContext context) {
  return LayrzScaffoldShell<User>(
    controller: _controller,
    items: _users, // Filtered by consumer based on _searchQuery
    onBuild: (user) => LayrzScaffoldValueTile(
      title: user.name,
      subtitle: user.email,
    ),
    onDetailsBuild: (user) => Column(
      children: [
        Text(user.name, style: TextStyle(fontSize: 18)),
        Text('Email: ${user.email}'),
        Text('Phone: ${user.phone}'),
      ],
    ),
    onSearch: (query) => setState(() => _searchQuery = query),
  );
}
```

### Custom Tile with Rich Text

```dart
class UserTile extends LayrzScaffoldTile {
  final User user;

  UserTile(this.user);

  @override
  RichText get titleRichText => RichText(
    text: TextSpan(
      children: [
        TextSpan(text: user.name, style: TextStyle(fontWeight: FontWeight.bold)),
        TextSpan(text: ' (${user.role})', style: TextStyle(color: Colors.grey)),
      ],
    ),
  );

  @override
  RichText? get subtitleRichText => RichText(
    text: TextSpan(text: user.email),
  );

  @override
  bool operator ==(Object other) =>
      identical(this, other) ||
      other is UserTile &&
          user.id == other.user.id;

  @override
  int get hashCode => user.id.hashCode;
}

// Usage:
onBuild: (user) => UserTile(user),
```

### With Consumer-Owned Filtering

```dart
@override
Widget build(BuildContext context) {
  final filtered = _users.where(
    (user) => user.name.toLowerCase().contains(_searchQuery.toLowerCase()),
  ).toList();

  return LayrzScaffoldShell<User>(
    controller: _controller,
    items: filtered,
    onBuild: (user) => LayrzScaffoldValueTile(
      title: user.name,
      subtitle: user.email,
    ),
    onDetailsBuild: _buildUserDetail,
    onSearch: (query) => setState(() => _searchQuery = query),
  );
}
```

---

## Accessibility

- **Keyboard navigation**: Tab cycles through list rows; Enter selects; Arrow keys navigate
- **Screen readers**: Each row is announced with title and subtitle
- **Back affordance (mobile)**: Clear and reachable; no gesture confusion

---

## Constraints and Limitations

- **No automatic grouping**: Consumer provides a flat list; grouping is done externally
- **No built-in sorting**: Consumers sort before passing [items]
- **No detail-pane tabs, docked inspector, or breadcrumbs**: Consumer owns the entire detail area
- **Navigator requirement**: Narrow band (sm/xs) requires a `Navigator` ancestor; missing one fires a debug assert and renders only the list without detail capability
- **No automatic state restoration**: App backgrounding does not preserve sheet scroll or selection; consumer owns restoration via `StateNotifier` or equivalent
- **Sheet is not customizable**: Narrow band always uses [LayrzBottomSheet](LayrzBottomSheet) defaults; no public parameters control sheet size, snaps, or drag handle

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

**Last updated**: 2026-08-31  
**Status**: Implementation underway (M5)
