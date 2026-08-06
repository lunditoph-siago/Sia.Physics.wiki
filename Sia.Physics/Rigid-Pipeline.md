# Rigid Pipeline

## Configuration

`PhysicsConfiguration` is a world addon shared by rigid and particle stages.

| Property | Default | Validation |
|---|---:|---|
| `FixedDeltaTime` | `1 / 60` seconds | Positive and finite |
| `SolverIterations` | `8` | At least one |
| `Gravity` | `(0, -9.81, 0)` | No explicit validation |

One stage tick advances exactly one fixed step. Applications that render at a
variable rate must own the accumulator, cap catch-up steps, and call
`SystemStage.Tick()` for each fixed step. The WebGPU example uses this model.

## Default Order

`PhysicsPipeline.Default` constructs:

| Order | System | Responsibility |
|---:|---|---|
| 1 | `IntegratePhysicsSystem` | Gravity, damping, position, and rotation integration |
| 2 | `BuildPhysicsFrameSystem` | Gather ECS bodies and current AABBs |
| 3 | `ApplyContinuousBoundsSystem` | Replace marked-body AABBs with swept bounds |
| 4 | `BuildPhysicsQueryIndexSystem` | Refit/rebuild BVH and update sweep orders |
| 5 | `BuildDistanceJointsSystem` | Resolve joint `EntityId` endpoints to body indices |
| 6 | `BroadphaseSystem` | Emit filtered overlapping `BodyPair` candidates |
| 7 | `NarrowphaseSystem` | Generate one contact manifold per colliding pair |
| 8 | `DispatchContactsSystem` | Send per-body contact events |
| 9 | `SolveContactsSystem` | Build and iterate contact impulses |
| 10 | `SolveDistanceJointsSystem` | Iterate compliant distance impulses |
| 11 | `ExportPhysicsFrameSystem` | Copy poses and velocities back to ECS components |

The chain order is intentionally visible and composable. Individual systems
also carry generated dependency attributes for planner use. A custom chain may
insert game systems between phases, but it must preserve data dependencies.

## Integration

`IntegratePhysicsSystem` matches:

```text
RigidTransform
PhysicsVelocity
PhysicsBody
PhysicsDamping
PhysicsGravityScale
PhysicsPreviousPose
```

Only `BodyMotionType.Dynamic` is changed. For a step `dt` it:

1. stores the current transform in `PhysicsPreviousPose`;
2. adds `Gravity * GravityScale * dt` to linear velocity;
3. applies exponential linear and angular damping;
4. advances translation by linear velocity;
5. integrates a world-space axis-angle delta from angular velocity and
   normalizes the quaternion.

The damping factors are `exp(-damping * dt)`, making them stable across fixed
step choices compared with a linear subtraction. Angular speeds at or below
`1e-8` skip rotation construction.

The integrator is a `ParallelSystemBase` and may process independent ECS
slices through the configured Sia.NET runner. It does not perform collision
detection or structural ECS mutation.

## Packed Simulation Phase

After integration, the frame gather creates dense body state. Collision,
constraints, and spatial queries all reference the dense body index. This
keeps narrowphase and solving independent from ECS archetype layout and avoids
repeated component offset resolution in their inner loops.

The pipeline does not write intermediate collision corrections directly to ECS
components. Continuous contact may clamp a packed `BodyState.Pose`, and impulse
solvers update packed velocities. Export publishes the final packed values once.

## Contact Notification Point

Contact events are dispatched after narrowphase but before impulses. Event data
therefore describes the generated manifold, not a post-solve impulse or final
separation. There is no persistent contact cache and no begin/stay/end
classification: a currently detected contact produces events on every tick.

## Export

Every packed body writes its `Pose` to the entity's `RigidTransform`.
`PhysicsVelocity` is updated only when present. The writes use direct component
references and do not generate component-set events.

An entity must remain valid and retain the gathered components for the duration
of the stage tick. Defer entity destruction and component removal until the
stage completes.

## Custom Pipelines

For collision-only or query-only workflows, build a smaller chain:

```csharp
using var queryStage = SystemChain.Empty
    .Add<BuildPhysicsFrameSystem>()
    .Add<ApplyContinuousBoundsSystem>()
    .Add<BuildPhysicsQueryIndexSystem>()
    .CreateStage(world);
```

This chain does not integrate or solve. It snapshots current ECS transforms and
prepares indexed queries. Omit `ApplyContinuousBoundsSystem` when swept bounds
are not required.

See [ECS and Frame Model](ECS-and-Frame-Model.md),
[Collision and Solvers](Collision-and-Solvers.md), and
[Spatial Queries](Spatial-Queries.md).
