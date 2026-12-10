# Engine architecture

## Overview

PowerSurge is a native C/C++ engine derived from Open Surge, with bounded BOR-inspired actor integration, native RPG/world services, Box2D props, SoLoud audio and Dear ImGui authoring surfaces. Its historical Godot laboratory and external EasyRPG editor studies are context, not current runtime dependencies.

## Authority boundaries

| Area | Authority |
| --- | --- |
| Authored content | Versioned project files and their shared workspace drafts |
| Runtime definitions | Immutable catalog snapshot for the current engine session |
| Character movement | Current native platform/controller path |
| Actions and combat | Native actor/action adapter and existing damage services |
| Experimental rigid props | Level-scoped Box2D world |
| Inventory, progression and events | Owned native services with explicit player/character context |
| Calendar and weather | Existing session/environment services |
| UI | Presentation of snapshots and validated command intentions |

Definitions and instances have separate identities. A source record ID is not a live actor lifetime ID; a player's inventory is not owned by whichever model happens to be controlled. Registered references do not bypass runtime eligibility or ownership.

## Vector geometry and derived runtime data

New levels author versioned vector shapes, transforms, contours, holes and editable Bézier nodes. Valid coverage produces drawing triangles and separately sampled native collision masks. Shape identity and authored nodes remain the source; masks are derived collision data, not a second hand-edited terrain model.

The editor keeps an invalid geometric draft separate from its last valid published terrain. Valid edits stage the replacement scene before committing history; failed staging retains the previous state. Save refuses invalid topology and conflicting external file changes. Source saving, material records and gameplay progress remain separate ownership boundaries.

The current vector visual path uses material color/tint with shape brightness. Cell-terrain lighting/bevel caches are another renderer path, not inherited vector behavior. Legacy route partitions are inactive; visual Z-layer is separate from solidity. Recent shared render-queue changes require integrated verification.

## Data flow

Creators edit shared drafts, validate and save source records. A fresh session/test builds its catalog from saved content. Gameplay instances consume that catalog and own mutable state. Presentation reads results and emits owned requests; supported persistence captures selected values for later reconstruction.

Saving a definition does not replace it beneath a running action. Image refresh and staged background previews have specific supported contracts and are not a general hot-reload mechanism.

The database and spatial editor share project ownership rather than writing competing copies. Source content, playtest snapshots and normal progress remain separate. Save All commits per file, while specific structural creation operations have their own guarded publication/recovery rules.

## Reuse and compatibility

EasyRPG supplies reference workflows and historical tooling, not an embedded map/battle interpreter. The BOR adapter implements a bounded native subset rather than all OpenBOR scripts. Material metadata does not automatically implement physical, acoustic or visual consumers. A registered shader profile does not execute arbitrary trusted source through an unimplemented adapter.

Current native lab execution requires no Python or external test framework. Documentation work does not change runtime contracts or accept experiments. See [Building](Building), [Testing](Testing), and [Sources and licenses](Sources-and-Licenses).

Documentation: Wiktor · 10 December 2026.
