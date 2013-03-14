Grief Configuration Guide
====

Grief prevention is a side feature of CreeperHeal. It can be completely deactivated by setting every grief feature to false in every world, as it is by default. There are only world-wide settings, except for the *log-warnings* option in the main advanced.yml file.

* **prevent-fire-spread**: Prevent the fire from spreading, or from being started by lava.
* **warn**: Send a message to players commiting an infraction, and warn OPs about it.
* **block**: Prevent the player from commiting the infraction.
    * **TNT**: Placing TNT blocks.
    * **PvP**: Hitting (or shooting or throwing a potion) another player.
    * **spawn-eggs**: Using eggs to spawn monsters.
    * **blacklist**: Placing any of the blocks defined in the blacklist.
    * **lava**: Emptying a bucket of lava.
    * **flint-and-steel**: Using flint-and-steel.
* **blacklist**: List of forbidden blocks. Only effective if *warn->blacklist* or *block->blacklist* is set to true.

    The format to enter a block is ID:DATA, with the data being optional. The values are separated by comas. If no data is specified, then all data values are included. For example, to block dirt, all types of wool, normal logs and birch logs : 3, 35, 17:0, 17:2

***

You can also edit the messages sent to players when they commit an infraction (for example to translate them). Those messages are found in the messages.properties file, in the CreeperHeal folder.


You have a few variables to help you out :

**{WORLD}** : the world in which the action took place/the player is.

**{PLAYER}** : the player concerned (the one who did the action)

**{BLOCK}** : the block concerned (for example if the player placed a blacklisted block)

**{TARGET}** : the target player, or the owner of the trap

**{MOB}** : the mob concerned (for example if the player tried to spawn a mob)

**{AMOUNT}** : a number, can be a price, or a max number of traps.

**{RED}{GREEN}{BLUE}{BOLD}**, etc... : text formatting. Anything defined in bukkit's [ChatColor](http://jd.bukkit.org/rb/apidocs/org/bukkit/ChatColor.html) will be recognised.



**WARNING! If you use an inappropriate variable (for example {MOB} when a player places TNT), the plugin will fail with a NullPointerError!**



* **block-flint-and-steel-player** : message to the player who tried to use flint-and-steel in a world where it was blocked
* **block-place-blacklist-player** : message to the player who tried to place a blacklisted block
* **block-spawn-eggs-player** : message to the player who tried to spawn a mob in a world where it was blocked
* **block-lava-player** : message to the player who tried to place lava in a world where it was blocked
* **block-TNT-player** : message to the player who tried to place TNT in a world where it was blocked
* **block-pvp-player** : message to the player who tried to hit another player in a world where it was blocked
* **block-flint-and-steel-admin** : message to the admin when a player tried to use flint-and-steel in a world where it was blocked
* **block-place-blacklist-admin** : message to the admin when a player tried to place a blacklisted block
* **block-spawn-eggs-admin** : message to the admin when a player tried to spawn a mob in a world where it was blocked
* **block-lava-admin** : message to the admin when a player tried to place lava in a world where it was blocked
* **block-TNT-admin** : message to the admin when a player tried to place TNT in a world where it was blocked
* **block-pvp-admin** : message to the admin when a player tried to use hit another player in a world where it was blocked
* **warn-flint-and-steel** : warning to the admin when a player used flint-and-steel
* **warn-place-blacklist** : warning to the admin when a player placed a blacklisted block
* **warn-spawn-eggs** : warning to the admin when a player spawned a mob
* **warn-lava** : warning to the admin when a player placed lava
* **warn-TNT** : warning to the admin when a player place TNT
* **warn-pvp** : warning to the admin when a player hit another player
* **plugin-help-no-commands** : message to a player typing /ch help when they have no permission to any command


[Back to the Configuration guide](configuration-guide)