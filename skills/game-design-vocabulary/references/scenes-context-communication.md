# Scenes, Context, and Communication

Use this reference to analyze how a game arranges rules over time and makes those rules understandable through presentation.

## Scene as an Analytical Unit

A scene is the smallest useful span of play with a distinct purpose or pressure pattern. It may be a room, wave, turn, dialogue exchange, shopping visit, chase phase, puzzle state, or short stretch inside a larger level.

This meaning is independent of a Godot scene file. A single `.tscn` can contain many analytical scenes, and one analytical scene can cross several loaded files.

Start a new scene in the analysis when one or more of these changes materially:

- Immediate player goal.
- Foreground action or rule.
- Set of relevant entities.
- Choice breadth.
- Time or resource pressure.
- Camera or information access.
- Failure consequence.
- Emotional or narrative function.

### Scene Card

- Entry state and prior knowledge:
- Immediate goal:
- Foreground actions and entities:
- Rule introduced, practiced, combined, or tested:
- Available strategic space:
- Pressure and recovery:
- Key communication cues:
- Likely player approaches:
- Exit conditions and persistent consequences:
- Purpose in the larger sequence:

## Scene Sequencing

A reliable learning sequence often:

1. Exposes a rule in relative safety.
2. Requires the player to use it in isolation.
3. Changes one condition.
4. Combines it with a known rule.
5. Lets the player choose when to exploit it.
6. Reframes its role, such as turning a former hazard into a tool.
7. Resolves or reflects on the developed relationship.

This is not a mandatory difficulty staircase. A scene can provide rest, expression, observation, humor, preparation, or aftermath. The sequence should serve the intended rhythm.

When combining entities, verify that players met each one separately or can safely learn the interaction in place. An unexplained combination is often experienced as a trap rather than a strategic situation.

## Context Builds Expectations

Rules are abstract state changes. Context gives them perceptible identity and helps the player predict them.

For every important entity or state, align:

- Shape and silhouette.
- Color and value contrast.
- Material and texture.
- Scale and spatial placement.
- Idle and transition motion.
- Sound identity and timing.
- Interface label and icon.
- Fictional or thematic role.

Consistency matters more than realism. If every brittle surface uses a fractured edge and dry crackle, a new surface with those traits inherits an expectation. Break the pattern only when confusion or surprise is intentional and recoverable.

### Expectation Check

- What behavior does the presentation suggest before interaction?
- Which prior game convention might the player import?
- Does the actual rule match that expectation?
- If not, what safe evidence teaches the exception?
- Will the same cue mean the same thing later?

## Visual Communication

### Silhouette and Hierarchy

- Distinguish entities with different rules at gameplay distance and in motion.
- Keep the player-controlled focus identifiable under crowds and effects.
- Use contrast to express current relevance, not merely visual importance.
- Test grayscale, common color-vision deficiencies, low resolution, and background overlap.

### Motion and Animation

- Anticipation communicates an action before its consequence.
- Follow-through communicates commitment and recovery.
- State transitions should show whether an input was accepted, blocked, or interrupted.
- Motion can identify behavior even when shape is obscured.
- Avoid decorative motion that resembles a danger or interaction cue.

### Composition and Camera

- Frame important choices when the player enters a scene.
- Use paths, lighting, motion, scale, and occlusion to guide attention before taking camera control away.
- Distinguish deliberate concealment from accidental invisibility.
- Check what the camera omits, especially threats, objectives, and escape routes.
- Treat camera distance and angle as information rules: they alter what can be known and planned.

### Interface

- Show persistent state that cannot be reliably inferred from the world.
- Place urgent information near the action it affects.
- Do not duplicate every world cue in permanent UI without a reason.
- Make units, caps, costs, ownership, and change direction explicit.
- Verify prompts against current input bindings and device.

## Audio Communication

Audio can identify events outside the camera, clarify timing, distinguish materials, show escalation, and shape emotional rhythm.

For each important sound, name its information job:

- Entity identity.
- Action start or commitment.
- Successful contact.
- Ineffective or blocked attempt.
- Resource threshold.
- Offscreen direction or distance.
- Scene transition or pressure change.
- Accumulating chain, score, or danger.

Silence is also a state change. A drop in ambience or music can focus attention, create relief, or warn of interruption.

Do not rely on audio alone for mandatory information. Provide visual and, where appropriate, haptic or textual equivalents. Caption meaningful non-speech sounds with direction and identity when the project supports captions.

## Communication Matrix

For every required state, record:

- What the player needs to know.
- When they need to know it.
- Primary world cue.
- Secondary cue through another sense or channel.
- UI fallback.
- Result if the cue is missed.
- How the player can recover or inspect it again.

Avoid adding channels that all fail under the same condition. A red glow, red icon, and red particle are not redundant for a player who cannot distinguish that color.

## Edge Cases

- Camera zoom or aspect ratio removes the intended framing.
- Effects, localization, subtitles, or split-screen UI cover a cue.
- Several entities emit the same sound simultaneously.
- Time scaling changes animation but not the rule window, or vice versa.
- A state changes offscreen and its introduction is missed.
- Procedural layouts reverse the intended visual path.
- Low graphics settings remove a gameplay-relevant effect.
- Controller vibration is unavailable or disabled.
- A color theme, high-contrast mode, or mod changes established visual motifs.

## Verification

### Unit and Integration Tests

- Assert scene entry and exit conditions and one-time introductions.
- Verify each rule transition emits the expected presentation event.
- Verify interrupted animations restore a truthful state.
- Test camera limits, UI anchors, captions, and prompts at supported resolutions and input devices.
- Test pause, slow motion, and frame drops around timing cues.

### Visual and Listening Tests

- Capture first-contact footage without debug labels.
- Freeze frames at anticipation, impact, and recovery and inspect readability.
- Run silhouette-only, grayscale, no-audio, audio-only, low-effects, and high-clutter passes.
- Watch from a novice's likely camera path, not a designer's ideal path.
- Ask players to predict behavior and identify state without using system vocabulary.

Communication succeeds when players can notice, interpret, and act on the rule in the time the design actually allows.
