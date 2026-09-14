# LayrzTable

A generic, virtualized, Material-free data table with column-menu-driven visibility/reorder, controller-backed sort/search/selection, and optional row actions and multiselect.

**Metadata**
Mirrors: `ThemedTable2<T>` (layrz_theme)
Phase: M6 (Data display)
Domain: Data
Primitive: Hand-rolled (`LayoutBuilder` + `ListView.builder` + `LayrzTableController` `ChangeNotifier`)
**Status: Implemented.**

---

## Overview

`LayrzTable<T>` renders a list of domain objects across `LayrzColumn<T>` definitions, with sorting, search, optional multiselect, and optional per-row actions. It has **no paginator** — the whole filtered/sorted dataset renders through a single virtualized vertical `ListView.builder`, below a frozen header.

- **Generic over row type** — `LayrzTable<T>` where `T` is your domain object.
- **Controller-driven state** — sort column/direction, search text, column order/visibility, and multi-selection all live on a `LayrzTableController<T>`. Every mutation is reported both as a `ChangeNotifier` rebuild and as a typed event on a broadcast `Stream<LayrzTableEvent<T>>`.
- **Required column `Key`s** — every `LayrzColumn` carries a caller-unique `Key`, used by the controller to key order, visibility, sort, and width-override state.
- **Fixed-pixel column widths, no flex** — every `LayrzColumn.width` is required; there is no flex/share-remaining-space column. When visible columns' widths sum to more than the table's available width, the data area scrolls horizontally instead of shrinking columns to fit.
- **Resizable columns** — dragging a header's right-edge resize handle sets a per-column width override on `LayrzTableController` (`setColumnWidth`/`clearColumnWidth`), clamped to `[minColumnWidth, LayrzColumn.maxWidth]`. Overrides are reported as a `LayrzTableColumnWidthsEvent` and can be seeded back via the controller's `columnWidths` constructor argument.
- **Precomputed search cache** — a lowercased display-string cache is built once per `items`/`columns` identity change, not on every keystroke; search filters against the cache off the hot path.
- **Off-thread sort** — sorting runs via `compute`, sending only precomputed sort keys (default comparator) or the filtered item list (when a column supplies `customSort`) across the isolate boundary.
- **Opt-in multiselect** — pinned-left checkbox column, off by default, with a header select-all checkbox computed against the full dataset (not just the search-filtered rows).
- **Opt-in row actions** — a pinned-right actions column whose presence and width are driven solely by `actionsCount`, not by whether `actionsBuilder` is supplied.
- **Reserved 2px loading strip** — a fixed-height progress bar pinned above the header, always present, animating whenever `isLoading` is `true` or the table is doing its own off-thread sort/filter recompute.
- **Localized via `LayrzUiL10n`** — empty states and the column-menu trigger's default label come from `context.l10n`.

---

## API Structure

### Core Constructor

```dart
class LayrzTable<T> extends StatefulWidget {
  /// The rows to render, before filtering and sorting.
  final List<T> items;

  /// The full set of columns this table can render. Every LayrzColumn.key
  /// must be unique. Actual order/visibility is driven by [controller].
  final List<LayrzColumn<T>> columns;

  /// Controller holding sort, search, column, and selection state.
  /// When null, the table creates and owns an internal controller.
  final LayrzTableController<T>? controller;

  /// Builds the row-level actions for a given item. Only ever called when
  /// [actionsCount] is greater than 0.
  final List<LayrzTableAction> Function(T item)? actionsBuilder;

  /// The number of row-level actions the table reserves pinned-right column
  /// space for. Single source of truth for whether an actions column
  /// exists at all — defaults to 0 (no actions column), even if
  /// [actionsBuilder] is supplied.
  final int actionsCount;

  /// Whether rows render a pinned-left multiselect checkbox cell.
  /// Defaults to false (opt-in).
  final bool hasMultiselect;

  /// Whether the toolbar row renders a search field. Defaults to true.
  /// The toolbar's column-menu trigger is always rendered regardless.
  final bool canSearch;

  /// Minimum width, in logical pixels, any column may be resized (or
  /// clamped) to. Must be greater than 0. Defaults to 150.
  final double minColumnWidth;

  /// Fixed height, in logical pixels, of every data row. Defaults to 50.
  final double height;

  /// Fixed height, in logical pixels, of the frozen header row. Defaults to 40.
  final double headerHeight;

  /// Message shown when [items] is empty. Localized default when null.
  final String? emptyText;

  /// Message shown when [items] is non-empty but search matches nothing.
  /// Localized default when null, distinct from [emptyText].
  final String? emptySearchText;

  /// Unused — kept only for constructor compatibility. The centered loading
  /// spinner + label this once fed has been replaced by the top progress strip.
  final String? loadingLabelText;

  /// Confirmation-toast title for the default copy-to-clipboard tap
  /// behavior. House default when null.
  final String? copyToClipboardText;

  /// Called whenever the filtered+sorted row count changes.
  final void Function(int count)? onFilteredCountChanged;

  /// Whether the table is in a caller-driven loading state. Defaults to
  /// false. The 2px top progress strip is always reserved; this only
  /// controls whether it animates (along with the table's own internal
  /// off-thread sort/filter recompute).
  final bool isLoading;

  /// [columns] must be non-empty with unique keys. [minColumnWidth] must be
  /// greater than 0. [actionsCount] must not be negative.
  LayrzTable({
    required this.items,
    required this.columns,
    this.controller,
    this.actionsBuilder,
    this.actionsCount = 0,
    this.hasMultiselect = false,
    this.canSearch = true,
    this.minColumnWidth = 150,
    this.height = 50,
    this.headerHeight = 40,
    this.emptyText,
    this.emptySearchText,
    this.loadingLabelText,
    this.copyToClipboardText,
    this.onFilteredCountChanged,
    this.isLoading = false,
    super.key,
  });
}
```

### Column Definition

```dart
class LayrzColumn<T> {
  /// Required, unique across the columns passed to one table. Used as the
  /// header cell's key and as the controller's order/visibility/sort key.
  /// Equality and hashCode are based solely on this key.
  final Key key;

  /// The text shown in this column's header cell.
  final String headerText;

  /// Extracts the display/sort/search string for a row. Must be
  /// isolate-safe — it may run in a background isolate during sorting, so
  /// it must not capture BuildContext, i18n, or any notifier/state object.
  final String Function(T item) valueBuilder;

  /// Optionally overrides visual rendering with rich text spans. Search
  /// and default sort still operate on [valueBuilder]'s string; copy-to-
  /// clipboard reconstructs plain text from these spans when [onTap] is null.
  final List<InlineSpan> Function(T item)? richTextBuilder;

  /// Horizontal alignment of this column's cell content.
  /// Defaults to Alignment.centerLeft.
  final Alignment alignment;

  /// Whether tapping this column's header toggles sorting. Defaults to true.
  final bool isSortable;

  /// The column's default width, in logical pixels. Required — every column
  /// has a fixed pixel width; there is no flex/share-remaining-space
  /// column. A user can resize it via the header's drag handle, which
  /// stores an override on `LayrzTableController`; the effective width is
  /// the override when present, otherwise this value — clamped in both
  /// cases to `[minColumnWidth, maxWidth]`.
  final double width;

  /// The maximum width, in logical pixels, this column may be resized to,
  /// or null (default) for no maximum.
  final double? maxWidth;

  /// Invoked when the cell is tapped. When null (default), tapping copies
  /// the cell's displayed text to the clipboard and shows a confirmation
  /// toast instead.
  final CellTap<T>? onTap;

  /// Overrides the default sort comparator. Receives (a, b, ascending) and
  /// must already account for [ascending] in its return value. Must be
  /// isolate-safe, like [valueBuilder]. When null, falls back to the
  /// default comparator over [valueBuilder]'s string (numeric, then
  /// H:M:S duration, then DateTime, then case-insensitive string compare).
  final int Function(T a, T b, bool ascending)? customSort;

  const LayrzColumn({
    required this.key,
    required this.headerText,
    required this.valueBuilder,
    required this.width,
    this.maxWidth,
    this.richTextBuilder,
    this.alignment = Alignment.centerLeft,
    this.isSortable = true,
    this.onTap,
    this.customSort,
  });
}
```

### Controller

```dart
class LayrzTableController<T> extends ChangeNotifier {
  LayrzTableController({
    List<Key> columnOrder = const [],
    Set<Key> hiddenColumns = const {},
    Map<Key, double> columnWidths = const {},
    this.minVisibleColumns = 1,
  });

  /// Minimum number of columns that must remain visible at all times.
  final int minVisibleColumns;

  // Getters
  List<Key> get columnOrder;
  Set<Key> get hiddenColumns;
  Set<Key> get visibleColumnKeys;
  Map<Key, double> get columnWidthOverrides;
  double? columnWidthOverride(Key key);
  String get searchText;
  Key? get sortColumnKey;
  bool get sortAscending;
  Set<T> get selection;

  /// Broadcast stream of every state change — see "Events" below.
  Stream<LayrzTableEvent<T>> get events;

  // Sort / search
  void sort(Key columnKey, bool ascending);
  void clearSort();
  void search(String text);

  // Columns
  void setColumnVisible(Key key, bool visible);
  void toggleColumn(Key key);
  void reorderColumn(Key key, int targetVisibleIndex);
  void syncColumns(List<LayrzColumn<T>> columns);
  void setColumnOrder(List<Key> order);
  void setHiddenColumns(Set<Key> hidden);

  // Column widths (resize)
  void setColumnWidth(Key key, double width);
  void clearColumnWidth(Key key);

  // Selection
  void selectItem(T item);
  void deselectItem(T item);
  void toggleSelection(T item);
  void selectAll(Iterable<T> items);
  void clearSelection();

  // Misc
  void refresh();

  @override
  void dispose();
}
```

**Column widths (resize)**: `columnWidthOverrides` is the map of every column `Key` the user has
explicitly resized to its overridden width, in logical pixels — a column absent from this map renders
at its own `LayrzColumn.width` default. `columnWidthOverride(key)` reads a single column's override
(or `null`). `setColumnWidth`/`clearColumnWidth` are the mutators (dragging a header's resize handle
calls `setColumnWidth`); both emit `LayrzTableColumnWidthsEvent` and are no-ops (no notify, no event)
when the stored value would not change. The constructor's `columnWidths` seeds this map, e.g. from a
previously persisted `LayrzTableColumnWidthsEvent` payload — seeded values are not clamped at seed
time, only when the table resolves effective widths.

Persistence is **in-memory only**, for the controller's own lifetime — there is no `toJson`/`fromJson`. Disposal is caller-owned: if you supply an external controller, `LayrzTable` never disposes it; if you omit `controller`, the table creates and disposes its own.

**Column reconciliation**: `syncColumns` (called by the table itself whenever `columns` changes shape between rebuilds) and `setColumnOrder`/`setHiddenColumns` (for restoring a persisted layout in one call) all reconcile by pure `Key` membership — never by index — and respect `minVisibleColumns` as a floor rather than letting every column disappear.

### Events

```dart
sealed class LayrzTableEvent<T> {}

final class LayrzTableSortEvent<T> extends LayrzTableEvent<T> {
  final Key? columnKey; // null = sort cleared
  final bool ascending;
}

final class LayrzTableSearchEvent<T> extends LayrzTableEvent<T> {
  final String searchText;
}

final class LayrzTableSelectionEvent<T> extends LayrzTableEvent<T> {
  final Set<T> selection;
}

final class LayrzTableColumnsEvent<T> extends LayrzTableEvent<T> {
  final List<Key> columnOrder;
  final Set<Key> hiddenColumns;
}

final class LayrzTableColumnWidthsEvent<T> extends LayrzTableEvent<T> {
  final Map<Key, double> columnWidths;
}

final class LayrzTableRefreshEvent<T> extends LayrzTableEvent<T> {}
```

`LayrzTableEvent<T>` is `sealed`, so a `switch` over it is exhaustive with no `default` needed. **`LayrzTableColumnsEvent` carries `hiddenColumns`, not `visibleColumnKeys`** — a key present in `columnOrder` but absent from `hiddenColumns` is visible. This payload shape deliberately mirrors the controller's own constructor, so an event can be fed straight into a new controller or into `setColumnOrder`/`setHiddenColumns` to restore a persisted layout.

`LayrzTableColumnWidthsEvent` is emitted by `setColumnWidth`/`clearColumnWidth` (including the header's
own resize-handle drag) and carries the controller's **full** override map — every column `Key` the
user has explicitly resized, mapped to its overridden width. A column still at its `LayrzColumn.width`
default is absent from the map; an empty map means every override has been cleared. This is exactly
the payload to persist and later restore via the controller's `columnWidths` constructor argument.

### Row Actions and Tap Behavior

```dart
class LayrzTableAction {
  final IconData icon;
  final String labelText;
  final VoidCallback onTap;
  final LayrzButtonStyle? style; // null = table default
  final Color? color;            // null = table default
  final bool disabled;

  const LayrzTableAction({
    required this.icon,
    required this.labelText,
    required this.onTap,
    this.style,
    this.color,
    this.disabled = false,
  });
}

enum LayrzTableOnTapBehavior {
  none,
  copyToClipboard,
}
```

`LayrzTableOnTapBehavior` is kept for API-surface parity with `layrz_theme` but does not itself drive dispatch — that decision is made per-column by whether `LayrzColumn.onTap` is set. A column without `onTap` always falls back to the copy-to-clipboard behavior.

---

## Toolbar, Column Menu, and Loading Strip

- **Toolbar row** — above the loading strip and header: a search field (`LayrzSearchInput` in field mode, `canSearch: true`) filling the remaining width, plus an always-visible trailing column-menu trigger. The trigger stays reachable even when `canSearch` is `false`.
- **Column menu** — a single icon-only button (`viewColumnOutline`) opening a dropdown checklist of every known column. Toggling a row calls `LayrzTableController.toggleColumn`; a toggle that would drop visible columns below `minVisibleColumns` renders disabled. On wide viewports, columns reorder by dragging the header cell directly; on compact viewports (no drag surface), the same menu grows "Move up"/"Move down" entries per visible column, which is also the keyboard-accessible reorder path on every viewport.
- **Column resize** — a drag handle at each header cell's right edge lets the user resize that column, clamped to `[minColumnWidth, LayrzColumn.maxWidth]` (uncapped when `maxWidth` is null). A resize stores an override on `LayrzTableController` (`setColumnWidth`) and emits `LayrzTableColumnWidthsEvent`; it changes neither the row set nor the sort/filter pipeline, so it never triggers a re-sort or re-filter.
- **Top progress strip** — a 2-logical-pixel `LayrzProgressBar` (linear, indeterminate) pinned above the header. Its height is always reserved, whether or not it is animating, so toggling loading never shifts the header or rows (decision D15). It animates when `isLoading` is `true` **or** the table's own off-thread sort/filter recompute is in flight. There is no separate full-table spinner — header and rows always render.

---

## Multiselect and Row Actions

Multiselect is **opt-in** (`hasMultiselect: false` by default), unlike the `layrz_theme` baseline. When enabled, each row gets a pinned-left checkbox toggling `controller.toggleSelection(item)`, and the header gets a select-all checkbox computed against the **full** `items` list — not the search-filtered rows — so selecting all always means all, regardless of what the current search hides.

Row actions are controlled solely by `actionsCount`, not by whether `actionsBuilder` is non-null:

- `actionsCount == 0` (default) — no actions column at all; `actionsBuilder` is never even called.
- `actionsCount > 0` on a **wide** viewport — the column fits exactly `actionsCount` icon-only fab buttons side by side.
- `actionsCount > 0` on a **compact** viewport — actions collapse into a single `⋮` `ButtonGroup` overflow trigger, regardless of `actionsCount`.

---

## Usage Example

```dart
final controller = LayrzTableController<User>();

final columns = [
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
    maxWidth: 400,
    onTap: (user) => _openProfile(user),
  ),
  LayrzColumn<User>(
    key: const ValueKey('status'),
    headerText: 'Status',
    valueBuilder: (user) => user.isActive ? 'Active' : 'Inactive',
    width: 120,
    customSort: (a, b, ascending) {
      final result = (a.isActive ? 0 : 1).compareTo(b.isActive ? 0 : 1);
      return ascending ? result : -result;
    },
  ),
];

LayrzTable<User>(
  items: users,
  columns: columns,
  controller: controller,
  hasMultiselect: true,
  actionsCount: 2,
  actionsBuilder: (user) => [
    LayrzTableAction(
      icon: MdiIcons.pencilOutline,
      labelText: 'Edit',
      onTap: () => _edit(user),
    ),
    LayrzTableAction(
      icon: MdiIcons.trashCanOutline,
      labelText: 'Delete',
      onTap: () => _delete(user),
      style: LayrzButtonStyle.outlined,
    ),
  ],
  onFilteredCountChanged: (count) => print('Now showing $count rows'),
)

// React to specific state changes without diffing snapshots.
final subscription = controller.events.listen((event) {
  switch (event) {
    case LayrzTableSortEvent<User>():
      // persist event.columnKey / event.ascending
      break;
    case LayrzTableSearchEvent<User>():
      // persist event.searchText
      break;
    case LayrzTableSelectionEvent<User>():
      print('Selected ${event.selection.length} users');
      break;
    case LayrzTableColumnsEvent<User>():
      // persist event.columnOrder / event.hiddenColumns
      break;
    case LayrzTableColumnWidthsEvent<User>():
      // persist event.columnWidths
      break;
    case LayrzTableRefreshEvent<User>():
      _reload();
      break;
  }
});
```

---

## Notable Behaviors and Edge Cases

- **No paginator** — the whole filtered/sorted dataset renders through one virtualized `ListView.builder`; there is no page size or page index concept anywhere in the API.
- **Search cache** — built once per `items`/`columns` identity change (not per keystroke), so a controller-only change (search text, sort, column visibility) skips straight to filtering against the cache.
- **Off-thread sort** — the default comparator path sends only precomputed sort keys and an index array across the isolate boundary (never the row objects); a `customSort` column must compare actual `T` objects, so the filtered list itself crosses the isolate boundary in that case.
- **Empty vs. no-search-results** — `emptyText` (or the localized default) shows when `items` itself is empty; `emptySearchText` (or its own distinct localized default) shows when `items` is non-empty but the current search matches nothing.
- **Isolate-safety of column callbacks** — `LayrzColumn.valueBuilder` and `customSort` must not capture `BuildContext`, i18n lookups, or any notifier/state object — they may be invoked from a background isolate.
- **Column widths are deterministic** — computed once per `LayoutBuilder` pass and handed identically to the header and every row, so header/body cells always align pixel-for-pixel; the actions column width is likewise computed from a fixed formula over `actionsCount`, never from actual button content. Each column's effective width is its `LayrzTableController` override when present, otherwise its own `LayrzColumn.width`, clamped to `[minColumnWidth, LayrzColumn.maxWidth]` either way.
- **A column resize is not a filter/sort trigger** — dragging a header's resize handle changes neither the row set nor the sort order, so it skips the filter/sort pipeline entirely.

---

## Dependencies

- **M1 Theme System** (`LayrzTheme`, `LayrzThemeData`, `LayrzTokens`) — colors, text styles, spacing.
- **`LayrzSearchInput`** (field mode) — the toolbar's search field.
- **`LayrzColumnMenu`** / **`LayrzDropdownMenu`** — column visibility and reorder UI.
- **`LayrzProgressBar`** — the top loading strip.
- **`LayrzButton`** — row actions and the column-menu trigger.
- **`LayrzUiL10n`** — empty-state text and the column-menu trigger's default label.

---

**Last updated**: 2026-09-14 — `LayrzColumn.width` is now required (no flex/null-width column);
added `LayrzColumn.maxWidth`; documented header-driven column resizing and its
`LayrzTableController.setColumnWidth`/`clearColumnWidth`/`columnWidthOverride(s)` state, the
constructor's `columnWidths` seed, and the new `LayrzTableColumnWidthsEvent`.
**Related documents**: [`LayrzCard`](LayrzCard), [`LayrzButton`](LayrzButton), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), [`Roadmap`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/roadmap.md)
