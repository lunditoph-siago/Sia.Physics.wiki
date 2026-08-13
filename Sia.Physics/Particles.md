# Particle simulation

The particle subsystem is an ECS-facing extended position-based dynamics
(XPBD) pipeline. ECS components hold persistent application state while a
packed `ParticleFrame` and native constraint arrays provide the hot-loop
representation.

## Source map

| Responsibility | Main source files |
| --- | --- |
| Particle components | `Particles/PhysicsParticle.cs`, `Particles/ParticlePosition.cs`, `Particles/ParticleVelocity.cs` |
| Optional modifiers | `Particles/ParticleDamping.cs`, `Particles/ParticleGravityScale.cs` |
| Distance constraint | `Particles/ParticleDistanceConstraint.cs`, `Particles/XpbdDistanceSolver.cs` |
| Packed state | `Addons/ParticleFrame.cs`, `Particles/ParticleState.cs` |
| Spatial hash and collisions | `Addons/ParticleSpatialHash.cs`, `Particles/ParticleCollisionSolver.cs` |
| Systems and pipeline | `Systems/*Particle*.cs`, `Systems/ParticlePipeline.cs` |

## Components

`PhysicsParticle` stores radius and inverse mass. Inverse mass zero pins a
particle. `ParticlePosition` and `ParticleVelocity` store the persistent ECS
state. `ParticleDamping` and `ParticleGravityScale` override the corresponding
defaults when present.

`ParticleDistanceConstraint` is a separate ECS entity that references two
particle entities by `EntityId` and stores rest length and compliance. Both
endpoints must be present in the current packed frame for the constraint to be
built.

## Default pipeline

`ParticlePipeline.Default` executes six systems:

1. `IntegrateParticlesSystem`
2. `BuildParticleFrameSystem`
3. `BuildParticleConstraintsSystem`
4. `SolveParticlesSystem`
5. `SolveParticleCollisionsSystem`
6. `ExportParticleFrameSystem`

The particle pipeline reads the same `PhysicsConfiguration` addon as the rigid
pipeline. Both pipelines can be staged in one world and ticked with the same
fixed step, but they remain dynamically independent.

## Integration and frame packing

Integration applies configured gravity scaled per particle, damping, and
position advance to ECS components. Pinned particles retain their position and
zero velocity. Frame construction then gathers matching particles into dense
native `ParticleState` storage and records the parallel entity list.

Each packed state includes `PositionBeforeSolve`. It is the reference used to
convert constraint projection back into velocity during export. As with rigid
bodies, packed indices are frame-local and must not be cached across ticks.

Constraint construction resolves each `EntityId` by searching the current
entity list. This is simple and correct, but currently linear in particle count
per endpoint.

## XPBD distance constraints

For each constraint, the solver computes the distance error and distributes a
position correction by endpoint inverse mass. Compliance is converted to the
XPBD step parameter:

```text
alpha = compliance / fixedDeltaTime^2
```

The accumulated Lagrange multiplier is stored in the packed constraint state
and updated through the configured position iterations within the tick. It is
not persisted across frames, so this is intra-tick XPBD accumulation rather
than cross-frame warm starting.

## Spatial hash collisions

Particle collision solving builds one hash entry per particle after distance
constraints. The cell size is twice the largest particle radius, with the
largest radius initialized to `0.5`; consequently the minimum cell size is
`1.0`. Entries are sorted by a 64-bit hash key.

Each particle searches its own cell and all 26 neighbors. Binary search finds
the entry range for each key, and `secondIndex > firstIndex` prevents duplicate
pair resolution. The exact center distance and combined radii reject false
candidates before inverse-mass-weighted position projection.

The entry stores the hash and particle index, not the original integer cell.
Different cells with the same hash can therefore add harmless extra distance
checks. They cannot directly create a false contact because the final sphere
distance test remains authoritative.

The spatial hash is rebuilt once per tick. Collisions are projected once after
the distance-constraint iterations; the two classes of constraints are not
iterated together.

## Export semantics

Export writes the solved position back to `ParticlePosition` and applies the
projection velocity correction:

```text
velocity += (solvedPosition - positionBeforeSolve) / fixedDeltaTime
```

The `+=` is significant: the velocity already contains the result of force,
damping, and integration work performed before frame construction.

## Minimal setup

```csharp
using var world = new World();
world.ConfigurePhysics(new PhysicsConfiguration {
    FixedDeltaTime = 1f / 60f,
    Gravity = new float3(0f, -9.81f, 0f),
    PositionIterations = 8
});

var first = world.CreateParticle(new float3(-1f, 2f, 0f), 0.2f, inverseMass: 1f);
var second = world.CreateParticle(new float3(1f, 2f, 0f), 0.2f, inverseMass: 1f);
world.CreateParticleDistanceConstraint(first, second, restLength: 1f, compliance: 0f);

using var stage = ParticlePipeline.Default.CreateStage(world);
stage.Tick();
```

## Current boundaries

- Particle collisions are sphere-sphere projections with no restitution or
  friction model.
- Particles do not collide with rigid bodies or rigid colliders.
- Distance constraints are the only particle constraint type.
- The spatial hash performs a full entry sort every tick.
- Constraint endpoint lookup is linear; there is no persistent entity-to-frame
  index map.
- Constraint multipliers and contact pairs are not cached across frames.
