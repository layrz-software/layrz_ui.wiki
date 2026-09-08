# LayrzShortcut

A Material-free, app-wide keyboard-shortcut registry — a thin, ancestry-resolved wrapper around Flutter's `ShortcutRegistry` that gives callers an opaque, dispose-style `register`/`deregister` API instead of managing `ShortcutRegistryEntry` objects by hand.

**Metadata**  
Mirrors: — (no `layrz_theme` equivalent; new to `layrz_ui`)  
Notion: `DESIGN-71`  
Domain: Keyboard  
Primitive: `ShortcutRegistry` / `ShortcutRegistrar` (from `package:flutter/widgets.dart`)  
**Status: Confirmed scope.**

---

## Overview

`LayrzShortcut` does not roll its own key-dispatch mechanism and does not install a second `ShortcutRegistrar`. `WidgetsApp` — which `LayrzApp` is built on — already installs exactly one `ShortcutRegistrar` at its root, so `ShortcutRegistry.of` resolves from any descendant context. `LayrzShortcut` resolves that same registry once and layers three things on top of it that a plain `ShortcutRegistry` caller would otherwise have to write by hand every time:

- an opaque, dispose-style API (`register`/`deregister`) keyed on `LayrzShortcutHandle` instead of a caller-managed `ShortcutRegistryEntry`,
- a debug-time collision assertion that names both competing `debugLabel`s, and
- a documented, non-crashing behaviour for an empty key set.

### Design Principles

- **Installed automatically** — `LayrzApp` installs exactly one `LayrzShortcut` in its subtree, the same way it installs `LayrzSnackbarMessenger`. Application code never constructs one itself.
- **Ancestry-resolved, never global-key-based** — `.of(context)` / `.maybeOf(context)` resolve through an `InheritedWidget` this widget exposes from its `build`, mirroring `LayrzSnackbarMessenger.of`. There is no `GlobalKey` anywhere in this class — `layrz_theme`'s global-key-based messenger caused real trouble in practice, so every ancestry-resolved host in `layrz_ui` follows the same rule.
- **Handle-based lifecycle** — `register` returns an opaque `LayrzShortcutHandle`; the caller passes it back to `deregister` when the registration should end (typically from `dispose()`). Deregistering is idempotent.
- **First-registration-wins conflict policy** — two callers registering the exact same key combination never displace one another silently (see [Conflict Policy](#conflict-policy)).
- **Graceful degradation outside a host** — `LayrzShortcut.maybeOf(context)` returns `null` when there is no ancestor, letting a caller skip binding entirely instead of crashing (see [Graceful Degradation](#graceful-degradation)).
- **App-global for v1** — this is a single, app-wide registry. There is no nested sub-scope mechanism yet (e.g. a modal temporarily shadowing global shortcuts). Installing a second `LayrzShortcut` under an existing one is detected, asserted against in debug, and rendered inertly (its `child` passes through unwrapped) rather than creating a real second scope.

---

## API Structure

### `LayrzShortcut`

```dart
class LayrzShortcut extends StatefulWidget {
  /// The subtree this registry is exposed to via [of]/[maybeOf].
  final Widget child;

  /// Creates a [LayrzShortcut] wrapping [child].
  ///
  /// Application code should not normally construct this directly —
  /// [LayrzApp] installs the one instance an app needs automatically.
  const LayrzShortcut({super.key, required this.child});

  /// Returns the [LayrzShortcutState] from the nearest ancestor [LayrzShortcut].
  ///
  /// Throws (via assert) if no ancestor is found — use [maybeOf] when the
  /// ancestor's presence is not guaranteed.
  static LayrzShortcutState of(BuildContext context);

  /// Returns the [LayrzShortcutState] from the nearest ancestor [LayrzShortcut],
  /// or `null` if there is none.
  static LayrzShortcutState? maybeOf(BuildContext context);
}
```

### `LayrzShortcutState`

The `State` backing `LayrzShortcut`. Exposes the two imperative entry points callers use via `LayrzShortcut.of` / `LayrzShortcut.maybeOf`:

```dart
class LayrzShortcutState extends State<LayrzShortcut> {
  /// Registers [keys] to invoke [onInvoke] when pressed, and returns a
  /// [LayrzShortcutHandle] the caller must eventually pass to [deregister].
  ///
  /// [keys] is the set of [LogicalKeyboardKey]s that must all be held at once
  /// to trigger [onInvoke] (typically one or more modifiers plus a single
  /// non-modifier key, e.g. `{LogicalKeyboardKey.control,
  /// LogicalKeyboardKey.keyS}`). An empty set is a documented no-op: the call
  /// still returns a valid handle, but nothing is ever bound to any key
  /// combination.
  ///
  /// [onInvoke] is called with no arguments whenever the key combination is
  /// pressed while this registration is live.
  ///
  /// [debugLabel] is an optional human-readable name used only in debug-mode
  /// collision messages — it has no effect on runtime behaviour and is never
  /// shown to end users.
  ///
  /// If [keys] is already bound by another live registration from this same
  /// [LayrzShortcutState], this call follows the first-wins conflict policy.
  LayrzShortcutHandle register({
    required Set<LogicalKeyboardKey> keys,
    required VoidCallback onInvoke,
    String? debugLabel,
  });

  /// Releases the registration identified by [handle].
  ///
  /// Idempotent and safe to call more than once for the same [handle], and
  /// safe to call after this widget has unmounted — an unknown or
  /// already-removed handle is a silent no-op, never a throw.
  void deregister(LayrzShortcutHandle handle);
}
```

### `LayrzShortcutHandle`

```dart
/// Opaque token returned by [LayrzShortcutState.register] and consumed by
/// [LayrzShortcutState.deregister].
///
/// Carries no public state and exposes no members of its own — it exists
/// purely as a caller-held identity token. Equality and hashing are the
/// default identity-based implementation: two handles are equal only if they
/// are the same instance.
final class LayrzShortcutHandle {
  const LayrzShortcutHandle();
}
```

Application code never constructs a `LayrzShortcutHandle` directly — it only receives handles back from `register` and passes them on to `deregister`.

---

## Requires `LayrzApp`

`LayrzShortcut` is installed automatically by `LayrzApp`, the same way `LayrzApp` installs `LayrzSnackbarMessenger`. Application code reaches the host from any descendant context via `LayrzShortcut.of(context)` or `LayrzShortcut.maybeOf(context)` — it never constructs a `LayrzShortcut` itself.

A widget test that exercises `register`/`deregister` in isolation (without a full `LayrzApp`) may construct one directly, as long as the tree still has a `ShortcutRegistrar` ancestor — any `WidgetsApp`-based tree (including a bare `LayrzApp`) has one.

---

## Usage

### Registering and deregistering a shortcut

The correct lifecycle registers in `didChangeDependencies` (not `initState` — the `InheritedWidget` `LayrzShortcut.maybeOf` depends on is not guaranteed to be available yet during `initState`) and deregisters in `dispose`. Use `maybeOf` and null-guard so the widget degrades gracefully with no host present:

```dart
class SaveButton extends StatefulWidget {
  const SaveButton({super.key, required this.onSave});

  final VoidCallback onSave;

  @override
  State<SaveButton> createState() => _SaveButtonState();
}

class _SaveButtonState extends State<SaveButton> {
  LayrzShortcutHandle? _handle;
  bool _registered = false;

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    if (_registered) return;
    _registered = true;

    final registry = LayrzShortcut.maybeOf(context);
    if (registry == null) return; // No host — shortcut simply doesn't bind.

    _handle = registry.register(
      keys: {LogicalKeyboardKey.control, LogicalKeyboardKey.keyS},
      onInvoke: widget.onSave,
      debugLabel: 'SaveButton',
    );
  }

  @override
  void dispose() {
    final handle = _handle;
    if (handle != null) {
      LayrzShortcut.maybeOf(context)?.deregister(handle);
    }
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return LayrzButton.save(labelText: 'Save', onTap: widget.onSave);
  }
}
```

`deregister` is safe to call unconditionally, even if the widget was never actually registered (e.g. `_handle` stayed `null` because there was no host) — guard on the handle rather than skip the call defensively.

---

## Conflict Policy

Two callers registering the exact same activator (the same key combination) is treated as **first-wins, never last-wins** — tearing a live binding out from under its current owner just because a second caller happened to register later would be a surprising, silent behaviour change for the first owner.

- **Debug mode**: a duplicate registration throws a `FlutterError` naming both the existing and the new registration's `debugLabel`s, so the collision surfaces immediately during development.
- **Release mode**: the real registration call is skipped for the duplicate, and `register` still returns a live handle — it is simply *inert*: `deregister` on it is a safe no-op, and the existing owner's binding is completely untouched.

Flutter's own `ShortcutRegistry` also asserts internally on duplicate activators; `LayrzShortcut`'s own pre-check exists only to produce a clearer, `debugLabel`-naming message and to control what happens in release mode (first-wins, rather than whatever `ShortcutRegistry` would otherwise do on its own).

---

## Graceful Degradation

Outside a `LayrzApp` (or any `LayrzShortcut` ancestor), `LayrzShortcut.maybeOf(context)` returns `null` — shortcuts simply don't bind. There is no crash and no exception. Anything relying on this pattern (like `LayrzDropdownMenu`, below) stays purely display-only in that context, exactly as it behaved before shortcut binding existed.

Use `LayrzShortcut.of(context)` only where a `LayrzApp` ancestor is guaranteed by construction; use `maybeOf` everywhere a widget must also work standalone (bare widget tests, Storybook-style previews, etc.).

---

## Automatic Menu Integration: `LayrzDropdownMenu`

`LayrzDropdownEntry.shortcut` (a `Set<LogicalKeyboardKey>?`) was previously a **display-only hint** — formatted and rendered right-aligned in the entry row, but bound to no key. It is now **functional**: `LayrzDropdownMenu` auto-registers every enabled entry's non-empty `shortcut` to its `onTap` via the ambient `LayrzShortcut` registry, for as long as the menu widget is mounted. The shortcut fires **without the menu panel ever being opened**.

Key points of the integration:

- Registration happens once in `didChangeDependencies` (guarded so it only runs once) and is re-synced in `didUpdateWidget` whenever `widget.items` changes (compared by identity).
- Resolution uses `LayrzShortcut.maybeOf`, not `LayrzShortcut.of` — a `LayrzDropdownMenu` must keep working (display-only shortcuts, same as before this feature existed) when used outside a `LayrzApp` subtree, e.g. in a widget test that pumps a bare themed tree with no `LayrzShortcut` host.
- `LayrzDropdownLabel` items and disabled entries are filtered out — neither is a valid registration target.
- Each registration is tagged with a `debugLabel` of `LayrzDropdownEntry("<labelText>")`, so a debug-mode collision names the offending menu entry.
- All handles are deregistered in `dispose`, using a cached reference to the `LayrzShortcutState` rather than re-resolving `LayrzShortcut.maybeOf` from `context` — by the time `dispose` runs, the element is already defunct and establishing a new `InheritedWidget` dependency would throw.

```dart
LayrzDropdownMenu(
  builder: (context, controller) => LayrzButton(
    labelText: 'File',
    onTap: controller.isOpen ? controller.close : controller.open,
  ),
  items: [
    LayrzDropdownEntry.save(
      labelText: 'Save',
      onTap: _save,
      shortcut: {LogicalKeyboardKey.control, LogicalKeyboardKey.keyS},
    ),
  ],
)
```

Under a `LayrzApp`, pressing Ctrl+S calls `_save()` directly — the "File" menu never has to be opened. Outside a `LayrzApp` (no `LayrzShortcut` ancestor), the entry still renders its shortcut hint text but the key combination binds nothing, exactly as before this feature existed.

The hint text rendered in the entry row is produced by `formatLayrzShortcut` (see below); it is display formatting only and is unrelated to whether the keys actually bind — binding is entirely the auto-registration behaviour described above.

---

## Display Formatting: `formatLayrzShortcut`

```dart
String formatLayrzShortcut(
  Set<LogicalKeyboardKey>? keys, {
  LayrzPlatform? platform,
})
```

Formats a set of `LogicalKeyboardKey` modifiers and keys into a human-readable, platform-native shortcut hint — this is what `LayrzDropdownEntry` uses to render its right-aligned shortcut text. It has no relationship to whether the keys are actually bound; it is purely a text formatter, independent of `LayrzShortcut`/`LayrzShortcutState`.

| Key | macOS | Windows/Linux |
|---|---|---|
| `meta` | `⌘` | `Win` |
| `control` | `⌃` | `Ctrl` |
| `alt` | `⌥` | `Alt` |
| `shift` | `⇧` | `Shift` |
| other | `keyLabel` (uppercase) | same |

- **Canonical ordering** — since `Set` is unordered, modifiers are sorted canonically: macOS uses `⌃⌥⇧⌘` + key concatenated with no separator (e.g. `⇧⌘S`); Windows/Linux uses `Ctrl`, `Alt`, `Shift`, `Win`, then the key, joined with `+` (e.g. `Shift+Ctrl+S`).
- **Left/right variants** (`controlLeft`, `shiftRight`, etc.) are normalized to their base modifier.
- Returns an empty string if `keys` is `null`, empty, or contains only non-modifier keys Flutter does not recognize.
- `platform` defaults to `LayrzPlatform.current`; pass an explicit platform for testing or cross-platform string generation.

`LayrzDropdownEntry` also hides the shortcut hint entirely (no reserved space) when `LayrzPlatform.isMobile` is true.

---

## Platform Note: No Ctrl↔Cmd Remapping

**`layrz_ui` does not substitute one modifier key for another.** `formatLayrzShortcut` renders whatever `keys` it is given — it never converts `control` to `meta` or vice versa. The application is responsible for deciding which modifier keys to include in the set passed to both `register` and `LayrzDropdownEntry.shortcut`, typically by branching on `LayrzPlatform.isMacOS`:

```dart
final saveShortcut = LayrzPlatform.isMacOS
    ? {LogicalKeyboardKey.meta, LogicalKeyboardKey.keyS}
    : {LogicalKeyboardKey.control, LogicalKeyboardKey.keyS};

LayrzShortcut.of(context).register(
  keys: saveShortcut,
  onInvoke: _save,
  debugLabel: 'Save document',
);
```

Pass different sets per platform if platform-specific shortcuts are wanted (e.g. Cmd+S on macOS, Ctrl+S on Windows/Linux) — `LayrzShortcut` and `formatLayrzShortcut` both operate on exactly the set they are given, with no implicit translation.

---

## Material-Free Construction

`LayrzShortcut` is built entirely without Material or Cupertino imports:

1. **`StatefulWidget` / `State`** — the widget and its registration bookkeeping
2. **`InheritedWidget`** (`_LayrzShortcutScope`, private) — ancestry-based exposure of `LayrzShortcutState`, mirroring `LayrzTheme` and `LayrzSnackbarMessenger`
3. **`ShortcutRegistry` / `ShortcutRegistrar`** (from `package:flutter/widgets.dart`) — the underlying key-dispatch mechanism this widget wraps rather than replaces
4. **`LogicalKeySet` / `VoidCallbackIntent`** (from `package:flutter/services.dart`) — key-combination representation and the intent `WidgetsApp`'s default `VoidCallbackAction` handles

---

## Dependencies

- **`WidgetsApp` / `ShortcutRegistrar`** — installed by `LayrzApp` at its root; `LayrzShortcut` resolves the existing registry rather than installing a second one
- **M1 Theme System** is not required — `LayrzShortcut` has no visual output of its own
- **`LayrzPlatform`** (`lib/src/platform/src/platform.dart`) — used by `formatLayrzShortcut` and by application code deciding which modifier keys to register

---

**Last updated**: 2026-09-08  
**Related documents**: [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md), [`Decisions`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md), [`Roadmap`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/roadmap.md)  
**See also**: [`LayrzDropdownMenu`](LayrzDropdownMenu) (auto-binds entry shortcuts), [`LayrzButton`](LayrzButton)
