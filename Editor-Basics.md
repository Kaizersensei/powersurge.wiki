# Editor basics

## Overview

The native level editor works in the loaded world. **F12** switches between spatial editing and play. **F10** opens reusable definitions in the database. Editing pauses the world, and the editor's pan/zoom view is independent of the gameplay camera.

## Navigate the level

| Action | Control |
| --- | --- |
| Pan | Middle-button drag; WASD/arrows when active controls are not consuming them |
| Pan faster with keys | Shift plus movement |
| Zoom around the pointer | Ctrl+wheel over the level |
| Restore 100% zoom | **View > Reset editor zoom (100%)** |
| Sample the active tool's target | Middle click |
| Cancel an unfinished gesture | Esc or right click |
| Jump the editor view to the spawn | **Level > Go to spawn**, or Home |
| Find commands and quick tips | F1 |

Zoom ranges from 20% to 1000%. A middle drag pans without sampling. Text fields, active controls and modal dialogs retain their own keys; merely focusing a panel does not turn movement keys into world input. Panel scrolling remains available. Editor zoom does not change window resolution, brush size or physics.

Use **View > Right drawer** to show the inspector/palette area. **View > Interface scale** changes interface size independently of world zoom. **Help > UI icon legend** explains mapped icons; readable text remains available when an icon is missing.

## Choose a tool and place content

Click an entity or decoration palette entry to arm its placement tool. Dragging an entry over the level and releasing places one undoable instance. Releasing over the interface or cancelling does not place it. A material palette entry selects the active shape's material; material drags apply at their destination.

**Pick/Inspect** selects and inspects. Placement belongs to the corresponding placement tool. Middle-click sampling follows the active workflow: terrain shape/material, entity template with overrides, event helper, decoration, or wall. A sampled target can arm its associated tool, so check the active mode before continuing.

In terrain editing, drag to paint, right-drag to erase, and Shift plus two clicks to draw a line. Esc/right click cancels the pending first point. Use G or the grid controls to change the brush/grid. Selected terrain has a cyan contour with a dark halo; the overlay includes visible disconnected regions associated with that shape and its holes.

Wall geometry and background arrangements have dedicated surfaces under **Level > Wall Tool...** and **Level > Background layers**. Their preview/save commands are described in [Wall Tool](Wall-Tool) and [Backgrounds and sky](Backgrounds-and-Sky).

## Inspect reusable definitions

Select a supported Event Anchor and choose **Edit linked definition** to open its shared common-event draft in the same application's database. The source level and placement context remain visible. Bind an event first if the anchor is unbound.

Generic database access is available through F10. A successful Event Anchor handoff does not imply that actor and teleporter definition forms are implemented. Their supported instance parameters remain separate from reusable-definition editing.

## Save the right content

| Surface or command | What it saves |
| --- | --- |
| **File > Save all level edits** / level-editor Ctrl+S | Terrain and spatial placements |
| Database **Save** / focused record Ctrl+S | That shared definition draft |
| Database **Save all** / Ctrl+Shift+S | Dirty database documents, individually |
| Wall inspector **Save level** | The shared level record containing walls |
| Background drawer **Save record** / arrangement Ctrl+S | The selected background composition; save changed templates separately |
| **File > Save project...** | Database drafts, level edits, then the current project entry setting |

Ctrl+S follows the active surface. A level save is not a database Save All, and a background preview is not a source save. Use the named commands when unsure, and check the reported result. A failure can leave earlier files saved and another draft still dirty.

Undo/redo also follows context: terrain tools operate on terrain history, placements on placement history, and shared-record forms on their document. Text fields keep text-editing undo. Use **Edit** and the active surface's controls to see which operation will be affected.

## Test or leave the scene

Resolve unsaved spatial edits and database drafts before replacing source levels/projects. A failed save or cancelled transition keeps the editor and draft available. **File > Reload level...** reloads the scene; it is separate from an isolated saved-source test.

For a disposable playtest, use **Test > Test saved source...**. Reload and Stop have their own owned-test commands. [Testing](Testing#test-your-saved-project) explains which edits belong to source and which belong to the test copy.

Overlap-selection improvements, additional scene-tree element types, organizational groups and broader mode palettes remain planned. Prefab editing and multipoint terrain authoring are also pending. See [Roadmap](Roadmap).

## Terrain scene tree and movement in development

The first scene-tree surface lists live terrain shapes by their stable IDs and materials; selecting one opens its inspector. The tree can be shown or hidden from View. Objects, walls, decorations, authored names and hierarchy remain future work.

In Pick, dragging a terrain shape previews its outline at the new location; releasing commits the movement as one terrain undo step. Movement follows the editor grid, or the terrain cell resolution when the grid is off. Esc or right-click cancels the gesture. **View > Terrain stroke guides** reveals up to 256 strokes of the selected shape, their endpoints and curve control points. Guides are visual only and cannot yet be edited. These changes are in source and await interactive verification in a new build.

## Selection update in development

An upcoming editor update clears the inspected selection when Pick is used on empty space. A Deselect control in Edit and at the right of the toolbar also clears the selection; the terrain brush retains its working shape. This change is in source and awaits interactive verification in a new build.

## Palette update in development

An upcoming editor update makes the palette follow the active tool: Terrain shows materials, Objects shows placeable objects, and Decoration shows bricks. Material names with folder paths can be filtered by parent folder; search narrows the visible results. Events uses the current event-anchor workflow rather than presenting the object palette as an event-template library. This change is in source and awaits interactive verification in a new build.

Documentation: Wiktor · 3 December 2026.
