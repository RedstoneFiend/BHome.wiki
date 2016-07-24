![Header Image](http://chrisbot.net/img/plugins/bhome/header.png)

Boomerang Home is part of a series of plugins designed to let you pick the functionality you want from the Boomerang suite of plugins.

== Features ==

Only the good parts.

* Versions 1.8.x and 1.9
* Players may set, teleport to and remove named home location.
* Maximum homes may be set by permission. 
* Configurable teleporting message.
* Homes are saved in individual player files.

== Related Plugins ==

[[http://dev.bukkit.org/bukkit-plugins/bspawn/|{{http://dev.bukkit.org/media/images/84/265/Button.png|Boomerang Spawn}}]][[http://dev.bukkit.org/bukkit-plugins/bextra/|{{http://dev.bukkit.org/media/images/84/264/Button.png|Boomerang Extra}}]]
[[http://dev.bukkit.org/bukkit-plugins/boomerang-transfer/|{{http://dev.bukkit.org/media/images/84/420/Button.png|Boomerang Transfer}}]]

== Installation and Configuration ==

Place BHome.jar in your plugins folder and then reload or restart the server. It is recommended that you test and configure any plugin on a test server. BHome is preconfigured to allow each player 5 homes.

=== Macros ===

The player teleport message may be customized in config.yml.

**&x** - color code where x is the color code.

{{http://dev.bukkit.org/media/images/84/160/mc-colors.gif|Minecraft Color Codes}}

=== config.yml ===

Strings can be a challenging thing to enter into a config.yml. It is recommended you use single quotes ( ' ) around strings with other than alpha-numeric content such as formatted messages. 

Mac users may find it troubling to use double quotes as TextEdit tends to automatically alter closing quotes which won't play with YAML. To get around that, copy and paste quotes.

; max_homes
: The default maximum number of homes a player may set. If using a permissions plugin that supports groups and per-player permissions, you may set the number of homes per group using permission **bhome.max.x** where x is the maximum number of homes for the group or player.

; teleport_message
: This message is displayed to the teleporting player when the home command is used. If this entry is empty, no message will be displayed to the player.\\\\
Example: ##teleport_message: '&eWoosh...'##

== Commands ==

; sethome
: Set player's named home. The name may consist of A-Z and 0-9. If name is omitted, displays existing homes.\\\\
Usage: ##sethome [name]##\\
Permission: bhome.home

; delhome
: Delete player's named home. If name is omitted, displays existing homes.\\\\
Usage: ##delhome [name]##\\
Permission: bhome.home

; home
: Teleport to named home. If name is omitted, displays existing homes.\\\\
Usage: ##home [home]##\\
Permission: bhome.home

; bhome
: Boomerang Home administrative command.\\\\
Usage: ##bhome [ver[sion] | reload | max [number]]##\\
Permission: bhome.admin\\\\
Examples:\\
/bhome ver - Displays Boomerang Home's version.\\
/bhome reload - Reloads config.yml.\\
/bhome max 10 - Sets default maximum homes to 10\\
/bhome max - Displays current default maximum number of homes.

== Permissions ==

bhome.admin - allow admin commands

bhome.home - allow all home commands for players (sethome, delhome, home)

bhome.* - combines admin and home permissions above

bhome.max.# - allow player or group to set # homes. Overrides config.yml

bhome.unlimited - allow player or group to set unlimited homes

