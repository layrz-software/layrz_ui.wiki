# LayrzCalendar

A calendar surface with month navigation, event display, and disabled-date support.

**Metadata**
Predecessor: None — no `ThemedCalendar` exists in `layrz_theme`
Phase: M6 (pulled forward as an M4/M5 prerequisite)
Domain: Data
Primitive: Hand-rolled (`Column`/`Row`/`LayrzCard`, no Material `CalendarDatePicker`)
**Status: Merged · Review required.**

---

## Overview

`LayrzCalendar` is a thin coordinator, in the same template `LayrzStepper` established: it owns
a `LayrzCalendarController` lifecycle and delegates all grid painting to a per-mode layout surface
(`LayrzCalendarMonthSurface` in this pass). It renders navigation chrome (previous/next/today
buttons, a period label, and a view-mode switcher) above whichever surface the active mode selects.

```dart
LayrzCalendar(
  entries: [
    LayrzCalendarEntry(
      title: 'Team standup',
      start: DateTime(2026, 8, 28, 9),
      end: DateTime(2026, 8, 28, 9, 30),
    ),
    LayrzCalendarEntry(
      title: 'Conference',
      start: DateTime(2026, 8, 27),
      end: DateTime(2026, 8, 29),
      color: tokens.colors.warning.shade500,
    ),
  ],
  isDateDisabled: (date) => date.weekday == DateTime.sunday,
)
```

## This pass ships month view only

**This is display-and-navigate only.** There is no date selection, no `onDaySelected` callback,
and no return value — tapping a day does nothing. Navigating months and switching the view-mode
switcher's chrome is in scope; day-level data interaction (picking a date to hand back to a caller)
is a different concern left to a future date-picker input that wraps this calendar.

**Only `LayrzCalendarMode.month` renders.** The enum ships all three values —`month`, `week`, `day`
— so a caller's code compiles against the eventual full surface today, but selecting `week` or
`day` makes the widget throw an `UnimplementedError` rather than silently rendering an empty box.
The header's view-mode switcher renders all three buttons, but the `week`/`day` buttons are always
disabled — they render, but are not selectable, so the chrome's shape does not change once a later
pass implements them.

**No year view.** The l10n namespace happens to carry `calendarViewYear`/`calendarYearBack`/
`calendarYearNext` strings, but their existence is not a mandate to build a year view in this
pass — those strings are intentionally not wired up anywhere yet.

**Month names are hardcoded English.** Both the header's period label (e.g. "August 2026") and the
day-cell's semantics label format month names from a fixed English array — there is no month-name
l10n mixin yet, so a non-English `LayrzUiL10n` locale does not translate the month name even though
weekday labels (`dateTimeMonday`, etc.) already come through `LayrzUiL10n`.

**Disabled dates and "no events" are distinct code paths.** A disabled date is purely visual in
this pass (nothing is tappable yet, so there is nothing to functionally disable) and never shares a
render branch with an empty day. A disabled day with events still renders those events at their
ordinary colors — disabled styling never dims event chips — and a non-disabled day with no events
is an entirely ordinary empty cell.

## API

### `LayrzCalendar`

| Parameter | Type | Notes |
|---|---|---|
| `controller` | `LayrzCalendarController?` | Optional. If null, the calendar creates, owns, and disposes its own. If non-null, the caller owns disposal, and the instance must never be swapped on rebuild — an assertion fails (debug builds) if a different controller is passed. |
| `entries` | `List<LayrzCalendarEntry>` | Defaults to an empty list. An entry is placed in every day cell it `occupies` — a multi-day entry appears once per day it spans. |
| `isDateDisabled` | `bool Function(DateTime date)?` | A predicate, not a set/range, so open-ended rules ("weekends", "dates before today") express without precomputing a bounded collection. Purely visual in this pass. |
| `initialMode` | `LayrzCalendarMode` | Used only when `controller` is null. Defaults to `LayrzCalendarMode.month`, the only mode this pass renders. |
| `initialDate` | `DateTime?` | Used only when `controller` is null. Defaults to the current date. |
| `onModeChanged` | `void Function(LayrzCalendarMode mode)?` | Notification, not a gate — the controller's mode has already changed by the time this fires. In practice only ever fires with `month` in this pass. |

### `LayrzCalendarController extends ChangeNotifier`

Mirrors `LayrzStepperController`'s contract: the controller owns state, the widget is a pure
observer subscribing via `addListener`.

| Member | Notes |
|---|---|
| `focusedDate` | The date currently in view. For month mode, any date within the visible month — the grid derives from year/month only, ignoring the day. |
| `mode` | The current `LayrzCalendarMode`. Setting `week`/`day` via `setMode` always succeeds at the controller level; `LayrzCalendar` is what throws when it next builds with an unimplemented mode. |
| `nextMonth()` / `previousMonth()` | Moves `focusedDate` by one month. |
| `goToToday()` | Sets `focusedDate` to today. |
| `goToDate(DateTime date)` | Sets `focusedDate` to an explicit date (time-of-day discarded). |
| `setMode(LayrzCalendarMode newMode)` | Sets `mode` and notifies listeners. |
| `dispose()` | Caller-owned if the controller was caller-supplied; calendar-owned otherwise. |

### `LayrzCalendarEntry`

An immutable data class (`@immutable`, `copyWith`, `==`/`hashCode`).

| Field | Type | Notes |
|---|---|---|
| `title` | `String` | Required. Shown on the day cell or event chip. |
| `start` / `end` | `DateTime` | Required. `end` must not be before `start` — not asserted at construction (would block `const` event lists), so this is a caller obligation. |
| `color` | `Color?` | Optional accent. Falls back to a token default when null. |

`isMultiDay` compares only the year/month/day components of `start` and `end` — an entry from
23:00 to 01:00 the next day is multi-day even though it lasts two hours; an entry from 00:00 to
23:59 the same day is not, despite spanning nearly 24 hours. `occupies(DateTime date)` tells the
month surface whether an entry should render in a given day cell, using the same date-only
comparison over the inclusive `[start, end]` range.

### `LayrzCalendarMode` (enum)

`month` · `week` · `day` — all three ship today so callers compile against the final surface area;
only `month` renders (see above).

### `LayrzCalendarDayCell` / `LayrzCalendarHeader` / `LayrzCalendarMonthSurface`

Supporting widgets exported for composition and reuse, but not typically constructed directly by
consumers — `LayrzCalendar` wires them together. `LayrzCalendarMonthSurface` lays out a fixed
7-column × 6-row grid (Monday–Sunday), with leading/trailing days from adjacent months filling out
the first and last rows so the grid is always a rectangle. Event overlap/lane assignment for
multi-day events spanning week rows is out of scope for this pass — a multi-day entry renders as
an ordinary chip in every day cell it occupies, with no connector spanning the row.

Each day cell caps visible event chips at `kLayrzCalendarMaxVisibleEvents` (3), collapsing any
remainder into a `+N` overflow indicator.

## Accessibility

Each day cell merges its full state into one `Semantics` announcement — e.g. *"August 28, today,
disabled, 2 events"* — rather than exposing separate nodes for the date number and its event
chips. Disabled state and event count are both announced explicitly, not conveyed by color alone.

## Design tokens used

- **Spacing**: `sp1`–`sp2` for cell padding and header gaps.
- **Colors**: `primary` (today's highlight), `sf1` (cell background), `fg1`–`fg4` (date number by
  state), `divider` (cell border), `info` (default event accent).
- **Typography**: `label` (date numbers, weekday headers, event chip text), `title` (period label).

## Related documents

[`Component Catalog`](Component-Catalog),
[`Milestone 6`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-6.md)

---

**Last updated**: 2026-08-28 (first documentation of this widget, pass 1 — month view only)
