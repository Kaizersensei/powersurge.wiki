# Testing

## Overview

Use a saved-source playtest to try your own authored project, or a native laboratory to inspect a focused engine feature. Both keep test progress separate from normal gameplay progress. Switching F12 from editing to play in the current source scene is a different operation: it does not create an isolated content snapshot.

## Test your saved project

1. Stop any previous owned test. Save the source project's database drafts and spatial edits; **File > Save project...** can save them together.
2. Choose **Test > Test saved source...**, or the database's **Test saved project** button.
3. Read the replacement message and choose **Continue**. The test starts from saved content with separate progress in the same engine process.
4. Play the scene. F12 can return to editing inside the test level.
5. To consume later source changes, save the source definitions and choose **Reload saved source** in the database, or **Test > Reload owned test...** in the spatial editor.
6. To finish, choose **Stop test / return to source** in the database, or **Test > Stop owned test...** in the editor. Confirm the replacement.

Only one owned test runs per engine instance. Starting a different project or laboratory is blocked while that test owns the session. A pending transition must finish before another lifecycle command can run.

| Action | Spatial editor menu | Database control |
| --- | --- | --- |
| Start from saved source | **Test saved source...** | **Test saved project** |
| Replace the test with a fresh source snapshot | **Reload owned test...** | **Reload saved source** |
| Reopen the original source scene | **Stop owned test...** | **Stop test / return to source** |

The similarly named commands operate on the same owned-test workflow. The database status area shows the source and snapshot so you can confirm which project is being tested.

## Source edits and test edits

| What you edit during a test | Where it belongs |
| --- | --- |
| Retained database definitions opened through F10 | The source project's shared workspace |
| Terrain and placements in the test level | The separate test content copy |
| Gameplay inventory, progression and other test progress | The separate test progress state |

**Saving in the retained database makes real source changes**, even while the test runs. A running test keeps its existing definition snapshot until reloaded. Unsaved source database drafts block Reload; save or explicitly discard them first.

Spatial edits saved inside the test can be retained separately, but Stop does not merge them into the source. Unsaved discarded test content and test progression are disposable. Copy deliberately chosen changes back through an explicit authoring operation if you want to adopt them; there is no automatic source merge.

## Return to your source

Stop reopens the source scene from which the test began, including after a saved-sequence test. It restores source storage ownership and retains the shared authoring workspace. Dirty source database drafts survive Stop, so you can return and continue editing them.

The scene restarts from saved source; this is not restoration of the whole live world as it was before testing. Test progression is not imported. A failed preparation keeps the current source/session available for correction; a failure after teardown preserves source data but can require an application restart.

## Test a sequence

In **Database > Sequences**, save the route and choose **Test saved sequence**. The test starts with its copied ordered route and separate progress. Later source route changes require a reload. Stop returns to the original source scene, even when the tested route began elsewhere.

See [World exploration](World-Exploration#edit-and-test-a-sequence) for sequence editing and [Database](Database) for shared drafts.

## Run a native laboratory

Choose **Test > Laboratories** in the editor and select an interactive course or automatic check. Laboratory replacement asks how to handle unsaved work. From an existing runtime folder, examples are:

```powershell
.\powersurge.exe --lab-list
.\powersurge.exe --lab vector-course
.\powersurge.exe --lab terrain-journey
.\powersurge.exe --lab database-check
.\powersurge.exe --lab physics
```

`--lab-list` is the authoritative list for that executable. Interactive courses retain normal editing. Automatic CLI checks return a result code; an early close is cancellation. Automatic cases launched from the editor keep their result/current level available for inspection.

Labs use the same engine and services as the application, create their own disposable content/progress, and **never rebuild the engine**. Do not invoke internal continuation identities directly or assume a historical launcher exists in the current executable.

## Vector versus older terrain checks

Use the vector course/authoring checks for the new shape workflow. Older `terrain`, `terrain-journey`, lighting and bevel cases still exercise their own supported paths; passing a cell-renderer case does not certify vector rendering or material effects. Source registration also does not mean a later Z/brightness/route-retirement change was executed in that build.

For new vector source levels, verify creation, move/point edits, holes, save/reopen, collision near slopes and fresh source/test return. Keep fixtures and normal progress separate. No runtime tests were run as part of this wiki reconciliation.

## Choose a focused check

| Concern | Example native scenario |
| --- | --- |
| Vector course and authoring | `vector-course`, `vector-editor-check` |
| Vector geometry foundation | `vector-geometry-check` |
| Editor placement and source saving | `editor-contract` |
| Database documents and runtime | `database-check` |
| Source/project test lifecycle | `test-session-check`, `project-session-check` |
| Connected terrain travel | `terrain-journey` |
| Cell-renderer normals and bevels | `terrain-lighting-check`, `bevel-check` |
| Material images and residency | `material-catalog-check` |
| Backgrounds, sky and environment | `background-check`, `background-setup-check`, `sky-check`, `environment-check` |
| Wall slicing and optional collision | `walls-check` |
| UI/save compatibility | `ui-pilot-check` |
| Presentation and window behavior | `presentation-menu-check`, `display-check` |

Explicitly saved laboratory edits or `--keep-lab` retain an owned workspace. Retention does not turn a laboratory into a permanent source project; use **Save project copy** for durable authoring. Labs do not write to canonical fixtures or normal player progress.

A focused passing check establishes its named scope. Physical-device usability, movement feel, sustained performance and complete gameplay acceptance need their own assessment. Keep raw reports, screenshots and recovery data private. Public documentation should describe the behavior and limits without copying those artifacts.

Documentation: Wiktor · 10 December 2026.
