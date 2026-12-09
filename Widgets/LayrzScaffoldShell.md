# LayrzScaffoldShell

A generic, adaptive list-detail shell supporting a full-width table default and a two-pane split on desktop, and a single-pane mobile presentation. Container-driven via `LayoutBuilder` breakpoints. The shell owns list/table rendering and search filtering internally; the consumer owns the detail content and the opened-item state.

**Metadata**  
Mirrors: `ThemedScaffoldView` (layrz_theme)  
Phase: M5 (Layout, navigation, feedback)  
Domain: Scaffolds  
Primitive: Hand-rolled (full-width table / two-column split on desktop, single pane + modal sheet on mobile)  
**Status: Shipped.**

---

## Overview

`LayrzScaffoldShell<T>` is a generic scaffold for displaying a dataset as a full-width table, or a list and a detail view side-by-side (desktop, once an item is open), or as a modal sheet layered over the list (mobile). It is **not** a router or navigator; the consumer owns routing and the detail content, and owns the opened-item state via `LayrzScaffoldController`.

### Design Principles

- **Generic over item type `T`**: the list, table, and detail view work with any domain object.
- **Container-driven presentations**: breakpoints resolve via `LayoutBuilder` constraints, not viewport dimensions. Allows responsive nesting in sub-windows.
- **Table-first wide default (DESIGN-216)**: on a wide container with nothing open, the shell renders a full-width `LayrzTable` over `items`/`tableColumns` — a much denser scan surface than a list of tiles. Opening an item collapses the shell into the classic list-detail split; closing it (the app's own job, via `LayrzScaffoldController.close`) fades back to the table.
- **Shell-owned filtering**: each `LayrzScaffoldItem` carries its own `searchableStrings`; the shell's internal list panel renders a search field (when `searchable` is true) and filters against those strings itself. The consumer does not filter and is not notified of the search text. The wide-default table has its own independent search (`LayrzTable`'s own `canSearch`), driven by `tableController`.
- **Item abstraction**: `LayrzScaffoldItem<T>` pairs an identity `key`, the underlying data `item`, a pre-built `tile` widget, and `searchableStrings` for filtering. There is no separate rich-text tile base class — the caller supplies any widget as `tile`.
- **Keyed selection**: rows are tracked by `LayrzScaffoldItem.key`, not by item instance, so selection survives the list being rebuilt with new instances (e.g. refetched from an API) as long as keys match.
- **Caller-owned row/table-row tap, caller-driven detail content**: the shell does not open anything by itself. `onItemTap` fires when a list row is tapped, or when the wide-default table's built-in per-row open button is tapped, and the caller decides what happens next — typically calling `LayrzScaffoldController.open` with a builder for that item's detail content. A row with no `onItemTap` is inert (no detail pane, no highlight change), and the table's open button is inert too.
- **State is caller-owned**: `LayrzScaffoldController` (non-generic) holds the opened item's key and its detail content builder. The consumer creates, owns, and disposes the controller. `LayrzTableController<T>` for the wide-default table is likewise caller-owned — the shell never disposes it.

---

## API Structure

### Core Constructor

```dart
class LayrzScaffoldShell<T> extends StatefulWidget {
  /// The items to display in the list.
  final List<LayrzScaffoldItem<T>> items;

  /// Called when a list row (or the wide-default table's per-row open
  /// button) is activated.
  ///
  /// The shell never opens the detail pane by itself — the caller decides
  /// what happens, typically by opening the detail pane for the activated
  /// item's own content:
  ///
  /// ```dart
  /// onItemTap: (item) => controller.open(key: item.key, builder: (_) => Detail(item.item)),
  /// ```
  ///
  /// Leaving this null makes rows (and the table's open button) inert — no
  /// detail pane, no highlight change. Defaults to null.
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
  /// of the search text and does not filter [items] itself. Also passed
  /// straight through as the wide-default table's own `canSearch`.
  final bool searchable;

  /// The title widget rendered above the search field in the list panel.
  ///
  /// While an item is open on a wide container, the list panel's header
  /// renders this title with a leading close button that returns to the
  /// table; on narrow containers it renders as-is. Required.
  final Widget title;

  /// The item extent for the list panel, i.e. the height of each row.
  final double itemExtent;

  /// Optional widget to display when the list is empty.
  ///
  /// If null, a localized default message is displayed.
  final Widget? emptyState;

  /// The columns for the wide-default table view.
  ///
  /// On a wide container with nothing open, the shell renders a full-width
  /// `LayrzTable<T>` over `items` (unwrapped to their underlying data
  /// objects) and these columns. Required; ignored on the narrow layout.
  final List<LayrzColumn<T>> tableColumns;

  /// The controller for the wide-default table's own state — sort, search,
  /// column order/visibility, and selection.
  ///
  /// Passed straight through to the internal `LayrzTable`. Required, and
  /// **caller-owned**: the shell never disposes it.
  final LayrzTableController<T> tableController;

  /// The label (and accessibility/tooltip hint) for the wide-default
  /// table's built-in per-row "open" button.
  ///
  /// Defaults to null, which uses the localized `LayrzUiL10n.scaffoldOpenItem`
  /// ("Open item") default.
  final String? showActionLabel;

  /// Builds extra per-row actions for the wide-default table, for the row of
  /// `item`. They are pinned to the right of the table, after the built-in
  /// "open" button, which always stays first.
  ///
  /// Each row may return a different number of actions; the pinned column fits
  /// the row with the most. Defaults to null (the open button is the only
  /// pinned action).
  final List<LayrzTableAction> Function(T item)? tableActionsBuilder;

  /// Builds the caller's action buttons for the standardized multiselect
  /// action bar, called with the currently selected rows as a `List<T>`.
  ///
  /// **Providing this callback is what enables multiselect entirely.** Its
  /// mere presence (non-null) is passed straight through to the internal
  /// `LayrzTable`'s own `hasMultiselect` flag, drawing the checkbox column.
  /// The shell adds no selection callback of its own — read the current
  /// selection via `tableController.selection` (the same caller-owned
  /// controller already passed into the shell).
  ///
  /// Once that selection is non-empty, the shell additionally floats a
  /// bottom-center [LayrzScaffoldMultiselectBar] in the app's root overlay:
  /// a resolved "N selected" count label, a shell-owned clear button (wired
  /// to `tableController.clearSelection()`), then these buttons.
  ///
  /// **Table view only**: this has no effect on the narrow/compact
  /// single-pane layout, which renders the list panel, not `LayrzTable`.
  /// Defaults to `null`, which shows neither the checkbox column nor the bar.
  final List<LayrzButton> Function(List<T> selected)? multiselectActionsBuilder;

  /// Builds the "N selected" count label shown in the multiselect action bar.
  ///
  /// Copy is the caller's responsibility. Defaults to `null`, which falls
  /// back to a plain `'$count selected'` string (there is currently no
  /// `LayrzUiL10n` key for this copy).
  final String Function(int count)? multiselectCountLabel;

  /// The label for the shell-provided clear-selection button in the
  /// multiselect action bar.
  ///
  /// Defaults to `null`, which falls back to a plain `'Clear'` string
  /// (there is currently no `LayrzUiL10n` key for this copy either).
  final String? multiselectClearLabel;

  /// Creates a new [LayrzScaffoldShell].
  const LayrzScaffoldShell({
    super.key,
    required this.items,
    this.onItemTap,
    required this.controller,
    this.footer,
    this.searchable = true,
    required this.title,
    required this.itemExtent,
    this.emptyState,
    required this.tableColumns,
    required this.tableController,
    this.showActionLabel,
    this.tableActionsBuilder,
    this.multiselectActionsBuilder,
    this.multiselectCountLabel,
    this.multiselectClearLabel,
  });

  @override
  State<LayrzScaffoldShell<T>> createState() => _LayrzScaffoldShellState<T>();
}
```

`title`, `tableColumns`, and `tableController` are **required** — there is no list-only shell without a table default.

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

There is no separate rich-text tile base class (`LayrzScaffoldTile`) — `tile` accepts any widget, so the caller builds its own row presentation directly. There is no `actions` field — a per-row hover/swipe quick-actions strip is not part of this type; see [`LayrzScaffoldItem`](LayrzScaffoldItem) for the full field list.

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
  /// all (nothing to highlight in the list) and still read as open. This is
  /// also what the shell itself switches on to decide table-vs-split on a
  /// wide container.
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

**Item counts:** `totalCount` and `filteredCount` mirror `LayrzTableController`'s `totalCount`/`visibleCount` pair, driven by the shell's list panel as it filters. `LayrzScaffoldController` itself still tracks only the single opened item — the desktop table's **row selection** (enabled by `multiselectActionsBuilder`) is a separate concept, tracked entirely on `tableController.selection`, not here.

---

## Multiselect Action Bar

Providing `multiselectActionsBuilder` is what enables multiselect entirely — it draws the desktop table's checkbox column AND, once selection is non-empty, the standardized action bar — giving every consumer the same affordance without reimplementing it per screen:

```dart
LayrzScaffoldShell<User>(
  // ...
  multiselectActionsBuilder: (selected) => [
    LayrzButton.delete(
      labelText: 'Delete ${selected.length}',
      onTap: () => deleteUsers(selected),
    ),
  ],
  multiselectCountLabel: (count) => '$count selected',
  multiselectClearLabel: 'Clear selection',
)
```

- **Trigger**: `multiselectActionsBuilder` being non-null is what draws the checkbox column at all; the bar itself is visible exactly while `tableController.selection` is also non-empty. It appears the moment selection becomes non-empty and is removed the moment it becomes empty again — driven by the shell listening to `tableController` (a `ChangeNotifier`).
- **Position**: a floating, bottom-center surface inserted into the app's **root** overlay (`Overlay.of(context, rootOverlay: true)`), matching the same insert/remove idiom `LayrzFindInPageHost` uses for its own find bar — so it floats above any page chrome rather than being clipped by it.
- **Anatomy**: two rows stacked in a `LayrzScaffoldMultiselectBar` styled with the same elevated-surface tokens (`tokens.shadow.elevation3`, `tokens.radius.br2`, `tokens.colors.sf1`) used elsewhere for floating chrome (e.g. the snackbar card):
  - **Row 1**: the count label on the leading edge and the shell-owned Clear button on the trailing edge.
  - **Row 2**: the caller's `LayrzButton` actions, full-width beneath row 1 (wraps onto additional lines if there are many actions on a narrow width). Omitted entirely when `actions` is empty.
- **Clearing**: the bar's own Clear button calls `tableController.clearSelection()` directly — the caller never wires this. Since that empties the selection, the same listener that showed the bar removes it again.
- **Copy**: `multiselectCountLabel`/`multiselectClearLabel` are caller-supplied. Left null, the shell falls back to plain, un-localized strings (`'$count selected'` / `'Clear'`) — there is currently no `LayrzUiL10n` key for either, so none was invented for this feature.
- **Table view only**: the compact/narrow single-pane layout never renders a checkbox column, so it never has a selection to trigger this bar.

---

## Presentations

### Wide (`!context.isCompact`, viewport ≥ 960px)

Two presentations, chosen by `LayrzScaffoldController.isOpen`:

- **Nothing open — full-width table (default, DESIGN-216)**: the shell fills its whole width with a `LayrzTable<T>` built from `items` (unwrapped to their underlying `T` data via `LayrzScaffoldItem.item`) and `tableColumns`. Each table row carries one built-in "open" button (label/tooltip from `showActionLabel`, default localized "Open item") that invokes `onItemTap` for that item — the table itself has no whole-row tap. The open button is the first pinned action; any actions returned by `tableActionsBuilder` follow it. Search on this table is the table's own (`canSearch: searchable`, driven by `tableController`), independent of the list panel's search. Providing a non-null `multiselectActionsBuilder` adds this table's checkbox column/select-all — read the selection off `tableController.selection`; this has **no effect** on the narrow layout below, which never shows the table. Once selection is non-empty, the same builder additionally shows the standardized floating multiselect action bar described in [Multiselect Action Bar](#multiselect-action-bar) below.
- **An item open — classic side-by-side split**: the list panel (fixed 300px) on the left, the detail pane (wrapped in a `LayrzCard`) on the right. The list panel's header renders `title` with a leading close button that calls `LayrzScaffoldController.close` to return to the table.

**The table stays mounted behind the split** — opening/closing an item never disposes or recreates it (recreating it on every toggle cost a measured ~150ms stall on web from the table's own first-mount cost). The split only cross-fades in over the table via `AnimatedOpacity`/`AnimatedSwitcher`, obeying the design system's standard transition (duration/easing from the motion tokens). While the split is shown, the covered table is wrapped in `IgnorePointer`/`ExcludeSemantics` so it takes no input and contributes no duplicate semantics.

Returning to the table (closing the open item) is the caller's responsibility — the app places whatever close/back affordance it wants inside its own detail builder (or relies on the split's list-panel header close button) and calls `LayrzScaffoldController.close()`. The shell never calls `close()` itself.

### Narrow (xs/sm, viewport < 960px)

- **List pane always visible**: The list is never hidden or replaced by a table — `tableColumns` and `tableController` are entirely ignored on this layout.
- **Detail in modal sheet**: Opening an item presents the detail in a [LayrzBottomSheet](LayrzBottomSheet) layered over the still-visible list.
- **Dismissing the sheet**: A barrier tap, drag-to-dismiss, or system back all close the controller, de-highlighting the list row — unless the shell itself initiated the dismissal for a band-transition reason (see below), in which case the selection is preserved.
- **Selection persistence**: Selection survives a breakpoint crossing (narrow → wide pops the sheet but keeps the selection, landing in the wide split rather than the table; wide → narrow auto-opens the sheet for the already-selected item).
- **Navigator requirement**: The narrow band pushes a route on the **root** Navigator (`useRootNavigator: true`), so the shell requires a `Navigator` ancestor (e.g. inside `LayrzApp`). A debug assert fires if missing; no release crash. Presenting on the root navigator (rather than the nearest one) matters under a `go_router` `ShellRoute`, which builds its own nested `Navigator` for the routes it hosts — pushing to the root instead keeps the sheet's `Overlay` entry genuinely outside the page's own `LayrzLayout` chrome and selection scope.

---

## Usage Examples

### Basic List-Detail with the Wide Default Table

```dart
@override
Widget build(BuildContext context) {
  return LayrzScaffoldShell<User>(
    title: const Text('Users'),
    controller: _controller,
    itemExtent: 56,
    tableController: _tableController,
    tableColumns: [
      LayrzColumn<User>(
        key: const ValueKey('name'),
        headerText: 'Name',
        valueBuilder: (user) => user.name,
        width: 200,
      ),
      LayrzColumn<User>(
        key: const ValueKey('email'),
        headerText: 'Email',
        valueBuilder: (user) => user.email,
        width: 240,
      ),
    ],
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

### Opening an Item — From a List Row or From the Table

Both the narrow list's rows, the wide split's list rows, and the wide-default table's per-row open
button route through the same `onItemTap` callback — the shell itself does not open anything:

```dart
final controller = LayrzScaffoldController();
final tableController = LayrzTableController<User>();

LayrzScaffoldShell<User>(
  title: const Text('Users'),
  controller: controller,
  tableController: tableController,
  tableColumns: userColumns,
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

Leaving `onItemTap` null makes every list row and the table's open button inert — no detail pane
opens, no row highlights. A row with `onItemTap` set but that calls something other than
`controller.open` (e.g. only a side-effect, no detail content) is equally valid; the shell has no
opinion on what `onItemTap` does.

### "Create New" Detail (No List Item)

Because `key` is optional on `LayrzScaffoldController.open`, a detail pane can be opened with no
corresponding row — the canonical shape for a "create new item" flow, usually triggered from
somewhere other than a row/table tap (e.g. a toolbar button):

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

- **Screen readers**: Each row's semantics come from whatever `Widget` the caller supplies as `tile` — the shell adds no separate announcement layer of its own beyond the tappable row semantics. The wide-default table's semantics are `LayrzTable`'s own.
- **Detail pane content is independently selectable**: `DetailPane` wraps its content in its own `SelectableRegion`, scoped so a selection there cannot reach the page behind it — in both the side-by-side (expanded) layout and the narrow sheet presentation alike.

---

## Constraints and Limitations

- **No automatic grouping**: Consumer provides a flat list; grouping is done externally.
- **No built-in list sorting**: Consumers sort `items` before passing it in (the wide-default table has its own sort, via `tableController`).
- **No detail-pane tabs, docked inspector, or breadcrumbs**: Consumer owns the entire detail area.
- **Navigator requirement**: Narrow band (sm/xs) requires a `Navigator` ancestor; missing one fires a debug assert and renders only the list without detail capability.
- **No automatic state restoration**: App backgrounding does not preserve sheet scroll or selection; consumer owns restoration via its own persistence layer.
- **List search is shell-owned and not customizable**: filtering matches `LayrzScaffoldItem.searchableStrings` with a fixed case-insensitive substring rule; there is no `filter` callback and no way for the consumer to intercept the query. The wide-default table's own search is `LayrzTable`'s.

---

## Related

- [Component Catalog](Component-Catalog) (Maps Layrz scaffolds across all components)
- [Input Contract](Input-Contract) (Search field styling)
- [Theming](Theming) (Token system and customization)
- [LayrzBottomSheet](LayrzBottomSheet) (The narrow-band detail sheet's underlying surface)
- [LayrzDetailScaffold](LayrzDetailScaffold) (The recommended three-slot layout for detail content returned from `onItemTap`'s `open(builder:)`)
- [LayrzTable](LayrzTable) (The wide-default table the shell renders when nothing is open)
- [LayrzButton](LayrzButton) (Used both for the multiselect bar's caller-supplied actions and its shell-owned Clear button)
- [LayrzFindInPageHost](LayrzFindInPageHost) (The root-overlay insert/remove idiom the multiselect action bar's lifecycle mirrors)
- **Repo**: [D37 — LayrzLayout and LayrzScaffoldShell Scope](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d37)
- **Repo**: [D8 — LayrzLayout Ships Exactly One Layout Design](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d8)

---

**Last updated**: 2026-09-19 — collapsed `hasMultiselect` into `multiselectActionsBuilder` before
either shipped in a release: the separate `hasMultiselect` constructor parameter was removed, and
providing `multiselectActionsBuilder` is now the single switch that enables both the desktop table's
checkbox column and the standardized action bar. No deprecation or migration is needed since
`hasMultiselect` was never released.

Previously, 2026-09-19 — added the standardized multiselect action bar:
`multiselectActionsBuilder`, `multiselectCountLabel`, and `multiselectClearLabel` constructor
parameters, plus the new `LayrzScaffoldMultiselectBar` widget. See the
[Multiselect Action Bar](#multiselect-action-bar) section above. Table-view-only, complementing the
existing `hasMultiselect` flag rather than replacing it.

Previously, 2026-09-14 — updated for DESIGN-216: the wide layout now opens on a full-width
`LayrzTable` default (collapsing to the list-detail split only while an item is open, cross-fading
between the two with the table kept permanently mounted behind the split); `title`, `tableColumns`,
and `tableController` are now required constructor parameters, and `showActionLabel` was added for
the table's built-in per-row open button. All foldable-hinge-aware splitting (the previous
`resolveFoldSplit`/D73 behavior) has been removed — presentations are simply Wide (table or split)
and Narrow (list + `LayrzBottomSheet`).  
**Status**: Shipped
