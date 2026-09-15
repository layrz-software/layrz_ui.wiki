# LayrzOtpInput

Material-free, animated 6-digit one-time-passcode (OTP) input.

---

## Specification Status

`LayrzOtpInput` has **shipped** and is implemented at `lib/src/inputs/src/otp/otp_input.dart`
(+ `otp_slot.dart`, `web/otp_web_field.dart`, `web/otp_web_field_stub.dart`,
`web/otp_web_field_web.dart`). The sections below describe the actual, current API.

---

## Metadata

| Field | Value |
|---|---|
| Mirrors | No layrz_theme counterpart — new component, no `ThemedOtpInput` predecessor |
| Phase | M3 (Core Inputs) |
| Domain | Inputs |
| Composes | Nothing — the one input exception: it does **not** compose `LayrzInputChrome` (frozen, built for exactly one child) or `LayrzEditableField`. Native = a bare, fully transparent `EditableText` under a painted `Row` of six `OtpSlot`s. Web = six real DOM `<input>` boxes, not the native stack. |
| SDK Primitive | Bare `EditableText` + painted `OtpSlot` widgets (native); real HTML `<input>` boxes via a `dart:ui_web` platform view (web) |

---

## Conformance

`LayrzOtpInput` does **not** conform to the shared [Input Contract](Input-Contract) composition
pattern the way every other input does. It reproduces the contract's *surface* — label, required
marker, errors, helper text, focus/read-only/disabled behavior — without composing the shared
`LayrzInputChrome`/`LayrzEditableField` primitives, because the chrome is frozen and built for
exactly one child, and this widget's real content is six separately-painted slots plus one hidden
field.

- A bare `EditableText` owns the value, focus, keyboard, formatters, and autofill. It is painted
  fully transparent (text, cursor, selection colors) and sits at the bottom of a `Stack` — nothing
  about it is meant to be seen directly.
- On top, an `IgnorePointer`-wrapped `Row` of six `OtpSlot` widgets paints one character each,
  reading from the hidden field's text. Taps fall through to a `GestureDetector` covering the whole
  stack, which requests focus and moves the caret to the end of the text.
- The label above the row and the error/helper footer below it reproduce
  `LayrzInputChrome`'s own markup by hand (same typography/color tokens) rather than reusing the
  chrome.
- On `kIsWeb`, the entire native stack above is replaced by `LayrzOtpWebField` — six genuine,
  password-manager-visible HTML `<input autocomplete="one-time-code">` boxes. See
  [D82](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) for why.

---

## Value Type and Interaction

- **Value type**: `String?` — up to 6 numeric digit characters; `null`/shorter renders the
  remaining slots empty
- **Length**: fixed at **6 digits**. There is no `length` parameter — the code length is not
  configurable
- **Selection surface**: None (inline entry via keyboard only; tapping anywhere in the row focuses
  the hidden field and moves the caret to the end)
- **Keystroke filtering**: digits only (`FilteringTextInputFormatter.digitsOnly`), clamped to 6
  characters (`LengthLimitingTextInputFormatter`) — not configurable
- **`onChanged`**: fires with the raw code on every change, including partial entries
- **`onCompleted`**: fires **once**, only on the empty/partial-to-full transition (all six slots
  non-empty) — not on every rebuild while the code is already complete, and fires again only after
  the value becomes incomplete and is then completed again
- **Errors**: a non-empty `errors` list paints every slot in its danger state together, regardless
  of caret position — not just the slot nearest the caret

---

## Constructor Parameters

`LayrzOtpInput({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `value` | `String?` | Current code as plain digits. Null or shorter than 6 characters renders the remaining slots empty. |
| `onChanged` | `ValueChanged<String>?` | Fires with the raw code on every change, including partial entries. |
| `onCompleted` | `ValueChanged<String>?` | Fires once per empty/partial-to-full transition, with the completed code. Not re-fired while already complete. |
| `labelText` | `String?` | Rendered above the slot row only when non-null, reproducing (not reusing) `LayrzInputChrome`'s small-label markup. |
| `isRequired` | `bool` | Default `false`. Appends a danger-colored `*` to the label and suffixes the hidden field's semantic label with the localized required indicator. |
| `disabled` | `bool` | Default `false`. Field is not editable and not focusable. |
| `readOnly` | `bool` | Default `false`. Field is not editable but stays focusable. |
| `errors` | `List<String>` | Default `[]`. Non-empty also paints every slot in its danger state. |
| `helperText` | `String?` | Hidden whenever `errors` is non-empty or `hideDetails` is true. |
| `hideDetails` | `bool` | Default `false`. Hides the error/helper footer entirely. |
| `autofocus` | `bool` | Default `false`. |
| `onFocusChanged` | `ValueChanged<bool>?` | Fires when the hidden field gains or loses focus. |
| `controller` | `TextEditingController?` | Internal one created/disposed when omitted, mirroring `LayrzNumberInput`'s disposal contract. A caller-supplied controller is never disposed by this widget. |
| `focusNode` | `FocusNode?` | Internal one created/disposed when omitted, same contract as `controller`. |
| `formId` | `String?` | Web-only: an explicit HTML `<form>` id override for the DOM boxes. Normally left null — resolved automatically from the nearest enclosing `LayrzForm`/`LayrzLoginWebGroup`. No effect on native. |

There is no `length` parameter (the digit count is fixed at 6, not configurable) and no
`autofillHints` parameter — the hidden field's autofill hint is hardcoded to
`[AutofillHints.oneTimeCode]` and cannot be overridden, unlike `LayrzPasswordInput`'s
caller-configurable `autofillHints`. `LayrzOtpInput` does not create its own `AutofillGroup`; wrap
it (or the surrounding form) in a caller-supplied [`LayrzForm`](LayrzForm) to participate in
browser/OS one-time-code autofill, exactly the same pattern
[`LayrzUsernameInput`](LayrzUsernameInput) and [`LayrzPasswordInput`](LayrzPasswordInput) use.

Animation: each `OtpSlot` animates its fill/border color on focus change (`tokens.motion.dHover`)
and the digit's entrance with a scale+fade "pop" (`tokens.motion.dTransition`) — color and opacity
only, per decision D15, never geometry (border width stays fixed). On web, the same pop is
reproduced with a CSS `@keyframes` animation timed to the same token duration, and the six
`<input>` boxes are restyled to track the same resolved fill/border/text colors as the native
slots, including an `!important`-class override of the browser's own `:-webkit-autofill` painting
so a password-manager-filled box still reads in the app's token colors in both light and dark mode.

---

**Last updated**: 2026-09-15 (D82) — initial wiki page for the shipped `LayrzOtpInput`, covering
the fixed 6-digit native slot-row implementation and the six-real-`<input>` web path described in
decision D82.  
**Related documents**: [`Input Contract`](Input-Contract), [`LayrzUsernameInput`](LayrzUsernameInput), [`LayrzPasswordInput`](LayrzPasswordInput), [`LayrzForm`](LayrzForm), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [Decision D82](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md)
