# 🌱 Getting Started

> 📜 **New to Rx?** Rzeka is built on Rx.NET and assumes familiarity with the core operators (`Observable.Create`, `Subscribe`, `Select`, `SelectMany`, `ObserveOn`) and the `IScheduler` concept. If those are unfamiliar, skim the [official Rx.NET intro](https://github.com/dotnet/reactive) (or any short Rx primer) before going deeper. The wiki documents the *rzeka-specific* discipline layered on top of Rx, not Rx itself.

Create a single river at startup and share its IRzeka reference with the systems that need it:

```csharp
IRzeka rzeka = new Spring().Create("Nile", mainThread);
```

> 📜💎 **One rzeka per application.** `Spring` enforces this - calling `Create` a second time throws. Circumstance chain tracking relies on a single shared context; multiple rivers would produce disconnected causal graphs.

The name passed to Create serves currently a purely mythical role, it has no direct usage in rzeka codebase, but one should have the capacity to name the river that they live along.

Rzeka normally lives for the application's lifetime, so you rarely dispose it. If you do need to do that - tests, hot-reload, multi-scene cleanup - `rzeka.Dispose()` releases Library and Eris cleanly.

## Spring.Create parameters

`Spring.Create` takes one required `mainThread` scheduler and two optional engine-adapter hooks:

```csharp
IRzeka rzeka = new Spring().Create(
    name:                   "MyGame",
    mainThread:             MainThread,
    describeOwner:          who => (who as Node)?.Name,
    onUnhandledSourceError: (spell, ex) => GD.PrintErr(ex)
);
```

| Parameter | Type | Purpose |
|------|------|---------|
| `mainThread` | `IScheduler` | **Required.** The scheduler representing the engine's main thread. All conjuring spells (Strand, Loom, Shuttle) auto-`ObserveOn` this scheduler before publishing matter, so matter publication is structurally guaranteed on the main thread. Exposed downstream as `rzeka.MainThread` for user-side marshalling after awaits. See [Threading](#threading). |
| `describeOwner` | `Func<object, string?>` | Optional. Extracts an instance label from a `who` object. Eris uses it to distinguish instances of the same type in the debugger - e.g. "Enemy (goblin-3)" vs "Enemy (troll-7)". Without it, all instances of the same type look identical. |
| `onUnhandledSourceError` | `Action<ISpell, Exception>` | Optional. Called after rzeka's error boundary has caught and whispered an unhandled source error. Use to forward to your engine's crash reporter or logger. See [Error Boundary](Error-Boundary). |

The off-thread diagnostic is wired automatically: `Spring.Create` captures the calling thread as the main thread and Eris whispers a Horror if matter is ever published off it. Call `Spring.Create` from your engine's main thread (Godot autoload `_Ready`, Unity startup script, etc.).

For tests and non-engine contexts, pass `ImmediateScheduler.Instance` as `mainThread` - it runs synchronously on the calling thread, which keeps test behavior deterministic.

## Threading

The `mainThread` scheduler does two jobs:

1. **Auto-marshals conjuring outputs.** Every Strand, Loom, and Shuttle has `.ObserveOn(mainThread)` injected just before publishing matter, so emissions land on the main thread regardless of where the user pipeline emitted from. The synchronous prefix of any downstream `SelectMany` lambda inherits the main thread for free.
2. **Surfaces as `rzeka.MainThread`.** For the post-await case in your own lambdas - awaits resume on arbitrary threads, so you marshal back yourself:

```csharp
.Ask<LoadSceneRequest, LoadSceneResponse>(...)
.SelectMany(async r => {
    var scene = r.PackedScene.Instantiate();
    _parent.AddChild(scene);
    await scene.ToSignal(scene, Node.SignalName.Ready);
    return new SceneReady().WithCircumstances(r);
})
.ObserveOn(rzeka.MainThread)   // post-await marshal - user's responsibility
```

`Pluck` is intentionally **not** marshalled - it's a synchronous one-shot that disposes its token immediately after emitting, so queuing through a scheduler would lose the matter. Pluck callers are expected to be on the main thread.

`Weave` and `Scry` are not marshalled either. Weave is terminal (doesn't publish matter); Scry is raw observable access. If your subscribe lambda or Scry consumer needs main-thread context, marshal yourself.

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

        Rzeka = new Spring().Create(
            "MyGame",
            mainThread:    MainThread,
            describeOwner: who => (who as Node)?.Name
        );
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
