# About the GameInfo file
This file will contain information that is relevant for the game as a whole. It also serves as a launching point to begin the loading of scenes.

# Properties
|name|description|
|---|---|
|engineVersion|The NPM version of this repo that this game will target (just put 1.0.0 here for now)|
|name|The name of the game (does not have to match the folder name)|
|info|Some information about the game, also a good place to put down credits for the people who worked on it|
|player|An arbitrary object, this object can be modified and evaluated against. A special property named `_` can be used for private variables not exposed to the user, all other properties will be visible to users through the UI.
|scenes|An array of folder names. The game boostrap itself off the scene that is first listed in this array|