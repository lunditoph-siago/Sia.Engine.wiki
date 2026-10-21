# Debug Geometry

Package `Sia.Rendering.Debug`, namespace `Sia.Engine.Rendering.Debug`, targets
`net11.0` and `net11.0-browser`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Rendering.Debug).

`DebugDrawList` accumulates triangle vertices with `AddTriangle`, `AddQuad`,
`AddBox`, `AddSphere`, `AddCapsule`, `AddLine` and `AddMarker`. `Clear` resets
the current list; `Vertices`, `VertexCount` and `TriangleCount` expose its data.
Borrowed spans must not outlive list mutation or reallocation.

`DebugRenderer`, `DebugPipeline`, `DebugRenderFeature` and graph hooks integrate
the geometry with the existing frame pipeline. Keep scene/depth/output attachment
choices explicit and compatible with the render target. Debug rendering owns no
application scene update or asset publication workflow.

The application clears/rebuilds draw input and disposes owned GPU resources at
the proper queue boundary. CPU generation checks are in
`Sia.Rendering.Debug.Tests`; they do not validate actual browser/GPU overlays.
