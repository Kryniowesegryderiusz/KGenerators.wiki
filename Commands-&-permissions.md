| Action | Permission | Note |
| ------------- | ------------- |------------- |
| `/kgenerators`  | `kgenerators.commands` | List all commands you have access to |
| `/kgenerators list`  | `kgenerators.list` | List all generators |
| `/kgenerators give <player> <generator_ID> [amount]`  | `kgenerators.give` | Give generator to player |
| `/kgenerators getall`  | `kgenerators.getall` | Get all generators |
| `/kgenerators limits`  | `kgenerators.check` | Check your limits |
| `/kgenerators actions` | `kgenerators.actions` | Check possible actions |
| `/kgenerators timeleft` | `kgenerators.timeleft` | Check time remaining to regeneration |
| `/kgenerators menu` | `kgenerators.menu` | Open generators menu |
| `/kgenerators menu <player>` | `kgenerators.menu.others` | Open generators menu for player |
| `/kgenerators menu <player> <chances/recipe/upgrade> <generator_ID>` | `kgenerators.menu.others` | Open specyfic generators menu for player |
| `/kgenerators upgrade` | `kgenerators.upgrade` | Upgrade generator |
| `/kgenerators reload`  | `kgenerators.reload` | Reload config and messages |
| Placing generator  | `kgenerators.place.<generator_ID>` | Permission for placing generator |
| Picking up generator  | `kgenerators.pickup.<generator_ID>` | Permission for picking up generator |
| Crafting generator  | `kgenerators.craft.<generator_ID>` | Permission for crafting generator |
| Mining generator | `kgenerators.mine.<generator_ID>`| Permission for mining generator |
| Custom limit | `kgenerators.placelimit.<limit_ID>.<limit>` | Permission for increasing generator place limit |
| Bypass limit | `kgenerators.placelimit.<limit_ID>.bypass` | Permission for overriding generator place limit. |
| Bypass limit's only-owner checks  | `kgenerators.bypass.onlyownerchecks` | Permission for overriding owner checks |
| Bypass worldguard flags  | `kgenerators.bypass.worldguard` | Permission for overriding all WorldGuard restrictions |

**Parameters:**
* <> - needed
* [] - optional