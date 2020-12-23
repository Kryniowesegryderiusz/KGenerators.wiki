| Action | Permission | Note |
| ------------- | ------------- |------------- |
| `/kgenerators`  | `kgenerators.commands` | List all commands you have access to |
| `/kgenerators list`  | `kgenerators.list` | List all generators |
| `/kgenerators give <player> <generator_ID>`  | `kgenerators.give` | Give generator to player |
| `/kgenerators getall`  | `kgenerators.getall` | Get all generators |
| `/kgenerators check`  | `kgenerators.check` | Check your generators and limits |
| `/kgenerators check <player>` | `kgenerators.check.others` | Check generators and limits of player |
| `/kgenerators howtopickup` | `kgenerators.howtopickup` | Check how to pick up generator |
| `/kgenerators reload`  | `kgenerators.reload` | Reload config and messages |
| Crafting generator  | `kgenerators.craft.<generator_ID>` | Permission for crafting generator |
| Mining generator | `kgenerators.mine.<generator_ID>`| Permission for mining generator`*` |
| Custom overall place limit  | `kgenerators.overallplacelimit.<limit>` | Permission for increasing global place limit`**` |
| Custom per generator place limit  | `kgenerators.placelimit.<generator_ID>.<limit>` | Permission for increasing generator place limit`**` |
| Bypass overall place limit  | `kgenerators.overallplacelimit.bypass` | Permission for overriding global place limit`**` |
| Bypass generator place limit  | `kgenerators.placelimit.<generator_ID>.bypass` | Permission for overriding generator place limit.`**` |
| Bypass generator only-owner checks  | `kgenerators.bypass.onlyownerchecks` | Permission for overriding owner checks`**`
| Bypass worldguard flags  | `kgenerators.bypass.worldguard` | Permission for overriding all WorldGuard restrictions`***` |

Legend

`*` - To make these work you have to enable it in `config.yml`

`**` - Options specific for PerPlayerGenerators (also requires enabling) More informations about PPG [here](https://github.com/Kryniowesegryderiusz/KGenerators/wiki/Per-Player-Generators).

`***` - Because of flags enabling requirement to use WorldGuard you also have to enable it in `config.yml`. More informations about WorldGuard [here](https://github.com/Kryniowesegryderiusz/KGenerators/wiki/WorldGuard-flags).

**Parameters:**
* <> - needed
* [] - optional