# Quests, dialogue and events

## Overview

Dialogue presents choices, events request supported gameplay operations, and services own the resulting state changes. The native event runner is a bounded real-time sequence system; it does not embed EasyRPG's complete map/battle interpreter.

## Dialogue and choices

Open **F10 > Dialogue & Choices** and select an existing record. Edit the message, choice labels, optional per-choice information and registered outcome events. Add, duplicate, remove or reorder choices; associated text and outcomes move together. Current conversations support 2–64 choices.

**Inspect outcome** opens the same shared event draft. An empty outcome closes without an event. Cancellation currently closes without dispatching an outcome. Standalone messages without choices, custom cancellation handlers and per-message execution overrides remain unbound.

Conversations retain participant/owner identity. Input and calendar requests are released by their owner when the conversation ends; closing one window must not release another window's policy. See [Presentation and UI](Presentation-and-UI).

## Common events

**F10 > Common Events** offers typed commands, registered reference pickers and sequence editing. Supported groups include:

- State: switch changes and integer variable assignment/addition.
- Flow: waits in simulation ticks and forward switch-conditional skips.
- Inventory: grant/remove stacks and trade registered offers.
- Progression: registered rewards, quest acceptance/claiming and ability grant/revocation.
- World: calendar advances and supported registered actor/character spawn requests.

The bundled actor-template registry is empty, so template spawning has no selectable targets. Valid references do not bypass runtime ownership, profile, stock or eligibility checks. Inventory commands do not implement unique-equipment transfers.

Sequences have 1–256 commands. Reordering preserves branch destinations; deleting a targeted command or creating an invalid branch is refused. Automatic/parallel execution, general loops, nested calls and arbitrary script execution are not bound by these forms.

Effects committed before cancellation remain committed; remaining commands stop. Retrying an action must use the existing receipt and transaction rules rather than duplicating rewards.

## Quests and scoped state

The native quest service supports one-time player-owned quests with item-count, switch and variable-threshold objectives. Claiming uses the existing inventory/reward authorities. This is not a general quest-graph or repeatable-quest editor.

Switches/variables edit definition defaults, not live gameplay values. Existing scope remains protected; variable ranges may expand but cannot narrow unsafely. Loaded explicit progress takes precedence over changed defaults.

Save definitions and start a fresh test to consume them. See [Database](Database) and [Saves and checkpoints](Saves-and-Checkpoints).

Documentation: Wiktor · 3 December 2026.
