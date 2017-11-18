# Adding sprites

Your whole game is defined in the JSON, so that's where we will be adding our sprite.

1) Start by adding a new property to Assets called "sprites" (if you haven't already added it).
2) It's an array so put in some square brackets [].
3) The sprites are objects so put in some curly brackets {}.
4) Add the following properties...
    * "x" : `<whatever x position>`
    * "y" : `<whatever y position>`
    * "id": `<an id for the sprite>`
    * "cos": `<the id for the image that the sprite will use>` (see [here](https://github.com/hedgehog125/JAMESCRIPT/wiki/Adding-costumes))

So for an example:
`{"x":100, "y":100, "cos":"Fade_Dot", "id":"Dot"}`

And reload...

Nothing.
There are two reasons why... 
1. The sprite is black and the background is black.
2. The sprite isn't showing.

# Why is it not showing?

JAMESCRIPT works in game states to help you organise your sprites.
A sprite will hide if it isn't given a init script for the state because it knows that it isn't active then.
So, we have to make a reset script...
`{"scripts":{"init":[{"code":function() {Game.stage.backgroundColor = "#FF0000" // Set the background colour}, "stateToRun":["game"]}]},"x":100, "y":100, "cos":"Fade_Dot", "id":"Dot"}`

And reload...

# Why hasn't the background changed?

Type "state" into your console...
See how it's [], and [] is not equal to ["game"] (in "stateToRun"). So we need to set the gameState...
Add a new property in Assets called "prescript" with the value of a function containing the following code...

`Game.stage.backgroundColor = "#FF0000" // Set the background colour`

`state = ["game"]`

Now set the code on the init script for the sprite to null, as the background colour change is in the prescript now...
`{"scripts":{"init":[{"code":null, "stateToRun":["game"]}]},"x":100, "y":100, "cos":"Fade_Dot", "id":"Dot"}`

You probably want your sprites to do something, so have a look at [this](https://github.com/hedgehog125/JAMESCRIPT/wiki/Scripts-for-sprites).
