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

## Data flow

Creators edit shared drafts, validate and save source records. A fresh session/test builds its catalog from saved content. Gameplay instances consume that catalog and own mutable state. Presentation reads results and emits owned requests; supported persistence captures selected values for later reconstruction.

Saving a definition does not replace it beneath a running action. Image refresh and staged background previews have specific supported contracts and are not a general hot-reload mechanism.

The database and spatial editor share project ownership rather than writing competing copies. Source content, playtest snapshots and normal progress remain separate. Save All commits per file, while specific structural creation operations have their own guarded publication/recovery rules.

## Reuse and compatibility

EasyRPG supplies reference workflows and historical tooling, not an embedded map/battle interpreter. The BOR adapter implements a bounded native subset rather than all OpenBOR scripts. Material metadata does not automatically implement physical, acoustic or visual consumers. A registered shader profile does not execute arbitrary trusted source through an unimplemented adapter.

Current native lab execution requires no Python or external test framework. Documentation work does not change runtime contracts or accept experiments. See [Building](Building), [Testing](Testing), and [Sources and licenses](Sources-and-Licenses).

Documentation: Wiktor · 3 December 2026.
