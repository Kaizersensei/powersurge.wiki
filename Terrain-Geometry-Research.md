# Terrain geometry research

For the current creator workflow, read [Terrain and materials](Terrain-and-Materials), [Getting started](Getting-Started), and [Feature status](Feature-Status). This page retains historical research and successive checkpoints; earlier “not connected,” open-path and route descriptions are not current instructions.

> Earlier dated entries below are historical development notes. The current editor uses closed vector shapes, editable points, multi-selection and per-shape brightness; older entries describing unconnected or open-path prototypes are superseded. Legacy green/yellow collision routes are inactive; earlier route references below are historical.

InfiniBoard is a useful reference for vector-shape editing workflows. This is a source review, not a claim that the features below are already present in PowerSurge.

## Useful groundwork

- Elements have stable IDs, local geometry, position, dimensions, rotation, scale, stacking order and separate styles.
- Vector points have stable IDs and can be corners or curves with relative incoming and outgoing Bézier handles.
- Drawing supports lines, pencil strokes, rectangles and ellipses; selection enables move, resize and rotation. Path editing exposes point and handle manipulation.
- Pencil capture keeps raw samples and can simplify them with an adjustable tolerance before applying smooth curve handles. Its element-based action history groups continuous gestures.
- View translation and zoom are separate from element coordinates. Fill and stroke settings are separate from geometry.

## Terrain-specific design work

A terrain model needs closed contours, holes, collision, material identity, grouping and prefabs. Define the relationship between edited geometry, visual output and physics before adopting a representation. Avoid coupling level limits to the number of drawing points without measurements. Consider spatial indexing, incremental collision/visual rebuilds, viewport culling and bounded interaction overlays as separate performance work.

InfiniBoard currently renders through React, DOM and SVG. Its source alone does not establish a high-point-count performance budget for PowerSurge. Its pencil paths are treated as open; rectangle and ellipse editing uses bounds. It is not evidence that closed paths with holes, polygon boolean operations or game collision are implemented. InfiniBoard is an in-house tool and its source is available for this project.

Signed: President.

## Vector foundation in progress

A separate versioned vector document and geometry foundation is under development. It represents shape transforms, editable Bézier nodes, closed contours, holes and open-width paths, and uses the pinned Clipper2 polygon library for coverage and boolean operations. Initial isolated checks cover serialization, holes, transforms and union/subtraction. This is not yet connected to the level editor, terrain renderer or Surge collision; legacy terrain remains in use until replacement is ready. Topology validation, brush authoring, incremental rebuilding and the new default level are still pending.

Signed: President.

The geometry foundation now has a non-mutating contour inspection operation and a separate explicit normalization operation. The initial diagnostics cover degenerate edges, self-intersections, touching or intersecting contours, nested outer contours, nested holes and holes outside a single outer contour. This is still isolated source code; editor warnings, undoable fixes and last-valid runtime previews have not yet been connected or tested in the application. Signed: President.

The draft foundation now retains invalid contour edits separately from its last valid document and supports undo/redo. Explicit normalization is available for filled, closed contours without brush provenance; it replaces the affected curves with polygonal contours and refuses results that remain invalid. Open-path and brush-provenance normalization still need design and implementation. These operations are not yet exposed in the editor or connected to terrain collision. Signed: President.

The isolated vector tools now create triangle, rectangle, ellipse and circle contours, plus open freehand paths with retained input samples and adjustable simplification/smoothing. Regenerating a freehand path replaces its edited points, as planned, and can be wrapped in the draft undo system. These functions are not yet exposed in the editor; brush-to-shape boolean merging, closed multipoint tools and hole authoring remain unimplemented. Signed: President.

The draft foundation also supports explicit undoable union and carving of filled closed vector shapes. Shape identity and transform are retained, and carving can create holes or separate islands. These operations currently polygonize the result and refuse shapes with retained brush samples; provenance-preserving brush merging and all editor controls remain future work. This is not yet a playable terrain feature. Signed: President.

An in-engine **Vector geometry foundation checks** laboratory is available in source under the editor's Test menu. It checks templates, serialization, holes, transforms, undo and freehand simplification in a disposable session. It does not test playable vector terrain; running it inside the application awaits a new build. Signed: President.

The isolated geometry foundation can triangulate validated regions and verifies the returned triangle area. Its native check includes a carved hole and verifies triangles stay within the source region. The pinned Clipper2 triangulator is labeled beta upstream; these checks do not yet establish its suitability for arbitrary terrain. Rendering and broader topology/performance verification remain pending. Signed: President.

The isolated collision foundation can prepare an individual vector shape and sample it in 64-pixel chunks at the existing two-pixel terrain resolution. It retains the shape ID and collision route, supports holes and can query distant chunks independently of rendering. This has not yet been connected to Surge obstacles, actors or the editor, and the two-pixel sampling is a compatibility starting point rather than a final precision decision. Signed: President.

An isolated world-staging prototype prepares per-shape meshes and collision sources atomically, reuses unchanged shapes, and queries distant collision chunks. It is not yet connected to a game level, renderer, or engine obstacles. Its current bounds scan and triangulation still require integration and performance evaluation. Signed: President.

A C-compatible interface now exposes staged shape metadata, triangles, and independently sampled signed-coordinate collision chunks. Callers own their output buffers; shape metadata strings are borrowed until the next successful publication or destruction. Publication errors retain the previous world. This interface is not yet attached to level loading, drawing, or collision obstacles. Signed: President.

The staged vector world now builds a bounding-volume index for viewport and collision-chunk queries, returning matching shapes in document order. The index is published with the geometry and retains the last valid version if preparation fails. Its cost and large-world behavior have not yet been profiled in an integrated level. Signed: President.

A native obstacle adapter now converts one sampled shape chunk into an owned Surge collision mask and obstacle. Each chunk retains its collision route; callers must clear every obstacle map that references an owner before destroying it. An in-engine diagnostic is wired to the vector geometry lab but has not yet been run in the application. This adapter is not yet attached to level loading. Signed: President.

The native collision adapter can stage an independently owned, bounded region from signed chunk coordinates, including regions outside the camera. The caller supplies the work budget; a failed preparation returns no partial region. Callers must clear or destroy any referencing obstacle maps before releasing the region. Level and checkpoint wiring and integrated runtime verification remain pending. Signed: President.

Curve flattening now measures control handles against the finite endpoint segment, retaining collinear curves that overshoot their endpoints instead of collapsing them into straight segments. This applies before mesh and collision generation. Signed: President.

The level checkpoint query now accepts an explicitly supplied vector world and owns its off-screen collision region for the lifetime of the query. A failed region preparation rejects the query rather than reporting missing terrain as empty space. Existing checkpoint callers retain their previous behavior; automatic use by vector levels is not yet connected. The integrated checkpoint diagnostic has not yet been run. Signed: President.

When a vector scene is explicitly activated, the live level obstacle map now receives a camera-region collision lease, and ordinary checkpoint queries independently sample the active vector world. Level teardown releases the live region after destroying its map. Existing levels do not activate vector terrain automatically; document loading, rendering, editor integration, and the integrated runtime diagnostic remain pending. The temporary per-query work budget is an operational guard, not a document shape limit. Signed: President.

A first vector color renderer can stage an explicitly activated scene with its referenced material textures and draw world-aligned repeating textures on the vector triangles. Material loading failure leaves the scene inactive. This first pass does not yet implement material blending, lighting, bevels, editor overlays, or automatic vector-document loading. Texture wrapping and visual alignment still require an integrated GPU and gameplay check. Signed: President.

A native compilation exposed a C/C++ linkage mismatch in the vector obstacle adapter; the declarations have been corrected and the engine now links. This establishes buildability only: vector document loading, the replacement level, and the in-engine/GPU journey still require implementation and verification. Signed: President.

A small read-only vector runtime course is now registered in the laboratory menu. Its geometry and materials load through the level attachment, and the native build completed. The vector geometry/collision diagnostic passed in-engine (57 geometry and 10 adapter checks); a short course startup run also completed, but that is not a visual or hands-on acceptance test. Vector editing, the replacement default level, signed-world camera behavior, and integrated material effects remain open. Signed: President.

Vector scenes now use signed camera bounds around world zero, including signed camera-lock rectangles, rather than inheriting the legacy level-size clamp. A scene activation refreshes the camera bounds at the level spawn point. Native camera checks are prepared but have not yet been run in a rebuilt application; other engine and actor bounds still need integrated verification. Signed: President.

Vector scene replacement now stages candidate geometry, material textures, and the current live collision region before clearing the old level map and publishing the change. Failed staging leaves the previous world and map intact. This is a runtime boundary for future editing; it is not yet connected to the terrain workspace. Signed: President.

Loaded vector levels now create a shared authoring session with stable session tokens, draft validation, undo/redo and staged publication for moves, primitive creation and deletion. This session is not yet exposed through the editor, and file saving and material-catalog refresh remain pending. A focused non-interactive check covers failed publication and invalid-draft retention. Signed: President.

Vector drafts now use the terrain save workflow: invalid drafts and detected external changes are refused, the candidate is written and verified in a new temporary file, and the previous document is backed up before replacement. Existing temporary files are preserved. Conflict checks do not provide a cross-process lock, so a writer racing the final replacement remains an unresolved coordination case. Editor controls and an integrated save journey remain pending. Signed: President.

The editor now has an initial vector Pick path: scene-tree entries use stable session identities, clicking a visible shape selects it, and dragging previews its outline before one undoable move. Saving uses the vector draft workflow. Before resuming, actor positions are checked against vector collision; the current guard refuses unsafe resumes rather than performing the planned automatic relocation. These controls have not yet had an integrated interactive test, and the course remains read-only. Signed: President.

The vector terrain palette now offers two-point triangle, rectangle, ellipse, and circle templates with a material choice and optional grid snapping. The isolated vector course is editable; unfinished placement can be cancelled, and created shapes use the shared draft and save workflow. These controls have passed source syntax checks only and still need integrated interaction and visual testing. Hollow outlines, multipoint paths, holes, brush/line tools and material effects remain open. Signed: President.

Closed vector shapes now have filled/hollow, outline-width and optional-collision controls, both as defaults for new primitives and as edits on selected shapes. Their material can be changed through the existing thumbnail picker. Fill and closed-outline width are refused for open-only paths. Separate fill/outline materials and integrated interactive verification remain pending. Signed: President.

The vector terrain palette now includes an Add hole mode for the closed templates. A hole belongs to the selected filled parent and retains its curve handles in the parent's coordinate system, including under reflected or scaled transforms. This first mode rejects holes that touch or cross existing boundaries; freeform and boundary-crossing cuts remain later work. The control has not yet been tested interactively. Signed: President.

The vector palette now supports closed multipoint shapes and interior multipoint holes. A contour requires at least three points and closes through Finish, Enter, or the starting point; creators can remove the latest point or cancel the pending contour. Degenerate, self-crossing and invalid hole closures are refused without changing the saved draft. Integrated input and visual review remain pending. Signed: President.

The vector palette now includes open Line and Freehand paths with configurable width and optional collision. Lines offer linear, over and under curves; freehand stores its original samples alongside the simplified editable path. Each stroke is currently a separate shape, and merging sampled strokes is still pending. Input, rendering and performance have not yet been reviewed interactively. Signed: President.

Selected vector shapes now have an Edit points mode in Pick: points and Bézier handles can be dragged, and a selected point can be switched between straight and curved. Edits use the parent transform, are undoable, and retain freehand source samples. Invalid contours remain visible as drafts while the last valid terrain stays active; saving refuses the invalid draft. The point overlay caches its flattened geometry between changes. Integrated interaction and performance testing remain pending. Signed: President.

Point editing now supports inserting a point after the selected point and deleting a selected point. Curved insertion subdivides the existing Bézier segment without changing its curve; deletion reconnects its neighbors and is refused if the contour would fall below three closed points or two open points. Original freehand samples are retained. The controls still require interactive verification. Signed: President.

### Native authoring checkpoint

The isolated vector terrain course has a native authoring check covering creation, selection, holes, movement, undo/redo and protected saves. Geometry checks include circular holes and distant coordinates; area validation follows the geometry library's quantized grid. These checks exercise the authoring services and do not replace interactive inspection of the editor, rendering, collision or gameplay.

Signed: President

### Interactive editor feedback

A hands-on test of an existing terrain shape confirmed point editing, curve editing, point insertion and subsequent editing, player collision against the changed terrain, and scene-tree response to clicks. This is a focused result; other authoring paths, performance and extended gameplay remain to be tested.

Signed: President

### New-project starter template

The maintained starter template now specifies a vector floor centered around world zero, with the player and sky origin aligned to that coordinate system. This applies when creating a new project; existing project files are not migrated or replaced. JSON structure has been checked, but a rebuilt package and interactive startup/collision test are still required.

Signed: President

### New-level creation

New levels created through the database workspace now receive a vector starter floor and a world-zero spawn. Creation journals distinguish the vector template from older cell-based templates, retaining the older recovery path. The affected editor components compile; the integrated creation and recovery checks still need to run in a rebuilt application.

Signed: President

### Shader material groundwork

The existing material registry already describes shader profiles, typed parameters and companion maps. A renderer-independent 2D context now defines signed world coordinates, altitude in metres, and optional geometry-derived boundary normal, distance and slope. Missing boundary information remains explicitly unavailable; texture normal maps describe surface detail and are not terrain slope. This context is not yet attached to the vector renderer or supplied to shaders.

The Godot material references include stochastic de-tiling and Voronoi-style variation, slope/altitude masks and weather responses. These are study references rather than directly executable OpenGL shaders. Adaptation must preserve stable world-space sampling and define blending and edge behavior. A future shader bevel can use boundary distance and direction, including holes and the selected separate, continuous or soft-seam contact mode; generating and efficiently supplying that data is still an open design and performance task. Visual relief does not change collision.

Signed: President

### Deferred bevel experiment

After vector shapes are fully integrated, compare low-resolution masks generated from resolved contours for a shader bevel. Derive approximate edge distance and outward direction, smooth/interpolate as needed, and combine the broad bevel with material normal maps and lighting. Test curves, holes, narrow areas and touching/overlapping shapes under separate, continuous and soft-seam contact modes. Cache and invalidate affected regions on geometry changes; evaluate resolutions, artifacts and cost before selecting an approach. Visual relief does not alter collision.

Signed: President

### Integrated vector editing checkpoint

Vector scene publication now stages edits from the prior prepared world and reuses unchanged shape data and material bitmaps. Reload materials replaces vector textures without rebuilding geometry or collision. The Pick inspector offers names, numeric rotation and scale, and whole-shape deletion; these are undoable and retain stable shape identities. Native diagnostics cover these operations, but interactive inspector and large-scene performance verification remain open. Automatic relocation of actors enclosed by edited terrain, full material effects, shape grouping and prefabs are not complete.

Signed: President

### Resuming after terrain edits

When vector terrain encloses a living actor, the editor plans a nearby clear location, then tries the actor's spawn and level spawn as fallbacks. Terrain and other living soft-solid actors are considered. Positions are applied only after a plan exists for every affected actor; otherwise resuming is refused. Ordinary committed actions remain active; affected grapple or traversal attachments are released. An isolated test covered one enclosed player and preserved health. Multi-actor, fallback and no-solution scenarios still require integrated verification.

Signed: President

The disposable vector authoring check now also verifies that a fully blocked relocation leaves the player unchanged and that a distant actor-spawn fallback is used when nearby space is blocked. These are single-player service checks; multi-actor planning, attachment cleanup and manual editor interaction remain to be verified.

Signed: President

### Shape collision routes and visual order

The vector shape inspector now exposes the existing default, green and yellow terrain collision routes and a separate visual-order value. Changing either property is undoable; visual stacking does not change collision routing. The affected components compile and the standalone vector diagnostic passes, but the updated controls have not yet been packaged or tested interactively.

Signed: President

### Boundary carving

A separate Carve operation supports closed template or multipoint cuts that cross a filled vector shape's boundary. Unlike an interior hole, boolean carving converts the affected target contours to straight segments; the editor warns before placement and undo restores the prior curves. Whole-shape removal is refused in this operation, and open or sample-preserving brush paths are not eligible. The core diagnostic passed 119 checks and the affected components compiled. The new editor flow still needs integrated and hands-on verification.

Signed: President

### Freehand sample regeneration

A sampled vector path can be regenerated from its retained original pointer samples using adjustable simplification tolerance and smoothing. The inspector warns that regeneration replaces manual point edits; the prior path remains available through undo. Shape identity and source samples are retained. The affected components compiled and 122 focused vector checks passed; the editor-path check and interactive review await an integrated build.

Signed: President

The combined integration build passed the native vector geometry and authoring checks, including route/order undo, boundary carving, freehand regeneration, safe relocation and save handling. These checks use synthetic editor-service inputs; the new controls still require hands-on review.

Signed: President

### Shift-line input binding

The vector terrain tools now support Shift plus two clicks to create a line without changing the selected shape or freehand tool. The initial click selects line mode; the second may be placed after releasing Shift. Grid snapping, the configured line width/curve and Escape or right-click cancellation apply. The related components compiled; the added editor-path checks await an integrated run and real input review.

Signed: President

### Shape duplication

Vector shapes can be duplicated from Pick with a one-grid-step offset. The independent copy receives a new shape ID while retaining contours, curves, freehand samples, material and collision properties; duplication is undoable. The core and editor components compiled and 125 focused vector checks passed. The added editor-path check and real interaction still await an integration build.

Signed: President

### Point and knife gestures

In Pick, Shift-click inserts a point at the cursor on the nearest connected contour segment; Ctrl-click removes a nearby point. Alt-drag splits the selected filled shape into two independently editable shapes. The knife must span every boundary it crosses; open paths and paths with retained freehand samples are currently refused. Knife cuts flatten affected curves into straight segments; undo restores the original shape. This replaces the earlier vector Shift-line shortcut; the Line tool remains available.

Optional 32×32 cursor icons are reserved in the helper atlas, using one-based grid coordinates: insert row 5 column 2, remove row 5 column 3, knife row 5 column 4. Empty cells use temporary markers. Filled cells are picked up when the atlas is reloaded.

The native checks cover point and knife services, including a cut through a hole. Actual mouse/keyboard gestures and the knife preview still require hands-on verification.

Signed: President

Modifier-assisted point editing uses the editor's Shift-click and Ctrl-click commands directly. Shift-click inserts on the selected contour; Ctrl-click removes a nearby control point. The vector editor diagnostic checks modifier routing as well as authoring operations. Manual interaction remains part of editor review.


### Shape and prefab direction

A common shape foundation is intended for freeform and grid-snapped level and prefab construction. Collision, visual placement and materials are independent. A future nine-patch projection may mask a rectangular patch with any shape, while surface-following projection requires a separate study. Existing walls remain supported until equivalent behavior and safe migration are demonstrated.

Prefab authoring should preserve editable source groups and offer linked compositions, independent copies, flattened group or subgroup images, and hybrid exports with separate interactive parts and simplified collision. Linked reuse is distinct from renderer batching or instancing; image outputs require an explicit rebuild when source changes.

Deferred: non-destructive Boolean groups for union, subtraction and intersection. Shapes remain editable children with explicit ordering and semantics to be designed, and scene-tree icons should be reserved for these groups. This is separate from the current destructive, undoable Add area operation, which converts affected curves to segments.

Signed: President.

The shape editor source now includes an undoable Add area operation for closed template and multipoint shapes. It preserves the target identity and properties, but converts affected curves to segments and refuses sampled or open paths. The changed components compile; the new operation has not yet been packaged or run in the interactive editor. The helper atlas reserves one-based row 5 columns 5, 6 and 7 for union, subtraction and intersection group icons; these groups remain deferred.

Signed: President.

### Closed-shape editor test gate

The new terrain workflow uses closed shapes. Line and freehand drawing create filled polygonal coverage at the configured stroke width; a two-point linear stroke produces a straight strip. This conversion creates editable perimeter points and replaces the stroke's original editable centerline and samples. Undo removes the entire new shape in one step. Earlier terrain formats are not a compatibility target.

The current test build includes point and knife gestures, templates, multipoint shapes, holes, carving, Add area, collision and visual-order controls. The focused geometry check passed 138 checks plus 13 isolated obstacle checks; the editor journey passed 50 checks in a disposable session. These are service-driven checks, not interactive mouse, large-level performance, multi-actor relocation or visual acceptance. Manual testing remains the gate before calling the foundation complete. Boolean group editing, prefab authoring, wall-tool integration and shader materials remain separate work.

Signed: President.

### Shape editor workflow refinements

Shape creation settings are available from the toolbar, leaving the terrain drawer for material selection. The terrain scene tree fills the available height and can collapse to its title bar. Its terrain entries offer duplicate (offset by the grid) and delete. The new freehand outline pass reduces perimeter points and attempts to fit curves; it checks topology and total area difference and falls back when the candidate is unsuitable. The geometry diagnostic passed 143 checks and 13 obstacle checks, including a representative freehand curve. Visual and interactive review are still required.

Rectangle multi-selection, common-property editing with mixed-value indicators, affine bounding-box handles, and scene-tree entries and context actions for other element types are not yet implemented. Numeric single-shape rotation and scaling already exist. These changes have not yet been included in the current portable build.

Signed: President.

### Multi-selection and transforms

Pick can drag a marquee from empty space to select intersecting terrain-shape bounds. The inspector exposes shared material, fill, collision, route and visual-order values; differing values are shown as multiple values. Group property changes and group movement are each one undo step. Single shapes offer numeric rotation/scale and optional bounding-box corner handles for affine deformation; the opposite corner remains fixed. Corner handles are a first transform interface and do not yet apply to multiple shapes together.

The scene tree includes terrain, persistent objects, bricks and walls; supported entries offer duplicate and delete. Terrain and object/brick actions use their respective level history; walls use the shared level-document history. Freehand fitting uses a bounded area/topology approximation; visual inspection remains necessary.

The focused geometry check passed 143 checks and 13 isolated obstacle checks, the editor journey passed 62 checks including selection and undo, the UI contract passed 108 checks, and the wall check passed 119 checks. The installed executable passed the editor journey again. Automated checks do not establish hands-on interaction or large-level performance.

Signed: President.

### Terrain palette and persistent deformation frames

Terrain creation options are shown in a movable, collapsible Shape tools palette. Stroke-width editing applies to freehand; Line creates a one-pixel closed strip. Only the active mode is highlighted, and Deselect sits beside Pick. Labeled controls in the shape and wall inspectors use label-first rows with bounded field widths.

The bounding frame is a four-corner deformation frame, not an affine transform. Dragging a corner keeps the other three fixed; the changed frame is stored with the shape and survives subsequent edits, undo and save/reload. Folded or collapsed frames are refused. Mapping Bézier control points through a non-affine deformation is an approximation.

The automated editor journey now creates, moves and edits terrain, toggles collision, saves and reloads the document, then checks the reloaded collision samples and the actual actor body's clearance against both states. The installed build passed 80 checks; geometry passed 143 plus 13 obstacle checks, the editor contract 108, and wall checks 119. The body probe does not simulate a full walking/jumping playthrough; interactive layout and motion remain separate checks.

Signed: President.

### Ground contact on sampled slopes

A shallow deformed vector floor exposed brief ground-contact losses while walking. A disposable reproduction uses the same slope dimensions and the actual actor and sampled collision chunks. The actor bridge now attempts to reacquire solid floor within three pixels after an unintended contact loss during ordinary grounded locomotion; explicit jump and detach states are excluded.

The focused reproduction passed uphill and downhill movement without ground-state losses, plus a jump and a walk off the edge. The existing editor journey also passed 84 checks. This is a bounded contact fix rather than a general proof for every slope, moving surface or combat state; hands-on testing remains valuable.

Signed: President.

### Collision masks and shape collider overlay

Vector terrain still samples coverage in two-pixel cells on a 64-pixel grid. Runtime collision now combines those samples into a continuous mask per shape and active region where the mask fits the 32 MiB bitmap budget; oversized regions fall back to bounded spatial partitions. Shapes and collision routes remain separate. This removes internal chunk tops and sides from ordinary-sized collision masks. Large-world memory and performance remain to be measured.

View > Collision overlays > Shape collision masks shows solid sampled coverage in cyan and outlines active runtime mask bounds. Include non-solid shape preview adds hypothetical coverage in orange; non-solid shapes do not become collidable. The overlay has a work limit and may request zooming in. Both toggles start off.

The slope trace reproduced a solver jump to the top of an internal collision chunk. A vertical-only merge removed the penetration but exposed horizontal seam stalls; the two-dimensional mask removed both in the tested slope. The final focused run passed 143 geometry checks, 17 obstacle checks and 151 editor/actor checks, including downhill and uphill movement, jumping, leaving an edge, no sampled penetration or sustained stall, holes, negative coordinates and routes. The mask visual and broader gameplay still need hands-on review.

Signed: President.

Vector terrain merges registered palette libraries with its level material library for palette selection and rendering. Materials keep their stable IDs and folder-based names; texture files still require registration. Signed: President.

