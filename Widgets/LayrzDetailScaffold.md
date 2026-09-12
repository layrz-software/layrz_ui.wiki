# LayrzDetailScaffold

A three-slot detail layout — pinned title, scrollable body, pinned actions footer — meant to be returned directly from a `LayrzScaffoldShell` detail builder.

**Metadata**
Mirrors: None (new for layrz_ui)
Phase: M5 (Layout, navigation, feedback)
Domain: Layout
Primitive: hand-rolled (`Column` + `Flexible`/`Expanded` + `LayrzScrollbar` + `SingleChildScrollView`)
**Status: Shipped.**

---

## Overview

`LayrzDetailScaffold` is the recommended widget to return from the `builder` passed to `LayrzScaffoldController.open`:

```dart
onItemTap: (item) => controller.open(
  key: item.key,
  builder: (_) => LayrzDetailScaffold(
    title: Text(item.title),
    body: Text(item.description),
  ),
),
```

It gives detail content the same three-slot shape as `LayrzDialog` — a pinned header, a scrollable body, and an optional pinned actions row — so a detail pane and a dialog read as the same visual language across the design system.

### Design Principles

- **Three fixed slots**: `title` (required, pinned), `body` (required, scrollable), `actions` (optional, pinned).
- **Self-adapting layout**: the widget detects, on its own, whether it is being rendered inside a `LayrzScaffoldShell`'s bounded side-by-side pane or inside an unbounded `LayrzBottomSheet`, and lays its `body` out differently in each case — the caller never has to tell it which.
- **The body owns its own scrolling**: `body` is plain content (e.g. a `Column` of fields); `LayrzDetailScaffold` supplies the `Expanded`/`Flexible` bound and the `LayrzScrollbar` + `SingleChildScrollView` around it.

---

## API Structure

### Core Constructor

```dart
class LayrzDetailScaffold extends StatefulWidget {
  /// The pinned header shown above [body]. Always rendered, never scrolls.
  final Widget title;

  /// The scrollable content region, shown below [title] and above [actions].
  ///
  /// Given a bounded height (via Expanded or Flexible, depending on context)
  /// plus its own scroll view — pass plain content, no Expanded/Flexible needed.
  final Widget body;

  /// Optional pinned footer buttons, right-aligned below [body].
  ///
  /// When null or empty, no footer row is rendered at all.
  final List<LayrzButton>? actions;

  /// Creates a new [LayrzDetailScaffold].
  const LayrzDetailScaffold({
    super.key,
    required this.title,
    required this.body,
    this.actions,
  });
}
```

### Key Parameters

- **title** (Widget, required) — the pinned header shown above `body`. Always rendered — unlike `actions`, there is no way to omit it — and never scrolls with the rest of the content.
- **body** (Widget, required) — the scrollable content region. `LayrzDetailScaffold` bounds and scrolls this slot itself, so the caller passes plain content (e.g. a `Column` of form fields) with no `Expanded`/`Flexible` of its own.
- **actions** (`List<LayrzButton>?`, optional) — pinned footer buttons, right-aligned below `body`. Typed to `LayrzButton` specifically so only real buttons can be passed here, matching `LayrzDialog`'s own `actions` contract. Defaults to `null`, which renders no footer row at all — not even an empty one — so `body` reclaims that vertical space.

---

## Key Invariants

- **The body needs no `Expanded`/`Flexible` of its own.** `LayrzDetailScaffold` wraps its `body` slot in the bound (and the scroll view) itself — callers pass a plain `Column` of fields, not `Expanded(child: ...)`.
- **Layout adapts to context, not to a caller flag.** There is no parameter telling `LayrzDetailScaffold` whether it is inside a sheet or a side-by-side pane — it detects this itself via `LayrzBottomSheetScope.maybeOf(context)`:
  - **Outside a sheet** (no `LayrzBottomSheetScope` ancestor — the bounded desktop/folded pane): `body` is wrapped in an `Expanded` inside a `Column(mainAxisSize: MainAxisSize.max)`, so it fills all remaining height and `actions` pins to the **bottom** of the pane instead of floating up directly under a short body.
  - **Inside a `LayrzBottomSheet`** (a `LayrzBottomSheetScope` ancestor is found): `body` is wrapped in a `Flexible` inside a `Column(mainAxisSize: MainAxisSize.min)`, which shrink-wraps under the sheet's unbounded height instead of throwing a "RenderFlex ... unbounded height" error.
- **Detection works through arbitrary caller wrappers.** Because `LayrzBottomSheetScope.maybeOf` walks up the element tree, detection still works even when the caller wraps `LayrzDetailScaffold` in its own `StatefulWidget` (e.g. a form) — the scope is found regardless of how many levels down `LayrzDetailScaffold` actually sits.
- **No nested `SelectableRegion`.** `DetailPane` (the widget that renders whatever the detail builder returns) already wraps the builder's whole output in exactly one `SelectableRegion` — `LayrzDetailScaffold` does not introduce a second one, which would create overlapping selection regions over the same content.

---

## Reactivity

`title`, `body`, and `actions` are just part of the caller's own widget build — they update in place via the caller's own `setState`, with no controller reopen needed. A form `StatefulWidget` returned as the detail builder's content can freely reflect its own state in any of the three slots:

```dart
class _CategoryFormState extends State<CategoryForm> {
  final _nameController = TextEditingController();
  bool _isSaving = false;

  @override
  Widget build(BuildContext context) {
    return LayrzDetailScaffold(
      title: Text(_nameController.text.isEmpty ? 'New Category' : _nameController.text),
      body: Column(
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          LayrzTextInput(
            labelText: 'Name',
            value: _nameController.text,
            onChanged: (value) => setState(() => _nameController.text = value),
          ),
        ],
      ),
      actions: [
        LayrzButton.save(
          labelText: 'Save',
          isDisabled: _nameController.text.isEmpty || _isSaving,
          onTap: _save,
        ),
      ],
    );
  }

  Future<void> _save() async {
    setState(() => _isSaving = true);
    await widget.onSave(_nameController.text);
    if (mounted) setState(() => _isSaving = false);
  }
}
```

As `_nameController.text` and `_isSaving` change, the title reflects the typed name and the save button enables/disables — all through the form's own `setState`, with `LayrzScaffoldController.open` called only once to mount `CategoryForm` in the first place.

---

## Usage Examples

### Basic Detail Pane

```dart
onItemTap: (item) => controller.open(
  key: item.key,
  builder: (_) => LayrzDetailScaffold(
    title: Text(item.title, style: context.tokens.typography.headline),
    body: Text(item.description),
  ),
),
```

### With Pinned Actions

```dart
builder: (_) => LayrzDetailScaffold(
  title: Text(user.name),
  body: Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: [
      Text('Email: ${user.email}'),
      Text('Role: ${user.role}'),
    ],
  ),
  actions: [
    LayrzButton.edit(labelText: 'Edit', onTap: () => _edit(user)),
    LayrzButton.delete(labelText: 'Delete', onTap: () => _delete(user)),
  ],
),
```

### "Create New" Detail (No List Item)

```dart
LayrzButton.save(
  labelText: 'New Item',
  onTap: () => controller.open(
    // No `key:` — nothing in the list highlights, matching a creation flow
    // with no domain object yet to key against.
    builder: (_) => LayrzDetailScaffold(
      title: const Text('New Item'),
      body: _CreateItemForm(),
    ),
  ),
),
```

---

## Related

- [LayrzScaffoldShell](LayrzScaffoldShell) — the shell this widget is designed to be returned from
- [LayrzBottomSheet](LayrzBottomSheet) — see its `LayrzBottomSheetScope` section for the detection mechanism this widget relies on
- [LayrzDialog](LayrzDialog) — the three-slot layout this widget mirrors visually

---

**Last updated**: 2026-09-11
**Status**: Shipped
