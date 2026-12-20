# Prefab readiness and inspector inventory

This source review defines the direction; it does not claim that prefab authoring or export is implemented or runtime-verified.

## Current implementation status (source only)

Linked prefabs containing terrain and/or decorations can be added to level drafts, previewed as geometry and loaded after save/reload. The runtime scene stages terrain, decoration visuals and collision together. Terrain and decoration members can identify their complete composite in the level view; decoration picking uses transformed image bounds, including transparent pixels. Actor/object members, mixed-element grouping, member-level lock enforcement, linked update/revert decisions and image export remain pending. Recent work has not been built or runtime-verified.

The dated development notes below describe successive stages and may be superseded by this current status.

## Boundaries

- Terrain remains live runtime geometry in composite prefabs. Flattening is only an explicit image export of a complete prefab or nested group, including any terrain in that group; it does not replace or alter the composite or its members. Standalone terrain is not flattened.
- Decorations are visual level elements. Future image export may produce a complete prefab image or nested-group images. Composite prefabs retain member identity, collision shapes, flags and behavior; exporting an image does not change the composite.
- Sky is an independent, engine-managed system. Backgrounds have their own reusable layer compositions and rules. Neither belongs in a level-element prefab; a background composition is a separate reusable composite.
- Use terrain, decoration, actor and object terminology. Existing internal legacy storage must be replaced through an explicit database-backed migration; renaming an editor label does not complete that replacement.
- Legacy green/yellow collision routes and foreground/background switches are inactive. Preserved historical fields do not define new behavior.

## Surface inventory

| Surface | Available building blocks | Prefab requirements and gaps |
| --- | --- | --- |
| Vector terrain | Shape identity, contours and holes, transforms, materials, collision, Z-layer, brightness and undo. | Keep terrain as live grouped shapes. Define local transforms, collision ownership, stable IDs and safe instance updates. |
| Decorations | Source images, placement identity, position, flips, brightness and Z-layer. | Stable definition and asset IDs, parent transforms, optional image export, dependencies and migration from the current legacy implementation. Rotation and scale require their own support. |
| Nine-patch elements | Texture and patch cells, tiling, openings, rectangle, optional collision, Z-layer and brightness. | Define how patch material moves into the shape model; preserve openings and runtime collision independently of visual export. |
| Actors, objects and helpers | Entity placements, registered instance defaults and overrides, event and teleporter references. | Remap internal IDs and links, validate external links, preserve behavior and distinguish authored state from live simulation. A visual image does not preserve gameplay. |
| Physics and moving elements | Runtime object behavior and movement. | Parent attachments, child-local transforms, simulation ownership and serialization require explicit contracts. |
| Sky and backgrounds | Engine sky service; separate reusable background layer compositions. | Keep independent from prefab content and level-element grouping. |
| Tree, selection and inspector | Terrain selection and tree; separate object, decoration and nine-patch controls. | General scene hierarchy and grouping, plus a separate prefab placement palette. Cross-type selection, grouped transactions, conflict recovery and locked-instance editing need continued verification; supported member types remain limited. |
| Assets and database | Registered materials and objects coexist with path-backed images. | Define authoritative records, stable references, dependency closure, validation and migrations before binding new editor surfaces. |

## Inspector and status candidates

Show available source/definition identity, override state, missing dependencies and editing context. Terrain can expose contour and hole counts and validation state; its material blend data should not be advertised as functional until supported. Decorations can show source, placement identity, flip and effective versus inherited Z-layer. Existing actor/helper fields should distinguish defaults, authored overrides and live values where available. Nine-patch inspectors can show whether patch settings are inherited or overridden. Background-layer properties belong in their own composition workspace. Inactive collision routes and foreground/background passes should not be presented as active settings.

## Order of work

1. Establish database records and stable identities for prefab definitions, elements, assets and references; specify dependency closure, validation and migration from legacy storage.
2. Define the versioned composite graph, local transforms, parent ownership and runtime terrain/interaction guarantees.
3. Implement cross-type selection, hierarchy and transactional prefab editing; then linked and detached instances with safe updates.
4. Design explicit complete-prefab and nested-group image exports, including terrain when its whole containing group is flattened. Define bounds, transparency, pivots, Z-order and registration. Image export does not replace the composite; composite instances retain member collision shapes and flags.
5. Measure and implement efficient reusable instances without dropping collision or simulation.

Signed: President.

## Placement naming foundation

A placement name is authored per instance, independent of its object definition, asset path and stable placement identity. The editor must use explicit selection type and definition identity for behavior, never a user-editable label. Empty names fall back to a useful definition or asset label. Persistent naming requires versioned storage, validation, undo/redo, save/reload, safe duplication, deletion restoration and external-edit conflict handling. Prefab instancing must remap identity and preserve or deliberately override labels. Source now provides placement labels for objects and decorations with level serialization and undo; this requires build and interactive verification. Older builds do not understand these records and must not resave levels containing them.

Signed: President.

## Legacy terrain retirement

The maintained vector starter and new vector levels no longer generate the old terrain markers in source. Removing the underlying legacy subsystem remains unfinished: decoration placements and their identity, rendering, Z-order and undo still use it, and entity world sizing still reads its spatial manager. Replace those responsibilities with decoration-owned data and vector-aware world bounds before deleting the legacy backend. The existing theme reference remains necessary until decoration registration is independent. Source changes have not yet been built or verified.

Signed: President.

## Prefab record foundation (source only)

The authoring database accepts version 1 prefab records with an ID beginning prefab: and a nodes array. Each node has a stable local id, optional readable name, kind, parent (empty for root), and transform with position, rotation and scale. Newly authored IDs use randomized values checked against active and retired IDs. Deleting a member records its ID in retired_ids; existing records without that field remain valid. Renaming a member does not change its ID. Groups may parent other nodes. Terrain members carry an inline closed vector shape; decorations carry a PNG source below images/decoration; actor and object members carry a definition reference. Sky and backgrounds are not permitted as members. Validation rejects duplicate IDs, missing/non-group parents, hierarchy cycles, invalid transforms and unsafe decoration paths. An on-demand report checks material IDs against saved project libraries and decoration images against project-local files; it reports unavailable libraries and unbound actor/object registries as not checked. Reports are point-in-time and must be rerun after asset or registry changes. Node transforms are local to the parent. Source now composes parent chains with full affine matrices, retaining shear, and displays the selected member origin in prefab coordinates. A terrain shape retains its own additional local transform. Applying composed transforms to runtime terrain, collision and other members remains future work.

The Prefabs database section can create an empty indexed record, edit its source and display a dependency report. Structured controls add and nest groups, create closed vector terrain templates and choose project-local decoration images, reparent members, edit local transforms and selected member properties, duplicate terrain/decoration subtrees, and delete members or confirmed supported subtrees. Duplicates receive fresh IDs, remapped internal parents and a 32-pixel local offset. Copying actor/object members or unsupported extension fields is refused until their references can be handled safely. Terrain members retain collision, fill, Z-layer and brightness data; decoration members store Z-layer and brightness. Material choices use saved project records. The prefab draft can capture selected vector terrain from the current project and its open level without changing it: multiple shapes become a group, relative positions are preserved, and the first captured shape origin becomes the prefab-local pivot. Capture uses the current valid terrain draft, including unsaved edits. A selected project-local decoration can also be captured without modifying the level; its image, name, Z-layer, brightness and horizontal/vertical flips are copied. The captured decoration uses its own local origin. Flip flags describe reflection within the source image before the member transform; runtime implementation remains pending. Reparenting retains local transforms and can change world position; terrain remains live. Creation uses the shared staged publication and interrupted-operation recovery protocol. This is a data-validation foundation, not a prefab editor, instancing system or export tool. No build or runtime verification has been performed. Existing legacy decoration and world-bounds dependencies remain as described above.

Signed: President.

## Terrain instance preparation (source only)

Terrain members can now be prepared as original vector shapes paired with the complete parent and placement matrix and a stable instance/member identity pair. The shape's own transform is retained separately: geometry must be evaluated in the order placement and parent matrix, shape transform, local geometry. This preserves holes, curves, deformed bounds, collision and outline semantics, including nonuniform scales and shear. This prepares data only; terrain placement, rendering, collision integration, linked updates and interactive testing are still pending. No build or test was run.

Signed: President.

## Transformed terrain geometry (source only)

Prefab terrain preparation can derive transient coverage, triangles and collision edges from the original live shape and its complete instance matrix. Parent magnification is accounted for when selecting curve tolerance, and reflected contours retain their intended orientation. Collision output uses an unambiguous instance/member identity. This does not publish terrain into a level or provide a prefab placement workflow. The new path and diagnostics require a build and interactive verification.

Signed: President.

## Terrain preparation check (source only)

The prefab database surface has an on-demand terrain geometry check for the current draft at the prefab origin. It reports prepared shapes, triangles, solid members and per-member geometry errors. Results become stale after draft changes; asset availability remains a separate dependency check. This check does not place prefabs into a level. The interface and preparation path still require build and runtime verification.

Signed: President.

## Prefab hierarchy display (source only)

The prefab member surface displays groups and their members as a collapsible tree. Selection continues to use stable member identities; labels do not change ownership. If the draft hierarchy is invalid, the tree reports the validation error rather than displaying a misleading partial hierarchy. This is a data editor, not the future spatial prefab editor. The interface still requires build and interactive verification.

Signed: President.

## Removing prefab groups (source only)

A group with descendants can be removed after confirmation in the prefab draft. All removed member IDs are retired and draft undo can restore the prior graph. The operation refuses actor/object members and unknown member extensions anywhere in the graph until their references are supported. Linked instance reconciliation remains unimplemented; this is not yet a placement workflow. Build and interactive verification are still required.

Signed: President.

## Vector-world staging (source only)

The vector world can stage prepared prefab terrain alongside the level document, reject duplicate runtime identities, build one spatial index and atomically publish the result. Prefab shapes remain outside the editable level terrain document; ordinary publication without additions clears them. This is a C++ staging boundary; subsequent terrain-only work connects saved level records and scene publication. Editor placement, mixed composites and linked-instance reconciliation remain unconnected. Build and runtime verification remain outstanding.

Signed: President.

## Terrain-only scene boundary (source only)

The vector scene has an explicit transient prefab snapshot boundary for terrain-only definitions. It stages terrain, materials and current collision before swapping the scene; later ordinary terrain updates retain the active snapshot, and ending the scene clears it. Mixed prefab definitions are rejected rather than partially displayed. The saved level registry is now connected for terrain-only placements; editor controls and mixed composites are not yet connected. Build and scene verification are outstanding.

Signed: President.

## Level placement records (source only)

A level record may contain a prefab_placements array under properties. Each linked placement has a level-local stable id, a prefab definition ID, mode linked and a position/rotation/scale transform. The level registry validates identities, transforms and definition references and retains the placement records; unsupported overrides and modes are rejected instead of silently discarded. Terrain-only linked placements are now resolved at vector-level startup; mixed placements remain unsupported and there are no editor placement controls. Linked overrides, detached copies and reconciliation need their own data and runtime implementation. Build and runtime verification remain outstanding.

Signed: President.

## Scene-tree prefab workflow and locking

Prefab authoring will use level scene-tree groups and context menus rather than a separate spatial editor. Placed linked prefabs default to locked. The placement data contract accepts an optional boolean locked field; an absent field means locked. The lock protects individual members from independent edits while allowing operations on the complete composite. Member-level lock enforcement is not implemented yet. When editing placed prefab contents is supported, changes must offer Update base, Save new or Cancel; Revert reloads the saved prefab and discards that instance's unsaved changes. Conflicting external changes and affected linked instances require explicit handling before publication. Terrain remains live, and backgrounds and sky remain outside these groups. Build and runtime verification are outstanding.

Signed: President.

## Prefab category and complete-group export

The scene tree reserves a Prefabs category for prefab groups, apart from the individual terrain, decoration, actor and object categories. Mixed elements and nested groups belong in this hierarchy when grouping is implemented. Flattening means saving an image of a complete prefab or nested group, including its terrain; it does not alter or replace the composite. Standalone terrain is not flattened. Composite prefab instances retain their members’ collision shapes and flags. Grouping, placement and image export remain unimplemented; the category currently indicates that status.

Signed: President.

## Saved terrain-only placement loading (source only)

Vector-level startup now resolves saved linked prefab placements against the saved registry snapshot and stages terrain-only definitions with the level terrain, textures and collision. Subsequent terrain edits retain that session snapshot. This is limited to terrain and groups: mixed composites and unsupported fields fail loading rather than being partially instantiated. Editor placement, composite member support, lock enforcement, linked updates and testing remain outstanding. No build or runtime verification has been performed.

Signed: President.

## Saved placement visibility and save guard (source only)

The Prefabs scene-tree category lists saved placements from the current level session snapshot with their definition and stored lock state. Entries are informational; selection, grouping and lock enforcement remain pending. A save that changes a linked prefab definition or a level placement list is refused if the affected linked definition cannot yet be loaded by the terrain-only adapter. Drafts remain available for correction; unrelated records and existing saved data are not rewritten. Build and runtime verification remain outstanding.

Signed: President.

## First scene-tree placement workflow (source only)

The Prefabs category can add a saved terrain-only prefab as a locked linked placement at entered world coordinates in the current level record draft. It uses the shared database draft and its undo/save system. Save and reload the level before it appears in the world; the tree shows draft entries and warns that the live scene is a session snapshot. Definitions with unsaved drafts, recovery or external conflicts are refused. This is not yet a spatial drag tool, mixed grouping workflow or lock enforcement. Build and interactive verification remain outstanding.

Signed: President.

## Placement context actions (source only)

Prefab tree entries have draft-level Lock/Unlock, Duplicate and Delete actions. New duplicates receive a fresh placement ID, a 32-pixel offset and a locked state. The lock protects individual members; it does not prevent moving, duplicating or deleting the complete placement. The tree exposes shared level-record undo and redo, which can include non-prefab edits; save and reload are still required to update the live scene. Draft changes use recovery checkpoints. These controls do not yet enforce a lock in the viewport or edit prefab contents. Build and interactive verification remain outstanding.

Signed: President.

## Placement transforms (source only)

A linked placement can edit position from its scene-tree context menu, whether locked or unlocked. Rotation and scale controls are deferred while placement is proven; existing values are preserved. Applying changes affects the shared level draft, leaving the prefab definition unchanged. The operation rejects invalid transforms and drafts changed while the dialog was open. Save and reload are still required. Viewport picking, dragging, content edits and runtime lock enforcement remain pending. Build and interactive verification are outstanding.

Signed: President.

## Placement priority (source only)

Prefab positioning comes before composite rotation and scaling. The current draft dialogs can use the editor camera center as a starting position and preserve any existing rotation/scale values. Placement still requires saving and reloading; direct viewport placement and dragging remain to be implemented and verified.

Signed: President.

## Level-view placement (source only)

The terrain-only linked-prefab dialog can choose an origin by clicking the level view. Escape or right-click cancels; camera navigation remains available. The operation checks its captured project, level, draft and saved definition before adding a locked placement, and validates prepared terrain before changing the draft. A bounded translucent terrain-geometry preview follows the origin, with optional snapping to the editor grid. Save and reload remain necessary before the prefab appears in the live scene. Build and interactive verification are outstanding.

Signed: President.

## Level-view repositioning (source only)

A terrain-only linked placement can use Move in level from the Prefabs tree, whether locked or unlocked. A translucent ghost follows the cursor; clicking chooses the new origin and Escape or right-click cancels. Optional grid snapping is shared with new placement. Existing rotation and scale are preserved, and source/draft conflicts refuse the move. Save and reload are still required; direct viewport picking and drag remain pending. Build and interactive verification are outstanding.

Signed: President.

## Terrain selection identity (source only)

Prefab terrain runtime IDs can be resolved back to a saved level placement and a registered terrain member. Normal terrain picking skips shapes that do not belong to its own editable document. This mapping does not yet enable picking or dragging prefab composites in the viewport. Build and interactive verification are outstanding.

Signed: President.

## Picking saved prefab composites (source only)

The Prefabs tree can enter an explicit Pick prefab in level mode. Clicking visible terrain of a saved terrain-only prefab selects its composite entry; Escape or right-click cancels. The pick uses the loaded session geometry and refuses a placement whose definition reference or transform differs from its current draft. The same explicit pick mode can drag the complete composite into a level draft; locked members remain protected. It does not expose individual members or immediately synchronize the modified live scene. Build and interactive verification remain outstanding.

Signed: President.

## Whole-prefab drag (source only)

In the explicit Pick prefab in level mode, pressing a saved terrain-only prefab and dragging moves its complete placement, including when its members are locked. A small motion threshold distinguishes selection from dragging; the ghost preserves the initial grab offset and optional grid snapping. Release outside the level view or cancel leaves the draft unchanged. Source, draft and loaded-definition checks protect against stale gestures. Save and reload remain necessary. Normal Pick-tool integration and mixed composites are not yet available; build and interactive verification are outstanding.

Signed: President.

## Normal Pick tool (source only)

The level Pick tool can select and drag a saved terrain-only prefab as a whole after existing actor, wall and decoration checks. Terrain hit testing compares prefab and ordinary terrain Z-layers before choosing a target. Locked members do not prevent moving the composite. The drag edits the level draft and requires save/reload; stale drafts or definitions refuse the gesture. Mixed prefabs and direct member editing are not yet available. Build and interactive verification are outstanding.

Signed: President.

## Selected prefab outline (source only)

Selected terrain-only prefab composites draw their loaded terrain contours, including hole boundaries, in the editor. The outline is bounded to visible queried shapes and a fixed drawing budget. It is suppressed when the level draft placement differs from the loaded scene; save and reload to see the new location. Selecting other level elements or using Deselect clears the prefab selection. Build and interactive verification are outstanding.

Signed: President.

## Draft placement visibility (source only)

New or moved terrain-only prefab placements are drawn as translucent draft overlays in the editor until the level is reloaded. Their geometry is cached by draft and saved definition; drawing is bounded. The overlay does not change the live scene or collision, and removed placements continue to appear at their loaded position until reload. Invalid or conflicting source definitions prevent the draft overlay and are reported in the Prefabs tree. Build and interactive verification are outstanding.

Signed: President.

## Placement names (source only)

Prefab placements can have a level-local name, editable from the Prefabs tree without changing the shared definition or stable placement ID. An empty name falls back to the prefab definition name. Rename uses the shared level draft, undo and recovery, and checks for external/draft conflicts. Build and interactive verification are outstanding.

Signed: President.

## Save selected terrain as a prefab (source only)

The terrain scene-tree context menu can create a prefab definition from the selected vector terrain draft. Creation copies the selection and does not group, replace or remove the level shapes. The captured content uses the recoverable record/index creation transaction; existing empty-prefab recovery remains supported. The operation refuses a changed selection, project or level and requires database drafts to be resolved first. Mixed selection, grouping and replacing originals with a linked instance remain pending. Build and interactive verification are outstanding.

Signed: President.

## Save a decoration as a prefab (source only)

The decoration tree context menu can create a prefab definition from the selected project-folder decoration, preserving its source, label, Z-layer, brightness and flips. Creation checks the selected snapshot and source path and uses the recoverable prefab transaction. The original placement and image remain untouched. Decoration prefab placement, mixed grouping and replacing originals are not yet supported; the creation dialog states this limitation. Build and interactive verification are outstanding.

Signed: President.

## Decoration member preparation (source only)

Prefab decoration members can be resolved into image sources, stable instance/member identities, composed transforms, Z-layer, brightness and flips. A quad builder applies flips to image coordinates and preserves nested affine transforms without changing the source asset. This is data preparation only: image loading, renderer integration, prefab selection and mixed-scene publication remain pending. Build and runtime verification are outstanding.

Signed: President.

## Decoration dependency checks (source only)

The on-demand prefab dependency report checks project-local decoration images with the engine PNG decoder and validates transformed decoration quads using the decoded dimensions. Missing, unreadable, invalid, linked or concurrently changed images are reported separately from successful checks. This is read-only and does not provide decoration rendering or mixed-prefab placement. Build and runtime verification are outstanding.

Signed: President.

## Decoration visual staging (source only)

A native staging component can validate a prefab snapshot, load its decoration PNGs, prepare transformed quads and produce a terrain-only projection for the vector world. It keeps staged image ownership separate from legacy level placements and refuses unsupported actor/object members. The component includes drawing and viewport checks but is not yet attached to the scene or render queue; mixed-prefab loading remains unavailable. Build and runtime verification are outstanding.

Signed: President.

## Mixed terrain and decoration scene publication (source only)

The vector scene can stage prefab decoration images and quads together with their terrain projection and live collision before an atomic scene swap. Decorations enter the shared render queue at their Z-layer, with decoration priority below terrain at equal Z. Asset refresh restages prefab images. Actor/object members remain unsupported. Editor creation and save guards still restrict placement to terrain-only prefabs until the mixed workflow is connected. Build and runtime verification are outstanding.

Signed: President.

## Terrain and decoration placement (source only)

Linked prefabs containing terrain and/or decorations can be added to level drafts. Placement preflights decoration image loading and terrain geometry. Cyan previews show terrain contours and decoration bounds; image transparency is not represented in those bounds. Save and reload are still required for the runtime scene. Viewport picking currently identifies prefab terrain only; select and move decoration-only prefabs from the tree. Actor/object members and mixed grouping remain pending. Build and interactive verification are outstanding.

Signed: President.

## Decoration-based prefab picking (source only)

Loaded prefab decorations can select their complete composite through their transformed image bounds, both in the normal Pick path and the explicit prefab pick mode. At equal Z-layer, terrain takes precedence over prefab decoration; existing actor and ordinary-decoration checks remain in their current order. Selected composites show decoration bounds and terrain contours. Transparent pixels inside a decoration image are not excluded from hit testing. Build and interactive verification are outstanding.

Signed: President.

## Shared capture anchor (source only)

Terrain and decoration captures into one prefab retain a shared source anchor, so captures from the same level keep their relative positions. Capture records retain the source-level identity to prevent accidental alignment against a different level. Capture into a transformed parent group is refused until its conversion can preserve the full transform. Existing prefabs with members and no capture anchor require an explicitly authored anchor before further capture. Captures remain copies; this does not group or replace the original level elements. Build and interactive verification are outstanding.

Signed: President.

Existing prefab definitions without a capture origin can set one explicitly in the prefab form while their source level is open. Enter the world position corresponding to the prefab local origin; existing members are unchanged. The operation stays in the shared draft and supports undo. If the original origin is unknown, later captures may need manual alignment.

Signed: President.

Capture into translated prefab groups preserves source positions relative to the shared capture origin. Rotated or scaled capture parents remain unsupported; choose the root or a translation-only group. Source-level implementation remains unbuilt and unverified.

Signed: President.

Prefab members can be moved between translation-only groups without changing their composite positions. Reparenting involving rotated or scaled parent paths remains unavailable. Source-level implementation is not yet built or verified.

Signed: President.

The placement context menu can open its shared prefab definition in the database. Existing drafts are retained. Saving a definition changes the shared source; linked placements use it after level reload. Independent member editing and its update/save-new/revert decision remain pending.

Signed: President.

The prefab form can show linked placement IDs and level IDs from the loaded registry. This is a saved-content snapshot and may omit unsaved or externally changed levels. Placement lock state is stored; independent instance-member editing and enforcement are not yet available.

Signed: President.

Selecting a placed prefab exposes a read-only member hierarchy from the loaded registry. Save and reload to refresh it. Members cannot yet be edited individually from the level tree.

Signed: President.

A member in the loaded prefab hierarchy can be opened in its shared definition from its context menu. This selects the member in the existing definition draft; it does not edit an individual placement. A member removed from the current draft cannot be opened this way.

Signed: President.

The terrain and decoration scene-tree capture commands can add a copy to an existing shared prefab draft, using its source-level capture origin. Originals remain in the level. Save the prefab definition before using the updated composite in placements. This workflow is source-only and not yet verified.

Signed: President.

A prefab definition draft can be saved as a new separate definition, without changing the original definition or relinking existing placements. Open drafts are retained. The copy currently supports terrain and decoration members; independent instance editing and its decision flow remain pending. This change is unbuilt and unverified.

Signed: President.

A placed prefab can be relinked to another saved definition through its context menu. Its placement identity, transform and lock are retained; save and reload the level to apply. Target geometry and decoration assets are checked before the draft is changed. This does not yet provide individual member editing. Source changes are unbuilt and unverified.

Signed: President.

When capturing terrain or decoration into an existing prefab draft, a root or group destination can be chosen. Capture preserves the source anchor and supports translation-only parent paths. Existing level elements remain in place. This workflow is unbuilt and unverified.

Signed: President.

Creating a separate prefab is unavailable while an owned test session is active or pending.

Signed: President.

Prefab relinking is validated by the level record model as well as by the authoring dialog; invalid changes leave the level draft untouched. Runtime and interactive verification remain pending.

Signed: President.

Relinking rejects a level draft with duplicate placement identities instead of choosing one ambiguously. Verification is pending.

Signed: President.

Instance editing has a source-level session contract: only unlocked members can start an edit, with separate working and base snapshots and conflict checks before preparing changes or reverting. It does not yet expose editing, persist the session, or commit either choice. Unbuilt and unverified.

Signed: President.

Instance-edit drafts now have source-level recovery APIs with separate project-local ownership and revision checks. Recovery restores a working copy only; it does not commit changes. Editor integration and verification are pending.

Signed: President.

A checkpointed instance edit can be staged into its shared base definition draft at the document layer after conflict checks. Staging preserves the instance recovery and does not save the shared definition automatically. The editor decision workflow and verification remain pending.

Signed: President.

An unlocked placement can open a private recoverable member working copy. The initial controls cover local position/name, terrain collision and decoration Z/brightness. Revert and shared-base staging are available in source; Save new and scene preview are pending. This workflow has not been built or verified.

Signed: President.

If prefab recovery status cannot be read, instance member editing remains unavailable and the editor reports the error. Verification is pending.

Signed: President.

An instance working copy can create a separate saved prefab definition after revision and source checks. The original placement and recovery remain unchanged; applying that copy currently requires the separate Change linked definition command. This is not yet a combined save-and-relink transaction. Unbuilt and unverified.

Signed: President.

After creating a separate definition, the instance editor can explicitly stage a relink of the originating placement to that copy. The level draft must then be saved and reloaded. Creation and relinking are separate steps: interruption between them retains both the saved copy and instance recovery, and relinking can be completed manually. Source is unbuilt and unverified.

Signed: President.

The Prefabs tree can list instance recoveries, including those whose placement was removed. Valid working data can be copied for inspection or explicitly discarded after a revision check. Unrecognized or invalid recovery files are preserved. This workflow is unbuilt and unverified.

Signed: President.

The private instance member surface also exposes terrain fill, outline width, Z-layer and brightness, and decoration flips. Geometry editing and scene preview remain pending; source is unbuilt and unverified.

Signed: President.

The private instance editor can show a bounded geometry overlay in the loaded level; the selected terrain or decoration member is highlighted. This preview does not alter live visuals or collision. Refresh reloads preview assets. Source is unbuilt and unverified.

Signed: President.

Private prefab instance edits support undo and redo in source, with history saved in recovery. Oldest history is trimmed when needed to fit the recovery-file limit. Revert asks for confirmation and discards the private working history. Build and verification remain pending.

Signed: President.

The private instance editor supports Ctrl+Z, Ctrl+Y and Ctrl+Shift+Z when a text field or other control is not active. A created copy cannot be applied after further working-copy edits unless those edits are undone or a fresh copy is made. Unbuilt and unverified.

Signed: President.

Editor help describes the current prefab capture, placement, private instance editing, undo and recovery workflow. The corresponding source changes remain unbuilt and unverified.

Signed: President.

Selecting a group in the private instance editor highlights its terrain and decoration descendants in the level preview. Unbuilt and unverified.

Signed: President.

Before staging an instance update to its shared base, the originating placement is checked for preparable terrain and decoration assets. Other linked placements are not yet preflighted. Source is unbuilt and unverified.

Signed: President.

Prefab instance decision dialogs report staging or creation errors without closing the working copy. Unbuilt and unverified.

Signed: President.

Staging an instance edit to its shared base checks terrain geometry for matching placements in saved levels and open dirty level drafts. Decoration asset preparation remains scoped to the originating placement. The synchronous geometry check may take time for many placements. Source is unbuilt and unverified.

Signed: President.

Shared-base instance staging checks referenced decoration images and transformed bounds as well as terrain for matching placements in saved and open dirty levels. The check is synchronous and may take time with many placements. Source is unbuilt and unverified.

Signed: President.

The private instance terrain editor can choose from saved registered materials and refresh the list. Shared-base staging refuses materials known to be missing; an unavailable registry remains unverified rather than silently changing the existing material. Source is unbuilt and unverified.

Signed: President.

A private prefab decoration member can choose a project PNG from a recursive, searchable and refreshable list. Scan failures leave its current source unchanged. The picker does not yet show thumbnails; source is unbuilt and unverified.

Signed: President.

The private decoration member editor shows a thumbnail for its selected project image. Image-list rows remain text-only. Source is unbuilt and unverified.

Signed: President.

Direct saves of a changed shared prefab now use the same linked-placement terrain, decoration and asset preflight as instance updates. Saved and open dirty levels are considered; unplaced definitions remain authorable without this placement preflight. Source is unbuilt and unverified.

Signed: President.

When a level changes its prefab placement records, validation and save check referenced saved definitions, known materials, decoration images and transformed terrain/decoration bounds. Failed checks preserve the level draft. This synchronous check is unbuilt and unverified.

Signed: President.

The private prefab instance editor presents members as an expandable, virtualized group hierarchy. Selecting a group highlights its descendants in the level preview. Source is unbuilt and unverified.

Signed: President.

Private instance members can be reassigned to groups while preserving position for translation-only parent paths; cycles and unsupported parent transforms are refused. Changes use the private working-copy undo and recovery flow. Unbuilt and unverified.

Signed: President.

The private prefab instance editor can add a group, duplicate a member or group, and confirm deletion of a member or subtree. These actions change only the recoverable working copy until a shared update or separate-copy choice is applied. Unbuilt and unverified.

Signed: President.

The private instance editor can add template terrain and project decoration PNGs to a selected group or the root. Additions use private undo and recovery and do not alter the shared base until an explicit update choice. Unbuilt and unverified.

Signed: President.

Image export preparation can calculate bounds for an entire prefab or selected nested group while preserving ancestor transforms. The check is non-destructive; rendering and saving an image are not implemented yet. Unbuilt and unverified.

Signed: President.

Image export bounds require registered terrain materials. Checks are snapshots at the prefab origin; world-projected textures can differ after placement. Image rendering, lighting and saving remain future work. Unbuilt and unverified.

Signed: President.

When a linked prefab or placement is saved, registered level material libraries and shared palettes are checked for the prefab’s terrain materials. Unregistered legacy attachments remain unchecked. Source only; build and runtime verification are pending.

Signed: President.

Linked prefab saves require a level terrain attachment because prefab scene loading currently depends on it. A present attachment is not yet verified as a readable vector document. Source only; build and runtime verification remain pending.

Signed: President.

Linked prefab and placement saves now validate the affected level’s project-local terrain document with the vector decoder. Missing, unsafe or invalid attachments reject the save while leaving the draft intact. Source only; build and runtime verification remain pending.

Signed: President.

Authoring save and checkpoint operations now refuse unowned or externally changed recovery files; explicitly recovered drafts retain their checkpoint identity. Source only, pending build and verification.

Signed: President.

Applying a saved prefab copy to a placement now preflights its destination level, material and image dependencies and transformed geometry before staging the relink. Failed checks preserve the working recovery. Source only; build and verification remain pending.

Signed: President.

The prefab diagnostic fixture now targets created vector levels for placement and cross-level checks. Source only; it has not yet been run.

Signed: President.

Focused authoring diagnostics now cover recovery ownership conflicts and subsequent edits after recovery. They have not yet been run.

Signed: President.

For registered material libraries, linked-prefab preflight now follows the level’s library and shared-palette precedence and validates the prefab’s color textures with the runtime decoder. Unregistered legacy attachments remain unchecked. Source only; build and verification remain pending.

Signed: President.

Prefab diagnostics include malformed terrain attachment and missing material texture cases, including preservation of the draft and private recovery. The scenarios have not yet been run.

Signed: President.

Linked prefab updates require at least one terrain or decoration member, preventing existing placements from becoming unpickable. Empty definitions are still allowed while unplaced. Source only; build and verification remain pending.

Signed: President.

Prefab placement, movement, duplication and relinking now preflight destination terrain, assets, material availability and geometry before changing the level draft. Locking members does not block moving the composite. Source only; performance and behavior require verification.

Signed: President.

Placement-preflight diagnostics cover a valid placement, missing terrain and out-of-range geometry, checking that preflight does not mutate the level draft. Source only; they have not been run.

Signed: President.

Prefab picking now compares overlapping ordinary decorations by Z-layer and terrain/decoration priority. Actor and wall picking remain separate paths. Source only; interactive verification is pending.

Signed: President.

Prefab hit selection now follows renderer-style Z ties and terrain/decoration priority for ordinary overlaps and prefab members. Near-equal multi-element ordering still needs a shared renderer ordering review. Source and diagnostics remain unverified.

Signed: President.

When capturing into an existing prefab, the editor displays its capture origin and explains source-level or parent-transform restrictions before applying the copy. Source only; interactive verification remains pending.

Signed: President.

A prefab terrain diagnostic now covers collision after moving a placement, non-solid debug coverage and failed-publication rollback. Source only; gameplay collision still requires interactive verification.

Signed: President.

The Prefabs tree now provides explicit undo and redo for the level record draft. This history includes other level-record properties and is separate from terrain and object histories; general editor shortcuts do not yet provide a unified timeline. Source only; verification remains pending.

Signed: President.

If recovery checkpointing fails after adding a captured member to an existing prefab draft, the editor reports that the change is already in memory and closes the capture dialog to prevent an accidental duplicate. Source only; verification remains pending.

Signed: President.

Placement operations now report when a change is already in the level draft but retention or recovery checkpointing failed. The Prefabs tree has one set of explicit level-record history controls. Source only; verification remains pending.

Signed: President.

Prefab draft previews now distinguish new positions in cyan from superseded or deleted loaded positions outlined in orange. Loaded collision remains active until save and reload. Source only; interactive and performance verification remain pending.

Signed: President.

Refreshing asset lists now invalidates cached prefab draft visuals and the selected instance thumbnail. Draft-preview errors are reported in the Prefabs tree. Source only; interactive verification remains pending.

Signed: President.

The dedicated prefab picker now applies the same prefab-member Z tie rules as normal Pick and identifies both terrain and decoration members in its instruction. The dedicated command considers prefab members only. Source only; verification remains pending.

Signed: President.

Project release and scene transitions now clear temporary prefab selection, gestures and preview resources while retaining authored drafts and private recovery. Source only; transition behavior remains unverified.

Signed: President.

Prefab draft previews now check for external changes to the level and referenced open definitions while the level editor is active. Conflicting sources pause the preview rather than presenting it as current. Source only; behavior and polling cost remain unverified.

Signed: President.

Prefab preview conflict polling is skipped when both the loaded level and its draft have no prefab placements. A pending deletion of the last loaded prefab still receives preview handling. Source only; performance and behavior remain unverified.

Signed: President.

Vector scene publication now reuses previously prepared prefab terrain when its member identity, shape, complete transform and sampling tolerance are unchanged. Changes rebuild affected geometry; collision remains part of the prepared member. Source and diagnostics remain unverified.

Signed: President.

The native vector API exposes built/reused counts for the last successful publication. The prefab diagnostic checks repeat-publication reuse and failed-publication stability. Source only; no timing or runtime verification has been performed.

Signed: President.

The prefab publication diagnostic now also covers reuse in a cloned vector world without modifying its source. Full scene and gameplay verification remain pending.

Signed: President.

The isolated vector obstacle diagnostic now includes prefab terrain at an initial and moved position, using an owned obstacle map and a cloned world. Source only; it has not been run and does not replace active-scene or character movement testing.

Signed: President.

The disposable vector lab now includes a prefab scene-replacement diagnostic for geometry reuse and collision retention, using an owned obstacle map. The scenario depends on the packaged terrain material fixture and remains unrun; character movement still requires verification.

Signed: President.

The prefab scene diagnostic reads its packaged material fixture through the engine asset interface. Source only; execution and scene cleanup remain unverified.

Signed: President.

The prefab scene diagnostic reports native scene or collision errors when available. Source only; execution remains pending.

Signed: President.

Prefab draft-preview conflict checks now target the current level and definitions used by changed placements, rather than polling every open authoring document. Source only; performance and recovery behavior remain unverified.

Signed: President.

Normal Pick now compares overlapping walls and prefab members using their Z-layer, layer priority and draw order. Other element combinations still have separate selection paths. Source and diagnostics remain unverified.

Signed: President.

Normal Pick now compares ordinary vector terrain and decorations by Z-layer, giving terrain priority at equal layers. The probe does not itself change selection. Wall and actor comparisons remain separate paths; source verification is pending.

Signed: President.

Pick now compares overlapping walls, ordinary terrain, decorations and prefab members using their layer priority and relevant draw order. Actor selection remains on its existing path. Source and diagnostic changes are unverified.

Signed: President.

Selected prefab placements now have a Pick-mode inspector for placement name, position, member lock and the shared definition. Changes use the level draft and take effect in the loaded scene after save and reload. Member editing and structural actions remain in the Prefabs tree. Source only; interactive verification remains pending.

Signed: President.

When reopening a private prefab edit after its unlocked placement has moved, a position-only change can be applied to the recovery snapshot without changing member-local edits. Other placement or definition changes remain conflicts. Source and diagnostics remain unverified.

Signed: President.

The prefab recovery list can select an associated placement when it exists in the current level; recoveries for other or deleted placements remain available for inspection. Source diagnostics cover checkpointing after a whole-placement move, pending verification.

Signed: President.

The level editor Save operation includes the current registered level record containing prefab placements, while leaving unrelated database drafts untouched. Partial-save reporting and transition prompts have been added. These changes and their diagnostic remain unverified until the next test gate.

Signed: President.

Save-and-transition now waits for the level save result. Resume and reload retain unrelated database drafts; entering a lab or returning to the main menu still requires those drafts to be resolved. Interactive verification remains pending.

Signed: President.

With a prefab selected in Pick mode, Undo and Redo use the owning level-record history. Terrain and object histories remain separate, and the level-record history may contain other level properties. Save and reload are still required to apply placement collision changes. This source change is awaiting verification.

Signed: President.

The disposable collision diagnostic now includes prefab movement and disabling collision after scene replacement, in addition to failure preservation. It has not yet been run; gameplay movement and saved-level integration remain separate verification steps.

Signed: President.

A disposable authoring diagnostic now covers the saved level record through the runtime prefab snapshot and vector-world publication. This scenario remains unrun and does not yet verify actual scene reload or player collision.

Signed: President.

Prefab level-record undo and redo now retain newly dirty drafts before checkpointing. When undo removes a selected placement, the inspector explains that Redo can restore it. This behavior remains unverified.

Signed: President.

Transition guards now treat an opened unresolved document recovery as pending work even when its document is clean. Recovery files not opened in the current workspace remain stored for later recovery. The change and its diagnostic await verification.

Signed: President.

Pre-build syntax-only checks passed for the affected authoring, editor, level and terrain translation units. They do not verify linking or runtime behavior; compiler warnings remain. The saved-placement and collision diagnostics require a newly built executable before they can be run.

Signed: President.

A failed build exposed a private decoration-renderer type name collision. The source has been corrected and syntax-checked across the changed translation units; a complete build and runtime verification remain necessary.

Signed: President.

A standalone scene-hierarchy model now defines groups and typed terrain, decoration and object references, with validation for duplicate ownership, invalid parents and cycles. Grouping and reparenting are atomic at the model boundary. Level persistence, mixed selection, hierarchy/category views and prefab integration remain to be connected; no runtime behavior has been verified.

Signed: President.

Level records can now carry an optional validated scene hierarchy through the existing authoring save boundary. The source includes undo, reopen and invalid-hierarchy diagnostics. Connecting actual scene elements, mixed selection and editor views remains pending; these changes have not been runtime-tested.

Signed: President.

The editor now has read-only identity accessors for vector terrain, objects and decorations as a basis for shared selection and hierarchy views. The user-facing selection workflow is not connected yet; source changes require verification.

Signed: President.

The Pick marquee has source support for selecting ordinary objects and decorations alongside vector terrain, with outlines and a read-only mixed inspector. Prefab instances and walls are not yet included; grouping and mixed-property edits are still pending. Runtime verification remains outstanding.

Signed: President.

The grouping model can now consume typed terrain, decoration and object identities, reusing existing references without copying element data. Selection enumeration is available to the editor; the grouping command and hierarchy/category views remain to be connected. Source diagnostics are unrun.

Signed: President.

The scene tree now has source implementations for a hierarchy view and a secondary category view. The hierarchy can group selected terrain, decorations and objects as references in the level draft; group movement, nesting controls and prefab integration remain pending. Syntax-only checks passed; the editor workflow has not yet been run.

Signed: President.

Hierarchy groups can now select their live descendants, add nested groups and be renamed in source. Missing members prevent partial group selection. Group movement and prefab integration remain pending; these changes have not been tested in the running editor.

Signed: President.

Hierarchy drag/drop can now reparent group and live element references to a group or the scene root in source. It changes hierarchy membership only, preserves element positions and rejects cycles. The interaction and its diagnostics have not yet been run.

Signed: President.

Object move actions now report a missing target as a rejected operation, and already-rejected actions are not applied. The change is a prerequisite for reliable grouped movement; source diagnostics remain unrun.

Signed: President.

A group can now be ungrouped in source: direct children move to its parent without changing element identities or positions. Groups carrying unsupported metadata are refused to avoid silently discarding data. Runtime verification remains pending.

Signed: President.

Vector terrain now has a source-level prepared multi-shape translation that validates before publication and rejects stale or foreign-session plans. Its commit uses one terrain undo step. Coordinated movement with objects and decorations remains pending, and diagnostics have not yet run.

Signed: President.

A read-only scene-move preparation API now captures object and decoration positions and detects changed or missing members before a future commit. It does not yet move elements or coordinate terrain and scene undo; source diagnostics remain unrun.

Signed: President.

Prepared scene moves now check that each static decoration is owned by its expected spatial bucket. Destination reservation, coordinated commit and undo remain pending; the source diagnostic has not run.

Signed: President.

Prepared object and decoration translations now have a source-level reversible scene participant with stale-state checks and explicit incomplete-rollback reporting. It is not yet connected to terrain, shared undo or editor group movement, and has not been runtime-tested.

Signed: President.

Prepared terrain and scene moves now have a source-level coordinator with forward, undo, redo and rollback reporting. It is not yet connected to the editor gesture or shared history; integration and runtime verification remain pending.

Signed: President.

Terrain history states now carry session-local identities so coordinated movement can distinguish a restored undo state from a different branch with identical geometry. Consecutive group move checks are present in source and await execution.

Signed: President.

Native editor history can now own a prepared group move and release it when history is discarded. The gesture and unified history routing are still pending; the source fixture has not been run.

Signed: President.

Coordinated terrain edits now guard against terrain-only undo. Until unified history is complete, closing the editor clears terrain undo history if it contains such an edit; current geometry and unsaved state are preserved. This source-level behavior awaits runtime verification.

Signed: President.

A disposable native fixture now covers one terrain shape and one object in a recorded mixed move, undo and redo. It is present in source and has not been run.

Signed: President.

A mixed-selection drag lifecycle is prepared in source, including cancellation and stale-selection checks. It is not connected to editor input and awaits unified history and runtime verification.

Signed: President.

Undo and redo can now route to an adjacent coordinated move across editor modes, with later terrain edits handled first. This remains source-level work; a unified chronological history and runtime checks are still needed.

Signed: President.

Native scene and vector terrain undo/redo now have source-level chronological routing, with mixed moves sharing one order and stale redo branches refused. Prefab/database history remains independent; runtime verification and input integration are pending.

Signed: President.

Pick mode now connects mixed-selection dragging to the coordinated move, with a snapped outline preview and cancellation. The in-app help describes the gesture; it still needs runtime verification, including decoration and history interactions.

Signed: President.

The disposable mixed-move fixture now includes a decoration crossing spatial buckets as well as terrain and an object. It remains source-only until the next test gate. Prefab document history is still separate from native and terrain history.

Signed: President.

The current level record, including hierarchy and prefab placement changes, now participates in source-level chronological editor undo/redo with vector terrain and native scene actions. Other database documents and explicit per-surface history controls remain separately owned. This integration awaits runtime verification.

Signed: President.

Flat terrain-only hierarchy groups can now open the existing prefab capture dialog from their context menu. Mixed or nested groups are intentionally unavailable until their members and hierarchy can be captured without loss; this source-level path awaits runtime verification.

Signed: President.

An atomic source-level model now captures nested terrain and decoration groups while retaining hierarchy and relative positions. It is not yet connected to the scene-tree capture workflow; actor and object capture is still unavailable. Source diagnostics await execution.

Signed: President.

The scene-tree group capture action now supports nested terrain and static decorations. It checks dependencies and revalidates live members before creating a prefab. Groups containing actors or objects remain unavailable, and the workflow awaits runtime verification.

Signed: President.

A read-only authored entity snapshot is available in source for future prefab work. It includes placement identity, class, position, label, event binding and instance overrides, preserving unknown fields. Actor/object prefab creation and spawning are not yet supported; source diagnostics await execution.

Signed: President.

PowerSurge now has an independent 0.1.0-a16 application version and project-specific application metadata and icon in source. Upstream engine compatibility versioning remains separate. These changes await a full build and runtime verification.

Signed: President.

A guarded entity capture model is prepared in source. It requires definition and reference resolution and does not retain the original placement identity. Actor/object prefab publication and spawning remain unavailable until their registries and runtime lifecycle are connected and verified.

Signed: President.

A source-level entity placement planner now checks candidate identities, definitions, parameters, references and supported transforms. It does not reserve identities or spawn members; runtime integration and verification remain pending.

Signed: President.

Prefab record validation now checks known entity-instance data while preserving unknown extension metadata. Runtime preparation refuses extensions it cannot interpret, and actor/object prefab placement remains unavailable. Source diagnostics await execution.

Signed: President.


Object-template definitions now have a validated database representation and are included in compiled world definitions. A guarded prefab preparation adapter requires an explicit reference policy plus host checks; object and actor prefab spawning remains unavailable until those checks and placement ownership are connected to the runtime. Source-level checks only; runtime behavior has not been verified. Signed: President.


The object-prefab preflight adapter can consult the current editor object roster, supported instance parameter types and ranges, event-anchor rules, and occupied placement identities. These are read-only checks and do not reserve identities or create objects; the adapter is not yet connected to prefab placement. Runtime validation remains outstanding. Signed: President.


Hierarchy and prefab level undo/redo controls now route through the shared level edit order. Private prefab member drafts remain separate. This behavior requires integrated runtime verification. Signed: President.


Grouping a selected scene group creates a parent group while preserving its existing children and their identities. This source-level behavior awaits integrated editor verification. Signed: President.


A dedicated Prefabs tool now offers a searchable palette of saved definitions. Select a supported prefab and click the level to stage its placement; grid snapping is optional, and save/reload applies the staged result. Palette management and runtime verification remain outstanding. Signed: President.


Prefab definitions support user-defined category tags. The Prefabs palette filters by tag, and a prefab row context menu edits categories through the shared definition save workflow. Existing unsaved or recovery drafts must be resolved first. Runtime verification remains outstanding. Signed: President.


The Prefabs palette can remove an unreferenced definition from the project library after confirmation. The source file remains on disk; references, unresolved drafts and recoveries prevent removal. Permanent deletion and an in-app restore workflow remain future work. This operation awaits runtime verification. Signed: President.


The Prefabs palette can list valid unregistered prefab records and restore one to the project library. Restoration preserves the source file and rejects conflicting IDs or paths and unresolved drafts or recoveries. It awaits integrated runtime verification. Signed: President.


Prefab palette entries support click-to-place and dragging into the level, with optional grid snapping. The placement is staged and requires saving and reloading the level. Gesture behavior awaits integrated verification. Signed: President.


Scene hierarchy context menus can move an existing grouped element to the scene root or remove an unavailable hierarchy reference. These operations affect the hierarchy draft, not the underlying level element, and can be undone. Integrated verification remains outstanding. Signed: President.


Placed prefab instances appear as selectable root entries in the primary scene hierarchy and open their inspector. Grouping prefab instances with other level elements remains unavailable. Integrated verification is pending. Signed: President.


Prefab entries in the primary scene hierarchy provide member lock, duplicate and delete-placement actions. The placement changes are staged in the level draft and take effect after save and reload. Integrated verification is pending. Signed: President.


A placed prefab in the primary hierarchy can open its shared definition from the context menu. Existing shared drafts remain available. Integrated verification is pending. Signed: President.


Failed native object placement now releases its own unused identity reservation while retaining reservations that acquired state. This lifecycle fix awaits integrated runtime verification. Signed: President.


Native object placement refuses a requested identity that is already in use instead of silently changing it. The source change awaits integrated runtime verification. Signed: President.


Prefab placements can be organized in scene hierarchy groups. Duplicates retain their group, and deleting a placement removes its hierarchy reference. Multi-element group selection and movement involving prefabs, and capture of groups containing prefab placements, remain unavailable pending coordinated history and runtime support. Integrated verification is pending. Signed: President.


Groups containing only prefab placements can be moved by an offset from the hierarchy context menu. The move is staged as one level-document edit, preserves placement locks and requires save/reload to apply. Dragging prefab groups and moving mixed groups remain unavailable; integrated verification is pending. Signed: President.


A hierarchy group containing only prefab placements can be selected as a group. Matching loaded members receive selection outlines, and the inspector points to the group offset action. Dragging prefab groups and selecting mixed groups containing prefabs remain unavailable. Integrated verification is pending. Signed: President.


A selected prefab-only group can be dragged by a loaded member or moved by an offset. Movement stages one level-document edit; save and reload apply its positions. Mixed groups containing prefabs remain unavailable, and gesture behavior awaits integrated verification. Signed: President.


Prefab-only hierarchy groups can be duplicated with their nested groups and placements, offset by 32 pixels. New placements start locked. Group selection is retained after a successful group move. Mixed groups remain unsupported; integrated verification is pending. Signed: President.


A prefab-only hierarchy group can be deleted with its nested groups and level placements as one undoable draft edit. Shared prefab definitions and private recovery drafts remain. Mixed-group deletion is unavailable, and integrated verification is pending. Signed: President.


Scene hierarchy groups containing prefabs and other level elements can be selected together. Editing on the canvas is blocked while this selection is active until coordinated mixed-group operations are available; use Deselect or choose an individual tree item to edit it. Integrated verification is pending. Signed: President.


The document service now has protected history entries intended for coordinated group edits; normal document undo and redo cannot replay those entries independently. Mixed-group movement is not yet connected and remains unavailable pending cross-owner rollback and verification. Signed: President.

Coordinated movement groundwork now includes ordered participant rollback and guarded level-document history. Mixed-owner movement remains unavailable until transaction cleanup and shared history are integrated and verified. Source syntax checks passed; this is not yet a build or playtest milestone. Signed: President.

An explicit cleanup path is available for abandoned coordinated moves; it protects applied changes and removes rolled-back document redo entries. It remains groundwork pending integration and runtime verification. Signed: President.

Initial coordinated move failures now invoke rollback cleanup; failed cleanup is reported as incomplete. Mixed-owner movement remains unavailable pending shared history and integration checks. Signed: President.

Terrain transactions can now use a guarded shared history order, a prerequisite for treating mixed-owner moves as one undoable action. Native and level-document integration and runtime verification remain pending. Signed: President.

Native group history now records the same reserved order as coordinated terrain. A source scenario covers document and terrain replay; mixed-prefab interaction remains gated until ownership and branch disposal are integrated and verified. Signed: President.

Coordinated redo histories now have dependency-aware retirement primitives. Editor history disposal and live mixed-owner movement remain pending verification. Signed: President.

Coordinated redo retirement now supports a read-only preflight across participants. Integration must account for native edits that currently precede history registration. Signed: President.

Native edits and drag previews now preflight coordinated redo history before changing the scene. The remaining work is to connect retirement to branch deletion and handle editor teardown before enabling mixed-owner moves. Signed: President.

Undone coordinated group retirement now covers terrain redo branches as well as level-document history, preserving earlier redo ancestors. Editor branch-pruning integration and runtime verification remain pending. Signed: President.

Native redo pruning now retires coordinated owners before deleting their history nodes. If retirement fails, the prior branch remains retained and unavailable for replay, while the new edit remains in history. Teardown integration and runtime verification remain pending. Signed: President.

Editor shutdown now preflights coordinated history owners and releases their document undo history while keeping current drafts intact. If a document contains coordinated entries, its full undo/redo history is currently cleared at this boundary. Live mixed-owner movement and runtime verification remain pending. Signed: President.

Prefab group translations now share a validated preparation path, with a coordinated document participant that guards referenced definitions against changes. Live mixed-group movement and runtime verification remain pending. Signed: President.

Prefab group movement now has a preparation snapshot that detects level-draft and definition changes. Live gesture integration and runtime verification remain pending. Signed: President.

The existing prefab-group drag now uses a captured level and definition snapshot, rejecting stale inputs at release. Mixed-owner movement and runtime verification remain pending. Signed: President.

A scoped source-readiness check passed for hierarchy and terrain/decoration prefab work, including required content and build-script parsing. This does not certify linking or runtime behavior; actor/object prefab capture and mixed groups containing prefab placements remain unavailable. Signed: President.

Scene-tree selection supports Ctrl toggles and Shift ranges. Group and Ungroup are available from context menus. Capturing a group containing actors or objects warns that these members are omitted from the prefab; originals remain in the level. Rectangle selection retains its last viewport endpoint when released over the UI. Source syntax checks passed; runtime verification remains pending. Signed: President.

The scene-tree Group action now reads the current selection regardless of active tool and remains visible with an explanation when disabled. Camera > Find selection centers the editor view; Focus selection also fits the selected bounds. Editor zoom ranges from 1/16x to 8x. Runtime verification remains pending. Signed: President.

Scene-tree row context menus expose Group, Duplicate and Delete where supported; group-node menus include Ungroup. The Group dialog now opens before it is drawn. Runtime verification remains pending. Signed: President.

Scene-tree context eligibility now follows its highlighted rows and displays the selected count. The tree explains edit blocks caused by read-only levels, external changes, recovery or a pending prefab placement, with a record-review action for conflicts and recovery. Runtime UI verification remains pending. Signed: President.

Scene-tree group context menus now use per-group popup identities to avoid duplicate ImGui item IDs. Runtime verification remains pending. Signed: President.

Texture browsing and material validation now accept safe paths containing spaces and uppercase PNG extensions. Terrain material decoding retains transparency; runtime verification remains pending. The unified project folder and direct raw-texture palette are still in progress. Signed: President.

The wall inspector now uses the editor grid, presents the chosen image beside its selector, and uses canvas rectangle placement and global editing controls. Existing independent-cell data is preserved until the user switches it to edge slicing. The Database has a separate menu and category navigation. Runtime verification remains pending. Signed: President.

Project-root groundwork supports a flat content layout for manifest format 2 while retaining the existing format. Disposable test snapshots exclude local progress, application binaries and obsolete test folders. Default packaging and runtime verification remain pending. Signed: President.

Game definitions and assets now share the game content source used by packaging. The installed runtime layout and editor startup still require migration to remove the duplicate packaged content. Runtime verification remains pending. Signed: President.

Packaging and application startup now target one project root in source. The build migration is designed to preserve older authored files and refuse conflicts. Runtime and migration verification are still pending. Signed: President.

The clean starter build is assembled from project source without carrying previous build contents. Test-only scenes are excluded; the starter keeps its gameplay setup, starter terrain and selected-character start. The earlier installation is retained separately as a recovery backup. Runtime verification remains pending. Signed: President.

The starter and playable entry now use separate terrain documents, avoiding a startup registry conflict. A startup diagnostic reached the title scene; interactive verification remains pending. Signed: President.

Terrain texture selection now discovers project PNGs recursively, and Refresh Assets rescans them. Wall texture dropdowns show thumbnails in their lists. Larger terrain PNGs are no longer rejected by the former small image-size caps. The a18 editor starts successfully; interactive verification remains pending. Signed: President.

Editor image discovery now uses a project-local cache and loads decoration images on demand. A visibility lookup fix for large decorations and smoother presentation-scene transitions are awaiting interactive verification. For routine artwork, dimensions at or below 1024 x 1024 are recommended; larger images remain supported. Signed: President.

Decoration quarter-turns, independent random horizontal/vertical flips and random rotation are implemented in source, including prefab capture. The main editor palettes retain their last choice and position. Interactive verification is pending. Signed: President.

Decoration rotation is routed by the active Pick or Decoration tool. Scene-tree Categories view has category locks for viewport selection and dragging, with CC0 chest artwork by Blarumyrran, modified by Gaurav. These controls are awaiting interactive verification. Signed: President.
