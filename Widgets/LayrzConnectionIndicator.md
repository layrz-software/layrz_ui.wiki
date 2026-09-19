# LayrzConnectionIndicator

A live connection/telemetry status indicator with two render modes.

**Metadata**
Predecessor: `TelemetryIndicator` (`layrz_theme`) — a Material-based port, modernized
Phase: M8/M9 (DESIGN-209)
Domain: Feedback
Primitive: Hand-rolled (`LayrzBadgeVisual` + `LayrzTooltip` + `DecoratedBox`, no Material)
**Status: Merged · Review required.**

---

## Overview

`LayrzConnectionIndicator` resolves one of 5 states from how long ago a device (or asset, or
connection) last reported data, and re-renders itself once a minute so the indicator stays live
without the caller polling or rebuilding it:

```dart
LayrzConnectionIndicator(
  receivedAt: device.lastTelemetryAt,
  mode: LayrzConnectionIndicatorMode.dot,
  clock: appClock, // a caller-owned ValueListenable<DateTime>
)
```

```dart
LayrzConnectionIndicator(
  receivedAt: device.lastTelemetryAt,
  mode: LayrzConnectionIndicatorMode.full,
  clock: appClock,
  child: Text(device.name),
)
```

```dart
// .dot also accepts an optional child: the dot then overlays the child's
// bottom-right corner via LayrzBadge instead of rendering bare.
LayrzConnectionIndicator(
  receivedAt: device.lastTelemetryAt,
  mode: LayrzConnectionIndicatorMode.dot,
  clock: appClock,
  child: LayrzAvatar.icon(icon: MdiIcons.account),
)
```

## The 5-state model

State is a pure function of elapsed time since `receivedAt`, exposed directly as
`resolveLayrzConnectionState({receivedAt, now, times})` for unit testing without a widget tree:

| State | Elapsed since `receivedAt` | Color |
|---|---|---|
| Online | 0 – `LayrzConnectionTimes.online` (default 15 min) | `tokens.colors.success` |
| Idle | up to `LayrzConnectionTimes.idle` (default 60 min) | `tokens.colors.warning` |
| Offline | up to 30 days (fixed) | `tokens.colors.danger` |
| Disconnected | 30 days or more (fixed) | `tokens.colors.fg1` |
| No data | `receivedAt == null` | `tokens.colors.contextual` |

Only the online/idle boundaries are configurable (via `connection`); the 30-day
offline→disconnected boundary and the no-data state are fixed constants — no caller has asked for
those to vary, and hardcoding them keeps the 5-state model simple to reason about.

## Two render modes

### `.dot`

Renders a small colored dot, wrapped in a `LayrzTooltip` whose content is the state label plus a
humanized "time ago" string, e.g. `"Connected (2 minutes ago)"`.

`child` is **optional** in `.dot` mode:

- **No `child`** — the classic bare dot: `LayrzBadgeVisual` with an explicit `color` override, with
  a `Semantics` wrapper carrying the announcement directly on the dot (since `LayrzBadgeVisual` has
  no built-in semantics of its own).
- **With a `child`** — the dot is overlaid on the child's bottom-right corner via `LayrzBadge`
  instead (`type: .custom`, `color:` the resolved state color). `LayrzBadge` already merges its own
  `Semantics` node from the `label` it's given, so the connection announcement is passed straight
  through as that `label` and no separate `Semantics` wrapper is added — avoiding a duplicated
  announcement.

Use `.full` instead when the content itself should sit inside the state-colored chrome rather than
have a dot overlaid on a corner.

### `.full`

The state color wraps the caller-supplied `child` as a pill-shaped chrome: background tinted to the
resolved state color, foreground/icon color derived via `Color.contrastColor` (from
`LayrzColorExtensions`) so text/icons on top of any state color stay legible. The widget never
invents its own label or timestamp content inside `.full` — the state color alone conveys status,
and `child` is entirely caller-owned (an asset name, an icon, anything).

`.full` **requires** a non-null `child` — omitting one throws an `AssertionError` at construction.

## `LayrzConnectionTimes` — and why it's not `layrz_models`' `Connection`

`layrz_ui` has no dependency on `layrz_models` and must not gain one. The old `TelemetryIndicator`
in `layrz_theme` took a `Connection` model from `layrz_models` for its thresholds; this package
defines its own, independent `LayrzConnectionTimes` instead:

```dart
class LayrzConnectionTimes {
  final Duration online; // default 15 minutes
  final Duration idle;   // default 60 minutes
}
```

`LayrzConnectionTimes.defaults()` gives the 15/60-minute defaults documented above.
`LayrzConnectionIndicator.connection` is nullable — passing `null` uses those defaults.

Downstream packages that already model connection thresholds through `layrz_models`' `Connection`
class are expected to bind their own type to `LayrzConnectionTimes` (e.g. an extension method
reading a `Connection` and producing a `LayrzConnectionTimes`) — that binding is outside this
package's concern, by design, so `layrz_ui` stays independent of `layrz_models`.

## Clock source — caller-owned and reactive

`LayrzConnectionIndicator` is a `StatelessWidget` and owns no timer of its own. `clock` is a
**required** `ValueListenable<DateTime>` — elapsed time is measured against whatever value it
currently holds, and only the widget's state-dependent subtree (wrapped internally in a
`ValueListenableBuilder<DateTime>`) rebuilds when that value changes.

A caller that wants the indicator to stay live over time ticks its own `ValueNotifier<DateTime>`
(e.g. from a lightweight `Timer.periodic` it owns and disposes) — the widget itself never starts a
timer. A caller that only needs a point-in-time snapshot can pass a plain, never-updated
`ValueNotifier<DateTime>(DateTime.now())` and nothing will move.

There is no `DateTime.now` fallback — `clock` must always be supplied.

This mirrors `calendar_zone.dart`'s "keep the public API `DateTime`-typed and timezone-ignorant"
approach: `clock` is typed `ValueListenable<DateTime>`, never `ValueListenable<TZDateTime>`, and
this widget never imports `package:timezone`. A caller who wants zone-aware resolution can still
drive it with a `ValueNotifier<TZDateTime>` — `TZDateTime extends DateTime`, so it's accepted
unchanged, and the zone rides inside the value itself while the widget stays entirely ignorant of
it.

## API

### `LayrzConnectionIndicator`

| Parameter | Type | Notes |
|---|---|---|
| `receivedAt` | `DateTime?` | Required. Last time telemetry/data was received. `null` resolves to the no-data state. |
| `connection` | `LayrzConnectionTimes?` | Optional online/idle thresholds. `null` uses `LayrzConnectionTimes.defaults()`. |
| `mode` | `LayrzConnectionIndicatorMode` | Required. `.dot` or `.full` — see above. |
| `child` | `Widget?` | Optional for `.dot` (bare dot when `null`, badge-overlay-on-child otherwise). Required, non-null for `.full` (asserted). |
| `clock` | `ValueListenable<DateTime>` | Required. Caller-owned "now" source — see "Clock source" above. No `DateTime.now` fallback. |

### `LayrzConnectionIndicatorMode` (enum)

`dot` · `full` — see "Two render modes" above.

### `LayrzConnectionTimes`

| Field | Type | Default |
|---|---|---|
| `online` | `Duration` | 15 minutes (`LayrzConnectionTimes.defaults()`) |
| `idle` | `Duration` | 60 minutes (`LayrzConnectionTimes.defaults()`) |

Immutable, with `copyWith`, `==`/`hashCode`, and a `toString()`.

### `resolveLayrzConnectionState` (top-level function)

```dart
LayrzConnectionState resolveLayrzConnectionState({
  required DateTime? receivedAt,
  required DateTime now,
  LayrzConnectionTimes times = const LayrzConnectionTimes.defaults(),
})
```

The pure, testable core behind the widget — no `BuildContext` dependency. `LayrzConnectionState` is
the internal 5-state enum (`online` · `idle` · `offline` · `disconnected` · `noData`), each exposing
`colorOf(LayrzTokens)` for its resolved token color.

## Related documents

[`Component Catalog`](Component-Catalog),
[`Milestone 9`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-9.md)

---

**Last updated**: 2026-09-09 (DESIGN-209: initial implementation)
