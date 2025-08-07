To start scripting in Eklips, attach a file (".ekl" or any other text format) in a Node.

A script file consists of Python code with a function called `_onready(self)`, which, as the name implies, is called when the Node is initialized and ready. And a function called `_process(self, delta)`, which runs every single frame. They both have one argument, that is the Node that you are attached to. A script also has every function and Node class in the [Eklips singleton](https://github.com/Za9-118/Eklips/blob/main/src/classes/singleton.py) available under the name `engine`.

The script has access to every variable and property the Node has.

To see how to use the functions from Eklips and the Node your script is attached to, go to [Classes & Functions](https://github.com/Za9-118/Eklips/wiki/Classes-&-Functions)