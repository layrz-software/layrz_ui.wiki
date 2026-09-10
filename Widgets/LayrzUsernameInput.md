# LayrzUsernameInput

A login-specialized text input for the credential identifier (username or email).

**Metadata**  
Domain: Inputs (login family)  
Composes: `LayrzTextInput` (native) / a real HTML `<input>` via `LayrzLoginWebField` (web)  
**Status: Shipped.**

---

## Overview

`LayrzUsernameInput` is a thin, opinionated wrapper that pre-configures [`LayrzTextInput`](LayrzTextInput) for the username/email half of a login form: a shield-account prefix icon, the email keyboard (so `@` is easily reachable), autocorrect disabled, and the autofill hints browser/OS password managers use to recognize the field as a credential identifier.

### Platform behavior

- **Native (mobile + desktop)**: renders `LayrzTextInput` directly — this is the real `layrz_ui` chrome, pixel-perfect because it *is* the chrome. `LayrzInputChrome` is never modified; every login-specific concern (icon, keyboard, autofill hints) is a parameter `LayrzTextInput` already exposes.
- **Web**: renders a real HTML `<input>` via `LayrzLoginWebField` (the login sub-module's private web selector), so browser password managers can detect and fill the field — something Flutter web's own text rendering cannot reliably trigger. The web field's visual chrome mirrors `LayrzTextInput`'s token-derived appearance and state resolution; it is not expected to be pixel-identical, only recognizably a `layrz_ui` input.

Both platforms expose the exact same public API, so callers write one widget and never branch on platform themselves.

### Grouping with the password field

On native, wrap both login fields in a Flutter `AutofillGroup` (the caller's responsibility — this widget does not invent its own grouping mechanism). On web, wrap both fields in a `LayrzLoginWebGroup` so they share one HTML `<form>` id and the browser treats them as a single credential set.

---

## API Structure

### Core Constructor

```dart
class LayrzUsernameInput extends StatefulWidget {
  const LayrzUsernameInput({
    super.key,
    this.labelText,
    this.hintText,
    this.isRequired = false,
    this.controller,
    this.focusNode,
    this.errors = const [],
    this.disabled = false,
    this.dense = false,
    this.onChanged,
    this.onSubmit,
    this.autofillHints = kLayrzUsernameInputDefaultAutofillHints,
    this.formId,
  });
}
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `labelText` | `String?` | `null` | Label text displayed above the field. When null, falls back to `LayrzUiL10nPasswordMixin.loginUsernameLabel` ("Username") resolved from `LayrzUiL10n.of`. |
| `hintText` | `String?` | `null` | Hint text displayed as placeholder when the field is empty. |
| `isRequired` | `bool` | `false` | Whether the field is marked as required. |
| `controller` | `TextEditingController?` | `null` | The text editing controller for the input field. If null, a controller is created and disposed by the widget, mirroring `LayrzTextInput`'s disposal contract. |
| `focusNode` | `FocusNode?` | `null` | The focus node for the input field. If null, a focus node is created and disposed by the widget. |
| `errors` | `List<String>` | `const []` | Error messages to display below the field. |
| `disabled` | `bool` | `false` | Whether the field is disabled. A disabled field is not editable and not focusable; callbacks do not fire. |
| `dense` | `bool` | `false` | Whether the field uses the dense density variant. Mirrors `LayrzTextInput.dense` on native, and selects the tighter CSS padding scale on the web DOM field. |
| `onChanged` | `ValueChanged<String>?` | `null` | Callback fired when the input value changes. |
| `onSubmit` | `ValueChanged<String>?` | `null` | Callback fired when the user submits the input (e.g., presses Enter). |
| `autofillHints` | `List<String>` | `kLayrzUsernameInputDefaultAutofillHints` | The autofill hints applied to the field — see below. |
| `formId` | `String?` | `null` | An explicit HTML `<form>` id override for the web DOM field — see below. |

### `autofillHints`

Defaults to `kLayrzUsernameInputDefaultAutofillHints`, which is `[AutofillHints.username, AutofillHints.email]`. Both hints are set together — `AutofillHints.username` marks the field as the credential identifier, and `AutofillHints.email` is additionally required by some password managers (Dashlane, confirmed in the `layrz_session` prior art) to match the field when the identifier is an email address.

On native this flows straight through to `LayrzTextInput.autofillHints`. On web these are translated into the DOM `autocomplete` value the underlying `<input>` carries, in addition to the base username `type`/`autocomplete` pairing already selected internally.

Override only if the login form's identifier semantics differ from the username/email default (e.g. a phone-number identifier).

### `formId`

Normally left null: the widget resolves the group id automatically from the nearest enclosing `LayrzLoginWebGroup` via `LayrzLoginWebGroup.maybeOf`. Set this only when the caller needs to force a specific id outside that provider. Has no effect on native, where grouping is the caller's own Flutter `AutofillGroup`.

---

## Behavior

### Native configuration

On native platforms, `LayrzUsernameInput` renders `LayrzTextInput` configured with:

- `prefixIcon: MdiIcons.shieldAccountOutline`
- `keyboardType: TextInputType.emailAddress` (so `@` is easily reachable)
- `autocorrect: false`
- `autofillHints: widget.autofillHints`

All other parameters (`labelText`, `hintText`, `isRequired`, `controller`, `focusNode`, `errors`, `disabled`, `dense`, `onChanged`, `onSubmit`) pass straight through to `LayrzTextInput`.

### Web configuration

On web (`kIsWeb`), renders `LayrzLoginWebField` with `kind: LayrzLoginFieldKind.username`, wiring the same `labelText`/`errors`/`autofillHints`/`disabled`/`dense` parameters and resolving `formId` from either the explicit override or the nearest `LayrzLoginWebGroup`.

---

## Usage Examples

### Basic Login Form Field

```dart
LayrzUsernameInput(
  controller: _usernameController,
  onSubmit: (_) => _passwordFocusNode.requestFocus(),
)
```

### Grouped with a Password Field (Native)

```dart
AutofillGroup(
  child: Column(
    children: [
      LayrzUsernameInput(controller: _usernameController),
      LayrzPasswordInput(controller: _passwordController),
    ],
  ),
)
```

### Grouped with a Password Field (Web-aware)

```dart
LayrzLoginWebGroup(
  child: Column(
    children: [
      LayrzUsernameInput(controller: _usernameController),
      LayrzPasswordInput(controller: _passwordController),
    ],
  ),
)
```

### Required Field with Errors

```dart
LayrzUsernameInput(
  isRequired: true,
  controller: _usernameController,
  errors: _usernameErrors,
  onChanged: (value) => setState(() => _usernameErrors = _validate(value)),
)
```

---

## Dependencies

- **`LayrzTextInput`** — native chrome and behavior
- **`LayrzLoginWebField`** / **`LayrzLoginWebGroup`** — web DOM field and form grouping
- **`LayrzUiL10n`** — default label text (`loginUsernameLabel`)

---

## Related

- [LayrzPasswordInput](LayrzPasswordInput) — the paired credential-secret field
- [LayrzTextInput](LayrzTextInput) — the base chrome this field composes on native
- [Input Contract](Input-Contract) — shared form field patterns

---

**Last updated**: 2026-09-10
