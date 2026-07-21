# Actions, Entities, and Rules

Use this reference to expose the interactive grammar of a game without confusing design concepts with engine implementation.

## Player Actions

A player action is an intentional capability in the game, such as aiming, bargaining, placing, waiting, comparing, or rewinding. One action may use several physical inputs, and one input may invoke different actions by context.

Describe an action through its complete response cycle:

1. Player receives enough information to form an intent.
2. Player performs an input or makes a selection.
3. The game checks preconditions and authority.
4. State changes, partially changes, or remains blocked.
5. The game acknowledges the attempt.
6. The result creates the next available decision.

### Action Card

- Name based on player intent:
- Physical inputs and alternatives:
- Preconditions:
- Target or affected entities:
- State read:
- State changed:
- Cost, commitment, and cooldown:
- Success feedback:
- Partial or invalid feedback:
- Cancellation and recovery:
- Decisions created afterward:

Name actions at the level relevant to the question. Moving may be enough for a high-level economy critique. Accelerating, braking, drifting, and steering may need separate cards when analyzing vehicle handling.

## Game Entities

An entity is anything the rules distinguish and operate on. It can be visible or abstract:

- Character, projectile, tool, door, or terrain region.
- Team, relationship, ownership claim, or quest.
- Health, suspicion, weather, time window, or market price.
- A spatial zone, route, spawn budget, or conversation topic.

For each entity, record:

- Player-facing identity and expected role.
- Relevant properties and states.
- Actions it accepts or performs.
- Relationships with other entities.
- Creation, transformation, and removal rules.
- Persistence and ownership.
- Visual, motion, audio, and UI signatures.

Do not equate entity with `Node`. One design entity may span nodes, resources, and services; one node may present several design entities. Preserve the distinction when reviewing Godot architecture.

## Rules

Write rules as state transitions rather than vague behavior descriptions:

`If <preconditions>, when <event or action>, change <old state> to <new state>, apply <cost or consequence>, then emit <feedback>.`

Also specify:

- Priority when multiple rules apply.
- Timing and duration.
- Scope and authority.
- Exceptions.
- Random distribution and seed ownership.
- Persistence.
- Behavior when the transition is attempted twice.

### Rule Example

Consider an original puzzle about a clockwork greenhouse. The player can rotate mirrors to direct sunlight while a boiler accumulates heat.

- Action: rotate one mirror by a quarter turn.
- Preconditions: the mirror is unlocked and no other rotation animation owns it.
- Entities: mirror, light path, plant bed, boiler heat, vent.
- Transition: mirror orientation changes; the light path is recalculated; illuminated plants gain growth; the boiler gains heat.
- Resistance: a locked mirror rejects rotation but rattles and highlights the pipe controlling its lock.
- Consequence: opening a vent reduces heat but redirects steam that may obscure one mirror.
- New decision: pursue faster growth, spend time cooling, or rearrange the path to another bed.

The example is useful because a small action set operates on several connected entities. Adding a separate water-spraying action would be justified only if it creates relationships with the existing light, heat, and growth rules.

## Relationship Map

Build a map with actions on one side and entities on the other. For each connection, label the resulting state change. Then inspect:

- An action connected to only one rare entity may be underdeveloped.
- Two actions producing the same transition may be redundant unless their costs or expression differ.
- An entity accepting no player action may still matter as pressure or information, but its role should be explicit.
- A rule used only once may be a surprise, a tutorial burden, or a deliberate climax. Identify which.
- Dense connections are valuable only when players can form accurate expectations.

Next, map action-to-action relationships:

- One action prepares another.
- Actions compete for a resource or time window.
- One action cancels or transforms another.
- Sequence changes the outcome.
- Simultaneous actions cooperate or conflict.

## Choice Analysis

Rules create choices when they make alternatives differ. For each decision point, ask:

- Which actions are currently available?
- Which entities make their outcomes different?
- What information distinguishes the alternatives?
- What is spent, risked, delayed, revealed, or made unavailable?
- What future decisions does each outcome open or close?

If all reasonable goals favor the same action, the decision is solved. If the player cannot know why outcomes differ, the decision is blind. If alternatives differ only cosmetically, treat the value as expression rather than strategy.

## Godot Implementation Distinctions

- An Input Map action names an input intent, but the design action includes conditions, state transitions, and feedback.
- `AnimationPlayer` or `AnimationTree` expresses state; it should not be the sole authority for persistent game rules unless that coupling is deliberate and tested.
- `Resource` data can define entities or rule parameters, while runtime nodes own scene-specific state.
- Signals can expose transitions and feedback, but duplicated or out-of-order signals need idempotent receivers.
- Groups are useful queries, not a substitute for a documented relationship or authority model.
- Physics callbacks determine when some rules execute; presentation in `_process` must not silently become rule authority.

## Verification

### Unit Tests

- Exercise every rule at values just below, exactly at, and just above each boundary.
- Assert state before and after successful, partial, cancelled, and invalid actions.
- Assert costs apply once and feedback events correspond to the actual outcome.
- Test competing rules in both event orders.
- Test deterministic outcomes with fixed random seeds.
- Round-trip persistent entities through save and load.

### Play and Visual Tests

- Ask players what they expect an entity to do before they act.
- Show an attempted invalid action and ask whether the game received the input.
- Temporarily hide UI to discover whether animation and world feedback communicate state.
- Temporarily replace presentation with debug shapes to separate rule quality from art quality.
- Record which available actions are never attempted and which entities are consistently ignored.

A sound map lets a reviewer explain not just what happened, but which connected rules made it happen.
