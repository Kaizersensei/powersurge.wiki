# Actor standards and tools — research brief

## Assignment

Research and propose the **general standard for creating, managing and operating actors** in PowerSurge, then design the authoring tools and a small runtime demonstration that prove the standard. Start with the concepts and contracts, not an indexed database registry. Existing files, services and reference tools are inputs; none is automatically the final schema. Produce decisions and options that a creator can review before implementation.

Prefab workflow research is paused separately. This brief may identify actor/prefab boundaries, but does not authorize prefab implementation. Single-player gameplay and character support come first; keep multiplayer and other deferred capabilities possible without making them prerequisites.

**Superseded ownership direction:** The 20 December Unified Actor Architecture handout makes inventory, progression and other value ownership configurable. Earlier fixed player/character ownership statements in this brief describe existing services or reference examples, not mandatory engine rules. See the [implementation ledger](Unified-Actor-Implementation-Ledger).

## Established direction

- An actor is a live world entity; reusable definitions, an actual placed or spawned instance, character identity and player control/ownership are distinct. A player can choose and control eligible characters; a non-character actor needs only the capabilities it uses.
- Ownership of inventory, progression and learned abilities is configurable. Existing player-inventory and character-progression services are supported reference behavior, not mandatory ownership. Names such as “armed” are examples of arbitrary authored stats, not engine-required traits.
- Base abilities and unlockable abilities must be authorable. Unlockable ability definitions need flags and parameters for uses such as direct execution, combo steps, input and other conditions. A definition alone does not prove its runtime behavior exists.
- Actions, inputs, animation and movement must cooperate under one authoritative movement/action model. Missing animations or movement states need explicit, safe fallbacks; an animation name does not implement a capability.
- Actors may interact with other actors. Family/faction classification and configurable relationships should simplify authoring without embedding fixed game-specific assumptions.
- Saves preserve selected gameplay values rather than the entire live level. Temporary checkpoints expire on unload; previous permanent checkpoints can remain eligible across travel. Separate activation, respawn, durable save and scene reconstruction.
- Long-term authoring should support common placement helpers and spawners. A level should not need to hardcode a player actor when a menu, cutscene or alternate controlled character needs different input and presentation.
- Plan for player-owned taming, separate rider/mount health and movement/action routing, climbable walls, actor collision profiles and multiple players as future consumers. Do not treat them as prerequisites or already implemented systems.

## Existing evidence to inspect

| Source or service | What it offers | Boundary |
| --- | --- | --- |
| `src/bor/bor_core.h` and related `src/bor/` code | Authored model/animation/frame data; live actor state; actions, timing, volumes, reactions and commitment. | A bounded native BOR-inspired adapter, not complete OpenBOR script/VM compatibility or a mandatory universal schema. |
| Native platform controller and `.physics` profiles | Current movement authority, validation and fixture-specific movement/traversal parameters. | Do not assume Box2D is the player controller or duplicate transform ownership. Confirm each capability's actual consumer. |
| Existing gameplay/RPG services | Player-owned inventory, character stats/progression, learned grants, rewards and supported item effects. | Full arbitrary ability authoring, broad item operations and multiplayer ownership are not established. |
| Current editor, in-app database and level placement | Working spatial editing, inspect surfaces, shared drafts and selected service bindings. | Actor-specific editing and spawn-template catalog are incomplete; the bundled non-roster template registry is empty. |
| BORStats, OpenBOR conventions and existing sprite/explosion generator studies | Candidate authoring workflows and import/reference formats. | Study interoperability and licenses; do not assume every upstream behavior is implemented. Generator integration is a later decision. |
| Godot actor/toolkit and C2 prototypes | References for presentation, actor systems, input and world interactions. | Historical prototypes are not runtime proof. Evaluate usefulness and compatibility before adoption. |

For orientation, the current adapter's internal states include free/action, pain, fall/rise, grab/grabbed, dead, dash, wall-jump, ledge/climb, roll/guard, pole/ladder/bar and evade. These are implementation facts to map, not a prescribed required set for every actor.

## Questions the standard must answer

1. **Identity and lifecycle:** What are the identities and lifetimes of resource, definition, actor instance, character, player, spawn request and placement? Who creates, owns, controls, removes and reconstructs each? How do ownership and control change independently?
2. **Composition and defaults:** Which capabilities are optional modules? How do base definitions, family defaults, character definitions, mode rules and per-instance overrides resolve? How are missing dependencies reported without silently rewriting authored data?
3. **States and actions:** What is the extensible action/state vocabulary? Define state entry/exit, priorities, commitment, cancellation, combos, input conditions, AI requests, effects and serialization boundaries. Separate gameplay state from its visual animation.
4. **Animation and visual resources:** Define frames, time units, loop points, transitions, orientation/flips, image points and collision/attack volumes; distinguish shared sprites from actor behavior. Specify fallbacks and diagnostics for missing states. Time-scale behavior, including animated environmental elements, is a wider deferred concern.
5. **Movement and collisions:** Define the single motion authority, collision profiles, terrain contacts, gravity, movement permissions, traversal capabilities and safe handoffs to optional physics. Do not assume a boolean alone makes physics integration work. Specify relevant one-way terrain and moving-platform contracts.
6. **Combat and interactions:** Define outgoing/incoming collision filtering, families/factions, attacks, damage/elements, hit reactions, effects, healing and defeat. Actor interactions and material-dependent soundboards must be configurable rather than built around fixed character traits.
7. **Stats, abilities and equipment:** Define arbitrary stat identities, base/effective/earned values, progression, proficiency and configurable ownership and storage. Specify base/unlockable abilities, gates, input/combo and conditional activation, ownership, equipment and runtime authority.
8. **Control and perception:** Separate player, AI, scripted and cutscene input providers from actor mechanics. Define sensing/noise versus audible presentation, behavior commitment and future AI reaction/update policies.
9. **Spawning and world transitions:** Define spawn templates, level instances, spawn points, control assignment, despawn/death, scene transitions, checkpoint restoration and compact save reconstruction. Include failure handling and prevent stale actor, audio and event references.
10. **Presentation and audio:** Define sprite/animation references, attachment points, cues, actor/material soundboard categories and opt-in noise emission. Preserve independent visual, audible and gameplay-perception ownership.
11. **Authoring and interoperability:** What can a creator edit in one shared draft? Define validation, live preview isolation, undo, import/export, dependencies, versioning, safe migrations and unsupported-field preservation. Compare existing controls and references before proposing new windows or a registry.
12. **Performance and scale:** Define simulation/culling behavior and off-screen coarse tracking without allowing actors to tunnel through terrain. Specify measurable budgets only after profiling representative scenes.

## Expected outputs

- A concise terminology and ownership diagram; an actor/character/player/definition/instance lifecycle matrix.
- A capability matrix mapping existing source and references to **working**, **partial**, **missing** and **unverified**, with evidence and dependencies.
- A proposed data contract with examples for a full playable character, a minimal passive object/actor and an enemy. Include defaults, overrides, validation, fallbacks and a migration/import outline; leave registry indexing as a later design.
- A state/action and control-authority model, including commitment/cancellation and movement/physics handoff rules.
- An authoring workflow: create/import, edit, preview, place/spawn, test, save and diagnose. Identify which controls can bind now and which require separate runtime work.
- A prioritized implementation plan with small reviewable milestones and open decisions, preserving the existing editor and gameplay content.
- A connected single-player acceptance scenario and focused checks. Include selecting/spawning a character, walk/jump/attack and damage, an enemy, rewards/progression, item pickup/use, scene travel, checkpoint/respawn, save/reopen and missing-state fallback. Verify no duplicate rewards or stale references. Add a minimal non-character actor and a controlled-character swap; multiplayer is a later extension.

## Review rules

Keep confirmed behavior, interpretation and proposed design visibly separate. Provide file-level evidence where practical, and identify any stale documentation. Avoid promising dates, assuming that a record is a runtime implementation, or designing around one character's particular stat set. Discuss consequential choices before committing the project to a rigid schema.

Research input: Atlas (creator and presentation surfaces), Mech (runtime mechanics); compiled by President.
