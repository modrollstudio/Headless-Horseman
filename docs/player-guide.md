# Player guide

The Headless Horseman is a Halloween boss: a headless rider on a black horse who comes at midnight in October,
with a rusted sword and his burning head. Critfall rolls all of his dice.

## What changes when I install the Headless Horseman?

- On October midnights he may ride in near a player, and on Halloween he comes at every midnight.
- Beat him for his head, a lantern you can wear, and one or two of his other rewards.
- Nothing else in the world changes.

## What do I need to play?

- Minecraft 1.21.1 with NeoForge, or with Fabric and Fabric API.
- [Critfall](https://modroll.studio/mods/critfall/docs) 0.2.19 or newer, and GeckoLib 4.9.3 or newer.
- The mod on the server and in your own game.

## How do I find him?

- He comes at midnight in the Overworld, by the server's real date: at every midnight on 31 October, and with a
  10% chance at each midnight in the rest of October.
- He appears near a random player standing under the open sky, not one in creative or spectator. Only one comes
  at a time.
- If he is still alive at sunrise, he rides off.
- At any time, a spawn egg or `/summon critfall_horseman:horseman` brings him. Brought by day, he stays.

## What happens in the fight?

- He has 150 health and Armor Class 15, and his Gallows Steed 80 and 13. Fire hurts neither of them.
- His sword hits add fire damage while he has his head. Armor makes him miss more, but doesn't soften a hit
  that lands.
- He charges on his steed. Fail a Dexterity save and you are knocked down.
- He throws his head in a line of fire. A Dexterity save halves the damage.
- The thrown head lands as an item. Pick it up and right click to throw it to a friend. Without it he has no
  fire and rides straight for whoever holds it. Dropped in water or lava, it goes back to him.
- Crowd him or stand behind him and his sword sweeps around him.
- Kill his steed and he fights on foot.

## What does he drop?

One set of rewards drops at his body, for the whole party:

- **The Horseman's Head**, always. Wear it as a lantern. H lights it or puts it out, and once a day B breathes a
  cone of fire; a Dexterity save halves it.
- One of these, each as likely: the **Rusted Executioner's Sword**, which crits on a 19 or 20; **The Last
  Hangman's Rope**, which three times a day bursts ropes from the ground where you aim, holding in place anyone
  who fails a Strength save; or **Horseman's Treats**, three a day, each with a d6 effect.
- A 25% chance of one more of the two that didn't drop.

Charges come back at dawn.

## Which keys and commands do I use?

- **H** lights the worn head or puts it out. **B** breathes fire. Both are in the controls under Headless
  Horseman.
- There are no player commands.

## How does the Horseman work with the other Modroll mods?

- [Critfall](https://modroll.studio/mods/critfall/docs) rolls every attack, save and reward roll. The Horseman
  needs it.
- [Checks](https://modroll.studio/mods/checks/docs): your saves against his charge and his fire use your
  character's Dexterity.
- [Initiative](https://modroll.studio/mods/initiative/docs): he and his steed never join its encounters, so he
  fights in real time.

## Can I change the rules?

The server's owner sets them in `config/critfall_horseman/critfall_horseman.json`, or in game from the mod
list (Mod Menu on Fabric). Every part of the fight and every reward has its own switch. Your own game's file
turns his fog, camera shake and smoke on or off. See [reference](reference.md).

## Where can I read more?

- [Reference](reference.md): his stats, every save, the rewards in full, and the config keys.
