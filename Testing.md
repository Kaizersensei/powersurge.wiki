# Testing

## Overview

Native laboratories run through the same engine and services as the application. They create owned disposable content/progress and do not rebuild the engine. A focused passing check establishes its named scope, not complete gameplay, performance or creator acceptance.

## Run a laboratory

Use **Test > Laboratories** in the editor. Replacing the level uses the same engine instance and asks how to handle unsaved work. From an existing runtime folder, examples are:

```powershell
.\powersurge.exe --lab-list
.\powersurge.exe --lab terrain
.\powersurge.exe --lab terrain-journey
.\powersurge.exe --lab database-check
.\powersurge.exe --lab physics
```

`--lab-list` is the authoritative list for that executable. Interactive courses retain normal editing. Automatic CLI checks return a result code; an early close is cancellation. Automatic cases launched from the editor keep their result/current level available for inspection.

## Choose a focused check

| Concern | Example native scenario |
| --- | --- |
| Editor placement and source saving | `editor-contract` |
| Database documents and runtime | `database-check` |
| Source/project test lifecycle | `test-session-check`, `project-session-check` |
| Connected terrain travel | `terrain-journey` |
| Terrain normals and bevels | `terrain-lighting-check`, `bevel-check` |
| Material images and residency | `material-catalog-check` |
| Backgrounds, sky and environment | `background-check`, `background-setup-check`, `sky-check`, `environment-check` |
| Wall slicing and optional collision | `walls-check` |
| UI/save compatibility | `ui-pilot-check` |
| Presentation and window behavior | `presentation-menu-check`, `display-check` |

Do not invoke internal continuation identities directly or assume a scenario from a historical launcher exists in the current executable.

## Protect source and progress

Lab runs never write to canonical fixtures or normal player progress. Run configuration and cleanup belong to the native runner. Explicitly saved edits or `--keep-lab` retain an owned workspace; retaining a lab does not turn it into a permanent source project. Use the supported project-copy workflow for durable authoring.

For project playtesting, save source edits and start **Test saved project**. Reload takes a new saved-content snapshot. Stop returns to the source scene without importing test progress or merging changed test content.

Keep raw reports, screenshots, local paths and recovery files private. Public documentation should state behavior and limitations without copying those artifacts. This documentation pass adds no new gameplay-test or release-acceptance claim.

Documentation: Wiktor · 3 December 2026.
