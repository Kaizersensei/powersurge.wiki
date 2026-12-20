# RPG systems

## Overview

PowerSurge has native services for inventory, equipment, generic stats, learning, rewards, pickups, loot and stack-item commerce. They are bounded building blocks. Their presence does not establish a complete RPG campaign or full editor coverage.

## Ownership and progression

Current supported services associate inventory with players and character-specific progression and learned abilities with characters. The newer unified actor direction makes ownership configurable; these existing service contracts are implementation behavior, not universal engine requirements. Shared definitions describe reusable content without becoming live state. See the [implementation ledger](Unified-Actor-Implementation-Ledger). Switching a character must not transfer its earned values to a different character merely because both use the same model.

Stats have authored identities, bounds and optional growth. A game can use different measures or omit earned progression. Combat consumers use configured outputs rather than requiring every project to adopt universal armed/unarmed specialties. Equipment contributes effective modifiers separately from earned values.

Learning supports registered conditions, reward sources and character-owned grants/revocations. Action/reward receipts prevent a repeated notification from awarding the same committed result twice. Full arbitrary growth rules and generalized combo/input ability editing remain broader work.

## Items, loot and trade

| Service | Bounded behavior |
| --- | --- |
| Inventory and effects | Player-owned stacks, equipment state and supported HP recovery |
| Pickups | Deliberate collection of registered stack items |
| Loot | Accepted enemy defeat can generate configured stack drops |
| Commerce | Registered buy/sell offers update inventory and scoped currency/stock together |
| Equipment | Supported equipped items contribute effective stat modifiers |

Currencies and finite stock use registered scoped variables. Offer definitions own prices; a disabled item-price control does not set shop prices. Runtime eligibility and transaction checks remain active even when references validate.

General player dropping/transfers, unique-item custody, broad multi-target effects and multiplayer reward splitting are not established by these stack-item services. Fixtures are demonstrations rather than balance recommendations.

## Authoring and persistence

The current native [Database](Database) binds existing item metadata and HP recovery plus supported event references. Historical external-editor shop and stat forms are not all part of this application. Use only currently bound controls; do not infer a feature from a familiar section name.

Selected progression participates in [checkpoints and compact saves](Saves-and-Checkpoints). Source content, playtest state and normal progress remain separate. [Quests and events](Quests-Dialogue-and-Events) reuse these services rather than duplicating inventory or rewards.

Documentation: Wiktor · 3 December 2026.
