# Prefab readiness and inspector inventory

This source review defines the direction; it does not claim that prefab authoring or export is implemented or runtime-verified.

## Boundaries

- Terrain is always a runtime construct. A prefab may group terrain with other elements, but exporting visual assets must never flatten, replace or discard its geometry, collision or other runtime behavior.
- Decorations are visual level elements. Future export may produce a flat image or subgroup images for suitable decorative content, with an explicit parent and dependencies where appropriate. Actors, triggers and other interactive elements keep their own behavior and identities.
- Sky is an independent, engine-managed system. Backgrounds have their own reusable layer compositions and rules. Neither belongs in a level-element prefab; a background composition is a separate reusable composite.
- Use terrain, decoration, actor and object terminology. Existing internal legacy storage must be replaced through an explicit database-backed migration; renaming an editor label does not complete that replacement.
- Legacy green/yellow collision routes and foreground/background switches are inactive. Preserved historical fields do not define new behavior.

## Surface inventory

| Surface | Available building blocks | Prefab requirements and gaps |
| --- | --- | --- |
| Vector terrain | Shape identity, contours and holes, transforms, materials, collision, Z-layer, brightness and undo. | Keep terrain as live grouped shapes. Define local transforms, collision ownership, stable IDs and safe instance updates. |
| Decorations | Source images, placement identity, position, flips, brightness and Z-layer. | Stable definition and asset IDs, parent transforms, optional image export, dependencies and migration from the current legacy implementation. Rotation and scale require their own support. |
| Nine-patch elements | Texture and patch cells, tiling, openings, rectangle, optional collision, Z-layer and brightness. | Define how patch material moves into the shape model; preserve openings and runtime collision independently of visual export. |
| Actors, objects and helpers | Entity placements, registered instance defaults and overrides, event and teleporter references. | Remap internal IDs and links, validate external links, preserve behavior and distinguish authored state from live simulation. A visual image does not preserve gameplay. |
| Physics and moving elements | Runtime object behavior and movement. | Parent attachments, child-local transforms, simulation ownership and serialization require explicit contracts. |
| Sky and backgrounds | Engine sky service; separate reusable background layer compositions. | Keep independent from prefab content and level-element grouping. |
| Tree, selection and inspector | Terrain selection and tree; separate object, decoration and nine-patch controls. | Cross-type selection, hierarchy, pivot, grouped transactions, conflict recovery and a distinct prefab-editing context. |
| Assets and database | Registered materials and objects coexist with path-backed images. | Define authoritative records, stable references, dependency closure, validation and migrations before binding new editor surfaces. |

## Inspector and status candidates

Show available source/definition identity, override state, missing dependencies and editing context. Terrain can expose contour and hole counts and validation state; its material blend data should not be advertised as functional until supported. Decorations can show source, placement identity, flip and effective versus inherited Z-layer. Existing actor/helper fields should distinguish defaults, authored overrides and live values where available. Nine-patch inspectors can show whether patch settings are inherited or overridden. Background-layer properties belong in their own composition workspace. Inactive collision routes and foreground/background passes should not be presented as active settings.

## Order of work

1. Establish database records and stable identities for prefab definitions, elements, assets and references; specify dependency closure, validation and migration from legacy storage.
2. Define the versioned composite graph, local transforms, parent ownership and runtime terrain/interaction guarantees.
3. Implement cross-type selection, hierarchy and transactional prefab editing; then linked and detached instances with safe updates.
4. Design optional decorative-image and subgroup exports, including bounds, transparency, pivots, Z-order and registration. Keep runtime terrain and interactive components separate.
5. Measure and implement efficient reusable instances without dropping collision or simulation.

Signed: President.
