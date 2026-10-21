# Static Style Generator

Package `Sia.UI.CodeGenerators`, target `netstandard2.0`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/blob/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.UI.CodeGenerators/StaticStyleGenerator.cs).

`[StaticStyle<TState,TTheme,TInteraction,TPresentation>]` annotates a top-level,
non-generic partial struct or record struct. All four contract arguments are
value types. The generator implements
`IStaticStyle<TState,TTheme,TInteraction,TPresentation>` and adds a typed `Bind`
helper and nested `Reactor` deriving from the matching `StaticStyleReactor`.

Supply the contract's static `Resolve(scoped in state, scoped in theme,
scoped in interaction)` method returning presentation. `Bind` accepts state,
the theme entity and an optional `StyleLayer`. Theme identity/lifetime and
reactor registration remain explicit application responsibilities.

Invalid target shape reports `SIAUISTYLE001`. An incompatible/missing Resolve
method fails the generated interface contract. Use an analyzer project reference
with `ReferenceOutputAssembly="false"`; inspect diagnostics/generated output
and fix annotated source, never generated files.

This generator creates reusable style mechanics. It does not create a theme
world, input system, widget hierarchy or GPU pipeline.
