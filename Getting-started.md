## Getting started


# Setting up the server

The first thing you need to do is start a LAN server. I use python for this, as it makes it very easy...

1) Make sure you have python installed (get from: [here](https://www.python.org/))
2) Open the terminal (if you are on windows you will need to install it see: [here](https://www.quora.com/How-do-I-open-terminal-in-windows)) on other Operating Systems you should just be able to search for it.
3) Download the repo (I probably should have mentioned this earlier), if you download a zip make sure you extract it.
4) Use cd and ls to get to your downloaded repo. (ls to list the contents of the current directory and cd to go to other directories)
5) Run the following command: "python -m SimpleHTTPServer" (without the quotes), you can also specify a port by adding a number to the end. E.g: "python -m SimpleHTTPServer 7000" the default is 8000.

Your server is now running and set up, to get to it open a new tab and the server will have said something like this: `Serving HTTP on <ip> port <port> ...` simply put the ip and the port into the tab separated by ":". It will look something like this: `<ip>:<port>`.

**Note:** You may want to bookmark the tab as it will make things easier later.

# Setting up JAMESCRIPT and Phaser

1) Create a file in the repo called "index.html".
2) Open the file you just made.
3) Give the webpage a title.
4) Add a "p" element with the id of "game". (This will be where the game canvas will be placed. 
5) Load the following scripts: (in this order)

  * phaser.min.js
  * main.js
  * jamescript.js

**Note:** Phaser and JAMESCRIPT are in "assets/scripts", I recommend that you put main.js in there too.

If you go back to your webpage and reload you will notice there still isn't anything there. But, if you open the JavaScript console you should have an error: "Uncaught Error: JAMESCRIPT: Fatal Error: Assets has not been defined."

So, as the error suggests you need to define "Assets"...

`Assets = {

}`

And reload...

Yay! We got a different error!

Define 'scripts'...

`Assets = {
    "scripts": []
}`

And reload...

Ooh, a different way the error got to us!
(JAMESCRIPT displays errors in alert boxes to make it less impossible to debug on mobiles and tablets.)

# What's happening here?

When JAMESCRIPT first starts it has to decide whether to use the canvas or WebGL rendering. On tablets and mobiles WebGL is often slower than the canvas, so JAMESCRIPT needs to use the canvas then. But on computers WebGL is faster, so it's best to use it then.

It decides by having some sprites and then measuring the FPS, the problem is, there aren't any textures for the speedtest sprites.

So, let's load a texture...

`Assets = {
    "imgs": [
        {
            "id": "FadeDot",
            "src": "fade.png"
        }
    ],
    "scripts": []
}`

**Notes:** 
When you add a new texture you can remove this asset, just make sure that the file remains.
The fade.png image is already in assets/imgs, that's why you don't need to paint it.


And reload...

Yay, no error!

But, the page is too long and has a scroll bar. So, let's add some css:

`<p hidden id="game" style="position: absolute;
    top:0;
    bottom: 0;
    left: 0;
    right: 0;
    margin: auto;
"></p><br>`

Replace your existing gameFrame element with this, also note that the GameFrame is hidden. This is so that JAMESCRIPT will only show it when it's ready.

And reload...

All fixed.

Now, you probably want to make some sprites. Click [here](https://github.com/hedgehog125/JAMESCRIPT/wiki/Adding-sprites) for a tutorial on making sprites.