# Getting started

## Overview

PowerSurge is a developing 2D engine and authoring toolkit for responsive action, connected worlds and optional RPG systems. Start with a small playable level, then add the services your game needs. The engine preview is not the full Densetsu game.

The wiki describes current repository capabilities and their limits. An experimental course, a visible database field and a completed game feature are different milestones. See [Feature status](Feature-Status) before depending on a developing system.

## Open the editor

1. Start the native application and choose **Editor** from the main menu.
2. The editor opens the editable bundled project. **F12** switches between spatial editing and play.
3. Use **F10** or **File > Database** for reusable definitions. Spatial placement stays in the level editor.
4. Open **F1** in the editor for searchable commands and shortcut help.

Bundled content is editable. Keep backups outside the application build folder: rebuilding replaces that entire folder, including bundled edits and saves. For durable work, use **File > New project** or **File > Save project copy** to create an independent project. See [Projects and assets](Projects-and-Assets).

## Make a small world

Create a level through the database's **Levels > New level** command. Give it a display name and a stable lowercase key. Resolve existing database drafts and stop an active test before structural creation. A new level has a small safe starting area and uses the shared runtime setup.

Paint with registered [terrain materials](Terrain-and-Materials), add [walls](Wall-Tool), then build a [background](Backgrounds-and-Sky). Configure reusable [items, dialogue and events](Database) through the database rather than duplicating gameplay state in presentation objects.

## Save and test

Save database and spatial edits before choosing **Test saved project**. A test runs from a separate saved-content snapshot with separate progress. **Stop test / return to source** reopens the source scene; it does not restore a frozen copy of the running world. Saved test-only edits are not merged into your project automatically.

Continue with [Editor basics](Editor-Basics), [Database](Database), and [World exploration](World-Exploration). Contributors can use [Building](Building) and [Testing](Testing).

Documentation: Wiktor · 3 December 2026.
