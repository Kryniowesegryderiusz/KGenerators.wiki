| Action | Permission | Note |
| ------------- | ------------- |------------- |
| `/kgenerators`  | `kgenerators.commands` | List all commands you have access to |
| `/kgenerators list`  | `kgenerators.list` | List all generators |
| `/kgenerators give <player> <generator_ID>`  | `kgenerators.give` | Give generator to player |
| `/kgenerators getall`  | `kgenerators.getall` | Get all generators |
| `/kgenerators check`  | `kgenerators.check` | Check your generators and limits |
| `/kgenerators check <player>` | `kgenerators.check.others` | Check generators and limits of player |
| `/kgenerators actions` | `kgenerators.actions` | Check possible actions |
| `/kgenerators timeleft` | `kgenerators.timeleft` | Check time remaining to regeneration |
| `/kgenerators menu` | `kgenerators.menu` | Open generators menu |
| `/kgenerators menu <player>` | `kgenerators.menu.others` | Open generators menu for player |
| `/kgenerators menu <player> <chances/recipe/upgrade> <generator_ID>` | `kgenerators.menu.others` | Open specyfic generators menu for player |
| `/kgenerators upgrade` | `kgenerators.upgrade` | Upgrade generator |
| `/kgenerators reload`  | `kgenerators.reload` | Reload config and messages |
| Crafting generator  | `kgenerators.craft.<generator_ID>` | Permission for crafting generator |
| Mining generator | `kgenerators.mine.<generator_ID>`| Permission for mining generator |
| Custom overall place limit  | `kgenerators.overallplacelimit.<limit>` | Permission for increasing global place limit`*` |
| Custom per generator place limit  | `kgenerators.placelimit.<generator_ID>.<limit>` | Permission for increasing generator place limit`*` |
| Bypass overall place limit  | `kgenerators.overallplacelimit.bypass` | Permission for overriding global place limit`*` |
| Bypass generator place limit  | `kgenerators.placelimit.<generator_ID>.bypass` | Permission for overriding generator place limit.`*` |
| Bypass generator only-owner checks  | `kgenerators.bypass.onlyownerchecks` | Permission for overriding owner checks`*`
| Bypass worldguard flags  | `kgenerators.bypass.worldguard` | Permission for overriding all WorldGuard restrictions |

Legend

`*` - Options specific for PerPlayerGenerators (requires enabling in config.yml) More informations about PPG [here](https://github.com/Kryniowesegryderiusz/KGenerators/wiki/Per-Player-Generators).

**Parameters:**
* <> - needed
* [] - optional