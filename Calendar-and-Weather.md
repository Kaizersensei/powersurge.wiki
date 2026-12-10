# Calendar and weather

## Overview

PowerSurge separates simulation time, authored calendar time and interface animation. A calendar slowdown is not a global slow-motion effect. Weather and sky consumers read shared environment state instead of advancing independent clocks.

## Calendar and policy

The native calendar projects elapsed game time through an authored year, months and named phases. Supported events can advance calendar time by a configured amount. No offline wall-clock passage is implied.

Owned menu policy can pause gameplay while UI animation continues. Dialogue can slow calendar progression and lock participant input while the rest of the world keeps its supported simulation behavior. Overlapping owners retain their requests; closing one window must not cancel another owner's policy.

Time skips do not fast-forward every actor or replay an arbitrary event schedule. General scheduled-event catch-up remains a separate capability.

## Weather context

The existing weather system uses authored seasonal and regional context, including hemisphere. **F10 > Levels** exposes supported region, hemisphere, indoor, preset and multiplier properties. Several levels can refer to shared regional state; level travel should not create a replacement clock just to draw different weather.

The environment view distinguishes atmosphere before indoor suppression from locally masked weather. The sky can use the former while local precipitation respects the level's indoor state. These are presentation inputs, not new weather authorities.

Packed cosmetic particles and owned wind ambience provide bounded environment presentation. Cosmetic particle density does not set gameplay force. Dedicated precipitation audio and wider water, fire, material and environmental reactions remain incomplete.

## Fields and sky

**Database > Fields** edits existing horizontal wind definitions, including fractional strength and direction. The current binding produces owned acceleration requests; actor-force application, spatial placement and audio/particle assignments are separate prerequisites.

The [sky](Backgrounds-and-Sky) uses calendar-derived celestial phase and simulation-driven cloud motion. The existing cell-terrain [lighting](Lighting) path is static; the current vector renderer uses color/tint and shape brightness instead. Neither a sky attachment nor a calendar profile supplies time-driven vector terrain illumination.

Documentation: Wiktor · 10 December 2026.
