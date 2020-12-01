## What does it mean that some option is set somehow _by default_?

KGenerators config includes a lot of **optional** features, that you dont have to set to not mess your config with unused features.

You can delete *Optional* options and they will automatically be set to their default values, so you dont have to bother.

In any time you can add them basing on [config.yml](https://github.com/Kryniowesegryderiusz/KGenerators/blob/main/core/src/main/resources/config.yml)

### Example
Here you have three configurations exampled that **works the same**:
```
settings:
  lang: en
  can-generate-instead:
  - WATER
  - LAVA
  per-player-generators:
    enabled: true
    overall-place-limit: -1
```
```
settings:
  lang: en
  can-generate-instead:
  - WATER
  - LAVA
  per-player-generators:
    enabled: true
```
```
settings:
  lang: en
  can-generate-instead:
  - WATER
  - LAVA
```
See? Works same and your config.yml seems neater :D