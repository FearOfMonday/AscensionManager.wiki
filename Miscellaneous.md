# Adding an option for instant unlock
If you design a mod with locked ascension levels, a nice gesture would be to add an option for players to instantly unlock these levels, in case they are only interested in playing on the higher levels. This can easily be done via two methods.

## Method 1: Mod Config
You can register your own button within your mod's config tab, which unlocks your ascension data whenever pressed. 
To unlock your data, you can call AscensionMod and use the following method:

`AscensionMod.unlockAscension("yourId");`

To set up a config button, read [BaseMod's Wiki Page](https://github.com/daviscook477/BaseMod/wiki/Mod-Badges) or have a look at some other mods' source code, like my [other mod](https://github.com/FearOfMonday/ExtraDifficulties/blob/master/src/main/java/ExtraDifficulties/ExtraDifficultiesMod.java).

## Method 2: Register your id to AscensionMod
If you don't know how or are too lazy to make your unlocking mechanism, you can register your id with AscensionMod.

`AscensionMod.registerAsUnlockable("yourId");`

This allows Ascension Manager to unlock your data in its config tab in the mod menu.