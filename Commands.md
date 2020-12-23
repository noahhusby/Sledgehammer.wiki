## Tpll
The `/tpll` command is used to teleport to a given location in the BuildTheEarth projection.

Usage: `/tpll [target player] <lat> <lon>`
Permissions:
- `sledgehammer.tpll` - Allows general access to the command.
- `sledgehammer.tpll.admin` - Allows access to all functions of tpll, as well as teleporting other players.
- `sledgehammer.tpll.[server name]` - Allows players to teleport to that specific server.
- `sledgehammer.tpll.all` -Allows players to tpll to all configured servers.

### CS Tpll
Terra121 initially had no correct permission handler when released, so `/cs tpll` was added using WorldEdit's CraftScript in a plugin called BTE-Tools. Sledgehammer makes the system obsolete, so it overrides all redirects all `/cs tpll` command calls to Sledgehammer's internal teleportation system instead.

## Tpllo
The `/tpllo` command can be used to test tpll-like functions without the need to configure regions. It only works in the current server you are on, and acts similarly to the basic non-multi server teleportation command.

Usage: `/tpllo <lat> <lon>`
Permission: 
- `sledgehammer.tpllo`

## Border
The `/border` command is available when border teleportation is enabled and it allows players to disable border teleportation for themselves. This is useful when building is occuring around borders.

Usage: `/border <on/off>`
Permission: 
- `sledgehammer.border`

## Warp
**Note:** The warp command name can be changed in the config. The documentation will be using `/warp` as the command.
The `/warp` command can be used to set warps across the entire network.

Usage:
- `/warp` - Open warp GUI or show basic warp message.
- `/warp GUI` - Open warp GUI if available.
- `/warp <warp name>` - Teleport to a specific warp.
- `/warp set <warp name>` - Create a new warp.
- `/warp remove <warp name>` - Remove a warp.

Permissions:
- `sledgehammer.warp` - Base warp permission.
- `sledgehammer.warp.edit` - Allows user to edit warps using the warp GUI. (If permission is assigned globally, then the player can edit all warps on the network. If the permission is local, then players can only edit warps on that local server (or server group).
- `sledgehammer.warp.set` - Allows access to `/warp set`.
- `sledgehammer.warp.remove` - Allows access to `/warp remove`.
- `sledgehammer.warp.admin` - Allows access to all warp functions.