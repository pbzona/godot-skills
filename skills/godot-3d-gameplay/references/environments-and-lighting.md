# Environments and Lighting

Treat environment, lights, materials, camera exposure, renderer, and target hardware as one system. Inspect all of them before changing the image.

## Renderer Checkpoint

Read the project's rendering method and exact Godot version first.

- **Forward+:** suitable for feature-rich desktop 3D, but advanced effects still need profiling.
- **Mobile:** prioritizes mobile-class Vulkan hardware and a lower rendering cost.
- **Compatibility:** favors broad OpenGL support and has a different feature envelope.

Do not switch rendering methods as a visual fix. A renderer change can alter shader support, environment features, material behavior, performance, and export compatibility across the project.

## Baseline Scene

A maintainable outdoor baseline can be organized as:

```text
WorldVisuals (Node3D)
|-- WorldEnvironment
|-- Sun (DirectionalLight3D)
|-- Reflection or GI nodes, only when selected deliberately
`-- LocalLights (Node3D)
```

Keep only one intended active `WorldEnvironment` for normal gameplay. A camera-specific environment is an explicit override, not a second global environment.

## Environment Tuning Order

1. Pick a background mode: clear color, custom color, sky, or canvas. Confirm a sky resource is actually assigned when using sky mode.
2. Establish ambient light or sky contribution so unlit faces remain readable without flattening all form.
3. Choose tonemapping and exposure while viewing representative bright and dark materials.
4. Aim the primary directional light. Its rotation matters; its position does not.
5. Enable and tune the primary shadow before adding fill lights.
6. Add fog only when it supports depth, mood, or view-distance masking. Confirm gameplay targets remain legible.
7. Add screen-space, glow, reflection, global illumination, or volumetric features one at a time and profile each one.
8. Save reusable `Environment` resources deliberately. Duplicate a shared resource before making a scene-local variant.

## Light Selection

- Use `DirectionalLight3D` for a sun or moon affecting a broad scene.
- Use `OmniLight3D` for local bulbs and radial sources. Keep range tight.
- Use `SpotLight3D` for cones such as flashlights or fixtures. Tune range and angle to the actual visible task.
- Use emissive materials for appearance, but verify whether the selected renderer and GI approach make them contribute light. Emission alone is not a guaranteed light source.
- Disable shadows on lights and geometry that do not produce a meaningful visual result.

Static, mixed, and dynamic lighting require different pipelines. If the project uses baked lightmaps, inspect bake assets and UV requirements before moving static geometry or changing lights. If it uses real-time GI, verify support and cost in the selected renderer and on target hardware.

## Material Readability

Lighting cannot rescue inconsistent material scale or values.

- Check albedo under neutral light before grading the whole scene.
- Use roughness to separate broad matte response from sharp reflections.
- Treat metallic as a material category, not a general shininess control.
- Reuse materials and shader configurations where practical.
- Avoid broad transparent surfaces and layered particles without measuring overdraw.
- Confirm normal maps use the expected import settings and tangent basis.

## Quality Tiers

Prefer explicit resources or settings profiles over scattered runtime toggles. This example switches between two fully authored environments; assign both in the Inspector.

```gdscript
extends WorldEnvironment

@export var economical_environment: Environment
@export var full_environment: Environment

func apply_visual_quality(use_full_quality: bool) -> void:
    assert(is_instance_valid(economical_environment))
    assert(is_instance_valid(full_environment))
    environment = (
        full_environment if use_full_quality else economical_environment
    )
```

The lower tier should be composed, not merely the higher tier with random features disabled. Preserve exposure and gameplay contrast between tiers.

## Performance Levers

Measure first, then consider:

- Fewer shadow-casting lights and shadowed objects.
- Smaller shadow ranges or maps where the loss is not visible.
- Baked lighting for static content.
- Simpler shaders, fewer texture samples, and reused materials.
- Reduced screen-space effects, volumetrics, particles, and transparency.
- Mesh LOD, visibility ranges, occlusion culling, and sensible scene partitioning.
- Lower 3D resolution scale while keeping UI at native clarity, when supported by the project's version and design.

Never infer a GPU bottleneck only from script timings. Compare rendered frame cost at different window or resolution scales and use the renderer profiler on target-class hardware.

## Visual Verification

- Inspect the same camera views with environment effects toggled individually.
- Verify no unintended second environment or camera override becomes active during scene transitions.
- Examine shadow edges, bias artifacts, contact, distance cutoff, and moving objects.
- Check fog against navigation markers, enemies, pickups, and UI colors.
- Test representative materials in direct light, ambient light, silhouette, and reflection.
- Compare quality tiers and rendering methods only when the project supports them.
- Test exported builds. Editor previews do not reproduce every device renderer or driver behavior.

## Common Mistakes

- Solving a dark scene by raising every light energy and exposure simultaneously.
- Using ambient light so strongly that forms lose direction and depth.
- Giving every local light dynamic shadows.
- Sharing one `Environment` resource, then unexpectedly changing every scene that references it.
- Using fog to hide clipping without checking gameplay visibility.
- Assuming a feature exists across all Godot 4.x renderers.
- Judging performance on a development desktop for a mobile or integrated-GPU target.
