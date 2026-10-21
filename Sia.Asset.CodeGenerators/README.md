# Asset Code Generator

Package `Sia.Asset.CodeGenerators`, target `netstandard2.0`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Asset.CodeGenerators).

Reference this and `Sia.CodeGenerators` as analyzers using
`OutputItemType="Analyzer"` and `ReferenceOutputAssembly="false"` for project
references. Asset records use both attributes, as in production:

```csharp
using Sia;
using Sia.Asset;

namespace Example;

[SiaAsset]
[SiaTemplate("TextAsset")]
public partial record TextRecord : AssetRecord
{
    public required string Text { get; init; }
}
```

`[SiaTemplate]` supplies the component representation; `[SiaAsset]` adds the
asset contract and bundle creation. Generated code
connects the component, metadata and record through the original AssetLibrary.
It does not generate IO, content manifests or renderer workflows.

Register the concrete pair explicitly before acquisition (statement fragment
using the types above, after creating `world`):

```csharp
world.AcquireAddon<AssetLibrary>();
AssetLibrary.RegisterAsset<TextAsset, TextRecord>();
var record = new TextRecord { Text = "wiki" };
var entity = world.AcquireAsset(record);
```

`[SiaAsset]` does not perform this registration automatically. Omitting it
compiles but acquisition throws `ArgumentException` for an unregistered type.

Use a named namespace, partial declarations and partial containing types.
The asset generator needs a recognized template component name; merely adding
`[SiaAsset]` is insufficient. Inspect emitted diagnostics and generated source
when the contract is absent. Never edit generated `.g.cs` files.

`ILoadable<T>` is a separate domain contract. Implement it explicitly when a
record needs file/chunk preparation; generated registration does not decode data.
