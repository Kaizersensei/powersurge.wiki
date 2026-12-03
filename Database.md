# Database

## Overview

Press **F10** or choose **File > Database** to edit reusable definitions. The section list follows EasyRPG's familiar organization, with PowerSurge-specific additions. A displayed category does not guarantee a completed runtime binding. Spatial level composition stays in the native level editor.

## Supported work

| Section | Current supported scope |
| --- | --- |
| Items and effects | Existing item metadata, category, stack limit, recovery-effect reference and HP recovery |
| Dialogue & Choices | Message, ordered choices, per-choice information and outcome-event references |
| Switches and Variables | Existing names/defaults; variable ranges can expand, while scope and unsafe narrowing remain protected |
| Common Events | Supported typed commands, registered references and bounded forward branches |
| Fields | Existing horizontal wind definitions and service requests |
| Levels and Sequences | Registered level properties, ordered routes and guarded new-level creation |
| Terrain, Lights, Lighting, Shader Profiles | Rendering definitions with explicit runtime limitations |
| Backgrounds and Background Layers | Shared compositions, layer templates and creation workflows |
| Skies | Registered sky profiles and their supported sky/cloud presentation |

Unsupported original fields remain unavailable with explanations. Item prices belong to shop offers. A wind acceleration request is not proof of actor-force application. Point/spot light records and calendar lighting fields do not establish local-light rendering or time-driven terrain light.

## Shared drafts and saves

Each stable record ID has one shared draft, including nested editing windows. Switching records retains edits. **Ctrl+S** saves the focused record; **Ctrl+Shift+S** saves dirty records individually. **Ctrl+Z/Y** controls document history outside active text edits. Source data and forms share validation and history.

Validate checks the catalog with the candidate edit. Save refuses malformed records, broken references, unsafe structural changes, newer formats and conflicting disk edits. Unknown fields survive round trips. **Save All is not a multi-record transaction**: earlier saves can succeed before a later failure.

Dirty drafts have recovery revisions. Closing offers saving, keeping recovery or continuing. Discard/reload needs confirmation. Conflicting or unknown recovery data is preserved for resolution.

## Runtime changes and creation

Definitions are normally pinned to an immutable session snapshot. Save, then start or reload a test to consume changes. Backgrounds have an explicit **Preview drafts** workflow that applies a captured composition safely; this is not general catalog hot reload. Saving does not replace data beneath a live action.

**Levels > New level** creates a scene, terrain document, level record and starter sequence through a coordinated creation operation. Background creation uses shared project ownership as well. These specific workflows do not imply unrestricted creation/deletion across every database family.

Continue with [Quests, dialogue and events](Quests-Dialogue-and-Events), [Projects and assets](Projects-and-Assets), [Lighting](Lighting), or [Backgrounds and sky](Backgrounds-and-Sky).

Documentation: Wiktor · 3 December 2026.
