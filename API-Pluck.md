[🧬 API](API) › Pluck

# 🧬 Pluck - fire once publisher

> 📜 Gently plucks a single matter into rzeka.

```csharp
rzeka.Pluck(this, new GameStarted());
```

Pluck has no automatic casuality tracking. When you *do* know (inside a Loom or Weave where you triggered it), stamp the circumstances yourself using `.WithCircumstances<T>()`:

```csharp
// Inside a Weave or other context where you have the triggering matter:
rzeka.Pluck(this, new GamePaused().WithCircumstances(triggeringEvent));
```

---
**See also**: [Strand](API-Strand) · [circumstance rules](API#-circumstance-rules) · [🧬 API overview](API)
