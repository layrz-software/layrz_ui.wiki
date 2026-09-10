<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/goldenm-software/layrz_ui/main/layrz-ui-logo-white.png">
    <img alt="Layrz" src="https://raw.githubusercontent.com/goldenm-software/layrz_ui/main/layrz-ui-logo.png" width="360">
  </picture>
</p>

Welcome to **layrz_ui**, a Material-free, Cupertino-free Flutter design system built exclusively on `package:flutter/widgets.dart` and `dart:ui`. It replaces layrz_theme with a clean-break rewrite featuring improved modularity, zero Material dependency, and a token-based semantic design approach.

---

## Getting Started

New to layrz_ui? Start here:

- [Getting Started](Getting-Started) — Add the dependency, set up `LayrzApp`, preload fonts, and build your first screen
- [LayrzApp](LayrzApp) — The root widget and its complete API reference
- [Theming](Theming) — How the theme system works and how to access design values in widgets

---

## Foundation Reference

Core design system documentation:

- [Design Tokens](Design-Tokens) — Complete reference of all colors, typography, spacing, radius, shadows, borders, and motion tokens
- [LayrzTokenizer](LayrzTokenizer) — Facade for accessing tokens via group getters and flat shortcuts
- [Fonts](Fonts) — Font setup, preloading, and customization (Open Sans by default)
- [Widget States](Widget-States) — Interactive state management for buttons, inputs, and other controls
- [Platform and Extensions](Platform-And-Extensions) — Platform detection and convenience utilities for colors and BuildContext
- [Theme Extensions](Theme-Extensions) — How to create and use custom theme extensions for component-specific data
- [Widget Previews](Widget-Previews) — Using `@Preview` annotations with `LayrzPreviewTheme` to preview widgets in your IDE
- [layrz_ui_extensions](Extensions) — Companion package: i18n binding, SDK model conversions, `go_router` page transitions, and CDN fonts

---

## Component Reference

All widget documentation is available in the [Widget Reference](Widgets-Registry). Check the sidebar on that page for the complete list of components organized by category.

---

## Engineering Documentation

For architecture, design decisions, dependencies, roadmap, and audit details, see the [engineering documentation](https://github.com/goldenm-software/layrz_ui/tree/main/engineering) in the repository.

Progress is tracked in each milestone's `## Status` table under `engineering/milestone-N.md`, not in these wiki pages.
