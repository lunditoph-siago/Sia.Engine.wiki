# Sia.Asset

Namespace `Sia.Asset`, target `net10.0`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Asset).

| API | Responsibility |
| --- | --- |
| `AssetLibrary` | World addon mapping record objects and logical IDs to asset entities |
| `IAssetRecord`, `AssetRecord` | Authored/loadable record and optional name/tags |
| `IAsset<TAsset,TRecord>` | Generated or manual asset component/bundle contract |
| `AssetMetadata`, `AssetLife` | Type, record source, optional ID and reference relationships |
| `AssetId` | Nonempty Guid logical identity; `AssetId.New()` creates one |
| `AssetRefer<TRecord>` | Typed Record/Entity/Name/Matcher/Id lookup |
| `FileLoader`, `EmbeddedLoader`, `ILoadable` | Explicit synchronous record preparation |
| `AssetChunkCache`, `AssetContent<TRecord>`, `ChunkLoader` | Bounded byte retrieval and typed preparation |

Acquire the addon before using world asset extensions. Record types must be
registered explicitly with `AssetLibrary.RegisterAsset<TAsset,TRecord>()`.
The [generator](../Sia.Asset.CodeGenerators/README.md) supplies the asset component
contract; it does not register record types automatically.

`CreateAsset` constructs a new asset entity; `AcquireAsset` reuses an existing
record object's entry or an explicitly supplied logical ID. Record lookup uses
object identity rather than record value equality. ID acquisition validates
nonempty identity, exact concrete record type and recursive acquisition.

`AssetRefer<TRecord>.Find(world)` only looks up an already acquired compatible
asset and returns null on absence/type mismatch. Name lookup needs the name
aggregator addon; references are not an automatic asynchronous loader.

See [Lifetime and Loading](Lifetime-and-Loading.md) for defaults, sequencing and
thread ownership. Mesh/PBR/UI codecs belong to those domains; the core library
does not choose scene representations or orchestrate cooking/GPU publication.
