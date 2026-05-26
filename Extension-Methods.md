# 🧩 Extension Methods

## Reacting

`.Reacting()` is the explicit operator for intentional side effects inside Loom chains. It reads as what it is - "react to this matter" - rather than abusing Rx's `.Do()` (a debug tap) or hiding logic inside `.Select()`.

Two overloads:

- `.Reacting(Action<T>)` - run a side effect, pass matter through unchanged. Sugar over `.Do()`.
- `.Reacting(Func<T, TOut>)` - run a side effect and produce output matter in one step. Sugar over `.Select()`.

```csharp
// Side effect only - matter flows on unchanged
Q += rzeka.Loom<EnemyDefeated, XpGranted>(
    this,
    events => events
        .Reacting(e => _combatLog.Record(e))
        .Select(e => new XpGranted(e.XpReward))
);

// Side effect + transform in one step
Q += rzeka.Loom<DamageReceived, ScreenShakeRequested>(
    this,
    damage => damage
        .Where(dmg => dmg.Amount > 15f)
        .Reacting(e =>
        {
            _camera.Shake(e.Amount);
            return new ScreenShakeRequested(e.Amount);
        })
);
```
## WithLatestFromMatter / CombineLatestMatter

Tuple-returning convenience overloads defined in `ScrollExtensions`. Unlike the standard Rx versions, these take no result selector and always return a flat tuple. The `Matter` suffix distinguishes them from `System.Reactive.Linq.ObservableEx` overloads that share the same parameter signature — without it, `CS0121` fires when both namespaces are in scope.

```csharp
// WithLatestFromMatter: source is the trigger, other is "the current value of X"
// Silently drops source emissions that arrive before other has ever emitted.
source.WithLatestFromMatter(other)        // → IObservable<(T1, T2)>
source.WithLatestFromMatter(ctx1, ctx2)   // → IObservable<(T1, T2, T3)>

// CombineLatestMatter: emits whenever either stream fires, always pairing with the latest of the other
streamA.CombineLatestMatter(streamB)             // → IObservable<(T1, T2)>
streamA.CombineLatestMatter(streamB, streamC)    // → IObservable<(T1, T2, T3)>
```

## IsRespondingTo

Check whether a response corresponds to a specific request - `Ask` uses this internally to filter the response stream. Use it directly when you need a different lifecycle than Ask provides (e.g. observing every response to a long-lived request, or correlating inside a Weave you already own):

```csharp
var myRequest = new InventoryRequest();
Q += rzeka.Weave<InventoryResponse>(
    this,
    responses => responses
        .Where(r => r.IsRespondingTo(myRequest))
        .Subscribe(r => ShowInventory(r.Items))
);
rzeka.Pluck(this, myRequest);
```

Prefer `Ask` for the standard request/response round-trip - it bundles the Weave + Pluck pair and the `IsRespondingTo` filter for you.
