## WorldGuard flags require enabling in config.yml

Make sure that you enabled flags usage in config.yml

```
settings:
  #Should world guard checks be enabled? If you are not using them leave as false to improve efficiency.
  enable-world-guard-flags: false
```

## Flag: kgenerators-pick-up

*Default: allow*

When set to *deny* players will not be able to pick up generator, even if *breaking* is enabled.

## Flag: kgenerators-only-gen-break

*Default: deny*

When set to *allow* players will only be able to dig generators in the area. They wouldn't break any other blocks in region.

## Public generators
If you want to create public generators make sure, that you:
* enabled WorldGuard flags in KGenerators config.yml
* made region with higher priority than others **or** set child region
* set _kgenerators-pick-up_ to _deny_
* set _kgenerators-only-gen-break_ to _allow_
* also remember to set _block-break_ to _allow_