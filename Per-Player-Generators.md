## What is that?

Per player generators is set of features that include:
* Limiting all placed generators per player
* Limiting placed generators of special type per player
* Limiting use of generator only for its owner
* Limiting picking up generator only for its owner
* Display of player limits in `/kgenerators check` command

## Enabling per player generators in config
To use all of these you have to set this option in [config.yml]. Its disabled by default. (https://github.com/Kryniowesegryderiusz/KGenerators/blob/main/core/src/main/resources/config.yml)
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
`place-limit' sets limit of generator that type player can place.
If config doesnt include that feature and Per Player Generators is enabled its set to -1 by default, which means.