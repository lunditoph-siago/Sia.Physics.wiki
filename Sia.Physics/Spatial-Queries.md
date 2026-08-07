# Spatial queries

`Sia.Physics` maintains two complementary indices in every current
`PhysicsFrame`: a bounding volume hierarchy (BVH) for ray traversal and a
sweep index for AABB overlap queries. The collision broadphase reuses the same
sweep ordering instead of maintaining a third spatial structure.

## Source map

| Responsibility | Main source files |
| --- | --- |
| Public query API | `Queries/PhysicsQueries.cs` |
| Rays, hits, filters, collectors | `Geometry/PhysicsRay.cs`, `Queries/*Collector.cs`, `Queries/*Hit.cs`, `Queries/PhysicsQueryFilter.cs` |
| BVH storage and construction | `Queries/PhysicsQueryIndex.cs`, `Queries/PhysicsQueryIndex.Bvh.cs`, `Queries/BvhNode.cs` |
| Sweep ordering | `Queries/PhysicsQueryIndex.Sweep.cs`, `Queries/SweepBodySort.cs` |
| Shape-level ray tests | `Queries/ShapeRaycast.cs` |
| Frame integration | `Systems/BuildPhysicsQueryIndexSystem.cs` |

## Build and lifetime

`BuildPhysicsQueryIndexSystem` runs after `BuildPhysicsFrameSystem`. It builds
both indices from `PhysicsFrame.Bounds` and marks the index current for the
frame's body count. Rebuilding the frame invalidates the index before the new
bounds are gathered.

The index belongs to `PhysicsFrame`; disposing the frame releases all native
index buffers. Query results and `BodyIndex` values are valid only for the
current packed frame. When the index is missing, stale, or empty, public query
methods fall back to a linear scan and remain correct.

Do not run a query concurrently with frame construction, index construction,
stage ticking, or disposal. Quiescent read-only queries use no shared scratch
storage, but the library does not currently publish a formal thread-safety
contract.

## Rays and collectors

`PhysicsRay` validates a finite origin, a finite non-zero direction, and a
non-negative, non-NaN maximum distance. Its constructor normalizes the
direction. Positive infinity is a valid maximum distance.

Raycasts use a generic struct collector:

```csharp
var ray = new PhysicsRay(origin, direction, maximumDistance: 100f);
var collector = new ClosestHitCollector(ray.MaximumDistance);
PhysicsQueries.Raycast(frame, shapes, ray, ref collector);

if (collector.HasHit) {
    RaycastHit hit = collector.Hit;
    Console.WriteLine($"{hit.Entity} at {hit.Position}, normal {hit.Normal}");
}
```

The built-in collectors are:

| Collector | Behavior |
| --- | --- |
| `AnyHitCollector` | Stores the first reported hit and terminates traversal. |
| `ClosestHitCollector` | Stores the nearest hit and reduces `MaximumDistance`, pruning farther nodes. |
| `AnyOverlapCollector` | Stores the first overlapping body and terminates the sweep scan. |

`RaycastHit` contains the ECS `Entity`, packed `BodyIndex`, distance, world
position, and world normal. `OverlapHit` contains the entity and body index.
Returning `false` from `IQueryCollector.AddHit` or
`IOverlapCollector.AddHit` stops the query, so an application can implement
fixed-capacity or predicate collectors without allocations.

`PhysicsQueryFilter` wraps a `CollisionFilter`. Its rules are identical to
collision filtering, including positive group override, negative group
rejection, and reciprocal category/mask checks. `PhysicsQueryFilter.All`
accepts every collider.

## BVH layout and construction

The BVH uses structure-of-arrays storage:

- `_nodeBounds` stores one `Aabb` per node.
- `_nodes` stores compact `BvhNode(Index, Count)` metadata.
- `_bodyIndices` stores the body permutation used by leaves.

A leaf has `Count > 0`; `Index` is the first entry in `_bodyIndices`. Leaves
hold at most four bodies. An internal node has `Count == 0`; its left child is
the next preorder node and `Index` stores the right child.

A full build chooses the largest centroid-extent axis and evaluates an
eight-bin surface-area heuristic. If the selected partition puts either side
outside the 25–75 percent range, it falls back to an even split. The resulting
preorder layout makes the left edge implicit and keeps traversal metadata
compact.

When the body count is unchanged, the index refits leaf bounds and propagates
internal bounds bottom-up. It computes

```text
quality = sum(node surface areas) / root surface area
```

and rebuilds when quality exceeds 1.45 times the quality recorded at the last
full rebuild. A changed body count also forces a rebuild. The public
`BodyCount`, `NodeCount`, `BvhQuality`, and `BvhRebuildCount` properties expose
basic diagnostics.

## BVH ray traversal

Ray traversal starts with the root AABB and uses a 128-entry stack allocated on
the caller's stack. It visits the nearer child first. A node whose entry
distance exceeds the collector's current `MaximumDistance` is pruned.

At a leaf, the broadphase AABB result is only a candidate. The implementation
applies the query filter and then performs a shape-level ray test at the
body's current pose. Sphere, box, and capsule shapes have exact ray tests.
Convex hulls currently participate in bounds, GJK, and EPA, but do not expose a
shape raycast and therefore cannot produce public ray hits.

Continuous-collision bounds may include the previous-to-current swept region.
The exact leaf test still uses the current pose, so a query does not report the
historical swept volume as geometry.

## Sweep index and AABB overlap

The sweep index keeps separate body permutations sorted by projected AABB
minimum and maximum. The projection axis is the axis with the greatest bound
variance. Initial construction, a body-count change, or an axis change uses an
in-place heap sort. Stable frames use insertion sort, exploiting temporal
coherence; `SweepSortSwapCount` records the most recent repair cost internally.

For an overlap query, two binary searches identify bodies satisfying
`minimum <= queryMaximum` and `maximum >= queryMinimum`. The implementation
scans whichever candidate side is smaller, then performs the complete 3D AABB
test and collision-filter test before invoking the collector.

```csharp
var bounds = new Aabb(
    new float3(-2f, -1f, -2f),
    new float3(2f, 3f, 2f));
var overlap = new AnyOverlapCollector();
PhysicsQueries.OverlapAabb(frame, bounds, ref overlap);
```

The rigid broadphase consumes the same minimum ordering and selected axis. It
maintains an active interval list, stops when the next minimum is beyond the
current maximum, and applies full AABB and collision-filter checks before
emitting a pair.

## Performance snapshot

The repository benchmark creates 4,096 static sphere bodies and issues 4,096
queries after 16 warm-up steps. The median of three Release runs on the
development machine was:

| Query | Indexed | Linear | Speedup | Managed allocation |
| --- | ---: | ---: | ---: | ---: |
| Raycast | 2.840 us/query | 42.679 us/query | 15.0x | 0 B/query |
| AABB overlap | 5.239 us/query | 16.356 us/query | 3.1x | 0 B/query |

These values are a machine-specific engineering snapshot, not a portable
guarantee. Run the benchmark on the target workload because hit density,
collector behavior, motion coherence, and BVH quality materially affect the
result.

## Current boundaries

- Public overlap queries test AABBs, not exact shape overlap.
- The fixed traversal stack assumes the current binary BVH depth remains below
  128; there is no dynamic overflow path.
- The index is rebuilt or refitted as a whole; incremental insertion and
  removal are not implemented.
- There is no batch-query or SIMD packet API yet.
- Query collectors are synchronous structs; callers own any result storage.
