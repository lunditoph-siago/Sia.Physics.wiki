# Quickstart

## Create a Rigid Scene

```csharp
using Sia;
using Sia.Math;
using Sia.Physics;

namespace Example;

public static class Program
{
    public static void Main()
    {
        using var world = new World();
        var configuration = world.GetPhysicsConfiguration();
        configuration.FixedDeltaTime = 1f / 60f;
        configuration.SolverIterations = 8;
        configuration.Gravity = new float3(0f, -9.81f, 0f);

        var shapes = world.GetPhysicsShapes();
        var groundShape = shapes.Add(new BoxShape(new float3(10f, 0.5f, 10f)));
        var ballShape = shapes.Add(new SphereShape(0.5f));

        world.CreateStaticBody(
            RigidTransform.Translate(new float3(0f, -0.5f, 0f)),
            groundShape);
        var ball = world.CreateDynamicBody(
            RigidTransform.Translate(new float3(0f, 5f, 0f)),
            ballShape,
            density: 1f);

        using var stage = PhysicsPipeline.Default.CreateStage(world);
        for (var step = 0; step < 120; step++) {
            stage.Tick();
        }

        Console.WriteLine(ball.Get<RigidTransform>().Translation);
    }
}
```

`CreateDynamicBody` installs `RigidTransform`, `PhysicsVelocity`,
`PhysicsBody`, `PhysicsCollider`, `PhysicsDamping`, `PhysicsGravityScale`, and
`PhysicsPreviousPose` in an unmanaged ECS archetype. `CreateStaticBody`
installs only the pose, body, and collider required by frame gathering.

## Query the Completed Frame

Run a frame-building stage before querying. `PhysicsPipeline.Default` already
contains the required index system.

```csharp
var frame = world.GetAddon<PhysicsFrame>();
var ray = new PhysicsRay(
    new float3(0f, 10f, 0f),
    new float3(0f, -1f, 0f),
    maximumDistance: 20f);
var collector = new ClosestHitCollector(ray.MaximumDistance);

PhysicsQueries.Raycast(frame, shapes, ray, ref collector);
if (collector.HasHit) {
    Console.WriteLine($"hit {collector.Hit.Entity} at {collector.Hit.Position}");
}
```

The indexed query is allocation-free after buffers are warm. If the frame was
rebuilt without `BuildPhysicsQueryIndexSystem`, the query detects the stale
index and takes the linear correctness path.

## Receive Contact Events

`DispatchContactsSystem` sends one `PhysicsContactEvent` to each entity for
every manifold generated in the current tick. The second entity receives the
negated normal.

```csharp
Dispatcher.Listener<PhysicsContactEvent> listener =
    static (Entity entity, in PhysicsContactEvent contact) => {
        Console.WriteLine($"{entity} touched {contact.Other}");
        return true;
    };
world.Dispatcher.Listen(listener);

// Tick the physics stage while the listener is installed.

world.Dispatcher.Unlisten(listener);
```

The boolean listener result controls propagation through the dispatcher.
Direct `ref` writes to physics components remain silent ECS mutations.

## Create a Particle Cloth

```csharp
var first = world.CreateParticle(
    new float3(0f, 3f, 0f),
    inverseMass: 0f,
    radius: 0.1f);
var second = world.CreateParticle(
    new float3(0f, 2.5f, 0f),
    inverseMass: 1f,
    radius: 0.1f);
world.CreateParticleDistanceConstraint(first, second, restLength: 0.5f);

using var particleStage = ParticlePipeline.Default.CreateStage(world);
particleStage.Tick();
```

An inverse mass of zero pins a particle. Rigid and particle pipelines may use
the same world, but they are separate stages and currently do not exchange
collisions.

See [Shapes and Bodies](Shapes-and-Bodies.md),
[Spatial Queries](Spatial-Queries.md), and [Particles](Particles.md).
