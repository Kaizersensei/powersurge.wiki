# Roadmap

## Overview

These are accepted directions and unresolved integrations found in the current documentation. They are not delivery dates or a promise that every historical idea will ship. Existing scoped capabilities are listed in [Feature status](Feature-Status).

## Current vector foundation

Current source creates vector levels and provides closed templates/multipoint, Line/Freehand outlines, point/curve editing, holes, in-place Carve/Add area, knife splitting, duplication, marquee and single-shape corner deformation. Those operations are no longer wholly future work. Recent brightness, asset refresh and shared Z ordering still need integrated verification. See [Terrain and materials](Terrain-and-Materials) and [Feature status](Feature-Status).

## Authoring priorities

- Refine cross-type selection, scene organization, hierarchy, pivots and complete transactions across element types.
- Establish authoritative database definitions, stable references and dependency/migration rules before prefab authoring and safe linked-instance updates.
- Add ordered family inheritance and demonstrated family interactions.
- Expand supported database forms against existing native services, BOR-aligned actor/animation authoring and soundboards.
- Develop vector material effects and efficient large-scene authoring. In-place Boolean edits do not implement a general non-destructive Boolean-group editor.
- Keep terrain live runtime geometry. Retain the separate wall workflow until unified-shape parity and migration are proven.

Existing projects remain independent. Deliberate migration and manual verification must preserve creator-authored content; a source feature or isolated geometry check does not finish a full editor workflow.

## Runtime and rendering integration

General physics object definitions, reciprocal actor/prop behavior, actor physics handoffs, live terrain synchronization and durable reconstruction remain incomplete. Stable schemas and real consumers must precede claims of finished editor support.

Static normal lighting and bevels exist on the cell-renderer/study path. Their vector equivalents are not yet bound. Calendar/weather terrain-light binding, local lights, cast shadows and gameplay illumination queries remain pending. Companion-map generation needs an actual validated generator in addition to the existing safe output storage.

Broader ability activation, projectile recipes, audio/perception authoring, environmental reactions and extended connected-gameplay acceptance remain integration work. A standalone proof or a supported record field is not completion of those systems.

## Deferred direction

- Unify music playback under one controller first; then resolve the title loop continuing into gameplay and menus that have their own music. Deferred; no audio changes in the current terrain work. Signed: President.

Single-player foundation and connected play take priority over multiplayer gameplay. Riding and player-owned taming remain deferred behind that foundation. Wider procedural terrain, foliage, water, generators and import studies require their own evaluation; browser export is optional.

Historical minigame brainstorms and unconfirmed references remain outside the committed roadmap. No current implementation is inferred from them.

Documentation: Wiktor · 10 December 2026.

See [Prefab readiness and inspector inventory](Prefab-Readiness) for the current cross-surface prerequisites and property audit.

### Future prefab asset export

Prefab groups may eventually be exported as a flat image, or as subgroup images with a parent. A fully flattened image can include terrain visually, but an image alone does not carry collision or gameplay flags. Composite prefabs retain the collision shapes and flags of their members. Sky and background compositions are separate from level-element prefabs. Prefab work is paused while its workflow is reviewed; related data contracts and implementation remain to be decided.

Signed: President
