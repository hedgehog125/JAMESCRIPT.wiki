# What's the rate of a main script?

60 times a second.
However, on some devices requestAnimationFrame aims for 30 FPS, to help the script run at the right speed "doubleScripts" becomes true. This means that when the scripts are run they are run twice.

If you find for whatever reason that your scripts don't work when run like this, simply...

Put `doubleScriptsAllowed = false` in the file you use to define your "Assets".
This will alert the user that the game won't work and prevent them from playing.