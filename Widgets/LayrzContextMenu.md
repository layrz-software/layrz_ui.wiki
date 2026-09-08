# LayrzContextMenu

A Material-free wrapper widget that shows a floating context menu anchored at
the exact pointer position that opened it — right-click on desktop/web,
long-press on touch.

**Metadata**
Mirrors: None (new component for layrz_ui)
Phase: Menus and Navigation
Domain: Menus and Navigation
Primitive: `RawMenuAnchor` + `CustomSingleChildLayout` + `FadeTransition`
**Status: Shipped.**

---

## Overview

`LayrzContextMenu` wraps an arbitrary `child` and shows a floating panel of
`entries` when the user:

- **right-clicks** (secondary tap) on desktop/web, or
- **long-presses** on touch devices.

Both gestures are always wired on every platform — which one actually fires
is a hardware fact, not a caller choice: mice/trackpads expose a secondary
button that touch hardware does not have, and touch surfaces have no
secondary button to press.

The panel is anchored to the **exact pointer position** that triggered it —
not to `child`'s own bounding rect — and is flipped/clamped by
`LayrzContextMenuLayoutDelegate` so it always stays fully inside the
viewport, however close to an edge the pointer was.

## When to Use

Use `LayrzContextMenu` for a secondary, pointer-anchored action menu on an
arbitrary widget — a table row, a card, a canvas item, a tree node — where
the trigger is a right-click or a long-press rather than a dedicated button.

For a menu triggered by tapping a visible button or icon (a toolbar overflow
menu, a "..." affordance), use [LayrzDropdownMenu](LayrzDropdownMenu)
instead — it anchors to the trigger widget's own rect and opens via a
builder-wired tap, not a pointer-position gesture.

## Self-Contained Entry Model

`LayrzContextMenu` ships its **own** sealed entry hierarchy —
`LayrzContextMenuItem`, with three concrete subtypes:
`LayrzContextMenuEntry`, `LayrzContextMenuLabel`, and
`LayrzContextMenuDivider`. This is a fresh model; it intentionally does
**not** extend or reuse `LayrzDropdownItem`/`LayrzDropdownEntry` from
`lib/src/menus/`, even though the two hierarchies look similar. Keeping them
independent means a change to one menu family can never silently ripple into
the other.

## Pointer-Anchored Positioning

Unlike `LayrzAnchoredPanel` (which anchors to a side of a trigger widget's
rect), `LayrzContextMenuLayoutDelegate` anchors to a single point: the
pointer's local offset at the moment of the right-click or long-press,
converted to overlay coordinates. That point becomes the panel's *preferred*
top-left corner, then:

- If the panel would overflow the right edge, it flips horizontally so the
  pointer point becomes the panel's right edge instead.
- If the panel would overflow the bottom edge, it flips vertically so the
  pointer point becomes the panel's bottom edge instead.
- The final position is clamped into the overlay bounds on both axes, so
  even a panel too large to avoid overflow entirely still stays fully
  on-screen.

If the menu is ever opened with no captured pointer position, the panel
falls back to anchoring at the trigger's own top-left corner.

## Panel Styling

| Property | Value |
|---|---|
| **Background** | `tokens.colors.sf1` |
| **Border radius** | `tokens.radius.br3` |
| **Shadow** | `tokens.shadow.elevation3` |
| **Enter animation** | Fade, `tokens.motion.dHover` duration, `Curves.easeInOut` |
| **Exit animation** | None — synchronous, mirroring `RawMenuAnchor`'s own overlay teardown |
| **Content overflow** | Scrolls internally (`SingleChildScrollView`) when taller than the available space or `maxHeight` |

## Child Gesture Interaction

`child` keeps its own tap/long-press gestures where possible. This widget
only listens for `onSecondaryTapDown` (which has no primary-gesture
equivalent to conflict with) and `onLongPressStart`. A long-press recognizer
competing with one already present on `child` is resolved by Flutter's
normal gesture arena — if `child` itself declares a competing long-press
recognizer, only one of the two ultimately wins the gesture. This is an
unavoidable consequence of two long-press recognizers existing on the same
pointer, not a bug in this widget.

## Web: Suppressing the Browser's Native Menu

On web, a right-click would otherwise show both this widget's own panel and
the browser's native context menu at once. When
`suppressBrowserContextMenu` is `true` (the default), the widget calls
`BrowserContextMenu.disableContextMenu()` in `initState` and restores it with
`BrowserContextMenu.enableContextMenu()` in `dispose`, so other widgets on
the page (or a future page) are not left with the native menu permanently
disabled. This has no effect on non-web targets.

## Graceful Degradation

If the widget tree has no `Overlay` ancestor, `LayrzContextMenu` returns
`child` unchanged — no menu is ever shown, and no error is thrown. This
keeps `child` renderable in minimal test harnesses that don't provide a full
`LayrzApp`/`Overlay` ancestry.

---

## Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

class ExampleRow extends StatelessWidget {
  const ExampleRow({super.key});

  @override
  Widget build(BuildContext context) {
    final tokens = context.tokens;

    return LayrzContextMenu(
      entries: [
        LayrzContextMenuLabel(labelText: 'Row actions'),
        LayrzContextMenuEntry(
          labelText: 'Edit',
          icon: MdiIcons.pencilOutline,
          onTap: () => _editRow(),
        ),
        LayrzContextMenuEntry(
          labelText: 'Duplicate',
          icon: MdiIcons.contentCopy,
          onTap: () => _duplicateRow(),
        ),
        const LayrzContextMenuDivider(),
        LayrzContextMenuEntry(
          labelText: 'Delete',
          icon: MdiIcons.trashCanOutline,
          color: tokens.colors.danger,
          onTap: () => _deleteRow(),
        ),
      ],
      child: Container(
        padding: tokens.spacing.pd3,
        child: const Text('Right-click or long-press this row'),
      ),
    );
  }
}
```

---

## Parameters

### `LayrzContextMenu`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `child` | `Widget` | required | The widget wrapped by this context menu. Keeps its own gestures where possible. |
| `entries` | `List<LayrzContextMenuItem>` | required | The items shown in the panel when it opens. Each element is a `LayrzContextMenuEntry`, `LayrzContextMenuLabel`, or `LayrzContextMenuDivider`. |
| `maxHeight` | `double?` | `null` | Maximum height for the panel's content in logical pixels. When `null`, height is constrained only by the overlay bounds minus padding; content taller than this value scrolls inside the panel. |
| `suppressBrowserContextMenu` | `bool` | `true` | Whether to suppress the browser's native context menu on web when the user right-clicks `child`. Has no effect on non-web targets. |

### `LayrzContextMenuEntry`

An interactive, tappable row.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `labelText` | `String` | required | The text displayed on this entry. |
| `onTap` | `VoidCallback` | required | Called when the entry is tapped while `enabled` is `true`. The menu closes automatically right after this callback runs. |
| `icon` | `IconData?` | `null` | Optional icon rendered before `labelText`. When `null`, no icon is reserved or drawn and the label starts at the entry's leading edge. |
| `enabled` | `bool` | `true` | Whether this entry accepts pointer and keyboard input. When `false`, the entry renders with muted (`fg3`) text/icon color and `onTap` never fires. |
| `color` | `Color?` | `null` | Optional accent color applied to this entry's label and icon (e.g. `tokens.colors.danger` for a destructive action). Paint-only — never affects background, geometry, or spacing. |

### `LayrzContextMenuLabel`

A non-interactive section heading. Never responds to taps, focus, or
keyboard input — purely a visual grouping aid.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `labelText` | `String` | required | The text displayed as the section heading. Casing and wording are entirely the caller's responsibility; the widget does not transform it. |
| `color` | `Color?` | `null` | Optional color applied to `labelText`. When `null`, the label uses the muted `fg3` foreground token color. |

### `LayrzContextMenuDivider`

A thin horizontal separator line. Carries no fields and never responds to
input.

```dart
const LayrzContextMenuDivider()
```

---

## Accessibility

- Entries expose focusable/actionable semantics consistent with the rest of
  the menu family, so keyboard and screen-reader users can traverse them the
  same way as `LayrzDropdownMenu`'s entries.
- Disabled entries (`enabled: false`) are excluded from activation and are
  rendered with reduced-contrast (`fg3`) color to communicate their state
  visually.
- `LayrzContextMenuLabel` and `LayrzContextMenuDivider` are non-focusable and
  are skipped during keyboard traversal.
- The panel is dismissed by a tap outside it (`TapRegion.onTapOutside`),
  closing the underlying `MenuController`.

---

## Related

- [LayrzDropdownMenu](LayrzDropdownMenu) — the button/tap-triggered sibling menu family; anchors to a trigger widget's rect rather than a pointer position, and uses its own independent entry model.
- [LayrzAnchoredPanel](LayrzAnchoredPanel) — the general-purpose anchored overlay panel this widget's layout delegate deliberately does not reuse (side-of-rect anchoring rather than pointer-point anchoring).
- [Input Contract](Input-Contract) — for input-focused selection components, if you were looking for a picker rather than an action menu.
