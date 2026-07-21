# Godot Skills

Agent skills for Godot 4 development and engine-agnostic game design.

## Install

Install with Vercel's [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add pbzona/godot-skills
```

The installer finds every `SKILL.md`, lets you choose skills and supported
agents, and installs them at project or global scope. This repository is a
GitHub skill source, not an npm package; `npx` only runs the installer.

List the available skills without installing:

```sh
npx skills add pbzona/godot-skills --list
```

Install one skill globally for OpenCode:

```sh
npx skills add pbzona/godot-skills \
  --skill godot-fundamentals \
  --agent opencode \
  --global \
  --yes
```

Install every skill for all detected agents:

```sh
npx skills add pbzona/godot-skills --all
```

Use one skill without installing it:

```sh
npx skills use pbzona/godot-skills@godot-fundamentals | claude
```

## Skills

### Godot Development

- `godot-fundamentals`: nodes, scenes, resources, input, and editor workflow.
- `godot-2d-gameplay`: 2D movement, physics, tilemaps, animation, and combat.
- `godot-3d-gameplay`: 3D controllers, cameras, environments, and lighting.
- `godot-ui`: responsive Control layouts, themes, focus, and accessibility.
- `godot-programming-patterns`: SOLID, signals, commands, and object pooling.
- `godot-game-architecture`: state ownership, managers, scene flow, and saves.
- `godot-procedural-generation`: deterministic layouts, constraints, and tests.
- `godot-navigation-ai`: navigation maps, agents, avoidance, and unit commands.
- `godot-mobile`: touch, device constraints, lifecycle, and mobile exports.
- `godot-desktop-apps`: non-game tools, forms, settings, files, and exports.
- `gamedev-math`: vectors, transforms, steering, projection, and shader math.

### Game Design

- `game-mechanics-design`: player-facing mechanics, choices, progression, and tutorials.
- `game-systems-design`: boundaries, interacting parts, feedback, and game loops.
- `game-balance`: quantitative models, curves, economies, probability, and telemetry.
- `game-design-vocabulary`: structured gameplay analysis and critique.

## Local Check

Verify discovery after editing a skill:

```sh
npx skills add . --list
```

The private research books and extracted text are intentionally excluded from
the repository. Published skill prose and examples are original synthesis.
