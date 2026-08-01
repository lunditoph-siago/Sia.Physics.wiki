# Sia.Physics

Namespace: `Sia.Physics`.

Sia.Physics is an ECS-native physics layer. Components remain in Sia.NET
archetype storage between ticks. Simulation systems gather matching entities
into packed native frames, operate on integer body or particle indices, and
export the resulting state back to the ECS.

## Runtime Layers

| Layer | Primary types |
|---|---|
| ECS components | `PhysicsBody`, `PhysicsCollider`, `PhysicsVelocity`, `PhysicsParticle` |
| Shared configuration | `PhysicsConfiguration` |
| Shape registry | `PhysicsShapes`, `ShapeHandle`, `ShapeBatch<T>` |
| Packed rigid frame | `PhysicsFrame`, `BodyState` |
| Spatial indexing | `PhysicsQueryIndex`, `SweepBroadphase` |
| Collision | GJK, EPA, primitive sphere contact, continuous sphere contact |
| Rigid solvers | Sequential impulses and compliant distance joints |
| Packed particle frame | `ParticleFrame`, `ParticleState` |
| Particle solvers | XPBD distance constraints and spatial-hash collision projection |
| Queries | `PhysicsQueries`, ray and overlap collectors |

## Ownership

- `World` owns addons acquired by systems or through
  `GetPhysicsShapes()`/`GetPhysicsConfiguration()`.
- `PhysicsShapes` owns every registered shape and convex-hull vertex buffer.
- `PhysicsFrame`, `PhysicsQueryIndex`, `SweepBroadphase`, `ParticleFrame`, and
  `ParticleSpatialHash` own reusable native buffers.
- A `SystemStage` owns initialized system lifetimes; dispose it before the
  world.
- `ShapeHandle` values are meaningful only for the `PhysicsShapes` instance
  that created them.
- Body and particle indices are frame-local. Never cache them across ticks or
  structural ECS changes; retain `Entity` or `EntityId` instead.

## Current Capability Boundary

- Rigid collision supports sphere, box, capsule, and convex-hull support maps.
- Raycasts support sphere, box, and capsule; convex-hull raycast returns no hit.
- Contact generation stores one point per body pair.
- Continuous collision detection is sphere-to-sphere only.
- Distance joints are the only rigid joint type.
- Particles support distance constraints and particle-particle collision, not
  rigid-body coupling.
- The runtime is single-world and CPU-oriented. Integration systems derive
  from `ParallelSystemBase`, while frame construction, broadphase,
  narrowphase, solving, and export are serialized systems.

See [Quickstart](Quickstart.md), [Rigid Pipeline](Rigid-Pipeline.md), and
[Particles](Particles.md).
