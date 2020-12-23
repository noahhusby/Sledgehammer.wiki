All Sledgehammer Admin commands require the `sledgehammer.admin` permission **on the proxy**.
## Reload
Reloads the config and all data handlers. Sledgehammer is designed to be easily resettable without requiring the hard restart of a proxy.

## Setup
An automatic setup prompt designed to quickly get servers configured and operational.

## Server
Usage: `/sha server <server name>`

Sub commands:
- `info`
  - Lists info about server
- `addlocation`
  - Add a location to the server
- `removelocation`
  - Remove a location from the server
- `listlocations`
  - List all locations on the server
- `setearth <true/false>`
  - Set whether this server is used for building. This would be false on lobbies for example.
- `setsledgehammer <true/false>`
  - Sets whether that bungeecord server is using sledgehammer. This is automatically set to true if the server you are configuring is running Sledgehammer and has been initialized (joined since startup). 
- `setgroup [clear:<group id>]`
  - Sets the group for the server
- `setname <name>`
  - Set the nickname of the server

## Group
Usage: `/sha group`

Subcommands:
- `info <id>`
  - See information about the specified group
- `list`
  - List all groups
- `create <id> [name]`
  - Create a new group
- `remove <id>`
  - Remove a group
- `sethead <id> <head texture>`
  - Set the head texture of a group (using Base64 code from minecraft-heads.com)
- `setname <id> <name>`
  - Set the name of a group

## Pcheck
Usage `/sha pcheck [player]`

Lists the sledgehammer permissions that you (or the specified player) has.

## Testlocation
Usage `/sha testlocation [zoom]`

Returns what OSM sees online (and offline, if configured) at your current location. An OSM zoom level can be specified, though the default should be used in most cases.