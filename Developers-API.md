## Important informations
Developer API is included only since v4.0.0! If you want to use it contact us on Discord!

## Loading dependency
Right now, when API is in aplha stage there isnt any other possibility of adding dependency than using KGenerators jar file

## Events
`BlockGenerationEvent` - cancellable event that fires, right before block appears in world

## Methods
**To start import `me.kryniowesegryderiusz.kgenerators.api.KGeneratorsAPI`**
`boolean isGenerator(Location location)` - determines if there is generator in location
`@Nullable GeneratorInfo getGeneratorInfo(Location location)` - gets a lot of infrormation about generator in location or returns null if there is no generator
`void placeGenerator(String id, Location location)`
`void placeGenerator(String id, Location location, @Nullable Player owner)` - places generator and generates block with all required checks
`void removeGenerator(Location location, boolean drop)` - removes generator with all required checks
`regenerateNow(Location location)` - regenerates generator block immediately
`regenerateSchedule(Location location)` - regenerates generator block after delay
`Settings getGlobalSettings()` - get global settings