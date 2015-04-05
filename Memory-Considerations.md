original post - http://forum.kerbalspaceprogram.com/threads/88168-Early-development-0-24-Kopernicus-Planetary-System-Modifier?p=1806612&viewfull=1#post1806612

We're attempting to keep the memory overhead of Kopernicus as low as possible, but as Thomas said, the memory consumption is purely related to what you do with Kopernicus. However, let me detail some of the major consumers of memory one will bump into with Kopernicus. At the moment, even if you don't use the built in planets the resources for them still consume memory. This is because the assets for the stock planets and moons are actually in the autoloaded unity asset bundles. It might be possible to destroy these assets at load time, but the issue is that KSP doesn't intelligently load things. Kopernicus won't know what stock bodies could be deleted until after Kopernicus processes its config files, at which point the game has already crashed from breaking the memory barrier because we literally can't process configs until the asset loading is done. We are probably stuck with the memory overhead of the stock planets.

However, for Kopernicus generated bodies, there are some notable sources of memory consumption:

1)  Heightmaps - The best possible storage on disk is of one channel, grayscale textures. KSP stores heightmaps internally as 8 bits per channel, one channel textures of the source resolution.  
2) Colormaps - Surface color maps are stored internally as 8 bits per channel, 3 channel textures of the source resolution.  
3) Biome Maps - stored internally as 8 bits per channel, 3 channel textures of the source resolution, which doesn't need to be that high. (Why squad didn't use a one channel <uncompressed> texture or a 4-5 bits/pixel packed binary format with the value corresponding to the biome ID escapes me, 32-256 biomes would still be ridiculous)

**NOTE**: Since none of these textures end up on the GPU, as they are used as part of the PQS or other systems THEY CAN NOT BE COMPRESSED IN MEMORY (SO NO DDSLoader). Best practice also would have these textures places in the PluginData/ directory of your mod so that they aren't loaded into the texture database, as they aren't needed by the GPU. However, the two remaining uses CAN be compressed, so I highly recommend using DDSLoader or ActiveTextureManagement.

4) Scaled Space Colormap - The colormap used to texture the scaled space body of your planet  
5) Scaled Space Normalmap - The normal map for the scaled space body

The recommended mod layout would be as follows:
```
GameData/MyAwesomePlanet  
|  
--- MyAwesomePlanet.cfg  
---- PluginData/  
    |  
    ---- HeightMap.png  
    ---- ColorMap.png  
    ---- BiomeMap.png  
---- Textures/  
    |  
    ---- ScaledColorMap.dds  
    ---- ScaledNormalMap.dds
```
For a thought experiment, lets say you are running seriously high quality textures (8k x 8k)  
The height map and color map together represent 4x 8 bit channels (32 bits x 8k x 8k) = 256 MB  
The biome map you can get away with like 512x512, so 768 KB

The scaled space color map of 8kx8k is a DXT1 (rgb, 6:1) compressed texture for the color, so 32 MB  
The scaled space normal map of 8k x 8k is a DXT5 (rgba, 4:1) compressed texture for the color, so 64 MB

Overall, for an 8k x 8k textured planet, you're looking at a 352 MB ram impact (ouch...)  
For a 4kx4k textured planet, you're looking at 88 MB  
For a 2kx2k textured planet, you're looking at 22 MB  
For a 1kx1k textured planet, you're looking at 5.5 MB  
... and so on ....

Now this is just the memory consumed by the resources themselves, there is potentially up to a 2x overhead because of how the PQS functions, but since those resources are freed when not needed, its not cumulative consumption. However, these are some alternatives for simplistic bodies.

The best memory efficiency is with planets/moons like Gilly. Gilly doesn't have a heightmap or colormap that is used in the PQS generation process. There is a low resolution color map and a normal map that is used to texture the scaled space (map view) version of the body. Other than that, Gilly is procedurally generated for the height and the colors, and has far lower memory impact.

So its up to the artist to strike a balance between raw quality and the performance considerations.

## Other performance tips

You don't need 8K textures to make things look good. Here are a couple of tips that can help you get great looking planets and moons, while still keeping memory use low.

Different textures can be different sizes. You can combine a 2K color map with a 4K normal map, etc. You can use this to your advantage, by making some texture higher res than others. For example, the normal map is what gives a planet or moon its detail and thus benefits more from a higher resolution than the color map. By keeping the color map smaller, you can get a similar level of quality at a smaller memory footprint. A good ratio is making the normal map one order large than the color map. So if you have 2K color map than you pair it with a 4K normal map. This approach is also used by Squad for the stock planets.

Other textures that don't have to be enormous are height maps and biome maps. Height maps don't necessarily need to be 4K/8K for a planet or moon to look good. A body with a 2K color map will do fine with a height map of the same size. Biome maps really don't have that much need for high resolution as they just give the info it needs to make the biomes, so you can get away with 1K textures for those even if you have a large planet.

Different types of planets/moons are also suited for different resolutions. Small moons don't need as much detail, . Below is how the Outer Planets Mod handles it:

**Small moons/planets (Gilly-Pol sized)**

_These are small enough that large high-res textures are generally a waste of memory, as something smaller will still look good._

* Terrain map: 1K texture
* Color map: 1K texture
* Normal map: 2K texture

**Gas giants**

_Most gas giants will have blurry, cloudy textures which lose very little detail when shrunk down to lower resolutions. Gas giants also don't need normal or terrain maps._

Color map: 1K texture

**Large moons/planets**

_These need a bit more detail than the smaller bodies, which is reflected in the larger textures used by OPM._

* Terrain map: 2K texture
* Color map: 2K texture
* Normal map: 4K texture

**Large moons/planets with oceans**

_It might depend on the situation, but planets or moons with oceans generally have detailed coastlines that need an increase of the terrain and color map resolution to really look good._

* Terrain map: 4K texture
* Color map: 4K texture
* Normal map: 4K texture


