# 🪃 Async Operations

> 🚧 Under construction

> 📜 Rzeka is single-threaded, but your weaving projects will need async operations - resource loading, network calls, save/load. Async work is welcome, it just has to enter the river through a defined door.

<br><br>
## 🪃 The short version

Most async work in a game looks like this: something performs a slow operation, someone asked for it, and something else reacts to the answer. That is three spells, and each one has an obvious home.

```csharp
// 1. The Shuttle performs the work and reports its outcome.
Q += rzeka.Shuttle<LoadSceneRequest, LoadSceneResponse>(
    this,
    reqs => reqs.SelectMany(req =>
        Observable.FromAsync(ct => _loader.LoadAsync(req.Path, ct))
            .Select(packed => new LoadSceneResponse(req, packed, true)))
);

// 2. The caller Asks, and derives its own matter from the answer.
//    The Ask response is not a declared input, so it must be stamped.
Q += rzeka.Loom<StartupReady, StartingSceneResolved>(
    this,
    ready => ready.SelectMany(evt =>
        rzeka.Ask<LoadSceneRequest, LoadSceneResponse>(
                this,
                new LoadSceneRequest(_scenePath).WithCircumstances(evt))
            .Select(res => new StartingSceneResolved(res.PackedScene)
                .WithCircumstances<StartingSceneResolved>(evt, res)))
);

// 3. The Weave reacts. Weaves run on the main thread - nothing to arrange.
Q += rzeka.Weave<StartingSceneResolved>(
    this,
    resolved => resolved.Subscribe(r =>
        _worldRoot.CallDeferred(Node.MethodName.AddChild, r.PackedScene.Instantiate()))
);
```

If that is your situation you are done - you do not need an `ObserveOn`, and the causality is recorded apart from the one stamp shown. A complete working `SceneLoader` in this shape lives in ["little-river"](https://github.com/eternalgarden/little-river).

| If your case is less simple | Read |
| --- | --- |
| I am not sure whether my engine work goes in a Shuttle, a Weave or a Loom | [Where engine work lives](#-where-engine-work-lives) |
| I need to touch the engine to *build* the matter, not just react to it | [Ingredient or consequence?](#-ingredient-or-consequence) |
| The thing my matter is named after only happens *after* a Weave runs | [Matter must be true when it publishes](#-matter-must-be-true-when-it-publishes) |
| One operation must not start until another has really finished | [Sequencing performed operations](#-sequencing-performed-operations) |
| My async work does not answer a question, or I need it cancellable | [Which spell holds the async work?](#-which-spell-holds-the-async-work) |
| My API uses callbacks, not `Task` | [Wrapping an async API](#-wrapping-an-async-api) |
| A newer request should replace one already running | [Cancellation and the river](#-cancellation-and-the-river) |
| Eris is showing me the wrong causes | [What still needs manual stamping](#-what-still-needs-manual-stamping) |
| Something is already broken | [When it goes wrong](#-when-it-goes-wrong) |

<br><br>
## 🪃 Where engine work lives

todo: this is a very useful section but it does it belong to the Async docs?

> 📜 "Engine work belongs in a Weave" is a half-truth that causes more confusion than it prevents. Loading a resource *is* engine work, and it lives in a Shuttle.

Three spells can touch the engine, and they differ in what they promise afterwards:

| Spell | Performs engine work | Publishes matter | The effect is... |
| --- | --- | --- | --- |
| [Shuttle](API-Shuttle) | **yes** | yes, a `Response` | **constitutive by design** - the response reports what the Shuttle did |
| [Weave](API-Weave) | **yes** | no | a **consequence** of matter that is already true |
| [Loom](API-Loom) | via `.Perform` only | yes | an **escape hatch** - usually a sign the spell wanted to be a Shuttle |

A Shuttle needs no apology for touching the engine. `Response<T>` carries `WasSuccessful`, and that field is meaningless unless something was actually attempted. Performing the work *is* the Shuttle's job.

> 📜🧭 **A Shuttle is not defined by latency.** `Request → perform → report the outcome` is the shape. Slowness is incidental. A synchronous Shuttle that moves a rigidbody and answers `MovePlayerResponse(req, true)` is exactly as legitimate as one that awaits a network call - it just answers faster.

### `.Perform` - effects inside a Loom

todo: this is full mess described already in API-Loom

`.Perform` is `Do` under a name that says what it is for. It exists for one case: **the matter you are about to publish would be a lie without the effect.**

```csharp
// The response asserts the player HAS been moved. That is only true
// because the reaction already ran - so it belongs in the chain.
reqs => reqs
    .Perform(req => _playerRigidbody.position = req.Position)
    .Select(req => new MovePlayerResponse(req, true))
```

Three things to know before reaching for it:

- **It is invisible to Eris.** A Weave is a spell and gets a spell occurrence. `.Perform` is a lambda - nothing records it. You trade graph visibility for sequencing.
- **It re-runs inside inner sequences.** The outer chain of a spell is subscribed exactly once, so the classic `Do` hazards mostly do not apply. Inner sequences are different: anything inside a `SelectMany`, or under a user-side `.Retry`, runs again per attempt.
- **If you reach for it often, the spell wants to be a Shuttle.** A Loom that performs work and then reports it is a Shuttle typed out by hand.

<br><br>
## 🪃 Ingredient or consequence?

> 📜 One question decides both *where the effect goes* and *whether you need `.ObserveOn(rzeka.MainThread)`*.

Ask what the engine call *is* to the matter you are about to publish:

| The engine call is... | Example | Where it goes | Needs `ObserveOn`? |
| --- | --- | --- | --- |
| a **consequence** of the matter | adding the loaded scene to the tree, playing a sound, updating a label | a [Weave](API-Weave) | **No.** Weaves run on whatever thread published the matter - and every conjuring spell hops first, so that is the main thread |
| an **ingredient** of the matter | instantiating the node the response will carry, reading a transform to decide what to emit | inside your spell's chain, via a Shuttle body or `.Perform` | **Yes**, immediately before the call |

Most engine work is a consequence, so most async spells need no `ObserveOn` at all. Reach for the hop only when you cannot produce the matter without touching the engine first.

```csharp
// Ingredient - the response cannot be built without a main-thread engine call.
reqs => reqs.SelectMany(req =>
    Observable.FromAsync(ct => LoadPackedAsync(req.Path, ct))
        .ObserveOn(rzeka.MainThread)                    // hop first...
        .Select(packed => new LoadSceneResponse(req, packed.Instantiate())) // ...then the engine call
)
```

> 📜🧨 An `.ObserveOn()` placed at the *end* of your lambda protects nothing - everything above it has already run, and rzeka is about to hop anyway. The hop must sit **in front of** the engine work, or not at all.

**Why that works.** Whatever observable your lambda hands back, rzeka moves onto the main thread before publishing it - so emissions, recorded occurrences and every downstream spell's input are safe whichever thread your callback fired on ([how it is wired](Getting-Started#threading)).

**Where it stops.** Everything *inside* your chain - the callback body, code after an `await`, your own `Select` / `Do` - runs wherever the async API left you. Rzeka's hop sits after all of it, so it cannot move that work for you.

> 📜🧵 This holds for every publisher, including [`Pluck`](API-Pluck#plucking-from-a-worker-thread) - the one spell that cannot hop its own stream, so it schedules the whole call onto the main thread instead when you invoke it from a worker. You get a Hunch rather than a Horror, and the matter publishes a little later than it would on the main thread.

### Scene-tree mutations still want `CallDeferred`

Being on the main thread is necessary but not sufficient. `AddChild` can also fail *re-entrantly*, when the tree is mid-traversal from another callback. Those are two independent hazards:

| Hazard | Fix |
| --- | --- |
| Wrong thread | `.ObserveOn(rzeka.MainThread)` in front of the call |
| Right thread, tree mid-traversal | `CallDeferred` / `SetDeferred` |

> 📜🧨 `CallDeferred` defers **mutations**; it cannot make a **read** safe. It is the right tool for scene-tree writes in a Weave, and no substitute for `ObserveOn` in front of engine reads inside a spell.

Whether the defer is strictly required depends on which main-thread scheduler you installed - the [`CallDeferred`-backed `SynchronizationContext`](Getting-Started#hosting-rzeka-in-godot) already runs Weave callbacks in Godot's idle window, while the [pump scheduler](Godot-Integration) runs them inside `_Process`. Deferring survives both, which is why it is the house rule. See [Godot Integration](Godot-Integration#scene-tree-mutations-use-calldeferred) for which reactions need it.

<br><br>
## 🪃 What actually goes wrong

> 📜 Which of the mistakes below actually deserve your attention.

Getting causality wrong **never breaks your game** - it only blinds Eris. The code runs fine; the graph just tells a story that isn't true, and you find out much later.

Getting threads wrong **crashes**. Engine work on a worker thread gives you the random, unreproducible failures inside `AddChild` / `GetChild` that look like they belong to something else.

Getting *truth* wrong **breaks your game quietly**. Matter that publishes before the fact it names is true will open a gate too early, and the symptom appears in a system that looks unrelated - see below.

<br><br>
## 🪃 Matter must be true when it publishes

> 📜 Matter names a fact about the past. If the fact does not hold yet, the name is a trap.

A Loom that publishes `StartingSceneLoaded` and a Weave that then attaches the scene are fine together - **as long as nothing treats "loaded" as "attached"**. The two are different facts: a `PackedScene` exists in memory versus an instance is in the tree.

The distinction that matters is whether your matter is a **step** or a **milestone**:

| | Names | Safe to publish before the Weave runs? |
| --- | --- | --- |
| **Step** | one narrow fact - "the resource resolved" | **Yes.** Nothing downstream claims more than that |
| **Milestone** | a phase of the world being ready | **No.** Gates depend on it, and they will open early |

`StartingSceneResolved` in the short version is a step, which is why the Weave can attach afterwards. If instead the same matter feeds a gate like `IsLoadComplete => StartingSceneLoaded && PlayerSpawned`, it is a milestone, and publishing it while the scene is still queued in a Weave means the player spawns into an empty world and falls through a collider that does not exist yet.

For a milestone, the effect is constitutive - so it belongs in the chain, before the publish:

```csharp
// The milestone is only true once the scene is in the tree AND ready.
.SelectMany(res => AttachScene(res).ToObservable(), (res, _) => new StartingSceneAttached()
    .WithCircumstances<StartingSceneAttached>(evt, res))
```

> 📜🏹 The obvious alternative - let the spawned node `Pluck` its own `SceneTreeAttached` from `_Ready` - guarantees the timing but **breaks the causal chain**: that node has no reference to the trigger, so the matter arrives with no circumstances and Eris shows a second orphan root. If you want that shape, pluck a low-level engine fact and rejoin it with a `Loom2`, so auto-tracking stamps both declared inputs for you. That only stays honest when the load is singular enough for the join to be unambiguous.

<br><br>
## 🪃 Sequencing performed operations

> 📜 "B must not run until A has really happened" is not solved by chaining effects. It is solved by a state fold.

The instinct is to chain: A performs, then B performs knowing A finished, then C. That does not survive contact with a river where every spell is independent. The pattern that does is a **single accumulating state matter** with derived gates:

```csharp
public record FilloryLoadInfo
{
    public bool StartingSceneAttached { get; init; }
    public bool PlayerControllerLoaded { get; init; }
    public bool WasFirstRunVerified { get; init; }

    public bool IsPreloadComplete => StartingSceneAttached && PlayerControllerLoaded;
    public bool IsLoadComplete    => IsPreloadComplete && WasFirstRunVerified;
}
```

Each subsystem folds **one** fact in, and each consumer gates on a derived property:

```csharp
// One spell owns the state - the single writer.
Q += rzeka.Loom<FilloryLoadState, FilloryLoadState>(
    this,
    state => Observable
        .Merge(
            On<StartingSceneAttached>(prev => prev with { StartingSceneAttached = true }),
            On<PlayerControllerReady>(prev => prev with { PlayerControllerLoaded = true }))
        .WithLatestFrom(state, (step, current) => new FilloryLoadState(step(current.LoadInfo)))
);

// Consumers wait on a gate, not on each other.
Q += rzeka.Loom<FilloryLoadState, RequestInputHandlerType>(
    this,
    state => state.Where(s => s.LoadInfo.IsLoadComplete).Take(1).Select(...)
);
```

Why this is the right shape:

- **Performers stay independent.** Nobody needs a reference to whoever ran before them.
- **Ordering is declared, not wired.** `IsPreloadComplete` says what must hold; it does not say who does it or in what order they finish.
- **It is monotonic.** Facts only turn true, so a late subscriber sees the same world as an early one.

The single obligation is the one from the previous section: **each fact must only be folded in once it is genuinely true.** Get that right and the rest of the ordering takes care of itself.

> 📜🧭 The `On<T>` helper above is a few lines of your own code, not a rzeka API - `rzeka.Scry<T>().Take(1).Select(_ => step)`. Keep one spell as the single writer of the state matter; more than one writer and the fold stops being a fold.

<br><br>
## 🪃 Which spell holds the async work?

> 📜 If the async operation answers a question, it is a [Shuttle](API-Shuttle) - unless nobody but the asker cares, in which case a [Loom](API-Loom) with `.Switch()` is the one safe alternative.

Shuttle reads the request off the response (`Response<T>` carries its `T`) and records it as the cause. That stays correct across any async delay and with any number of requests in flight.

A Loom generally cannot. It stamps the **last input it saw** at emission time - fine synchronously, but a race across an async boundary: if a second request arrives while the first is still loading, the first response gets the wrong cause. Rzeka will not warn you; the graph is simply wrong.

**`.Switch()` is the exception**: it lets only the *newest* work finish, which is exactly what the Loom's stamping already assumes - so the cause comes out right. Loom + `Switch` is therefore the one arrangement that both cancels properly and stays honest, which is what constantly-superseded work wants: search-as-you-type, pathfinding against a moving target, thumbnails in a scrolling list.

| Arrangement | Cancellation | Causality |
| --- | --- | --- |
| Loom + `.SelectMany()` | – | **wrong** whenever requests overlap |
| Loom + `.Switch()` | real | **correct** |
| Shuttle + `.SelectMany()` | none from the caller | correct, always |
| Shuttle + `.Switch()` | real | correct, but starves the superseded caller |

> 📜🧵 Two limits on that row. Don't [`Pluck`](API-Pluck) into it from a worker thread - a `Pluck` skips the main-thread queue that keeps causes in order, and can attach one that isn't real. And it is tested for single-input Looms only; `Loom2` / `Loom3` track their inputs separately.

<br><br>
## 🪃 Wrapping an async API

**A `Task`-based API** - the easy case, and the one to prefer:

```csharp
Q += rzeka.Shuttle<SaveGameRequest, SaveGameResponse>(
    this,
    reqs => reqs.SelectMany(req =>
        Observable.FromAsync(ct => _saveSystem.SaveAsync(req.Slot, ct))
            .Select(ok => new SaveGameResponse(req, ok))
    )
);
```

**A callback-style engine API** - wrap it in `Observable.Create`, and hand back something that can stop it:

```csharp
Q += rzeka.Shuttle<LoadSceneRequest, LoadSceneResponse>(
    this,
    reqs => reqs.SelectMany(req =>
        Observable.Create<LoadSceneResponse>(observer =>
        {
            SceneDescriptor descriptor = _sceneArchive.GetSceneDescriptor(req.SceneType);

            // Async boundary - this callback fires later, on the loader's thread
            var handle = BeginAsyncSceneLoad(descriptor, result =>
            {
                // No .WithCircumstances(req) here - the response carries req,
                // and rzeka records it as the cause automatically.
                observer.OnNext(result.Succeeded
                    ? new LoadSceneResponse(req, result.Result)
                    : new LoadSceneResponse(req));
                observer.OnCompleted();
            });

            // Not Disposable.Empty - if this spell is disposed mid-load, the loader
            // must be told to stop. Whatever you return here is what does that.
            return Disposable.Create(handle.Abort);
        })
    )
);
```

<br><br>
## 🪃 Cancellation and the river

> 📜 Passing a `CancellationToken` is necessary but not sufficient. What matters is *who* can pull it.

A token fires when the chain the work lives in drops it - which means the Shuttle's own chain, or the spell being disposed. **A caller abandoning its `Ask` is neither.** `Ask` sends the request into the river and listens for the answer, so letting go of it stops only the listening; the work is already running on the far side.

The river is a boundary that matter crosses and cancellation does not. So the operator you want depends which side you stand on:

| You want | Operator | Lives in |
| --- | --- | --- |
| Requests in parallel, results as they complete | `.SelectMany(...)` | either side |
| Requests queued, one at a time, in order | `.Select(x => Observable.FromAsync(ct => ...)).Concat()` | either side |
| The stale **answer** discarded, latest wins | `.Select(evt => rzeka.Ask(...)).Switch()` | the caller |
| The stale **work** cancelled, latest wins | `.Select(req => Observable.FromAsync(ct => ...)).Switch()` | the Shuttle |

> 📜🧨 The two `Switch` rows are not interchangeable. On the caller's side it is cheap and safe - you still pay for the abandoned work, you just ignore the answer. On the Shuttle's side the cancellation is real, but the superseded request goes unanswered and its caller waits forever; see [Cancelling inside a Shuttle](API-Shuttle#cancelling-inside-a-shuttle) for the form that cancels *and* answers.

📜 A cancelled operation ends the sequence quietly. It is not an error - never catch `OperationCanceledException` and rethrow it as something else.

<br><br>
## 🪃 What still needs manual stamping

> 📜 Rzeka records what it can see. Anything you reach for *inside* a lambda is invisible to it.

**Handled for you:**
- The Shuttle request - always, across any async delay. Stamping it yourself is redundant (rzeka dedupes it).
- Synchronous Loom chains - the declared inputs are stamped automatically.

**You must stamp:**
- Matter you pass to [`Pluck`](API-Pluck) or [`Ask`](API-Shuttle#request--ask) - stamp it *before* sending, while the trigger is in scope.
- An `Ask` response or `Scry`'d state used inside a Loom lambda - these arrive from outside the declared input slots, so auto-tracking never sees them.
- Context beyond the request on a Shuttle response - see [Multi-context Response using Scry](API-Shuttle#multi-context-response-using-scry).

```csharp
// Inside a Loom: both the trigger and the Ask response are real causes,
// but only the trigger is a declared input - so the response must be stamped.
Q += rzeka.Loom<GameReadyToLoad, GameLoaded>(
    this,
    ready => ready.SelectMany(evt =>
        rzeka.Ask<LoadSceneRequest, LoadSceneResponse>(
                this,
                new LoadSceneRequest(path).WithCircumstances(evt))
            .Select(res => new GameLoaded().WithCircumstances<GameLoaded>(evt, res)))
);
```

> 📜🧨 The easiest way to lose half your graph is a bare `new SomeMatter()` at the end of a `SelectMany` that contained an `Ask`. The trigger gets stamped, the whole request/response round-trip silently does not, and Eris shows the chain jumping straight from trigger to result.

> 📜🧨 Manual stamping inside a **Loom** overrides its automatic tracking for that emission - so never stamp "just in case" in a synchronous chain. A **Shuttle** response is different: the request is attached regardless, and a hand-stamped copy is deduped.

<br><br>
## 🪃 When it goes wrong

| Symptom | Cause |
| --- | --- |
| Eris shows a response with missing or *wrong* circumstances | Async causality not stamped, or a Loom used where a Shuttle belongs |
| An `Ask`'s whole round-trip missing from the graph | A bare `new Matter()` after a `SelectMany` containing the `Ask` - the response was never stamped |
| Eris shows a second, parentless root | Matter `Pluck`ed from a callback that had no reference to the trigger |
| Random crashes inside `Node.AddChild` / `GetChild`, always near one async operation | Engine work running on a worker thread - missing `ObserveOn` in front of it |
| `AddChild` failing while demonstrably on the main thread | Re-entrant tree modification - needs `CallDeferred`, not `ObserveOn` |
| A system acting on a world that isn't ready yet - spawning into empty space, falling through colliders | A milestone published before the effect that makes it true |
| An **"Off-thread pluck"** Hunch in Eris | A [`Pluck`](API-Pluck#plucking-from-a-worker-thread) from a worker thread. Handled for you, but the value probably wants to come back through a Shuttle or Strand instead |
| An `Ask` that never returns | The response was built with a null request, so no caller can be matched to it (Eris whispers a Horror for this) |
| An `Ask` that never returns, but only under load | A `.Switch()` inside the Shuttle cancelled that request without answering it |
| Cancellation "not working" - the token never fires | The `Switch` is on the `Ask` side, where it discards the answer but cannot stop the work |
| An effect firing twice per request | `.Perform` inside a `SelectMany` inner sequence or under a `.Retry` |

<br><br>
## 🪃 Checklist

1. Does the async work answer a request? → [Shuttle](API-Shuttle), and let it do the engine work. The one Loom that is also safe is `.Switch()`, when you need the superseded work genuinely cancelled.
2. Is the engine call a consequence of matter that is already true? → put it in a [Weave](API-Weave) and forget about threads.
3. Is it an ingredient - would the matter be a lie without it? → keep it in the chain (`.Perform`, or the Shuttle body), with `.ObserveOn(rzeka.MainThread)` immediately before it if it must run on the main thread.
4. Does your matter name a fact that is true at the moment it publishes? → if it names a milestone, the effect must precede the publish.
5. Sequencing several operations? → fold their completions into one state matter and gate on derived properties, rather than chaining effects.
6. Mutating the scene tree? → `CallDeferred`, whichever thread you think you are on.
7. Did you reach for anything inside the lambda that is not a declared input? → stamp it with `.WithCircumstances<T>()`.
8. Passing a `CancellationToken`? → `Observable.FromAsync(ct => ...)`, or a real `Disposable.Create(...)` out of `Observable.Create` - never `Disposable.Empty`. And remember an abandoned `Ask` cancels nothing.

---
**See also**: [Shuttle](API-Shuttle) · [Loom](API-Loom) · [Weave](API-Weave) · [Threading](Getting-Started#threading) · [Godot Integration](Godot-Integration)
