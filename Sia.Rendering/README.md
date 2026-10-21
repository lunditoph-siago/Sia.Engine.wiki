# Rendering Infrastructure

Package `Sia.Rendering`, namespace `Sia.Engine.Rendering`, targets
`net11.0` and `net11.0-browser`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Rendering).

| API / area | Responsibility |
| --- | --- |
| `RenderWorld`, `RenderView`, `RenderViewKey` | Extracted ECS state, keyed views and frame/persistent resources |
| `RenderFeaturePipelineBuilder<TContext>` | Explicit feature registration and dependency planning |
| `RenderFeaturePipeline<TContext>` | Extraction, preparation, queueing and graph contribution |
| `GpuFrame`, `RenderFrameContext` | Explicit device/queue and frame input |
| `MeshGpuStore`, `PipelineCache` | Rendering-side geometry and pipeline resources |
| `WgslSourceRecord`, `ShaderAsset` | Typed shader source assets |
| Environment, Lighting | Environment/IBL and diffuse-probe data, baking and GPU consumers |
| Streaming | Bounded scheduling, GPU page arenas and queue completion |

The scene world, asset world and render world have distinct lifetimes.
`RenderWorld.Entities` holds extracted ECS state. `BeginFrame()` increments
`FrameIndex` and clears view frame state; it does not acquire a surface or submit
commands. Removing a view disposes its owned persistent resources.

Disposing RenderWorld disposes view-owned persistent resources, world-owned
resources and its entity world. Borrowed resources remain the caller's concern;
do not infer ownership from a copied native handle.

Follow [Frames and Features](Frames-and-Features.md) for ordering. Graph
declarations/lowering are supplied by Sia.Graphics/Sia.WebGPU; rendering features
use those mechanisms without moving application workflows into AssetLibrary.
