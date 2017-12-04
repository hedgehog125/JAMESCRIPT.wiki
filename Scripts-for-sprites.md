# Giving your sprites scripts

There are two different types of scripts for sprites: init, and main.

Init scripts are run when the game state changes, and also tells JAMESCRIPT that a sprite is active during a state so it's shown.
Main scripts are run 60 times a second (see [this](https://github.com/hedgehog125/JAMESCRIPT/wiki/Main-scripts-rate)) and 99% of the time are used in combination with a init script.

# Create a script

Init scripts go in sprite/"scripts"/"init", it's an array so you can have more than one.
Main scripts go in sprite/"scripts"/"main", it's an array so you can have more than one.

Script structure:
`{"code":<function>,"stateToRun":<gamestate>}`

Example...
`{"init": [{"code": function(){console.log("State just became ['game']") },"stateToRun": ["game"]}], "main": [{"code": function(){console.log("State ['game'] is currently running...") },"stateToRun": ["game"]}]}`


# Making your sprites do stuff

I'm assuming you have knowledge of [Phaser](https://phaser.io/), if not you might want to have a look in the "learn" section.

JAMESCRIPT behaves very much like Phaser, but there are also a few bits and pieces to make things easier.
So you can do things like this...
`me.x = 100`
`me.y = 140`
`me.loadTexture("Bat")`
ect.

# Me

Although, you actually use `me`. You will probably use it a lot when you make your game, as you will use it when you move a sprite or whatever.
Use it in a script, it's so you can make the sprite with the script do something. It is also very useful with clones.
