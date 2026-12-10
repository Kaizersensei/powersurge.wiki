# Projects and assets

## Overview

A project owns its authored levels, reusable definitions and assets. Source editing, normal gameplay progress and disposable playtests have separate purposes and storage. Start with an independent project outside the application build folder if you want to keep work across rebuilds.

## Choose a project command

| Command | Use it to |
| --- | --- |
| **File > New project...** | Copy the bundled starting content into a new independent project |
| **File > Open project...** | Open an existing project folder or its `powersurge.project.json` manifest |
| **File > Recent projects** | Reopen a known project |
| **File > Save project copy...** | Copy the currently mounted saved source content into a new project and open it |
| **File > Save project...** | Save the current source project's definitions, spatial edits and authored entry level |

New and copy operations ask for a typed destination path and project name. Use a new folder under an existing parent. Existing destinations are refused, and the source is not moved. A destination cannot overlap the source or sit inside disposable lab storage.

Project replacement requires clean terrain, placement and database drafts. Stop an active test or pending transition first. **Save project copy** is a source-content copy, not a way to capture unsaved drafts or gameplay progress. Save the content you want to copy before using it.

Opening a project enters its saved authored entry level. To make another scene the source entry, open that scene for spatial editing, then use **Save project**. This entry setting is separate from the destination recorded by a gameplay progress save.

## New project and terrain model

The maintained bundled starter is vector-based (template version3), with its player, terrain and sky origin aligned to world zero. **New project** copies the content shipped in that application's bundle; an older bundle can therefore provide an older seed. **New level** in current source creates vector terrain independently of that older dialog caption.

**Open project** and **Save project copy** preserve the project's authored files and terrain model. They do not convert cell scenes or earlier vector prototypes. The `.json` extension or a material path containing `cell` is not a terrain-model selector. Inspect and back up existing content before any deliberate migration.

## What belongs to the project

| Location within a project | Purpose |
| --- | --- |
| `powersurge.project.json` | Project identity, name and authored entry-level setting |
| `content/` | Authored scenes, database records, scripts and game assets |
| `.powersurge/` | Local source-session state, preferences and recoverable authoring drafts |

The copy workflow gives the destination a new project identity and omits local progress, preferences and recovery. Keep local state out of shared content distributions. Back up authored content independently; recovery files and project copies are not a complete backup policy.

One editing process owns a project at a time. Unknown/newer project formats and conflicting external manifest edits are refused without rewriting them. Close the other editor or resolve the reported source problem before retrying.

## Add and organize resources

The paths below are relative to the project's `content/` directory.

| Resource | Current location |
| --- | --- |
| Terrain color textures | `images/textures/` |
| Wall images and their per-texture patches | `images/walls/` |
| Background PNGs | `images/background/` |
| New generated image families | `images/generated/` |
| Bitmap font images | `images/fonts/` |
| Music and sound clips | `audio/music/`, `audio/sounds/` |
| Project database index and definitions | `database/project.json`, `database/records/` |

Definitions remain in their corresponding definition folders. Adding a PNG does not automatically register a terrain material or assign physical/acoustic properties. Background and wall pickers have their own refresh commands and supported formats.

Existing projects keep their files and supported legacy read compatibility. The organized bundled folders do not automatically migrate creator projects. Wall patches remain bound to the explicit image path. Existing generated families retain their established owner; conflicting owners are refused. Generated-output storage is a foundation, not a completed companion-map generator.

For engine contributors, shared resource inputs live in `assets/game/`; maintained level, database and script definitions remain in `labs/content/`. Builds combine those inputs. An independent project owns its copies and is not refreshed automatically from either source root.

## Save and recover

Use **Save project** from a permanent source project with its playtest stopped. It saves database drafts, then level edits, and records the current entry setting last. Files commit individually: earlier successful saves remain saved if a later operation fails. Read the reported result instead of assuming the whole project rolled back.

For a conflicting database record, keep or copy the draft before choosing how to reconcile the external file. **Discard and reload** explicitly abandons that record's unsaved edits. Unknown recovery data is preserved for review.

If project creation fails after copying begins, the incomplete destination can be preserved with an explanation. Inspect and back it up before choosing a different destination or resolving the cause; an existing folder will not be overwritten on retry.

The bundled application project lives inside build output. The manual build script stages a replacement and preserves build-folder images and user-owned or modified files; the previous installation is retained. Close the application and see [Building](Building) before rebuilding. See [Database](Database) for record editing and [Testing](Testing) for source/test ownership.

Documentation: Wiktor · 10 December 2026.

Decoration PNGs in images/decoration and its subfolders are registered when a level loads. The decoration palette displays their relative paths, and placements save a path-derived stable definition. Keep the path unchanged after placing an image; moving or renaming it changes the definition. Invalid or oversized images are skipped and reported in the log. Signed: President.


In the level editor, File > Refresh Assets rescans the active project's decoration, texture, background and wall image lists without changing level placements or unsaved drafts. The status shows the active content location and decoration count. Existing placed decorations retain their current image until the level is reloaded; removing a file hides it from the refreshed palette but does not delete placements. Registered terrain material definitions remain separate from the texture file list. Signed: President.


The bundled editor project can also read raw decoration PNGs from the installation's images/decoration folder, recursively. Installation images take precedence for that bundled project. File > Refresh Assets discovers additions without restarting. Independent projects do not implicitly depend on the installation folder. Signed: President.

