# Cameras and Viewport

Package `Sia.Camera`, namespace `Sia.Engine.Camera`, target `net10.0`.
[Source](https://github.com/lunditoph-siago/Sia.Engine/tree/dd004c9f4113caed32ba78f15a2385bb46177f85/Sia.Camera).

`Camera` stores vertical FOV in radians and near/far distances. `Camera.Default`
uses PI/3, 0.1 and 1000. `CameraActive` marks cameras for `CameraSystem`, whose
matcher also requires `GlobalTransform` and `CameraMatrices`.

Set the world `Viewport` addon, propagate transforms, then tick `CameraSystem`.
It inverts the global matrix, creates a perspective projection and updates
view/projection/inverse matrices, position and frustum. It uses width/height
when height is positive, otherwise aspect 1.

Supply a finite invertible camera transform, a valid FOV and valid clipping
distances; this system is not a general camera-input validator. Multiple active
camera entities are updated independently. Selection and association with
render views are application responsibilities.

Use framebuffer dimensions consistently with presentation targets. Updating
`Viewport` does not itself resize GPU resources or submit a frame.
