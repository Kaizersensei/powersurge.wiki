# Terrain and materials

## Overview

Terrain is authored as material-owned shapes over cell coverage. A shape retains its identity and material association; collision and visual presentation derive from that coverage. Decorative imagery and physical behavior are separate concerns.

## Paint and choose materials

In **F12**, choose **Materials** in the palette. Search by category or filename. Selecting a material changes the selected shape and supports undo. Middle click samples the shape/material association. Square and round brushes and straight strokes use the editor's grid and view mapping.

The imported collection separates usable opaque fills from nonopaque and oversized inspection assets. Inspection images are not automatically registered terrain fills. Existing material IDs preserve shape references even if an image path changes. Texture import does not assign physical, acoustic or reaction properties.

The current color consumer supports opaque PNGs up to 1024 pixels per dimension, with an active color-texture budget of 8M pixels (8,388,608). Only textures needed by current coverage become resident. An invalid image or budget refusal preserves the previous assignment.

## Edit definitions

**F10 > Terrain** edits an indexed material library through one shared document. Select a material within the library, edit its supported color, tint, UV and surface settings, then save. A fresh test adopts saved definitions; the running session does not hot-swap its catalog. Image refresh uses the current session's definitions.

The source now includes a texture picker and append-only material creation from an existing draft. These recent additions still need interactive verification. Creation preserves existing material IDs and order; it does not make arbitrary deletion or reordering safe.

Material normal maps and scalar surface response can participate in [static terrain lighting](Lighting). Shape bevel overrides affect appearance without altering collision.

## Limits and direction

Cell coverage retains a 2-pixel collision sampling resolution. Straight square strokes use a continuous swept brush. Visual chunk work and collision regeneration follow the editor's committed changes rather than advancing gameplay while painting.

Multipoint shape authoring, closed-shape hollowing, separate fill/outline presentation, reusable terrain prefabs and broader shape organization remain planned. General alpha terrain rendering, automatic re-import and material-driven physical reactions are not established by the current texture library.

See [Editor basics](Editor-Basics), [Lighting](Lighting), and [Physics](Physics-and-Interactions).

Documentation: Wiktor · 3 December 2026.
