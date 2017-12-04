Collision detection is very important in most games. So, how do you do it?

# Simple bounding box

The simplest form of collision detection in JAMESCRIPT (although, the code is part of Phaser) is the bounding box. It's simply a non-rotated rectangle around a sprite. It is not 100% accurate, as it can trigger when you aren't touching it. (it will detect a collision if you you touch transparent pixels)
It's very simple to do...
* First add `enableTouching()` to your init script.
* Whenever you need to detect collisions simply run `touchingSprite(<Sprite id>)` or `touchingClones(<Sprite id>)` to detect if it's touching clones.
**Note:** Make sure you have enabled touching on the other sprite and, if you're using touchingClones you have enabled it on all of the clones. (put it in their init script)

# Pixel perfect

Finally. This is something that has been puzzling me ages, but I've finally done it!
How to use it...
* First make sure that when you load any images that you want to perform pixel perfect collision detection on that they have a "scan" property and it is set to true. E.g: `{"id":"Character", "src":"duck.png", "scan":true}`
* Add `enableTouching()` to your init script.
**Note:** Make sure you have enabled touching on the other sprite and, if you're using touchingClones you have enabled it on all of the clones. (put it in their init script). Also make sure you have scanned all of the images that you will need to perform it on.
* Whenever you need to detect collisions simply run `colision.touchingSprite(<Sprite id>)` or `colision.touchingClones(<Sprite id>)` to detect if it's touching clones.

Try testing this. It should work, but it's slow. Enter `colision.lastColision.time` into the console and see what I mean. Sometimes it takes 0.02 seconds, which is way too long. This is because it's testing every pixel, so we need to change the resolution...

Change the collision bit to `colision.touchingSprite(<Sprite id>, null, 3)`. (or `colision.touchingClones(<Sprite id>, null, 3)`)  The null is the criteria (we'll cover it in a second) and the 3 is the resolution. By changing the resolution from 1 to 3 we're performing collisions on a canvas that is 3x smaller, so it will be faster.


# Criteria

Criteria is the second argument to all of these functions and it's basically just a function that decides whether or not to notice the collision.
It could be very useful in a game if you wanted to see if the player was touching a certain type of enemy.

Example...

`touchingClones("Enemies", function(hit){return hit.vars.type == 2}`
**Note:** You can do anything in the function, just as long as it returns true or false at the end.
