# 🪧 Attributes

## HasState

A very important rzeka attribute that you will be using for your matter types that are supposed to hold on to the last emission of this matter type and immediately provide it to its new subscribers.

The suggested naming convention for stateful matter types is adding *State* suffix to them.

```csharp
[HasState]
class PlayerInputState : Matter
{
    public InputState InputState { get; }
    public PlayerInputState(InputState state) => InputState = state;
}
```

### Evolving State

> 📜 State evolves via a Loom that reads the current state, listens to an event that influences it, and emits the new state back into the same stream.

The signature is a reducer: `(state, event) → state`.

```csharp
Q += rzeka.Loom<PlayerHealthState, DamageReceived, PlayerHealthState>(
    this,
    (health, damage) => damage.WithLatestFrom(health)
        .Select(((DamageReceived d, PlayerHealthState s) pair) =>
            new PlayerHealthState(pair.s.Hp - pair.d.Amount))
);
```

> 📜🧨 **Event triggers state - not the other way around.** Use `WithLatestFrom` with the event as the source, not `CombineLatest`. With `CombineLatest`, every new state emission re-fires the Loom against the latest event and emits state again - an infinite self-feedback loop. Rzeka's stream overheat detector catches it at runtime, but treat that as a smoke alarm signalling a wrong combinator choice, not as a design.

> 📜🧭 **State matter is single-writer.** Rzeka enforces this at registration: attempting to register a second active writer for a `[HasState]` type throws `InvalidOperationException`. Pluck can still seed an initial value before a long-lived writer exists (its registration is disposed synchronously), but Pluck against a `[HasState]` type while a Loom or Strand already owns it will also throw. Dispose the existing writer first if you need to hand ownership over.
