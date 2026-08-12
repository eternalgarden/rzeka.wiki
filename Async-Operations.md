# 🪃 Async Operations

> 🚧 Under construction

> 📜 Rzeka is single-threaded, but your weaving projects will need async operations - resource loading, network calls, save/load. Async work is welcome, it just has to enter the river through a defined door.

<br><br>
## 🪃 The short version

Most async work in a game looks like this: something slow produces a result, and then something touches the engine with it. Put the slow part in a [Shuttle](API-Shuttle) and the engine part in a [Weave](API-Weave), and every threading question answers itself.

```csharp
// The slow part answers a question, so it belongs in a Shuttle.
Q += rzeka.Shuttle<LoadSceneRequest, LoadSceneResponse>(
    this,
    reqs => reqs.SelectMany(req =>
        Observable.FromAsync(ct => _loader.LoadAsync(req.Path, ct))
            .Select(scene => new LoadSceneResponse(req, scene, true)))
);

// The engine part is a consequence of the result, so it belongs in a Weave.
// Weaves already run on the main thread - nothing to arrange.
Q += rzeka.Weave<LoadSceneResponse>(
    this,
    responses => responses
        .Where(r => r.WasSuccessful)
        .Subscribe(r => _sceneParent.AddChild(r.SceneInstance))
);
```

If that is your situation, you are done - you do not need an `ObserveOn`, and the causality is recorded for you. A complete working `SceneLoader` in this shape lives in ["little-river"](https://github.com/eternalgarden/little-river).

| If your case is less simple | Read |
| --- | --- |
| I need to touch the engine to *build* the matter, not just react to it | [Threads: ingredient or consequence?](#-threads-ingredient-or-consequence) |
| My async work does not answer a question, or I need it cancellable | [Which spell holds the async work?](#-which-spell-holds-the-async-work) |
| My API uses callbacks, not `Task` | [Wrapping an async API](#-wrapping-an-async-api) |
| A newer request should replace one already running | [Cancellation and the river](#-cancellation-and-the-river) |
| Eris is showing me the wrong causes | [What still needs manual stamping](#-what-still-needs-manual-stamping) |
| Something is already broken | [When it goes wrong](#-when-it-goes-wrong) |

<br><br>
## 🪃 What actually goes wrong

> 📜 Which of the mistakes below actually deserve your attention.

Getting causality wrong **never breaks your game** - it only blinds Eris. The code runs fine; the graph just tells a story that isn't true, and you find out much later.

Getting threads wrong **crashes**. Engine work on a worker thread gives you the random, unreproducible failures inside `AddChild` / `GetChild` that look like they belong to something else.

So read the threading section carefully, and treat stamping as bookkeeping you can fix later.

<br><br>
## 🪃 Threads: ingredient or consequence?

> 📜 One question decides whether you need `.ObserveOn(rzeka.MainThread)` at all.

Ask what the engine call *is* to the matter you are about to emit:

| The engine call is... | Example | Where it goes | Needs `ObserveOn`? |
| --- | --- | --- | --- |
| a **consequence** of the matter | adding the loaded scene to the tree, playing a sound, updating a label | a [Weave](API-Weave) | **No.** Weaves run on whatever thread published the matter - and every conjuring spell hops first, so that is the main thread |
| an **ingredient** of the matter | instantiating the node the response will carry, reading a transform to decide what to emit | inside your spell's chain | **Yes**, immediately before the call |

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

> 📜🧨 Manual stamping inside a **Loom** overrides its automatic tracking for that emission - so never stamp "just in case" in a synchronous chain. A **Shuttle** response is different: the request is attached regardless, and a hand-stamped copy is deduped.

<br><br>
## 🪃 When it goes wrong

| Symptom | Cause |
| --- | --- |
| Eris shows a response with missing or *wrong* circumstances | Async causality not stamped, or a Loom used where a Shuttle belongs |
| Random crashes inside `Node.AddChild` / `GetChild`, always near one async operation | Engine work running on a worker thread - missing `ObserveOn` in front of it |
| An **"Off-thread pluck"** Hunch in Eris | A [`Pluck`](API-Pluck#plucking-from-a-worker-thread) from a worker thread. Handled for you, but the value probably wants to come back through a Shuttle or Strand instead |
| An `Ask` that never returns | The response was built with a null request, so no caller can be matched to it (Eris whispers a Horror for this) |
| An `Ask` that never returns, but only under load | A `.Switch()` inside the Shuttle cancelled that request without answering it |
| Cancellation "not working" - the token never fires | The `Switch` is on the `Ask` side, where it discards the answer but cannot stop the work |

`CallDeferred` papers over engine mutations but not property reads, so it is not a substitute for putting the hop in the right place.

<br><br>
## 🪃 Checklist

1. Does the async work answer a request? → [Shuttle](API-Shuttle). The one Loom that is also safe is `.Switch()`, when you need the superseded work genuinely cancelled.
2. Is the engine call a consequence of the matter? → put it in a [Weave](API-Weave) and forget about threads.
3. Is it an ingredient? → `.ObserveOn(rzeka.MainThread)` immediately before it, never at the end of the chain.
4. Did you reach for anything inside the lambda that is not a declared input? → stamp it with `.WithCircumstances<T>()`.
5. Passing a `CancellationToken`? → `Observable.FromAsync(ct => ...)`, or a real `Disposable.Create(...)` out of `Observable.Create` - never `Disposable.Empty`. And remember an abandoned `Ask` cancels nothing.

---
**See also**: [Shuttle](API-Shuttle) · [Loom](API-Loom) · [Weave](API-Weave) · [Threading](Getting-Started#threading) · [Godot Integration](Godot-Integration)
