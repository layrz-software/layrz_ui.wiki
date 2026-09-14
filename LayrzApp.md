# LayrzApp

Root application widget for layrz_ui. Every app must wrap its content in a `LayrzApp` or `LayrzApp.router` to install the theme system, default text styles, and icon rendering.

---

## Overview

`LayrzApp` is the entry point to the layrz_ui design system. It wraps the Flutter SDK's `WidgetsApp` to provide:

- **Theme Installation** — installs a `LayrzTheme` ancestor with design tokens and color values
- **Default Text Style** — sets a `DefaultTextStyle` with the theme's base text style
- **Icon Theme** — sets an `IconTheme` for the app's icon color and size
- **Background Color** — wraps content in a `ColoredBox` with the theme's background color
- **Scroll Behavior** — optionally applies a custom scroll behavior to the entire app

`LayrzApp` now supports a **beta** dark mode via `darkTheme` and `themeMode`. See [D78](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) for what shipped and its known limitations.

---

## Required web setup (text selection)

**On web, if your app uses page-wide text selection — which `LayrzLayout` enables by default via `selectableContent` — you must disable the browser's native right-click context menu once, in `main()`, awaited, before `runApp`:**

```dart
import 'package:flutter/foundation.dart' show kIsWeb;
import 'package:flutter/services.dart' show BrowserContextMenu;

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  if (kIsWeb) {
    await BrowserContextMenu.disableContextMenu();
  }
  runApp(const MyApp());
}
```

- This is the **browser/OS** context menu (Back, Reload, Save image, Inspect…), **not** `LayrzContextMenu` — your in-app menus are unaffected.
- **Why you, not the library:** `BrowserContextMenu.disableContextMenu()` is asynchronous (its `enabled` flag flips only after a platform-channel round-trip). Doing it inside `LayrzApp` would either lose the race — the flag would still be enabled during the first builds — or force `LayrzApp` to block during construction, slowing every app's startup for a concern that belongs in `main()`.
- **Why it matters:** Flutter's `SelectableRegion` reads `BrowserContextMenu.enabled` on every build; if that flag *changes value* during a navigation rebuild, it re-inflates its internal `SelectionContainer` and crashes with `assert(_selectable == null)`. Disabling it once and never toggling it keeps the flag constant, so page-wide selection is safe across navigation.
- `LayrzLayout` carries a **debug-only assert** that fires if you forget this step (selection on + browser menu still enabled on web) — a reminder, not the fix.

---

## Two Constructors

### Imperative Routing (Default Constructor)

Use the default constructor for apps with imperative navigation (Navigator.push, named routes, etc.):

```dart
LayrzApp(
  home: MyHomePage(),
  title: 'My App',
  theme: LayrzThemeData.light(),
)
```

All routing parameters ([`home`], [`routes`], [`onGenerateRoute`], [`navigatorObservers`]) are passed to the internal `WidgetsApp`.

### Declarative Routing (LayrzApp.router)

Use `LayrzApp.router` for apps using a declarative router like go_router or auto_route:

```dart
LayrzApp.router(
  routerConfig: myRouter,
  title: 'My App',
  theme: LayrzThemeData.light(),
)
```

Parameters [`routerConfig`], [`routerDelegate`], [`routeInformationParser`], [`routeInformationProvider`], and [`backButtonDispatcher`] are passed to `WidgetsApp.router`.

---

## API Reference

### Routing (Imperative)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `home` | `Widget?` | `null` | The default route (/) of the app. Used only with the default constructor. |
| `routes` | `Map<String, WidgetBuilder>?` | `null` | A map of named routes. Used only with the default constructor. |
| `onGenerateRoute` | `RouteFactory?` | `null` | Callback to generate a route for the given `RouteSettings`. Used only with the default constructor. |
| `onUnknownRoute` | `RouteFactory?` | `null` | Callback when no matching route is found. Used only with the default constructor. |
| `navigatorObservers` | `List<NavigatorObserver>` | `[]` | Observers for the `Navigator`. Used only with the default constructor. |
| `initialRoute` | `String?` | `null` | The name of the first route to show. Defaults to `/`. Used only with the default constructor. |

### Routing (Declarative)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `routerConfig` | `RouterConfig<Object>?` | `null` | A `RouterConfig` that configures the `Router` widget. Used only with `LayrzApp.router`. |
| `routerDelegate` | `RouterDelegate<Object>?` | `null` | A delegate that provides a widget tree for the current `RouteInformation`. Used only with `LayrzApp.router`. |
| `routeInformationParser` | `RouteInformationParser<Object>?` | `null` | Restores `RouteInformation` from and to the platform. Used only with `LayrzApp.router`. |
| `routeInformationProvider` | `RouteInformationProvider?` | `null` | Provides `RouteInformation` to the `Router`. Used only with `LayrzApp.router`. |
| `backButtonDispatcher` | `BackButtonDispatcher?` | `null` | Handles the platform back button. Used only with `LayrzApp.router`. |

### Theme

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `theme` | `LayrzThemeData?` | `LayrzThemeData.light()` | The light theme data. If not provided, a default light theme is created. |
| `darkTheme` | `LayrzThemeData?` | `LayrzThemeData.dark()` | **(Beta)** The dark theme data, used when `themeMode` resolves to dark — either `LayrzThemeMode.dark` directly, or `LayrzThemeMode.system` when the platform brightness is dark. If not provided, a default dark theme is created. |
| `themeMode` | `LayrzThemeMode` | `LayrzThemeMode.system` | **(Beta)** Which of `theme` and `darkTheme` is active: `light`, `dark`, or `system` (follows `MediaQuery.platformBrightness` and switches automatically when the OS setting changes). |

### Colorblind Simulation (Beta)

Both constructors accept a color-vision-deficiency simulation, applied app-wide via a single `ColorFiltered`. This is a **preview/simulation aid** — it does not remap the palette for accessibility; it shows how the UI reads to someone with the given color-vision deficiency.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `colorblindMode` | `ColorblindMode` | `ColorblindMode.normal` | Which color-vision-deficiency simulation to apply. `normal` disables it. |
| `colorblindStrength` | `double` | `1.0` | How strongly `colorblindMode`'s simulation is applied, from `0.0` (no effect — identical to `normal`) to `1.0` (full simulation). |

`ColorblindMode` values: `normal` (no simulation), `protanopia`, `protanomaly`, `deuteranopia`, `deuteranomaly`, `tritanopia`, `tritanomaly`.

```dart
LayrzApp(
  home: const HomeScreen(),
  // Preview the UI as a deuteranope sees it, at full strength.
  colorblindMode: ColorblindMode.deuteranopia,
  colorblindStrength: 1.0,
)
```

### App Metadata

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `title` | `String` | `''` | The one-line description of the app, shown in the OS task switcher. |
| `onGenerateTitle` | `GenerateAppTitle?` | `null` | Callback to generate a localized title. Takes precedence over `title`. |
| `color` | `Color?` | `null` | Primary color surfaced to the host OS (Android task-switcher, iOS, etc.). Defaults to `theme.primaryColor` if not supplied. |
| `debugShowCheckedModeBanner` | `bool` | `true` | Whether to show the SDK's debug banner in the top-right corner. Forced to `false` internally whenever `banner` is non-null and the app is running in debug mode — see [Debug Watermark (`banner`)](#debug-watermark-banner) below. |
| `banner` | `LayrzAppBanner?` | `null` | Configures a debug-only, tiled diagonal watermark rendered above the app's content, replacing the SDK's corner banner. See [Debug Watermark (`banner`)](#debug-watermark-banner) below. |
| `showSemanticsDebugger` | `bool` | `false` | Whether to show the semantics debugger overlay. |
| `debugShowWidgetInspector` | `bool` | `false` | Whether to show the widget inspector overlay. |

### Localizations

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `locale` | `Locale?` | `null` | The initial locale for the app. Defaults to the system locale. |
| `localizationsDelegates` | `Iterable<LocalizationsDelegate<dynamic>>?` | `null` | Delegates for localizing the app's content. |
| `supportedLocales` | `Iterable<Locale>` | `[Locale('en')]` | The locales the app supports. |
| `localeListResolutionCallback` | `LocaleListResolutionCallback?` | `null` | Callback to select a locale from the device's preferred list. |
| `localeResolutionCallback` | `LocaleResolutionCallback?` | `null` | Callback to select a locale given a single requested locale. |

### Builder and Scroll Behavior

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `builder` | `TransitionBuilder?` | `null` | A widget builder inserted between `LayrzApp` and the route content. Receives the resolved child; return a new widget wrapping it. |
| `scrollBehavior` | `ScrollBehavior?` | `null` | Overrides the default scroll behavior for the entire app. When provided, the app is wrapped in a `ScrollConfiguration` with this behavior. |

### Shortcuts and Actions

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `shortcuts` | `Map<ShortcutActivator, Intent>?` | `null` | A map of keyboard shortcut activators to `Intent`s. |
| `actions` | `Map<Type, Action<Intent>>?` | `null` | A map of `Intent` types to `Action`s. |
| `restorationScopeId` | `String?` | `null` | The identifier for state restoration. |

### Find-in-Page

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enableFindInPage` | `bool` | `true` | Whether the browser-style, in-page Ctrl/Cmd+F find feature is installed. Opt-**out**, not opt-in — find-in-page ships on for every app unless explicitly disabled. When `true`, `LayrzApp` wraps its content in a [`LayrzFindInPageHost`](Widgets/LayrzFindInPageHost), which registers Ctrl+F (Cmd+F on macOS) via the ambient [`LayrzShortcut`](Widgets/LayrzShortcut) registry and, on web only, additionally suppresses the browser's own native find dialog so this themed one opens instead. Idle cost is negligible — the host holds no `SemanticsHandle` until find is actually opened. Set to `false` to opt a specific app (or customer build) out entirely. |

---

## Theme Installation

`LayrzApp` installs the following widget tree around your app:

```
LayrzApp
├── LayrzTheme (installs theme data)
│   └── DefaultTextStyle (applies theme's base text style)
│       └── IconTheme (applies theme's icon theme)
│           └── ColoredBox (fills background with theme's background color)
│               ├── ScrollConfiguration (optional, if scrollBehavior is supplied)
│               └── [your app content]
```

This means:
- Every widget in the tree can access the theme via `BuildContext.theme`, `BuildContext.tokens`, and `BuildContext.tokenizer`.
- All text renders in the theme's default text style unless overridden.
- All icons render in the theme's icon color (default: primary text color) unless overridden.
- The background is painted with the theme's background color.

---

## Debug Watermark (`banner`)

`LayrzApp.banner` replaces the SDK's red corner "DEBUG" banner with a low-opacity, tiled, diagonal watermark that repeats a label across the **entire screen**. Unlike a corner banner, it cannot be lost to a crop — it survives being cut down to any rectangle of the screen, which is the point: a screenshot taken from a debug build stays visibly a debug build no matter how it's cropped.

### `LayrzAppBanner`

`banner` takes a `LayrzAppBanner`, an immutable config class with two fields:

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `labelText` | `String` | *(required)* | The text repeated across the tiled diagonal watermark, e.g. `'STAGING'` or `'INTERNAL BUILD'`. |
| `color` | `Color?` | `null` | The color the watermark text is painted in, before the low-opacity alpha is applied. When `null`, `LayrzApp` resolves the muted neutral default from the active theme's design tokens (`LayrzColorTokens.watermark`) instead of hardcoding a color independent of the caller's theme. |

`LayrzAppBanner` provides `copyWith` for building variants, and value equality (`==`/`hashCode`) over both fields.

There is deliberately no style enum on `LayrzAppBanner` — tiled-diagonal is the one style that solves the "don't mistake this screenshot for production" problem, so there is nothing to select between.

### Behavior

- **Debug-only.** The watermark renders only when `kDebugMode` is `true`. Passing a non-null `banner` has **no effect at all** in profile or release builds — nothing is painted, regardless of what `banner` is set to. This means it's safe to leave `banner` configured unconditionally in app code; it never leaks into a shipped build.
- **Mutually exclusive with the SDK banner.** Whenever `banner` is non-null and the app is running in debug mode, `debugShowCheckedModeBanner` is treated as `false` for that build internally, no matter what value was passed for it. The SDK's own checked-mode corner banner and the tiled watermark never stack on top of each other.
- **Never intercepts input or semantics.** The watermark is painted in a `Positioned.fill` wrapped in `IgnorePointer` + `ExcludeSemantics` above the themed app content. It cannot block taps, gestures, or scrolling, and it never appears in the semantics tree — assistive technology and widget/integration tests that walk semantics see the app exactly as if `banner` were `null`.
- **Painted, not overlaid as text widgets.** The tiling is drawn by a `CustomPaint` (`LayrzAppBannerPainter`) at low opacity (default alpha `0.1`), rotated roughly -45°, and repeated across rows and columns densely enough that any cropped rectangle of the screen still shows at least one occurrence of `labelText`.

### `watermark` color token

`LayrzColorTokens.watermark` (default `0xFF9E9E9E`, a muted neutral gray) is the fallback used when `LayrzAppBanner.color` is `null`. It is a standalone token — deliberately **not** a reuse of `danger` or any other semantic status color. A debug/staging watermark is not an error state, so it must not borrow the danger hue; doing so would make an ordinary build marker read as an alert. A caller-supplied `LayrzAppBanner.color` always takes precedence over this token.

### Example

```dart
LayrzApp(
  title: 'My Application',
  theme: LayrzThemeData.light(),
  home: const HomePage(),
  banner: const LayrzAppBanner(
    labelText: 'STAGING',
    // color: omitted — falls back to LayrzColorTokens.watermark
  ),
)
```

In a release build this `banner` is inert — no watermark, no corner banner. In a debug build it tiles `STAGING` diagonally across the screen at low opacity and suppresses the SDK's corner banner in the same build.

---

## Find-in-Page (`enableFindInPage`)

Every `LayrzApp` ships with a browser-style, in-page Ctrl+F (Cmd+F on macOS) find feature on by default — pressing the chord opens a floating find bar over the current page, searches its visible content, and lets the user cycle matches with Enter/Shift+Enter or the bar's own previous/next buttons. Closing (Escape, the bar's close button, or the chord again) leaves the app exactly where it was; nothing about find touches navigation.

Set `enableFindInPage: false` to disable this for a specific app or customer build:

```dart
LayrzApp(
  title: 'My Application',
  theme: LayrzThemeData.light(),
  home: const HomePage(),
  enableFindInPage: false, // Opt this build out of find-in-page entirely
)
```

`Text`/`RichText` content is found automatically. Custom-painted text (chart labels, canvas-drawn annotations) needs an explicit [`LayrzSearchable`](Widgets/LayrzSearchable) wrapper to become findable — see that page and [`LayrzFindInPageHost`](Widgets/LayrzFindInPageHost) for the full mechanism.

---

## Example: Full App Setup

```dart
import 'package:flutter/widgets.dart';
import 'package:layrz_ui/layrz_ui.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return LayrzApp(
      title: 'My Application',
      theme: LayrzThemeData.light(
        primaryColor: const Color(0xFF001E60), // Deep navy blue
      ),
      home: const HomePage(),
      debugShowCheckedModeBanner: false, // Hide debug banner in debug mode
    );
  }
}

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Container(
      color: context.theme.backgroundColor,
      child: Center(
        child: Text(
          'Hello!',
          style: context.theme.textStyle,
        ),
      ),
    );
  }
}
```

---

## Important Notes

### Dark Theme / Theme Mode (Beta)

`LayrzApp` supports `darkTheme` and `themeMode` parameters, documented above. This is a **beta**: dark mode is usable and wired end-to-end, but a handful of components still hardcode light-only colors, and high-contrast mode remains deferred. See [D78](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) for the full list of known limitations, and [D7](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) for the original light-only decision D78 reopens. See the [Theming](Theming#dark-mode-beta) page for usage examples.

### The Theme Never Changes

The `theme` parameter is immutable. If you need to change the app's theme at runtime, wrap `LayrzApp` in a widget that owns the `theme` state and rebuilds `LayrzApp` when it changes.

### The Debug Watermark Never Renders Outside Debug Mode

`banner` has no effect in profile or release builds — there is no separate flag to strip it before shipping. Setting `banner` unconditionally (rather than guarding it behind your own debug check) is the intended usage; `kDebugMode` already gates it internally.

---

**Last updated**: 2026-09-09  
**Related pages**: [`Theming`](Theming), [`Getting-Started`](Getting-Started), [`Design-Tokens`](Design-Tokens), [`LayrzFindInPageHost`](Widgets/LayrzFindInPageHost), [`LayrzShortcut`](Widgets/LayrzShortcut)
