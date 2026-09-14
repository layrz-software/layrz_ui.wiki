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
| `item` | `T` | Required. The underlying domain data this entry represents — unwrapped by the shell into the wide-default table's rows, and available as `item.item` to whatever the caller builds from [`LayrzScaffoldShell.onItemTap`](LayrzScaffoldShell). |
| `tile` | `Widget` | Required. The widget rendered for this entry in the list panel. There is no separate rich-text tile abstraction — any widget works. |
| `searchableStrings` | `Set<String>` | Default `{}`. Strings matched case-insensitively as substrings when the shell's search field is active. An empty set makes the item unsearchable (it still renders, just never matches a query). |

There is no `actions` field — `LayrzScaffoldItem` carries no row-level quick-actions list. A per-row
open affordance now lives on the shell's wide-default `LayrzTable` instead (its built-in per-row
"open" button, via `LayrzScaffoldShell.showActionLabel`), not on the item type itself.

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

**Last updated**: 2026-09-14 — removed the `actions` field and its hover (desktop) / swipe (mobile)
trailing-edge reveal; `LayrzScaffoldItem` now carries only `key`, `item`, `tile`, and
`searchableStrings`. A per-item open affordance is available instead on the shell's wide-default
`LayrzTable` (its built-in per-row "open" button) — see [`LayrzScaffoldShell`](LayrzScaffoldShell).
**Related documents**: [`LayrzScaffoldShell`](LayrzScaffoldShell), [`LayrzButton`](LayrzButton),
[`Component Catalog`](Component-Catalog)
