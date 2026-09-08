# LayrzSnackbar

A Material-free transient feedback toast — a white card with title, description, and severity typing — shown through an overlay-backed messenger that stacks, drains, and dismisses toasts without any `Scaffold` dependency.

**Metadata**
Mirrors: `ThemedSnackbar` and `ThemedSnackbarMessenger` (layrz_theme) — with deliberate behaviour changes, see [Behaviour changes from ThemedSnackbar](#behaviour-changes-from-themedsnackbar)
Phase: M5 (Layout & Navigation)
Domain: Feedback
Primitive: Built on `Overlay` and `OverlayEntry` (Flutter SDK)
**Status: Shipped.**

---

## Overview

`LayrzSnackbar` is an immutable data payload — it holds no `BuildContext`, no animation state, and no overlay knowledge. It is always shown through a `LayrzSnackbarMessenger` ancestor, which owns the overlay, the queue, per-toast entry/drain animation, hover-pause, accordion stacking, and every dismissal path.

**There is nothing to set up.** `LayrzApp` installs the messenger host in its subtree automatically, the same way it installs `LayrzTheme` — application code never constructs, wires, or `builder:`-wraps a `LayrzSnackbarMessenger` itself. The only thing a caller ever does is reach the already-installed host from a `BuildContext`:

```dart
LayrzSnackbarMessenger.of(context).show(
  const LayrzSnackbar(
    titleText: 'Changes saved',
    descriptionText: 'Your profile has been updated successfully.',
    type: LayrzSnackbarType.success,
  ),
);
```

Design highlights (DESIGN-60, "Snackbar Directions"):

- **White-card treatment** — the card surface stays white/light regardless of severity; the icon and title are painted in the semantic (or custom) accent color, and the description stays a neutral grey. This supersedes an earlier filled/full-color build of the same component.
- **Duration-driven dismissal** — `duration` is the single source of truth for whether a toast auto-dismisses: non-null (default 10s) shows a bottom-edge progress bar and a close button and auto-dismisses on timeout; explicit `null` makes the toast persistent, with no bar, no close button, and no auto-dismiss.
- **Action buttons below the content** — an optional row of caller-supplied `LayrzButton`s, wrapping on compact viewports.
- **Accordion deck at rest, fans out on hover** — at rest, toasts sit in a compact deck: the newest card is fully visible, older ones peek a slim sliver behind it. Hovering fans the deck out so every card's full content is readable with no overlap, and pauses the drain for every visible card; moving away collapses it back.
- **Placement: top-center on every breakpoint** (not top-right, not bottom), inset below the safe area / status bar on compact viewports.
- **Context-only access, auto-installed** — no global key anywhere in the messenger; `.of(context)`/`.maybeOf(context)` resolve by tree ancestry only.

---

## Showing a snackbar

Because `LayrzApp` installs the host automatically, showing a snackbar is a single call from any descendant's `BuildContext` — no messenger wiring, no `builder:` setup, nothing to construct beforehand:

```dart
LayrzSnackbarMessenger.of(context).show(
  const LayrzSnackbar(
    titleText: 'Changes saved',
    descriptionText: 'Your profile has been updated successfully.',
    type: LayrzSnackbarType.success,
  ),
);
```

- `LayrzSnackbarMessenger.of(context)` — resolves the nearest ancestor's state; **throws** a `FlutterError` if none is found. In application code this should always succeed, since `LayrzApp` installs the host automatically; in a widget test that hasn't wrapped its tree with a `LayrzSnackbarMessenger`, wrap it or use `maybeOf` instead.
- `LayrzSnackbarMessenger.maybeOf(context)` — same lookup, returns `null` instead of throwing. Useful in tests or partial trees where a messenger ancestor is not guaranteed.
- `show(LayrzSnackbar)` and its alias `showSnackbar(LayrzSnackbar)` — both enqueue the toast; `showSnackbar` exists to match the name callers may expect from `ThemedSnackbarMessenger`'s prior art.
- `dismissAll()` — clears every queued toast, visible or collapsed.

**This is the only public call surface.** There is no static, context-free accessor, no `GlobalKey`, and nothing to pass to `LayrzApp` — see [Auto-install and no global key](#auto-install-and-no-global-key) for why.

---

## Visual anatomy

Each card is a white/light `Container` (rounded corners, subtle neutral border, soft drop shadow), laid out top to bottom as:

1. **Progress bar** — only rendered when `duration != null` (auto-dismiss); flush against the bottom edge, filled in the accent color, draining from full width to zero as `duration` elapses. A persistent toast (`duration == null`) renders no bar at all.
2. **Content row** — `[semantic icon, accent-colored] [title (accent) + description (neutral grey), stacked] [close LayrzButton — aside slot, auto-dismiss only]`.
3. **Actions row** (only when `actions` is non-empty) — a wrapping row of the caller's `LayrzButton`s, laid out below the content row.

The aside slot at the end of the content row is reserved for the close affordance only — action buttons never render there; they always render in the row below the content. The close button itself only appears when the toast is auto-dismissing (`duration != null`); a persistent toast shows neither the progress bar nor the close button.

The whole card is tappable when `onTap` is set (see [`onTap` — whole-card action](#ontap--whole-card-action)); this is independent of the actions row, which has its own per-button tap handling.

---

## `LayrzSnackbar` — the payload

```dart
const LayrzSnackbar({
  required String titleText,
  required String descriptionText,
  LayrzSnackbarType type = LayrzSnackbarType.success,
  IconData? icon,
  Color? color,
  Duration? duration = const Duration(seconds: 10),
  VoidCallback? onTap,
  List<LayrzButton> actions = const [],
});
```

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `titleText` | `String` | required | Bold first line of the card (13px/500), painted in the accent color. Read aloud together with `descriptionText` by the live-region announcement. |
| `descriptionText` | `String` | required | Second line (12px, line-height 1.4), painted in a neutral grey token. This is `ThemedSnackbar.message`, renamed — see [Behaviour changes](#behaviour-changes-from-themedsnackbar). |
| `type` | `LayrzSnackbarType` | `.success` | Drives the icon + accent color painted on the white card. See [LayrzSnackbarType](#layrzsnackbartype). |
| `icon` | `IconData?` | `null` | Valid **only** when `type` is `.custom`. |
| `color` | `Color?` | `null` | Valid **only** when `type` is `.custom`. |
| `duration` | `Duration?` | `Duration(seconds: 10)` | **The single source of truth for dismissal.** Flat 10 seconds across every `type` — see [Duration model](#duration-model). Pass `null` explicitly to make the toast persistent. |
| `onTap` | `VoidCallback?` | `null` | Whole-card tap action. When set, tapping the card body **runs the callback and then dismisses** the toast — see [`onTap`](#ontap--whole-card-action). |
| `actions` | `List<LayrzButton>` | `[]` | Buttons rendered **below** the title/description content. Strictly typed as `LayrzButton` — no other widget type is accepted. See [`actions` — button row](#actions--button-row). |

There is no `child`/`Widget` body slot — `LayrzSnackbar` is text-only by design (title + description), keeping the announcement and the layout predictable. There is also no separate `isDismissible` field — see [Duration model](#duration-model) for why dismissal is derived entirely from `duration`.

Two read-only convenience getters mirror `duration`:

- `isAutoDismiss` — `true` exactly when `duration != null`.
- `isPersistent` — `true` exactly when `duration == null`.

### The custom-type contract

`icon` and `color` are a matched pair, gated by `type`, and enforced by a **two-way** debug assertion:

- `type == LayrzSnackbarType.custom` ⇒ `icon` and `color` **must both be non-null**.
- `type != LayrzSnackbarType.custom` ⇒ `icon` and `color` **must both be null** — the type itself determines the icon and accent color, and a caller cannot silently pass a `color` that a non-custom type would ignore.

```dart
LayrzSnackbarMessenger.of(context).show(
  LayrzSnackbar(
    titleText: 'Cross-post to Slack',
    descriptionText: 'Custom color and icon example.',
    type: LayrzSnackbarType.custom,
    icon: MdiIcons.slack,
    color: const Color(0xFF4A154B),
  ),
);
```

---

## `LayrzSnackbarType`

```dart
enum LayrzSnackbarType {
  custom,
  success,
  danger,
  warning,
  info,
  context,
}
```

Note **`.danger`, not `.error`** — this mirrors `LayrzAlertType` and the repo's `danger` color token, for naming consistency across the design system.

| Type | Icon (`MdiIcons`) | Accent color (icon + title, on the white card) |
|---|---|---|
| `success` (default) | `checkCircle` | `tokens.colors.success.shade800` |
| `danger` | `alertCircle` | `tokens.colors.danger.shade700` |
| `warning` | `alert` | `tokens.colors.warning.shade600` |
| `info` | `information` | `tokens.colors.info.shade800` |
| `context` | `messageText` | `tokens.colors.contextual.shade800` |
| `custom` | caller-supplied | caller-supplied |

For every non-custom type, the icon and title are painted in the resolved accent color over the white card surface — the same darker shade step used by an earlier filled treatment, dark enough to read clearly as colored text/icon rather than as a filled background. The description always stays a neutral grey regardless of `type`. A custom `color` is used as-is for the accent, on the assumption the caller picked a hue legible on white.

---

## Duration model

`duration` is the **single source of truth** for whether a toast auto-dismisses — there is no separate `isDismissible` field:

- **Non-null (default `Duration(seconds: 10)`, flat across every `type` — no severity scaling):** the toast **auto-dismisses**. The card shows the draining bottom-edge progress bar, runs the drain timer, auto-dismisses on timeout, and shows the close `LayrzButton`. `isAutoDismiss` is `true`.
- **Explicit `null`:** the toast is **persistent**. No progress bar, no drain timer, no auto-dismiss, and no close button. It can only be removed programmatically — `dismissAll()`, an `actions` button's `onTap`, or the whole-card `onTap` if set. `isPersistent` is `true`.

```dart
// Auto-dismisses after 10s (the default), with a bar and a close button:
LayrzSnackbarMessenger.of(context).show(
  const LayrzSnackbar(titleText: 'Saved', descriptionText: 'Done.'),
);

// Auto-dismisses after an explicit 5s:
LayrzSnackbarMessenger.of(context).show(
  const LayrzSnackbar(
    titleText: 'Saved',
    descriptionText: 'Done.',
    duration: Duration(seconds: 5),
  ),
);

// Persistent — no bar, no close button, no auto-dismiss:
LayrzSnackbarMessenger.of(context).show(
  const LayrzSnackbar(
    titleText: 'Syncing…',
    descriptionText: 'This clears automatically once the sync finishes.',
    duration: null,
  ),
);
```

**Hovering the deck pauses the drain** for every visible toast — the countdown resumes exactly where it left off on hover-exit. This is a no-op for persistent toasts, which have no drain to pause.

This is a deliberate replacement of an earlier severity-scaled duration model (3–8 seconds per `type`, with an 8-second floor when `onTap` was set) — see [Behaviour changes](#behaviour-changes-from-themedsnackbar).

---

## `onTap` — whole-card action

When `onTap` is supplied, the whole card becomes tappable. Tapping the card body **runs `onTap` and then dismisses** the toast in one step — there is no mode where tapping fires the callback without also dismissing.

`onTap` is distinct from `actions`: the whole-card tap always dismisses after running, while an individual `actions` button's own `onTap` does **not** dismiss automatically (see below).

```dart
LayrzSnackbarMessenger.of(context).show(
  LayrzSnackbar(
    titleText: 'Item deleted',
    descriptionText: 'Tap to undo this action.',
    type: LayrzSnackbarType.context,
    onTap: () => restoreDeletedItem(),
  ),
);
```

---

## `actions` — button row

`actions` renders a row of caller-supplied `LayrzButton`s **below** the title/description content, wrapping onto additional lines on compact viewports. It is typed as `List<LayrzButton>` — not a generic `Widget` list — so only `LayrzButton` is ever accepted; there is no way to slip an arbitrary widget into the row.

Each button is self-styled: the caller picks its own `type`/`style`/`color`, so a semantic action can be tinted to match the toast's severity while a secondary action stays neutral. Multiple buttons are supported.

**Tapping an action button runs that button's own `onTap` only — it does not automatically dismiss the toast.** This is different from the whole-card `onTap`, which always dismisses after running. If an action should also close the toast, its own `onTap` needs to call the messenger's dismissal itself (for example, by capturing the messenger and calling `dismissAll()`, or by structuring the call site so the action's callback also removes the toast).

```dart
LayrzSnackbarMessenger.of(context).show(
  LayrzSnackbar(
    titleText: 'Rule triggered',
    descriptionText: 'Speed limit exceeded on Unit 42.',
    type: LayrzSnackbarType.warning,
    actions: [
      LayrzButton(
        labelText: 'Manage rule',
        type: LayrzButtonType.warning,
        onTap: () => openRuleSettings(),
      ),
      LayrzButton(
        labelText: 'Dismiss',
        style: LayrzButtonStyle.outlined,
        onTap: () {},
      ),
    ],
  ),
);
```

---

## The close affordance is a `LayrzButton`

The close control is a library-built `LayrzButton` (`LayrzButtonStyle.textFab`, `MdiIcons.close`) rendered in the aside slot at the end of the content row — the caller never supplies it. It only appears when the toast is auto-dismissing (`duration != null`, i.e. `isAutoDismiss`); a persistent toast (`duration == null`) renders no close button at all. Its label is sourced from the l10n layer so it can be localized like the rest of the library.

---

## `LayrzSnackbarMessenger`

```dart
const LayrzSnackbarMessenger({
  required Widget child,
  double maxWidth = 440,
  EdgeInsets padding = const EdgeInsets.all(16),
  int maxVisible = 3,
});
```

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `child` | `Widget` | required | The subtree this messenger hosts. Painted as a sibling under the messenger's own `Overlay`, so toast presentation never shifts `child`'s layout. |
| `maxWidth` | `double` | `440` | Maximum card width, in logical pixels. |
| `padding` | `EdgeInsets` | `EdgeInsets.all(16)` | Inset from the edges of the overlay. On compact viewports, the effective top inset is the larger of `padding.top` and the device's top safe-area padding, so the stack never sits under a notch or status bar. |
| `maxVisible` | `int` | `3` | Maximum toasts visible in the accordion deck at once — see [Accordion-at-rest, fan-out-on-hover](#accordion-at-rest-fan-out-on-hover). Configurable per call site; pass a larger value (e.g. `50`) to effectively disable the overflow affordance. |

**Application code does not construct this widget.** `LayrzApp` installs exactly one `LayrzSnackbarMessenger` in its subtree automatically — see [Auto-install and no global key](#auto-install-and-no-global-key). The constructor and the widget class remain public only so the auto-install guard has something to detect; there is no supported reason for a caller to instantiate it directly.

---

## Auto-install and no global key

`LayrzApp` installs the snackbar host **automatically**, the same way it installs `LayrzTheme` — as a descendant of `LayrzTheme` (so tokens and l10n resolve inside it) and an ancestor of the routed content (so any screen's context can reach it), on both the default and `.router` build paths. There is nothing to add to `LayrzApp`'s constructor and nothing to pass to a `builder:` slot.

`.of(context)` and `.maybeOf(context)` resolve by **tree ancestry only**, via an `InheritedWidget` the messenger exposes — mirroring how `LayrzTheme.of(context)` works. **There is no global key anywhere in this class**, and no static, context-free accessor exists.

This is a deliberate departure from `ThemedSnackbarMessenger` (layrz_theme), which used a `GlobalKey`-backed static accessor for callers without a `BuildContext`. That pattern caused a lot of trouble in practice, and the theme package itself later moved away from it — `layrz_ui` does not reintroduce it, not even as a private implementation detail. A caller without a `BuildContext` at hand (a service or repository layer, for instance) needs to thread one through, or raise the event to a layer that has one — there is no bypass.

If application code constructs an additional `LayrzSnackbarMessenger` inside a subtree that already has one as an ancestor — which should not normally happen, since `LayrzApp` installs the only one needed — the inner widget detects the ancestor, asserts in debug ("`LayrzApp` already installs a snackbar host; remove this one"), and renders its `child` inertly instead of installing a second overlay. `.of(context)` always resolves to the outermost (first-installed) host either way.

---

## Placement

**Top-center on every breakpoint** — this is the team's voted placement (superseding an earlier top-right draft), and it holds on compact as well as desktop/tablet, inset below the safe area so the stack never sits under a notch or status bar.

---

## Accordion-at-rest, fan-out-on-hover

Up to `maxVisible` (default 3) toasts are visible at once, newest on top. The deck has two states:

- **At rest (no hover):** a **compact stacked deck**. The front (newest) card shows its full content; each older card behind it peeks out a **slim sliver further down** — a small downward offset per depth, like a stacked deck of cards — just enough to signal "there are more behind" without clipping into unreadable content. Peeking cards are slightly faded; the front card is always full opacity.
- **On hover:** the deck **fans out downward into a full readable stack** — every card spreads apart enough to show its complete title and description at full opacity, with no overlap, and collapses back to the compact deck on hover-exit. **Hovering also pauses every visible entry's drain timer**; moving the pointer away resumes every drain from where it left off.

Newest is always on top; older cards peek and expand **downward** from the top-center anchor, so the deck grows down the screen as it fans out. Anything queued beyond `maxVisible` collapses into a **"+N · Dismiss all"** affordance above the deck — nothing is dropped silently.

At rest, only the front card responds to taps and swipe; on hover, once the deck is fully fanned out and every card is fully readable, each visible card becomes interactive (its own tap/swipe). The overflow affordance is deliberately labelled ("Dismiss all"), not a bare count — a number-only chip reads as a passive counter, not a button, and a silent tap-to-clear-all would be a surprise, unrecoverable action. Tapping it calls `dismissAll()`.

---

## Dismissal

A toast can be dismissed by:

1. **Timeout** — `duration` elapses (only applies when `duration != null` — see [Duration model](#duration-model)).
2. **Close tap** — the close `LayrzButton`, only rendered when the toast is auto-dismissing (`duration != null`).
3. **Whole-card tap** — only when `onTap` is set; runs the callback and dismisses in the same step.
4. **Swipe** — both **swipe-up** and **swipe-right** dismiss a toast (a top-anchored toast supports either direction).
5. **`dismissAll()`** — the only path that removes a **persistent** (`duration == null`) toast besides an explicit `onTap`/`actions` dismissal, since it has no timeout and no close button.

Tapping an `actions` button does **not** dismiss on its own (see [`actions` — button row](#actions--button-row)).

A race between two dismissal paths firing in the same frame (for example, an auto-expiry racing a close-tap) is guarded — a toast is only ever torn down once.

---

## Accessibility

- The card is a **live region**, announcing `titleText` and `descriptionText` together as one string when the toast is first presented — the full message is what a screen-reader user hears, not just a fragment.
- The close `LayrzButton` carries its own semantic label, sourced from the `LayrzUiL10nSnackbarMixin` l10n namespace so it can be localized like the rest of the library.
- Interaction states (hover on the close button, each action button, and the overflow chip) vary color and opacity only — never geometry — consistent with the rest of the design system (decision D15).
- The overflow affordance carries its own semantic label ("Dismiss all" by default), also sourced from the l10n layer.

---

## Behaviour changes from `ThemedSnackbar`

These are **deliberate**, not accidental, differences from the layrz_theme component this replaces:

- **White-card treatment, not filled.** `ThemedSnackbar` painted the whole card surface in a solid semantic color with white text/icons. `LayrzSnackbar` keeps the card white/light and paints the icon and title in the semantic (or custom) accent color instead, with the description in a neutral grey.
- **Context-only access, auto-installed, no global key.** `ThemedSnackbarMessenger` exposed a `GlobalKey`-backed static accessor for callers without a `BuildContext`. `LayrzSnackbarMessenger` deliberately does not repeat that pattern — it resolves by tree ancestry only via `.of(context)`/`.maybeOf(context)`, and `LayrzApp` installs the host automatically, so there is nothing for application code to wire up in the first place. See [Auto-install and no global key](#auto-install-and-no-global-key).
- **`actions: List<LayrzButton>` replaces a generic action affordance.** Callers can now supply multiple, independently-styled `LayrzButton`s rendered below the content, rather than a single icon-only chip.
- **Dismissal is duration-driven; `isDismissible` is removed entirely.** `ThemedSnackbar` had an `isDismissible` field that stored a value but never actually gated the close button — it always rendered. `LayrzSnackbar` has no such field at all: `duration` is the single source of truth. Non-null (including the 10s default) auto-dismisses with a progress bar and a close button; explicit `null` makes the toast persistent, with neither.
- **Duration is a flat 10-second default, not severity-scaled.** An earlier build of this component resolved the default per `type` (3–8 seconds) with an 8-second floor when `onTap` was set. The final design flattens this: every `type` defaults to `Duration(seconds: 10)`, and the only way to opt out of auto-dismissal is passing `duration: null` explicitly.
- **`.danger`, not `.error`.** The severity enum value is named to match `LayrzAlertType` and the repo's `danger` color token.
- **`descriptionText` is the renamed `message`.** Same role (the body content), new name, matching this library's `*Text` suffix convention for plain-text parameters.

---

## Dependencies

- **M1 Theme System** (`LayrzTheme`, `LayrzThemeData`, `LayrzTokens`) — color tokens for the accent, border, and description colors.
- **Buttons module** (`LayrzButton`) — the close affordance and every `actions` entry.
- **Flutter SDK Overlay** (`Overlay`, `OverlayEntry`) — the messenger's rendering surface; no `Scaffold` or `ScaffoldMessenger` involved.
- **flutter_material_design_icons** (`MdiIcons`) — per-type icon glyphs.

---

**Last updated**: 2026-09-03
**Related documents**: [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions (D15)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)
