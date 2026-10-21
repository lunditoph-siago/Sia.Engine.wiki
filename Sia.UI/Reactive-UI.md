# Reactive UI

`ReactiveUiNode.Create(key, parentKey, siblingOrder, node, components[, reactions])`
returns a reactive entity term containing `Node` and `UiNodeIdentity` plus the
supplied HList. `UiHierarchySystem` resolves identities into UI hierarchy;
reactive term nesting alone is not a replacement for the parent key.

Keep keys unique/stable, parent keys resolvable and sibling ordering deliberate.
Use keyed `Reactive.ForEach` for dynamic children so identity survives reorder.
Keep an entity's HList shape stable across reconciliation.

Flush the reconciler before hierarchy/layout/stacking and before preparing a
render pass. Observable mutation must reach relevant trackers/listeners; direct
component reference writes are silent. A reducer update or event handler may
require another flush/layout before the next preparation.

Use hooks for state/resources with stable call order. Pure render callbacks
describe terms; put external subscriptions and cleanup in declared effects.
Keep callbacks and world mutation on the owning context. Unmount before
disposing resources borrowed by the term, or let world teardown own the mount.

`ReactiveUi.RenderPass` and `MountRenderPass` register GPU graph work; they do
not create input dispatch or submit the graph. `UiRenderPassProps` carries
registry, UI world, renderer, pass/output keys, viewport and load/cache policy.
The output must be declared/imported consistently with graph dependencies.

[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.UI/Reactive).
