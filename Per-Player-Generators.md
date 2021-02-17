## What is that?

Per player generators is set of features that include:
* Limiting all placed generators per player
* Limiting placed generators of special type per player
* Limiting use of generator only for its owner
* Limiting picking up generator only for its owner
* Display of player limits in `/kgenerators check` command

## Enabling per player generators in config
To use all of these you have to set this option in [config.yml](https://github.com/Kryniowesegryderiusz/KGenerators/blob/main/core/src/main/resources/config.yml). Its disabled [by default](https://github.com/Kryniowesegryderiusz/KGenerators/wiki/Configuration-disclaimer). 
```
settings:
  per-player-generators:
    enabled: true
```

## Limits
There are two types of limits: _Overall_ and _Per generator_
### Per generator limits
```
generators:
  generatorID:
    per-player-generators:
      place-limit: 5
      only-owner-pickup: false
      only-owner-use: false
```
`place-limit` sets limit of generator that type player can place.
`-1` option disables limit
It's set to `-1` [by default](https://github.com/Kryniowesegryderiusz/KGenerators/wiki/Configuration-disclaimer)

`only-owner-pickup` limits pick up of generator only to it's owner
It's set to false [by default](https://github.com/Kryniowesegryderiusz/KGenerators/wiki/Configuration-disclaimer)

`only-owner-use` limits breaking generated blocks only to generator's owner.
If its set to true piston wouldn't push generated block.
Its set to false [by default](https://github.com/Kryniowesegryderiusz/KGenerators/wiki/Configuration-disclaimer)

### Overall limits
```
settings:
  per-player-generators:
    enabled: true
    overall-place-limit: 10
```
Global settings includes `overall-place-limit` that limits all player's placed generators.

`-1` option disables limit.

It's set to `-1` by default.

## Overriding limits by permissions
You can increase all limits or bypass them by using [permissions](https://github.com/Kryniowesegryderiusz/KGenerators/wiki/Commands-&-permissions).