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

> 📜🧨 Keep your Matter instances **immutable** - avoid mutable reference type fields. Eris holds references to emitted matter for the causal graph. Mutating after emission corrupts that history and can produce subtle bugs when multiple subscribers hold the same instance.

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
