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
import json

data_directory = "eklips"
game_name      = "Eklips 4"
game_bdata     = json.loads(open(f"{data_directory}/game.json").read())

def mod_data(dir,nam):
    global game_bdata,game_name,data_directory
    game_name      = nam
    data_directory = dir
    game_bdata     = json.loads(open(f"{data_directory}/game.json").read())
```

The variable "game_name" is the name of the game which will be shown in the titlebar and the name of the user data directory (`~/Eklips 4`).
The variable "data_directory" is the name of the project folder (`eklips`), if you rename the project folder you need to change this variable to the new name otherwise Eklips will crash.

## Modifying basic assets
Now that you have your project folder set up, you can go to the `media` folder inside. Inside is:

```
icon.png      // Picture of your game icon
load.mp3      // Sound that plays when the game is loading
eklips        // Folder with Eklips icons
 | icon.png   // Eklips icon
 | ring.png   // Used for loading animation
 | eklips.png // Used for loading animation
```

In this folder you can modify any of these files to your liking.

## Where needed files are stored and their use
There are 2 files in the base package that are needed to run Eklips. Here is a list of all of them and what they do:

```
<package folder>/base_save.json                    // The empty savefile that gets used when there is no savefile stored on the computer.
<package folder>/game.json                         // This file stores all data, such as the main scene, scene used for loading, the project version, the Eklips version, the key events in the game.
```

## How Eklips works
Eklips is a Node-based game engine, where Nodes are the building blocks and Scenes are your canvas. A Scene is a hierachy of Nodes, where Nodes have parents and children. The children can have properties relative to their parents, such as position.
Eklips also has Resource objects, a Resource may store, say, an Image, a sound effect, a Script, or a video.

## Wiki Pages
Here are the pages for all the classes for the Eklips engine.
 - [Scripting](https://github.com/Za9-118/Eklips/wiki/Scripting)
 - [Using the editor](https://github.com/Za9-118/Eklips/wiki/Using-the-editor)
 - [Using Resources](https://github.com/Za9-118/Eklips/wiki/Using-Resources)
 - [Classes & Functions](https://github.com/Za9-118/Eklips/wiki/Classes-&-Functions)