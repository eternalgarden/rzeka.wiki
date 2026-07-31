# 🪃 Async Operations

> 📜 Rzeka is single-threaded, but your weaving projects will need async operations - resource loading, network calls, save/load. Async work is welcome, it just has to enter the river through a defined door. You can find a working `SceneLoader` in the ["little-river"](https://github.com/eternalgarden/little-river).

Two questions come up every time you cross an async boundary, and they are independent of each other:

| Question | Answered in |
| --- | --- |
| Which spell should hold the async work? | [Async request/response belongs to Shuttle](#-async-requestresponse-belongs-to-shuttle) |
| Which thread does my code run on? | [The one guarantee](#-the-one-guarantee-and-where-it-stops) |
| Does causality survive the boundary? | [What still needs manual stamping](#-what-still-needs-manual-stamping) |

<br><br>
## 🪃 The one guarantee (and where it stops)

> 📜 Rzeka wraps *the observable your lambda returns* with `.ObserveOn(mainThread)` - before it records the occurrence and publishes into the river.

**What that guarantees.** The emission, the recorded `MatterOccurence`, and every downstream spell's input all land on the main thread, no matter which thread your async callback fired on. You never need an `ObserveOn` just to emit matter safely.

**Where it stops.** Everything *inside* your chain - the callback body, the code after an `await`, your own `Select` / `Do` / `Reacting` - runs wherever the async API left you. Rzeka's hop sits downstream of all of it, so it cannot move that work for you.

> 📜🧵 If matter ever gets recorded while off the main thread, Eris whispers an **"Off-thread matter"** Horror naming the type and the spell. In practice that means you plucked from a worker thread - conjuring spells hop first, so they never trip it. A `Pluck` is the one publisher that is deliberately *not* marshalled (it is a synchronous one-shot; queuing it would lose the emission), so it is also the only way a Weave can end up running off the main thread.

<br><br>
## 🪃 Ingredient or consequence?

> 📜 The one question that decides whether you need `.ObserveOn(rzeka.MainThread)` at all.

Ask what the engine call *is* to the matter you are about to emit:

| The engine call is... | Example | Where it goes | Needs `ObserveOn`? |
| --- | --- | --- | --- |
| a **consequence** of the matter | adding the loaded scene to the tree, playing a sound, updating a label | a [Weave](API-Weave) | **No.** Weaves run on whatever thread published the matter - and every conjuring spell hops first, so that is the main thread |
| an **ingredient** of the matter | instantiating the node the response will carry, reading a transform to decide what to emit | inside your spell's chain | **Yes**, immediately before the call |

Most engine work is a consequence, so most async spells need no `ObserveOn` at all. Reach for the hop only when you cannot produce the matter without touching the engine first.

```csharp
// Consequence - the Shuttle produces matter, the Weave touches the engine.
Q += rzeka.Shuttle<LoadSceneRequest, LoadSceneResponse>(this, /* ... */);

Q += rzeka.Weave<LoadSceneResponse>(
    this,
    responses => responses
        .Where(r => r.WasSuccessful)
        .Subscribe(r => _sceneParent.AddChild(r.SceneInstance)) // already main thread
);
```

```csharp
// Ingredient - the response cannot be built without a main-thread engine call.
reqs => reqs.SelectMany(req =>
    Observable.FromAsync(ct => LoadPackedAsync(req.Path, ct))
        .ObserveOn(rzeka.MainThread)                    // hop first...
        .Select(packed => new LoadSceneResponse(req, packed.Instantiate())) // ...then the engine call
)
```

> 📜🧨 An `.ObserveOn()` placed at the *end* of your lambda protects nothing - everything above it has already run, and rzeka is about to hop anyway. The hop must sit **in front of** the engine work, or not at all.

<br><br>
## 🪃 Async request/response belongs to Shuttle

> 📜 If the async operation answers a question, it is a [Shuttle](API-Shuttle), not a [Loom](API-Loom).

Shuttle reads the request off the response (`Response<T>` carries its `T`) and records it as the cause. That stays correct across any async delay and with any number of requests in flight.

A Loom cannot do this. It tracks causality by remembering the **last input it saw** and stamping that at emission time - correct synchronously, but a race across an async boundary: if a second request arrives while the first is still loading, the first response gets stamped with the wrong cause. Rzeka will not warn you, the graph is simply wrong.

**Wrapping a callback-style engine API:**

```csharp
Q += rzeka.Shuttle<LoadSceneRequest, LoadSceneResponse>(
    this,
    reqs => reqs.SelectMany(req =>
        Observable.Create<LoadSceneResponse>(observer =>
        {
            SceneDescriptor descriptor = _sceneArchive.GetSceneDescriptor(req.SceneType);

            // Async boundary - this callback fires later, on the loader's thread
            BeginAsyncSceneLoad(descriptor, handle =>
            {
                // No .WithCircumstances(req) here - the response carries req,
                // and rzeka records it as the cause automatically.
                observer.OnNext(handle.Succeeded
                    ? new LoadSceneResponse(req, handle.Result)
                    : new LoadSceneResponse(req));
                observer.OnCompleted();
            });

            return Disposable.Empty;
        })
    )
);
```

**Wrapping a `Task`-based API:**

```csharp
Q += rzeka.Shuttle<SaveGameRequest, SaveGameResponse>(
    this,
    reqs => reqs.SelectMany(req =>
        Observable.FromAsync(ct => _saveSystem.SaveAsync(req.Slot, ct))
            .Select(ok => new SaveGameResponse(req, ok))
    )
);
```

Pass the `CancellationToken` through as above. Disposal then cancels the real work, and rzeka's cancellation contract holds: an `OperationCanceledException` completes the sequence, it does not fault it. Never catch it and rethrow as something else.

### Choosing the concurrency operator

| You want | Operator |
| --- | --- |
| Run new requests in parallel, results as they complete | `.SelectMany(...)` |
| Queue requests, one at a time, in order | `.Select(x => Observable.FromAsync(ct => ...)).Concat()` |
| Cancel the previous request, latest wins | `.Select(x => Observable.FromAsync(ct => ...)).Switch()` |

<br><br>
## 🪃 What still needs manual stamping

> 📜 Rzeka records what it can see. Anything you reach for *inside* a lambda is invisible to it.

**Handled for you:**
- The Shuttle request - always, across any async delay. Stamping it yourself is redundant (rzeka dedupes it).
- Synchronous Loom chains - the declared inputs are stamped automatically.

**You must stamp:**
- Matter you pass to [`Pluck`](API-Pluck) or [`Ask`](API-Shuttle#ask---request-side) - stamp it *before* sending, while the trigger is in scope.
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

> 📜🧨 Manual stamping inside a **Loom** overrides its automatic tracking for that emission - so never stamp "just in case" in a synchronous chain. A **Shuttle** response is different: the request is attached regardless, and a hand-stamped copy is deduped.

<br><br>
## 🪃 When it goes wrong

| Symptom | Cause |
| --- | --- |
| Eris shows a response with missing or *wrong* circumstances | Async causality not stamped, or a Loom used where a Shuttle belongs |
| Random crashes inside `Node.AddChild` / `GetChild`, always near one async operation | Engine work running on a worker thread - missing `ObserveOn` in front of it |
| An **"Off-thread matter"** Horror in Eris | Matter recorded off the main thread, typically a `Pluck` from a worker thread |
| An `Ask` that never returns | The response was built with a null request, so no caller can be matched to it (Eris whispers a Horror for this) |

Missing causality never breaks your game - it only blinds Eris. Off-thread engine work is the one that actually crashes, and `CallDeferred` papers over mutations but not property reads.

<br><br>
## 🪃 Checklist

1. Does the async work answer a request? → [Shuttle](API-Shuttle), never a Loom.
2. Is the engine call a consequence of the matter? → put it in a [Weave](API-Weave) and forget about threads.
3. Is it an ingredient? → `.ObserveOn(rzeka.MainThread)` immediately before it, never at the end of the chain.
4. Did you reach for anything inside the lambda that is not a declared input? → stamp it with `.WithCircumstances<T>()`.
5. Passing a `CancellationToken`? → use `Observable.FromAsync(ct => ...)` so disposal really cancels.

---
**See also**: [Shuttle](API-Shuttle) · [Loom](API-Loom) · [Weave](API-Weave) · [Threading](Getting-Started#threading) · [Godot Integration](Godot-Integration)
