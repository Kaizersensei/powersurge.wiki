# World exploration

## Overview

Connected levels, registered travel destinations, character abilities and selected progress provide foundations for Metroidvania-style exploration. These components do not by themselves establish a finished seamless open world or a complete campaign.

## Levels and routes

Native scenes retain spatial geometry and placements. Registered level definitions hold stable identity, display/location metadata and supported context such as weather. Organizational parent links do not automatically inherit level properties.

**F10 > Levels** edits supported properties. **Sequences** defines ordered registered-level routes, including repeated visits. Save and start a fresh test to adopt changed routes; a running sequence retains its resolved snapshot. Legacy scenes and sequences without indexed records keep their supported fallback behavior.

**Levels > New level** creates a small scene and starter sequence with shared materials, player setup and common services. It does not duplicate a private laboratory workspace or initialize a separate set of world services.

## Travel and gates

The native door registry can resolve destinations without loading the target scene first. Stable placement identities and captured travel context keep activation separate from sprite appearance. Contact suppression prevents immediate arrival loops until the actor leaves the arrival overlap.

Abilities and registered switches can provide progression conditions where supported consumers exist. A learned second jump is a bounded traversal example, not a universal recipe for all traversal abilities. Reusable generic lock/key/gate authoring must follow the actual service and editor support available for that feature.

Travel should preserve the player/character and selected progression while rebuilding destination-local runtime content. Terrain, backgrounds and environment attachments belong to their level and should not leak into unrelated scenes.

## Planning an exploration game

Begin with a small connected route, a reachable checkpoint and one supported progression condition. Verify return travel, source saving, death/recovery and fresh Continue before expanding it. Author destination and condition definitions once and reference them rather than duplicating state in each doorway.

Broader gameplay-camera tools, large-world streaming, procedural generation, riding/taming and multiplayer travel are not established as completed features. See [Saves and checkpoints](Saves-and-Checkpoints), [Movement](Movement-and-Input), and [Roadmap](Roadmap).

Documentation: Wiktor · 3 December 2026.
