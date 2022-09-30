# Adding an option for instant unlock
If you design a mod with locked ascension levels, a nice gesture would be to add an option for players to instantly unlock these levels, in case they are only interested in playing on the higher levels. This can easily be added via two methods.

## Method 1: Mod Config
You can register your own button within your mod's config tab, which unlocks your ascension data whenever pressed. 
To unlock your data, you can call AscensionManager and use the following method:

`AscensionManager.unlockAscension("yourId");`

To set up a config button, read [BaseMod's Wiki Page](https://github.com/daviscook477/BaseMod/wiki/Mod-Badges) or have a look at some other mods' source code, like my [other mod]().

## Method 2: Register your id to AscensionManager
If you don't know how or are too lazy to make your unlocking mechanism, you can register your id with AscensionManager.

`AscensionManager.registerAsUnlockable("yourId");`

This allows Ascension Manager to unlock your data in its config tab in the mod menu.