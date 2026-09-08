# LayrzComboBoxInput

Autocomplete text field with searchable dropdown options.

> **Specification Status**: `LayrzComboBoxInput` has **shipped** and is implemented at
> `lib/src/inputs/src/combobox/combobox_input.dart` (+ `combobox_surface.dart`). Every section
> below describes the actual, current implementation.

## Shipped behavior: independent surface, not a reparented field (DESIGN-98, superseded by a later dialog move)

**Desktop opens a dialog via [`LayrzResponsiveModal.show`](LayrzResponsiveModal), not
`LayrzAnchoredPanel` (BREAKING vs. the pre-DESIGN-98 shape).** Before DESIGN-98, the desktop path
was built on `LayrzAnchoredPanel` with `coverAnchor: true` and `widthPolicy: matchAnchor` — the
"elevated field" illusion (DESIGN-145) that made the opened panel appear exactly on top of the
closed field. That container had one further trick: the closed field and the panel's first row
shared the exact same `TextEditingController`/`FocusNode` instances, reparented into the panel via
a stable `GlobalKey` when it opened, so typing continued uninterrupted with no character loss or
caret jump. DESIGN-98 first moved the desktop path onto the now-deleted `LayrzEndDrawer`; the
desktop path now opens `LayrzResponsiveModal`'s `LayrzDialog` branch instead
(`LayrzDialogConfig(maxWidth: 600, maxHeight: 760)`), with the same independent-surface contract
described below carrying over unchanged from the drawer.

**That reparenting trick is retired.** It depended on `RawMenuAnchor` building the anchor and the
overlay in one pass; a route pushed via `Navigator.push` (what every `LayrzResponsiveModal.show`
branch is) has no equivalent shared pass to reparent across. Both bands now open a wholly
independent surface (`BottomSheetContent`) with its own, separate search field — exactly like the
mobile bottom sheet already did before DESIGN-98. **This is a real, user-visible behavior change on
desktop**: the dialog opens with an empty search field rather than continuing whatever text and
caret position the closed field already had.

**A bold custom-value row, restored (indicated by weight, not text).** When the typed search text
matches no existing option exactly (case-insensitively), it renders as the surface's first row, in
`FontWeight.w600` — no "custom ..." label, prefix, or icon; weight alone is the indicator, per the
maintainer's explicit ruling reversing an earlier design ("now we need it back, not exactly with
'custom ...', well... using bold as indicator"). Tapping it commits the exact typed text (the
user's own casing). It is omitted entirely when the search text is empty or exactly matches an
existing option.

**Keyboard navigation, rebuilt for the new surface.** A bare option list has no keyboard affordance
of its own the way the retired `RawMenuAnchor`-hosted panel did, so this was rebuilt from scratch:
arrow-up/down move a highlight across the navigable rows (the custom-value row, when present,
counts as row 0 and is highlighted first by default; the filtered options follow it), and Enter
commits whichever row is highlighted.

**There is still no "Use `"…"`" confirmation row.** An earlier, pre-DESIGN-98 version of the open
panel briefly rendered a confirmation row above the suggestions that had to be tapped (or reached
via arrow-down) to commit typed text as the value; it was removed even before DESIGN-98 and has not
returned. The typed text is already the value, reported live through `onChanged` as the user types
in the closed field, and the options in the surface are suggestions, not a required choice.
`allowFreeForm` keeps its existing meaning.

**Label and error text render outside the anchor.** Both used to render inside the widget handed to
the (now-retired) `LayrzAnchoredPanel` as its anchor, which grew the anchor's rect upward by the
label's own height. They compose around the anchor instead (mirroring
`LayrzSelectInput._appendExtras`), so the dialog/sheet aligns to the field, not the label above it.
The error footer is not gated on `labelText` being non-null: a field with errors and no label still
renders its error text. `BottomSheetContent` (the surface both branches share) renders its own
`LayrzPickerDialogHeader` — the picker's `labelText` as the title, a dense borderless search field
inline in the same header row (title | search | close "X"), pinned above the option list — on both
the dialog and the sheet branch (`showInlineTitle` defaults to `true` and is left at that default
on both).

## Metadata

| Property | Value |
|---|---|
| **Mirror** | `ThemedTextInput` with `enableCombobox: true` |
| **Phase** | M3 Inputs |
| **Domain** | Inputs |
| **SDK Primitive** | Composes `LayrzInputChrome` + the shared editable field primitive directly (D63) — **not** `RawAutocomplete` — with [`LayrzResponsiveModal`](LayrzResponsiveModal) resolving to `LayrzDialog` (desktop) / `LayrzBottomSheet` (mobile) for the suggestion surface |

## Conformance Status

**Resolved by shipped code**: `LayrzComboBoxInput` composes `LayrzInputChrome` and the shared
editable field primitive directly (D63) — the same primitive `LayrzSelectInput` and
`LayrzNumberInput` use — and inherits the Input Contract's full standard API (label, prefix,
suffix, help, focus management, padding, validation error display). It remains an editable field
with a suggestion surface, distinct from `LayrzSelectInput` (always read-only) and
`LayrzTextAreaInput` (no autocomplete), but that distinction is in interaction pattern only, not in
whether it conforms to the shared chrome contract.

## Value Type and Interaction

- **Value type**: `String` — the user-entered or selected text
- **Interaction pattern**: An editable text field with a dropdown overlay showing options that match the user's input
- **Selection options**: Options from a provided list, filtered by the user's typed text
- **Confirmation**: User can either:
  - Click an option to select it (auto-fills the field)
  - Continue typing and press Enter to submit the manual entry
  - Blur the field to finalize (behavior configurable)

## Constructor Parameters

`LayrzComboBoxInput({...})`:

| Parameter | Type | Notes |
|---|---|---|
| `options` | `List<String>` | Required. Autocomplete suggestions matched against the typed text. |
| `value` | `String?` | Current text content. |
| `onChanged` | `ValueChanged<String>?` | Fires when the field's text actually changes — see "Selection callbacks" below. |
| `onSubmit` | `ValueChanged<String>?` | Fires on every commit, unconditionally — see "Selection callbacks" below. |
| `allowFreeForm` | `bool` | Whether typed text not matching any option can still be committed. See the bold custom-value row above. |
| `emptyOptionsText` | `String?` | Shown when the filtered options list is empty. |
| `enableAutocomplete` | `bool` | Whether filtering is applied at all. |
| `labelText`, `hintText`, `isRequired` | — | Standard [Input Contract](Input-Contract) fields. There is no `placeholder` — `hintText` only. |
| `prefixIcon`/`prefix`/`prefixText`, `onPrefixTap` | — | Mutually exclusive prefix slot. |
| `suffixIcon`/`suffix`/`suffixText`, `onSuffixTap` | — | Mutually exclusive suffix slot. |
| `helpTitleText`, `helpContentText` | `String?` | Two-part help tooltip. |
| `disabled`, `readOnly` | `bool` | — |
| `errors` | `List<String>` | — |
| `hideDetails` | `bool` | — |
| `controller` | `TextEditingController?` | Internal one created/disposed when omitted. |
| `focusNode` | `FocusNode?` | Internal one created/disposed when omitted. |
| `dense` | `bool` | See below. |
| `keyboardType` | `TextInputType` | — |
| `textInputAction` | `TextInputAction?` | — |
| `inputFormatters` | `List<TextInputFormatter>` | — |
| `actions` | `Set<LayrzSelectableAction>?` | Narrows the text-selection context menu, same as `LayrzTextAreaInput`. |

There is no `position`/`LComboboxPosition` parameter — the surface is always the same
[`LayrzResponsiveModal`](LayrzResponsiveModal)-resolved dialog/`LayrzBottomSheet` presentation
described above, never an above/below overlay choice. There is also no `label` widget, `placeholder`
(`hintText` only), `prefixWidget`/`suffixWidget` (`prefix`/`suffix`), or `textStyle` parameter, and
options are a plain `List<String>` with no generic `LayrzComboBoxInput<T>` variant.

### Dropdown height: not caller-configurable

There is no `maxOptionsToDisplay` (or any other height-related) parameter. `LayrzComboBoxInput`'s
surface applies no height cap of its own — the dialog branch is bounded by its own
`LayrzDialogConfig.maxHeight` (`760` here) and the sheet branch scrolls its own content, and
combobox option counts are expected to stay small. A caller cannot ask for a taller or shorter
surface; this is a deliberate capability trade against a parameter that previously produced an
incorrect panel height for any value other than its own default.

### Selection callbacks: `onChanged` tracks text, `onSubmit` tracks commits

`onChanged` and `onSubmit` answer two different questions and can disagree on a
single selection:

- **`onChanged`** — "did the field's text change?" Fires once when it does
  (typing, selecting a *different* option, an external value push). Stays silent
  when a commit does not change the text, including re-selecting the option
  already shown.
- **`onSubmit`** — "did the user just commit a value?" Fires on every commit,
  unconditionally, same value or not.

A caller that needs to react to "the user made a selection" — even a repeated one
— should use `onSubmit`, not `onChanged`.

### `dense`

Selects the padding ramp (see [Input Contract](Input-Contract)): default `pd2`/10px, `pd1`/6px when
`true`, identically on every viewport. Both the closed field and the open panel row read the same
chrome-owned inset. No public `padding` override exists (D66).

---

**Last updated**: 2026-09-07 — `LayrzEndDrawer` removed; desktop now opens
`LayrzResponsiveModal`'s `LayrzDialog` branch (`maxWidth: 600, maxHeight: 760`); the shared
`BottomSheetContent` surface's search field moved inline into its `LayrzPickerDialogHeader` row
(title | search | close "X") on both the dialog and sheet branches. **2026-09-03 (DESIGN-158)** —
deleted the entire fictional pre-implementation legacy section (the `LComboboxPosition` enum and
`position` parameter, the `ThemedTextInput`/`enableCombobox` reference table with
`choices`/`maxChoicesToDisplay`/`emptyChoicesText`, the `RawAutocomplete` dependency claim, and the
open-questions list) — none of it exists in the shipped widget. Replaced with a real constructor
parameter table. **2026-09-02 (DESIGN-98,
[D76](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md#d76-amendment-to-d75--design-98-promotes-layrzenddrawer-retires-the-commit-on-tap-split-restores-midnightzero-as-valid-values))**:
desktop moved from `LayrzAnchoredPanel` to `LayrzEndDrawer`; the live-field-reparenting trick is
retired in favor of an independent surface on both platforms; the surface gained a bold
custom-value row and rebuilt keyboard navigation; the fixed 300px overlay height cap no longer
applies; corrected the Metadata section's stale `RawAutocomplete` SDK Primitive claim to
`LayrzInputChrome` + the shared editable field primitive, per D63. **2026-08-26 (v0.0.13)**:
documented removal of the `Use "…"` confirmation row (BREAKING) and label/error text hoisted
outside the anchor.  
**Related documents**: [`Input Contract`](Input-Contract), [`LayrzResponsiveModal`](LayrzResponsiveModal), [`Flutter 347 Audit`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/flutter-347-audit.md), [`Component Catalog`](Component-Catalog), [`Design Tokens`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/design-tokens.md), [`Decisions`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/decisions.md) — D63, D76
