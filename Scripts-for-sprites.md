# Giving your sprites scripts

There are two different types of scripts for sprites: init, and main.

Init scripts are run when the game state changes, and also tells JAMESCRIPT that a sprite is active during a state so it's shown.
Main scripts are run 60 times a second (see [this](-URL-)) and 99% of the time are used in combination with a init script.