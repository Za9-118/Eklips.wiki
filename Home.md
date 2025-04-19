Welcome to the Eklips wiki!

This wiki will show all documentation on the Sol Superset language and how to start using Eklips.
This is for developers looking to use Eklips to make games, if you are a user please go to the [User Manual](https://www.youtube.com/watch?v=dQw4w9WgXcQ&pp=ygUIcmlja3JvbGw%3D)

## Getting Started
Here is a basic guide to get started with using Eklips.

## Table of Contents
 1. [Setting up the data directory](#setting-up-the-data-directory)
 2. [Modifying basic assets](#modifying-basic-assets)
 3. [Where needed files are stored and their use](#where-needed-files-are-stored-and-their-use)
 4. [Wiki](https://github.com/Za9-118/Eklips/wiki)

## Setting up the data directory
In the base package of Eklips, the data directory is "eklips" which includes media, data, etc.. to modify the name, first rename the folder, and go to the `game.txt` file at the root which should look like:

```
Eklips 3.1.0-beta.1
eklips
```

The first line is the name of the game which will be shown in the titlebar and the name of the user data directory (`~/Za9118/Eklips Engine`).
The second line is the name of the package folder (`eklips`), if you rename the package folder you need to change this line to the new name.

## Modifying basic assets
Now that you have your package folder set up, you can go to the `media` folder inside. Inside is:

```
icon.png      // Picture of your game icon
null.png      // Unused image
load.mp3      // Sound that plays when the game is loading
click.mp3     // Unused click noise
gdev.png      // Picture of your logo
eklips        // Folder with Eklips icons
 | icon.png   // Eklips icon
 | ring.png   // Used for loading animation
 | eklips.png // Used for loading animation
sheet         // Folder for spritesheets images, data is in *../data/sheet*
 | player.png // Player spritesheet
```

In this folder you can modify any of these files to your liking.

## Where needed files are stored and their use
There are a lot of files in the base package that are needed to run Eklips. Here is a list of all of them and what they do:

```
<package folder>/data/scripts/UpdateGame.sol       // Is run every frame of gameplay. It updates all of the gameplay objects, such as the player, level, etc..
<package folder>/data/scripts/TransitionToGame.sol // Transitions the engine from menu mode, to gameplay mode.
<package folder>/default_save.json                 // The empty savefile that gets used when there is no savefile stored on the computer.
<package folder>/lang/en_US.json                   // English (United States) language pack. The game will crash if no language is found.
<package folder>/ver.txt                           // Eklips & game version. The first line is the version of the game, the second is the version of Eklips.
```

## Wiki Pages
Here are the pages for all the classes and namespaces for the Eklips language. More will be added soon.
 - [Eklips namespace](https://github.com/Za9-118/Eklips/wiki/Eklips-namespace)
  - [Eklips.Networking](https://github.com/Za9-118/Eklips/wiki/Eklips.Networking)
  - [Eklips.UI](https://github.com/Za9-118/Eklips/wiki/Eklips.UI)
  - [Eklips.Resource](https://github.com/Za9-118/Eklips/wiki/Eklips.Resource)
  - [Eklips.Console](https://github.com/Za9-118/Eklips/wiki/Eklips.Console)
  - [Eklips.Save](https://github.com/Za9-118/Eklips/wiki/Eklips.Save)
 - [Sol namespace](https://github.com/Za9-118/Eklips/wiki/Sol-namespace)