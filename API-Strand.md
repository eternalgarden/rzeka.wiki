[🧬 API](API) › Strand

# 🧬 Strand - publisher

> 📜 Registers a source `IObservable<T>` into the river.

Any Loom or Weave that listens to `T` will receive these values.

```csharp
// Expose a button's click stream as PlayerJumpRequested events
Q += rzeka.Strand(
    this,
    jumpButton.OnClickAsObservable().Select(_ => new PlayerJumpRequested())
);
```

Strand is meant for root matter emissions (e.g. caused by user input), so circumstances are never attached to what it publishes - see [circumstance rules](API#-circumstance-rules).

---
**See also**: [Pluck](API-Pluck) · [Loom](API-Loom) · [🧬 API overview](API)
