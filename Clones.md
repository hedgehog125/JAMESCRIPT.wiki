Having one enemy probably isn't enough. You probably want loads of them. So, how do you clone?

# Clone me

To clone the current sprite simply use `clone(<x>, <y>, <image>)`, you can also send it some data... `clone(<x>, <y>, <image>, <data>)`, and you can also give it a function and get a response... 

`functionForClone = function() {return me.x}`

`clone(<x>, <y>, <image>)`

**Note:** It's important that you name your function 'functionForClone' and it will be cleared after cloning, so you must redefine it every time.