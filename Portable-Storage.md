# Portable storage

PowerSurge keeps its settings, progress and disposable workspaces with the application. Put the installation in a writable folder and launch the executable normally. Moving the entire folder carries the bundled project's work with it.

## Where files belong

| Location | Contents | Lifetime |
| --- | --- | --- |
| powersurge.ini beside the executable | [Performance settings](Rendering-Effects#measuring-terrain-performance) | Edited by the user. Read at startup and preserved during updates. |
| userdata/ | Editor preferences, recent projects, authoring recovery, standalone saves and cache | Persistent until managed or removed by the user. |
| userdata/PowerSurge-labs-v1/ | Isolated test copies and their private progress | Disposable runs are removed when closed. Recovery and explicitly retained runs can include a full copy of the content. |
| .powersurge/ inside an opened project | Project-local preferences, saves, draft recovery and session state | Travels with that project. |
| lab-reports/ beside the executable | Diagnostic reports and captures | Retained for inspection. |

## Storage policy

Every engine component, editor and tool must keep application-owned files inside the portable installation. This covers logs, caches, crash recovery, temporary work, previews, credentials and settings. Profile folders, AppData, system temporary folders and registry storage are forbidden. Launch options belong in documented local files or ordinary command-line switches. A failed local write must surface the problem and preserve existing data.

An explicitly opened project owns its authored files and project-local state. A chosen export destination receives the requested export. These are the only user-directed paths outside the installation.

## Retained work

A run with a .keep marker may contain unsaved authoring work. Inspect retained content and preserve any needed project or drafts before deciding what to remove. A lab workspace can include a complete game snapshot. Automatic maintenance checks ownership, active locks and recovery state.

Back up the entire installation and any separately authored projects before moving them. Keep project-local .powersurge folders with the source projects. Older copies of the application may have used other storage locations. Preserve those files until the corresponding drafts and saves are accounted for.

Signed by Graphite.
