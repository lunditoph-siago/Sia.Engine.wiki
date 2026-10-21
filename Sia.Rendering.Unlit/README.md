# Unlit Rendering

Package `Sia.Rendering.Unlit`, namespace `Sia.Engine.Rendering.Unlit`, targets
`net11.0` and `net11.0-browser`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Rendering.Unlit).

`UnlitMaterial` describes unlit shading. `UnlitRenderer` consumes extracted views;
`UnlitRenderFeature` delegates extraction, preparation, queueing and graph
contribution to it under feature key `unlit`.

Scene mesh components refer to inventories whose selected Raster products must
already be acquired. MeshRegistry/render caches resolve them; Unlit does not
introduce a separate asset loader or geometry cooker. Keep asset owners alive
until rendering consumers stop.

Register the feature in the explicit rendering pipeline and follow
[Frames and Features](../Sia.Rendering/Frames-and-Features.md). The application
owns renderer/pipeline resources, presentation and queue completion. The Unlit
example path is independent of Bunny's PBR scene/quality/lighting options.
