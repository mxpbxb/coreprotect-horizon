# CoreProtect Horizon

Block logging and rollback for Horizon servers, after [CoreProtect](https://github.com/PlayPro/CoreProtect)
by Intelli. It's written anew in Rust for Horizon's native mod API, with the CoreProtect author's
permission. No CoreProtect code is used.

Use it to find out who changed a block, and to put griefing right by player, time, radius or a
selected area.

Server-side only: players don't need it installed.

## What it logs

- Blocks players break and place (both halves of doors and beds, and things that drop with a
  broken block, such as a torch on it or the cane above it).
- Blocks destroyed by explosions, logged as `#explosion`.
- Items players put into and take out of containers, slot by slot.
- The block entity data of broken blocks (a chest's items, a sign's text), so a rollback puts it
  back too.

The log is kept in the world's folder at `coreprotect/log.txt`, so world backups carry it.

With Alice Dolls, a player wearing Satori can crouch and punch a block to be told everything logged
there, newest first and 10 at a time. Punching it again goes on to older changes. The log has no time limit: it goes back
to the day this mod was added, unless `/co purge` was used.

## Commands

All commands need permission level 2 (operators). `/co`, `/core` and `/coreprotect` are the same.

| Command | What it does |
| --- | --- |
| `/co inspect` (`/co i`) | Toggles the inspector. Left click a block to see its history. Right click a container to see its items, or any other block to see the block beside it. |
| `/co lookup <params>` (`/co l`) | Searches the log. `/co page <n>` turns pages. |
| `/co near` | Shows changes within 5 blocks. |
| `/co rollback <params>` (`/co rb`) | Undoes the changes found. `t:` is required. |
| `/co restore <params>` (`/co rs`) | Puts rolled back changes back. `t:` is required. |
| `/co undo` | Reverses your last rollback or restore. |
| `/co sel` | Toggles selecting: left click one corner, right click the other. |
| `/co pos1`, `/co pos2` | Sets a corner where you stand. |
| `/co purge t:<time>` | Forgets changes older than that. Needs permission level 4 or the console. |
| `/co status` | Shows how many changes are logged. |

### Parameters

The same as CoreProtect's:

- `u:<users>`: one or more players, as `u:Steve,Alex`, or `u:#explosion`.
- `t:<time>`: how far back, as `t:30m`, `t:2h`, `t:3d12h` or `t:1w`.
- `r:<radius>`: a number of blocks around you, `r:#world`, `r:#global`, or `r:#sel` for the
  selected area (`r:#we` works too). A rollback with no radius reaches 10 blocks. A lookup with
  no radius searches everywhere.
- `a:<action>`: `block`, `+block` (placed), `-block` (broken), `container`, `+container` (added),
  `-container` (removed) or `explosion`.
- `b:<blocks>`: only these blocks or items, as `b:diamond_ore,chest`.
- `e:<excluded>`: leave out these players or blocks.

Examples:

- `/co rollback u:Griefer t:2h r:30` undoes what Griefer did in the last 2 hours within 30 blocks.
- `/co sel`, click two corners, then `/co rollback t:1d r:#sel` undoes the last day of changes
  in that area.
- `/co lookup a:-container t:6h r:10` shows who took items from containers nearby.

## Limits

- Blocks are logged when a player or an explosion changes them. Fluids, fire, growth and mob
  griefing (other than explosions) are not logged yet.
- A rollback only changes blocks in loaded chunks. It reports how many it skipped; run it again
  near them.
- A double chest's two halves are separate containers. The half you opened is the one logged.

## Credits

- CoreProtect by Intelli ([PlayPro/CoreProtect](https://github.com/PlayPro/CoreProtect),
  Artistic License 2.0): the commands, parameters and how they behave. Used with permission.
- Ported to Horizon by mxpbxb.

## License

MIT
