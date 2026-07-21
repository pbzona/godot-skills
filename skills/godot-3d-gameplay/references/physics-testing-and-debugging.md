# Physics Testing and Debugging

Debug 3D gameplay from geometry and project settings outward. A controller cannot compensate reliably for missing collision, inconsistent scale, or an incorrect layer matrix.

## Collision Audit

For each relevant object, record:

- Physics body type and ownership.
- Collision layer and mask by named project layer, not only by bit number.
- Shape type, dimensions, local transform, and whether the resource is shared.
- World scale and any non-uniform scale in its parent chain.
- Whether the visible mesh and collision shape agree at feet, walls, and ceilings.
- Whether imported static meshes have intentionally authored or generated collision.

Use primitive or simplified convex shapes for active bodies whenever possible. Concave trimesh collision is generally appropriate for static level geometry, not moving characters or dynamic props.

## Unit and Transform Audit

Godot 3D conventionally treats one world unit as one meter. Confirm imported asset scale instead of assuming it.

- Keep reusable scene roots at identity unless the project has a documented alternative.
- Apply or normalize transforms in the asset pipeline before tuning physics against scaled geometry.
- Avoid non-uniform scale on physics shapes.
- Place the character origin and collider so the contact point at the feet is intentional.
- Check camera near plane, movement speed, gravity, step dimensions, and light ranges against the same world scale.

## Build a Deterministic Test Course

Use a dedicated scene or an existing test level. Include:

- Long flat floor for acceleration and stopping measurements.
- Slopes just below and above `floor_max_angle`.
- Convex and concave corners.
- Small and large ledges.
- Low ceilings and narrow openings.
- Seams between separate static colliders.
- A translating and, if supported, rotating platform.
- Camera blockers at several distances.
- A respawn volume below the course.

Keep the test geometry simple enough that a collision issue is visually obvious. Reproduce a bug there before changing a production level when feasible.

## Runtime Diagnostics

Use editor debug collision visualization and the remote scene tree first. For a temporary focused diagnosis, log slide contacts after movement:

```gdscript
@export var log_slide_contacts: bool = false

func _log_contacts() -> void:
    if not log_slide_contacts:
        return

    for index in get_slide_collision_count():
        var collision: KinematicCollision3D = get_slide_collision(index)
        var collider: Object = collision.get_collider()
        print(
            "contact=", collider,
            " normal=", collision.get_normal(),
            " travel=", collision.get_travel()
        )
```

Call this immediately after `move_and_slide()` and remove or disable it after diagnosis. Do not leave per-tick logging enabled in normal play or performance captures.

Useful observations include:

- `is_on_floor()`, `is_on_wall()`, and `is_on_ceiling()` after the move.
- Requested `velocity` versus `get_real_velocity()` on slopes.
- Floor normal and angle only while floor contact is valid.
- Slide collision count and collider identity.
- Platform velocity and the character's platform layer settings.

## Symptom-Driven Checks

### Falls Through Geometry

- Confirm both bodies have shapes and compatible layer/mask pairs.
- Confirm the level body is in the active scene and not disabled.
- Check tunneling caused by extreme speed or scale.
- Inspect generated collision rather than trusting the mesh preview.

### Jitters on Floors or Seams

- Check overlapping colliders and tiny gaps.
- Remove non-uniform scale.
- Compare shape margin and world scale.
- Verify only one system writes the body transform.
- Inspect floor snap and whether an animation moves the physics root.

### Cannot Jump Reliably

- Confirm jump uses a just-pressed event unless repeated jumping is intended.
- Remember floor state comes from the previous slide result.
- Inspect floor angle classification and `up_direction`.
- Add coyote time or buffering as a deliberate feel feature, not as a mask for broken collision.

### Sticks to Walls or Climbs Them

- Inspect `floor_block_on_wall`, floor angle, and the collider profile.
- Confirm input direction has no vertical component.
- Check whether floor snap reaches nearby wall geometry at the current scale.

### Moving Platform Is Unstable

- Prefer a body type intended for animated movement.
- Move it in the correct callback for the project's interpolation setup.
- Confirm platform layers and leave behavior.
- Check that both animation and script are not moving it concurrently.

## Verification Matrix

Test combinations that can expose hidden coupling:

- Keyboard and gamepad.
- 30, 60, and high render frame rates where supported.
- Default and changed physics tick rates only if the project exposes that setting.
- Fresh scene load, reload, pause/resume, and scene transition.
- Debug and release export when behavior depends on timing.
- Representative target hardware.

Record exact scene, input sequence, settings, expected result, and actual result for regressions. Restore temporary debug settings after testing.

## Command-Line Parse Check

When the project and editor support it, a useful non-visual gate is:

```text
<godot> --headless --path <project-root> --editor --quit
```

This can catch parse, load, and import failures. It cannot prove camera composition, collider feel, lighting quality, renderer support, or device performance.
