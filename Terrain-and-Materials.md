# Terrain and materials

## Overview

**New levels use vector terrain.** You create closed shapes, edit their contours and curves, and assign registered materials. Terrain is no longer primarily authored by painting cell coverage. Existing cell-terrain scenes keep their own stored model; opening or copying a project does not convert it.

This guide describes current source as of 10 December 2026. Some recent editor/rendering changes still need integrated and hands-on verification in a matching build. See [Feature status](Feature-Status).

## What changed for level creation

**Database > Levels > New level...** now creates a vector document, a removable rectangular starter floor, a source scene and a one-level starter sequence. The new scene's player and terrain use world origin **0,0**. There is no creator-facing cell/vector selector; an older dialog caption can still say “cell-terrain.”

The bundled starter is also vector-based. New projects copy bundled content from their application package; an existing bundled or independent project retains its files. The shared material filename may still contain `cell` without making its attached geometry cell terrain.

| Authored data | Derived runtime result |
| --- | --- |
| Stable shape IDs, transforms, contours and Bézier points | Triangulated filled areas for drawing |
| Parent-owned hole contours | Cutouts in that shape's coverage |
| Solid collision flag and valid geometry | Sampled native collision masks |
| Registered material plus shape brightness | Repeating color texture/tint and brightness |

Collision is currently sampled at 2-pixel resolution. That is a derived collision representation, not the geometry you draw or a return to the old brush-authoring model.

## Create a closed shape

1. Open a source level and enter spatial editing with F12. Stop an owned test before source authoring.
2. Select **Terrain** and use the floating **Shape tools** palette that appears.
3. Set the operation to **New shape** and choose a registered material for the next shape.
4. Choose a shape type and complete its gesture below. Use **Filled** and **Solid collision** where offered; an unfilled closed template uses **Outline width (px)**.
5. Return to **Pick** to inspect the result. Save it with **File > Save all level edits**, or save the complete source project.

| Shape tool | Gesture |
| --- | --- |
| Triangle, Rectangle, Ellipse, Circle | Click two opposite corners; the current grid controls snapping |
| Multipoint | Place at least three points; Enter, **Finish shape**, or clicking the first point closes it |
| Line | Choose Line explicitly, then click two endpoints; Linear/Over/Under and Curvature describe its path |
| Freehand | Drag and release to generate a separate closed outline; **Stroke width (px)** controls this tool |

Line creates a thin, currently one-pixel closed strip. Line and Freehand results are filled polygonal outlines, not persistent open paths. Esc/right click cancels an unfinished gesture. **Shift-click is point insertion in Pick**, not the old shortcut for starting a line. Right-drag brush erasing is not the vector editing workflow.

## Select, move and reshape

In **Pick**, click a shape to inspect it or drag it to move. Drag empty space for a terrain marquee; selection uses bounding-box intersection. Multi-selection shows common properties and marks differing values. Group moves and supported common-property edits use one transaction.

Use the **Scene tree** to select terrain shapes and access Duplicate/Delete actions. **Duplicate (+grid)** creates an independent identity and offsets the copy by one grid step. A duplicate is not a linked prefab.

Enable **Edit points** to drag contour points and Bézier handles. **Curved selected point** switches the selected node's mode; **Insert after point** and **Delete point** edit its contour. Deletion reconnects neighbors and cannot leave fewer than three closed points. In Pick, Shift-click inserts on a nearby contour segment and Ctrl-click removes a nearby point.

**Transform bounds** enables single-shape corner deformation. Dragging one corner leaves the other three fixed; folded or collapsed frames are refused. Rotation and Scale X/Y are separate inspector properties. Numeric fields that commit on Enter need confirmation before the edit takes effect.

## Holes, carving, additions and knife cuts

First pick the target, then use a supported template or multipoint tool with the required operation:

| Operation | Meaning and limit |
| --- | --- |
| Add hole | An interior contour owned by a selected filled shape; the cut must fit inside it |
| Carve | A cut may cross the target boundary; affected curves become straight segments |
| Add area | Union an area into the selected shape; affected curves become straight segments |
| Alt-drag knife in Pick | Split an eligible shape across the finite cut into independent shapes; affected curves become segments |

These are in-place undoable operations, not a non-destructive Boolean-group editor. Undo restores the prior geometry. Knife cuts must cross the required boundaries completely; protected open/sampled inputs and invalid results are refused. A hole cuts only its parent, so another overlapping shape can still occupy that space.

## Materials, brightness and ordering

Palette selection prepares a material for the **next** vector shape. Change an existing picked shape through its inspector's **Material**, or use the common Material field for several selected shapes. Vector material drag/drop is not the assignment workflow.

**Database > Terrain** owns reusable libraries. Select a library and material, edit its supported color texture/tint, validate and save the library. **Scan project textures**, **Filter texture paths** and **Choose texture** select existing project PNGs; selecting a file does not create a material. **Add material > Add material to draft** appends a copy with a unique key/name, preserving existing identities and ordering. Save validates project-wide references and uniqueness.

The vector palette includes registered library materials and recursively discovered PNG images in the project texture folders. Discovered images receive stable path-based material identities. Refresh Assets checks for changes. Compatibility depends on the image and graphics hardware; sizes above 1024 pixels are discouraged.

The vector renderer currently uses world-aligned repeating color textures/tint and normalized **Brightness**: 0 is black, 1 is unchanged and values above 1 boost brightness. Existing 0–15 values are converted when read. Receiving materials with a Static lighting profile can opt into vector normal lighting or the direct-light PBR preset. Cell contour bevels and cell material blending still use their own renderer. Stored material fields are not proof those effects are bound. **Reload materials** refreshes current-session images without changing geometry/collision; definition changes require a fresh saved-source test.

Current source exposes **Z-layer 0–1**, with actor sprites defaulting to 0.5. At equal Z, actor priority is above terrain, then decoration. The latest common ordering/brightness changes need integrated verification. Legacy green/yellow collision routes are inactive; collision remains separate from visual Z.

## Visual depth

A vector shape can extrude side faces and an optional rear cap from its resolved outline. Its playable face remains aligned with collision. Rear parallax responds to camera travel while the front face keeps its world position. Existing levels stay flat when depth is zero. See [Rendering effects](Rendering-Effects#terrain-depth) for the controls and test course.

## Invalid drafts, saves and compatibility

An invalid contour can remain visible as an editable draft while the last valid terrain stays published. Fix the points or undo before saving: Save refuses invalid topology. Failed scene staging preserves the prior live state. Save checks for external source changes, verifies a temporary file and retains a previous version before replacement.

Terrain edits use the spatial authoring history; material records use shared database history. A source/test switch is not an implicit conversion or merge. No automatic cell-to-vector conversion or compatibility with every early prototype is promised.

Grouping, linked prefabs, general non-destructive Boolean groups, broader performance/interaction coverage remain work in progress. See [Prefab readiness](Prefab-Readiness), [Lighting](Lighting), [Editor basics](Editor-Basics), and [Testing](Testing). [Terrain geometry history](Terrain-Geometry-Research) preserves earlier development stages, including superseded open-path experiments.

Documentation: Wiktor · 10 December 2026.

Future terrain-shape work: optionally move a shape along an authored path or a path calculated from a preset. Rendering, collision and any prefab membership must remain synchronized; path authoring and runtime behavior are not yet specified or implemented. Signed: President.
