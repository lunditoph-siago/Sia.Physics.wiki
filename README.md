# Sia.Physics Reference

Runtime target: `net11.0`. The runtime uses Sia.NET for ECS storage and system
scheduling, and Sia.Math for vectors, transforms, bounds, and SIMD geometry
operations.

## Projects

| Project | Scope |
|---|---|
| `Sia.Physics` | Rigid bodies, convex collision, constraints, particles, spatial queries |
| `Sia.Physics.Tests` | Functional, integration, allocation, and regression tests |
| `Sia.Physics.Benchmarks` | Rigid, particle, BVH, sweep, and linear-query comparisons |
| `Sia.Physics.WebGPU.Example` | Interactive six-region physics exhibition and headless verifier |

## Minimal Setup

```xml
<PropertyGroup>
  <TargetFramework>net11.0</TargetFramework>
</PropertyGroup>

<ItemGroup>
  <ProjectReference Include="..\Sia.Physics\Sia.Physics.csproj" />
</ItemGroup>
```

```csharp
using Sia;
using Sia.Math;
using Sia.Physics;

using var world = new World();
var shapes = world.GetPhysicsShapes();
var sphere = shapes.Add(new SphereShape(0.5f));

world.CreateStaticBody(
    RigidTransform.Translate(new float3(0f, -0.5f, 0f)),
    shapes.Add(new BoxShape(new float3(8f, 0.5f, 8f))));
world.CreateDynamicBody(
    RigidTransform.Translate(new float3(0f, 4f, 0f)),
    sphere,
    density: 1f);

using var stage = PhysicsPipeline.Default.CreateStage(world);
stage.Tick();
```

The default pipeline advances one `PhysicsConfiguration.FixedDeltaTime` per
tick. It does not consume wall-clock delta time or run an accumulator.

## Reference Index

| Area | Reference |
|---|---|
| Module index | [Sia.Physics](Sia.Physics/README.md) |
| First simulation | [Quickstart](Sia.Physics/Quickstart.md) |
| ECS integration and packed frames | [ECS and Frame Model](Sia.Physics/ECS-and-Frame-Model.md) |
| Shapes, bodies, materials, and filters | [Shapes and Bodies](Sia.Physics/Shapes-and-Bodies.md) |
| Rigid-body system order | [Rigid Pipeline](Sia.Physics/Rigid-Pipeline.md) |
| Broadphase, narrowphase, CCD, and constraints | [Collision and Solvers](Sia.Physics/Collision-and-Solvers.md) |
| BVH raycasts and sweep overlaps | [Spatial Queries](Sia.Physics/Spatial-Queries.md) |
| XPBD particles and spatial hashing | [Particles](Sia.Physics/Particles.md) |
| Native storage, cache behavior, and benchmarks | [Memory and Performance](Sia.Physics/Memory-and-Performance.md) |
| Interactive demonstration | [WebGPU Example](Sia.Physics/WebGPU-Example.md) |
| Build and test entry points | [Validation](Sia.Physics/Validation.md) |
