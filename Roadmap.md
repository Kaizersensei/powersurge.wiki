# Roadmap

## Overview

These are accepted directions and unresolved integrations found in the current documentation. They are not delivery dates or a promise that every historical idea will ship. Existing scoped capabilities are listed in [Feature status](Feature-Status).

## Authoring priorities

- Complete creator-safe engine/content update merging with explicit conflict reporting.
- Refine selection, overlapping targets, empty-space deselection, scene organization and mode palettes.
- Add ordered family inheritance and demonstrated family interactions.
- Expand supported database forms against existing native services.
- Develop BOR-aligned actor/animation authoring, soundboards and a distinct prefab-editing context.
- Improve terrain shape organization, multipoint authoring and editable stroke/curve controls ([geometry research](Terrain-Geometry-Research)). Add closed triangle, rectangle, ellipse and circle templates, user-created shape prefabs, and parent-owned interior contours for carving holes; support filled and hollow closed shapes.

Recent asset organization, material selection and append-only material creation need integrated interactive review. Existing creator projects retain their content and require explicit migration decisions.

## Runtime and rendering integration

General physics object definitions, reciprocal actor/prop behavior, actor physics handoffs, live terrain synchronization and durable reconstruction remain incomplete. Stable schemas and real consumers must precede claims of finished editor support.

Static terrain lighting is available, while calendar/weather terrain-light binding, local lights, cast shadows and gameplay illumination queries remain pending. Companion-map generation needs an actual validated generator in addition to the existing safe output storage.

Broader ability activation, projectile recipes, audio/perception authoring, environmental reactions and extended connected-gameplay acceptance remain integration work. A standalone proof or a supported record field is not completion of those systems.

## Deferred direction

- Unify music playback under one controller first; then resolve the title loop continuing into gameplay and menus that have their own music. Deferred; no audio changes in the current terrain work. Signed: President.

Single-player foundation and connected play take priority over multiplayer gameplay. Riding and player-owned taming remain deferred behind that foundation. Wider procedural terrain, foliage, water, generators and import studies require their own evaluation; browser export is optional.

Historical minigame brainstorms and unconfirmed references remain outside the committed roadmap. No current implementation is inferred from them.

Documentation: Wiktor · 3 December 2026.

### Future prefab asset export

The prefab editor should support exporting a composite as a static decorative image. A second export option should produce a separate image for each subgroup and a parent that preserves their organization, supporting asset production within the editor. Output format, bounds, transparency, transforms and asset registration remain to be designed when prefab work reaches this feature.

Signed: President
