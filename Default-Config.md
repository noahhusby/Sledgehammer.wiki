# Default Bungeecord Config File
```yml
# Configuration file

##########################################################################################################
# general
#--------------------------------------------------------------------------------------------------------#
# General options for sledgehammer
##########################################################################################################

general {
    # Generate a new key using https://uuidgenerator.net/version4
    # All corresponding sledgehammer clients must have the same code
    # Don't share this key with anyone you don't trust as it will allow anybody to run any command on connected servers. [default: ]
    S:"Network Authentication Code"=

    # The prefix of messages broadcasted to players from the proxy. [default: &9&lBTE &8&l> ]
    S:"Message Prefix"=&9&lBTE &8&l> 

    # Set this to false to disable global tpll. [/tpll & /cs tpll] [default: true]
    B:"Global Tpll"=true

    # When enabled, the default 'This command is not available!' is replaced with 'Unknown Command.' [default: false]
    B:"Replace Not Available Message"=false

    # Enable to see advanced logging information. [default: false]
    B:Debug=false
}


##########################################################################################################
# geography
#--------------------------------------------------------------------------------------------------------#
# Options for OpenStreetMaps and Teleportation.
##########################################################################################################

geography {
    # Zoom detail level for OSM requests. [range: 1 ~ 19, default: 12]
    I:"Zoom level"=12

    # Set false for fetching the latest data from OSM (more up to date), or true for using a downloaded database.
    # Please follow the guide on https://github.com/noahhusby/sledgehammer about downloading and configuring the offline database. [default: false]
    B:"OSM Offline Mode"=false

    # Set to false to disable automatic border teleportation, or true to enable it. (Note: OSM Offline Mode must be set to true for this to be enabled. [default: false]
    B:"Auto Border Teleportation"=false
}


##########################################################################################################
# mysql database
#--------------------------------------------------------------------------------------------------------#
# Settings for the MySQL Database
##########################################################################################################

"mysql database" {
    # Should SQL be used to synchronize/store data? [default: false]
    B:"Enable SQL"=false

    # The host IP for the database. [default: 127.0.0.1]
    S:Host=127.0.0.1

    # The port for the database. [range: 0 ~ 65535, default: 3306]
    I:Port=3306

    # The username for the database. [default: ]
    S:Username=

    # The password for the database. [default: ]
    S:Password=

    # The name of the database. [default: ]
    S:Database=

    # How often SH should automatically refresh storage data (in seconds). [range: 10 ~ 3600, default: 30]
    I:"Auto Load Time"=30
}


##########################################################################################################
# terramap
#--------------------------------------------------------------------------------------------------------#
# Terramap Addon Configuration.
##########################################################################################################

terramap {
    # Enables the Terramap integration [default: false]
    B:Enabled=false

    # Wether or not to synchronize players from server to client so everyone appears on the map, no matter the distance [default: true]
    B:"Sync Players"=true

    # The time interval at which to synchronize players with clients [range: 1 ~ 2147483647, default: 500]
    I:"Sync Interval"=500

    # The default time interval, in milliseconds, before a clients needs to register again to continue getting player updates. [range: 120000 ~ 2147483647, default: 1500]
    I:"Sync Timeout"=1500

    # If player sync is enabled, sould players be displayed by default (true) or should they opt-in (false) [default: true]
    B:"Player Display Default"=true

    # Set to false if you do not want to send custom maps to clients. This is only for testing, as if you don't want to send map styles to client, the first thing to do is to not configure any. [default: true]
    B:"Send Custom Maps to Clients"=true

    # Set this to false to only allow players to use the map when they are on an Earth world. [default: true]
    B:"Global Map"=true

    # Set this to true is you want client's settings to be saved for the entire network instead of per-world. [default: true]
    B:"Global Settings"=true
}


##########################################################################################################
# warps
#--------------------------------------------------------------------------------------------------------#
# Options for warps
##########################################################################################################

warps {
    # The command for network-wide warping. Leave blank to disable. [default: nwarp]
    S:"Warp Command"=nwarp

    # Local warp allows for each individual server to set their own warps.
    # Standard warp [false] is a shared pool of warps for the entire network.
    # All warps are accessible regardless of warp mode. [default: false]
    B:"Local Mode"=false

    # This will open the interactive GUI by default when the warp command is called.
    # Otherwise `/[warp command] menu` is required to open the menu. [default: true]
    B:"Default Warp Menu"=true

    # This is the main page that will be shown upon the warp menu opening.
    # Use `group` to show the warps on the current server (or groups of servers)
    # Use `all` to show all the warps by default
    # or Use `pinned` to show the pinned warps. [default: group]
    S:"Default Menu Page"=group

    # If enabled, the warp GUI will show the pinned page if that server has no warps. [default: false]
    B:"Pinned on Blank"=false
}
```
## Explanation
### General
* Network Authentication Code - This is used to authenticate Sledgehammer and services that interact with it. **Note: The server-side plugin no longer requires the code**.
* Message Prefix - The prefix of the messages sent to the players.
* Global Tpll - Enables/disables cross-server teleportation using /tpll.
* Replace Not Available Message - Servers can be configured to disable certain SH commands. When this is enabled, SH will mask those commands as non-existent.
* Debug - Shows advanced debugging messages

### Geography
* Zoom Level - What zoom level should the online OSM requests be checked at.
* OSM Offline Mode - Set to true if Sledgehammer should use a local database rather than the online OSM database. Check out [] to see how to configure it.
* Auto Border Teleportation - When enabled, players can cross borders between servers and they'll be automatically teleported. **Note: OSM Offline Mode must be enabled and configured correctly in order for this to work**

### MySql Database
Check out [] for more information about Sledgehammer's SQL implementation.

### Terramap
* Enabled - When enabled, terramap will sync players across the entire network.
View the config notes for more information.

### Warps
* Warp Command - This is the name of Sledgehammer's warp command. It is configurable so that it doesn't interrupt the default `/warp`. Leave the command blank to disable network warps
* Local Mode - When enabled, each server (or group) has it's own pool of warps that can be set. Local warps is recommended for larger networks with many teams.
* Default Warp Menu - When enabled, the warp GUI will appear by default. If disabled, the standard chat prompts will show up.
* Default Menu Page - This is the page that should be shown to players when the GUI is opened. Use `group` to show all groups/servers, use `all` to show all the warps, or use `pinned` to show pinned warps.
* Pinned on Blank - If a player opens the warp GUI from a server with no warps, then it will open to the pinned page. (Good for lobbies)