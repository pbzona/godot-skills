# Application Architecture

Use Godot scenes for visual composition and lifecycle, signals for boundaries, and plain typed objects for rules that do not need the scene tree.

## Start With Responsibilities

Before adding classes, list:

- What state must survive view changes?
- What state is only an in-progress form or selection?
- Which operations can fail or take time?
- Which features need independent testing or reuse?
- Which services truly need application lifetime?
- Which data belongs to application settings versus user documents?

Split at observed responsibilities, not at every noun.

## Practical Package Shape

Adapt to the repository's established layout:

```text
app/
|-- app_shell.tscn
|-- app_shell.gd
features/
`-- profiles/
    |-- profile_view.tscn
    |-- profile_view.gd
    |-- profile_model.gd
    `-- profile_store.gd
assets/
`-- app_theme.tres
```

The shell owns global navigation and dialogs. The feature owns its controls and transient interaction. The model owns rules. The store owns serialization and paths.

This is a direction, not a mandatory folder rewrite. Preserve a coherent existing convention.

## Typed Domain Object

This object has no node paths and can be tested without loading a scene.

```gdscript
class_name DocumentDraft
extends RefCounted

signal changed

var title: String = ""
var include_summary: bool = true

func rename(new_title: String) -> void:
    var normalized: String = new_title.strip_edges()
    if title == normalized:
        return
    title = normalized
    changed.emit()

func validate() -> PackedStringArray:
    var errors := PackedStringArray()
    if title.is_empty():
        errors.append("A title is required.")
    if title.length() > 80:
        errors.append("The title must be 80 characters or fewer.")
    return errors
```

The view can display these errors, but the rule remains independent from `LineEdit`, labels, and theme choices.

## View Boundary

A feature view should expose intent rather than storage details:

```gdscript
extends Control

signal submit_requested
signal cancel_requested

@onready var title_edit: LineEdit = %TitleEdit

func present(draft: DocumentDraft) -> void:
    title_edit.text = draft.title

func _on_submit_button_pressed() -> void:
    submit_requested.emit()

func _on_cancel_button_pressed() -> void:
    cancel_requested.emit()
```

A coordinator reads the form, updates the draft, validates it, calls persistence, and tells the view whether the operation succeeded. For a tiny feature, that coordinator may remain in the view script; retain the conceptual boundary even if it is not a separate file.

## Signals and Dependencies

- Emit signals upward for user intent and completed domain events.
- Call explicit methods downward to present data or request a contained operation.
- Pass dependencies by constructor-like setup, exported assignment, or a narrow application service.
- Avoid reaching across unrelated scene branches with long absolute paths.
- Avoid using groups as an untyped global service locator.
- Disconnect or rely on object-lifetime disconnection appropriately when replacing views.

Use autoloads for concerns such as app-wide settings, command routing, or a shared document session only when global lifetime is intrinsic. A feature-local store does not become clearer merely because it is globally accessible.

## Navigation and Dialogs

The shell should own feature transitions so child views do not hard-code each other's scene paths.

- Preserve unsaved-change checks before replacing a feature.
- Keep one owner for modal stacking and escape behavior.
- Store the control that opened a dialog and restore focus after closing.
- Keep dialogs alive only as long as needed unless preserving their state is intentional.
- Separate confirmation from the destructive operation so tests can invoke the operation directly.

## Long-Running Work

For imports, exports, indexing, or network operations:

- Represent idle, running, succeeded, failed, and canceled states explicitly.
- Disable only commands that conflict; do not freeze unrelated navigation without reason.
- Show progress when measurable and an indeterminate state otherwise.
- Keep cancellation cooperative and verify partial-output cleanup.
- Marshal results back to the main thread before changing scene nodes.
- Handle the view closing while work is still active.

Do not introduce threads before proving the operation blocks interaction. Godot object and scene-tree access has thread-safety constraints; inspect the exact API before moving work.

## Error Model

Classify errors so the UI can respond appropriately:

- Validation: user can correct a field.
- Conflict: external data changed or a destination already exists.
- Permission/path: user can choose another location or change access.
- Corruption/version: app can preserve the file, offer recovery, or explain incompatibility.
- Internal/unexpected: log technical detail and show a safe user message.

Never reduce every failure to a boolean when recovery differs by cause.

## Testing Boundaries

- Test domain validation with plain objects.
- Test persistence against temporary or isolated paths where the project harness permits it.
- Test views with representative state and signals.
- Test the integrated shell for navigation, dialogs, focus restoration, and lifecycle.
- Test exported applications for native file/path and window behavior.

Small boundaries are valuable when they make failure and state observable, not merely when they increase file count.
