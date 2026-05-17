# ⚗️ Mana & Lifecycle

> 📜 Mana is a spell's dependency satisfaction status. A spell *has mana* when every matter type it consumes has an active publisher in the river. It *loses mana* when one of its required types goes dark - no Strand, no Pluck source, no upstream Loom producing it.

This means you can register spells in any order without worrying about wiring. A Loom that consumes `HealthChanged` will sit dormant in `NoMana` until something starts publishing `HealthChanged`, then transitions to `HasMana` and begins processing. If the publisher later disposes, the Loom transitions back to `NoMana` and waits - it does *not* error or vanish, just stops emitting until its ingredients reappear.

**Spell lifecycle states** (emitted as `SpellOccurence`s on Eris's diagnostic stream):

| State | Meaning |
|-------|---------|
| `Created` | Spell registered with the river. Required ingredients not yet checked. |
| `HasMana` | All required matter types have active publishers - the spell is live. |
| `NoMana` | At least one required matter type has no publisher - the spell is dormant but still registered. |
| `Wispd` | The spell's `Cast()` raised - error state in Eris (exception details not yet attached). |
| `Forgotten` | The spell's `IDisposable` was disposed - the spell is gone from the river. |

Strand and Pluck have no input matter types, so they never enter `NoMana` - they go `Created → HasMana` immediately and stay there until disposed. Loom, Weave, and Shuttle all gate on their declared input types.

> 📜🧨 A spell stuck in `NoMana` is a common rzeka bug - usually a missing Strand registration, or an autoload that initialised after its consumers.
