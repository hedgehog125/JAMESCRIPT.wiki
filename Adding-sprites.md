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