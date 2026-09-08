# LayrzScaffoldItem

The item wrapper type consumed by [`LayrzScaffoldShell`](LayrzScaffoldShell)'s list panel.

**Metadata**  
Mirrors: No direct `layrz_theme` predecessor  
Phase: M5 (Layout, navigation, feedback)  
Domain: Scaffolds  
Primitive: Plain immutable data class  
**Status: Shipped.**

---

## Overview

Each `LayrzScaffoldItem<T>` pairs the caller's own domain object with an identity key, a pre-built
tile widget, and search metadata. It is the element type of
[`LayrzScaffoldShell.items`](LayrzScaffoldShell) — the shell renders each item's `tile` in its list
panel and filters by `searchableStrings` when `searchable` is true.

**Keyed selection**: the item's `key` (not the item instance, and not `T` itself) is what
`LayrzScaffoldController` tracks as "opened". Rebuilding the list with new `LayrzScaffoldItem`
instances that reuse the same keys (e.g. after refetching from an API) preserves the selection.

---

## Constructor Parameters

`LayrzScaffoldItem<T>({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `key` | `Key` | Required. The unique identity key. Selection is tracked by this, independent of item-instance equality. |
| `item` | `T` | Required. The underlying domain data this entry represents — passed to [`LayrzScaffoldShell.onDetailsBuild`](LayrzScaffoldShell) when opened. |
| `tile` | `Widget` | Required. The widget rendered for this entry in the list panel. There is no separate rich-text tile abstraction — any widget works. |
| `searchableStrings` | `Set<String>` | Default `{}`. Strings matched case-insensitively as substrings when the shell's search field is active. An empty set makes the item unsearchable (it still renders, just never matches a query). |
| `actions` | `List<LayrzButton>` | Default `[]`. Row-level quick actions (edit, delete, etc.) revealed at the trailing edge of the list row. See "Row Actions" below. |

---

## Equality

`LayrzScaffoldItem` implements `==`/`hashCode` by `key` alone — two items with the same `key` are
equal regardless of `item`, `tile`, or `searchableStrings` content. This is what lets
`LayrzScaffoldShell`'s internal `ListView` and controller compare items cheaply by identity-like key
rather than deep-comparing arbitrary `T` data.

```dart
LayrzScaffoldItem<User>(
  key: ValueKey(user.id),
  item: user,
  tile: Row(
    children: [
      LayrzAvatar(source: LayrzAvatarUrl(user.avatarUrl)),
      SizedBox(width: 8),
      Text(user.name),
    ],
  ),
  searchableStrings: {user.name, user.email},
)
```

---

## Row Actions

`actions` accepts any list of [`LayrzButton`](LayrzButton) instances — pass none (the default) for a
plain, action-free row, or one or more for row-level quick actions (edit, delete, and so on) revealed
at the row's trailing edge. Prefer the icon-only Fab presentation (`isFab: true`) for these buttons,
since the revealed strip is typically narrow relative to the row:

```dart
LayrzScaffoldItem<User>(
  key: ValueKey(user.id),
  item: user,
  tile: Text(user.name),
  actions: [
    LayrzButton.edit(labelText: 'Edit ${user.name}', isFab: true, onTap: () => onEdit(user)),
    LayrzButton.delete(labelText: 'Delete ${user.name}', isFab: true, onTap: () => onDelete(user)),
  ],
)
```

**How the reveal works**: the list panel's row keeps its own box exactly the same size whether or not
actions are revealed — decision D15 forbids resizing a row on interaction. The actions sit pinned to
the trailing edge, underneath the row body; revealing them is a horizontal translation of the row body
over that strip, never a layout change.

- **Desktop** (`context.isCompact == false`, viewport ≥ 960px): hovering the row translates the body
  left to reveal the actions; moving the pointer away hides them again.
- **Mobile** (`context.isCompact == true`, viewport < 960px): a leftward horizontal swipe on the row
  reveals the actions (tracked live as you drag, and snapped open or closed on release based on
  distance and velocity); a rightward swipe, or a tap on the row body while revealed, hides them again.

In both cases the row body stays tappable to open the detail pane. On a compact viewport, a tap while
the actions are revealed only dismisses the reveal (the common "swipe list" convention of not
mistaking a swipe-to-inspect for an open); tap again once hidden to actually open the item.

When `actions` is empty, none of the above applies — the row renders and behaves exactly as it always
has, with no reveal machinery mounted at all.

---

**Last updated**: 2026-09-07 — documented the `actions` field and its hover (desktop) / swipe (mobile)
trailing-edge reveal.
**Related documents**: [`LayrzScaffoldShell`](LayrzScaffoldShell), [`LayrzButton`](LayrzButton),
[`Component Catalog`](Component-Catalog)
