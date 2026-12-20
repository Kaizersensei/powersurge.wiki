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

Zoom ranges from 20% to 1000%. A middle drag pans without sampling. Text fields, active controls and modal dialogs retain their own keys; merely focusing a panel does not turn movement keys into world input. Panel scrolling remains available. Editor zoom does not change window resolution, authored shape dimensions or physics.

Use **View > Right drawer** to show the inspector/palette area. **View > Interface scale** changes interface size independently of world zoom. **Help > UI icon legend** explains mapped icons; readable text remains available when an icon is missing.

## Choose a tool and place content

Click an entity or decoration palette entry to arm its placement tool. Dragging an entry over the level and releasing places one undoable instance. Releasing over the interface or cancelling does not place it. On vector terrain, a material palette entry prepares the material for the next shape. Assign an existing picked shape through its inspector Material field; vector material drag/drop is disabled.

**Pick/Inspect** selects and inspects. Placement belongs to the corresponding placement tool. Middle-click sampling follows the active workflow: terrain shape/material, entity template with overrides, event helper, decoration, or wall. A sampled target can arm its associated tool, so check the active mode before continuing.

Vector terrain uses the Shape tools palette for closed templates, multipoint shapes, lines and freehand shapes. In Pick, Shift-click inserts a point, Ctrl-click removes a point, and Alt-drag cuts an eligible shape. Esc or right click cancels an unfinished gesture. Selected shapes have a cyan outline; individual points and their curve handles can be edited. The toolbar shows available Z and brightness values, including mixed values for multiple shapes.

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

Further overlap-selection improvements, organizational groups, prefab editing and broader authoring surfaces remain planned. See [Roadmap](Roadmap).

## Scene tree and vector selection

Use **View > Scene tree** to show the tree. Hierarchy and Categories views offer different ways to locate supported level elements. Hierarchy entries can be grouped and provide context actions; use Ctrl or Shift to extend a selection. Prefab capture currently has limits on which element types it retains, so check the warning before saving a group.

In Pick, drag a terrain shape to move it. Drag empty space for a terrain marquee based on bounding-box intersection. The inspector shows shared fields and marks differing values. Moves and common-property edits apply through a single transaction. **Duplicate (+grid)** makes an independent shape; it does not create a linked prefab.

**Edit points** enables node/handle editing. **Transform bounds** deforms one selected shape corner-by-corner while leaving other corners fixed; folded frames are rejected. Numeric fields that commit on Enter require confirmation. Refer to [Terrain and materials](Terrain-and-Materials) for creation and cutting gestures.

## Deselect and tool context

Pick on empty space or the **Deselect** control clears the inspected selection. Deselect is also available in Edit. The terrain tool can retain its working creation settings; clearing an inspection does not delete a shape. Esc/right click cancels an unfinished gesture.

## Palettes and asset refresh

Terrain exposes registered and project-discovered materials and the floating **Shape tools** palette; Objects exposes placeable objects; Decoration exposes project decoration images. Search and folder/category filters narrow the corresponding palette. Events uses the current event-anchor workflow rather than a generic event-template library.

**File > Refresh Assets** rescans active project image lists. Decoration and terrain texture images are discovered from their respective project folders. Refresh updates asset lists; changes to registered definitions may require a fresh saved-source test. See [Projects and assets](Projects-and-Assets).

The current source implements these controls, while recent layout, brightness and shared-Z changes still need integrated interaction checks in a matching build.

Documentation: Wiktor · 10 December 2026.

The editor toolbar displays the selected or prepared element's Z and brightness when those values are available. Mixed terrain selections show multiple values. Terrain, decoration and wall brightness use 0 for black, 1 for the original brightness and values above 1 for a boost; old 0–15 values are converted on load. Actor brightness is not an editor property. Signed: President.


Level Z-layers use 0–1 for editable world elements; actor sprites default to 0.5. At equal Z-layer, actors draw above terrain, which draws above decorations. Existing out-of-range authored values are retained until edited. Values above 1 are reserved for UI/HUD conventions. This ordering change requires in-application verification. Signed: President.

### Decoration movement and history

In source, Pick can drag a selected decoration using the current grid; Escape or right click cancels the gesture. The decoration inspector can edit X and Y in pixels. Completed movement is a placement-history action, and undo/redo of placement actions marks the level as changed even after a save. These changes await a new build and interactive verification. Terrain, placement and wall/database histories remain separate; this is not yet a unified chronological history across all surfaces.

Signed: President.

Numeric inspector controls include step buttons where available; Ctrl selects the larger step and direct entry remains available. Focused terrain shape and operation dropdowns, scene-tree view, prefab categories, and terrain/decorations folder filters support arrow keys, and scrolling over them changes the selection. Supported dropdowns inside an active dialog follow the same rules; controls behind another popup do not change. These additions await interactive verification. Signed: President.

The wall texture picker remembers its last chosen image in the existing editor preferences and brings the selected thumbnail into view. If that image is unavailable, existing walls retain their saved references; the remembered choice can return when the image is available again. Picker memory has been confirmed in user testing; missing-file and refresh edge cases remain part of the broader checkpoint. Signed: President.

When creating a background layer template, the image picker remembers its last image and filter in the existing editor preferences. It preselects the remembered image only if it exists in the current project; refresh after adding files. Picker memory has been confirmed in user testing; missing-file and refresh edge cases remain part of the broader checkpoint. Signed: President.

The prefab palette remembers its search, category, scroll position, snap setting and last-used definition for the same project. Last used is informational: select or drag the prefab to begin placement. A missing category can be cleared by choosing All categories. This addition awaits interactive checkpoint testing. Signed: President.
