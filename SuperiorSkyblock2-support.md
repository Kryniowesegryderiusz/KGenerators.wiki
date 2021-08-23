# Introduction
What is included in SuperiorSkyblock2 support?
* KGenerators makes sure that island level is properly adjusted after block generation
* All generators are beeing removed on island deletion
* KGenerators adds a few flags, which help players manage their island. You can translate them in your SuperiorSkyblock2 lang files.
* SuperiorSkyblock2 block stacker cant stack generators

# Permissions

### Permission: kgenerators_use_flag

*Default: Member*

Determines if players could mine generators.

### Permission: kgenerators_pickup_flag

*Default: Member*

Determines if players could pick up generators.

### Permission: kgenerators_open_menu_flag

*Default: Member*

Determines if players could open generator's menus.

### Permissions language files
You'll have to **manually** add these permissions to *SuperiorSkyblock2/menus/permission.yml*

Make sure that you **type them in lowercase**

It should look similar to that:
```
  kgenerators_use_flag:
    display-menu: true
    permission-enabled:
      type: STONE
      name: '&6Generators usage'
      lore:
        - '&7Access to using generators inside the island.'
        - '&7Currently &aENABLED&7.'
    permission-disabled:
      name: '&6Generators usage'
      type: STONE
      lore:
        - '&7Access to using generators inside the island.'
        - '&7Currently &cDISABLED&7.'
    role-permission:
      name: '&6Generators usage'
      type: STONE
      lore:
        - '&7Access to using generators inside the island.'
        - '&7Role: &e{}&7.'
        - ''
        - '{0}'
    has-access:
      sound:
        type: ENTITY_EXPERIENCE_ORB_PICKUP
        volume: 0.2
        pitch: 0.2
    no-access:
      sound:
        type: BLOCK_ANVIL_PLACE
        volume: 0.2
        pitch: 0.2
```