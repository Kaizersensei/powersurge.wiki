# Projects and assets

## Overview

A source project owns authored levels, definitions and assets. Runtime progress, preferences and recoverable editor drafts have separate storage. A playtest uses a disposable copy instead of becoming another owner of source content.

## Create, open and copy

**File > New project** creates an independent project from the bundled content. **File > Open project**, Recent projects, and `--project <folder-or-manifest>` open an existing project. **Save project copy** creates a new project identity in a new destination; it excludes local progress, preferences and recovery data.

The project manifest is `powersurge.project.json`. Authored content lives in `content/`; local state belongs to `.powersurge/`. Keep local state out of shared project distributions. Source editing opens the authored entry level rather than allowing a progress save to select a different scene.

An existing project is not refreshed automatically when engine assets change. Unknown or newer project formats are refused without rewriting them. Copy destinations must be new folders with an existing parent and cannot be inside the current project or a disposable laboratory.

## Resource organization

For engine development, editable shared resources live under `assets/game/`; maintained level, database and script definitions remain under `labs/content/`. Builds combine those inputs. Within an independent project, edit its own content.

| Resource | Current content location |
| --- | --- |
| Terrain color textures | `images/textures/` |
| Wall images | `images/walls/` |
| Background images | `images/background/` |
| New generated image families | `images/generated/` |
| Bitmap font images | `images/fonts/` |
| Music and sound clips | `audio/music/`, `audio/sounds/` |

Definitions remain in their corresponding definition folders. Putting a texture in a directory does not register it as a terrain material. Supported legacy runtime reads retain compatibility, but this does not migrate existing projects or redirect every authoring write. Wall patches remain bound to their explicit image path. Existing generated families retain their established owner; conflicting owners are refused.

## Saving and recovery

**Save project** saves database drafts, then level edits, and publishes the saved entry setting last. Commits occur per file: an error can leave earlier files successfully saved. Review the reported outcome before retrying. External source conflicts preserve the draft instead of silently replacing disk changes.

Generated-output storage can retain versioned recipes, source fingerprints and output revisions. This storage foundation is not a completed normal-map generator. Back up supplied images and project content independently of builds.

See [Database](Database), [Saves and checkpoints](Saves-and-Checkpoints), and [Building](Building).

Documentation: Wiktor · 3 December 2026.
