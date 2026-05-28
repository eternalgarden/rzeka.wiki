# 🧬 API

> 📜 Communciation through rzeka is carried through a set of specialised API methods.

All API methods accept a `who` object and return `IDisposable` to unregister. Observables and lambda functions you pass into them are called *spells*.

`who` is the component that owns the subscription. Eris records it on every spell occurrence so the debugger can group spells under their source. Passing `this` from inside a Node or component is the default.

### Collecting subscriptions

A common pattern is to collect them into rzeka's `CollectibleDisposable`:

```csharp
CollectibleDisposable Q = new();

Q += rzeka.Loom<PlayerInputState, PlayerMovementState>(...)

// on destroy / cleanup:
Q.Dispose();
```

`CollectibleDisposable` is a wrapper around [CompositeDisposable](https://learn.microsoft.com/en-us/previous-versions/dotnet/reactive-extensions/hh228980(v=vs.103)), it overloads `+` operator allowing you to neatly add your rzeka subscriptions to it. It does not implement `.Clear()` method of the `CompositeDisposable` because that would likely lead you to accidental memory leaks.
<br><br>
## 🧬 Strand - publisher

> 📜 Registers a source `IObservable<T>` into the river.

Any Loom or Weave that listens to `T` will receive these values.

```csharp
// Expose a button's click stream as PlayerJumpRequested events
Q += rzeka.Strand(
    this,
    jumpButton.OnClickAsObservable().Select(_ => new PlayerJumpRequested())
);
```
<br><br>
## 🧬 Pluck - fire once publisher

> 📜 Gently plucks a single matter into rzeka.

```csharp
rzeka.Pluck(this, new GameStarted());
```

Pluck has no automatic casuality tracking. When you *do* know (inside a Loom or Weave where you triggered it), stamp the circumstances yourself using `.WithCircumstances<T>()`:

```csharp
// Inside a Weave or other context where you have the triggering matter:
rzeka.Pluck(this, new GamePaused().WithCircumstances(triggeringEvent));
```
<br><br>
## 🧬 Loom - transform

> 📜 Looms one or more streams and into a single new stream.

Use it for mapping, combining, and transforming matter. 

> 📜🧨 Intentional side effects belong inside `.Reacting()` (see [Reacting](Extension-Methods#reacting)), not bare `.Do()` or `.Select(...)`.

Loom automatically attaches the triggering input matter as a circumstance on the output. You do not need to call `.WithCircumstances()` manually - and if you do, it will override the automatic tracking (see [Stamping rules](#stamping-rules)).

**Single input:**
```csharp
// Transform health change events into UI update events
Q += rzeka.Loom<MoonPositionChanged, SpellPowerChanged>(
    this,
    moon => moon.Select(e => {
        var spellPower = EstimateSpellPower(e.MoonPosition);
        return new SpellPowerChanged(spellPower);
    })
);
```

**Two inputs - combine latest:**
```csharp
Q += rzeka.Loom<SpellPowerChanged, ActiveBuffsState, BuffsStrengthUpdateRequested>(
    this,
    (powerChange, buffsState) => powerChange.CombineLatestMatter(buffsState)
        .Where(t => t.Item2.ActiveBuffs.Length != 0)
        .Select(t => new BuffsStrengthUpdateRequested(t.Item2.ActiveBuffs))
);
```
**Three inputs:**
```csharp
Q += rzeka.Loom<InputEvent, PhysicsState, GameState, MovementCommand>(
    this,
    (inputs, physics, game) => inputs
        .CombineLatestMatter(physics, game)
        .Select(/* ... */)
);
```

### Loom input chaining requirement

> 📜🧨 **The lambda must chain from every declared input observable.** Every matter type you request in your Loom call is passed to your lambda spell as an `IObservable<T>`. If you ignore an input and return an independent `Observable` generator instead, that generator fires at an incorrect time, not when the requested input actually arrives, and so the causality breaks.

```csharp
// Wrong: Observable.Return fires at internal wiring time without waiting for GameReadyToLoad to actually arrive
Q += rzeka.Loom<GameReadyToLoad, PlayerScoreState>(
    this,
    events => Observable.Return(new PlayerScoreState(0))
);

// Correct: use _ to discard the value when you only care about the trigger
Q += rzeka.Loom<GameReadyToLoad, PlayerScoreState>(
    this,
    events => events.Select(_ => new PlayerScoreState(0))
);
```

The one legitimate exception is `Observable.Create` or `Observable.FromAsync` *inside a `SelectMany`* - that is the pattern for async operations where the input event triggers async work. See [Async Operations](Async-Operations).

**For multi-input Looms, all declared inputs must be subscribed to.** If your Loom2 or Loom3 lambda only chains from a part of the declared types, connect the rest in using `WithLatestFromMatter` or `CombineLatestMatter` [extensions](Extension-Methods) (or your own idea of [combining them](https://introtorx.com/chapters/combining-sequences)):

```csharp
// Wrong: state is declared but never subscribed to - only collected is used
rzeka.Loom<PlayerScoreState, StarCollected, PlayerScoreState>(
    this,
    (state, collected) => collected.Select(_ => new PlayerScoreState(99))
);

// Correct: subscribe to state via WithLatestFromMatter so both inputs are wired in
rzeka.Loom<PlayerScoreState, StarCollected, PlayerScoreState>(
    this,
    (state, collected) =>
        collected
            .WithLatestFromMatter(state)
            .Select(pair => new PlayerScoreState(pair.Item2.Score + 1))
);
```

> 📜🧨 **Runtime detection.** Rzeka tracks whether each declared input observable was subscribed to as part of the returned chain. If any declared input goes unused and output fires, a Horror is published to Eris identifying the spell and the unsubscribed type.

<br><br>
## 🧬 Weave - subscriber

> 📜 Final subscriber - fishes whatever it needs from the river and weaves it into what it needs to fill its life's purpose.

Use for final effects: rendering, audio, persistence, etc. Other publishing/transforming rzeka methods will already work on their own even if the final `.Weave()` subscriber is not active yet.

**Single stream:**
```csharp
Q += rzeka.Weave<PlayerDied>(
    this,
    deaths => deaths.Subscribe(e => ShowDeathScreen(e.Cause))
);
```

**Two streams - react when both have values:**
```csharp
Q += rzeka.Weave<EquipmentChanged, PlayerStats>(
    this,
    (equipment, stats) => equipment.WithLatestFromMatter(stats)
        .Subscribe(t => UpdateEquipmentUI(t.Item1, t.Item2))
);
```

**Raw observer:**
```csharp
Q += rzeka.Weave<GameClockTick>(this, _clockDisplayObserver);
```

`_clockDisplayObserver` is anything that implements `IObserver<GameClockTick>`:

```csharp
class ClockDisplayObserver : IObserver<GameClockTick>
{
    readonly ClockDisplay _display;
    public ClockDisplayObserver(ClockDisplay display) => _display = display;

    public void OnNext(GameClockTick tick) => _display.Update(tick);
    public void OnError(Exception _) { }
    public void OnCompleted() { }
}
```
<br><br>
## 🧬 Scry - raw observable

> 📜 Lets you peek into the river without making yourself seen in return. It returns the raw `IObservable<T>` for a desired matter type - a read-only access to the underlying stream, without registering a known spell.

Unlike the other API methods, Scry takes no `who` and returns no `IDisposable`. It is anonymous to Eris and doesn't do automatic circumstance tracking. It is a tool for reading additional matter from within another (needy) spell.

```csharp
IObservable<SecretShared> secretsTheyDontKnowIKnow = rzeka.Scry<SecretShared>();
```

**Main use - reading additional context into a Shuttle responder.** Shuttle has only one input slot (the request), so any other data the spell needs to do its magic - game state, settings, world snapshot - has to come in though Scry (see the full pattern at [Multi-context Response using Scry](#multi-context-response-using-scry)):

```csharp
Q += rzeka.Shuttle<LoadSceneRequest, LoadSceneResponse>(
    this,
    reqs => reqs.WithLatestFromMatter(rzeka.Scry<GameState>(), rzeka.Scry<Settings>())
        .Select(ctx => /* build response from request + ambient context */)
);
```


Scry also works inside Loom and Weave when you've exhausted their 3-input overloads and need a fourth stream, but that's rare in practice - Shuttle is the main raison d'être of Scry.
<br><br>
## 🧬 Shuttle - Async Request/Response

> 📜 Shuttles are neat little fairies that specialized in questions that need time before they can be answered. You interact with them by simply [.Ask()ing](#ask---request-side). 

Shuttle a pattern for triggering operations and awaiting their outcomes - save/load, network calls, path computation, anything with latency or a success/failure result. For sync live state (player health, game settings, etc.), prefer [`[HasState]`](Attributes#hasstate) matter types instead.

Shuttle operates on two specialised Matter types, together they define a round-trip pair, one won't work without the other:

```csharp
class SaveGameRequest : Request { }

class SaveGameResponse : Response<SaveGameRequest>
{
    public SaveGameResponse(SaveGameRequest request, string saveTbool wasSuccessful)
        // The `: base(request, wasSuccessful)` constructor call is required.
        : base(request, wasSuccessful) { }
}
```

The response carries a reference back to the original request - that's what lets `Ask` route replies to the correct caller (via [`IsRespondingTo`](Extension-Methods#isrespondingto)) when multiple requests of the same type are in flight.

> 📜🧭 The suggested naming convention is to keep both types in the same `.cs` file suffixed with `RR`, like `SaveGameRR`.

**Usage**: Register a handler with `Shuttle`. Because Shuttle's primary use case crosses an async boundary, wrap the operation in `Observable.Create` and stamp the request as a circumstance on the response manually - the same rule as [Async Operations](Async-Operations):

```csharp
Q += rzeka.Shuttle<SaveGameRequest, SaveGameResponse>(
    this,
    reqs => reqs.SelectMany(req =>
        Observable.Create<SaveGameResponse>(observer =>
        {
            _saveSystem.SaveAsync(success =>
            {
                // Async boundary - stamp manually while req is still in scope
                observer.OnNext(
                    new SaveGameResponse(req, success)
                        .WithCircumstances<SaveGameResponse>(req));
                observer.OnCompleted();
            });
            return Disposable.Empty;
        })
    )
);
```

### Ask - Request Side

> 📜 Send a request into the river and receive an observable that emits only the response to *your specific* request - not responses to other concurrent requests of the same type.

When Ask(ing) you also have to manually stamp the request matter circumstances with `.WithCircumstances(...circumstances)`.

```csharp
// Inside a Loom: on level completion, save then show results
Q += rzeka.Loom<LevelCompletedEvent, ResultsScreenRequested>(
    this,
    levelCompletedEvent => levelCompletedEvent.SelectMany(evt =>
        rzeka.Ask<SaveGameRequest, SaveGameResponse>(
                this,
                new SaveGameRequest().WithCircumstances(evt))
             .Select(save => new ResultsScreenRequested(evt.Score, save.WasSuccessful)
                 .WithCircumstances<ResultsScreenRequested>(evt, save)))
);
```

> 📜🧨 **`Ask` responses are invisible to Loom's auto-tracking.** Loom only auto-stamps matter from its declared input slots - the `LevelCompletedEvent` here. Anything pulled in inside the lambda (an `Ask` response, a `Scry`'d state, an async callback result) is not seen by auto-tracking, so without a manual stamp the `SaveGameResponse` above would be silently dropped from the causal graph. Whenever the output's true causes include something from outside the declared input slots, stamp it yourself via `.WithCircumstances<T>(...)` - same rule as [Async Operations](Async-Operations) and the [multi-context Shuttle response](#multi-context-response-using-scry).

> 📜🧨 **Avoid nesting Asks.** Multi-step chains written as nested `SelectMany` / `Zip` inside a single Loom are hard to read and fight rzeka's model. Decompose them into separate Looms and Shuttles instead - each step stays readable, owns one responsibility, and causality flows automatically through the river.

### Multi-context Response using Scry

> 📜 When the response depends on more than just the request, pull the additional matter in via `Scry` inside the lambda.

```csharp
Q += rzeka.Shuttle<LoadSceneRequest, LoadSceneResponse>(
    this,
    // The request remains the trigger, Scry'd matter is read as ambient context
    reqs => reqs.WithLatestFromMatter(rzeka.Scry<GameState>(), rzeka.Scry<Settings>())
        .Select(ctx =>
        {
            var (req, state, settings) = ctx;
            // Stamp manually so the response carries [request, state, settings]
            // as circumstances.
            return new LoadSceneResponse(req, wasSuccessful: true)
                .WithCircumstances<LoadSceneResponse>(req, state, settings);
        })
);
```

**Stamping rule for Shuttle responses.** If you stamp circumstances manually on the response, **include the request yourself**. If you do *not* stamp anything manually, Shuttle automatically stamps `[request]` for you.
- The manual route is the only way to also record the additional context that shaped the response.
- Forgetting the request in a manual stamp does not break `Ask` request/response casuality (but it does orphan the response from its triggering request in Eris matter graph view)

> 📜🧨 Do not use `.Do()` or `.Reacting()` for internal state mutations inside a Shuttle - this can lead to race conditions since the response stream is shared among multiple potential requesting agents.

<br><br>
## 🧬 Stamping rules

> 📜 Quick reference for when rzeka attaches circumstances automatically vs when you must attach them yourself.

**Where automatic tracking works:**
- Synchronous Loom chains - the default, no action needed.
- `Shuttle` responses - if the responder does not stamp manually, Shuttle attaches the triggering request as the circumstance for you. If the responder *does* stamp manually (e.g. to thread Scry'd context matter), Shuttle leaves your stamp alone - see the [Shuttle stamping rule](#shuttle---async-requestresponse).

**Where you must attach circumstances manually:**
- Inside `Pluck` and `Ask` calls - pre-stamp the matter via `.WithCircumstances<T>(trigger)` when you have the triggering matter in scope.
- Inside async boundaries within Loom - see [Async Operations](Async-Operations).

**Where circumstances are not touched:**
- `Strand` - it is used for root matter emissions (e.g. caused by user input).

Manual stamping inside a Loom lambda (via `.WithCircumstances()`) is an **active decision to override the default tracking** - rzeka detects pre-attached circumstances and skips its automatic step.
