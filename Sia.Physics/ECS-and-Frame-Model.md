# ECS and Frame Model

## Source Files

| Path | Scope |
|---|---|
| `Sia.Physics/Addons/PhysicsFrame.cs` | Packed rigid-body working set |
| `Sia.Physics/Addons/ParticleFrame.cs` | Packed particle working set |
| `Sia.Physics/Systems/BuildPhysicsFrameSystem.cs` | Rigid ECS gather |
| `Sia.Physics/Systems/BuildParticleFrameSystem.cs` | Particle ECS gather |
| `Sia.Physics/Systems/ExportPhysicsFrameSystem.cs` | Rigid ECS export |
| `Sia.Physics/Systems/ExportParticleFrameSystem.cs` | Particle ECS export |
| `Sia.Physics/Queries/PhysicsQueryIndex.cs` | Frame-owned spatial index lifecycle |

## Two-Level Data Model

The ECS is the persistent source of truth between ticks. A simulation tick uses
two representations:

1. Sia.NET archetype storage owns components and entity lifetimes.
2. A frame gathers matching entities into contiguous working arrays.

The rigid gather matcher is:

```text
RigidTransform + PhysicsBody + PhysicsCollider
```

For each match, `BuildPhysicsFrameSystem` appends entries with the same index to:

- `PhysicsFrame.Entities`, a managed `List<Entity>` used for identity and export;
- `PhysicsFrame.Bodies`, a native `BodyState` array;
- `PhysicsFrame.Bounds`, a native `Aabb` array.

The body index is therefore a dense join key for bounds, state, pairs,
contacts, constraints, query hits, and the entity handle. Pair data stores two
ordered integer indices instead of references.

The particle gather uses the same pattern with `ParticleFrame.Entities` and a
native `ParticleState` array.

## Gather Semantics

`BodyState` copies:

| Field | Source |
|---|---|
| `Pose` | `RigidTransform` |
| `Velocity` | `PhysicsVelocity`, or zero when absent |
| `Body` | `PhysicsBody` |
| `Collider` | `PhysicsCollider` |
| `PreviousPose` | Current pose until continuous processing replaces it |
| `IsContinuous` | `false` until continuous processing marks it |

Static bodies may omit `PhysicsVelocity`. Export writes velocity only when the
entity has that component. All gathered entities receive their solved pose on
export.

`PhysicsFrame.BeginBuild()` clears logical counts but preserves native
capacities. It also invalidates `PhysicsQueryIndex`. The subsequent
`BuildPhysicsQueryIndexSystem` refits or rebuilds the retained hierarchy and
marks it current for the new packed frame.

## Frame-Owned Native Data

`PhysicsFrame` retains reusable native lists for:

- body states and AABBs;
- broadphase `BodyPair` values;
- `ContactManifold` values;
- contact solver constraints;
- distance-joint constraints;
- BVH bounds, node metadata, leaf body indices, and sweep orders through its
  `QueryIndex` property.

`Span<T>` properties expose only the current logical count. A span or `ref`
becomes unsafe to retain when the owning list grows, when another tick begins,
or when the world/stage is disposed.

## Entity Lookup

Distance-joint and continuous-collision systems translate `EntityId` to packed
indices through a linear scan of the current entity list. Missing endpoints are
skipped. This preserves correctness across ECS structural changes but means
large numbers of joints or continuous bodies currently add an `O(n)` lookup per
endpoint.

Do not store a body index in a component. Entity migration and swap-removal can
change query iteration order, and a rebuilt frame can assign another index to
the same entity.

## System Ownership and Ordering

Systems acquire addons from the world during `Initialize`. The stage then owns
the system lifetimes and uninitializes them in reverse order. Frame and spatial
addons dispose their native buffers from `OnUninitialize`.

Generated `[SiaSystem]`, `[SiaAfter<T>]`, and explicit `SystemChain` order both
express dependencies. When composing a custom rigid chain, preserve at least:

```text
BuildPhysicsFrame
  -> ApplyContinuousBounds
  -> BuildPhysicsQueryIndex
  -> Broadphase
  -> Narrowphase
  -> Solve
  -> ExportPhysicsFrame
```

`SweepBroadphase.Build` can build a missing/stale query index itself, so a
custom broadphase chain remains correct. Queries issued after only
`BuildPhysicsFrameSystem` use their linear fallback instead of a stale index.

## Mutation and Events

Simulation systems mutate packed state without dispatching ECS component
events. Export assigns `RigidTransform`, `PhysicsVelocity`, `ParticlePosition`,
and `ParticleVelocity` through direct component refs, which are silent under
Sia.NET semantics.

Contact notification is explicit: `DispatchContactsSystem` sends
`PhysicsContactEvent` through `World.Dispatcher` after narrowphase and before
the solvers. It sends one event to each body with opposite normals.

Do not structurally mutate the world from a contact listener while the stage is
iterating physics state. Queue the change for a serialized phase or the Sia.NET
world command queue.

See [Rigid Pipeline](Rigid-Pipeline.md), [Spatial Queries](Spatial-Queries.md),
and [Memory and Performance](Memory-and-Performance.md).
