# WebGPU exhibition example

`Sia.Physics.WebGPU.Example` renders one walkable exhibition containing all
major rigid, particle, query, and reset behaviors. The example is a public-API
consumer: simulation implementations remain in `Sia.Physics`.

## Run modes

Run commands from the `Sia.Physics/` repository with the workspace-local .NET
11 SDK:

```powershell
../.dotnet/dotnet.exe run --project Sia.Physics.WebGPU.Example/Sia.Physics.WebGPU.Example.csproj -c Release
```

Two validation modes are also available:

```powershell
# CPU-only scene and reset verification
../.dotnet/dotnet.exe run --project Sia.Physics.WebGPU.Example/Sia.Physics.WebGPU.Example.csproj -c Release -- --headless

# Hidden three-frame window and WebGPU smoke run
../.dotnet/dotnet.exe run --project Sia.Physics.WebGPU.Example/Sia.Physics.WebGPU.Example.csproj -c Release -- --smoke
```

The interactive and smoke paths require GLFW, a WebGPU-native adapter, and a
supported surface backend. The example creates Win32, X11, or Wayland
surfaces and requests a high-performance adapter. The headless verifier does
not create a window or GPU device.

## Controls

| Input | Action |
| --- | --- |
| `W`, `A`, `S`, `D` | Move on the horizontal plane. |
| `Q`, `E` | Descend or ascend. |
| `Shift` | Sprint. |
| Right mouse drag or arrow keys | Look around. |
| Left click | Raycast from the camera and reset the selected region. |
| `R` | Reset all regions. |
| `Home` | Reset the camera. |
| `Space` | Pause or resume simulation. |
| `Escape` | Close the example. |

The title reports running state, body count, particle count, current contact
count, last reset region, and debug triangle count.

## Exhibition layout

The scene is one continuous world with six marked regions:

| Region | Center | Demonstrates |
| --- | --- | --- |
| Stack | `(-15, 0, -12)` | Contact stability and stacked dynamic boxes. |
| Shapes | `(0, 0, -12)` | Mixed spheres, boxes, and capsules. |
| Continuous | `(15, 0, -12)` | Fast sphere-sphere continuous collision. |
| Joints | `(-15, 0, 12)` | Distance-joint chains. |
| Particles | `(0, 0, 12)` | XPBD cloth-like links and particle collision. |
| Queries | `(15, 0, 12)` | Animated raycast visualization over indexed bodies. |

Rigid and particle stages share the same ECS world and
`PhysicsConfiguration`. A fixed step ticks the rigid stage first and the
particle stage second.

## Time stepping

Rendering uses a fixed-step accumulator at 60 Hz. Incoming frame delta is
clamped to 0.1 seconds. The example performs at most six fixed ticks per
rendered frame; if that limit is reached, it drops the remaining accumulator
to avoid a spiral of death after a long stall.

This policy belongs to the example, not the physics library. Applications may
choose a different accumulator policy while keeping `FixedDeltaTime` stable.

## Raycast reset

A left click creates a `PhysicsRay` from the camera and uses
`ClosestHitCollector`. Render bodies are mapped back to their
`ExhibitionRegion` by `EntityId`. On a hit, the scene:

1. destroys every tracked entity in that region;
2. removes its rendering and particle-link metadata;
3. recreates the region from its builder;
4. ticks both physics stages so the rebuilt packed frames and indices are
   immediately current.

The transient ray, hit point, and last reset name are rendered for feedback.
`R` performs the same lifecycle for all six regions and ticks once after all
rebuilds.

## Rendering path

`ExhibitionScene.BuildDebugMesh` regenerates a CPU triangle list each frame
from ECS transforms, packed contacts, particle positions, constraint links,
region guides, and query markers. This deliberately prioritizes an inspectable
example over a retained production renderer.

The WebGPU path uses:

- one interleaved debug-vertex stream and triangle-list pipeline;
- a vertex buffer starting at 64 KiB and growing by powers of two;
- an 80-byte camera uniform containing a `float4x4` and eye position;
- a `Depth24Plus` depth attachment;
- WebGPU's `[0, 1]` depth convention;
- surface acquire, one render pass, submission, and presentation per frame.

The camera matrices are built explicitly because the available math helper's
camera and projection conventions do not match this WebGPU view/depth setup.

## Headless verification

`--headless` constructs the complete scene and executes 120 fixed ticks. After
each tick it verifies finite rigid poses and particle positions. It then casts
a downward reset ray into each of the six region centers and verifies that the
expected region is selected and rebuilt.

Finally, it builds the complete debug mesh and requires a non-empty finite
triangle list whose vertex count is divisible by three. This covers ECS scene
construction, both physics pipelines, indexed ray selection, reset lifecycle,
and CPU rendering data without requiring a display server.

`--smoke` complements that test by creating a hidden window and running three
frames through adapter selection, surface creation, shader/pipeline setup,
upload, draw, submit, and presentation.

## Source map

| Responsibility | Main source files |
| --- | --- |
| Entry points and run modes | `Program.cs`, `ExhibitionVerifier.cs` |
| Window, WebGPU, camera, and input | `PhysicsDemoApp.cs`, `PhysicsDemoShaders.cs` |
| Scene lifecycle and reset | `ExhibitionScene.cs`, `ExhibitionRegion.cs` |
| Rigid regions | `ExhibitionScene.Rigid.cs` |
| Particle region | `ExhibitionScene.Particles.cs` |
| Debug geometry | `ExhibitionScene.Rendering.cs`, `DebugMeshBuilder.cs` |
