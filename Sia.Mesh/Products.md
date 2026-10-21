# Independent Mesh Products

| Value / record | Use |
| --- | --- |
| `MeshSource` / `MeshSourceRecord` | Exact source vertices, triangles, sections and optional Bake UVs |
| `MeshRasterData` / `MeshRasterRecord` | Shared vertices with per-section conventional LOD index ranges |
| `MeshVirtualPagesData` / `MeshVirtualRecord` | Virtual geometry index and independent detail-page references |
| `MeshVirtualPageData` / `MeshVirtualPageRecord` | Independently encoded detail page |
| `MeshBvhData` / `MeshBvhRecord` | Mesh-local tracing acceleration |
| `MeshManifest` / `MeshManifestRecord` | Lightweight inventory of optional products and expected keys |

`MeshSource.Create(data, sections, bakeUvs)` snapshots public input and validates
finite attributes/bounds, indexed triangles, complete section partitioning and
one Bake UV per vertex when the channel is present. Its `ContentHash` describes
source geometry rather than scene transforms or GPU allocation.

`MeshRasterData.Build(source, settings, maximumBytes, cancellationToken)` builds
LODs independently by section. LOD0 preserves source topology; coarser levels
use the same vertex array, strictly decreasing index counts and nondecreasing
error. `GetLods(section)` and `GetIndices(section, lod)` validate their indices.
`Indices` exposes original topology; use the LOD accessor for additional ranges.
Settings affect `BuildKey`. Encoded size, CPU payload and GPU allocation are
different measurements.

`MeshManifest.Create` records source hash, bounds, counts, material slots and
selected product references. Source and each independently typed product use
distinct IDs. Reading the inventory does not acquire, pin or build payloads.
Choose products at the application use site and validate their expected keys.

Virtual pages support demand-driven bounded retrieval. Keep the index, page
identity and selected cut coherent; a missing detail page is not permission to
publish incomplete arbitrary geometry. BVH remains independent tracing input;
Raster/Virtual scene rendering does not implicitly build or load it.

Each domain value has bounded Load/Write logic in `Assets/*.Codec.cs`; records
implement the original `ILoadable` contract. Malformed data, unsupported versions,
excessive sizes and mismatching identities fail rather than silently recooking.
The application composes source import, build, encoding and final publication.

See [PBR scene composition](../Sia.Rendering.Pbr/Scenes-and-Lighting.md).
