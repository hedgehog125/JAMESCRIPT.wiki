## Getting started


# Setting up the server

The first thing you need to do is start a LAN server. I use python for this, as it makes it very easy...

1) Make sure you have python installed (get from: [here](https://www.python.org/))
2) Open the terminal (if you are on windows you will need to install it see: [here](https://www.quora.com/How-do-I-open-terminal-in-windows)) on other Operating Systems you should just be able to search for it.
3) Download the repo (I probably should have mentioned this earlier), if you download a zip make sure you extract it.
4) Use cd and ls to get to your downloaded repo. (ls to list the contents of the current directory and cd to go to other directories)
5) Run the following command: "python -m SimpleHTTPServer" (without the quotes), you can also specify a port by adding a number to the end. E.g: "python -m SimpleHTTPServer 7000" the default is 8000.

Your server is now running and set up, to get to it open a new tab and the server will have said something like this: Serving HTTP on <ip> port <port> ... simply put the ip and the port into the tab separated by ":". It will look something like this: <ip>:<port>.

**Note:** You may want to bookmark the tab as it will make things easier later.