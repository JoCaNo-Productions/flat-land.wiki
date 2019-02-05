Attribute modifiers are Flatland's way to change an attribute of a champion in a certain way for a certain amount of time. To keep the explanation simple, I will discuss modifiers to health, but it applies to mana, health regen, speed, etc.

An example of a modifier is a health buffer that lasts for three turns then goes away. If the champ gets damaged with that buffer, then the champ's actually health remains the same (unless damaged more than the buffer amount). An example that is *not* a modifier is a health *boost* or a health potion. The difference is that the health is that the health added is permanent with the potion while it is only temporary with the health buffer. To add permanent health with a potion, just add the amount directly to the `health` variable.

How are modifiers created and applied to attributes? A modifier is a class that has a few variables, including

* `priority`
* `mod()`
* `turn()`
* `lifetime`
* `last_action()`
* `inverse()` TODO: add to `mods.py`. `inverse()` is used to figure out the amount to change `player._health` by given that you don't want to change it directly by `damage` amount, e.g. if `player.health == 1.5*player._health` then the damage applied is `player._health -= damage / 1.5`.

We'll get to priority and the others in a moment. The `mod()` attribute is the main part of modifiers. It receives a value (like the original health) and returns a new value (original + 100 hp). Each champion has an attribute dictionary (`DarkAtKnight.attrs`) that gets assigned to a player's champion at the start of the game (`player1._health = DarkAtKnight.attrs['health'] # ~300 hp`) (Notice the underscore in `._health`). The player has a list of modifiers for that attribute (`player1.mods['health'] # this is a list of modifiers`) that each have a `.mod()` function. When you access the player's health using `player1.health` (no underscore) the modifiers are applied one after the other on the original value (`health1 = Mod1.mod(player._health); health2 = Mod2.mod(health1); ...`) and returned as the final value (`player.health == healthXX`).

TODO: And I will keep going soon.

This goes to the next point. what to do about linear mods (X3) how do you damage health while still using the mod?