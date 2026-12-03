# Audio and perception

## Overview

The standard native audio backend uses SoLoud with miniaudio output. PowerSurge also contains a bounded spatial-propagation and hearing model. Audible playback and gameplay hearing events have separate contracts.

## Playback and ownership

The shared audio path supports voice mixing and available gain, rate, stereo balance and filtering controls. World and actor emitters keep their own lifetimes; changing menus or levels must not duplicate a loop or leave an expired owner playing.

Music streaming currently retains encoded source bytes in memory through the backend's stream facility. This is not a claim of disk streaming. The existing final output limiter provides sample-peak protection, not reconstructed true-peak limiting.

Audio pause follows owned policy. Dialogue calendar slowdown does not imply slowing music, physical simulation or every sound. Exact behavior depends on the voice's supported scope and pause contract.

## Propagation and hearing

The native acoustic model works with sparse occupancy, material transmission and low/mid/high frequency bands. It can account for obstacles and corners and invalidate cached paths when acoustic geometry changes. Listener thresholds and sound categories constrain gameplay detection.

A cosmetic sound does not automatically emit gameplay noise. A gameplay hearing event can matter outside the player's audible range or camera view. Keep these decisions explicit when authoring an interaction.

Historical demonstrations connected hearing to bounded investigation/search/return behavior. They do not establish complete stealth, vision detection, enemy scheduling or every material interaction in the current game. Collision, visual appearance and acoustic blocking remain separate adapters; new Wall Tool geometry is not automatically acoustic geometry.

## Authoring direction

Place project music under `audio/music/` and effects under `audio/sounds/`. Existing independent projects retain their files and supported legacy read compatibility. Merely adding a clip does not create an action soundboard or hearing recipe.

Material/action soundboards, broader audio-editor surfaces, advanced DSP, device-recovery acceptance and general perception authoring remain developing work. Use supported runtime bindings and keep playback requests distinct from noise emission.

See [Calendar and weather](Calendar-and-Weather), [Presentation](Presentation-and-UI), and [Roadmap](Roadmap).

Documentation: Wiktor · 3 December 2026.
