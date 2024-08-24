## Manual
**mods.modrinth** _list of paths_

A list of .jar files to use as mods.

Example:
```nix
map pkgs.fetchurl [
  # Extended Hotbar
  {
    url = "https://github.com/DenWav/ExtendedHotbar/releases/download/1.2.0/mod-extendedhotbar-1.2.0-mc1.12.2.litemod";
    hash = "sha256-CyB7jypxXq41wAfb/t1RCsxaS8uZZjAl/h531osq0Fc=";
  }
]
```

## Modrinth

**mods.modrinth** _list of submodules_

List of mods to install from modrinth.

Example:
```nix
[
  # Mod Menu
  {
    projectId = "mOgUt4GM";
    version = "1.16.22";
    hash = "sha256-bYP08vpv/HbEGGISW6ij0asnfZk1nhn8HUj/A7EV81A=";
  }
]
```

**mods.modrinth.*.hash** _string_

The hash of the mod. Leave it empty to have nix tell you what to use.

**mods.modrinth.*.projectId** _non-empty string_

The ID of the mod on modrinth. To find it go to https://modrinth.com/mods and select the mod you want. The Project ID will be on the right.

*mods.modrinth.*.version* _non-empty string_

The version of the mod on modrinth. To find it go to https://modrinth.com/mods and select the mod you want. On the versions tab, copy the wanted version from the VERSION column.

## Curseforge

**mods.curseforge** _list of submodules_

List of mods to install from curseforge.

Example:
```nix
[
  # JEI
  {
    projectId = 238222;
    fileId = 3043174;
    hash = "sha256-nbwsDsjCiCH91dykh5CQiVAWB+4lwOhHDEPJ/QvRIFM=";
  }
]
```
**mods.curseforge.*.fileId** _unsigned integer, meaning >=0_

The ID of the file on curseforge. To find it go to https://www.curseforge.com/minecraft/mc-mods and select the mod you want. On the files tab, select the file you want. The last part of the URL will be the file's ID.

**mods.curseforge.*.hash** _string_

The hash of the mod. Leave it empty to have nix tell you what to use.

**mods.curseforge.*.projectId** _unsigned integer, meaning >=0_

The ID of the mod on curseforge. To find it go to https://www.curseforge.com/minecraft/mc-mods and select the mod you want. The Project ID will be on the right.
