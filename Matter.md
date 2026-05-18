# 🪽 Matter - Events

> 📜 Matter is the base carrier of event data. Every matter has a `Guid` (its unique identity) and a list of `Circumstances` (a collection of matter that led to the emission of this one).

Guid and Circumstances attachment is handled by rzeka automatically so it can be later observed through the provided [Eris debugger tool](Eris).

Extend `Matter` to define your own event types:

```csharp
class PlayerDied : Matter
{
    public string Cause { get; }
    public PlayerDied(string cause) => Cause = cause;
}

class EnemyDefeated : Matter
{
    public int XpReward { get; }
    public EnemyDefeated(int xpReward) => XpReward = xpReward;
}
```

> 📜🧭 **Name matter in the past tense** - matter represents facts that already happened (`GameStarted`, `PlayerMoved`, `EnemyDefeated`). Reading a circumstance chain like `DamageReceived ← AttackLanded ← FireballCast` tells a coherent story.
>
> Two shapes to avoid:
> - **Present continuous** (`GameLoading`) usually wants to be **state** instead - use `[HasState]` with a `State` suffix. Otherwise you end up re-emitting the same matter to mean "still loading," which is exactly what `[HasState]` exists to replace.
> - **Imperative** (`StartGame`) usually wants to be a **request** instead - use a [Shuttle](API#-shuttle---async-requestresponse) Request/Response pair. The fact emitted *after* the request resolves is the past-tense matter (`GameStarted`).
>
> Smell test: "_X happened, and as a circumstance Y also happened._" If the sentence doesn't parse with your matter name in the X slot, it's probably state or a request wearing the wrong shape.
>
> **`Requested` vs `Request`.** Use past-tense `Requested` (`ScreenShakeRequested`, `HealthBarUpdateRequested`) for regular matter that asks for something fire-and-forget; reserve the noun `Request` for the `IRequest` half of a Shuttle pair (`SaveGameRequest`). The `-ed` vs `-t` ending doubles as a call-site cue: `Loom<…, FooRequested>` is one-way, `Shuttle<FooRequest, FooResponse>` is round-trip.

> 📜🧨 Keep your Matter instances **immutable** - avoid mutable reference type fields. Eris holds references to emitted matter for the causal graph. Mutating after emission corrupts that history and can produce subtle bugs when multiple subscribers hold the same instance.

> 📜🧨 **Mark non-serializable matter properties with `[JsonIgnore]`** (from `System.Text.Json.Serialization`). Eris's dev wire serializes the full matter instance; engine-native handles, IO objects, and throwing getters break serialization. The Shaped occurrence is dropped from the wire and a Horror surfaces in Eris instead.

## Circumstances

> 📜 Circumstances describe context of a given matter emission.

For example, a `DamageDealt` event could carry the `AttackEvent` that triggered it as a circumstance.

This allows you to track the causality chains through [Eris, rzeka's debugger](Eris) or to check in your game logic if a given matter is caused by another (`damage_dealt.IsCircumstancedBy(wizard_fireball_attack)`).

```csharp
var attack = new AttackEvent(attacker: "dragon");
var damage = new DamageDealt(amount: 40).WithCircumstances<DamageDealt>(attack);

// Later, check if a piece of matter is causally linked to something specific
bool causedByDragon = damage.IsCircumstancedBy(attack); // true
```

Rzeka attaches circumstances automatically inside Loom and Shuttle, but requires manual stamping inside Pluck, Ask, and async boundaries. See [Stamping rules](API#stamping-rules) for the full reference.
