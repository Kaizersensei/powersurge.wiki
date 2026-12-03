# Feature status

## Overview

This is a documentation snapshot of the current repository as reviewed on **3 December 2026**. It is not a claim that every item is included in an accepted downloadable build.

**Current** means a scoped implementation is present and documented. **In development** means an experimental or incomplete integration. **Planned** means accepted direction still awaiting implementation or integration. Historical proofs and unconfirmed proposals do not establish current support.

## Capabilities at a glance

| Area | Status and useful boundary |
| --- | --- |
| Native in-world editor | Current: placement, navigation, undo and supported inspectors; redesign remains planned |
| Independent projects | Current: create/open/copy and source/test separation; existing projects are not automatically migrated |
| Shared database | Current: bounded record families; familiar unbound categories remain unavailable |
| Cell terrain and material libraries | Current: material-owned coverage and registered opaque fills; recent picker/append workflow needs interactive verification |
| Rectangular walls | Current: slicing, openings and optional native collision; physical/acoustic/light adapters remain separate |
| Terrain lighting and bevels | Current: opt-in static directional/ambient lighting and visual relief; no cast shadows or gameplay-light queries |
| Backgrounds and sky | Current: registered compositions, preview, viewport arrangement and stylized sky/clouds |
| BOR-inspired actor/action integration | Current bounded subset; full OpenBOR VM/AI and broad authoring are not established |
| RPG, quest and progress services | Current bounded native services; complete campaign and broad editor coverage remain ongoing |
| SoLoud and acoustic services | Current backend and bounded propagation/hearing model; full stealth and soundboard editing remain developing work |
| Shared UI | In development: conversation/widget pilot and supported inventory interactions; MP meter is a fixture |
| Box2D prop interaction | In development: experimental one-way actor influence; reciprocal support and generic physics authoring remain incomplete |
| Actor physics switching | Planned; isolated proofs do not establish production support |
| Prefabs, families and larger editor redesign | Planned |
| Companion-map generation | Planned; output/recipe storage is a separate existing foundation |
| Multiplayer gameplay and riding/taming | Deferred future work |

## Reading the evidence

A compiled type, an editable data field, a staged runtime demonstration and a public acceptance record answer different questions. A successful package build does not prove movement feel or interactive compatibility. Older guides can describe gaps subsequently addressed, or a historical implementation absent from the current product.

Use each topic's limits and [Roadmap](Roadmap) alongside this table. Technical contributors can consult [Testing](Testing). Project history belongs in [Project history](Project-History), rather than being presented as today's instructions.

Documentation: Wiktor · 3 December 2026.
