Making modifications to the in-game UI for AoE2:DE is surprisingly simple, albeit a bit limited. It's mostly for changing locations of specific UI elements and changing the textures of them. But you can do some really creative things if you start digging into more specific elements.

# Hello World

Let's get straight into changing the in-game Main Menu.
1. Go to you widgetui folder, typically located at `C:\Program Files (x86)\Steam\steamapps\common\AoE2DE\widgetui`
1. (Make a backup of the entire folder)
1. There, find the file `dialogingamemenu.json` and open it in your favourite text editor (like [Visual Studio Code](https://code.visualstudio.com))
1. Find the line where it says (at the time of writing this is located at line 66 by default) ```"Text": "IDS_MAINMENU_TITLE",```
1. And change it to ```"Text": "Siege Engineer's Menu",``` then save it.
1. Make sure you make no typos, as this might result in the game crashing, the Main Menu never appearing or error messages interrupting or freezing the game.
1. Start the game and load a Standard Game, if you haven't done so already.
1. Open the Main Menu (Escape, F10 or the Scroll button at the top right by default)
1. The title where it normally says Main Menu (or equivalent to your language) will now state it's a "Siege Engineeer's Menu" If it doesn't please check that you don't have any other UI Mods enabled in the game.
1. Congratulations! You just finished your first Widget UI mod. If you made your changes while the game was running you might have noticed that any change you make is instantly reflected in the game. While this super convenient, take note that when saving changes with illegal values or something easily missed such as skipping a colon or quotation mark, it could crash your game, so be careful before hitting that save button.

## Coordinate System
AoE2:DE is marketed as a 4K remake of the original, for the UI this means that all coordinates are as if they are placed on a 3840 by 2160 canvas. The (0,0) point being at the top left corner, and the (3840, 2160) point at the bottom right.
```
0,0-----------------------    
  |                       |    
  |                       |    
  |                       |    
  |                       |    
  |-------------------3840,2160

```