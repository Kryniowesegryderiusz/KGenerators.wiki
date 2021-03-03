## Important informations
**Developer API is included only since v4.0.0! v4 series isn't fully released yet, so if you want to use it download it from our discord!**

## Loading dependency
Right now, when API is in aplha stage there isnt any other possibility of adding dependency than using KGenerators jar file

## Events
`PreBlockGenerationEvent` - cancellable event that fires when generating function is fired
<br>`PostBlockGenerationEvent` - event that fires after generation, for monitoring reasons

## Notable methods
**To start import class `me.kryniowesegryderiusz.kgenerators.api.KGeneratorsAPI`**
<br>All methods are `KGeneratorsAPI#method()`

<br>`@Nullable GeneratorLocation getGeneratorLocation(Location location)` - returns GeneratorLocation
<br>`void placeGenerator(String id, Location location)` - places generator and generates block with all required checks
<br>`void placeGenerator(String id, Location location, @Nullable Player owner)`
<br>`void removeGenerator(Location location, boolean drop)` - removes generator with all required checks
<br>`regenerateNow(Location location)` - regenerates generator block immediately
<br>`regenerateSchedule(Location location)` - regenerates generator block after delay
<br>`Upgrade getUpgrade(String generatorId)` - get generator upgrade
<br>`Settings getGlobalSettings()` - get global settings

## Usable classes
`Generator` - all generator info and functions
<br>`GeneratorLocation` - generator info related to location
<br>`Upgrade` - generator upgrade info