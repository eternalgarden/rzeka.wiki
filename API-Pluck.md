[🧬 API](API) › Pluck

# 🧬 Pluck - fire once publisher

> 📜 Gently plucks a single matter into rzeka.


```csharp
rzeka.Pluck(this, new GameStarted());
```

- Pluck has no automatic casuality tracking. 
- When you know what other matter caused it (especially if you call it from inside a Loom or Weave), stamp the circumstances yourself using `.WithCircumstances<T>()`:

```csharp
// Inside a Weave or other context where you have the triggering matter:
rzeka.Pluck(this, new GamePaused().WithCircumstances(triggeringEvent));
```

<br><br>
## Plucking from a worker thread

📜 **You do not have to marshal a `Pluck` yourself - rzeka does it for you.** If you call `Pluck` from a worker thread, it schedules itself onto the main thread before publishing, so matter never enters the river off-thread and the Weaves downstream of it never run off-thread either.

Two consequences worth knowing:

- **On the main thread, `Pluck` is still fully synchronous.** Every Weave downstream has already run by the time the call returns - only the off-thread path is scheduled, so nothing changes for the ordinary case.
- **Off-thread, it publishes *later*.** It queues behind whatever is already on the main thread, rather than landing immediately. Correct, but no longer instantaneous.

📜🏹 Eris whispers a **Hunch** when this happens. It is not an error - the thread hazard is handled - but an off-thread `Pluck` usually means the value would be better returned through a spell chain, a [Shuttle](API-Shuttle) response or a [Strand](API-Strand), which carries its causality with it instead of needing a manual stamp.

> 📜🧵 The guarantee is only as strong as the scheduler you gave `Spring.Create`. `ImmediateScheduler` (used in tests) runs the scheduled call inline on the calling thread, so it does not actually hop.

---
**See also**: [Strand](API-Strand) · [circumstance rules](API#-circumstance-rules) · [🧬 API overview](API)
