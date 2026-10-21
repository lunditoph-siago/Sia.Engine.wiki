# Sia.Engine Reference

This `dev` reference describes source `master` at
[`dd004c9`](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85),
reviewed 2026-10-22. It follows the package/topic structure of Sia.NET's Wiki.
Source availability does not imply a matching stable package release.

| Package | Targets | Reference |
| --- | --- | --- |
| `Sia.Engine` | `net10.0` | [Transforms and scene graph](Sia.Engine/README.md) |
| `Sia.Camera` | `net10.0` | [Cameras and viewport](Sia.Camera/README.md) |
| `Sia.Light` | `net10.0` | [Light components](Sia.Light/README.md) |
| `Sia.Asset` | `net10.0` | [Assets](Sia.Asset/README.md) |
| `Sia.Asset.CodeGenerators` | `netstandard2.0` | [Asset generator](Sia.Asset.CodeGenerators/README.md) |
| `Sia.Mesh` | `net10.0` | [Geometry and products](Sia.Mesh/README.md) |
| `Sia.Rendering` | `net11.0`, `net11.0-browser` | [Render world and frames](Sia.Rendering/README.md) |
| `Sia.Rendering.Pbr` | `net11.0`, `net11.0-browser` | [PBR](Sia.Rendering.Pbr/README.md) |
| `Sia.Rendering.Unlit` | `net11.0`, `net11.0-browser` | [Unlit](Sia.Rendering.Unlit/README.md) |
| `Sia.Rendering.Debug` | `net11.0`, `net11.0-browser` | [Debug geometry](Sia.Rendering.Debug/README.md) |
| `Sia.UI` | `net11.0`, `net11.0-browser` | [UI](Sia.UI/README.md) |
| `Sia.UI.CodeGenerators` | `netstandard2.0` | [Static styles](Sia.UI.CodeGenerators/README.md) |

## Start here

1. Use the [asset lifecycle](Sia.Asset/Lifetime-and-Loading.md) to prepare and
   acquire typed records in a resource world.
2. Choose independent [Mesh products](Sia.Mesh/Products.md) and compose
   [PBR scene inputs](Sia.Rendering.Pbr/Scenes-and-Lighting.md).
3. Register features and run the [frame sequence](Sia.Rendering/Frames-and-Features.md).
4. Follow [Examples](Examples.md) for native/browser entry points and content.

AssetLibrary owns generic identity, dependency and lifetime mechanisms. Domain
packages own data/builders/codecs; applications select and compose workflows.
Rendering owns GPU upload, publication and retirement. A typed asset reference
alone does not load a file, cook geometry or make GPU work complete.

See [Contributing](CONTRIBUTING.md) for source review and validation boundaries.
