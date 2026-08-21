# LayrzAnchoredPanel

A Material-free anchored overlay panel that positions a floating panel below an anchor widget, automatically flipping above if there is insufficient space. Designed as the desktop presentation layer for picker inputs.

**Metadata**  
Mirrors: None (new component for layrz_ui)  
Phase: M3 (Picker Inputs)  
Domain: Overlays and Pickers  
Primitive: RawMenuAnchor + CustomSingleChildLayout + SingleChildScrollView  
**Status: Confirmed scope.**

---

## Overview

`LayrzAnchoredPanel` displays a floating panel anchored to a trigger widget, with the panel automatically positioning below the anchor or flipping above if there is insufficient vertical space. This component is similar to a web combobox dropdown and provides the desktop presentation layer for picker inputs.

The trigger is built with access to the panel controller, allowing callers to wire their own tap or other event handlers directly to `controller.open()`, `controller.close()`, or toggle logic based on `controller.isOpen`.

### Key Principles

- **Flexible positioning**: Panel positions below the anchor by default, but automatically flips above if there is insufficient space below. If neither direction fits, prefers below.
- **Configurable width policy**: 
  - `matchAnchor`: Panel width equals the anchor's width (default, suitable for input fields).
  - `contentSized`: Panel width is sized to content and clamped to min/max bounds (suitable for icon buttons or narrow anchors).
- **Content scrolling**: Panel supports an optional maximum height; content taller than this value scrolls inside the panel.
- **Full keyboard and accessibility support**: Escape key dismisses, tap-outside closes, keyboard traversal into panel content is supported.
- **Minimal animation**: Enter animation is a simple fade transition. Exit is synchronous.
- **Flexible alignment**: Panel alignment relative to the anchor (start, center, end) with automatic clamping if space is insufficient.

---

## API Structure

### Core Constructor

```dart
class LayrzAnchoredPanel extends StatefulWidget {
  /// Builds the anchor/trigger widget that opens/closes the panel.
  ///
  /// The builder receives the panel [controller], which should be wired to the
  /// anchor's event handlers. For example:
  /// ```dart
  /// builder: (context, controller) => LayrzButton(
  ///   labelText: 'Open',
  ///   onTap: controller.isOpen ? controller.close : controller.open,
  /// )
  /// ```
  /// The controller exposes [isOpen] for toggle behavior.
  final LayrzAnchoredPanelBuilder builder;

  /// The content to display in the anchored panel.
  ///
  /// This widget is constrained by [maxHeight] and overlay bounds, with scrolling
  /// applied if content overflows. Content is wrapped in a [SingleChildScrollView].
  final Widget child;

  /// How to size the panel's width.
  ///
  /// - [LayrzAnchoredPanelWidthPolicy.matchAnchor]: Width equals anchor width (default).
  ///   Use this for input fields where the dropdown should match the field width.
  /// - [LayrzAnchoredPanelWidthPolicy.contentSized]: Width is sized to content,
  ///   clamped to [widthBounds]. Use this for icon buttons or other small anchors.
  final LayrzAnchoredPanelWidthPolicy widthPolicy;

  /// Width bounds for content-sized policy.
  ///
  /// Only used when [widthPolicy] is [LayrzAnchoredPanelWidthPolicy.contentSized].
  /// Specifies the minimum and maximum width of the panel.
  /// Default: `LayrzAnchoredPanelWidthBounds(minWidth: 160.0, maxWidth: 320.0)`
  final LayrzAnchoredPanelWidthBounds widthBounds;

  /// Optional maximum height for the panel's content in logical pixels.
  ///
  /// When null, the panel height is constrained only by overlay bounds minus padding.
  /// When set, content taller than this value will scroll inside the panel.
  final double? maxHeight;

  /// Space between the anchor and panel in logical pixels.
  ///
  /// Default: 4.0. The gap is applied on the perpendicular axis
  /// (vertical when panel is below/above anchor).
  final double gap;

  /// Horizontal alignment of the panel relative to the anchor.
  ///
  /// Default: [LayrzAnchoredPanelAlignment.start]
  /// The panel is positioned according to this alignment and then clamped
  /// into the overlay bounds.
  final LayrzAnchoredPanelAlignment alignment;

  /// Optional controller for programmatic control of the panel's open/close state.
  ///
  /// When null, the panel is owned by the [LayrzAnchoredPanel] and has no
  /// external control. When non-null, callers can open or close the panel by
  /// calling [controller.open()] and [controller.close()].
  ///
  /// **Important:** The controller instance must never be swapped via [didUpdateWidget].
  /// An assertion will fail if a different controller instance is passed on a rebuild.
  final MenuController? controller;

  /// Called when the panel is opened.
  ///
  /// Fires before the overlay is shown.
  final VoidCallback? onOpen;

  /// Called when the panel is closed.
  ///
  /// Fires after the panel is removed from the overlay.
  final VoidCallback? onClose;

  /// Optional focus node passed to the anchor widget for keyboard interaction.
  ///
  /// When the panel is closed, focus returns to this node. The caller must ensure
  /// this node outlives the panel widget.
  final FocusNode? childFocusNode;

  /// Optional callback reporting the panel's flip direction.
  ///
  /// Called with `true` if the panel is positioned above the anchor,
  /// `false` if positioned below. Useful for adapting corner radius on the side
  /// adjacent to the anchor (e.g., rounding the bottom-left corner differently
  /// when the panel is above).
  final void Function(bool flippedUp)? onFlipped;

  /// Creates a new [LayrzAnchoredPanel].
  const LayrzAnchoredPanel({
    required this.builder,
    required this.child,
    this.widthPolicy = LayrzAnchoredPanelWidthPolicy.matchAnchor,
    this.widthBounds = const LayrzAnchoredPanelWidthBounds(minWidth: 160.0, maxWidth: 320.0),
    this.maxHeight,
    this.gap = 4.0,
    this.alignment = LayrzAnchoredPanelAlignment.start,
    this.controller,
    this.onOpen,
    this.onClose,
    this.childFocusNode,
    this.onFlipped,
    super.key,
  });
}
```

### Width Policy Enums

```dart
/// Specifies how the anchored panel should size its width.
enum LayrzAnchoredPanelWidthPolicy {
  /// Width exactly matches the anchor widget's width.
  matchAnchor,

  /// Width is sized to the panel's content, clamped between min/max bounds.
  contentSized,
}

/// Bounds for content-sized width policy.
class LayrzAnchoredPanelWidthBounds {
  /// Minimum width of the panel in logical pixels.
  final double minWidth;

  /// Maximum width of the panel in logical pixels.
  final double maxWidth;

  const LayrzAnchoredPanelWidthBounds({
    required this.minWidth,
    required this.maxWidth,
  });
}

/// Specifies the horizontal alignment of an anchored panel relative to its anchor.
enum LayrzAnchoredPanelAlignment {
  /// Panel's left edge aligns with the anchor's left edge.
  start,

  /// Panel's center aligns with the anchor's center.
  center,

  /// Panel's right edge aligns with the anchor's right edge.
  end,
}
```

---

## Usage Examples

### Basic Input-Style Panel (Match Anchor Width)

```dart
LayrzAnchoredPanel(
  builder: (context, controller) => LayrzTextInput(
    value: selectedValue,
    onTap: controller.isOpen ? controller.close : controller.open,
  ),
  child: Column(
    mainAxisSize: MainAxisSize.min,
    children: options.map((option) => _buildOption(option)).toList(),
  ),
)
```

### Icon Button with Content-Sized Panel

```dart
LayrzAnchoredPanel(
  widthPolicy: LayrzAnchoredPanelWidthPolicy.contentSized,
  widthBounds: const LayrzAnchoredPanelWidthBounds(minWidth: 150.0, maxWidth: 250.0),
  builder: (context, controller) => LayrzButton.icon(
    icon: Icons.more_vert,
    onTap: controller.isOpen ? controller.close : controller.open,
  ),
  child: Column(
    mainAxisSize: MainAxisSize.min,
    children: [
      _MenuItem('Edit'),
      _MenuItem('Delete'),
      _MenuItem('Share'),
    ],
  ),
)
```

### Scrollable Content with Max Height

```dart
LayrzAnchoredPanel(
  maxHeight: 300.0,
  builder: (context, controller) => LayrzButton(
    labelText: 'Select',
    onTap: controller.isOpen ? controller.close : controller.open,
  ),
  child: Column(
    children: largeList.map((item) => _buildItem(item)).toList(),
  ),
)
```

### External Controller

```dart
final panelController = MenuController();

LayrzAnchoredPanel(
  controller: panelController,
  builder: (context, _) => LayrzButton(labelText: 'Trigger'),
  child: _buildPanelContent(),
)

// Later, open or close programmatically:
panelController.open();
panelController.close();
```

---

## Behavior

### Positioning

1. **Default (Below)**: Panel is positioned below the anchor with a 4.0pt gap.
2. **Flip Above**: If the panel extends beyond the overlay bottom, it flips above the anchor.
3. **Fallback**: If neither direction fits, the panel prefers below.
4. **Horizontal Clamping**: Panel position is adjusted to stay within overlay bounds on the X axis.

### Width Sizing

- **matchAnchor** (default): Panel width = anchor width. Suitable for input fields.
- **contentSized**: Panel width is sized to natural content size, then clamped to `[minWidth, maxWidth]`. Suitable for icon buttons or compact anchors.

### Height Constraints

- Without `maxHeight`: Content height is constrained only by available overlay space minus padding.
- With `maxHeight`: Content height is further constrained to `maxHeight`; content taller than this scrolls.

### Keyboard & Accessibility

- **Escape key**: Closes the panel and returns focus to the anchor.
- **Tab/Arrow keys**: Keyboard traversal works into the panel content.
- **Tap outside**: Closes the panel via `TapRegion`.
- **Semantic labels**: Panel content retains its own semantics; outer container is transparent to a11y tools.

---

## Differences from LayrzDropdownMenu

| Aspect | LayrzAnchoredPanel | LayrzDropdownMenu |
|--------|-------------------|-------------------|
| **Width sizing** | Configurable (matchAnchor or contentSized with bounds) | Fixed bounds [160, 320] |
| **Content type** | Arbitrary widget | Sealed hierarchy (Entry, Label, Divider) |
| **Use case** | Picker inputs, flexible dropdowns | Static menus with entries |
| **Typical consumer** | LayrzSelectInput, LayrzComboBoxInput | Standalone menu actions |

---

## Placement in the UI

`LayrzAnchoredPanel` is used by:
- `LayrzSelectInput` (desktop) — dropdown list of options
- `LayrzComboBoxInput` (desktop) — editable dropdown with filtered list
- `LayrzSearchInput.icon` mode (desktop) — search results panel anchored to icon
- `LayrzDurationInput` (desktop) — time picker panel

On mobile/compact viewports (`context.isCompact`, width < 960px), these inputs use bottom sheets instead.

---

## Accessibility Notes

- **Focus management**: Focus moves to the panel when opened; returns to anchor on close.
- **Keyboard navigation**: Users can navigate panel content with arrow keys and Tab.
- **Escape key**: Panel closes, restoring focus to the anchor.
- **Semantic clarity**: Content inside the panel keeps its own semantic labels; the panel itself is a transparent container.
