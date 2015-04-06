This is a subblock of the [Properties](https://github.com/BryceSchroeder/Kopernicus/wiki/Properties) block. It defines the biomes for a body.

## Explanation:

**biomeMap** = The path to the biome map texture, without the GameData in front of it and with an extension.

**Biomes** = The sub block that defines the body's biomes using the colors found in the biome map texture.

**Biome** = A sub sub block that defines an individual biome. This contains several lines.

**name** =  The name of the biome as it is displayed in the game. You can use spaces.

**value** =  The science multiplier for this particular biome. A value of 1 will give you the same multiplier as the rest of the body gets. 0.5 gets you half the science of 1, while 2 will give you twice as much. Biome multipliers besides aren't used in stock KSP aren't used as far as I know, but they could be used to make certain areas more valuable or less valuable science wise (like some really hard to reach biome).

**color** = The color in RGB(0-1) of the area on the map that this biome corresponds too. The order is RGBA (red, blue, green and alpha). Alpha should always be 1, because for clarity's sake you don't want to use partially transparent colors for your biomes. Keep all the colors solid on your biome texture map.

## Example:

    `       Properties
            {			
			biomeMap = OPM/KopernicusConfigs/SarnusMoons/PluginData/Tekto_biome.png
            Biomes
            {
                Biome
                {
                    name = Lakes
                    value = 1.0
                    color = 0,0,0,0
                }
			    Biome
                {
                    name = Mudflats
                    value = 1.0
                    color = 0.25,0.25,0.25,1
                }
                Biome
                {
                    name = Calderas
                    value = 1.0
                    color = 0,1,1,1
                }	
                Biome
                {
                    name = Outcrops
                    value = 1.0
                    color = 0,1,0,1
                }
			    Biome
                {
                    name = Plateaus
                    value = 1.0
                    color = 1,1,1,1
                }
                Biome
                {
                    name = Strands
                    value = 1.0
                    color = 1,0.5,0,1
                }	
                Biome
                {
                    name = Slopes
                    value = 1.0
                    color = 0.5,0.5,0.5,1
                }
			    Biome
                {
                    name = Geological Anomaly
                    value = 1.0
                    color = 1,0,1,1
                }
                Biome
                {
                    name = Polar Rifts
                    value = 1.0
                    color = 1,1,0,1
                }
			}	
        }`