## Important informations
**Developer API is included only since v4.0.0! v4 series isn't released yet, so if you want to use it contact us on Discord!**

## Loading dependency
Right now, when API is in aplha stage there isnt any other possibility of adding dependency than using KGenerators jar file

## Events
`BlockGenerationEvent` - cancellable event that fires right before block appears in world

## Methods
**To start import class `me.kryniowesegryderiusz.kgenerators.api.KGeneratorsAPI`**
<br>All methods are `KGeneratorsAPI#method()`

`boolean isGenerator(Location location)` - determines if there is generator in location
<br>`@Nullable GeneratorInfo getGeneratorInfo(Location location)` - gets a lot of infrormation about generator in location or returns null if there is no generator
<br>`void placeGenerator(String id, Location location)`
<br>`void placeGenerator(String id, Location location, @Nullable Player owner)` - places generator and generates block with all required checks
<br>`void removeGenerator(Location location, boolean drop)` - removes generator with all required checks
<br>`regenerateNow(Location location)` - regenerates generator block immediately
<br>`regenerateSchedule(Location location)` - regenerates generator block after delay
<br>`Settings getGlobalSettings()` - get global settings