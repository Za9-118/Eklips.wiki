Welcome to the Eklips wiki!

This wiki will show all documentation on the Scripting language and how to create a project using Eklips.
This is for developers looking to use Eklips to make games.

## Getting Started
Here is a basic guide to get started with using Eklips.

## Table of Contents
 1. [Setting up the project](#setting-up-the-project)
 2. [Modifying basic assets](#modifying-basic-assets)
 3. [Where needed files are stored and their use](#where-needed-files-are-stored-and-their-use)
 4. [How Eklips works](#how-eklips-works)
 5. [Wiki](https://github.com/Za9-118/Eklips/wiki)

## Setting up the project
In the base package of Eklips, the project directory is "eklips" which includes media, data, etc.. to modify the name, first rename the folder, and go to the `Data.py` file at the root of the engine which should look like:

```
import json, sys
from classes import CV

ignore_dirparam = False
try:
    project_file = sys.argv[1]
except:
    project_file = "eklips/game.json"
if "--ignore-dirparam" in sys.argv:
    ignore_dirparam = True

game_bdata     = 0
data_directory = 0
game_name      = 0
cvars          = 0
def _init():
    global project_file,game_bdata,data_directory,game_name,cvars
    game_bdata     = json.loads(open(f"{project_file}").read())
    cvars          = CV.CvarCollection()
    cvars.init_from(game_bdata["cvars"])
    if ignore_dirparam:
        data_directory = "/".join(project_file.split("/")[:-1])
        cvars.set("directory", data_directory, data_directory, "directoryParameterModifiedByExecuteParam")
    else:
        data_directory = cvars.get("directory")
    game_name      = game_bdata["game_name"]
    return cvars
```

The variable "project_file" is the location of the `game.json` file in your project folder.
If you change the project folder's name, you need to edit the value `cvars > directory > default` in `game.json` to match.

## Modifying basic assets
Now that you have your project folder set up, you can go inside of the folder. Inside is:

```
game.json     // Project metadata, read about it here: https://github.com/Za9-118/Eklips/wiki/Project-file
icon.png      // Picture of your game icon
load.mp3      // Sound that plays when the game is loading
eklips        // Folder with Eklips icons
 | icon.png   // Eklips icon
 | ring.png   // Used for loading animation
 | eklips.png // Used for loading animation
```

In this folder you can modify any of these files to your liking to change the behavior of the app.

## Where needed files are stored and their use
There are 2 files in the base package that are needed to run Eklips. Here is a list of all of them and what they do:

```
<package folder>/base_save.json                    // The empty savefile that gets used when there is no savefile stored on the computer.
<package folder>/game.json                         // This file stores all data, such as the main scene, scene used for loading, the project version, the Eklips version, the key entries in the game, the name of the game, the project directory, etc...
```

## How Eklips works
Eklips is a Node-based game engine, where Nodes are the building blocks and Scenes are your canvas. A Scene is a hierachy of Nodes, where Nodes have parents and children. The children can have properties relative to their parents, such as position.
Eklips loads projects using the project file specified in [Data.py](https://github.com/Za9-118/Eklips/blob/bfdca9cb3ec96bc5ca09ef9dddd193192ef07271/src/Data.py#L8), and determines its behavior, name, savefile, etc etc using this JSON file.
Eklips also has Resource objects, a Resource may store, say, an Image, a sound effect, a Script, or a video.
All of these use the Object class as a base. Although this doesn't have any use.

## Wiki Pages
Here are the pages for all the classes for the Eklips engine.
 - [Scripting](https://github.com/Za9-118/Eklips/wiki/Scripting)
 - [Using the editor](https://github.com/Za9-118/Eklips/wiki/Using-the-editor)
 - [Using Resources](https://github.com/Za9-118/Eklips/wiki/Using-Resources)
 - [Classes & Functions](https://github.com/Za9-118/Eklips/wiki/Classes-&-Functions)
 - [Project file](https://github.com/Za9-118/Eklips/wiki/Project-file)