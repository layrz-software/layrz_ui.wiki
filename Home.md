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

---

## Component Reference

### Reference
- [Input Contract](Input-Contract) — Shared contract for all input components
- [Component Catalog](Component-Catalog) — Complete mapping of layrz_theme to layrz_ui components with milestone assignments

### Buttons
- [LayrzButton](LayrzButton)

### Inputs
Standard text fields and interactive inputs that comprise the base input family.

- [LayrzTextInput](LayrzTextInput)
- [LayrzTextAreaInput](LayrzTextAreaInput)
- [LayrzComboBoxInput](LayrzComboBoxInput)
- [LayrzNumberInput](LayrzNumberInput)
- [LayrzPasswordInput](LayrzPasswordInput)
- [LayrzCheckboxInput](LayrzCheckboxInput)
- [LayrzRadioInput](LayrzRadioInput)
- [LayrzSelectInput](LayrzSelectInput)
- [LayrzMultiSelectInput](LayrzMultiSelectInput)
- [LayrzSearchInput](LayrzSearchInput)
- [LayrzDualListInput](LayrzDualListInput)
- [LayrzDurationInput](LayrzDurationInput)

### Pickers
Inputs that open a selection surface. The group name "Pickers" refers to the interaction pattern, not the naming convention — all components use the `*Input` suffix.

- [LayrzDateInput](LayrzDateInput)
- [LayrzDateRangeInput](LayrzDateRangeInput)
- [LayrzTimeInput](LayrzTimeInput)
- [LayrzTimeRangeInput](LayrzTimeRangeInput)
- [LayrzDateTimeInput](LayrzDateTimeInput)
- [LayrzDateTimeRangeInput](LayrzDateTimeRangeInput)
- [LayrzDateTimeSteppedInput](LayrzDateTimeSteppedInput)
- [LayrzMonthInput](LayrzMonthInput)
- [LayrzMonthRangeInput](LayrzMonthRangeInput)
- [LayrzColorInput](LayrzColorInput)
- [LayrzFileInput](LayrzFileInput)
- [LayrzIconInput](LayrzIconInput)
- [LayrzEmojiInput](LayrzEmojiInput)
- [LayrzAvatarInput](LayrzAvatarInput)
- [LayrzDynamicAvatarInput](LayrzDynamicAvatarInput)

---

## Engineering Documentation

For architecture, design decisions, dependencies, roadmap, and audit details, see the [engineering documentation](https://github.com/goldenm-software/layrz_ui/tree/main/engineering) in the repository.

Progress is tracked in the [GitHub Project for layrz_ui](https://github.com/orgs/goldenm-software/projects/9), not in these wiki pages.
