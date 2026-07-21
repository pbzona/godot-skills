# Resistance, Pacing, and Narrative

Use this reference to explain how a game answers player intent over time and what meaning emerges from that exchange.

## Resistance

Resistance is any system response that complicates, redirects, delays, prices, or denies an intended action. It is broader than difficulty. A locked route, a suspicious ally, limited information, recoil, a waiting period, or an irreversible promise can all create resistance.

Analyze resistance by source:

- **Spatial:** Distance, terrain, occlusion, positioning, or route constraints.
- **Temporal:** Deadlines, rhythms, cooldowns, commitment, or waiting.
- **Resource:** Scarcity, capacity, conversion loss, or opportunity cost.
- **Execution:** Precision, coordination, timing, or sustained control.
- **Information:** Hidden state, uncertainty, incomplete forecasts, or attention limits.
- **Rule relationship:** Counters, prerequisites, incompatibilities, or side effects.
- **Social:** Negotiation, trust, competition, shared authority, or communication burden.
- **Consequence:** Loss, persistence, reputation, world change, or foreclosed options.

For each source, ask whether it produces the intended thought or feeling. A narrow jump may test motor timing when the scene was meant to test route planning. Increasing resistance in the wrong dimension changes the experience rather than improving it.

### Resistance Trace

- Player intent:
- Available actions:
- First system response:
- Information conveyed by that response:
- Player adaptation invited:
- Cost of trying again:
- State retained after failure:
- Point where resistance ends or changes form:

Blocked actions still need acknowledgment. A firm rejection can teach a rule; silence can look like missed input or a bug.

## Pacing as Multiple Tracks

Do not reduce pacing to a single rising difficulty line. Track several properties across scenes:

- Pressure.
- Choice breadth.
- New information.
- Mechanical novelty.
- Consequence severity.
- Required precision or planning.
- Recovery and reflection time.
- Narrative intensity.

Mark each property low, medium, or high for every scene, then inspect the shape.

### Healthy Variations

- Pressure rises while choice breadth narrows for a brief climax.
- A high-consequence scene is followed by safe reflection.
- Mechanical novelty arrives under low pressure, then returns later under higher pressure.
- An open planning scene precedes a committed execution scene.
- A familiar rule changes role, renewing attention without adding a new control.

### Pacing Failure Modes

- **Flat repetition:** The same mastered action repeats without a new relationship or consequence.
- **Stacked introductions:** Several rules arrive before any can be tested in isolation.
- **Invisible spike:** Demand rises without a cue or prerequisite learning.
- **Exhaustion plateau:** Pressure remains high long enough that peaks lose meaning.
- **Empty recovery:** Low pressure offers no expression, planning, discovery, or reflection.
- **Restart tax:** Failure repeats unrelated mastered content before another attempt.
- **Reward interruption:** Frequent popups or menus break a satisfying action rhythm.

Measure pacing in active decisions and recovery opportunities, not only elapsed minutes.

## Failure and Recovery

Failure can reveal a rule, narrow a hypothesis, create a new story, or establish stakes. It becomes wasteful when the player cannot connect outcome to cause or must repeat too much known content.

Check:

- Cause is perceptible.
- A different response is possible.
- Retry delay matches the intended emotional weight.
- Persistent loss is proportional and communicated beforehand.
- The game preserves useful learning or partial progress when appropriate.
- Accessibility assists can alter execution burden without invalidating the core decision.

## Narrative Through Play

Analyze three overlapping sources of narrative:

- **Authored sequence:** Deliberately arranged characters, events, dialogue, images, and outcomes.
- **Systemic causality:** Events produced by rules interacting over time.
- **Player interpretation:** Meaning the player assigns to choices, accidents, patterns, and consequences.

No source is automatically superior. The design question is how they support, complicate, or contradict one another.

### Action-Narrative Alignment

Ask:

- Which actions occupy most of the player's time?
- Which actions advance the stated goal?
- What does the reward structure call valuable?
- Which entities are treated as tools, obstacles, dependents, or peers?
- Can the player enact the values attributed to their character?
- Does a cutscene celebrate or condemn behavior the rules routinely reward?
- Are important narrative choices made through established actions or detached menus?

A mismatch can be intentional. If so, the game should provide enough context for the player to interpret the tension rather than assume it is accidental.

### Original Example

Imagine a game set in a flooded archive. The player can carry one crate of records or open a sluice that lowers water locally but sends a surge into another room.

- Authored sequence establishes that several communities claim different records.
- Systemic causality makes saving one room endanger another through the shared water model.
- Resistance comes from carrying capacity, rising water, route changes, and incomplete knowledge.
- Pacing alternates between calm route planning and committed rescue runs.
- Player interpretation emerges from which records they repeatedly prioritize and how they react to unintended flooding.

If the ending labels the player compassionate solely by total item count, it discards much of the meaning produced by priorities and consequences. A better analysis would inspect the actual pattern of choices and who benefited.

## Narrative Edge Cases

- Players encounter authored events out of order.
- A procedural or systemic event contradicts a supposedly unique story beat.
- Repeated failure turns a tragic event into routine optimization.
- Co-op players disagree on a choice or one player triggers it for everyone.
- Save reload allows outcome shopping despite presentation of permanence.
- Optional story material contains information required to understand a mandatory choice.
- Localization changes tone, timing, or clue clarity.
- A player identifies with an entity differently than the design assumes.

## Verification

### System Tests

- Reproduce major narrative states through valid rule transitions, not only debug flags.
- Test event ordering, duplication, skipped scenes, save/load, and alternate routes.
- Use fixed seeds to distinguish authored causality from random coincidence.
- Verify consequence data drives later world, dialogue, and rule changes consistently.
- Instrument retries, quit points, skipped content, choice timing, and route selection.

### Playtests

- Ask players what they were trying to do at moments of resistance.
- Ask what information changed their plan.
- Have players draw the pressure curve after a session and compare it with the intended curve.
- Ask for a factual retelling before asking for interpretation or emotion.
- Compare retellings across different strategies to see which stories the system actually supports.
- Test without cutscenes or reward text when practical to reveal what the rules communicate alone.

An effective analysis connects momentary system response, scene-to-scene rhythm, and the meaning players construct from their own path through the rules.
