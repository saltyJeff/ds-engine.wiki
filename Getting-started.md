# Folder structure
Everything is loaded through AJAX so you're either going to need a web server to be able to test your game. I recommend either `live-server` from npm, or the `http.server` module from Python.

Create a folder to be hosted by the web server, and label it with your game. General folder structure:
```
game_name/
  info.yml
  scene1_name/
    character_image.png
    background.png
    info.yml
    character1.yml
    character2.yml
  scene2_name/
    info.yml
    character1.yml
    character2.yml
  scene3_name/
    info.yml
    character1.yml
    character2.yml
```
## Terminology
This wiki will refer to the `info.yml` file within the root directory as the GameInfo file

The `info.yml` within each scene directory will be called the SceneInfo file

Every `[character name].yml` file within the scene directory will be called CharacterInfo files