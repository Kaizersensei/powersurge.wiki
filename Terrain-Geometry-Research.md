# Terrain geometry research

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
