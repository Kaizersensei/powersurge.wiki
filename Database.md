# Database

## Overview

Press **F10** or choose **File > Database...** to edit reusable definitions. Choose a section, then select a record with one click. The selected record occupies the main editing area; deeper detail windows share its underlying document. World simulation pauses while the database is open.

The section list follows EasyRPG's familiar organization, with PowerSurge-specific additions. A displayed category can still have an unavailable binding. Spatial level composition stays in the native level editor.

## Edit an existing definition

1. Select the relevant section and an existing record.
2. Edit the supported form fields. An asterisk marks a dirty record in the list; switching records retains its draft.
3. Choose **Validate** to check the edited record with the saved catalog.
4. Choose **Save**, or **Save all** for several dirty documents. Review the result if any record fails.
5. Start or reload a saved-source test to consume changed definitions.

For example, select an existing item in **Items**, change its name or description, validate and save. This changes reusable content; it does not grant the item to the player. A supported recovery effect changes the item's configured HP recovery, not its inventory quantity or shop price.

## Supported work

| Section | Current supported scope |
| --- | --- |
| Items and Effects | Existing item metadata, category, stack limit, recovery-effect reference and HP recovery |
| Dialogue & Choices | Message, ordered choices, per-choice information and outcome-event references |
| Switches and Variables | Existing names/defaults; bounds may expand, while scope and unsafe narrowing remain protected |
| Common Events | Supported typed commands, registered references and bounded forward branches |
| Fields | Existing horizontal wind definitions and service requests |
| Levels | Registered level properties and guarded new-level creation |
| Sequences | Names and ordered registered-level routes, with saved-sequence testing |
| Terrain | Indexed material libraries and supported material/visual parameters |
| Lights, Lighting, Shader Profiles | Rendering definitions with explicit runtime limitations |
| Backgrounds and Background Layers | Shared compositions, layer templates and creation/preview workflows |
| Skies | Registered sky profiles and their supported sky/cloud presentation |

Unsupported original fields remain unavailable with explanations. Prices belong to shop offers; this item form does not create an economy editor. A wind acceleration request is not actor-force application. Point/spot light records and calendar lighting fields do not establish local-light rendering or time-driven terrain light. The current vector renderer consumes registered color/tint and shape brightness, not the cell terrain normal-lighting/bevel pass; editing those material fields does not port that renderer.

Continue with [Quests, dialogue and events](Quests-Dialogue-and-Events), [Terrain and materials](Terrain-and-Materials), [Lighting](Lighting), or [Backgrounds and sky](Backgrounds-and-Sky) for those specific workflows.

## Shared drafts and shortcuts

Each stable record ID has one shared draft in the workspace, including nested editing windows. A label, file location and live actor identity are separate from that record ID.

| Command | Effect |
| --- | --- |
| **Save** / Ctrl+S | Save the focused record; a focused Record details window saves that shared record |
| **Save all** / Ctrl+Shift+S | Save dirty database documents individually |
| **Validate** | Check the candidate edit without saving it |
| **Undo / Redo** / Ctrl+Z/Y | Move through document history outside active text editing |
| **Find usages** | Follow supported registered references |
| **Copy source** | Copy the current draft text for manual comparison or recovery |
| **Discard and reload** | After confirmation, discard this record's unsaved draft and reload its file |

Forms and **Source data** edit the same document. Unknown fields survive supported round trips, but retaining a field does not implement its behavior. Reference pickers use existing registries; a valid reference must still satisfy runtime ownership and eligibility.

## Validation and recovery

Save refuses malformed records, broken references, unsafe structural changes, newer formats and conflicting external edits. It stages and verifies an individual file before replacement and retains a previous-good copy. **Save All is not a multi-record transaction**: earlier saves can succeed before a later failure. Resolve interdependent edits in dependency order.

Closing with dirty records offers **Save all and close**, **Keep recovery drafts and close**, or **Keep editing**. Keeping recovery does not publish the draft or clear its dirty state. Reopen the database and save or explicitly discard those drafts before changing projects or starting/reloading a test. External conflicts and unknown recovery data are preserved rather than silently overwritten. Copy the draft before abandoning it if you need to reconcile changes manually.

Limits include 4,096 indexed records, 1 MiB per record, 64 MiB total record data and 128 undo entries per document. Invalid drafts can remain editable while you correct them; save/test operations require valid content.

## Create levels and other supported records

**Levels > New level...** creates a source scene, **vector-terrain document**, level record and one-level starter sequence around world zero. There is no cell/vector selector; the old cell-terrain dialog description is stale. It requires clean drafts, no pending creation recovery and a stopped test. Creation writes the structural change immediately; ordinary record undo does not delete the resulting level. [Getting started](Getting-Started#3-create-a-practice-level) gives a complete example.

Backgrounds and Background Layers have their own creation workflows. Terrain has recent append-only material creation in source, with existing identities/order protected and interactive verification still pending. These features do not imply unrestricted creation or deletion in every database family.

If **Resolve creation recovery** appears, resolve the reported interrupted operation before saving records or testing. Known committed records are retained; conflicting or unknown files remain available for review. Do not retry under a new key merely to hide an unresolved creation error.

## Apply changes to gameplay

Definitions normally remain fixed for a running session. Saving source changes does not replace data beneath a live action. Use **Test saved project**, then **Reload saved source** after later saved changes. The editor Test menu calls those actions **Test saved source...** and **Reload owned test...**.

An active playtest retains this source workspace. Editing and saving its shared database still changes source definitions; that database is not a disposable test copy. Unsaved source drafts survive **Stop test / return to source**. Test spatial edits and progress remain separate. See [Testing](Testing#source-edits-and-test-edits).

Background **Preview drafts** is an explicit exception that safely previews captured background records. It does not save them or establish general catalog hot reload. Image refresh likewise uses the current session's definitions. Use each surface's documented preview and save controls separately.

Documentation: Wiktor · 10 December 2026.
