# Material seen from space
The `Material { }` node describes how the body looks from space, the map view, and the tracking station. It is a subnode of `ScaledVersion {}`.

## Subnodes
* [Gradient { }](https://github.com/Kopernicus/Kopernicus/wiki/Gradient)

## Example:
```cs
Material
{
  texture = LeitoSystem/Textures/PluginData/Clouds.png // color
  normals = LeitoSystem/Textures/PluginData/FlatNrm.dds // normals

  color = 1,1,1,1
  specColor = 0.75,0.75,0.75,1
  shininess = 0.75

  rimPower = 0.0
  rimBlend = 0.55

  Gradient
  {
    0.0 = 1, 1, 1, 1
    0.1 = 0.25, 0.125, 0.0625, 1
    0.2 = 0,0,0,0
    0.4 = 0,0,0,0
  }
}
```

