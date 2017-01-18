# Directories

In this page, I will be merely going over the directories in `/mnt/minecloud` MineCloud uses.

## Root Directory

This is the root directory, formally known as `/mnt/minecloud`. This contains all the files MineCloud will use for it's servers, it is additionally mounted into containers under `/mnt/minecloud/`. Any files in this directory will be available to the container for access. Use this as you may.

## server

This directory just holds 2 sub-directories, "bukkit" and "bungee". In later development, this is planned to be used to allow other server types than Bukkit and Bungee.

`/mnt/minecloud/server`

#### bukkit

This directory is the sub-directory of `server`, and lists the folders for the mods.

#### $mod

All files in this directory are copied into the server-root of the server in the container. The container will call a shell script named `start.sh` in this folder (refer to the one provided in the `tools` folder), it must exist for the containers to function correctly. Additionally, a server.properties must exist specifying the server is in offline mode. In more recent Minecraft builds, it requires an eula.txt file to exist and with all but "eula=true" in it to start up.

`/mnt/minecloud/server/bukkit/$mod`

#### bungee

This directory is used for all the files required for the Bungee server.  Similarly to `bukkit`, all files in this directory are copied into the server-root of the bungee server and will call the `start.sh` script.

`/mnt/minecloud/server/bungee`

## plugins

The `plugins` directory is where all the plugins are stored, including MineCloud's. MineCloud's Bungee plugin is stored under `minecloud-bungee`, and the Bukkit plugin is stored under `minecloud-bukkit`.

`/mnt/minecloud/plugins`

#### $plugin-name

As the dollar sign would entail, this directory is subject to being a variable. If you do not recall, plugins have versions. MineCloud's plugins only have one, and it's `latest`. For other plugins, those may change.

`/mnt/minecloud/plugins/$plugin-name`

#### $version

If a plugin version is specified on a server/bungee type to be this one, all of the files in this directory (and the sub directories) will be moved to `plugins` folder on Bukkit, and the `nplugins` on Bungee. Any sub-directory here will be ignored. If you wish to have sub-directories, refer to the config section.

`/mnt/minecloud/plugins/$plugin-name/$version`

## configs

The `configs` directory is where all the configurations are stored for plugins; MineCloud does not utilize this in any of its modules. Simple as that.

`/mnt/minecloud/configs`

#### $plugin-name

The server will look in this directory if a plugin specifies it has a config here.

`/mnt/minecloud/configs/$plugin-name`

#### $version

This version is the version of the plugin, not a specific one for this plugin. All files and sub-directories are placed under the plugins directory in the server root (`/minecloud/plugins/$plugin-name`).

`/mnt/minecloud/configs/$plugin-name/$version`

## worlds

The `worlds` directory is where all the worlds are stored. MineCloud does not have any required worlds to exist.

`/mnt/minecloud/worlds`

#### $world-name

This directory contains all the world versions.

`/mnt/minecloud/worlds/$world-name`

#### $version

In this directory, all the world files are here. All files and directories are copied into the worlds folder under the server root (`/minecloud/$world-name`).

`/mnt/minecloud/worlds/$world-name/$version`

