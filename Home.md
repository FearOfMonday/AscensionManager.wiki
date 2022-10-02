# How to use
First thing first, if you haven't for some reason, set up your mod in accordance with [BaseMod](https://github.com/daviscook477/BaseMod/wiki/Starting-Your-Mod).

Then in your receivePostInitialize method you can call AscensionMod to register some basic information.

```Java
@Override
public void receivePostInitialize() {
    //
    AscensionMod.addAscensionData(imagePath, id, name, ascensionText, locked);
    //
}
```
Parameters are:
- `imagePath` - Optional, path to an image in your mod folder. This image will be displayed next to your name in the player select menu. 
The size of the image needs to be 40x40 in order to be displayed correctly.
- `id` - This id is used to access your ascension data for later. The id can be anything as long as it is unique.
- `name` - Name for your ascension data set, which will be displayed in the character select menu and during your run. Preferably, this would be less than 20 characters, otherwise it will be displayed over numbers and stuff.
- `ascensionText` - A string array where your descriptions for each ascension level are stored. The size of this array determines how many levels your ascension data contains.
- `locked` - Optional, if set to true your ascension levels will be locked and you must win runs in order to unlock higher levels.

In order to access your data's selected level, you can use the following method:

`AscensionMod.getAscensionLvl("yourID")`

Most likely, you would use the above method in order to check an if statement, maybe something like if your chosen level is equal or higher than a certain number, in that case you can use the shorthand method instead:

```Java
if (AscensionMod.isLvlActive("yourId", intToCheck)) {
    //Do some logic, like adding another curse to the player at the start
}
```
You can also use `AscensionMod.getAscensionData("yourID")` to get the entire data if you for some reason would want it.