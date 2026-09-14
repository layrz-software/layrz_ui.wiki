# LayrzLayout

A Material-free application shell providing top-level navigation, user chrome, and notifications in a single, deliberate design. Two presentations resolved from container width via `LayoutBuilder` constraints: expanded sidebar on desktop, off-canvas drawer on mobile.

**Metadata**  
Mirrors: `ThemedLayout` (layrz_theme)  
Phase: M5 (Layout, navigation, feedback)  
Domain: Layout  
Primitive: Hand-rolled (`StatefulWidget` + `LayoutBuilder` + `SelectableRegion` + `Stack`/`Positioned` for the expanded rail, a floating-page drawer scaffold for the compact presentation)  
**Status: Confirmed scope (D37).**

---

## Overview

`LayrzLayout` is the top-level application scaffold for layrz_ui. It orchestrates navigation, user identity chrome, notifications, and main content area presentation. Unlike `ThemedLayout` in layrz_theme (which supports multiple configurable presentations), `LayrzLayout` commits to a **single, deliberate design** that works for both desktop and mobile contexts.

### Design Principles

- **One design system**: layrz_ui does not support multiple competing layout presentations. The chosen design (sidebar + drawer) is locked for all consuming apps.
- **Container-driven breakpoints**: Presentations resolve via `LayoutBuilder` constraints + `resolveLayrzLayoutPresentation` (which reads `LayrzTheme.of(context).breakpoints.bandAt()`), NOT viewport dimensions. This decouples presentation from global screen size and makes the component more reusable in sub-windows.
- **Flat navigation**: A single list of `LayrzNavigatorPage` and `LayrzNavigatorLabel` items, expressed as a sealed `LayrzNavigatorItem` hierarchy.
- **User chrome via dropdown**: User profile (avatar, name) lives in the rail/top bar, opening a dropdown of `LayrzDropdownItem` for settings, profile, logout, etc. via `userMenuItems`.
- **Notifications in the rail/top bar**: A bell affordance opens a notifications panel listing `LayrzNotificationItem` entries. Hidden entirely when there is nothing to show it for (see `notifications` and `onNotificationTap` below).
- **Consumer-owned routing**: `LayrzLayout` does not push routes. Navigation selection is driven by the consumer via `LayrzNavigatorPage.isSelected`, and the consumer owns route integration.
- **Selectable body by default**: the body is wrapped in a single `SelectableRegion` so users can drag-select and copy text across the page, opt-out via `selectableContent: false`.
- **Optional persisted state**: an app that wants the rail scroll offset, notifications-panel open/closed state, and search query to survive route rebuilds supplies its own long-lived `LayrzLayoutController`; otherwise `LayrzLayout` manages this state internally and resets it whenever the widget remounts.

---

## API Structure

### Core Constructor

```dart
class LayrzLayout extends StatefulWidget {
  const LayrzLayout({
    required this.body,
    required this.items,
    required this.logo,
    this.userName,
    this.userAvatar,
    this.userMenuItems = const [],
    this.notifications = const [],
    this.onNotificationTap,
    this.backgroundColor,
    this.selectableContent = true,
    this.controller,
    super.key,
  });

  /// The main content widget displayed in the layout.
  ///
  /// In expanded presentation, displayed to the right of the 220-pixel
  /// navigation rail. In drawer presentation, displayed below the
  /// 56-pixel top bar.
  final Widget body;

  /// The navigation items displayed in the rail (expanded) or drawer (drawer).
  ///
  /// Instances of [LayrzNavigatorPage] or [LayrzNavigatorLabel]. Rendered in
  /// order, with labels and pages interspersed. Selection state is determined
  /// by [LayrzNavigatorPage.isSelected] on each page item.
  final List<LayrzNavigatorItem> items;

  /// A string source for the layout's logo image, displayed in the rail
  /// (expanded) or top bar (drawer).
  ///
  /// Passed to [LayrzImage] — can be a network URL, asset path, or base64 string.
  final String logo;

  /// The user's display name.
  ///
  /// Displayed in the user chrome block. Used to derive initials for the
  /// avatar fallback if [userAvatar] is null.
  final String? userName;

  /// The user's avatar source.
  ///
  /// Can be a [LayrzAvatarUrl], [LayrzAvatarBase64], [LayrzAvatarIcon], or
  /// [LayrzAvatarEmoji]. If null, initials are derived from [userName].
  final LayrzAvatarSource? userAvatar;

  /// The menu items displayed when the user chrome block is tapped.
  ///
  /// A list of [LayrzDropdownItem] (either [LayrzDropdownEntry] or
  /// [LayrzDropdownLabel]). When empty (the default), the user chrome block
  /// is not interactive and displays no chevron. Each entry carries its own
  /// [LayrzDropdownEntry.onTap] callback.
  final List<LayrzDropdownItem> userMenuItems;

  /// The list of notifications to display in the notifications panel.
  ///
  /// Defaults to an empty list. When empty and [onNotificationTap] is null,
  /// the notifications bell is hidden entirely.
  final List<LayrzNotificationItem> notifications;

  /// Fired when the user taps a notification in the notifications panel.
  final void Function(LayrzNotificationItem)? onNotificationTap;

  /// The background color of the layout.
  ///
  /// Defaults to `LayrzTokens.colors.sf1` when null.
  final Color? backgroundColor;

  /// Whether text selection should be enabled within the layout's body.
  ///
  /// Defaults to `true`. When true, a single `SelectableRegion` wraps the
  /// layout's body, enabling drag/keyboard text selection and Ctrl+A/Ctrl+C
  /// across the page content, with a Copy-only toolbar. When false, no
  /// `SelectableRegion` is present at all — text selection is disabled for
  /// content within this layout, not merely inert. Overlays (dialogs, bottom
  /// sheets, menus, tooltips) are outside this region regardless.
  final bool selectableContent;

  /// The controller that persists this layout's interactive state — the
  /// navigation rail's scroll offset, whether the notifications panel is
  /// open, and the current search query — across route rebuilds.
  ///
  /// When null (the default), [LayrzLayout] creates and owns an internal
  /// [LayrzLayoutController], disposing it when the layout unmounts. Pass an
  /// externally-owned controller to keep this state alive across navigation —
  /// e.g. one instance on a shell/router widget that outlives individual page
  /// routes. When supplied externally, the caller is responsible for calling
  /// [LayrzLayoutController.dispose]; [LayrzLayout] never disposes a
  /// controller it did not create.
  final LayrzLayoutController? controller;

  @override
  State<LayrzLayout> createState() => _LayrzLayoutState();
}
```

**Removed from a previous iteration of this API**: `appTitle`, `labelColour`, and `showSearch` are **not** parameters of the current `LayrzLayout`. There is no built-in search field above the navigator items, and label tinting is controlled per-`LayrzNavigatorLabel` (via its own `color` field), not globally on the layout.

---

## LayrzLayoutController

`LayrzLayoutController` (`lib/src/layout/src/layout_controller.dart`) is a `ChangeNotifier` that owns state which would otherwise be lost whenever `LayrzLayout` (or its ancestor route) rebuilds or remounts — most commonly on navigation, when a new page pushes a fresh `LayrzLayout` instance.

```dart
class LayrzLayoutController extends ChangeNotifier {
  LayrzLayoutController({
    bool notificationsOpen = false,
    String searchQuery = '',
  });

  /// The [ScrollController] attached to the navigation rail's scrollable
  /// list of items. Owned by this controller — created in the constructor,
  /// disposed in [dispose].
  ScrollController get railScrollController;

  /// The last known scroll offset of [railScrollController], persisted
  /// independently of whichever scrollable widget the controller is
  /// currently attached to.
  double get railScrollOffset;

  /// Restores [railScrollController] to [railScrollOffset]. Safe to call
  /// unconditionally (a no-op when there is nothing to restore).
  void restoreRailScroll();

  /// Whether the notifications panel is currently open.
  bool get notificationsOpen;

  /// Sets whether the notifications panel is open. No-op (no
  /// `notifyListeners`) if [open] already equals the current value.
  void setNotificationsOpen(bool open);

  /// Toggles [notificationsOpen].
  void toggleNotifications();

  /// The current search query text. Empty string means no filter applied.
  String get searchQuery;

  /// Sets [searchQuery]. No-op if [query] already equals the current value.
  void setSearchQuery(String query);
}
```

Three pieces of state are persisted: the navigation rail's scroll offset (so scrolling a long nav list is not reset every time the page body changes), whether the notifications panel is open, and the current search query. On the expanded (rail) presentation, persistence is automatic because the same `ScrollController` stays attached to the same long-lived scrollable. On the drawer presentation, the scrollable is recreated on every rebuild of the drawer branch, so `railScrollOffset` is the durable source of truth and `restoreRailScroll()` is called after each such rebuild to jump the freshly-attached scrollable back to it.

**Lifecycle**: disposal is caller-owned, mirroring `LayrzTableController`. If `LayrzLayout` is given an external controller via `controller`, the layout never disposes it — the caller must call `dispose()` itself. If `LayrzLayout` creates its own internal controller because none was supplied, the layout disposes that internal instance when it unmounts.

```dart
class _MyShellState extends State<MyShell> {
  final _layoutController = LayrzLayoutController();

  @override
  void dispose() {
    _layoutController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return LayrzLayout(
      controller: _layoutController, // survives page pushes under this shell
      logo: 'assets/logo.png',
      items: _navItems,
      body: _currentPage,
    );
  }
}
```

---

## LayrzNavigatorItem Hierarchy

`LayrzLayout` supports two navigator item types, expressed as a sealed class hierarchy (`lib/src/layout/src/navigator_item.dart`).

### LayrzNavigatorPage

A navigable page entry.

```dart
final class LayrzNavigatorPage extends LayrzNavigatorItem {
  const LayrzNavigatorPage({
    required this.id,
    required this.labelText,
    this.icon,
    this.count,
    this.onTap,
    this.isSelected = false,
    this.contextMenuActions = const [],
  });

  /// A stable identifier for this page. Used as a unique key and passed to
  /// navigation callbacks, but does NOT determine selection — that is
  /// controlled by [isSelected].
  final String id;

  /// The label text displayed for this page in the navigation.
  final String labelText;

  /// An optional icon displayed alongside the label, rendered at the same
  /// size as the label font (14 logical pixels).
  final IconData? icon;

  /// An optional count badge displayed at the end of the item row.
  final int? count;

  /// An optional callback fired when the user taps this item.
  final VoidCallback? onTap;

  /// Whether this page is currently selected. The consumer owns this flag
  /// and passes it on every rebuild. Defaults to false.
  final bool isSelected;

  /// Actions shown in a context menu when this page is right-clicked
  /// (desktop/web) or long-pressed (touch). Empty (the default) means no
  /// context menu.
  final List<LayrzContextMenuItem> contextMenuActions;
}
```

`LayrzNavigatorPage` has `==`/`hashCode` and a `copyWith`.

### LayrzNavigatorLabel

A non-interactive section caption.

```dart
final class LayrzNavigatorLabel extends LayrzNavigatorItem {
  const LayrzNavigatorLabel(this.labelText, {this.color});

  /// The text displayed for this section caption (e.g. "MAIN", "SETTINGS").
  final String labelText;

  /// Optional colour used to tint the label's band. When null, the band
  /// defaults to [LayrzColorTokens.primary] at [LayrzColorTokens.tonalOpacity]
  /// flattened over the panel surface. When set, this colour is used instead,
  /// also at tonal opacity.
  final Color? color;
}
```

`LayrzNavigatorLabel` has `==`/`hashCode` and a `copyWith`.

---

## LayrzNotificationItem

A single notification displayed in the notifications panel (`lib/src/layout/src/notification_item.dart`).

```dart
@immutable
class LayrzNotificationItem {
  const LayrzNotificationItem({
    required this.id,
    required this.title,
    required this.content,
    this.icon,
    this.onTap,
  });

  /// A stable identifier for this notification, used to determine uniqueness.
  final String id;

  /// The title text, displayed as the primary heading.
  final String title;

  /// The body content, displayed below [title].
  final String content;

  /// An optional icon displayed alongside the title and content.
  final IconData? icon;

  /// Called when the notification is tapped. The panel remains open after
  /// the tap unless the callback explicitly dismisses it.
  final VoidCallback? onTap;
}
```

`LayrzNotificationItem` has `==`/`hashCode` and a `copyWith`. The bell affordance is hidden entirely when `LayrzLayout.notifications` is empty AND `LayrzLayout.onNotificationTap` is null. `onNotificationTap` on `LayrzLayout` fires whenever any notification in the panel is tapped, in addition to (not instead of) each `LayrzNotificationItem.onTap`.

---

## Presentations

### Expanded (md/lg/xl)

- **Rail**: `kLayrzLayoutRailWidth` (220px) fixed width, left side
- **Content area**: Grows to fill remaining space
- **User block**: Top of rail, displaying avatar and user name
- **Navigation**: Below user block, scrollable if items exceed available height
- **Notifications**: Rail footer

**Safe Area Handling**: The rail surface paints edge-to-edge under the status bar and notch. Content is inset via `SafeArea(right: false, ...)` since the right edge meets the body. The body itself is deliberately NOT inset — the page owns its own insets.

### Drawer (sm/xs)

- **Top bar**: `kLayrzLayoutTopBarHeight` (56px) fixed height, full width, logo on the left, drawer trigger, notifications, and user block
- **Navigation drawer**: Off-canvas, revealed by a floating-page transition
- **Content area**: Full width below top bar

**Safe Area Handling**: The top bar surface paints edge-to-edge under the status bar, notch, and home indicator; its content stays at `kLayrzLayoutTopBarHeight`, inset via `SafeArea`. Drawer content is inset via `SafeArea(right: false, ...)`. The body is deliberately NOT inset.

### Keyboard Handling

`LayrzLayout` resizes its body for the on-screen keyboard, Scaffold-style (decision D65).

- The body's available height is reduced by `MediaQuery.viewInsetsOf(context).bottom`, and the inset is zeroed for the body's own subtree via `MediaQuery.removeViewInsets(removeBottom: true, ...)` — mirroring Material's `Scaffold`.
- The navigator panel shrinks the same way when visible with the keyboard up.
- Both presentation paths are covered, by different mechanisms: the rail/expanded path adjusts its `Positioned`/`PositionedDirectional` bottom offset; the drawer/compact path insets the body and drawer panel by `viewInsets.bottom`.
- This is unconditional — there is no public flag to opt out.
- The page body is not made scrollable by default; whether it scrolls remains the consumer's own responsibility.

---

## Text Selection

When `selectableContent` is true (the default), the body is wrapped in a `SelectableRegion` with a Copy-only context menu toolbar (cut, paste, and select-all are hidden — the layout's body is read-only content, not an editable field). On touch platforms (`LayrzPlatform.isTouchOS`), the region uses `LayrzTextSelectionControls` for handles and the long-press magnifier; on other platforms, an inert `emptyTextSelectionControls` value is used instead (no handles or default toolbar, since the custom toolbar builder is still wired). Selection works with click-drag and Ctrl+A on desktop, and long-press + drag on touch, with Ctrl+C / the toolbar Copy button copying to the system clipboard. Overlays (dialogs, bottom sheets, menus, tooltips) mounted into the app's `Overlay` are outside this region and cannot be selected.

> ⚠️ **Web setup required.** On web, `selectableContent` (on by default) is incompatible with the browser's native right-click context menu: if `BrowserContextMenu.enabled` changes while a route transitions, `SelectableRegion` crashes with `assert(_selectable == null)`. Disable the native menu once in `main()`, awaited, before `runApp`:
> ```dart
> if (kIsWeb) await BrowserContextMenu.disableContextMenu();
> ```
> `LayrzLayout` asserts in debug builds if you forget this. See [LayrzApp → Required web setup](https://github.com/goldenm-software/layrz_ui/wiki/LayrzApp#required-web-setup-text-selection). Set `selectableContent: false` if you genuinely need the native browser menu instead.

---

## Theming

- **Colors**: `backgroundColor` (default `tokens.colors.sf1`), plus surface/on-surface/primary/divider colours from `LayrzTokens` for the rail, top bar, and drawer
- **Rail width**: Fixed at 220px (`kLayrzLayoutRailWidth`)
- **Drawer width**: Fixed at 260px (`kLayrzLayoutDrawerWidth`)
- **Top bar height**: Fixed at 56px (`kLayrzLayoutTopBarHeight`)
- **Label tint**: Optional per-`LayrzNavigatorLabel` colour at `LayrzTokens.tonalOpacity` (default 0.12)

---

## Usage Examples

### Basic Sidebar Layout (Desktop)

```dart
@override
Widget build(BuildContext context) {
  return LayrzLayout(
    logo: 'assets/logo.png',
    body: Placeholder(), // Your main content
    items: [
      LayrzNavigatorLabel('Main'),
      LayrzNavigatorPage(
        id: 'home',
        labelText: 'Home',
        icon: MdiIcons.homeOutline,
        isSelected: _currentPage == 'home',
        onTap: () => setState(() => _currentPage = 'home'),
      ),
      LayrzNavigatorPage(
        id: 'settings',
        labelText: 'Settings',
        icon: MdiIcons.cogOutline,
        isSelected: _currentPage == 'settings',
        onTap: () => setState(() => _currentPage = 'settings'),
      ),
    ],
    userAvatar: LayrzAvatarUrl('https://example.com/avatar.png'),
    userName: 'Alice Johnson',
    userMenuItems: [
      LayrzDropdownEntry(labelText: 'Profile', onTap: _showProfile),
      LayrzDropdownEntry(labelText: 'Logout', onTap: _logout),
    ],
  );
}
```

### With Notifications

```dart
LayrzLayout(
  // ... other properties
  notifications: [
    LayrzNotificationItem(
      id: 'msg-1',
      title: 'New Messages',
      content: 'You have 3 unread messages.',
      onTap: _viewMessages,
    ),
    LayrzNotificationItem(
      id: 'sys-1',
      title: 'System Alerts',
      content: '1 alert needs attention.',
      onTap: _viewAlerts,
    ),
  ],
  onNotificationTap: (item) => debugPrint('Tapped ${item.id}'),
)
```

### Persisting State Across Navigation

```dart
final controller = LayrzLayoutController();

LayrzLayout(
  controller: controller, // rail scroll offset and notifications state survive route pushes
  logo: 'assets/logo.png',
  items: navItems,
  body: currentPageBody,
)
```

### Disabling Text Selection

```dart
LayrzLayout(
  selectableContent: false, // no SelectableRegion at all in the body's subtree
  logo: 'assets/logo.png',
  items: navItems,
  body: currentPageBody,
)
```

---

## Accessibility

- **Keyboard navigation**: Tab cycles through nav items and user menu; Enter/Space activates
- **Screen readers**: Each nav item and user menu item carries a semantic label
- **Contrast**: Colours meet WCAG AA minimum (4.5:1 for text)

---

## Constants

Layout design constants are defined in `lib/src/constants/src/layout.dart`. Key constants:

```dart
const double kLayrzLayoutRailWidth = 220.0;
const double kLayrzLayoutDrawerWidth = 260.0;
const double kLayrzLayoutTopBarHeight = 56.0;
```

---

## Related

- [Component Catalog](Component-Catalog) (Maps Layrz layouts across all components)
- [Input Contract](Input-Contract) (Shared form field patterns)
- [Theming](Theming) (Token system and theme customization)
- **Repo**: [D37 — LayrzLayout and LayrzScaffoldShell Scope](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d37)
- **Repo**: [D65 — LayrzLayout Resizes Its Body for the Keyboard, Scaffold-Style](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d65-layrzlayout-resizes-its-body-for-the-keyboard-scaffold-style)

---

**Last updated**: 2026-09-14 — corrected the navigation rail width to 220px
(`kLayrzLayoutRailWidth`) throughout; the page previously said 178px.  
**Status**: Confirmed scope (M5)
