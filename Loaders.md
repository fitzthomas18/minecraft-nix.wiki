## Forge

**forge.hash** _string_

The hash of the forge version. Leave it empty to have nix tell you what to use.

**forge.version** _null or non-empty string_

The version of forge to use. See the available versions here: https://files.minecraftforge.net/net/minecraftforge/forge/

_Example: 14.23.5.2855_

## Fabric

**fabric.hash** _string_

The hash of the fabric version. Leave it empty to have nix tell you what to use. 

**fabric.version** _null or non-empty string_

The version of fabric to use. You'll most likely want the latest version from https://github.com/FabricMC/fabric-loader/releases

_Example: 0.12.5_

## Liteloader

**liteloader.hash** _string_

The hash of the liteloader version. Leave it empty to have nix tell you what to use. 

**liteloader.url** _null or non-empty string_

The URL to download liteloader from. To find it go to https://www.liteloader.com/download and copy the URL of the jar file. 

_Example: http://jenkins.liteloader.com/job/LiteLoaderInstaller%201.12.2/lastSuccessfulBuild/artifact/build/libs/liteloader-installer-1.12.2-00-SNAPSHOT.jar_