# Backgrounds and sky

## Overview

Registered backgrounds combine reusable image-layer templates with level-owned compositions. An optional procedural sky renders behind authored backgrounds. These systems share existing simulation and environment time rather than introducing their own game calendar.

## Create and attach a background

Place PNG artwork under the project's `images/background/`, including subfolders. In **Database > Background Layers**, create or edit a template, choose an existing project PNG and refresh the image list as needed. A template supports sheet frames, timing and layer defaults. External image import remains separate.

In **Database > Backgrounds**, create a composition for the owning level. Resolve dirty shared drafts before structural creation. In **Level > Background layers**, choose the composition, then use **Save attachment + preview**. Creation and attachment are separate: an attachment failure leaves the registered definition available for retry.

A missing attachment retains the legacy background. An explicitly empty composition intentionally has no authored layers. Existing levels are not migrated automatically.

## Separate background ownership

Managed compositions now render as backgrounds. Older stored `pass` metadata is retained but ignored; there is no active managed foreground-pass switch. Legacy `.bg` scripts keep their distinct loader behavior.

Sky and background compositions are independent from vector terrain and level-element prefabs. They are not flattened into a terrain prefab. New vector starters align the sky attachment's world origin with their zero-based scene; opening an old project does not rewrite its attachment.

## Arrange layers

Add, duplicate, remove and reorder placements. A placement references a shared template and stores sparse overrides. Effective values follow **template defaults → placement overrides → runtime overrides**. Editing a shared template can affect multiple placements.

**Preview drafts** applies a validated captured composition at a safe update boundary. Saving writes source separately. The displayed revision/current-or-stale indicator distinguishes the preview from newer drafts.

After previewing, enable **Arrange layers in viewport**. Drag an unlocked visible layer; release creates one undoable draft edit. Esc/right click cancels the gesture. Middle drag pans; Ctrl+wheel zooms. Eye/solo/lock are temporary editor views, not runtime visibility properties. Picking uses image bounds rather than alpha pixels.

**Reset runtime layer** clears runtime overrides and restarts its motion/animation. Dragging is refused while a runtime position override is active. Failed previews preserve the previous active composition. Animation continuity depends on compatible identities and clip settings; undoing deletion does not resurrect old runtime state.

## Sky and environment

Levels opt in with a sky profile and attachment. The profile supplies a cyclic palette, stylized sun/moon projection, bounded procedural clouds and weather appearance mappings. Transparent background art reveals the sky; opaque art conceals it.

Calendar time controls celestial phase. Cloud movement uses simulation-time deltas, freezes on pause and does not reset merely because wind changes. The horizon parallax default is 1%: one metre of horizon movement per 100 metres of foreground movement.

This is not an Earth ephemeris. Lunar phase/orbit, stars, multiple cloud layers, cast shadows and sky-driven terrain lighting remain later work. Rotation, mirrored layer scale and custom background shaders are not exposed by the current background adapter.

Documentation: Wiktor · 10 December 2026.

Sky is an independent in-engine system. Background compositions are separately reusable layer definitions, not members of level-element prefabs. Managed background pass metadata from older records is retained but ignored; all managed layers render as backgrounds. Legacy `.bg` scripts retain their separate loading path.
