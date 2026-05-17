# 🛟 Error Boundary

> 📜 Every publishing spell - Strand, Pluck, Loom, Shuttle - registers your observable behind a per-spell error boundary. `OnError` that reaches rzeka without being handled upstream is caught, whispered to Eris as a Horror message with the spell's title and owner, and the conjurer completes cleanly. The river survives; other sources keep flowing.

User-side error handling runs first - `.Catch`, `.Retry`, `.OnErrorResumeNext` work as usual. The boundary only sees errors that fall through them:

```csharp
// User handles upstream - boundary never sees the error
Q += rzeka.Strand(
    this,
    flakySource
        .Retry(3)
        .Catch<Reading, TimeoutException>(_ => Observable.Empty<Reading>())
);

// User doesn't handle - boundary catches, whispers to Eris with attribution,
// the river keeps running
Q += rzeka.Strand(this, flakySource);
```

## Crash-on-error (opt-in)

The boundary makes errors *visible* in Eris, not fatal. If you want unhandled source errors to crash the process - typical for dev builds - supply a callback when you create the river:

```csharp
IRzeka rzeka = new Spring().Create(
    "Nile",
    onUnhandledSourceError: (spell, ex) => throw ex
);
```

The callback receives the spell that produced the error (`spell.Title`, `spell.Who`, `spell.SpellSchool`, `spell.Guid`) and the exception. You can filter - e.g. crash only on `Shuttling` spells, log others. Throwing from the callback propagates the exception as `OnError` back into the river's source observer, which rethrows on the source thread.

The whisper to Eris always runs first, the callback is *additional* behavior, not a replacement.

The boundary applies only to publishing spells. `Weave` is a final terminal subscriber - if your subscribe function throws, that's your own `try`/`catch` responsibility.
