Here you can find documentation on how to use Town wars with other plugins.

# Events
### You can listen to multiple events
1.2.0+:
* WarDeclareEvent (Cancellable, Attacker and victim towns)
* WarEndEvent (Cancellable, War)

1.5.0+:
* WarJoinEvent (Cancellable, War, New town and isASide)
* NeutralityChangeEvent (Cancellable, town, is neutral)

# Methods

### WarManager
`WarManager.getInstance()`
 * .getWars() - returns `Set<War>`
 * .isNeutral(Town t) - returns boolean
 * .setNeutrality(boolean neutrality, Town town) - set neutrality to Town
 * .getTownWar(Town t) - returns War or null
 * .isInWar(Town t) - returns boolean

### War
Non-static class.
You can get wars from WarManager.

example: `War w = WarManager.getInstance().getTownWar(town);`

Use only public methods, don't use public variables. They will most likely be deleted in the update.

### Declare and end the war
Methods `WarManager.end()` and `WarManager.declare` do not contain neutrality checks. They simply perform their function.