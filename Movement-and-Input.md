# Movement and input

## Overview

PowerSurge combines native platform movement with BOR-inspired action states. Movement tuning belongs to the actor's profile. The current Michio fixture uses its restored authored profile; it is not a universal controller specification for every character.

## Current profile-enabled actor controls

These are the current profile-enabled native actor fixture bindings. The untuned legacy fallback has different raw-key handling. Menus, editing and individual courses can use their own commands; use **F1** for editor help and the active course's instructions.

| Input | Action |
| --- | --- |
| A/D or Left/Right | Horizontal movement |
| W/S or Up/Down | Contextual vertical/traversal input; Down also participates in posture actions |
| L or Space | Jump |
| H | Armed action channel |
| J | Unarmed action channel |
| K | Ranged/subweapon channel when supported |
| Ctrl | Targeting/defense modifier; action combinations depend on the actor |
| Shift | Dash/run-related input |

The native mapping also supplies gamepad actions. Physical gamepad feel and hotplug behavior require device testing; source mappings alone do not certify them. Historical prototype guides used different letters and chords and should not be used as the current control reference.

## Profiles and traversal

The current fixture profile is `physics/michio_sword.physics` inside content. Missing player tuning produces a diagnostic and an untuned fallback; an invalid profile refuses controller activation. Other actors may intentionally have no profile.

The adapter contains movement, jumps, dash/roll, ledge and climbing states, with supported pole, ladder and bar helpers. Availability and transitions depend on authored actions and capabilities. The existence of an animation or state label does not establish every associated mechanic.

## What remains to assess

Startup and connected-level continuity checks establish that the restored profile loads. They do not establish movement feel across slopes, ledges, combat, crowds or physics props. Character-specific tuning and physical-device review remain necessary.

Editor panning and zoom are separate from gameplay camera control. Expanded gameplay-camera authoring and general actor physics-mode switching remain planned. See [Combat and actors](Combat-and-Actors), [Physics](Physics-and-Interactions), and [Editor basics](Editor-Basics).

Documentation: Wiktor · 3 December 2026.
