# Physically Based Rendering

Package `Sia.Rendering.Pbr`, namespace `Sia.Engine.Rendering.Pbr`, targets
`net11.0` and `net11.0-browser`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Rendering.Pbr).

`PbrRenderer` consumes explicitly composed Raster, Virtual or Mixed scene inputs,
owns rendering resources and participates in frame preparation/graph construction.
Use [scene and lighting composition](Scenes-and-Lighting.md) before construction.
Textures, materials, geometry, BVH, lightmaps and environment remain separately
identified data with independent budgets and lifetimes.

## Quality presets

`PbrRendererSettings.ForQuality(RenderQuality)` currently returns:

| Preset | Opaque path | Pixel / shadow error | Shadow resolution | Additional defaults |
| --- | --- | --- | --- | --- |
| Low | `ForwardPlus` | 1 / 1 | 256 | 256 MiB geometry |
| Medium | `Visibility` | .25 / .25 | 512 | No dynamic GI by default |
| High | `Visibility` | 0 / 0 | 1024 | Dynamic scene GI, reflections, 1280 MiB view budget |

These are settings factory values; streaming can resolve effective policies at
runtime. They are not image-quality or performance guarantees. The application
selects Raster for Low and mixed inputs for other tiers; the settings factory
does not load those representations.

`Resolve(capabilities)` rejects inadequate minimum buffers/textures and clamps
shadow resolution to the device limit. It does not make every arbitrary custom
budget/input compatible. Validate device capabilities and renderer errors.

`FrameStatistics`, streaming statistics and optional timing expose different
measurements. Submitted triangles, allocated bytes, asynchronous feedback and
GPU timings are not interchangeable with displayed FPS or visual correctness.

Use the [shared frame sequence](../Sia.Rendering/Frames-and-Features.md). Stop
streaming and complete required GPU work before renderer disposal and before
releasing its borrowed assets. Native and browser execution need separate checks.

The direct Raster constructor defaults to Low and requires `ForwardPlus`.
Streaming input uses `PbrSceneStream`. Live reflections require the Visibility
path plus dynamic scene GI and its explicit local-BVH transport input; enabling
an incompatible settings combination throws during renderer construction.
