[🧬 API](API) › Loom

# 🧬 Loom - transform

> Looms one or more streams and into a single new stream. Use it for mapping, combining, and transforming matter. 

**📜 Single input example:**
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

📜 **Circumstance tracking**
- Loom automatically attaches the triggering input matter as a circumstance on the output – but only matter arriving through its **declared input slots**. 
- Anything you reach for from within the lambda (an [Ask]() response, [Scry]()'d state or async callback result) is invisible to the automatic tracking and must be stamped manually (see [circumstance rules](API#-circumstance-rules)).

📜 **Two inputs using [CombineLatestMatter](extension-methods):**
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


> 📜🧨 Intentional side effects belong inside `.Reacting()` (see [Reacting](Extension-Methods#reacting)), not bare `.Do()` or `.Select(...)`.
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

---
**See also**: [Weave](API-Weave) · [Shuttle](API-Shuttle) · [Async Operations](Async-Operations) · [Extension Methods](Extension-Methods) · [🧬 API overview](API)
