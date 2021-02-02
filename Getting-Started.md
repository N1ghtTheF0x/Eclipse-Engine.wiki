# Getting Started
## 1. Cloning
First, you should clone this repository by using Git or Github Desktop
## 2. Create the "Init-Script"
Go into the folder `<root>/src/game/` and create an `init.js` file. Write this into the file:
```js
module.exports = function(game)
{
    alert("Hello World");
}
```
Congratulations! You've created your first game, _kinda_. The first parameter contains the [EGame](https://github.com/N1ghtTheF0x/Eclipse-Engine/blob/main/src/game.js) object which includes everything you need to create your game. Have fun coding!