This is a subblock of the [Properties](https://github.com/BryceSchroeder/Kopernicus/wiki/Properties) block. It defines the scientific experiment values for a body. The amount of science you normally get at each location is multiplied by this number. orbit around Kerbin has a multiplier of 1. Decimal values like 0.5 also work if you want a given situation to produce less science than orbit around Kerbin.

## Explanation:

**landedDataValue** = For experiments taken on the surface

**splashedDataValue** = For experiments taken while splashed down

**flyingLowDataValue** = For experiments taken while flying in the lower atmosphere

**flyingHighDataValue** = For experiments taken while flying in the upper atmosphere

**inSpaceLowDataValue** = For experiments taken in space, close to your planet

**inSpaceHighDataValue** = For experiments taken in space, far away from your planet

**recoveryValue** = Science multiplier for experiments data taken from recovered vessels

**flyingAltitudeThreshold** = Threshold between flyingLowDataValue and flyingHighDataValue, in meters

**spaceAltitudeThreshold** = Threshold between inSpaceLowDataValue and inSpaceHighDataValue, in meters


## Example:

    `       ScienceValues 
            {
                landedDataValue = 130 
                splashedDataValue = 1 
                flyingLowDataValue = 56 
                flyingHighDataValue = 45 
                inSpaceLowDataValue = 92 
                inSpaceHighDataValue = 79 
                recoveryValue = 7 
                flyingAltitudeThreshold = 25000
                spaceAltitudeThreshold = 400000
            }`