# Layo

The "MrLayo" brand mascot family — a hand-painted, `CustomPainter`-only character with 24 selectable emotions, an avatar-framed portrait crop, and animated transition wrappers for both.

**Metadata**
Mirrors: N/A (brand asset, not a `layrz_theme` port)
Domain: Display
Primitive: Hand-rolled (`CustomPainter` — no bundled image or SVG asset)
**Status: Confirmed scope.**

---

## Overview

`Layo` is deliberately named without the `Layrz` prefix the rest of this design system uses: it is a **brand asset**, not a themeable UI primitive (see decision D11 in [`engineering/decisions.md`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)). Every shape is a verbatim port of the artist's own vector paths — nothing is re-derived as an ellipse, rounded rect, or polygon approximation where the source is a freeform Bézier curve.

The family has five members:

| Widget | What it is |
|---|---|
| [`Layo`](#layo-1) | The mascot itself — one static emotion, with that emotion's own idle animations |
| [`AvatarLayo`](#avatarlayo) | A head-and-shoulders portrait crop of `Layo`, framed in a colored, bordered circle or rounded box |
| [`TransitionedLayo`](#transitionedlayo) | Wraps `Layo` and crossfades between emotions, driven by a `LayoController` |
| [`TransitionedAvatarLayo`](#transitionedavatarlayo) | The avatar-framed counterpart to `TransitionedLayo` — the face crossfades and the frame's background/ring colors lerp along with it |
| [`LayoController`](#layocontroller) | The imperative controller that drives both transition wrappers |

Plus two supporting enums: [`LayoEmotion`](#layoemotion) (24 values) and [`LayoAvatarShape`](#layoavatarshape) (2 values).

### Design Principles

- **No bundled asset**: every pixel is painted by `LayoPainter`, a `CustomPainter` — no PNG, no SVG file shipped with the package.
- **One shared base, many emotions**: every `LayoEmotion` shares the same body, face shadow, screen window, ears, and head shell, and differs only in the antenna-tip color and the glyph(s) drawn on the screen (plus overlay/backdrop layers a few emotions add).
- **Size-automatic**: fills the parent's width and derives height from a fixed 500:833 aspect ratio, exactly like an `AspectRatio`-wrapped image would.
- **Idle animation, not just a static image**: when `animate` is `true` and the platform isn't asking for reduced motion, small per-emotion motions (blinks, pulses, sways, background particle loops) play on top of the static face.
- **Crossfade, not paint-level blend**: emotion-to-emotion transitions stack two complete, independently-correct `Layo` widgets and fade between them — never an interpolation of individual glyph shapes.
- **Compositional avatar**: `AvatarLayo` never repaints or reimplements any of `Layo`'s artwork — it renders an oversized inner `Layo`, shifted up, inside a clipped frame.

---

## API Structure

### `Layo`

The mascot itself. Renders the static face for its configured `emotion`, traced from the reference artwork, and layers idle animations on top when `animate` is `true`.

```dart
class Layo extends StatefulWidget {
  /// Optional explicit width in logical pixels.
  ///
  /// When null, [Layo] fills the width its parent provides and derives
  /// height from the fixed 500:833 aspect ratio; provide it when [Layo] sits
  /// in an unbounded context (e.g. inside a scrolling [Column]) where the
  /// parent imposes no width.
  final double? width;

  /// Which face [Layo] renders.
  ///
  /// Defaults to [LayoEmotion.mrLayo]. Every [LayoEmotion] shares the same
  /// base artwork (body, face shadow, screen, ears, head shell, bow-tie) and
  /// differs only in the screen glyph(s), the antenna-tip color, and which
  /// idle animations play.
  final LayoEmotion emotion;

  /// Whether [Layo] plays its [emotion]-appropriate idle animations.
  ///
  /// Defaults to `true`. Even when `true`, the animations are further gated
  /// by [TickerMode] (paused while an ancestor marks this subtree as not
  /// visible, e.g. scrolled out of view in a list) and by the platform's
  /// reduced-motion preference (`MediaQuery.disableAnimations`), either of
  /// which forces the static look without the caller needing to do
  /// anything. Pass `false` to force the static look unconditionally.
  final bool animate;

  const Layo({
    this.width,
    this.animate = true,
    this.emotion = LayoEmotion.mrLayo,
    super.key,
  });
}
```

#### Sizing behavior

`Layo` is **size-automatic**: with no explicit `width`, it fills whatever width its parent provides and derives its height from the mascot's fixed 500:833 aspect ratio (the original `mr-layo.png` reference artwork's own proportions). This requires a bounded parent width — a `SizedBox`, an `Expanded` inside a `Row`, or a sized grid cell all work. When the parent imposes no width bound (for example inside a scrolling `Column`), the internal `AspectRatio` throws, so pass an explicit `width` in that context instead. Height can never be set independently of width.

#### How emotions drive it

`emotion` selects which `LayoEmotion` face is drawn — see the full table below. Every value shares the same base artwork (body, face shadow, screen window, ears, head shell) and differs in:

- the antenna-tip dot's color (most emotions have their own accent; a few share grey, and three have **no antenna at all**)
- the glyph(s) painted inside the dark screen window (or, for `comandante`, `cool`, `christmas`, and `party`, an **overlay** glyph layer drawn on top of the head shell instead)
- whether the bow-tie is worn (every emotion except `comandante` and `christmas`)
- which idle animation(s) play, if any

`LayoPainter` (the underlying `CustomPainter`, in `layo_painter.dart`) is the single place each emotion's glyphs, overlays, and animations are dispatched from — `Layo` itself owns only the `AnimationController`s and feeds their current values into `LayoPainter`'s per-frame parameters via a single `AnimatedBuilder` wrapping just the `CustomPaint`, so an animating `Layo` repaints only its own paint layer — no ancestor widget rebuilds, and no `setState` is ever called for animation ticks.

#### Idle animations, gating, and performance

Idle animations are further gated beyond the `animate` flag:

- **`TickerMode`**: animations pause automatically (and any pending blink/twitch timers are cancelled) whenever an ancestor marks this subtree as not visible — e.g. this `Layo` has scrolled out of view in a list. This matters because `Layo` is also used small (~32px) and repeated, one per message in a chat list.
- **Reduced motion**: `MediaQuery.disableAnimations` forces the static look regardless of `animate`. `LayoEmotion.dead` is a partial exception — its resting drooped antenna is a **static pose**, not an animation frame, so it still renders drooped even with animation off; only its recurring "failed twitch" is suppressed.
- **Silhouette stability**: nothing moves outside the specific animated parts documented per emotion — the still silhouette is identical to the static artwork at every other point.

---

## `LayoEmotion`

24 emotions are implemented. Every value shares the same base artwork and differs in the antenna-tip color and the screen glyph(s) — see each row for the visual detail and its idle animation.

| Value | Expression | Antenna color | Idle animation |
|---|---|---|---|
| `mrLayo` | Original default face — bow-tie, blue circular eyes, blue smile | Blue | Periodic eye blink |
| `question` | Two blue question-mark glyphs stand in for the eyes, no mouth | Grey | Gentle "?" wiggle |
| `sleep` | Two closed-eye lines, a mouth line, three ascending "zzz" parallelograms | Grey | Staggered "zzz" opacity fade |
| `dead` | Two grey "X" marks for eyes, no mouth | Grey | Recurring "failed twitch" of the drooped antenna (jittered schedule) |
| `love` | Two red heart-shaped eyes, no mouth | Bright red | Double-thump "heartbeat" scale pulse on both hearts + antenna dot |
| `angry` | Angled crimson brows, flat crimson mouth bar | Crimson | Jittered "furrow + tremble" burst, then relax |
| `alert` | Two orange "!" glyphs for eyes | Orange | Snappy top-widening attention pulse on both "!" stems, looping |
| `layo404` | The digits "404" plus an underline bar, all grey | Grey | Occasional glitch/flicker (opacity drop + horizontal jitter), jittered schedule |
| `idea` | Yellow lightbulb glyph (outline, base, filament bars) | Yellow | Continuous glow-pulse breath + occasional stronger "insight" flash synced to the antenna dot |
| `comandante` | Standard blue face + tall red beret **overlay**; chest ribbon rack; **no bow-tie**; **no antenna** | N/A (no antenna) | Periodic brief wink of the right eye alone |
| `money` | Two green `$` glyphs for eyes | Green | `$`-eye shimmer + independent looping "rain of bills" background layer |
| `thinking` | White thought-bubble cloud with trailing connector circles | Blue (tie stays blue too) | Looping sequence of pulsing/appearing connector circles; cloud itself stays static |
| `listening` | Small vertical-bar audio equalizer glyph | Teal | Looping, independently-bouncing equalizer bar chart |
| `sad` | Two plain open eyes, closer-spaced, no mouth | Grey | Single tear wells up and slides down one eye, jittered schedule (more frequent than the blink) |
| `success` | Bold green double check mark (✓✓, "read receipt" style) | Green | Check strokes draw themselves on, then a pop/bounce settle; replays periodically |
| `excited` | Two star-shaped eyes, closer-spaced, no mouth | Yellow | Continuous twinkle (scale-pulse + rotation) on both stars + a small looping energetic bounce |
| `searching` | Single blue magnifying-glass glyph, no mouth | Blue | Looping side-to-side (and slight up-down) scan of the magnifier |
| `working` | Two amber meshed gears, no mouth | Amber | Looping rotation of both gears, counter-rotating against each other |
| `wink` | Same blue eyes/smile as `mrLayo`, but the right eye periodically winks | Blue | Periodic brief wink of the right eye alone; left eye and smile stay static |
| `mindBlown` | Two magenta spiral eyes plus an open "O" mouth | Magenta | Continuous spin of both spirals + jittered "pop" burst (scale/shake) on the whole group |
| `smug` | Blue half-lidded eyes + an asymmetric smirk | Blue | Subtle, understated jittered lid/smirk raise |
| `cool` | Standard blue face + blue sunglasses bar **overlay**, hiding the eyes | Blue (tie stays blue too) | Subtle, jittered gleam sweeping across one lens, more frequent than the blink |
| `christmas` | Standard warm face + Santa hat **overlay** (poinsettia + holly), red/white sweater **body overlay**; **no bow-tie**; **no antenna** | N/A (no antenna) | Looping snowfall background layer + gentle sway on the hat's pom-pom; plays the ordinary blink too |
| `party` | Standard warm face + pink/yellow cone party hat **overlay**; keeps the bow-tie (festive pink); **no antenna** | N/A (no antenna) | Looping multicolor confetti background layer + gentle vertical bob on the hat's pom-pom tip; plays the ordinary blink too |

### Overlay and background-layer mechanisms

Most emotions draw their distinguishing glyph(s) **inside the dark screen window**, exactly like a normal screen glyph. Four emotions instead use one of two other mechanisms `LayoPainter` introduced specifically for them:

- **Overlay** — a glyph layer drawn *after* the shared head shell, on top of the face, rather than inside the screen window. Used by `comandante` (beret), `cool` (sunglasses), `christmas` (Santa hat, plus a body overlay for the sweater), and `party` (party hat).
- **Background layer** — a looping particle effect drawn *behind* the whole mascot figure (body, head, everything), clipped to the painter's own paint bounds. Used by `money` (falling banknotes), `christmas` (snowfall), and `party` (confetti).

Three emotions — `comandante`, `christmas`, and `party` — have **no antenna at all**: their overlay headwear's own crown sits exactly where the antenna would, so it is omitted entirely rather than drawn around or through it.

Two emotions — `comandante` and `christmas` — wear **no bow-tie**, since each has its own overlay dressing the chest/body instead (`comandante`'s ribbon rack, `christmas`'s sweater). `party` keeps the bow-tie despite having no antenna, since nothing else dresses its body.

---

## `AvatarLayo`

Frames the mascot as a **head-and-shoulders portrait avatar** — a colored, bordered shape (circle or rounded box) showing a cropped close-up of `Layo`, the way a profile photo frames a face rather than a whole body.

```dart
class AvatarLayo extends StatelessWidget {
  /// Which silhouette [AvatarLayo] clips itself to.
  ///
  /// Defaults to [LayoAvatarShape.circle].
  final LayoAvatarShape shape;

  /// Which face the inner [Layo] renders.
  ///
  /// Defaults to [LayoEmotion.mrLayo]. Also determines the avatar's fixed
  /// background fill color and, derived from that, the fixed ring color.
  final LayoEmotion emotion;

  /// Optional explicit width (and, since [AvatarLayo] is always square,
  /// height) in logical pixels.
  ///
  /// When null, fills the width its parent provides and derives height from
  /// that same width via a 1.0 aspect ratio.
  final double? width;

  /// Whether the inner [Layo] plays its [emotion]-appropriate idle
  /// animations. Defaults to `true`.
  final bool animate;

  const AvatarLayo({
    this.shape = LayoAvatarShape.circle,
    this.emotion = LayoEmotion.mrLayo,
    this.width,
    this.animate = true,
    super.key,
  });
}
```

### How the crop works

`AvatarLayo` is purely compositional: it never repaints or reimplements any of `Layo`'s own artwork. It renders an inner `Layo` at a **larger size than the avatar frame itself** (70% of the frame's content side), shifted down slightly from the top (20% of the mascot's own width), inside a `Stack` clipped with `Clip.hardEdge` — then clips the whole thing to `shape` with a `ClipRRect`. `Layo` keeps its own unmodified 500:833 aspect ratio throughout (scaled uniformly, never stretched); only the portion that falls inside the clip — the head, antenna, and upper shoulders/bow-tie — ends up visible, with the rest of the body cropped away below the frame's lower edge, exactly as a portrait photo crops a torso.

Unlike `Layo` itself, `AvatarLayo` is always **square** (a fixed 1:1 aspect ratio) — an avatar frame reads as a portrait slot, not as the mascot's own silhouette.

### Fixed background and ring — not parameters

Both the background fill and the border ring are **fixed per `emotion`**, not caller-configurable parameters:

- **Background**: resolved by a small fixed palette (`avatarBackgroundFor`) grouping visually-related emotions under the same backdrop — e.g. the whole blue/"standard face" family (`mrLayo`, `question`, `searching`, `thinking`, `wink`, `smug`, `cool`) shares one blue, while `money`/`success`/`christmas` share a green, and so on.
- **Ring**: derived from that same background, darkened by a fixed factor (`avatarRingFor`), so the ring always reads as a deeper tone of the avatar's own color rather than a fixed tone that could clash against a differently-hued background. Its width scales proportionally with the avatar's rendered size (5% of the side length) rather than staying a fixed logical-pixel value.

This is deliberate: the background is part of each emotion's identity, not an independent theming knob.

---

## `TransitionedLayo`

Wraps `Layo` and **animates transitions between emotions**, driven by a `LayoController`. `Layo` itself stays untouched and purely presentational — it always draws one static emotion (plus that emotion's own idle animations). `TransitionedLayo` is the layer that animates the *change* from one emotion to the next.

```dart
class TransitionedLayo extends StatefulWidget {
  /// The controller driving which transition this widget animates.
  ///
  /// Required. Subscribed in [State.initState], unsubscribed in
  /// [State.dispose]. Disposal of the controller itself is caller-owned.
  final LayoController controller;

  /// The emotion shown before [controller] has been read, and the fallback
  /// [controller] itself starts on if constructed with no
  /// initial emotion of its own.
  ///
  /// Defaults to [LayoEmotion.mrLayo].
  final LayoEmotion initialEmotion;

  /// Optional explicit width in logical pixels.
  final double? width;

  /// Whether this widget animates transitions between emotions, and whether
  /// every inner [Layo] it builds plays its own idle animations.
  ///
  /// Defaults to `true`.
  final bool animate;

  const TransitionedLayo({
    required this.controller,
    this.initialEmotion = LayoEmotion.mrLayo,
    this.width,
    this.animate = true,
    super.key,
  });
}
```

### What transition, and when to use it

Named `TransitionedLayo`, not `AnimatedLayo`: `Layo` is already idle-animated (blinks, pulses, sways) on its own, so "Animated" would suggest this widget adds motion `Layo` does not already have, when what it actually adds is specifically the cross-fade *between* two emotions.

The transition is a **whole-widget crossfade**, not a painter-level blend: mid-transition, this widget stacks two complete, independently-correct `Layo` widgets — the outgoing emotion and the incoming one — in a `Stack`, fading the outgoing one's opacity `1.0 → 0.0` and the incoming one's opacity `0.0 → 1.0` over ~280ms via `FadeTransition` (eased with `Curves.easeInOut`). Each `Layo` renders its own emotion exactly as it always does, so the crossfade is a fade between two finished, correct images rather than a shape-by-shape interpolation. Once the fade completes, only the target emotion's `Layo` remains mounted, and its own idle animations resume normally.

Use `TransitionedLayo` whenever the mascot's emotion changes in response to live application state (e.g. a status change, a form validation result) and the change should read as a smooth reaction rather than a jump cut. For a mascot that only ever shows one fixed emotion, use plain `Layo` instead — `TransitionedLayo` adds an `AnimationController` and a `LayoController` subscription for no benefit if the emotion never changes.

`TransitionedLayo` owns the `AnimationController` driving the crossfade; `LayoController` itself owns no ticker (see `LayoController` below).

### Reduced motion

`TransitionedLayo` **animates transitions by default** (`animate: true`) — unlike `Layo`'s own idle animations, which merely decorate an otherwise-static face, skipping the transition here would mean the mascot's emotion changes with no animation played at all. When `animate` is `false`, or the platform's `MediaQuery.disableAnimations` reports `true`, an emotion change is a **hard cut**: no crossfade ever runs, no two `Layo`s are ever stacked, and the single `Layo` jumps straight to the new target emotion on the very next frame.

### Sizing

Size-automatic exactly like `Layo`: an `AspectRatio` of 500:833 wraps the content, filling the parent's width (or using the explicit `width` for an unbounded parent) and deriving height from that fixed ratio.

---

## `TransitionedAvatarLayo`

The avatar-framed counterpart to `TransitionedLayo`: a head-and-shoulders portrait avatar (framed exactly like `AvatarLayo`) whose face **crossfades** between emotions, and whose fixed per-emotion background and ring colors **also transition** — smoothly `Color.lerp`-ing between the outgoing and incoming emotion's own colors over the same crossfade, instead of jumping straight to the target palette the instant the face starts to change.

```dart
class TransitionedAvatarLayo extends StatefulWidget {
  /// The controller driving which transition this widget animates. Required
  /// — the same [LayoController] passed to the inner [TransitionedLayo].
  final LayoController controller;

  /// Which silhouette this avatar clips itself to.
  ///
  /// Defaults to [LayoAvatarShape.circle].
  final LayoAvatarShape shape;

  /// The emotion shown before [controller] has been read.
  ///
  /// Defaults to [LayoEmotion.mrLayo].
  final LayoEmotion initialEmotion;

  /// Optional explicit width (and, since this widget is always square,
  /// height) in logical pixels.
  final double? width;

  /// Whether the inner [TransitionedLayo] animates its face crossfade, and
  /// whether this widget's own background/ring color lerp plays.
  ///
  /// Defaults to `true`.
  final bool animate;

  const TransitionedAvatarLayo({
    required this.controller,
    this.shape = LayoAvatarShape.circle,
    this.initialEmotion = LayoEmotion.mrLayo,
    this.width,
    this.animate = true,
    super.key,
  });
}
```

### What transition, and when to use it

`TransitionedAvatarLayo` is purely compositional, exactly like `AvatarLayo` and `TransitionedLayo` themselves: it reimplements neither. It reuses `AvatarLayo`'s own frame-building geometry directly around a `TransitionedLayo` standing in for the plain `Layo` that `AvatarLayo` would otherwise place there.

A naive composition — an `AvatarLayo` frame whose fill/ring never change, simply wrapping a `TransitionedLayo` — would crossfade the *face* but snap the *background and ring* to the target emotion's colors the instant a transition starts, reading as visually inconsistent (the face fading smoothly while the backdrop jump-cuts). `TransitionedAvatarLayo` avoids this by resolving its own fill and ring colors every frame as a `Color.lerp` between the outgoing and incoming emotion's colors, driven by its own second `AnimationController` kept in lockstep with the inner `TransitionedLayo`'s private one (same duration, same curve, both restarted from the same `LayoController` notification).

Use this widget instead of composing `AvatarLayo` + `TransitionedLayo` by hand whenever an avatar-framed mascot needs to change emotion smoothly — a chat-list avatar reacting to message sentiment, a status badge, and similar contexts.

### Reduced motion

Exactly like `TransitionedLayo`: when `animate` is `false`, or the platform requests reduced motion, an emotion change is a hard cut — the face, background, and ring all jump straight to the target emotion's values on the very next frame, with no crossfade or color lerp of any kind.

### Sizing and shape

Size-automatic and always square (1:1), exactly like `AvatarLayo`. `shape` selects the same `LayoAvatarShape` silhouette `AvatarLayo` itself offers. The background and ring remain fixed-per-emotion, not caller-configurable parameters, exactly as `AvatarLayo` documents — there is no `backgroundColor`/`ringColor` parameter here either.

---

## `LayoController`

A controller that drives which `LayoEmotion` transition `TransitionedLayo` (and, through it, `TransitionedAvatarLayo`) is currently playing.

```dart
class LayoController extends ChangeNotifier {
  LayoController({LayoEmotion initialEmotion = LayoEmotion.mrLayo});

  /// The emotion the current (or most recently completed) transition
  /// started from.
  LayoEmotion get from;

  /// The emotion this controller is currently targeting — the destination
  /// of the active (or just-completed) transition.
  LayoEmotion get target;

  /// Requests a transition to [emotion]. The controller's only mutating
  /// method.
  void to(LayoEmotion emotion);

  /// Reports the emotion [TransitionedLayo] is actually showing right now.
  /// Called by [TransitionedLayo] on every animation frame; a caller driving
  /// this controller directly (e.g. in a test, with no [TransitionedLayo]
  /// attached) can simply never call this.
  void reportCurrent(LayoEmotion emotion);
}
```

### Architecture

Matching this codebase's other controllers (e.g. `LayrzStepperController`, `LayrzButtonController`), `LayoController` owns only *intent and state* — which emotion the transition started from, which one it is headed to, and which one is the caller's current best estimate of what's visible — and notifies its listeners on every change via `ChangeNotifier`. It owns **no `AnimationController` and no vsync of its own**; `TransitionedLayo` is the one that owns the ticker, listens to this controller, and drives the actual `0..1` progress fed into `LayoPainter` each frame. This keeps `LayoController` entirely animation-framework-agnostic — it can be constructed anywhere, including outside a widget's `State`, and reused across a widget disposal/recreation.

### Methods and getters

| Member | Kind | Description |
|---|---|---|
| `LayoController({initialEmotion})` | constructor | Starts at rest on `initialEmotion` (default `LayoEmotion.mrLayo`) with no transition in progress |
| `from` | getter | The emotion the active (or just-completed) transition started from |
| `target` | getter | The emotion this controller is currently targeting |
| `to(LayoEmotion emotion)` | method | Requests a transition to `emotion` — see "Re-basing" below |
| `reportCurrent(LayoEmotion emotion)` | method | Reports the emotion actually on screen right now, ordinarily called by `TransitionedLayo` every frame |

### Re-basing: deliberately no queue

`to` is the controller's **only** mutating method — deliberately, there is no `queue`/`enqueue` counterpart. Calling `to` while a previous transition is still in flight does not enqueue a second transition to play after the first finishes — it **re-bases** immediately, discarding whatever the in-flight transition was headed toward. The new `from` becomes whatever emotion was actually on screen at the moment of the re-base (per the most recent `reportCurrent` call), and the new `target` becomes the just-requested target. This is deliberate: a mascot reacting to a live stream of state changes (e.g. one emotion per incoming event) should always be racing toward the *latest* truth, never dutifully playing out a backlog of stale intermediate emotions.

Calling `to` with the same value `target` already holds is a no-op: no new transition starts and no listener is notified.

### Lifecycle

Disposal is caller-owned, matching every other controller in this design system (`LayrzButtonController`, `LayrzStepperController`). Multiple `TransitionedLayo`/`TransitionedAvatarLayo` widgets can share one `LayoController` instance if they should always show the same emotion in sync.

---

## `LayoAvatarShape`

The set of container shapes `AvatarLayo` (and `TransitionedAvatarLayo`) can clip themselves to. Every value clips the same square frame to a different silhouette, applied to the background fill, the ring, and the clip boundary alike.

| Value | Shape |
|---|---|
| `circle` | A full circle — the corner radius is always exactly half the avatar's side length, regardless of size. This is the default, matching the reference mailer avatar (Layo inside a colored circle with a border). |
| `roundedBox` | A rounded-corner square, with a moderate corner radius proportional to the avatar's size — softer than a sharp square, but visibly boxier than `circle`. |

---

## Material-Free Construction

The entire `Layo` family is built without Material or Cupertino imports, using only `package:flutter/widgets.dart` and `dart:ui`:

- **`CustomPaint` + `CustomPainter`** (`LayoPainter`, in `layo_painter.dart`) — the sole rendering mechanism; no bundled PNG or SVG asset ships with the package
- **`AnimationController`** (one per idle-animation effect, plus one for the crossfade) — drives every motion; no `Timer.periodic` polling
- **`AnimatedBuilder`** — wraps only the `CustomPaint`, so an animating `Layo` repaints just its own paint layer every frame, never triggering an ancestor rebuild
- **`TickerMode`** — pauses animation when this subtree is scrolled out of view
- **`Stack` + `FadeTransition`** — the crossfade mechanism in `TransitionedLayo`
- **`ClipRRect` + `OverflowBox`/`Stack`** — the portrait-crop mechanism in `AvatarLayo`

`LayoPainter` itself is organized as a shared base (body, face shadow, bow-tie, screen, antenna stalk, ears, head shell, antenna tip) followed by per-emotion dispatch to one of several mechanisms — an ordinary screen glyph, an **overlay** layer (drawn after the head shell, on top of the face), or a **background layer** (a looping particle effect drawn behind the whole figure) — see [`LayoEmotion`](#layoemotion) above for which emotions use which.

---

## Theming

Unlike the rest of layrz_ui, `Layo`'s colors are **not** sourced from `LayrzTheme`/`LayrzTokens`. Every color — the base artwork's palette, each emotion's antenna-tip accent, and `AvatarLayo`'s fixed per-emotion background/ring — is hardcoded to the brand's reference artwork. This is intentional: `Layo` is a brand asset (see decision D11), and its appearance must stay identical regardless of which `LayrzThemeData` a consuming app installs.

---

## Accessibility

`Layo`, `AvatarLayo`, and their transitioned counterparts are decorative brand graphics with no interaction affordances (no `onTap`, no focus, no semantic role beyond an image-like presence). Callers embedding `Layo` as a meaningful status indicator (e.g. "the assistant is thinking") should wrap it in their own `Semantics` widget with an appropriate label — the family does not currently expose a `semanticLabel` parameter of its own, unlike `LayrzAvatar.image()`.

---

## Usage Examples

### Basic mascot

```dart
Layo(
  emotion: LayoEmotion.mrLayo,
  width: 120,
)
```

### A specific emotion, animations off

```dart
Layo(
  emotion: LayoEmotion.dead,
  animate: false, // Still renders the resting drooped antenna
  width: 64,
)
```

### Avatar-framed, in a chat list

```dart
AvatarLayo(
  emotion: LayoEmotion.listening,
  shape: LayoAvatarShape.circle,
  width: 40,
)
```

### Rounded-box avatar

```dart
AvatarLayo(
  emotion: LayoEmotion.success,
  shape: LayoAvatarShape.roundedBox,
  width: 56,
)
```

### Reacting to live state with a smooth crossfade

```dart
final controller = LayoController(initialEmotion: LayoEmotion.thinking);

TransitionedLayo(
  controller: controller,
  width: 96,
)

// Elsewhere, in response to an event:
void onRequestSucceeded() => controller.to(LayoEmotion.success);
void onRequestFailed() => controller.to(LayoEmotion.sad);
```

### Avatar that transitions in place

```dart
final controller = LayoController();

TransitionedAvatarLayo(
  controller: controller,
  shape: LayoAvatarShape.circle,
  width: 48,
)

// Face, background, and ring all crossfade together:
controller.to(LayoEmotion.excited);
```

### Shared controller across two widgets

```dart
final controller = LayoController(initialEmotion: LayoEmotion.mrLayo);

Column(
  children: [
    TransitionedLayo(controller: controller, width: 200),
    TransitionedAvatarLayo(controller: controller, width: 40),
  ],
)

// Both widgets stay in sync:
controller.to(LayoEmotion.party);
```

---

## Notes

- **Brand asset, not a themeable primitive**: no `Layrz` prefix, no `LayrzTheme` color sourcing — see decision D11 in [`engineering/decisions.md`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md).
- **24 emotions, exhaustive switch**: `AvatarLayo`'s background-color resolver (`avatarBackgroundFor`) uses an exhaustive `switch` with no `default` arm, so adding a new `LayoEmotion` forces a compile error there until a background color is deliberately assigned to it.
- **No queueing on `LayoController`**: `to()` always re-bases from wherever the mascot visually is, never queues a backlog of pending emotions — see `LayoController`'s own "Re-basing" section above.
- **Two independent `AnimationController`s stay in lockstep in `TransitionedAvatarLayo`**: the face crossfade (owned privately by the inner `TransitionedLayo`) and the color lerp (owned by `TransitionedAvatarLayo` itself) are separate controllers that happen to always finish on the same frame, since both start from the same `LayoController` notification with the same duration and curve.

---

## See Also

- [LayrzAvatar](LayrzAvatar) — The general-purpose avatar component (image/icon/emoji/initials), unrelated to the mascot but sharing the "framed portrait" shape
- [`Decisions (D11)`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — Why `Layo` carries no `Layrz` prefix and is exempt from the theme system
- [`Architecture`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/architecture.md)
