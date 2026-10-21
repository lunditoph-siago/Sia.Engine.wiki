# Transforms and Scene Graph

Package `Sia.Engine`, namespace `Sia.Engine`, target `net10.0`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Engine).

| API | Behavior |
| --- | --- |
| `Transform` | Observable local position, quaternion rotation and scale; `Identity` supplies unit scale |
| `GlobalTransform` | Derived world affine transform |
| `SceneGraph` | Tag for `Hierarchy<SceneGraph>` and `Node<SceneGraph>` |
| `TransformSystem` | Walks roots and propagates composed transforms to children |
| `Bounds`, `WorldBounds`, `WorldBoundsSystem` | Local bounds and derived world bounds |

`TransformSystem` matches entities with `Transform`, `GlobalTransform` and
`Node<SceneGraph>`. It acquires the tagged hierarchy on initialization. Build
that complete component set; adding `Transform` alone does not create a scene
node or computed transform. Descendants must have the transform components too.

Run transform propagation before world bounds and camera extraction. Local
generated views dispatch changes; direct writes are silent. Derived global
transforms are written directly by the system.

Validate parents and cycles at the application boundary. The transform walk
tracks visited entities but uses recursive descent; it is not an unbounded-depth
tree validator. Do not structurally mutate the graph while it is being traversed.
The application owns the world and stage, disposing stages before the world.

See [Camera](../Sia.Camera/README.md) and [Rendering](../Sia.Rendering/README.md).
