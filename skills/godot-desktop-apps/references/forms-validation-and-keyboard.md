# Forms, Validation, and Keyboard

Forms should preserve what the user typed, explain what must change, and remain completely operable without a pointer.

## Validation Layers

Use distinct layers where relevant:

1. **Presence:** required versus optional.
2. **Syntax:** can the text be parsed as the intended type?
3. **Range:** is the parsed value within accepted limits?
4. **Relationship:** does it agree with other fields?
5. **External rule:** does a path exist, is a name unique, or is a service reachable?

Run cheap deterministic checks locally. Run file, database, or network checks asynchronously or at submit when appropriate. Avoid claiming a form is valid before external checks finish.

## Typed Numeric Validator

Return a structured result instead of using a magic value such as zero for failure.

```gdscript
class_name IntervalValidator
extends RefCounted

class Result:
    var is_valid: bool
    var value: float
    var message: String

    func _init(valid: bool, parsed_value: float, error_message: String) -> void:
        is_valid = valid
        value = parsed_value
        message = error_message

static func validate_minutes(raw_text: String) -> Result:
    var normalized: String = raw_text.strip_edges()
    if normalized.is_empty():
        return Result.new(false, 0.0, "Enter a duration.")
    if not normalized.is_valid_float():
        return Result.new(false, 0.0, "Enter a number of minutes.")

    var minutes: float = normalized.to_float()
    if minutes < 0.25 or minutes > 1440.0:
        return Result.new(false, 0.0, "Use a value from 0.25 to 1440.")
    return Result.new(true, minutes, "")
```

Locale requirements may change valid decimal syntax. Decide whether the file/data format uses invariant numeric syntax while the displayed form uses locale-aware formatting, and test both directions.

## Validation Timing

- On submit: always validate the complete form.
- On focus exit: useful for a finished field, but do not erase incomplete input.
- On text change: useful for enabling actions or live preview, but avoid aggressive errors before the user has had a chance to type.
- On external response: show pending state and ignore stale responses from earlier input.

Do not rewrite field text merely to show normalization while the user is editing. Normalize after accepted submission or through a deliberate formatting action.

## Error Presentation

- Keep the label and entered value visible.
- Place concise corrective text beside or below the field.
- Pair the message with an invalid visual state that does not rely only on color.
- At failed submit, move focus to the first invalid field.
- For a form-level failure, retain field errors and add a summary when helpful.
- Clear an error only when the condition has actually changed.
- Do not use a transient tooltip as the only error channel.

## Text Input Integrity

`LineEdit` and `TextEdit` provide selection, clipboard, undo/redo, bidirectional text, and input method support. Preserve it.

- Use `max_length` only for a real storage/domain limit.
- Use secret mode for display privacy, not as secure storage.
- Choose a placeholder as an example or hint, never as the only label.
- Validate pasted content as well as typed content.
- Treat empty text, a sign, a decimal separator, and partial exponent as possible intermediate states when numeric editing allows them.
- Avoid rebuilding text through a regular expression on every change unless the product explicitly requires a restricted identifier.

## Focus Order

Build the scene tree in reading order when possible; default focus traversal becomes more predictable.

Set explicit `focus_neighbor_*`, `focus_next`, or `focus_previous` paths when:

- The visual order differs from scene-tree order.
- A multi-column form has ambiguous directional movement.
- Focus should wrap inside a toolbar or modal.
- A custom composite has one intentional entry and exit.

When a focused control becomes hidden or disabled, move focus to the nearest sensible action before changing it.

## Enter and Escape

- Connect `LineEdit.text_submitted` for field or form submission.
- Do not let Enter trigger both the field and a global handler.
- Multiline editors normally keep Enter for new lines; use an explicit shortcut for submission.
- Let popups and editing controls consume Escape before the application shell closes a larger screen.
- A dialog's default and cancel actions must be visually identifiable and safe.

## Shortcuts and Commands

Model application commands independently from one button instance. A menu item, toolbar button, and keyboard shortcut can invoke the same command.

- Use standard platform conventions for New, Open, Save, Save As, Find, Undo, Redo, and Quit where applicable.
- Keep a visible menu/button route for essential actions.
- Disable commands when unavailable and explain why when confusion is likely.
- Do not override copy/paste/select-all while a text control is editing.
- Test auto-repeat for actions such as increment/decrement.
- Display platform-appropriate modifier names.

## Keyboard-Only Test Script

1. Launch and identify initial focus without clicking.
2. Traverse forward and backward through the whole form.
3. Edit, select, copy, paste, undo, and redo text.
4. Operate choices, checkboxes, sliders, tabs, trees, and lists.
5. Submit invalid values and confirm focus reaches the first error.
6. Correct values and submit through the keyboard.
7. Open and close every dialog and popup.
8. Trigger each documented shortcut.
9. Confirm focus returns to a useful control after each operation.
10. Repeat under each theme so focus remains visible.

## Common Failures

- Button disabled with no explanation while the user is still typing.
- Parse before presence/syntax checks, turning malformed input into a misleading value.
- Validation mutates the model even when another field is invalid.
- Tab order follows accidental scene insertion rather than reading order.
- A custom list consumes arrow keys with no route out.
- A global shortcut fires while a text field needs the same keystroke.
- Dialog closure drops focus onto a hidden or freed node.
