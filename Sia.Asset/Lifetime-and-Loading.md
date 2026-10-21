# Asset Lifetime and Loading

## Acquisition and dependencies

Acquire `AssetLibrary` on the resource world first. The world extensions and
library methods deliberately have different defaults:

| Call | Default lifetime |
| --- | --- |
| `world.CreateAsset(record)` | `Automatic` |
| `world.AcquireAsset(record)` / ID overload without referrer | `Persistent` |
| World acquisition with a referrer | `Automatic` |
| `AssetLibrary.CreateEntity` / `AcquireEntity` | `Automatic` |

Reusing an asset does not implicitly replace its existing metadata/lifetime.
`Refer` and `Unrefer` maintain bidirectional sets in `AssetMetadata`; referrers
must themselves have metadata. Destroying an owner releases its dependencies.
Automatic dependencies with no remaining referrers are scheduled for destruction
after event dispatch, with liveness/reference conditions checked again.

`Automatic` does not mean that every unreferenced acquisition is immediately
destroyed. Keep an explicit ownership root for a use and destroy it when the use
ends; persistent assets require explicit lifecycle management. Unreferencing alone
does not invoke a global garbage collector. Cyclic references are not a
reference-counting collection algorithm.

## Preparation before acquisition

1. Select typed records and independent products at the use site.
2. Decode via `FileLoader.Load<T>(TypedPath<T>)`, embedded loading, or
   `ChunkLoader.LoadAsync(content, cache, ...)`.
3. Return to the resource world's owner context and explicitly acquire records.
4. Establish the use's reference relationships and compose consumer data.
5. Stop GPU consumers before releasing borrowed data or ownership roots.

`ILoadable<T>.Load(Stream, name)` borrows the stream during the call.
`FileLoader` disposes the file stream. `ChunkLoader` retrieves ordered chunks
into one temporary contiguous encoded buffer, then calls the synchronous domain
decoder. Its default encoded limit is 128 MiB. This is independent of decoded
geometry and GPU memory budgets; cancellation does not make a synchronous codec
preemptible. Prepared records are not automatically inserted into a world.

`AssetContent<TRecord>` validates identity, chunk count and consistent lengths
for repeated chunk IDs. The chunk cache coordinates bytes, not live asset
entities. Domain codecs validate their own sizes, versions and integrity.

## Failure and concurrency

World/addon lookup and mutation require serialized access on the owning context.
Background IO does not authorize background world acquisition. Missing records,
incompatible IDs, unregistered record types and disposed addons fail explicitly.
Multi-record preparation/acquisition is not an atomic scene transaction: the
application owns partial-failure cleanup and publication order.
