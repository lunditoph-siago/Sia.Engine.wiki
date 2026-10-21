# Native and Browser Examples

[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Engine.Example).
The commands below run from the workspace root, with the normal `Sia.Engine`
source checkout and the workspace-local SDK installed.

## Native entry

```powershell
./.dotnet/dotnet.exe run --project Sia.Engine/Sia.Engine.Example/Sia.Engine.Example.csproj -c Release -- --pipeline unlit
```

The runtime parser accepts unique key/value pairs:

| Option | Values / meaning |
| --- | --- |
| `--pipeline` | `bunny` (default) or `unlit` |
| `--quality` | `low`, `medium`, `high`; Bunny defaults High |
| `--scene` | Explicit typed reference-scene path/URL |
| `--environment`, `--probes` | Optional independent lighting input |

Unlit rejects quality/scene/lighting options. Duplicate, unknown, missing-value
and invalid-choice options throw. The old Bistro/PBR free-camera route and
`--cook-stream` entry are removed. Current runtime scene preparation uses typed
reference scenes rather than aggregate scene archives.

## Content and offline preparation

Default Bunny needs prepackaged content. The build does not download models or
cook content implicitly. `ExampleContentDirectory` points to a directory with
`default-scenes.json`, a `Content` payload tree and notices. `ExampleContent.targets`
copies supplied content into build/publish Assets; without the property the
output is application-only.

Native `Program.Offline` dispatches `--cook-mesh`, `--pack-scene`, `--cook-content`,
`--package-example-content`, `--bake-reflection-capture`, `--bake-environment` and
`--bake-probes` with explicit input/output arguments. Inspect the corresponding
recipe reader before authoring input. These are Example workflows, not a public
AssetLibrary transaction API. Publish only completed output and clean partial
preparation at the use site.

## Browser

```powershell
./.dotnet/dotnet.exe publish Sia.Engine/Sia.Engine.Example/Sia.Engine.Example.Browser.csproj -c Release -m:1 -p:ExampleContentDirectory=C:/path/to/prepared-content
```

This project targets `net11.0-browser`, threads, SIMD, native WASM and AOT.
Use a suitable HTTP(S) host and cross-origin isolation for threads. The browser
entry supplies its selected default scene URL and keeps High/Medium/Low as Bunny
choices; asset acquisition and GPU operations run on their intended owner context.

Shutdown stops streaming and disposes graphics state on the graphics owner.
A successful managed compile does not prove final AOT startup, GPU validation,
content delivery, stop/restart or phone behavior. Validate those separately.

`Sia.UI.Example` is a separate native/browser UI application. It is not included
as an executable entry in the library solution; build its project explicitly.
