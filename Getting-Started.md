# 🌱 Getting Started

Create a single river at startup and share its IRzeka reference with the systems that need it:

```csharp
IRzeka rzeka = new Spring().Create("Nile");
```

> 📜💎 You should have **one rzeka** per application - v1 is designed around single instance. Running multiple instances will break [circumstance chain tracking](Matter#circumstances).

Multi-rzeka topologies are considered for a v2 version.

The name passed to Create serves currently a purely mythical role, it has no direct usage in rzeka codebase, but one should have the capacity to name the river that they live along.

Rzeka normally lives for the application's lifetime, so you rarely dispose it. If you do need to do that - tests, hot-reload, multi-scene cleanup - `rzeka.Dispose()` releases Library and Eris cleanly.

## Hosting rzeka in Godot

The simplest pattern is a [Autoload](https://docs.godotengine.org/en/latest/tutorials/scripting/singletons_autoload.html) that owns the river instance and a main-thread scheduler:
```csharp
using Godot;
using Rzeka;
using System.Reactive.Concurrency;
using System.Threading;

public partial class River : Node
{
    public static IRzeka Rzeka { get; private set; }
    public static IScheduler MainThread { get; private set; }

    public override void _Ready()
    {
        SynchronizationContext.SetSynchronizationContext(new GodotMainThreadContext());
        MainThread = new SynchronizationContextScheduler(SynchronizationContext.Current);

        Rzeka = new Spring().Create("MyGame");
    }

    // Posts callbacks to Godot's main thread via CallDeferred - backs the MainThread scheduler above.
    private sealed class GodotMainThreadContext : SynchronizationContext
    {
        public override void Post(SendOrPostCallback d, object state) =>
            Callable.From(() => d(state)).CallDeferred();
    }
}
```

Nodes access the river via `River.Rzeka` and the main-thread scheduler via `River.MainThread`. In larger projects you may want to wire both through a DI container.

All Godot lifecycle callbacks (`_Ready`, `_Process`, `_PhysicsProcess`, etc.) run on the main thread, so Strand, Pluck, Loom, and Weave all work without any extra setup.

Async operations that return on a background thread need manual circumstance handling *and* must marshal back through `River.MainThread` before their results re-enter the river - see [Async Operations](Async-Operations).

For the live debugger during development, see [Eris](Eris).

Once you summoned your rzeka, you are ready to shape Matter.
