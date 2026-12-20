# Wall Tool

## Overview

Walls are rectangular image-based elements with optional collision, nine-patch slicing and openings. Use them for framed surfaces, buildings and decorative structures. New walls have collision **off** by default.

## Create and edit

Choose **Walls** on the toolbar. The collapsible **Wall tools** window contains **Snap to grid** and the canvas tool selector; choose **Draw rectangle**, or **Draw opening** and its kind. **Select / move** picks an existing wall; eight handles resize it. The inspector retains texture, patch and selected-wall properties. The floating controls are a current-source change awaiting interactive verification.

Add source images under `images/walls/` in your project and use **File > Refresh Assets**. Engine source artwork belongs in `assets/game/images/walls/`; changing that source does not overwrite existing independent projects.

The inspector uses source margins to define the nine cells; older independently defined cells can be converted to edge slicing. Corners keep their frame size; centers and edges tile by default, with clipped final tiles. They can stretch explicitly. Set the wall's name, position, size, Z-layer and brightness. Walls use the shared level Z-layer ordering; the former foreground flag remains in existing data but no longer determines their rendering pass. Brightness 1 preserves the image, 0 is black, and values above 1 boost it.

## Openings and collision

Use **Draw opening** for a door or window, then refine its local position and size numerically. An opening subtracts only from its owning wall, both visually and from its optional collision. It does not erase another wall or terrain behind it. Transparency and visual Z-layer do not imply solidity.

Solid walls use shared native terrain collision; the former green/yellow route partitions are inactive. Box2D props, acoustic blocking and light blocking need separate adapters; enabling native wall collision does not establish those behaviors.

## Rendering

Visible nine-patch pieces are submitted in per-wall batches; off-screen walls are culled before their pieces are inspected. Unchanged source images and geometry are reused during preview staging. This source change awaits interactive verification.

## Current world ordering and vector boundary

Current source exposes world **Z-layer 0–1** and individual wall ordering in the shared queue. Actor sprites default to0.5; equal-Z priority is actor, then terrain, then decoration. Existing out-of-range values are retained until edited. Recent nine-patch clipping and common ordering changes require integrated verification.

Walls remain a separate nine-patch/level-record workflow. Vector shapes do not yet replace this tool, its source patches or openings. [Prefab readiness](Prefab-Readiness) records the database and migration work required before unifying them.

## Preview and save

Valid inspector edits preview after a short interval. **File > Save all level edits** or **Ctrl+S** saves the shared level record. Undo, recovery and conflict handling use that same document. Invalid shapes retain the previous active geometry and cannot be saved.

**Save patch for texture** stores reusable slicing settings beside the selected project image. New walls use the patch; existing walls change only with **Apply saved patch**. Level saving remains separate. Legacy and organized image paths keep their own sidecar identity.

Esc/right click cancels the current gesture. Middle click samples, middle drag pans, and Ctrl+wheel zooms. Limits include 128 walls per level, 16 openings per wall and 4096-pixel wall dimensions. Irregular shapes, rotation and deformation remain planned.

Documentation: Wiktor · 10 December 2026.

Legacy collision-route values in existing records are retained but inactive. Solid elements use shared collision; Z-layer controls visual ordering.
