# LayrzTabView

A Material-free tab strip and content switcher, with a scrollable strip by default and an optional evenly-distributed (expanded) layout, plus per-tab leading and trailing slots.

**Metadata**  
Mirrors: `ThemedTabView` (layrz_theme)  
Domain: Navigation  
Primitive: Hand-rolled (`LayrzTappable` + `Focus` + `Semantics`), pill sizing matches [`LayrzButton`](LayrzButton)  
**Status: Confirmed scope.**

---

## Overview

`LayrzTabView` renders a horizontal strip of pill-shaped tabs — one per [`LayrzTab`](LayrzTab) — above the content of whichever tab is currently selected. Selection is owned internally by the widget; tapping a tab swaps the visible content and notifies the caller via `onTabChanged`.

Each pill supports:
- A label — either plain text (`labelText`) or an arbitrary widget (`label`)
- An optional **leading** slot — a custom widget (`leading`) or an `IconData` (`leadingIcon`)
- An optional **trailing** (suffix) slot — a custom widget (`trailing`) or an `IconData` (`trailingIcon`)

`LayrzTab` is the descriptor that carries this data plus the `child` content shown while that tab is active — it is not a standalone widget and is only ever used inside a `LayrzTabView.tabs` list. See [`LayrzTab`](LayrzTab) for its own reference.

### Design Principles

- **Button-scale pills, not chips**: tabs read like buttons, not compact chips. Each pill has a minimum height of `kLayrzButtonHeight` (45 logical pixels) and horizontal padding matching [`LayrzButton`](LayrzButton)'s (`tokens.spacing.sp3`). The label renders at `kLayrzButtonFontSize` (14px), and leading/trailing icons render at `kLayrzButtonIconSize` (22px) — all matching button scale rather than the smaller `tokens.typography.label` size used elsewhere.
- **Two layout modes**: scrollable (default) for many/variable-width tabs, and expanded (evenly distributed) for a small, fixed set.
- **Never throws on a bad initial index**: `initialIndex` is clamped into range rather than asserted, so a caller-persisted index from a tab set that shrank does not crash the app.
- **`onTabChanged` fires only on user action** — never on mount, never for a tap on the already-selected tab.
- **Geometry never changes with selection (D15)** — only colour changes between idle, hovered, pressed, and selected pills; the pill's height, padding, and corner radius are identical across every state.

---

## API Structure

### `LayrzTabView`

```dart
class LayrzTabView extends StatefulWidget {
  /// The tabs to render, in display order. Must contain at least one entry.
  final List<LayrzTab> tabs;

  /// The index into [tabs] selected when this widget first mounts.
  ///
  /// Clamped into the valid [0, tabs.length - 1] range if out of bounds —
  /// this never throws. Changing this value after the first build has no
  /// effect; selection afterward is owned by this widget's internal state.
  final int initialIndex; // default: 0

  /// Called with the newly selected index whenever the user taps a
  /// non-selected tab.
  ///
  /// Never called for the initial mount, and never called when tapping the
  /// tab that is already selected.
  final ValueChanged<int>? onTabChanged;

  /// Whether the tab strip scrolls horizontally.
  ///
  /// Defaults to `true`: pills size to their own content in a start-aligned
  /// horizontal scrollable row. When `false`, pills instead share the
  /// strip's width evenly via `Expanded` cells in a `Row`, and the strip
  /// never scrolls.
  final bool isScrollable; // default: true

  /// Padding applied around the tab strip.
  ///
  /// Defaults to `null`, which applies no padding.
  final EdgeInsets? padding;

  /// The vertical gap between the tab strip and the selected tab's content.
  ///
  /// Defaults to `null`, which resolves to `tokens.spacing.sp3` at build
  /// time — every `LayrzTabView` gets a sensible gap between the strip and
  /// its content out of the box, without every call site having to pad its
  /// own `LayrzTab.child`. Pass `0` to butt the content directly against the
  /// strip, or any other value to override the token default.
  final double? contentGap;

  /// Whether the selected tab's content is wrapped in an `Expanded` that
  /// fills the remaining vertical space below the tab strip.
  ///
  /// Defaults to `true`. This requires `LayrzTabView` itself to sit in a
  /// bounded-height parent (an `Expanded`, a fixed-height `SizedBox`, a
  /// dialog/bottom-sheet body, or any other container with a bounded
  /// height) — otherwise `Expanded` throws because it has no finite height
  /// to fill.
  ///
  /// Pass `false` to lay the content out at its own intrinsic height
  /// instead — the previous, pre-`expandContent` behavior. Use this when
  /// `LayrzTabView` sits in an unbounded-height context, such as inside a
  /// `SingleChildScrollView`, a `ListView` item, or a content-sized
  /// `Column`/`Padding`, where wrapping in `Expanded` would otherwise throw
  /// "RenderFlex ... incoming height constraints are unbounded".
  final bool expandContent; // default: true

  LayrzTabView({
    super.key,
    required this.tabs,
    this.initialIndex = 0,
    this.onTabChanged,
    this.isScrollable = true,
    this.padding,
    this.contentGap,
    this.expandContent = true,
  });
}
```

**Assertion**: `tabs` must be non-empty.

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tabs` | `List<LayrzTab>` | required | The tabs to render, in display order. Must contain at least one entry. |
| `initialIndex` | `int` | `0` | The index into `tabs` selected when the widget first mounts. Clamped into range rather than asserted — never throws. Has no effect after the first build. |
| `onTabChanged` | `ValueChanged<int>?` | `null` | Called with the newly selected index on a user-initiated tap on a non-selected tab. Never fires on mount or for a re-tap of the already-selected tab. |
| `isScrollable` | `bool` | `true` | `true`: pills size to content in a start-aligned, horizontally scrollable row. `false`: pills share the strip's width evenly via `Expanded`, and the strip never scrolls. |
| `padding` | `EdgeInsets?` | `null` | Padding applied around the tab strip. |
| `contentGap` | `double?` | `null` (resolves to `tokens.spacing.sp3`) | Vertical gap between the tab strip and the selected tab's content. Pass `0` to butt the content directly against the strip. |
| `expandContent` | `bool` | `true` | `true`: the selected tab's `child` fills the remaining vertical space via `Expanded` — requires a bounded-height parent. `false`: content lays out at its own intrinsic height — use inside an unbounded-height context such as a `SingleChildScrollView`. See [Content Sizing: `expandContent`](#content-sizing-expandcontent) below. |

> **BREAKING DEFAULT CHANGE**: `expandContent` defaults to `true`, which changes existing behavior — before this parameter existed, tab content was always laid out at its intrinsic (content-sized) height, matching today's `expandContent: false`. Any existing `LayrzTabView` living in an **unbounded**-height context (a `SingleChildScrollView`, a `ListView` item, a content-sized `Column`/`Padding`) must now pass `expandContent: false` explicitly, or it will fail with `RenderFlex ... incoming height constraints are unbounded`. See [Content Sizing: `expandContent`](#content-sizing-expandcontent) below.

---

## Layout Modes

### Scrollable (default)

Pills size to their own label/icon content and lay out start-aligned in a horizontally scrolling row — the right choice for many tabs, or tabs whose labels vary a lot in length.

```dart
LayrzTabView(
  tabs: [
    LayrzTab(labelText: 'Overview', child: OverviewPane()),
    LayrzTab(labelText: 'Details', child: DetailsPane()),
    LayrzTab(labelText: 'History', child: HistoryPane()),
  ],
)
```

### Expanded (`isScrollable: false`)

Pills share the strip's available width evenly, each wrapped in an `Expanded` cell — the right choice for a small, fixed set of tabs that should stretch edge-to-edge instead of clustering to one side.

```dart
LayrzTabView(
  isScrollable: false,
  tabs: [
    LayrzTab(labelText: 'Palette', child: PalettePicker()),
    LayrzTab(labelText: 'Wheel', child: WheelPicker()),
  ],
)
```

---

## Content Sizing: `expandContent`

`expandContent` controls how the selected tab's `child` is sized relative to the space below the tab strip.

### `true` (default) — fill the remaining space

The selected tab's `child` is wrapped in an `Expanded`, filling whatever vertical space is left below the tab strip. This is the normal tab behavior and **requires `LayrzTabView` to have a bounded height** from its parent — inside an `Expanded`, a fixed-height `SizedBox`, or any other bounded-height container such as a dialog or bottom-sheet body.

```dart
Expanded(
  child: LayrzTabView(
    tabs: [
      LayrzTab(labelText: 'Overview', child: OverviewPane()),
      LayrzTab(labelText: 'Details', child: DetailsPane()),
      LayrzTab(labelText: 'History', child: HistoryPane()),
    ],
  ),
)
```

### `false` — size to content

The selected tab's content lays out at its own intrinsic height instead — the pre-`expandContent` behavior. Use this when `LayrzTabView` sits in an **unbounded**-height context, such as a `SingleChildScrollView`, a `ListView` item, or a content-sized `Column`/`Padding` — wrapping in `Expanded` there would otherwise throw `RenderFlex ... incoming height constraints are unbounded`.

```dart
SingleChildScrollView(
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.stretch,
    children: [
      Text('Some content above the tabs.'),
      LayrzTabView(
        expandContent: false,
        tabs: [
          LayrzTab(labelText: 'Overview', child: OverviewPane()),
          LayrzTab(labelText: 'Details', child: DetailsPane()),
          LayrzTab(labelText: 'History', child: HistoryPane()),
        ],
      ),
      Text('Some content below the tabs.'),
    ],
  ),
)
```

> **BREAKING DEFAULT CHANGE**: `expandContent` defaults to `true`. Before this parameter existed, tab content was always content-sized — today's `expandContent: false`. Any call site that places `LayrzTabView` inside an unbounded-height context must now pass `expandContent: false` explicitly, or it will fail with `RenderFlex ... incoming height constraints are unbounded`.

---

## Leading and Trailing Slots

Each `LayrzTab` accepts an optional leading slot (before the label) and an optional trailing/suffix slot (after the label). Both accept either a custom widget or an `IconData` shorthand — `leadingIcon`/`trailingIcon` render via a plain `Icon` sized to `kLayrzButtonIconSize` and coloured to match the pill's current label colour.

```dart
LayrzTabView(
  tabs: [
    LayrzTab(
      labelText: 'Alerts',
      leadingIcon: MdiIcons.bellOutline,
      trailingIcon: MdiIcons.chevronRight,
      child: AlertsList(),
    ),
    LayrzTab(
      labelText: 'Settings',
      leadingIcon: MdiIcons.cogOutline,
      child: SettingsPane(),
    ),
  ],
)
```

Use `leading`/`trailing` instead of the `*Icon` variants when the slot needs content beyond a plain icon (a badge, a custom-styled widget) — see [`LayrzTab`](LayrzTab) for the full mutual-exclusivity rules.

---

## Listening for Tab Changes and Starting on a Non-First Tab

```dart
LayrzTabView(
  initialIndex: 1,
  onTabChanged: (index) => print('Switched to tab $index'),
  tabs: tabs,
)
```

- `initialIndex` only affects the first mount; it is clamped into `[0, tabs.length - 1]` so an out-of-range value (e.g. a persisted index from a tab set that has since shrunk) never throws.
- `onTabChanged` fires **only** for a user-initiated tap on a tab other than the one currently selected. It never fires for the initial mount, and never fires for a tap on the tab that is already active.

---

## Styling

Pill styling reads entirely from theme tokens — nothing is hardcoded:

| State | Fill | Notes |
|---|---|---|
| Idle | `tokens.colors.sf1` | Opaque, never transparent |
| Selected | `tokens.colors.primary.shade500` | |
| Hover (unselected) | `tokens.colors.sf3` | |
| Pressed (unselected) | `tokens.colors.sf4` | |

- Corner radius: `tokens.radius.br2`
- Minimum pill height: `kLayrzButtonHeight` (45 logical pixels) — button scale, not chip scale
- Horizontal padding: `tokens.spacing.sp3`, matching [`LayrzButton`](LayrzButton)
- Label font size: `kLayrzButtonFontSize` (14 logical pixels); weight is `FontWeight.w600` when selected, `w400` otherwise
- Leading/trailing icon size: `kLayrzButtonIconSize` (22 logical pixels)
- Label colour: selected uses a luminance check against the selected fill (`fg1` if the fill is light, `sf1` if dark); unselected uses `fg1` while keyboard-focused, `fg2` otherwise
- Gap between leading/label/trailing, and between adjacent pills: `tokens.spacing.sp2`

**Interaction states vary colour only, never geometry (D15)** — a pill's height, padding, and corner radius are byte-identical across idle, hover, press, and selected.

`LayrzTabView` targets **light mode only**, consistent with the rest of layrz_ui — see [decision D7](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d7).

---

## Complete Usage Example

```dart
import 'package:layrz_ui/layrz_ui.dart';

LayrzTabView(
  initialIndex: 0,
  onTabChanged: (index) => debugPrint('Active tab: $index'),
  tabs: [
    LayrzTab(
      labelText: 'Overview',
      leadingIcon: MdiIcons.viewDashboardOutline,
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Text('Overview content goes here.'),
      ),
    ),
    LayrzTab(
      labelText: 'Alerts',
      leadingIcon: MdiIcons.bellOutline,
      trailingIcon: MdiIcons.circleSmall,
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Text('Alerts content goes here.'),
      ),
    ),
    LayrzTab(
      labelText: 'Settings',
      leadingIcon: MdiIcons.cogOutline,
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Text('Settings content goes here.'),
      ),
    ),
  ],
)
```

---

## Related

- [LayrzTab](LayrzTab) — the tab descriptor used by `LayrzTabView.tabs`
- [LayrzButton](LayrzButton) — the sizing constants (`kLayrzButtonHeight`, `kLayrzButtonIconSize`, `kLayrzButtonFontSize`) this component's pills match
- [LayrzTappable](LayrzTappable) — the hover/press primitive the tab pill is built on
- [Design Tokens](Design-Tokens) — `radius.br2`, `typography.label`, `spacing.sp2`/`sp3`, and the surface/primary colour tokens referenced above

---

**Last updated**: 2026-09-16  
**Related documents**: [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D7, D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)
