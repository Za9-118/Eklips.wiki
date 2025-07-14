To start scripting in Eklips, attach a file (".ekl" or any other text format) in a Node.

A script file consists of Python code with a function called `_onready()`, which, as the name implies, is called when the Node is initialized and ready. And a function called `_process()`, which runs every single frame. They both have one argument, that is a dummy. It has nothing of value. A script also has every function and Node class in Eklips available.

The script has a variable available to it, called `myself`. This variable is the Node class that the script is attached to. You can get it's parent from `myself.parent`.

To see how to use the functions from Eklips and the Node your script is attached to, go to [Classes & Functions](https://github.com/Za9-118/Eklips/wiki/Classes-&-Functions)