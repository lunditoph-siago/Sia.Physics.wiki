# Collision and Solvers

## Broadphase

The rigid broadphase is sweep and prune over the `PhysicsQueryIndex` minimum
order. Before sorting, the index computes body-center variance on X, Y, and Z
and selects the largest-variance axis.

For stable body counts and the same axis, insertion sort updates both minimum
and maximum orders, exploiting frame-to-frame coherence. A count or axis change
uses an allocation-free heap sort. The maximum order serves overlap queries;
broadphase consumes the same minimum order instead of maintaining duplicate
endpoints.

For each body in minimum order, broadphase scans later bodies until the next
minimum exceeds the current maximum. It tests the remaining two axes and then
rejects:

- static-static pairs;
- pairs disallowed by `CollisionFilter`.

Each accepted pair stores sorted frame indices (`First < Second`). Pair order is
derived from the current packed frame and is not a persistent collision key.

Continuous bodies use the union of previous and current shape AABBs, so their
potential path enters broadphase even when endpoint AABBs do not overlap.

## Narrowphase

For each broadphase pair, narrowphase follows this sequence:

1. GJK intersection over world-transformed support points;
2. if separated, sphere continuous-contact attempt when either body is marked;
3. for an intersecting sphere-sphere pair, analytic primitive contact;
4. otherwise EPA penetration/contact reconstruction;
5. if EPA fails, support-point fallback along the center direction.

GJK starts from the center-to-center direction and performs at most 24 support
iterations. Its simplex contains up to four Minkowski support points, each
retaining the corresponding point on both original bodies.

EPA uses fixed stack storage:

| Limit | Value |
|---|---:|
| Vertices | 64 |
| Faces | 128 |
| Boundary edges | 192 |
| Convergence tolerance | `1e-4` |

On convergence, barycentric coordinates on the closest Minkowski face
reconstruct a midpoint between the two original support surfaces.

The resulting `ContactManifold` contains one point, one normal directed from
the first body toward the second, non-negative penetration, and combined
friction/restitution.

## Continuous Collision

Continuous support is currently limited to sphere-sphere translation.
`TimeOfImpact.TrySphereSphere` solves a quadratic for two swept sphere centers
and returns a fraction in `[0, 1]`. Existing initial overlap returns fraction
zero.

When a continuous hit is found, each participating dynamic body marked
`ContinuousCollision` has its packed translation clamped between previous and
current translation at the impact fraction. Rotation is not interpolated.
Contact penetration is zero.

Current limitations:

- box, capsule, and convex-hull CCD are not implemented;
- no conservative advancement for arbitrary convex pairs;
- only marked dynamic bodies are clamped;
- the swept AABB can add candidates that narrowphase later rejects.

## Contact Constraint Construction

`ConstraintBuilder` creates one velocity constraint per manifold. It computes:

- contact offsets from each body translation;
- relative point velocity including angular velocity;
- normal and one tangent direction;
- scalar effective mass along each direction;
- Baumgarte penetration bias;
- restitution bias for sufficiently fast closing velocity.

Constants in the current implementation:

| Quantity | Value |
|---|---:|
| Penetration bias factor | `0.2 / dt` |
| Penetration slop | `0.005` |
| Restitution closing threshold | normal velocity below `-1` |

World inverse inertia is applied by rotating an impulse into local body space,
multiplying by the stored inverse diagonal, and rotating back with Sia.Math
quaternion operations.

## Sequential Impulses

`SequentialImpulseSolver` iterates all contact constraints
`SolverIterations` times. Each iteration:

1. computes and accumulates a non-negative normal impulse;
2. applies equal and opposite linear/angular impulses to dynamic bodies;
3. recomputes relative velocity;
4. accumulates tangent impulse clamped by
   `friction * accumulatedNormalImpulse`.

Static and kinematic states contribute zero inverse inertia and are not changed
by impulses. Accumulators persist across iterations in one tick but not across
frames; constraint lists are rebuilt every tick, so cross-frame warm starting
is not implemented.

## Distance Joints

`DistanceJoint` references two body `EntityId` values, a rest length, local
anchors, and non-negative compliance. A joint entity is separate from both body
entities.

The solver rotates local anchors into world offsets, measures anchor
separation, and applies a scalar velocity impulse. Compliance contributes:

```text
softness = compliance / dt²
```

The positional error bias uses `0.2 / dt`. Joint impulse accumulation also
persists only for the iterations of the current tick. Missing/destroyed body
endpoints cause the joint to be skipped rather than throwing.

## Contact Events

`DispatchContactsSystem` sends:

```csharp
public readonly record struct PhysicsContactEvent(
    Entity Other,
    float3 Point,
    float3 Normal,
    float Penetration) : IEvent;
```

The first body receives the manifold normal; the second receives its negative.
Friction, restitution, and solved impulse magnitudes are not included.

See [Shapes and Bodies](Shapes-and-Bodies.md),
[Rigid Pipeline](Rigid-Pipeline.md), and [Spatial Queries](Spatial-Queries.md).
