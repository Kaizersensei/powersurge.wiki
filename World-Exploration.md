# World exploration

## Overview

Connected levels, registered travel destinations, character abilities and selected progress provide foundations for Metroidvania-style exploration. Begin with a short route that you can save, test and revisit. These components do not establish a finished seamless open world or a complete campaign.

## Levels, placements and sequences

| Concept | Purpose |
| --- | --- |
| Native scene | Spatial geometry, placements and scene setup |
| Registered level definition | Stable identity, display/location metadata and supported context such as weather |
| Placement | One authored instance with its own local identity and supported overrides |
| Sequence | An ordered route through registered levels, including repeated visits |

Organizational parent links do not inherit geometry, weather or music. A reusable definition, an authored placement and a live actor lifetime have different identities. Keep those distinctions when designing travel and progression.

## Create and open a level

1. Save/discard existing database drafts, save spatial edits and stop an active test.
2. In the database, open it with F10 if needed, choose **Levels > New level...**.
3. Enter a display **Name** and a unique **Stable key**. Keys use 1–48 lowercase letters, digits or hyphens, beginning with a letter. An organizational parent is optional.
4. Choose **Create level**. This publishes a source scene, vector-terrain document, level record and one-level starter sequence using shared materials and runtime setup. The removable starter floor and player use world origin 0,0.
5. Choose **Open for spatial editing...** and confirm **Open source**. Close the reopened database with **Close database** or F10 to edit the scene on the native level canvas.

The current New level workflow has no terrain-model selector; an older cell-terrain caption can still appear. Existing scenes are not converted. Vector shapes are edited through Shape tools, Pick and contour points rather than the older brush paint/erase workflow. See [Terrain and materials](Terrain-and-Materials).

Creation preserves existing files and uses new identities. It is an immediate structural change, not an ordinary record undo step. If recovery is reported, resolve the interrupted operation before saving/testing again. Deletion, structural scene-path moves and independently creating arbitrary new sequences are not exposed by this workflow.

Use **File > Save project...** while the desired source scene is open to save it as the project's authored entry. To test rather than replace the source editing scene, use a saved-source or saved-sequence test instead.

## Edit level properties

Choose **F10 > Levels** and select a record, or use **Level > Level properties** for the current registered scene. Supported fields include name, organizational parent, country/locality, editability and weather context: region, hemisphere, indoor presentation, preset and wind/precipitation multipliers.

Save, then start/reload a test to adopt the changed session definitions. Source changes do not replace level context beneath the running scene. Spatial dimensions, geometry, native music, scene/terrain paths and unbound map-property groups are not a second RPG map editor.

Sky, background and lighting attachments have their own supported surfaces and limits. See [Backgrounds and sky](Backgrounds-and-Sky), [Lighting](Lighting), and [Calendar and weather](Calendar-and-Weather).

## Edit and test a sequence

New-level creation supplies a starter sequence, so use that or another existing registered route. For example, after creating `Practice room` and `Practice annex`:

1. Open **F10 > Sequences** and select the room's starter sequence.
2. Select its existing member and choose **Duplicate level**.
3. Select the duplicated row and set **Level** to the annex's registered definition.
4. Use **Move up/down** to order the route; **Remove level** removes a selected member within the allowed bounds.
5. Save the sequence and other dirty source content, then choose **Test saved sequence**.

Sequences support 1–256 registered levels and allow repeated visits. The existing native sequence loader consumes the route; actual advancement still depends on supported exit/completion behavior. This list does not create a door or trigger by itself.

A running sequence keeps its copied order until reload. Stop returns to the original source scene. Nested sequences and built-in scene entries remain native-only; the current form does not create independent sequence records or migrate protected route paths.

## Travel destinations and progression conditions

The native door registry resolves supported destinations without loading the target scene first. Stable placement identities and captured travel context keep activation separate from sprite appearance. Arrival overlap suppression prevents immediate travel loops until the actor leaves the arrival overlap.

Abilities and registered switches can supply progression conditions where a supported consumer exists. A learned second jump is a bounded traversal example, not a finished authoring system for every ability or lock/key combination. Generic teleporter definition editing is not established by the current Event Anchor database handoff.

Travel should preserve the player/character and selected progression while rebuilding destination-local runtime content. Terrain, backgrounds and environment attachments remain level-owned. Fresh Continue and checkpoint recovery use supported selected values rather than a complete live-world snapshot.

## A small exploration acceptance route

Build two connected scenes with one supported progression condition and a reachable checkpoint. Verify outward travel, return travel, source saving, death/recovery and fresh Continue before expanding the route. Revisit after changing a definition and confirm the new saved snapshot is being tested.

Large-world streaming, procedural generation, expanded gameplay-camera tools, riding/taming and multiplayer travel are not established as completed features. Continue with [Saves and checkpoints](Saves-and-Checkpoints), [Testing](Testing), and [Roadmap](Roadmap).

Documentation: Wiktor · 10 December 2026.
