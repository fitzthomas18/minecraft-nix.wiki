# Curseforge
**modpack.curseforge.fileId** _unsigned integer, meaning >=0_

The version ID you want to install. To find it go to https://www.curseforge.com/minecraft/modpacks and select the modpack you want. On the files tab, select the file you want. The last part of the URL will be the file's ID.

_Example: 3590506_

**modpack.curseforge.hash** _string_

The hash of the modpack. Leave it empty to have nix tell you what to use.

**modpack.curseforge.projectId** _null or unsigned integer, meaning >=0_

The ID of the modpack you want to install. To find it go to https://www.curseforge.com/minecraft/modpacks and select the modpack you want. The Project ID will be on the right.

_Example: 256289_

# Feed The Beast

**modpack.ftb.hash** _string_

The hash of the modpack. Leave it empty to have nix tell you what to use.

**modpack.ftb.id** _null or unsigned integer, meaning >=0_

The ID of the modpack you want to install. To find it go to https://www.feed-the-beast.com/modpack/ , select your modpack and hover over the title. You'll find a string like "Identifier: xx".

_Example: 25_

**modpack.ftb.version** _unsigned integer, meaning >=0_

The version ID you want to install. To find it go to https://www.feed-the-beast.com/modpack/ , select your modpack, go to the versons tab and hover over the version. You'll find a string like "VersionId: xxxx".

_Example: 123_
