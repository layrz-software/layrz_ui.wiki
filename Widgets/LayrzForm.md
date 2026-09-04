# LayrzForm

A behavioural password-manager autofill wrapper that commits or discards a browser/OS password
manager's pending credential save, based on whether submission succeeded.

**Metadata**
Predecessor: None — no equivalent exists in `layrz_theme`
Phase: M9
Domain: Inputs
Primitive: SDK `AutofillGroup` (native), an internal HTML-form-backed group (web)
**Status: Merged · Review required.**

---

## Overview

`LayrzForm` renders **no chrome and imposes no layout of its own** — it is purely behavioural. The
caller arranges its fields (typically `LayrzUsernameInput` / `LayrzPasswordInput`) and a submit
button however it likes inside `child`; `LayrzForm` only wraps that subtree in the
platform-appropriate autofill grouping mechanism and drives the save-context commit at the right
moment.

```dart
class LoginForm extends StatefulWidget {
  const LoginForm({super.key});

  @override
  State<LoginForm> createState() => _LoginFormState();
}

class _LoginFormState extends State<LoginForm> {
  String _username = '';
  String _password = '';
  late final LayrzForm _form;

  @override
  void initState() {
    super.initState();
    _form = LayrzForm(
      onSubmit: _submit,
      child: Column(
        children: [
          LayrzUsernameInput(
            labelText: 'Username',
            onChanged: (value) => _username = value,
          ),
          const SizedBox(height: 12),
          LayrzPasswordInput(
            labelText: 'Password',
            onChanged: (value) => _password = value,
          ),
          const SizedBox(height: 16),
          LayrzButton.save(
            labelText: 'Sign in',
            onTap: () => _form.submit(),
          ),
        ],
      ),
    );
  }

  Future<bool> _submit() async {
    return authenticate(_username, _password);
  }

  @override
  Widget build(BuildContext context) => _form;
}
```

## Why this exists

A platform or browser password manager only offers to save a submitted credential once the app
tells it the submission is finished, via `TextInput.finishAutofillContext()`. Calling that
eagerly — at submit time, before knowing whether the credential was actually valid — would offer
to save a mistyped password. `LayrzForm` exists to make that mistake structurally impossible.

## The caller calls `submit()`, never `onSubmit` directly

`onSubmit` is the caller's own submit handler (`Future<bool> Function()`) — `LayrzForm` never
calls it itself. Instead, the submit button's `onTap` calls **`form.submit()`**:

1. `submit()` awaits `onSubmit()`.
2. On a `true` result, it calls `TextInput.finishAutofillContext(shouldSave: true)` — offering the
   credential to the platform/browser password manager.
3. On a `false` result, **or** if `onSubmit` throws, it calls
   `TextInput.finishAutofillContext(shouldSave: false)` instead, discarding the pending save.
4. The result of `onSubmit` (or its error) is returned to the caller unchanged — a thrown error
   still propagates after the discard has been issued.

The "Save password?" prompt therefore only ever appears after a successful submit — never after a
mistyped credential.

An explicit `commit()`/`discard()` controller API was considered and declined: `onSubmit`
returning `true` **is** the commit, so it cannot be forgotten by a caller who has to remember to
call a second method.

## Platform behavior

- **Native (mobile + desktop):** wraps `child` in Flutter's own `AutofillGroup`, so
  `LayrzUsernameInput` and `LayrzPasswordInput` fields inside it are associated for autofill the
  standard Flutter way. `AutofillGroup.onDisposeAction` is explicitly set to
  `AutofillContextAction.cancel` — the SDK default (`commit`) would call
  `finishAutofillContext(shouldSave: true)` unconditionally whenever the group is disposed (e.g.
  the route is popped after a failed submission), silently reintroducing the exact failure
  `submit()` exists to prevent. `submit()` is the sole intended commit path, so disposal itself
  must never save.
- **Web:** wraps `child` in an internal HTML-`<form>`-backed group instead of relying on
  `AutofillGroup` alone, to work around Flutter web's autofill engine limitations. `LayrzForm`
  owns this platform switch internally — the caller never branches on platform itself.

## v1 non-goals

- **Validation.** `LayrzForm` does not validate field values itself — that is the caller's job
  (or a future `LayrzFormField`-style layer). `onSubmit` is the caller's own handler; `LayrzForm`
  only reacts to its boolean result.
- **Two-factor / one-time-code flows.** A submit that leads to a second challenge step is out of
  scope for v1 — model the first step as a `false` result (nothing to save yet) and drive the
  second step outside `LayrzForm`, or wrap the final successful step in its own `LayrzForm` once
  the code is confirmed.
- **An explicit commit controller** — see above.

## iOS Associated Domains requirement

On iOS, the consuming app must also declare an Associated Domain entitlement for
credential-manager autofill to engage — that is application-level configuration this design
system cannot provide. `LayrzForm` cannot configure this on the app's behalf; it is documented
here so a caller doesn't mistake missing entitlements for a `LayrzForm` defect.

## Safe no-op on unsupported platforms

On platforms or browsers with no password-manager integration at all, `LayrzForm` is a silent
no-op: `onSubmit` still runs and its result still gates `finishAutofillContext`, but there is no
save prompt to show. No error, no degraded behavior for the caller's own submit flow.

## API

| Parameter | Type | Notes |
|---|---|---|
| `child` | `Widget` | Required. The subtree this form wraps — typically the login/signup fields plus a submit button. Rendered unchanged, wrapped only in the platform-appropriate autofill grouping widget. `LayrzForm` imposes no layout, sizing, or styling of its own. |
| `onSubmit` | `Future<bool> Function()` | Required. The caller's own submit handler. `LayrzForm` does not call this itself — the caller invokes it via `submit()` (see below) from a submit button's `onTap`. |

### `submit()` (instance method)

`Future<bool> submit()` — runs `onSubmit` and commits or discards the pending autofill save based
on its result, per the sequence described above. Call this from the submit action; never call
`onSubmit` directly if the autofill save prompt matters.

## Related documents

[`Component Catalog`](Component-Catalog),
[`Input Contract`](Input-Contract),
[`Milestone 9`](https://github.com/goldenm-software/layrz_ui/blob/main/engineering/milestone-9.md)

---

**Last updated**: 2026-09-04
