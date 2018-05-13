# About SceneInfo
In this file you will define a "scene". Scenes can be thought of a room, with any number of characters. Scenes are lazy-loaded from the game, but will eagerly load all characters within once they are selected. 

NOTE: A scene cannot be used if it is not part of the "scenes" array in GameInfo

# Properties
|name|description|
|---|---|
|name|The name of the scene, it will be displayed to the user|
|background|An image to use as the background of the scene. If the specified URL is not absolute it will be resolved relative to the scene's folder|
|audio|A sound to use as background audio for the scene|
|characters|An array of character names. The scene will by default play the first character in this array. The engine expects that a corresponding `character_name.yml` will be found in the scene folder for each `character_name` in this array|
|init|Arbitrary JS code to execute on the first time this scene is entered|
|eval|Arbitrary JS code to execute every time this scene is entered|