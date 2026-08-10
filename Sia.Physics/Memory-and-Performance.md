# Memory and performance

The hot simulation path separates long-lived ECS state from packed native
working sets. `PhysicsFrame`, `ParticleFrame`, `PhysicsQueryIndex`, constraint
arrays, candidate-pair arrays, and contact arrays retain capacity across ticks
so stable workloads avoid large managed allocations and improve cache locality.

## Native containers

### `NativeBuffer<T>`

`NativeBuffer<T>` is restricted to unmanaged elements. Non-empty storage is
allocated with `NativeMemory.AlignedAlloc` at 64-byte alignment and released by
`NativeMemory.AlignedFree`. Constructors clear memory by default; internal
growth paths can request uncleared storage when all retained elements will be
copied explicitly.

The buffer exposes a bounded `Span<T>` and ref indexer. Disposal is idempotent,
and a finalizer is a last-resort safety net. A zero-length buffer performs no
native allocation and is intentionally not reported as disposed, because its
empty span remains valid.

All spans and references become invalid when the buffer is disposed. The type
is not thread-safe.

### `NativeList<T>`

`NativeList<T>` layers a logical count over `NativeBuffer<T>`. Capacity grows
to the next power of two using `BitOperations.RoundUpToPowerOf2`; elements are
copied once and the previous native buffer is disposed. `Clear()` resets the
count but keeps capacity. `Clear(clearMemory: true)` also zeroes the active
range. The list does not shrink automatically.

`Add`, `AddRange`, and `RemoveAtSwapBack` support compact unordered hot arrays.
A span or ref obtained before `EnsureCapacity` triggers growth must be treated
as invalid afterward.

## Cache-oriented frame layout

The ECS is the ownership and authoring layer. At tick time, frame builders
gather matching entities into dense native arrays and assign body or particle
indices as join keys. Solver loops then traverse contiguous `BodyState`,
`ParticleState`, pair, manifold, and constraint spans instead of repeatedly
performing ECS component lookups.

The query index uses separate arrays for node bounds, compact node metadata,
body permutations, and the two sweep orders. This keeps ray traversal from
loading unrelated body state and lets the collision broadphase reuse the
minimum-endpoint order already maintained for overlap queries.

Managed entity lists remain parallel to native state for event dispatch and
export. They are cleared and reused rather than recreated, but entity lookup by
`EntityId` is currently linear.

## Benchmark harness

Run the checked-in Release harness from `Sia.Physics/` with the workspace-local
.NET 11 SDK:

```powershell
../.dotnet/dotnet.exe run --project Sia.Physics.Benchmarks/Sia.Physics.Benchmarks.csproj -c Release
```

Each pipeline benchmark performs 16 warm-up ticks and measures 120 ticks with
`Stopwatch`. Managed allocation uses
`GC.GetAllocatedBytesForCurrentThread`. Query cases additionally warm 256
queries and measure 4,096 operations.

The scenes are deliberately synthetic:

- Rigid: 2,048 dynamic spheres in a compact grid, zero gravity and damping,
  using `PhysicsPipeline.Default`.
- Particles: 4,096 radius-0.1 particles on a 0.22-spaced grid, zero gravity,
  using `ParticlePipeline.Default`.
- Queries: 4,096 static spheres in a 64-by-64 grid, comparing indexed and
  intentionally stale-index linear paths.

## Recorded snapshot

The following values are medians of three Release runs on the development
machine. They are useful as a regression baseline, not as a cross-machine
performance promise.

| Workload | Median | Observed run range | Managed allocation |
| --- | ---: | ---: | ---: |
| Rigid pipeline | 2.080 ms/step | 2.019–2.559 ms/step | 112.3–118.9 B/step |
| Particle pipeline | 5.525 ms/step | 5.008–5.820 ms/step | 112.3–118.9 B/step |
| BVH raycast | 2.840 us/query | — | 0 B/query |
| Linear raycast | 42.679 us/query | — | 0 B/query |
| Sweep overlap | 5.239 us/query | — | 0 B/query |
| Linear overlap | 16.356 us/query | — | 0 B/query |

The indexed query speedups in that scene were approximately 15.0x for raycast
and 3.1x for AABB overlap. The BVH rebuilt once and remained on the refit path
through 136 warm-up and measured rigid ticks.

Interpret the small per-step managed allocation as an observed residual, not a
zero-allocation API contract. Event listeners, custom collectors, entity
changes, capacity growth, and application code can change the result.

## Profiling guidance

For meaningful comparisons:

1. Use Release mode and the repository-pinned SDK.
2. Warm the stage until native capacities and JIT compilation stabilize.
3. Keep body counts, shape distribution, motion, constraint count, and contact
   density identical.
4. Record both time and allocation, plus `BvhQuality`, `BvhRebuildCount`, and
   sweep swap count when diagnosing query behavior.
5. Run several process-level repetitions and report a median; do not compare a
   single cold run.

Benchmark projects provide evidence but do not replace the functional tests.

## Known cost centers

- Particle spatial-hash entries are fully sorted every tick.
- Distance-joint and particle-constraint endpoints use linear entity lookup.
- GJK, EPA, broadphase, contact solving, and particle solving are currently
  single-threaded.
- Contacts and constraint multipliers are not persisted for cross-frame warm
  starting.
- The one-point contact manifold can require more solver work for stable box
  stacks than a clipped multi-point manifold.
- Capacity grows automatically but never shrinks, trading memory retention for
  stable-frame speed.

## Research-informed optimization directions

The current design already applies temporal sweep repair and BVH refitting with
a quality-triggered rebuild. Plausible next steps should be benchmarked against
real engine scenes rather than adopted by reputation alone:

- Incremental dynamic-tree insertion and rotation can reduce rebuild work in
  scenes with frequent additions and removals. Box2D's current simulation
  documentation provides a production-oriented dynamic-tree reference:
  <https://box2d.org/documentation/md_simulation.html>.
- Wide, compressed BVHs can reduce traversal bandwidth. NVIDIA's compressed
  wide-BVH work is a useful layout reference, although its GPU assumptions are
  not directly transferable to this CPU implementation:
  <https://research.nvidia.com/publication/2017-07_efficient-incoherent-ray-traversal-gpus-through-compressed-wide-bvhs>.
- Parallel locally ordered clustering offers a bottom-up construction family
  for larger static or batched rebuilds:
  <https://cdrdv2-public.intel.com/737298/ploc-for-bounding-volume.pdf>.
- Fusing BVH construction and wide-node collapsing may reduce build traffic;
  the 2025 Eurographics work is a recent starting point:
  <https://diglib.eg.org/items/0c53c282-d0f4-4c23-a199-11bfc7d5c96a>.
- SIMD packet queries, batched support mapping, graph-colored parallel
  constraints, persistent contact caches, and manifold clipping are natural
  candidates after measurement identifies their associated bottlenecks.

Any future optimization must preserve deterministic ownership and ECS export
semantics, and should add targeted tests plus before/after benchmark evidence.
