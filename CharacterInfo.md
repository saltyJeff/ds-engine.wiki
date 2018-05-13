# About CharacterInfo
Each character is a finite state machine, made up of states. Every state will provide some dialog, and then provide options for the user to transition to another state.
# Properties
|name|description|
|---|---|
|name|The name of the character (does not need to match the name of the file)|
|img|An image to use as the character's portrait. If it is not absolute it will be resolved relative to the scene folder|
|states|An array of states for the character (see below). If no state is specified the character will default to a state named START|
# States
Each state represents what a character is currently "doing"
## Properties
|name|description|
|---|---|
|dialog|Either a string or an array of strings. If the dialog is a `string[]`, each element will be displayed one by one with a continue button separating each|
|init|Arbitrary JS to execute when this state is entered for the first time|
|eval|Arbitrary JS to execute when this state is entered|
|img|An image to change to when the character changes to this state. If not absolute this will be resolved relative to the scene URL|
|audio|Audio to play when the character changes to this state|
|options|An array of Options for the player (see below).
# Options
Each option represents a possible state transition for the character. These are presented to the user once the state's dialog is finished
## Properties
|name|description|
|---|---|
|text|The text to label this option with|
|conditional|Optional arbitrary JS that resolves to either true/false. If true this option will be presented and if false this option will be hidden|
|eval|Arbitrary JS to execute once this option is taken|
|goto|A jump point in GOTO notation (see below)|
# GOTO notation
The `goto` property resolves to a jump point in GOTO notation (yes I was an assembly programmer). A `goto` resolves from most local to least local, with levels separated by dots.
## GOTO Resolution (code)
1. Split the GOTO statement by dots, label the tokens **first**, **second**, **third** in that order.
2. If there is a state on this character with the value of **first**, transition to that state
3. Else if there is a character in this scene with the value of **first**, transition to that character
    1. If the new character as a state with the value of **second**, transition to that state
4. Else if there is a scene with the value of **first**, transition to that scene
    1. If the new scene has a character with the value of **second**, transition to that character
    2. If the new character has a state with the value of **third**, transition to that state

## GOTO Resolution (examples)

|goto property|resolves to|
|---|---|
|character|Resolves to the character named **character** in this scene|
|character.state|Resolves to the character named **character** in this scene and jumps to its state **state**|
|scene.character.state|Resolves to the character named **character** in the scene **scene** and jumps to its state **state**|