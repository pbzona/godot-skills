# Original Critique Worksheet

Use this worksheet for a prototype, level, encounter, system, or complete game. It is designed to produce testable findings rather than a review score.

## Instructions

Run three passes when possible:

1. **Naive pass:** Play without debug tools or design notes. Record what is perceptible.
2. **Systems pass:** Repeat with controlled experiments, fixed seeds, debug views, or code inspection.
3. **Communication pass:** Repeat with one channel reduced, such as muted audio, grayscale output, hidden UI, alternate input, or reduced effects.

Do not draft solutions during the naive pass. Preserve uncertainty.

## A. Scope and Question

- Game and build identifier:
- Platform, device, input, display, and audio setup:
- Mode, level, character, loadout, difficulty, and seed:
- Length and number of sessions:
- Intended audience:
- Stated design goal:
- Question this critique must answer:
- Evidence available:
- Important unknowns:

## B. Evidence Log

Create one entry per meaningful event:

- Timestamp or state:
- Observation, player report, measurement, or code fact:
- Input attempted:
- State before and after:
- Feedback received:
- Immediate next behavior:
- Current inference:
- Confidence and alternate explanation:

Use neutral observations. Write `player opened the map three times in 20 seconds`, not `player was hopelessly confused`.

## C. Player Action Inventory

For each action:

- Intent-level name:
- Inputs and accessibility alternatives:
- Preconditions:
- Target entities:
- Cost and commitment:
- State transition:
- Success feedback:
- Invalid or blocked feedback:
- Frequency used:
- Relationships with other actions:
- Learning evidence:

Questions:

- Which actions dominate?
- Which are never attempted or quickly abandoned?
- Which actions overlap without meaningful differences?
- Which required action is introduced too late or only through text?
- Does the physical input support or fight the intended action rhythm?

## D. Entity and Rule Inventory

For each important entity:

- Player-facing identity:
- Relevant states and properties:
- Actions accepted or performed:
- Relationships:
- Creation and removal:
- Persistence and ownership:
- Expected behavior from presentation:
- Actual behavior:

For each important rule:

- Preconditions and trigger:
- Transition and consequence:
- Priority and exceptions:
- Timing and random elements:
- Feedback:
- Evidence confirming the rule:

Questions:

- Which entity suggests the wrong expectation?
- Which exception lacks prior evidence?
- Which rules reinforce each other?
- Which rule appears once and never develops?
- Can a bug, race, or random result explain the observed behavior instead?

## E. Decision Map

Choose three to five important decisions:

- Player goal at the moment:
- Available alternatives:
- Information available before choosing:
- Gain, cost, risk, and opportunity cost of each:
- Reversibility and time horizon:
- Consequence actually observed:
- Why more than one option is viable, if it is:
- What preference, strategy, or judgment the decision can express:

Flag decisions that are decorative, solved, blind, overloaded, or falsely presented as permanent.

## F. Scene Strip

Segment the play session. For each scene:

- Entry state:
- Immediate purpose:
- Foreground actions, entities, and rules:
- What is introduced, practiced, varied, combined, tested, or resolved:
- Choice breadth:
- Pressure:
- Information and novelty:
- Failure cost:
- Recovery or reflection:
- Exit condition:

Then answer:

- Does the order match prerequisite knowledge?
- Where does the experience repeat without development?
- Where do several new demands stack?
- Which scene has no clear function?
- Which transition changes pressure without communicating it?

## G. Context and Audiovisual Communication

For every required state or event:

- Information the player needs:
- Deadline for using it:
- Visual world cue:
- Motion or animation cue:
- Camera and composition support:
- UI or text cue:
- Audio or music cue:
- Redundant accessible cue:
- Consequence of missing it:

Run these checks:

- Silhouette at gameplay distance.
- Grayscale and color-vision simulation.
- Audio muted and audio-only where meaningful.
- High UI scale and localization expansion.
- Minimum effects and crowded effects.
- Alternate aspect ratio, split screen, and camera extremes.
- Keyboard, controller, touch, and remapped bindings as supported.

## H. Resistance and Pacing

For each major player intent:

- How the game pushes back:
- Skill or judgment tested:
- Information learned from the response:
- Adaptation available:
- Retry and persistence cost:

Across the scene strip, mark low, medium, or high:

- Pressure.
- Choice breadth.
- Novelty.
- Information load.
- Consequence severity.
- Execution or planning demand.
- Recovery.
- Narrative intensity.

Identify flat stretches, invisible spikes, exhaustion plateaus, empty recovery, and restart tax.

## I. Narrative and Meaning

- Authored events and claims:
- Important events produced by rules:
- Likely player interpretations:
- Actions most rewarded:
- Entities protected, exploited, ignored, or centered:
- Values expressed through repeated play:
- Agreement or conflict between authored and systemic meaning:
- Meaningful ambiguity worth preserving:
- Story information hidden behind optional or inaccessible content:

Ask the player for a factual retelling, then an interpretation. Keep the two responses separate.

## J. Accessibility and Boundary Conditions

Test or account for:

- Limited vision, hearing, color perception, motor precision, reach, or endurance.
- Cognitive load, memory burden, reading level, and language.
- Photosensitivity, motion sensitivity, camera shake, and field of view.
- Pause, slow mode, assists, remapping, hold/toggle, and automation.
- Low and high frame rate, latency, disconnect, and device change.
- Save/load, restart, scene transition, and repeated event delivery.
- Novice, expert, speedrun, completionist, and unintended sequence behavior.
- Solo, co-op, late join, spectator, and host authority where applicable.

Record whether an assist changes execution burden, information, consequence, or the core decision. This makes tradeoffs discussable without treating one mode as the only authentic experience.

## K. Findings

Write one card per finding:

- Title:
- Severity: blocking, high, medium, or low.
- Confidence: confirmed, strong, tentative, or unknown.
- Design goal affected:
- Evidence:
- Causal explanation:
- Players or contexts affected:
- Smallest proposed experiment:
- Variable changed:
- Variables held constant:
- Expected supporting evidence:
- Evidence that would reject the proposal:
- Unit or integration tests:
- Visual or playtest checks:
- New risk introduced:

Use this sentence shape:

`Because <specific rule or communication>, players <observable behavior>, which <supports or conflicts with goal>. Test <small change> and measure <expected evidence>.`

## L. Prioritization

Order findings by:

- Impact on the stated goal.
- Number and importance of affected situations.
- Confidence in causal evidence.
- Cost and reversibility of the experiment.
- Risk of invalidating established learning or content.

Do not prioritize cosmetic symptoms above the rule or information problem that causes them.

## M. Verification Plan

- Baseline build and captured evidence:
- One variable to change first:
- Deterministic fixture or seed:
- Participants and relevant experience:
- Instrumentation events:
- Unit and boundary tests:
- Visual and accessibility passes:
- Success threshold:
- Failure threshold:
- Rollback condition:
- Follow-up question:

## Critique Completion Check

- Claims distinguish observed, reported, inferred, and measured evidence.
- Every high-severity finding includes a causal chain and reproducible case.
- Every recommendation is an experiment, not a taste claim.
- Actions, entities, rules, scenes, context, resistance, pacing, audiovisual communication, and narrative were considered where relevant.
- Unknown intent and missing evidence remain explicit.
- The critique explains what should remain unchanged as well as what should be tested.
