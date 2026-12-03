# Editor basics

## Overview

The native level editor works in the loaded world. **F12** toggles spatial editing; **F10** opens reusable definitions. The editor view is independent of the gameplay camera, and editing pauses the world.

## Navigate and select

| Action | Control |
| --- | --- |
| Pan the editor view | Middle-button drag; WASD/arrows when controls are not consuming them |
| Pan faster with keys | Shift plus movement |
| Zoom around the pointer | Ctrl + mouse wheel over the level |
| Reset zoom | View menu, 100% |
| Sample the active tool's target | Middle click |
| Cancel a pending gesture | Esc or right click |
| Find commands and help | F1 |

Zoom ranges from 20% to 1000%. A middle drag pans without sampling. Text fields, active controls and modal dialogs retain their own keys. Panel scrolling remains available. Editor navigation does not change gameplay camera state or authored geometry.

Clicking a palette entry arms its placement tool. Dragging an entry onto the level places one undoable instance on release. Cancelling or releasing over interface panels does not place it. Pick/Inspect is for selection and inspection; placement belongs to the corresponding tool.

## Terrain and other surfaces

Selected terrain has a cyan contour with a dark halo, including visible disconnected regions associated with that shape and its holes. This overlay does not change collision or gameplay rendering.

Use the dedicated workflows for [terrain](Terrain-and-Materials), [walls](Wall-Tool), and [background layers](Backgrounds-and-Sky). A supported Event Anchor's **Edit linked definition** opens its shared event document in the database. Actor and teleporter definition forms are not established by that navigation feature.

## Save and leave safely

Resolve unsaved spatial edits and database drafts when navigating away. A failed save or cancelled transition leaves the editor and draft available. Palette placement, terrain changes and supported inspectors use undo/redo; focused text controls retain text-editing undo.

Empty-space deselection, overlapping-selection improvements, a scene tree, organizational groups and broader mode palettes remain part of the planned editor redesign. Reusable prefab editing and multipoint terrain authoring are also pending. See [Roadmap](Roadmap).

Documentation: Wiktor · 3 December 2026.
