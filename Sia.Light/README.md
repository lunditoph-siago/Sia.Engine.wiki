# Light Components

Package `Sia.Light`, namespace `Sia.Engine.Lighting`, target `net10.0`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Light).

The package supplies `DirectionalLight`, `PointLight`, `SpotLight`, `LightColor`
and `ShadowCaster` ECS components. They describe scene lighting; they do not
create GPU resources, bake probes or select a renderer.

Compose the required transform and light components, then let rendering
extraction read them. Use finite values, meaningful ranges and ordered spot
cone angles at the application boundary. Directional, local and shadow settings
must also fit the selected rendering path's limits.

The world owns these component values. GPU light buffers, shadow atlases,
environment maps and baked lighting have separate owners in
[Rendering](../Sia.Rendering/README.md) and [PBR](../Sia.Rendering.Pbr/Scenes-and-Lighting.md).
