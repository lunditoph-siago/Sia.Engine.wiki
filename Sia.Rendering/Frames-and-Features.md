# Frames and Features

## Registration

Add `IRenderFeature` instances to `RenderFeaturePipelineBuilder<TContext>`.
Each feature has a nonempty unique `RenderFeatureKey`; `runsAfter` and
`runsBefore` declare dependencies. `Build()` uses stable insertion order among
otherwise ready features. Duplicate keys, missing dependency targets,
self-dependencies and cycles throw. The built pipeline holds a fixed ordered
feature snapshot; later builder changes do not update it.

Features implement extraction, preparation, queueing and/or graph contribution
interfaces. The pipeline does not create or dispose feature instances.

## Per-frame sequence

1. Update the scene and acquire presentation/frame resources at the use site.
2. Call `renderWorld.BeginFrame()` once.
3. Build one `RenderFeatureContext<TContext>` for each view in that render world.
4. Call `pipeline.RunFrame(renderWorld, contexts)`.
5. Contribute passes with `BuildRenderGraph`, compile/execute the graph, submit
   and present through the application's graphics integration.
6. Retire GPU resources only after the relevant queue completion.

`RunFrame` validates the entire context batch before extraction: each context
must refer to the supplied live render world and one of its exact registered
view objects; a view may appear only once. It extracts every view in order,
then calls each preparation feature's `PrepareFrame(world, contexts)` once,
then queues every view. A rejected batch has no feature side effects.

It does not call BeginFrame, build the graph, submit, present or await GPU
completion. Feature exceptions propagate; this is not rollback of prior feature
work. The separate `Extract`, `Prepare` and `Queue` methods remain low-level
entry points; substituting a per-view loop may skip shared batch preparation.

Keep view identity stable and publish updates before consumers encode passes.
Dispose feature-owned GPU state before its device/queue owners, following the
feature's streaming shutdown and retirement protocol.

[Source](https://github.com/lunditoph-siago/Sia.Engine/blob/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Rendering/Features/RenderFeaturePipeline.cs).
