# Saves and checkpoints

## Overview

Three things are saved separately: authored project content, editor recovery and selected gameplay progress. Loading gameplay progress reconstructs a fresh world from supported values; it does not restore every live actor, effect or interpreter continuation.

## Checkpoints

The checkpoint service distinguishes entry, temporary and permanent checkpoint records. Entry and temporary records clear when their level is left; the latest permanent record survives travel within the session. Records coordinate supported health, inventory, stats, learning, registered event values and selected time state. Runtime checkpoint journals can also retain appropriate level-local loot state.

“Permanent” checkpoint activation and an actual durable save are separate operations. A fixture or game must expose its supported save action; an activation alone does not mean every service was written to disk. Level-local checkpoint lifetime and selected durable progress have different contracts.

Recovery must validate a destination and reconstruct a safe actor before committing the transition. A failed operation should leave source progress available instead of partially replacing it.

## Compact progress

The current native codec recognizes progress versions 1, 2 and 3. Selected values include supported inventory/character progression and registered persistence choices, with explicit ability revocations in the newer path. This does not certify every historical save or content migration.

Temporary publication and a verified previous-good file protect supported writes. Corrupt, incompatible or newer data is refused and preserved. Merely registering a switch or variable does not automatically make it persistent.

Fresh Continue resolves the registered destination and prepares supported services before gameplay resumes. Encounters and world conditions then rebuild from authored content and selected values. Full-world serialization was an earlier design target and is no longer required.

## Source editing and tests

Project saves write definitions and spatial content; they are not game-progress saves. Database recovery stores unfinished authoring drafts, not checkpoint state.

Tests use separate progress and content snapshots. Stopping a test reopens the source scene and restores its storage ownership; it does not import test progression or merge edited test files. Keep independent project backups, especially before rebuilding an editable bundled application folder.

Multiple mode/save selection, broad content migration, general encounter reconstruction and multiplayer group-rewind scenarios remain broader integration work. See [Projects](Projects-and-Assets), [Testing](Testing), and [Feature status](Feature-Status).

Documentation: Wiktor · 3 December 2026.
