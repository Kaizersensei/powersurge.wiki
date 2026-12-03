# Getting started

## Overview

This guide takes you from the main menu to a small saved level and an isolated playtest. It uses the current native application, its bundled content and the existing shared material library. See [Feature status](Feature-Status) for supported capabilities and remaining limits.

## 1. Open the editor

Start the application and choose **Editor** from the main menu. The editable bundled project opens in spatial editing mode. **F12** switches between editing and play; **F10** opens the database. **F1** shows searchable editor commands and quick tips.

The bundled project is editable content inside the application installation. **Rebuilding the application replaces the build folder, including bundled edits and saves.** Use an independent project for work you want to keep.

## 2. Create an independent project

Choose **File > New project...**. In the Project workspace dialog, enter a new project-folder path under an existing parent folder, outside the application build folder. Enter a project name and choose **New project**.

The destination folder must not already exist. The application copies its bundled starting content and opens the new project. Normal gameplay progress is not imported. If you have already edited the bundled content and want to keep those edits, save them first and use **File > Save project copy...** instead.

Before changing projects, save or discard existing terrain, placement and database drafts. Stop an active playtest first. [Projects and assets](Projects-and-Assets) explains the different project commands and what they copy.

## 3. Create a practice level

1. In the database, choose **Levels**, then **New level...**. Project creation opens the database; use F10 to open it if needed.
2. Set **Name** to `Practice room` and **Stable key** to `practice-room`. Leave the organizational parent empty for this example.
3. Choose **Create level**. The project receives a new level and its one-level starter sequence.
4. On the new level record, choose **Open for spatial editing...**, then confirm with **Open source**.

Use a unique key if `practice-room` already exists. Stable keys use 1–48 lowercase letters, digits or hyphens and begin with a letter. Creation writes the new source records immediately; it is separate from undoing a brush stroke or an ordinary record edit.

The new scene has a player, camera, shared runtime setup and a safe starter floor. Close the database with **Close database** or F10 to work on the level canvas. Keep the floor while learning the tools. You do not need to recreate the common gameplay services in each level.

## 4. Shape and decorate the level

Choose a registered material in the **Materials** palette, then use the terrain tool to extend the floor. Drag to paint; right-drag erases. Shift plus two clicks draws a straight line. Esc or right click cancels an unfinished line.

Middle drag pans, Ctrl+wheel zooms, and middle click samples the active tool's target. Click an entity or decoration palette entry to arm placement, or drag it onto the level and release to place one instance. Undo is available for supported edits.

Continue with [Terrain and materials](Terrain-and-Materials), [Wall Tool](Wall-Tool), or [Backgrounds and sky](Backgrounds-and-Sky) when the small scene works. Keep spatial placement in the level editor and reusable definitions in the [Database](Database).

## 5. Save the project

Choose **File > Save project...**, then **Save project** in its dialog. This saves database drafts and spatial edits before saving the current authored entry level. Check the result; a later failure can leave earlier files successfully saved.

For individual operations, the database's **Save** saves a record, while **File > Save all level edits** saves terrain and placements. **Ctrl+S depends on the active surface**, so use the named commands when learning. [Editor basics](Editor-Basics#save-the-right-content) has the save reference.

## 6. Playtest and return

Choose **Test > Test saved source...**, or open the database and choose **Test saved project**. Confirm the replacement. The test starts from saved content with separate progress. Press F12 to resume gameplay if the test is in edit mode.

To return, use **Test > Stop owned test...** or the database's **Stop test / return to source**, then confirm. The source scene restarts with its authoring workspace retained. Test progression and test-only spatial edits are not imported.

The retained source database still edits source definitions during a test. It is not a disposable copy just because a playtest is running. Save those source definitions and reload the test to try them. See [Testing](Testing#test-your-saved-project) for the full source/test workflow.

You now have an independent project, a saved authored level and a way to test it without using normal game progress. To connect more scenes, continue with [World exploration](World-Exploration).

Documentation: Wiktor · 3 December 2026.
