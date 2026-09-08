# LayrzResponsiveModal

A thin chooser that presents its content as a `LayrzDialog` on wide viewports and a `LayrzBottomSheet` on narrow ones, adding no behaviour of its own.

**Metadata**
Mirrors: None (new component for layrz_ui)
Phase: M2 Core primitives
Domain: Layout
Primitive: composes `LayrzDialog` + `LayrzBottomSheet`
**Status: Shipped.**

---

## Overview

`LayrzResponsiveModal` exists to remove one duplicated breakpoint branch from consumers that would otherwise write "dialog on desktop, sheet on mobile" themselves. It is a static-method surface — `LayrzResponsiveModal.show<T>()` — resolves which underlying surface to use, and forwards entirely to it. Both `LayrzDialog.show<T>()` and `LayrzBottomSheet.show<T>()` return `Future<T?>` where `null` means dismissed, so this wrapper's contract is identical to either branch on its own; callers never need to branch on which surface was actually used.

**The name is deliberate: `LayrzResponsiveModal`, not `LayrzAdaptiveModal`.** Flutter reserves "adaptive" for platform-switching (`Switch.adaptive` picks Material vs. Cupertino by platform); this component switches on viewport *breakpoint*, which is what "responsive" means in this codebase's own vocabulary (`LayrzBreakpoint`, `LayrzRow`). The rename happened before publication specifically because renaming a published 0.x API later is a breaking change, and the reasoning was judged worth taking now rather than deferring.

**This governs the whole component and deserves to be read before anything else on this page**: presentation is resolved **once**, and never re-evaluated. See **The Decide-Once Rule** below — it is stated first, prominently, because the name "responsive" invites the opposite assumption harder than "adaptive" ever did.

---

## API Structure

### `LayrzResponsiveModal.show<T>()`

```dart
class LayrzResponsiveModal {
  /// Shows the content as a dialog or a bottom sheet, chosen once at call time.
  static Future<T?> show<T>(
    BuildContext context, {
    /// Builds the modal's content. Receives the surface's own context.
    /// For the dialog branch, the built widget is passed as LayrzDialog.show's
    /// `child` escape hatch — see "The Builder-vs-Slots Limitation" below.
    required WidgetBuilder builder,

    /// Overrides which surface is chosen, regardless of viewport width.
    /// Defaults to `context.isCompact`. Pass `true` to force the sheet or
    /// `false` to force the dialog.
    bool? isCompact,

    /// Whether the modal can be dismissed by any route other than an
    /// explicit action (barrier tap, Escape, the X icon on the dialog branch,
    /// drag-dismiss on the sheet branch, and the system/Android back gesture
    /// on both). `null` (the default) infers from `actions` — see "The
    /// `canDismiss` Inference" below for the exact rule.
    bool? canDismiss,

    /// Optional action row (typically `LayrzButton`s), pinned below `builder`'s
    /// content on both branches. `null` or an empty list renders no row.
    /// A non-empty list is also what `canDismiss`'s inference reads — see
    /// "The `canDismiss` Inference" below.
    List<Widget>? actions,

    /// Semantic label for screen readers, forwarded to whichever branch is
    /// chosen. Must be equivalent regardless of surface — see Accessibility.
    String? semanticLabel,

    /// Dialog-branch-only configuration (max width/height). Ignored when the
    /// sheet branch is chosen. Defaults to `const LayrzDialogConfig()`.
    LayrzDialogConfig dialog = const LayrzDialogConfig(),

    /// Sheet-branch-only configuration (snap sizes, initial/min/max size,
    /// drag handle, scrollable). Ignored when the dialog branch is chosen.
    /// Defaults to `const LayrzBottomSheetConfig()`.
    LayrzBottomSheetConfig sheet = const LayrzBottomSheetConfig(),
  });
}
```

### The two config objects

Branch-specific parameters are grouped into `LayrzDialogConfig` (`maxWidth`, `maxHeight`) and `LayrzBottomSheetConfig` (`snapSizes`, `initialSize`, `minSize`, `maxSize`, `showDragHandle`, `scrollable`) rather than flattened onto `show<T>()` as one superset of parameters.

This is deliberate, not incidental grouping: `snapSizes` is meaningless for a dialog (a dialog has no drag-to-resize), and `maxWidth`/`maxHeight` are meaningless for a sheet (a sheet is sized by viewport height fractions, not a fixed pixel box). A flattened superset would show every caller both branches' parameters regardless of which one applies to them, which is worse than two small config objects — a caller configuring the dialog branch is simply never shown `LayrzBottomSheetConfig.snapSizes` in the first place. Builder callbacks were also considered and rejected: a callback shape cannot carry a `///` doc comment per argument the way named fields on a config object can, which the codebase requires for every public parameter.

Truly shared parameters — `builder`, `actions`, `canDismiss`, `semanticLabel` — sit directly on `show<T>()` rather than being duplicated into both config objects. `canDismiss` is forwarded to both branches, resolved from `actions` first (see **The `canDismiss` Inference** below).

---

## Usage Examples

### Default Behaviour (Viewport-Driven)

```dart
final selected = await LayrzResponsiveModal.show<String>(
  context,
  semanticLabel: 'Choose an option.',
  builder: (context) => _buildOptionList(context),
);
// Presented as a LayrzDialog at >= 960px viewport width,
// a LayrzBottomSheet below it — decided once, at this call.
```

### Forcing the Sheet at a Wide Breakpoint

```dart
// A picker with a long option list may want the sheet's full-height
// scrolling even on a desktop-width viewport.
await LayrzResponsiveModal.show<void>(
  context,
  isCompact: true,
  builder: (context) => _buildLongOptionList(context),
);
```

### Configuring Both Branches

```dart
await LayrzResponsiveModal.show<void>(
  context,
  builder: (context) => _buildDetail(context),
  dialog: const LayrzDialogConfig(maxWidth: 560, maxHeight: 720),
  sheet: const LayrzBottomSheetConfig(snapSizes: [0.4, 0.9]),
);
```

---

## Behavior

### Choosing By Viewport Width

The presentation is resolved via `context.isCompact` — `true` below the `sm`/`md` breakpoint boundary at 960 logical pixels, `false` at or above it — the same boundary [D52](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d52-picker-surfaces-are-adaptive--anchored-overlay-on-desktop-bottom-sheet-below-md) already uses for this exact dialog-vs-sheet choice in the M3 picker family.

**Container width via `LayoutBuilder` was considered and rejected.** `LayrzLayout`'s own `resolveLayrzLayoutPresentation` deliberately reads `LayoutBuilder` constraint width instead of viewport width, because `LayrzLayout` can operate inside a constrained container (an embedded shell) and its own presentation should respond to the space it is actually given. A modal is a different case: it is presented over the whole screen, regardless of where `LayrzResponsiveModal.show` was called from, so the honest input is the viewport itself. Feeding the resolver a constrained container's width instead would make the dialog-vs-sheet choice depend on an accident of where the calling widget happens to sit in the tree, rather than on the screen the user is actually looking at.

### The Decide-Once Rule

**Presentation is resolved exactly once, at `show()` call time, and is never re-evaluated for the life of the route.** This is the single most important thing to understand about this component, and it is stated prominently rather than left as a footnote precisely because the name "responsive" invites the opposite assumption harder than the earlier name "adaptive" did.

Concretely: there is no `LayoutBuilder`, no `MediaQuery` listener, and nothing installed in the widget tree that could rebuild across the breakpoint. A modal opened on a wide window and then resized narrow **stays on the surface it opened with** for the entire life of that route — it does not tear down a dialog and push a sheet, or vice versa, when the viewport crosses 960px mid-route.

This is deliberate, not a missing feature: re-evaluating the presentation across a resize **is** behaviour, and `LayrzResponsiveModal`'s entire premise is that it adds none — it picks a presentation once and forwards, and anything that cannot be expressed as "forward to one branch or the other" belongs on the underlying component, not here.

There is a shipped precedent for the exact failure mode this avoids: version 0.0.14 fixed `LayrzScaffoldShell` throwing `setState() or markNeedsBuild() called during build` when the viewport crossed the compact breakpoint while its detail sheet was open — a re-evaluate-on-resize design produces exactly that class of bug. Both directions of this rule are covered by tests: one confirms the presentation does not change when the viewport crosses the breakpoint while the route is already open, and a companion test confirms the same for the reverse crossing.

### The `isCompact` Per-Call Override

`isCompact` defaults to `context.isCompact` but can be overridden explicitly in either direction — pass `true` to force the sheet branch even on a wide viewport (a picker with a long option list may prefer the sheet's full-height scroll over a cramped dialog), or `false` to force the dialog branch even on a narrow one. The override is read once, at the same call-time moment as the default — it does not change the decide-once rule above.

### The `canDismiss` Inference

`canDismiss` is forwarded to **both** branches, and an unset (`null`) value **infers from `actions`**, mirroring [LayrzDialog.show](LayrzDialog)'s own rule exactly: dismissible (`true`) when `actions` is `null` or empty — nothing to answer with — not dismissible (`false`) when `actions` is a non-empty list, since a modal offering a decision should not be escapable by anything other than answering it. This resolved value is computed **once**, from this wrapper's own `actions`, before branching, and passed to both [LayrzDialog.show](LayrzDialog)'s `canDismiss` and [LayrzBottomSheet.show](LayrzBottomSheet)'s `canDismiss` (non-nullable there, so it receives the resolved `bool` directly). Passing `canDismiss` explicitly (`true` or `false`) always wins over the inference, on either branch — only the unset (`null`) case infers.

**This closes a real defect, not a hypothetical one.** Two earlier iterations of this API each failed to lock the modal in when `actions` were supplied:

1. Before `actions` existed on `LayrzResponsiveModal.show` at all, a caller had no way to pass an action row through this wrapper in the first place.
2. Once `actions` was added, the dialog branch still did not lock in: `actions` was composed into the dialog branch's `child` slot (see the pinned-actions example below) rather than forwarded to [LayrzDialog.show](LayrzDialog)'s own `actions` parameter — so that method always saw `actions: null` from this wrapper and inferred a freely-dismissible default regardless of what the caller actually passed to `LayrzResponsiveModal.show`. The sheet branch separately hardcoded `canDismiss ?? true`, with no inference from `actions` at all. A caller who supplied `actions` to "lock in" a decision-bearing modal instead got one dismissible by a stray barrier tap, Escape, or (on the sheet) a downward swipe — on **both** branches.

The fix computes the inference from this wrapper's own `actions` — not from what either branch happens to receive — and applies it uniformly. Every non-action dismissal route is covered on both branches: barrier tap, Escape, the system/Android back gesture on both, plus the dialog's X icon and the sheet's drag-to-dismiss. The sheet's single `canDismiss` flag already gated drag-to-dismiss before this fix (see [LayrzBottomSheet](LayrzBottomSheet)); what was missing was `LayrzResponsiveModal` ever passing it a `true`-inferring value in the first place.

### The Builder-vs-Slots Limitation

`LayrzDialog` offers structured `title`/`content`/`actions` slots plus a `child` escape hatch, and `LayrzBottomSheet` offers its own `actions` slot alongside `builder` (see [LayrzDialog](LayrzDialog) and [LayrzBottomSheet](LayrzBottomSheet)). `LayrzResponsiveModal.show` now has its own `actions` parameter (pinned below `builder`'s content on both branches — see **The `canDismiss` Inference** above for how it also feeds that flag's default), but still exposes no `title`/`content` parameter of its own — only `builder` and `actions`.

**The `title`/`content` gap is a deliberate API limitation, not an oversight.** The same `builder` result must serve both branches: on the dialog branch it is composed into `LayrzDialog.show`'s `child` escape hatch (alongside `actions`, when supplied — see `_DialogBodyWithPinnedActions` in `responsive_modal.dart`), and passed directly as `LayrzBottomSheet.show`'s `builder` on the sheet branch. `LayrzDialog`'s structured `title`/`content` slots are not reachable through this wrapper — there is no way for one `builder` result to populate that slotted shape without the sheet branch, which has no equivalent slots, simply not knowing what to do with it.

A caller who needs `LayrzDialog`'s structured `title`/`content` slots specifically — rather than one freeform `builder` widget — should call `LayrzDialog.show` directly instead of going through this wrapper. `actions`, unlike `title`/`content`, is available on both this wrapper and both underlying branches.

### `LayrzModalPresentation` and its resolver

The presentation choice is expressed as its own enum, `LayrzModalPresentation` (`dialog` / `sheet`), and resolved by a free function:

```dart
LayrzModalPresentation resolveLayrzModalPresentation({
  required double width,
  required LayrzTokens tokens,
});
```

**Deliberately not `LayrzLayoutPresentation`.** That enum (`expanded` / `drawer`, from `lib/src/layout/`) means navigation chrome — a fixed rail versus an off-canvas drawer — and neither of its members can be repurposed to mean "dialog" or "sheet" without redefining what the enum stands for everywhere else it is used. A modal surface is a different concept from navigation chrome, so it gets its own enum.

`resolveLayrzModalPresentation` borrows its *shape* from `resolveLayrzLayoutPresentation` — a free function, testable directly at its boundaries without pumping a widget — while feeding it viewport width instead of container width, per the rejection above.

### Accessibility

Both branches must announce equivalently to assistive technology — the breakpoint that put a given user on a dialog versus a sheet must never change what they hear, since `semanticLabel` is forwarded verbatim to whichever branch is chosen. This is covered by a dedicated test asserting both branches announce the same semantic label.

---

## Placement in the UI

`LayrzResponsiveModal` is available to any future consumer that would otherwise duplicate the "dialog on desktop, sheet on mobile" branch itself. All 14 shipped M3 pickers (`LayrzDateInput`, `LayrzDateRangeInput`, `LayrzDateTimeInput`, `LayrzDateTimeRangeInput`, `LayrzTimeInput`, `LayrzTimeRangeInput`, `LayrzMonthInput`, `LayrzMonthRangeInput`, `LayrzColorInput`, `LayrzEmojiInput`, `LayrzMultiSelectInput`, `LayrzSelectInput`, `LayrzComboBoxInput`, `LayrzDurationInput`) have since been migrated onto it: each now opens through `LayrzResponsiveModal.show` (dialog on desktop, bottom sheet on compact) and composes a `LayrzPickerDialogHeader` for its title bar. The old desktop-only `LayrzEndDrawer` container they previously paired with has been removed and deleted from the codebase.

---

## Related

- [LayrzDialog](LayrzDialog) — the wide-viewport branch
- [LayrzBottomSheet](LayrzBottomSheet) — the narrow-viewport branch
- [LayrzLayout](LayrzLayout) — owns `LayrzLayoutPresentation`, the navigation-chrome enum this component's own enum is deliberately not reused from
- **Repo**: [D52 — Picker Surfaces Are Adaptive](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d52-picker-surfaces-are-adaptive--anchored-overlay-on-desktop-bottom-sheet-below-md)

---

**Last updated**: 2026-08-27
**Status**: Shipped
