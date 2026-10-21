# User Interface

Package and namespace `Sia.UI`, targets `net11.0` and `net11.0-browser`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.UI).
UI belongs to Sia.Engine; text primitives and generic graphics capabilities
remain in Sia.Graphics.

| Area | Main APIs |
| --- | --- |
| Layout | `Node`, `ComputedNode`, `Val`, `Size`, `UiRect`, `UiLayoutSystem` |
| Hierarchy/order | `UiNodeIdentity`, `UiHierarchySystem`, `UiStackSystem`, `ZIndex` |
| Interaction/widgets | Hit testing, controls and their system-chain extensions |
| Presentation | Background/border colors, text and font tokens |
| Reactive construction | `ReactiveUiNode.Create`, `AddReactiveUi` |
| GPU rendering | `UiPipeline`, `UiRenderer`, `ReactiveUi`, render-graph hooks |
| Assets | `UiFontData`, `UiFontRecord`, shader source integration |
| Styles | `IStaticStyle`, `StyleBinding`, `StaticStyleReactor` |

## Call order

Create a UI world with AssetLibrary and valid device/queue entities. Build
`UiPipeline.Create(world, deviceEntity, queueEntity, format)` and `UiRenderer`.
Device/queue entities must expose the corresponding WebGPU handles. Copying a
handle does not retain it; a world that borrows another owner's device/queue
must use an explicit non-owning release callback.

Create a stage with `SystemChain.Empty.AddReactiveUi().CreateStage(world)`.
Mount keyed UI terms, flush reconciliation and tick the stage before preparing
the frame. `AddReactiveUi` adds hierarchy, layout and stacking; interactive
controls require their own interaction/control systems and input updates.

`renderer.PrepareFrame(world, viewport)` updates caches, projection, vertex
inputs and atlases, returning paint-order primitive count. Then call
`renderer.Encode(pass, count)` inside a compatible render pass. It draws six
vertices per primitive instance when the count is nonzero.

Alternatively mount `UiRenderPassProps` with `world.MountRenderPass(props)`
to register graph integration. Flush before graph execution and keep registry,
renderer and output keys alive throughout registration.

## Capabilities and ownership

UiPipeline resolves a device target profile and a supported vertex-data mode;
do not assume one storage-buffer ABI on every device. Pipeline/atlas resources
are ECS owned. Stop submission before disposing their world; dispose stages and
mount registrations deterministically. UiRenderer itself is not the device owner.

Fonts use typed records acquired through the original AssetLibrary. Preserve
font identity across updates; repeatedly reconstructing fonts defeats shaping
and atlas reuse. Low-level shaping is provided by `Sia.Graphics.Text`; do not
infer full complex-script shaping from fallback glyph coverage alone.

See [Reactive UI](Reactive-UI.md) and [Static style generation](../Sia.UI.CodeGenerators/README.md).
