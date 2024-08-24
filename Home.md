Welcome to the minecraft-nix wiki!

# Options

**minecraft.version** _non-empty string_

The version of minecraft to use.

_Example: 1.18_

**cleanFiles** _list of non-empty strings_

Files and directories relative to the game directory to delete on every startup. Defaults to the "mods" folder.

```[ "config" "mods" "resourcepacks" "options.txt" ]```

**extraGamedirFiles** _list of submodules_

Extra files to symlink into the game directory.

**extraGamedirFiles.*.path** _non-empty string_

Where to link the file, relative to the game directory.

_Example: config/something.cfg_

**extraGamedirFiles.*.source** _path_

Path to the file to be linked.



