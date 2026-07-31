# 🧬 API

> 📜 Communciation through rzeka is carried through a set of specialised API methods.

All API methods accept a `who` object and return `IDisposable` to unregister. Observables and lambda functions you pass into them are called *spells*.

`who` is the component that owns the subscription. Eris records it on every spell occurrence so the debugger can group spells under their source. Passing `this` from inside a Node or component is the default.

![](https://media.githubusercontent.com/media/eternalgarden/rzeka/refs/heads/main/docs/code_aqua.png)
> 📜🧚🏻‍♀️ rzeka code will make the characteristic waterfall 2D structures that go deep into your indentation while remaining very clear and readable. This depth might not be for everyone though. Personally I really prefer that to a 1D top-down wall of code-text, maybe you might like it too! _Screenshot info_: nvim, theme [Aquavium](https://github.com/T-b-t-nchos/Aquavium.nvim), semitransparent background, CSharpier formatter.

## 🧬 The methods

Each method has its own page:

| Method | What it does | Reach for it when |
| --- | --- | --- |
| [🧬 Strand](API-Strand) | publisher | you already have an `IObservable<T>` source to register into the river |
| [🧬 Pluck](API-Pluck) | fire once publisher | you want to drop a single matter into the river, right now |
| [🧬 Loom](API-Loom) | transform | you map, combine or transform matter into new matter |
| [🧬 Weave](API-Weave) | subscriber | you do the final effect - rendering, audio, persistence |
| [🧬 Scry](API-Scry) | raw observable | you need read-only access to a stream from inside another spell |
| [🧬 Shuttle](API-Shuttle) | async request/response | you trigger an operation and await its outcome |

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
## 🧬 Circumstance rules

> 📜 Quick reference for when rzeka attaches circumstances automatically vs when you must attach them yourself.

**Where automatic tracking works:**
- Synchronous [Loom](API-Loom) chains - the default, most common, no action needed.
- [Shuttle](API-Shuttle) responses - the request is always recorded for you, because it travels on the response (`Response<T>` carries its `T`). This holds even across async boundaries and with multiple requests in flight.

**Where you must attach circumstances manually:**
- Inside [`Pluck`](API-Pluck) and [`Ask`](API-Shuttle#ask---request-side) calls - pre-stamp the matter you're sending via `.WithCircumstances<T>(trigger)` so it carries its own cause.
- Inside async boundaries within Loom - see [Async Operations](Async-Operations).
- [Shuttle](API-Shuttle) responses - only the *additional* context you Scry in. The request is already handled; stamp just the extras (if you include the request too, rzeka dedupes it).

**Where circumstances are not touched:**
- [`Strand`](API-Strand) - it is used for root matter emissions (e.g. caused by user input), so there can be no circumstances there.

Manual stamping inside a Loom lambda (via `.WithCircumstances()`) is an **active decision to override the default tracking** - rzeka detects pre-attached circumstances and skips its automatic step.
