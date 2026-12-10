# Physics and interactions

## Overview

Box2D is integrated for an **experimental physics-prop laboratory**. Normal character movement retains its native controller. Current prop interaction is one-way influence from the controlled actor, not a completed reciprocal actor/rigid-body system.

## Try the lab

Open **F12 > Test > Laboratories > Physics objects**, or use `powersurge.exe --lab physics` from the runtime folder. Confirm replacement of the current level and resolve unsaved work. The lab owns disposable content and progress.

In the Objects palette, search for **BSL Physics** entries. Place a prop and resume with F12. The lab's controlled actor can push props through a driven hurtbox proxy; active attack hitboxes can apply an impulse once per attack activation and prop. Shapes, mass and off-center impacts affect the result.

These entries use experimental compiled definitions and placeholder presentation. They are not a stable editable physics registry or a finished general authoring contract. Provisional force values are not gameplay balance guarantees.

## Current boundary

The lab rebuilds its terrain contour snapshot after level editing. Active-gameplay terrain synchronization, reciprocal actor support/blocking, actor mode switching, durable reconstruction and broader scene transitions remain incomplete. Only the currently controlled actor's valid proxy is supported in this slice.

Native Wall Tool collision does not automatically supply a Box2D collider. Visual terrain bevels do not change physical geometry. Material images do not imply friction, buoyancy, damage, flammability or acoustic properties.

## Vector terrain boundary

Vector authoring produces native actor collision from valid shape coverage. It does not by itself establish Box2D terrain synchronization, actor physics switching or reciprocal prop support. Do not treat the older prop course's contour snapshot as proof that every vector edit reaches Box2D. See [Terrain and materials](Terrain-and-Materials).

## Planned integration

Actors need a single authoritative motion controller at a time. A future physics-mode handoff must retain identity, action state and progression without competing transform writers. General physics object/prefab authoring, jointed constructions and combat-to-physics formulas require stable definitions and demonstrated consumers.

Riding, player-owned taming, water/buoyancy and material reactions remain future work. Earlier isolated proofs are not evidence that these systems are ready for a game. See [Feature status](Feature-Status) and [Roadmap](Roadmap).

Documentation: Wiktor · 10 December 2026.
