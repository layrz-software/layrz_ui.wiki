# LayrzTab

An immutable descriptor for a single tab within a [`LayrzTabView`](LayrzTabView) — not a standalone widget.

**Metadata**  
Mirrors: `ThemedTab` (layrz_theme)  
Domain: Navigation  
Primitive: Plain immutable data class (no `State`, no interaction of its own)  
**Status: Confirmed scope.**

---

## Overview

`LayrzTab` carries only the data needed for [`LayrzTabView`](LayrzTabView) to render one strip pill — a label, an optional leading slot, an optional trailing (suffix) slot — plus the `child` content shown when that tab is the active one. It owns no interaction state of its own: selection, hover, and focus all live in `LayrzTabView`, which is the only place a `LayrzTab` is ever used (as an entry in its `tabs` list).

The label can be supplied either as plain text via `labelText` or as an arbitrary widget via `label` — **exactly one** of the two must be provided. Likewise, `leading`/`leadingIcon` are mutually exclusive (at most one may be non-null), and so are `trailing`/`trailingIcon`.

### Design Principles

- **Data only, no behaviour**: `LayrzTab` has no state, no `build` method of its own, and no interactivity — it is read by `LayrzTabView`, which does all rendering and interaction handling.
- **Text-or-widget label**: `labelText` covers the common case with token-consistent styling; `label` is the escape hatch for a fully custom label widget, at the cost of `LayrzTabView` no longer applying its own text styling.
- **Icon-or-widget slots**: `leadingIcon`/`trailingIcon` are shorthand for the common case of a plain icon; `leading`/`trailing` accept arbitrary widgets (a badge, a custom-styled indicator) when an icon isn't enough.
- **Required content**: `child` is mandatory — a tab with no content to switch to isn't meaningful within a `LayrzTabView`.

---

## API Structure

### Constructor

```dart
class LayrzTab {
  /// The plain-text label for this tab.
  ///
  /// Mutually exclusive with [label] — exactly one of the two must be
  /// non-null. Rendered as a `Text` styled with `tokens.typography.label`,
  /// matching the weight/colour rules `LayrzTabView` applies per selection
  /// state.
  final String? labelText;

  /// A custom widget used as this tab's label instead of plain text.
  ///
  /// Mutually exclusive with [labelText] — exactly one of the two must be
  /// non-null. Use this when the label needs styling or content beyond what
  /// [labelText] can express; `LayrzTabView` does not apply its own text
  /// styling to this widget.
  final Widget? label;

  /// A custom widget rendered in the leading slot, before the label.
  ///
  /// Mutually exclusive with [leadingIcon] — at most one of the two may be
  /// non-null. Leave both null to render no leading slot.
  final Widget? leading;

  /// An icon rendered in the leading slot, before the label.
  ///
  /// Mutually exclusive with [leading] — at most one of the two may be
  /// non-null. Rendered via a plain `Icon` widget, coloured to match the
  /// tab's current label colour.
  final IconData? leadingIcon;

  /// A custom widget rendered in the trailing (suffix) slot, after the label.
  ///
  /// Mutually exclusive with [trailingIcon] — at most one of the two may be
  /// non-null. Leave both null to render no trailing slot.
  final Widget? trailing;

  /// An icon rendered in the trailing (suffix) slot, after the label.
  ///
  /// Mutually exclusive with [trailing] — at most one of the two may be
  /// non-null. Rendered via a plain `Icon` widget, coloured to match the
  /// tab's current label colour.
  final IconData? trailingIcon;

  /// The content shown by `LayrzTabView` when this tab is the active one.
  final Widget child;

  const LayrzTab({
    this.labelText,
    this.label,
    this.leading,
    this.leadingIcon,
    this.trailing,
    this.trailingIcon,
    required this.child,
  });
}
```

**Assertions**:
- Exactly one of `labelText`/`label` must be non-null.
- At most one of `leading`/`leadingIcon` may be non-null.
- At most one of `trailing`/`trailingIcon` may be non-null.

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `labelText` | `String?` | `null` | Plain-text label. Mutually exclusive with `label` — exactly one of the two is required. Rendered at `kLayrzButtonFontSize` with a weight that swaps between `w600` (selected) and `w400` (idle). |
| `label` | `Widget?` | `null` | Custom label widget. Mutually exclusive with `labelText` — exactly one of the two is required. `LayrzTabView` renders it untouched, applying none of its own text styling. |
| `leading` | `Widget?` | `null` | Custom widget for the leading slot, before the label. Mutually exclusive with `leadingIcon`. Leave both null for no leading slot. |
| `leadingIcon` | `IconData?` | `null` | Icon for the leading slot, before the label. Mutually exclusive with `leading`. Rendered at `kLayrzButtonIconSize`, coloured to match the pill's current label colour. |
| `trailing` | `Widget?` | `null` | Custom widget for the trailing (suffix) slot, after the label. Mutually exclusive with `trailingIcon`. Leave both null for no trailing slot. |
| `trailingIcon` | `IconData?` | `null` | Icon for the trailing (suffix) slot, after the label. Mutually exclusive with `trailing`. Rendered at `kLayrzButtonIconSize`, coloured to match the pill's current label colour. |
| `child` | `Widget` | required | The content `LayrzTabView` displays when this tab is the active one. |

---

## Examples

### Plain-text label

```dart
LayrzTab(
  labelText: 'Overview',
  child: OverviewPane(),
)
```

### Custom label widget

```dart
LayrzTab(
  label: Row(
    mainAxisSize: MainAxisSize.min,
    children: [
      Text('Live'),
      SizedBox(width: 4),
      LayrzBadge(count: unreadCount),
    ],
  ),
  child: LiveFeedPane(),
)
```

### Leading icon and trailing icon

```dart
LayrzTab(
  labelText: 'Alerts',
  leadingIcon: MdiIcons.bellOutline,
  trailingIcon: MdiIcons.chevronRight,
  child: AlertsList(),
)
```

### Custom trailing widget (e.g. a badge)

```dart
LayrzTab(
  labelText: 'Inbox',
  leadingIcon: MdiIcons.emailOutline,
  trailing: LayrzBadge(count: 5),
  child: InboxPane(),
)
```

---

## Notes

- **Not a widget on its own**: `LayrzTab` has no `build` method and cannot be placed directly in a widget tree — it is only ever used as an entry in `LayrzTabView.tabs`.
- **Owns no interaction state**: selection, hover, focus, and colour resolution are entirely `LayrzTabView`'s responsibility. `LayrzTab` is a plain, immutable value.
- **`labelText` vs `label` styling**: choosing `label` opts out of the token-consistent weight/colour swap `LayrzTabView` applies to `labelText` between selected and idle states — the custom widget is responsible for its own visual state if that distinction matters to it.

---

## Related

- [LayrzTabView](LayrzTabView) — the container that renders a list of `LayrzTab` entries as a tab strip and content switcher
- [Design Tokens](Design-Tokens) — `typography.label` and the sizing constants `LayrzTabView` derives pill styling from

---

**Last updated**: 2026-09-07  
**Related documents**: [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md)
