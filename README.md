# terra-engine

A Rust + Vulkan engine for real-time procedural terrain generation and simulation.

> Early work in progress. Built as a learning project, one milestone at a time.

## Current milestone

- Render a triangle, a square and a grid of triangles in 3D
- Fly around with mouse and keyboard or a gamepad

## Stack

Rust (stable) · Vulkan 1.3 via ash · Slang shaders · winit · glam · gpu-allocator · gilrs

## Requirements

- Windows 10 or 11
- Rust stable (MSVC toolchain)
- Vulkan SDK (includes slangc and the validation layers)
- A GPU with Vulkan 1.3 support

## Build and run

~~~powershell
cargo run -p engine
~~~
