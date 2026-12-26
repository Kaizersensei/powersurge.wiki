# Rendering effects

PowerSurge gives a level shared depth projection while retaining separate controls for collision and Z-layer ordering. Terrain depth is editable directly in the level. Registered effects, materials, and optional presets also have saved project records.

## Terrain depth

In F12, choose **Pick** and expand **Level depth** in the inspector. The controls edit one projection for the level. Select an individual shape to toggle **Apply depth to selected shape**. New terrain shapes participate by default. Change the settings in place to see the result and save or undo them with the other terrain edits.

A version 2 or later vector terrain document stores the shared settings in its top-level visual_depth block and the level-space pixel anchor in depth_origin. Older documents keep their authored projection until their depth settings are edited. The first edit adopts the deepest solid extrusion as the shared starting point, or the deepest visual extrusion when there is no solid one, and preserves which existing shapes participated.

| Field | Default | Range and behavior |
| --- | --- | --- |
| pixels | 0 | 0–1024 pixels. Zero uses the ordinary flat surface. |
| angle_degrees | -135 | -180–180 degrees clockwise from screen right. The default puts the rear up and to the left of the front. |
| side_material | Empty | Select a project material or texture for the sides and rear cap. Empty uses each shape’s own material. |
| rear_cap | false | Draw a displaced rear face using the parent's triangulated outline and holes. |
| parallax | [0, 0] | X and Y factors from -1 to 1. Only the rear is offset by camera travel relative to depth_origin. The parallax contribution is limited to the extrusion length. |

The playable face stays fixed. Side faces retain holes and use repeat coordinates along their outline and through their depth. Generated sides and rear caps on the same Z layer share a depth pass. Their distance from the front determines which surface is visible where they overlap. Fixed fronts on that layer draw over its extrusion. Separate Z layers use their authored queue order. Neighboring enabled shapes use the same angle, thickness, and parallax. See [Terrain and materials](Terrain-and-Materials).

Standalone decoration stamps and linked prefab decorations use their Z value to choose a position along the level depth plane. Z 0 is the rear, Z 0.25 is halfway, and Z 0.5 is the fixed front. Values above 0.5 are foreground layers with no depth shift. The same level projection supplies the reference plane. At zero depth, all stamps stay at their authored positions.

Decorations between the front and rear inherit the same camera parallax and cap as the reference shape, in proportion to their distance from the front. Position fields and grid snapping still use authored coordinates. Placement previews, picking, and outlines use the projected position.

## Shape depth steps

Select a terrain shape in **F12 → Pick** and expand **Shape depth**. Enter an integer depth step. Zero is the playable plane, positive values move toward the rear, and negative values move toward the foreground. Each step adds one level depth and the same camera-dependent parallax. Depth-step ordering separates shapes at equal Front Z, while Front Z remains available for deliberate layering.

**Level depth → Action plane offset (px)** sets one pixel distance for every solid terrain shape in the level. Zero retains authored collision positions; positive values move collision toward the rear along the shared depth angle, and negative values move it forward. It is independent of the visual depth distance and each shape’s depth step. Collision remains fixed in world coordinates as the camera moves, so parallax can move visual surfaces relative to it. Use non-solid shapes for purely cosmetic pieces. Levels without this setting default to zero. Earlier per-shape `action_step` fields are retained in source data but no longer control collision.

A selected decoration has its own **Depth step**, projected using the same level depth and parallax in addition to its Z-based position; saved placements and captured prefab members retain it. At equal Z, greater depth steps draw behind smaller steps. Rectangular walls expose **Depth order** for the same secondary sort; this control orders their existing wall artwork and does not displace wall geometry or collision. Normal Z order remains primary.

**Set Wall Z** enables an independent wall order. The wall is always drawn below its own front, even if its requested value is at or above Front Z. When Wall Z is unset, it follows immediately behind Front Z. These settings are stored in the terrain document and support the existing undo and save workflow.

## Shape faces

Select one terrain shape in **F12 → Pick**, then expand **Shape faces**. Uncheck **Front**, **Top**, **Left**, or **Right** to skip that group on the selected shape. Front controls the original flat face. Top, Left and Right group extruded edges into 90-degree sectors using their outward normals in level space. Slopes belong to the closest of those directions. Downward sides follow the normal visibility test. The level’s Draw rear face setting still controls the rear cap.

Generated side walls follow the combined outline of terrain at the same depth step that shares a depth projection, even across different Front Z layers. At a join or overlap, only the exposed portion of each edge draws. Coincident exterior edges draw once using the foremost enabled wall. The face toggles add per-shape cuts to that exterior.

These face controls affect rendering. They are saved on the shape and can be undone through terrain history. Newly created shapes and fresh Starter floors use Z 0.5. Existing shapes retain their authored Z values.

## Saving depth presets

To reuse depth settings, open **F10 → Terrain**, select a terrain material library, and expand **Level depth presets**. Add a named preset or copy the current level values into it. Save the library. Reopen or reload the level to refresh the preset list. **Apply saved depth preset** in F12 copies the preset’s depth, angle, parallax, and rear-face option into the level. The local origin, side material and shape participation stay in the level.

## Material and canvas presets

Use **builtin:terrain-lit** or **builtin:surface-pbr** with a receiving vector material and a Static level lighting profile. PBR uses direct directional light and ambient light. The inputs are normal strength, roughness, metallic, ambient occlusion, and emission energy. Optional roughness, metallic, AO, and emission maps take their scalar values from the red channel and multiply the authored scalar. Normal-map channels are read as data. Albedo is sRGB. Reflections, shadow casting, and indirect light are outside the current preset. See [Lighting](Lighting).

The **builtin:canvas-tint** profile defines tint, strength, and weather_response with typed shader parameters. A level's canvas_effects list binds one preset to a placement using target, id, and profile. Targets are terrain shape IDs, wall IDs, decoration placement IDs in lowercase hexadecimal, and prefab-decoration IDs in instance/member form. Tint preserves the existing alpha. A terrain binding selects canvas tint for the entire shape, including depth faces. Canvas tint increases its mix as local precipitation rises when weather_response is enabled.

## World grade

A level may attach a registered world_grade record through properties.world_grade.profile. The record mode is off, calendar, or forced. Calendar interpolates daylight_exposure and night_exposure using the shared daylight calculation. Forced uses forced_exposure, with negative values darkening the world and positive values brightening it. The exposure range is -8 to 8 EV.

Set saturation from 0 to 2, and tint_amount and weather_haze from 0 to 1. Colors tint and haze_color use sRGB triples. Haze responds to the level's effective local precipitation and fades out indoors when weather is suppressed. The effect applies to the rendered world before the HUD, menus, and editor overlays. It uses a separate color snapshot and does not change the calendar.

## Visual models

Register a visual_model with geometry card or obj. A card uses width_m and height_m, accepts a decoration PNG, and is anchored at the middle of its lower edge. OBJ geometry reads positions, UVs and optional normals from a project-relative models/ file. Use triangles or planar convex faces. Prepare concave faces in the source modeler. An OBJ import uses one PowerSurge material choice per placement. External MTL files are not evaluated.

A level's visual_props array places registered visual models. A prop can reference a shared material or use its default texture. Position is a level pixel pair. depth_m offsets the prop along the orthographic depth axis. Rotate around X, Y, and Z in degrees, scale each axis independently, and set shear in XY, XZ, and YZ order. Props on the same Z layer share a depth pass. Cards use an alpha cutoff and recognize the legacy magenta mask. Props respond to Static level lighting and have no collision.

## Preview

Use **Test > Laboratories** or run the native executable with --lab terrain-depth or --lab terrain-render. Each starts a separate course and uses disposable progress. The terrain course illustrates parallax, a slope, and an opening in the floor. The rendering course adds registered material and world effects, a card, and a transformed model.

Signed: Graphite.


## Measuring terrain performance

Open **Live diagnostics → Frame performance** from the editor menu. Reset the frame history before a comparison. The panel retains the most recent 3,600 presented frames in memory, including gameplay while the window is closed. **Copy frame CSV** sends the current history to the clipboard. Capture the data before changing levels or including long pauses. Copying and displaying statistics also cost time, so close the panel during measurement.

Edit **powersurge.ini** beside the executable and restart PowerSurge. Portable updates preserve this file. The default settings are

    [performance]
    terrain_renderer=legacy
    collision=cached

The following values select terrain rendering.

| Value | Drawing path |
| --- | --- |
| legacy (default) | CPU-projected geometry submitted to Allegro with local depth targets |
| mesh | Persistent GPU vertex buffers with oblique orthographic projection and local depth targets |
| direct | Mesh rendering plus direct wall drawing on compatible depth targets |

The requested mode is displayed in the diagnostics panel. **Mesh uploads** counts successful buffer creations. After the first view of the course, camera movement across the same shapes should use the existing buffers. Look at **Direct wall passes** and **Wall targets** to determine which passes ran. A direct pass requires compatible depth ownership, projection, scale and opaque materials. Other layers use local depth. Unsupported mesh allocations fall back to CPU submission.

Use **collision=bitmap** for an uncached comparison with bitmap conversion. Use **collision=cached** for direct cell conversion and reuse. **Mask reuse** counts previously assembled masks and **Mask pixels built** counts newly processed pixels. Camera motion can expose new clipped regions. Gameplay and F12 editing have different update paths.

For repeatable comparisons use the same level, 1920×1080 world view, zoom, sync settings and camera route. Warm up the route and reset history for each 60-second run. Repeat each case three times. Compare stationary, continuous traversal, return traversal, dense overlapping walls, F12 dragging and hierarchy browsing. Hold collision mode constant while varying the renderer, then hold the renderer constant while varying collision. Check slopes, internal joins, caps, lighting, cutouts, ordering, parallax, collision, picking and undo visually.

Read the times as nested measurements. Scene update includes obstacle and script processing. Render includes terrain submission and display flip. Input to flip measures elapsed time from the earliest captured input timestamp to flip return, which includes queue delay. GPU timestamps require compatible desktop OpenGL and can arrive together in a later frame. Compare their totals across warmed captures. Frame interval measures successive completed presentations. The 60 Hz reference budget is 16.67 ms. Examine 95th and 99th percentiles and intervals longer than 33.33 ms alongside background system activity.

Signed by Graphite.

## Portable application data

The writable **userdata** folder beside the executable holds disposable lab workspaces, recent project history, general editor preferences, draft recovery, caches and standalone saves. The bundled project and explicitly opened projects keep their session files, drafts, editor preferences and saves in the project's **.powersurge** directory. Include both folders and **powersurge.ini** when backing up the portable application. Project copies and test snapshots exclude launch settings and runtime state.

Signed by Graphite.
