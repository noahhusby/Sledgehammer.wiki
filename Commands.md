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