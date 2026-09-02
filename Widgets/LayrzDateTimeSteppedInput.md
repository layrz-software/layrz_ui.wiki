# LayrzDateTimeSteppedInput

There is no `LayrzDateTimeSteppedInput` class. DESIGN-51 (the old layrz_theme
`ThemedDateTimeSteppedPicker` — calendar first, then a separate time dialog) was collapsed into
DESIGN-49: [LayrzDateTimeInput](LayrzDateTimeInput) takes a `LayrzDateTimeInputPresentation` enum
with values `tabbed` and `stepped`.

To get the old stepped behavior, use:

```dart
LayrzDateTimeInput(
  presentation: LayrzDateTimeInputPresentation.stepped,
  // ...
)
```

Both `tabbed` and `stepped` share the identical Cancel/Save commit model — see
[LayrzDateTimeInput](LayrzDateTimeInput)'s own documentation, in particular its "Commit Model" and
"`LayrzDateTimeInputPresentation` — DESIGN-51 Collapsed In" sections, for the full contract.

This page is kept as a redirect stub rather than deleted, since existing links (including from
`ThemedDateTimeSteppedPicker` migration notes) may point here.

## Related Documents

- [LayrzDateTimeInput](LayrzDateTimeInput) — the widget this page redirects to
