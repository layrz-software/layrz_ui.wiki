# LayrzTextAreaInput

Multiline text entry field for longer prose, notes, and descriptions.

> **Specification Status**: `LayrzTextAreaInput` has **shipped** and is implemented at
> `lib/src/inputs/src/text/textarea_input.dart`. The sections below describe the actual,
> current API.

## Metadata

| Property | Value |
|---|---|
| **Mirror** | `ThemedTextInput` with `maxLines > 1` |
| **Phase** | M3 Inputs |
| **Domain** | Inputs |
| **SDK Primitive** | `EditableText`, via the shared `LayrzEditableField` (the same primitive `LayrzTextInput` and `LayrzNumberInput` use) |

## Conformance

`LayrzTextAreaInput` is a distinct widget class (not a `LayrzTextInput` factory or a
parameter-driven variant) that conforms to the [Input Contract](Input-Contract): it composes the
same `LayrzInputChrome` + `LayrzEditableField` primitives as the other chrome-owning inputs, fully
editable rather than read-only.

## Value Type and Interaction

- **Value type**: `String` — multiline text content
- **Interaction pattern**: A text box that grows with content between `minLines` and `maxLines`,
  then scrolls internally once `maxLines` is reached
- **Summary display**: Shows text directly (not summarized into a single line)
- **Line count**: `minLines` (default `3`) and `maxLines` (default `10`); both must be positive and
  `minLines` must not exceed `maxLines`

## Constructor Parameters

`LayrzTextAreaInput({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `labelText`, `hintText`, `isRequired` | — | Standard [Input Contract](Input-Contract) fields. There is no `label` widget parameter — `labelText` only. |
| `prefixIcon`/`prefix`/`prefixText`, `onPrefixTap` | — | Mutually exclusive prefix slot. |
| `suffixIcon`/`suffix`/`suffixText`, `onSuffixTap` | — | Mutually exclusive suffix slot. |
| `helpTitleText`, `helpContentText` | `String?` | Two-part help tooltip. |
| `disabled`, `readOnly` | `bool` | Both default `false`. |
| `errors` | `List<String>` | Default `[]`. |
| `hideDetails` | `bool` | Default `false`. |
| `onChanged` | `ValueChanged<String>?` | Text change callback. |
| `onFocusChanged` | `ValueChanged<bool>?` | Focus gain/loss callback. |
| `onTap` | `VoidCallback?` | Fires even when read-only; ignored when disabled. |
| `controller` | `TextEditingController?` | Internal one created/disposed when omitted. |
| `focusNode` | `FocusNode?` | Internal one created/disposed when omitted. |
| `dense` | `bool` | Default `false`. `pd2`/10px compact, `pd1`/6px when `true`, identically on every viewport. No `padding` override (D66). |
| `keyboardType` | `TextInputType` | Default `TextInputType.multiline`. |
| `textInputAction` | `TextInputAction?` | Default `TextInputAction.newline` — Enter inserts a newline rather than submitting. |
| `inputFormatters` | `List<TextInputFormatter>` | Default `[]`. |
| `maxLength` | `int?` | Adds a `LengthLimitingTextInputFormatter` and a character counter automatically when set. |
| `minLines` | `int` | Default `3`. |
| `maxLines` | `int` | Default `10`; once exceeded the field scrolls internally rather than growing. |
| `autofocus` | `bool` | Default `false`. |
| `textCapitalization` | `TextCapitalization` | — |
| `autofillHints` | `List<String>` | Default `[]`. |
| `autocorrect`, `enableSuggestions` | `bool` | — |
| `actions` | `Set<LayrzSelectableAction>?` | Narrows the text-selection context menu (copy/cut/paste/selectAll). Null offers all four, further intersected with what the field's state permits — e.g. a read-only field never offers cut or paste regardless of what is passed here. |

There is no `label` widget, `placeholder` (use `hintText`), `prefixWidget`/`suffixWidget` (use
`prefix`/`suffix`), `showCharacterCount` flag (the counter appears automatically whenever
`maxLength` is set), or `obscureText` — none of those exist on the shipped widget.

### Focus and Lifecycle

Same disposal contract as `LayrzTextInput`:
- If `focusNode` is null, the widget creates one and disposes it when the widget is disposed.
- If `focusNode` is provided by the caller, the widget does NOT dispose it.
- If `controller` is null, the widget creates one and disposes it.
- If `controller` is provided by the caller, the widget does NOT dispose it.

## Implementation Notes

- **Line-limited scrolling**: If content exceeds `maxLines`, the field becomes vertically scrollable rather than continuing to grow.
- **Enter key**: Enter inserts a newline by default (`textInputAction` defaults to `TextInputAction.newline`), not a form submission.
- **Character limit**: If `maxLength` is set, a `LengthLimitingTextInputFormatter` is appended automatically and a character counter renders below the field.

---

**Last updated**: 2026-09-03 (DESIGN-158) — removed the stale "NOT YET CONFIRMED" banner (the widget
has long shipped) and replaced the fictional constructor sketches and `ThemedTextInput` reference
table with the real, shipped `LayrzTextAreaInput` API — notably the real prefix/suffix slot trio
(not `prefixWidget`/`suffixWidget`), `hintText` (not `placeholder`), the `actions` selection-menu
parameter, and that the character counter is automatic (there is no `showCharacterCount` flag).  
**Related documents**: [`Input Contract`](Input-Contract), [`Flutter 347 Audit`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/flutter-347-audit.md), [`Component Catalog`](Component-Catalog), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md)
