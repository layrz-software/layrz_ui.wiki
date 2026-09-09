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
)
```

```dart
LayrzConnectionIndicator(
  receivedAt: device.lastTelemetryAt,
  mode: LayrzConnectionIndicatorMode.full,
  child: Text(device.name),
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

Renders a small colored dot — `LayrzBadgeVisual` with an explicit `color` override, **not**
`LayrzBadge`, since there is no child to overlay onto — wrapped in a `LayrzTooltip` whose content
is the state label plus a humanized "time ago" string, e.g. `"Connected (2 minutes ago)"`. A
`Semantics` wrapper carries the same announcement directly on the dot, since `LayrzBadgeVisual` has
no built-in semantics of its own.

`.dot` must **not** receive a `child` — passing one throws an `AssertionError` at construction. Use
`.full` to wrap content.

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

## Clock source

Elapsed time is measured against `DateTime.now()` in the local zone by default — **not** a
timezone-database dependency (`package:timezone`, as the old `TelemetryIndicator` used). Only
elapsed wall-clock duration matters for the 5-state boundaries, not calendar-local wall time, so a
plain `DateTime` comparison is sufficient and keeps this widget dependency-light.

An optional `clock` parameter (`DateTime Function()?`) overrides the default for testability —
tests and the showroom both inject a fixed closure so state resolution is deterministic rather than
depending on real wall-clock time.

## Live updates and timer discipline

A `Timer.periodic` ticks every minute (`kLayrzConnectionIndicatorTickInterval`) and calls `setState`
so the indicator re-resolves its state without the caller polling. The timer is created in
`initState` and unconditionally cancelled in `dispose` — no code path leaves it running past the
widget's lifetime, matching the timer discipline in `LayrzButtonController`.

A 1-minute tick is sufficient: the tightest boundary in the 5-state model (the default online/idle
threshold) is itself 15 minutes, so sub-minute precision is unnecessary for a glance-level status
indicator, even for a caller supplying a smaller custom `online` threshold.

## API

### `LayrzConnectionIndicator`

| Parameter | Type | Notes |
|---|---|---|
| `receivedAt` | `DateTime?` | Required. Last time telemetry/data was received. `null` resolves to the no-data state. |
| `connection` | `LayrzConnectionTimes?` | Optional online/idle thresholds. `null` uses `LayrzConnectionTimes.defaults()`. |
| `mode` | `LayrzConnectionIndicatorMode` | Required. `.dot` or `.full` — see above. |
| `child` | `Widget?` | Content for `.full` mode. Must be `null` for `.dot`, non-null for `.full` (asserted). |
| `clock` | `DateTime Function()?` | Optional clock override. `null` uses `DateTime.now`. |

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
