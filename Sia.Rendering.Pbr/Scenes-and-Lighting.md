# PBR Scenes and Lighting

## Scene metadata and acquired inputs

`PbrSceneData` describes shared Mesh bindings, material-slot references and
stable instances. `PbrMaterialData` describes parameters and typed texture IDs;
`PbrTextureData` owns separately encoded mip data. Their records use AssetLibrary.

`PbrSceneComposition.ResolveRaster` and `ResolveVirtual` receive caller lookup
functions for already acquired inventories, products, materials and textures.
Mixed composition chooses representations explicitly. Composition validates
identity/build keys, material slots and expansion bounds, reuses shared geometry
and returns transient consumer input. It does not load/cook products, acquire
records or mutate their dependency graph.

Keep the corresponding acquired records/ownership roots alive while the
composed views are used. Instance transforms and stable IDs are separate from
immutable authored geometry. Share physical geometry among instances instead
of expanding source vertices per object.

## Independent tracing

`ResolveBvh` composes acquired Mesh-local BVHs into `PbrBvhScene`.
`PbrBvhTrace.Build` creates instance acceleration without building Mesh geometry.
Query results preserve stable instance/source-triangle identity and report
whether bounded traversal completed. Pose/refit operations create updated
transient tracing state; they do not rewrite source assets.

Supplying Raster or Virtual does not implicitly supply BVH. Dynamic GI and
reflections require their explicit tracing input. CPU geometry/instance packing
and GPU upload are separate steps; paired buffers must describe the same ordered
geometry and instance revision.

## Lighting and reflections

Environment/IBL, diffuse probes, frozen surface lightmaps and reflection captures
are separate typed inputs. PBR owns concrete lighting codecs/builders and
rendering consumers; the application's offline commands choose baking sources
and publish results. Runtime settings accept prepared values and budgets.

Static lighting identity must match the geometry/material/instance inputs for
which it was baked. Moving instances must use the supported live-instance path;
they must not silently inherit unrelated static lighting. Dynamic signed GI is
composed with frozen surface lighting rather than replacing authored source data.

Reflections combine explicit tracing/environment/capture inputs and optional
history. Read `PbrReflectionSettings` limits before enabling custom work budgets.
Missing/mismatching sources and budget failures are explicit errors; a compiled
shader alone does not prove correct lighting or queue-safe resource lifetime.

[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Rendering.Pbr/Assets).
