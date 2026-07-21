# Controllers and Cameras

Use this reference after confirming the exact Godot 4.x version, existing Input Map, scene ownership, and controller conventions.

## Recommended Scene Boundaries

One practical third-person split is:

```text
Player (CharacterBody3D)
|-- CollisionShape3D
|-- VisualRoot (Node3D)
|   `-- model and animation nodes
|-- GroundProbe or interaction nodes, only when required
`-- CameraTarget (Marker3D)

CameraRig (Node3D)
`-- PitchPivot (Node3D)
    `-- SpringArm3D
        `-- Camera3D
```

The player scene owns movement and collision. `VisualRoot` may rotate or animate without changing the collider. An independent camera rig follows `CameraTarget`; it does not inherit every body rotation or animation.

Keep the rig inside the player scene only if its lifecycle and reuse are inseparable from that player. Otherwise, let the level or gameplay composition scene own it and assign the target explicitly.

## Grounded Controller Decisions

Decide these before adding code:

- **Reference frame:** world-relative, character-relative, or camera-relative.
- **Response:** instant velocity, accelerated movement, or a state-specific curve.
- **Air policy:** full, reduced, or no steering; preserve or cap momentum.
- **Jump policy:** just-pressed versus held, variable height, coyote window, input buffer, and multi-jump count.
- **Slope policy:** maximum floor angle, constant speed, stopping behavior, and snap distance.
- **Platform policy:** which layers carry the body and which velocity is retained on exit.
- **Facing policy:** face movement, aim, lock-on target, or animation root motion.

Keep these policies visible through exported values or dedicated state data. Avoid unexplained constants inside the physics loop.

### Jump Buffer Pattern

This small addition accepts a jump shortly before landing. It assumes the controller already calls `_consume_jump()` before `move_and_slide()`.

```gdscript
@export_range(0.0, 0.5, 0.01) var jump_buffer_seconds: float = 0.12
var jump_buffer_left: float = 0.0

func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed(&"jump"):
        jump_buffer_left = jump_buffer_seconds

func _tick_jump_buffer(delta: float) -> void:
    jump_buffer_left = maxf(0.0, jump_buffer_left - delta)

func _consume_jump() -> void:
    if is_on_floor() and jump_buffer_left > 0.0:
        velocity.y = jump_velocity
        jump_buffer_left = 0.0
```

Call `_tick_jump_buffer(delta)` once per physics tick. If UI or an input router owns gameplay events, place the event handling there and pass a command to the controller instead.

## Camera Rig With Collision

Attach this to `CameraRig`, assign all exported nodes, and make `Camera3D` a direct child of `SpringArm3D`. The spring arm should collide with level geometry but not the player.

```gdscript
extends Node3D

@export var target: Node3D
@export var pitch_pivot: Node3D
@export var spring_arm: SpringArm3D
@export var player_body: PhysicsBody3D
@export_range(0.0005, 0.02, 0.0005) var look_sensitivity: float = 0.0025
@export_range(-89.0, 0.0, 1.0) var min_pitch_degrees: float = -65.0
@export_range(0.0, 89.0, 1.0) var max_pitch_degrees: float = 55.0
@export_range(0.1, 40.0, 0.1) var follow_sharpness: float = 14.0
@export var target_height: float = 1.4

var _pitch: float = 0.0

func _ready() -> void:
    assert(is_instance_valid(target))
    assert(is_instance_valid(pitch_pivot))
    assert(is_instance_valid(spring_arm))
    assert(is_instance_valid(player_body))
    _pitch = pitch_pivot.rotation.x
    spring_arm.add_excluded_object(player_body.get_rid())
    Input.mouse_mode = Input.MOUSE_MODE_CAPTURED

func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed(&"ui_cancel"):
        Input.mouse_mode = (
            Input.MOUSE_MODE_VISIBLE
            if Input.mouse_mode == Input.MOUSE_MODE_CAPTURED
            else Input.MOUSE_MODE_CAPTURED
        )
        get_viewport().set_input_as_handled()
        return

    var mouse_motion: InputEventMouseMotion = event as InputEventMouseMotion
    if mouse_motion == null or Input.mouse_mode != Input.MOUSE_MODE_CAPTURED:
        return

    rotate_y(-mouse_motion.relative.x * look_sensitivity)
    _pitch = clampf(
        _pitch - mouse_motion.relative.y * look_sensitivity,
        deg_to_rad(min_pitch_degrees),
        deg_to_rad(max_pitch_degrees)
    )
    pitch_pivot.rotation.x = _pitch

func _process(delta: float) -> void:
    var wanted_position: Vector3 = target.global_position + Vector3.UP * target_height
    var blend: float = 1.0 - exp(-follow_sharpness * delta)
    global_position = global_position.lerp(wanted_position, blend)
```

Use project actions for gamepad or touch look. Do not synthesize mouse events for every device. If the game pauses or opens a menu, coordinate mouse mode through the existing state or input service instead of letting multiple scenes fight over it.

## Camera Tuning Order

1. Set the subject target near chest or shoulder height.
2. Choose spring length and field of view for gameplay readability, not only composition.
3. Set yaw behavior, pitch range, inversion options, and device sensitivity.
4. Configure the spring collision mask and exclude the player RID.
5. Add a shape to the spring arm if a ray allows near-plane clipping around corners.
6. Tune margin and camera near plane together.
7. Add follow smoothing. Use frame-rate-independent interpolation, as in the example.
8. Add aim offsets, shoulder swap, lock-on, shake, or transitions as separate layers.

For camera shake, apply a temporary offset below the main yaw/pitch pivots. Never add random values permanently to the rig's base transform. Keep trauma decay and noise sampling frame-rate independent, and provide a reduced-motion scale.

## Controller and Camera Failure Modes

- The player drifts faster diagonally: the input or combined direction was not length-limited.
- Forward changes with camera pitch: vertical components were not removed before normalization.
- The body loses the floor downhill: inspect floor snap, upward velocity, slope settings, and collider seams.
- The camera jumps through walls: confirm the camera is a direct spring-arm child, the mask includes level geometry, and the player is excluded.
- The camera jitters while following physics: compare `_process`, `_physics_process`, interpolation settings, and whether both the player and rig write the same transform.
- The model snaps at zero input: guard facing updates until the horizontal direction has meaningful length.
- A moving platform is inconsistent: inspect its body type, movement callback, collision layer, and the character's platform layer settings.

## Focused Verification

Create a small test course containing a flat floor, shallow and steep ramps, two stair sizes, a low ceiling, a narrow doorway, an inside corner, an outside corner, a moving platform, and camera-blocking columns. Verify with both keyboard and gamepad if both are supported.

Record concrete tuning values and test conditions. "Feels better" is not enough to reproduce or review a controller change.
