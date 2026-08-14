# Validation

`Sia.Physics.slnx` contains the core library, unit tests, benchmarks, and the
WebGPU exhibition example. All projects target `net11.0`; the repository pins
the workspace preview SDK in `global.json` and disables roll-forward.

## Standard validation

Run from `Sia.Physics/`:

```powershell
../.dotnet/dotnet.exe build Sia.Physics.slnx -c Release
../.dotnet/dotnet.exe test Sia.Physics.Tests/Sia.Physics.Tests.csproj -c Release
../.dotnet/dotnet.exe run --project Sia.Physics.WebGPU.Example/Sia.Physics.WebGPU.Example.csproj -c Release -- --headless
```

For a machine with a working window and WebGPU stack, also run:

```powershell
../.dotnet/dotnet.exe run --project Sia.Physics.WebGPU.Example/Sia.Physics.WebGPU.Example.csproj -c Release -- --smoke
```

The .NET 11 preview SDK may emit `NETSDK1057`; that message identifies preview
tooling and does not by itself indicate a failed build.

## Test responsibilities

The current suite contains 26 xUnit test cases across these areas:

| Test file | Responsibility |
| --- | --- |
| `EcsIntegrationTests.cs` | World helpers, frame gathering, export, and pipeline behavior. |
| `BroadphaseTests.cs` | Sweep candidate generation and filtering. |
| `NarrowphaseTests.cs` | Contact generation and primitive/GJK paths. |
| `ConvexHullTests.cs` | Hull validation, support mapping, and hull collision. |
| `ContinuousCollisionTests.cs` | Swept sphere contact and unsupported-path behavior. |
| `ContactSolverTests.cs` | Sequential impulse response and friction/restitution behavior. |
| `DistanceJointTests.cs` | Rigid distance constraint construction and solving. |
| `PhysicsContactEventTests.cs` | ECS dispatcher contact payloads. |
| `PhysicsRayTests.cs` | Ray validation and normalization. |
| `PhysicsQueryTests.cs` | Raycast, overlap, filtering, and collectors. |
| `PhysicsQueryIndexTests.cs` | BVH refit/rebuild behavior and sweep ordering. |
| `ParticleIntegrationTests.cs` | Particle integration and export. |
| `XpbdParticleTests.cs` | XPBD distance and particle collision projection. |
| `NativeBufferTests.cs` | Aligned buffer lifetime and bounds. |
| `NativeListTests.cs` | Growth, reuse, range addition, and swap removal. |
| `PipelineAllocationTests.cs` | Stable pipeline allocation regressions. |

Behavioral changes should add or update the narrowest corresponding regression
test. Benchmarks are evidence for performance decisions and never substitute
for functional coverage.

## Example validation layers

The headless exhibition verifier is broader than a unit test and narrower than
a graphical smoke test:

```text
unit tests
    -> headless integrated scene
        -> hidden WebGPU smoke run
            -> interactive visual inspection
```

Use the headless path in environments without a display. Use `--smoke` after
changes to native packages, surface creation, shaders, GPU resources, or render
submission. Run the interactive example after scene, camera, input, debug-mesh,
or visual behavior changes.

## Benchmark validation

```powershell
../.dotnet/dotnet.exe run --project Sia.Physics.Benchmarks/Sia.Physics.Benchmarks.csproj -c Release
```

Record multiple process runs and compare medians under the same SDK, build
configuration, hardware power state, and scene. The benchmark prints pipeline
time, managed bytes per step, BVH rebuild count, indexed and linear query time,
and bytes per query.

## Last recorded baseline

At the point documented by this wiki:

- the Release solution build completed successfully;
- all 26 unit tests passed;
- the headless exhibition completed all 120 simulation steps, selected and
  rebuilt all six regions by raycast, and produced valid triangle-list data;
- the query benchmark reported zero managed bytes per query.

These statements describe a development snapshot. Re-run the commands after
changing source, dependencies, the pinned SDK, or native WebGPU packages.

## Change-specific checks

| Change area | Minimum additional validation |
| --- | --- |
| Shapes or narrowphase | Relevant shape/contact tests plus the full unit suite. |
| Frame packing or ECS helpers | ECS integration, allocation tests, then the full suite. |
| BVH or sweep | Query-index and query tests plus Release benchmarks. |
| Native containers | Native container and allocation tests. |
| Particles | Particle integration and XPBD tests plus the headless exhibition. |
| WebGPU or window interop | Full solution build, headless verifier, and `--smoke`. |
| Shader or debug mesh | `--smoke` and interactive visual inspection. |
