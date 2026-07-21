# Themes and Persistence

Desktop polish depends on readable scaling and predictable platform behavior as much as palette. Persistence must survive malformed files, upgrades, and write failures without silently losing user data.

## Desktop Window and Scale

For a non-game application, inspect whether disabled stretch mode is already intentional. A common strategy is:

- Design at the smallest supported useful window.
- Set a minimum window size at runtime or in the established project configuration.
- Let containers reflow and scroll above that minimum.
- Keep high-DPI support enabled where the target and project require it.
- Offer an application UI scale using the root window's content scale factor when supported by the exact Godot release.
- Persist the user's scale and verify it before restoring window geometry.

Do not use `Control.scale` on the whole app as a substitute for a content-scale strategy.

## Theme System

Apply one coherent theme at the application shell. Use type variations for semantic roles:

- Primary and destructive actions.
- Toolbar and icon buttons.
- Section headings and muted text.
- Validation warning and error messages.
- Compact controls for dense data views.

Define keyboard focus separately from hover. Check controls that desktop apps commonly need but game menus may not: `LineEdit`, `TextEdit`, `Tree`, `ItemList`, `TabBar`, `OptionButton`, menus, splitters, scrollbars, tooltips, and dialogs.

## Theme Preference

Support only modes the product can verify, commonly `system`, `light`, and `dark`.

- Resolve `system` through APIs available on the exact Godot/platform version.
- Provide a manual override when system detection is unavailable or wrong.
- Keep authored `Theme` resources for each mode rather than mutating dozens of overrides at runtime.
- Preserve focus and form state when switching.
- Verify icons that assume a light or dark background.
- Consider increased contrast and reduced transparency separately from dark mode.

## Settings With ConfigFile

`ConfigFile` is suitable for small application-owned settings containing Godot Variant values. Version the schema and validate every loaded value.

```gdscript
class_name SettingsStore
extends RefCounted

const SETTINGS_PATH = "user://settings.cfg"
const SCHEMA_VERSION = 1
const VALID_THEME_MODES = [&"system", &"light", &"dark"]

func load_settings() -> Dictionary:
    var defaults: Dictionary = {
        "theme_mode": &"system",
        "ui_scale": 1.0,
        "restore_last_workspace": true,
    }
    var config := ConfigFile.new()
    var status: Error = config.load(SETTINGS_PATH)

    if status == ERR_FILE_NOT_FOUND:
        return defaults
    if status != OK:
        push_warning("Could not read settings: %s" % error_string(status))
        return defaults

    var version_value: Variant = config.get_value("meta", "version", 0)
    if not version_value is int or int(version_value) != SCHEMA_VERSION:
        push_warning("Settings schema is unsupported")
        return defaults

    var theme_value: Variant = config.get_value(
        "interface", "theme_mode", &"system"
    )
    var theme_mode: StringName = &"system"
    if theme_value is String or theme_value is StringName:
        theme_mode = StringName(theme_value)
    if theme_mode not in VALID_THEME_MODES:
        theme_mode = &"system"

    var scale_value: Variant = config.get_value("interface", "ui_scale", 1.0)
    var ui_scale: float = 1.0
    if typeof(scale_value) == TYPE_INT or typeof(scale_value) == TYPE_FLOAT:
        var parsed_scale: float = float(scale_value)
        if is_finite(parsed_scale):
            ui_scale = clampf(parsed_scale, 0.75, 2.0)

    var restore_value: Variant = config.get_value(
        "startup", "restore_last_workspace", true
    )
    var restore_last_workspace: bool = true
    if restore_value is bool:
        restore_last_workspace = restore_value

    return {
        "theme_mode": theme_mode,
        "ui_scale": ui_scale,
        "restore_last_workspace": restore_last_workspace,
    }

func save_settings(settings: Dictionary) -> Error:
    var config := ConfigFile.new()
    config.set_value("meta", "version", SCHEMA_VERSION)
    config.set_value("interface", "theme_mode", settings["theme_mode"])
    config.set_value("interface", "ui_scale", settings["ui_scale"])
    config.set_value(
        "startup",
        "restore_last_workspace",
        settings["restore_last_workspace"]
    )
    return config.save(SETTINGS_PATH)
```

For each older shipped schema, migrate intentionally before returning data. If a future schema is unsupported, preserve the file and avoid overwriting it automatically.

## Choose a Persistence Format

- `ConfigFile`: application preferences and small typed key/value state.
- JSON: interoperable text and exchange formats, with explicit type reconstruction and schema validation.
- Custom `Resource`: Godot-native structured data controlled by the application; consider compatibility and security before loading untrusted resources.
- `FileAccess`: custom text or binary documents where the app owns parsing and versioning.
- Database/add-on: large queryable datasets only when project requirements justify the dependency.

Do not use scene files as an accidental user-document format unless the application deliberately edits Godot scenes and understands their compatibility/security implications.

## Paths

- Use `user://` for application-owned settings, caches, session recovery, and internal state.
- Use a user-selected path for documents the user expects to name, move, back up, or open elsewhere.
- Never write runtime data to `res://` in an exported app.
- Display friendly native paths to users; do not expose an opaque internal path when they chose a document location.
- Use native or Godot file dialogs according to the exact version and platform behavior required.
- Validate restored paths because drives, mounts, permissions, and files change between launches.

## Safe Writes

For important user documents:

1. Serialize and validate data before replacing the current file.
2. Write to a temporary file in the same destination/filesystem.
3. Flush/close and verify the write result.
4. Replace or rename using APIs supported by the target platforms.
5. Retain a backup or recovery file when data loss would be costly.
6. Report failure and keep the document marked dirty.

`ConfigFile.save()` may be adequate for replaceable preferences. Important documents deserve an atomic/recovery strategy and failure injection tests.

## Save Timing

- Save explicit documents on Save/Save As and before a confirmed close.
- Debounce frequent preference changes rather than writing on every slider tick.
- Save critical session recovery at safe checkpoints.
- Avoid blocking the UI with large synchronous writes.
- Keep a dirty flag until the exact write succeeds.
- Resolve concurrent edits or external file changes before overwrite.

## Security

- Treat loaded files as untrusted input: cap sizes, validate structure, reject unsupported versions, and avoid unsafe object deserialization.
- Do not store credentials or private keys as plain settings.
- Redact private paths and content from logs where appropriate.
- Use platform credential storage or an audited integration when secrets must persist.

## Persistence Verification

- Missing file returns defaults without an alarming error.
- Malformed file is preserved and produces a recoverable warning.
- Every shipped old schema migrates to the current model.
- Future schema does not get silently overwritten.
- Boundary and unexpected values are clamped or rejected deliberately.
- Save failure leaves state dirty and tells the user.
- Relaunch reproduces settings and documents exactly.
- Upgrade preserves user data and window/UI preferences.
- Exported builds resolve `user://` and user-selected paths correctly on each target OS.
