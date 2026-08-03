# Shapes and Bodies

## Shape Registry

`PhysicsShapes` is a world addon containing one native `ShapeBatch<T>` for each
shape type and one native convex-vertex buffer. Register a shape once and store
the returned `ShapeHandle` in any number of bodies.

```csharp
var shapes = world.GetPhysicsShapes();
var sphere = shapes.Add(new SphereShape(0.5f));
var box = shapes.Add(new BoxShape(new float3(1f, 0.5f, 2f)));
var capsule = shapes.Add(new CapsuleShape(radius: 0.25f, halfLength: 0.75f));
var hull = shapes.AddConvexHull(vertices);
```

`ShapeHandle` contains `ShapeType`, batch index, and generation. The current
registry is append-only: handles use generation `1`, and there is no public
shape removal/reuse operation. `ShapeHandle.Invalid` has index `-1` and
generation zero.

Passing a handle to the wrong world, wrong batch, or invalid index causes batch
lookup to throw `ArgumentException`.

## Shape Contracts

Primitive shapes implement `IConvexShape<TSelf>` with static operations for
bounds, mass, and local-space support points.

| Shape | Local convention | Bounds | Mass model | Raycast |
|---|---|---|---|---|
| `SphereShape` | Radius around origin | Center ± radius | Solid sphere | Yes |
| `BoxShape` | Positive half-extents | Rotated AABB via Sia.Math | Solid cuboid | Yes |
| `CapsuleShape` | Segment along local Y plus radius | Transformed local extents | Cylinder plus sphere | Yes |
| `ConvexHullShape` | Vertex slice in shared buffer | Transformed local AABB | Conservative local-box mass | No |

Sphere radius, capsule radius, and every box half-extent must be positive.
Capsule half-length may be zero. Sphere/capsule radius and hull vertices have
explicit finite checks. Box half-extents and capsule half-length do not
currently reject positive infinity. Convex-hull registration requires at least
four finite vertices.

The hull registry does not compute or validate hull topology. Support mapping
selects the extreme point from the supplied vertex set, so callers should
provide vertices representing the intended convex volume. Convex-hull mass is
currently conservative rather than an exact polyhedral integral.

## Mass Properties

`MassProperties` stores positive finite mass, a positive inertia diagonal, and
center of mass. It derives inverse mass and inverse inertia.

`CreateDynamicBody` computes mass from shape and density, then stores only the
inverse values required by solving. Density must lead to positive finite mass;
invalid values fail through `MassProperties` validation.

The current primitive shapes all use a local center of mass at zero. The
`CenterOfMass` value is exposed but rigid integration and contact solving use
`RigidTransform.Translation` directly and do not apply a non-zero center offset.

## Motion Types

| Type | Inverse mass/inertia | Integrated | Responds to impulses |
|---|---:|---|---|
| `Static` | Zero | No | No |
| `Kinematic` | Zero | No | No |
| `Dynamic` | Shape-derived | Yes | Yes |

Factories:

```csharp
PhysicsBody.Static(shape);
PhysicsBody.Kinematic(shape);
PhysicsBody.Dynamic(shape, massProperties);
```

The world extensions create static, dynamic, and continuous dynamic bodies.
There is no `CreateKinematicBody` helper. Construct a kinematic entity manually
when needed. `IntegratePhysicsSystem` skips it, so application systems must
update its pose. If it has `PhysicsVelocity`, that velocity participates in
relative contact velocity even though impulses do not modify it.

## Dynamic Body Components

`CreateDynamicBody` supplies defaults when optional values are omitted:

| Component | Default |
|---|---|
| `PhysicsVelocity` | Zero linear and angular velocity |
| `PhysicsCollider` | All categories, material friction `0.5` |
| `PhysicsDamping` | Linear `0.05`, angular `0.05` |
| `PhysicsGravityScale` | `1` |
| `PhysicsPreviousPose` | Creation pose |

`CreateContinuousBody` adds the `ContinuousCollision` marker. Continuous
processing currently affects sphere-to-sphere pairs only; see
[Collision and Solvers](Collision-and-Solvers.md#continuous-collision).

## Collision Filtering

`CollisionFilter` has `BelongsTo`, `CollidesWith`, and signed `Group` fields.
Two colliders pass when both category/mask directions overlap:

```text
(left.BelongsTo & right.CollidesWith) != 0
and
(right.BelongsTo & left.CollidesWith) != 0
```

When both groups are the same non-zero value, group policy overrides masks:

- positive group: always collide;
- negative group: never collide.

Broadphase suppresses static-static pairs before narrowphase.

## Materials

`PhysicsMaterial` rejects negative friction and restitution outside `[0, 1]`.
It does not currently reject non-finite coefficient values explicitly. Each
coefficient has a combine mode: `Average`, `Minimum`, `Maximum`, or `Multiply`.

For a pair, narrowphase chooses the numerically larger combine-mode enum from
the two materials, then applies that mode to both values of the coefficient.
With the current enum order, priority is:

```text
Multiply > Maximum > Minimum > Average
```

The resulting friction and restitution are stored in `ContactManifold` and
consumed by the sequential impulse constraint builder.

See [Collision and Solvers](Collision-and-Solvers.md) and
[Quickstart](Quickstart.md).
