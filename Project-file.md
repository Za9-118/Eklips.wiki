The project file (`game.json`) is a JSON file storing the metadata of a project, such as the main scene, scene used for loading, the project version, the Eklips version, the key entries in the game, the name of the game, the project directory, etc...

It also contains things that may manipulate the behavior of Eklips, such as the console blink rate, speed, the amount of UI layers (put in a range between -x to +x), and console command code or a pointer to an Eklips script (format: `{"cmd": {"mycmd": "@pointer=res://mycmdcode.ekl", ...}}`".

# Section 1: Basic data

### Property `/game_name`
This property is a string value of the name of the project, which will be displayed on the titlebar and will be the save directory; `~/<game_name>`.

### Property `/project-ver`
This property is a string value of the version of the project. It is just an aesthetic value.

### Property `/eklips-ver`
This property is a string value of the version of the engine that supports the project. It is just an aesthetic value for now since there is only one version.

# Section 2: Key inputs
The property `/keys` is a dictionary value with a structure. Every key in this dictionary is the name of the key entry (e.g. `moveup`), and the value is another dictionary with the values "`keys`", and "`holdable`".

The property `keys` is a list of characters (e.g. W, 1, `, etc..) that can trigger the key input.
The property `holdable` is a boolean that determines if it triggers several times if held down or not.

To use this in your code. call `engine.is_key_pressed(key_entry_name)`, this function will return a boolean if.. the key entry is pressed/held (depending on if `holdable` is on).

# Section 3: CVars
CVars (Command variables) serve a similar purpose to the Source engine's CVars. It is used for being able to store data in a way that wont get removed if a new scene is loaded (`engine.load_new_scene(path)`). Each entry in the dictionary `/cvars` is another dictionary, the key being the name of the CVar.

The value of each CVar is a dictionary with the type of the value (`int`, etc..), the default value and description.

### CVar `file_drops`
Type:    Bool
Default: False

Enable file drops.

### CVar `cheats`
Type:    Bool
Default: False

"Cheater!"
Aesthetic value. It does nothing unless coded to.

### CVar `can_fill_screen?`
Type:    Bool
Default: True

Allow the game to empty the screen.

### CVar `glbl_scripts`
Type:    List
Default: []

Paths of scripts that will be autoloaded into the engine singleton `engine`.

### CVar `directory`
Type:    List
Default: "eklips"

Directory for the game files.

### CVar `loading-scene`
Type:    String
Default: "root://internal/loading.scn"

Scene to be used for the loading animation.

### CVar `master-scene`
Type:    String
Default: "res://data/master.scn"

Scene to be loaded at the start.

### CVar `con`
Type:    Bool
Default: True

Enable the console.

### CVar `con_speed`
Type:    Integer
Default: 450 (* deltaTime)

The speed of the console dropdown.

### CVar `con_rate`
Type:    Integer
Default: 5 (times a second)

Blink rate of the console host.

### CVar `ui_labelpoolamount`
Type:    Integer
Default: 100

Amount of label objects in the label pool to be premade.

### CVar `ui_layers`
Type:    Integer
Default: 25

The layers the UI module has access to (negative and positive)

### CVar `icon_file`
Type:    String
Default: "res://media/icon.png"

The location of the image used for the project icon.

## How to use
To get a CVar value, use the function `engine.cvars.get(cvar_name, fallback=None)`.
To get the description of a CVar value, use the function `engine.cvars.get_description(cvar_name, fallback=None)`.
To set a CVar value, use the function `engine.cvars.set(cvar_name, data, default=None, description=None)`.

You can set a CVar value in the console, press the ` key and type in the in-game console: `sv_<name> <value>`
Alternatively, to get a CVar value, type in the console: `sv_<name>`.
To list all values in the console, type in the console: `sv_list`.

# Section 3. Console commands
Console commands can only be entered in the console. Every console is stored in this file, in the `/cmd` dictionary.

Every entry in this dictionary's key name is the name of the command (e.g. `{"cmd": {"echo": ...}}` -> `echo arg1`), and the value is the script/pointer to run. 1 value is passed to this script, `args`, which are the arguments of the command when ran