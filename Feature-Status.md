# Feature status

## Overview

This snapshot describes the current repository on **10 December 2026**. Source availability, a tested checkpoint and an accepted downloadable build are separate scopes. Recent source changes are not automatically present or verified in an older installation.

**Current** means a scoped implementation exists. **In development** means incomplete integration or verification. **Planned** identifies future work; historical proofs do not establish current support.

## Capabilities at a glance

| Area | Current scope and remaining boundary |
| --- | --- |
| New levels and starter projects | Vector terrain around world zero; existing content is not automatically converted |
| Vector authoring | Closed templates, multipoint, Line/Freehand outlines, editable nodes/curves, holes, Carve/Add area, knife, duplication, marquee and corner deformation; complex/manual interaction still needs review |
| Vector rendering | Registered repeating color/tint textures and shape brightness; cell normal-lighting/bevel/blend effects are not yet bound to vector shapes |
| Terrain collision | Derived sampled native masks and per-shape solidity; old green/yellow route partitions are inactive |
| Editor selection/tree | Terrain multi-selection and shared fields, Deselect, scene-tree entries/actions for supported elements; general cross-type prefab editing remains pending |
| Shared visual ordering | Source exposes world Z-layer 0–1, actor default0.5 and actor > terrain > decoration tie priority; recent ordering/brightness integration needs verification |
| Decorations/assets | Recursive decoration PNG registration and Refresh Assets; images and registered terrain materials have distinct ownership |
| Source projects and database | Create/open/copy, shared drafts, guarded saves and separate test progress; unbound categories remain unavailable |
| Nine-patch walls | Rectangle/slicing/opening/optional collision workflow remains separate from vector shapes; recent clipping/Z changes need verification |
| Cell lighting/study | Existing opt-in static normal lighting and visual bevel work remains on its older renderer/study path; not a vector feature |
| Sky/backgrounds | Independent sky service and reusable background compositions; managed foreground/pass switches are inactive |
| BOR, RPG, quests and progress | Existing bounded native services; full script compatibility, campaign integration and broad editor coverage remain ongoing |
| Audio/perception and shared UI | Existing backend and bounded service/presentation work; complete stealth, soundboards and all-menu migration remain incomplete |
| Box2D props | Experimental actor influence in its lab; general actor switching, reciprocal support and vector integration are not implied |
| Prefabs/families | Database-first definitions, grouping, linked instances and decorative export remain planned; terrain must stay live runtime geometry |
| Companion-map generation | Planned; safe output/recipe storage is a separate foundation |
| Multiplayer/riding/taming | Deferred future work |

## What changes in a new level

**New level...** now creates a vector terrain document and removable floor plus its source scene and starter sequence. There is no terrain-model chooser. An older explanatory caption can still say “cell-terrain”; it does not describe the current output.

The old paint/erase/Shift-line instructions do not define vector authoring. Use the Shape tools palette, Pick, editable points and explicit shape operations. A saved material-library filename containing `cell` also does not select the terrain model. Read [Getting started](Getting-Started) and [Terrain and materials](Terrain-and-Materials).

## Verification limits

Earlier vector checkpoints established geometry, authoring, collision and focused slope behavior. They do not certify every mouse gesture, large scene, material effect or later December 10 change. Recent asset refresh, brightness, common Z ordering, retired route/pass controls and build-preservation changes need checks in a matching build.

No new engine build or gameplay tests were run for this documentation update. The wiki distinguishes source behavior from runtime acceptance and preserves existing projects rather than treating documentation changes as migrations. See [Roadmap](Roadmap), [Testing](Testing), and [Prefab readiness](Prefab-Readiness).

Documentation: Wiktor · 10 December 2026.
