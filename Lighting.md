# Lighting

## Overview

PowerSurge has an opt-in static terrain-lighting pass and a normal-map comparison study. Both use the same surface-lighting function. Visual lighting and bevels do not change collision or establish gameplay visibility for AI.

## Vector terrain scope

Vector terrain supports world-aligned color textures, per-shape brightness, visual extrusion, and the receiving normal-lighting and direct-light PBR presets. Assign a compatible material and a Static lighting profile to opt in. The older cell contour bevel and material blending instructions below apply to the cell renderer. See [Rendering effects](Rendering-Effects) for vector depth, canvas effects, the world grade and static props.

## Light terrain

1. In **F10**, choose a level Lighting profile with the **Static** driver.
2. Set its directional-light reference and ambient settings.
3. Use a receiving terrain material with the builtin terrain-lit shader and **Receives light** enabled.
4. Save definitions and start/reload a test to adopt them.

An absent directional-light reference gives ambient-only lighting. Unlit materials retain their unlit behavior. Ctrl+Shift+R refreshes image files against the current session's definitions; it does not install a new catalog.

Color textures are sRGB; normal maps contain raw data. Normal orientation is explicit: OpenGL or DirectX, with green inverted for the latter. UV rotation and mirroring transform the normal response as well as color placement. Different color/normal image dimensions are supported.

Missing or invalid normals fall back per material with diagnostics. Shader failure retains cached albedo. Neither failure removes terrain collision.

## Add contour bevels

In **F12 Select/Inspect**, select a terrain shape and expand **Bevel (visual only)**. Enable Linear, Round or Concave relief and tune width, depth and smoothness. Material defaults live in **F10 > Terrain**; shape overrides can return to those defaults.

**Separate** keeps each visible shape's border. **Continuous** suppresses contact bevels against occupied neighbors. **Soft seam** retains a reduced seam slope. Each side controls its own response. Holes retain inward-facing edges. These modes are independent of texture blending and never extrude collision geometry.

Bevels use a bounded distance computation over existing coverage. Refused changes retain a consistent document and visual state. A registered fallback can supply bevel illumination where a static level profile is unavailable; this does not evaluate calendar light.

## Studies and remaining work

Use **Test > Laboratories** for the normal-map study, terrain-lighting course and bevel course. Study preview controls operate on temporary copies. The native renderer supports diffuse response, scalar roughness/specular/emission and normals within its current bounds; this is stylized surface lighting rather than full PBR.

Calendar and weather feed the world grade. Per-surface calendar light, point and spot placement, cast shadows, and gameplay-light queries remain separate work. The vector PBR preset consumes AO, roughness, metallic, and emission masks. A stored field or reference does not establish its renderer. Companion-map generation is planned; safe recipe/output storage exists separately.

See [Backgrounds and sky](Backgrounds-and-Sky), [Terrain](Terrain-and-Materials), and [Feature status](Feature-Status).

Documentation: Wiktor · 10 December 2026.
