# Permissions
Sledgehammer supports both local and global permissions.

If permission is given globally, then it is active across the entire network. 

### Global Only Permissions
* `sledgehammer.admin` - This is required for sledgehammer's admin commands (`/sha`). **Note: This gives access to all Sledgehammer features and functions and should only be given to people you trust!**
* `sledgehammer.requiresh` - This permission will only allow Sledgehammer commands to be executed on servers running sledgehammer. Example: This would disable `/tpll` on a minigames server where SH is not installed.
* `sledgehammer.tpll.admin` - Gives access to tpll across the entire network as well as teleport other players.

### Global and Local Permissions
* `sledgehammer.warp` - Gives access to the warp command and warp GUI
* `sledgehammer.warp.edit` - Gives access to the warp edit GUI (Edit, Add, Delete warps). If local mode is enabled and the user only has this permission locally, then they can only edit the server they are on (or any within the group). If they have global permissions, then they can edit any server.
* `sledgehammer.warp.list` - Allows players to see the warp list
* `sledgehammer.warp.set` - Allows players to set warps
* `sledgehammer.warp.remove` - Allows players to remove warps
* `sledgehammer.tpll` - Allows players to use `/tpll` and `/cs tpll`
* `sledgehammer.tpllo` - Allows players to use `/tpllo`