# Mesh Geometry

Package `Sia.Mesh`, namespace `Sia.Engine.Mesh`, target `net10.0`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Mesh).

`MeshData` contains indexed geometry, bounds and an optional Bake UV channel.
`MeshVertex` carries rendering attributes. `ProceduralMesh`, `MeshletBuilder`,
`MeshSimplifier` and `MeshPatchBuilder` build CPU geometry; none owns a GPU queue
or decides an application's file publication workflow.

Use [independent products](Products.md) for authored content. `MeshSource` is
the canonical validated snapshot; Raster, Virtual and BVH are distinct products
with their own build keys, codecs and typed records.

`MeshRegistry` maps already acquired Raster assets to `MeshHandle`s:

- `Register(AssetRefer<MeshRasterRecord>)` reuses a handle for that asset entity.
- `RegisterRaster(AssetRefer<MeshManifestRecord>)` selects and validates the
  manifest's already acquired Raster product.
- `GetRaster(handle)` returns that product; `Get(handle)` copies its geometry.
- Releasing the asset invalidates its registry mapping. A handle does not pin
  the asset, load a file or acquire a missing product.

Acquire AssetLibrary and MeshRegistry in the resource world. Foreign-world
assets, absent products, mismatching build/source identities and stale handles
fail explicitly. Keep ownership roots alive for every consumer's duration.
