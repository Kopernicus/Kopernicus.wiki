Kopernicus uses a node-based syntax to load its configuration, which is basically stored in one single .cfg file. Star packs have to modify this file with ModuleManager to introduce their new worlds. The `Body { }` nodes in the configuration contains the information about the planets. Each node in the configuration contains a collection of parameters and subnodes for a specific part of the star. 
***
     [Debug](https://github.com/BryceSchroeder/Kopernicus/wiki/Debug) { }
     [Template { }](https://github.com/BryceSchroeder/Kopernicus/wiki/Template)
     [Properties]{ }(https://github.com/BryceSchroeder/Kopernicus/wiki/Properties) 
        [ScienceValues](https://github.com/Kopernicus/Kopernicus/wiki/ScienceValues) { }
     [ScaledVersion](https://github.com/Kopernicus/Kopernicus/wiki/ScaledVersion) { }
        [Light](https://github.com/Kopernicus/Kopernicus/wiki/Light) { }
           brightnessCurve(https://github.com/Kopernicus/Kopernicus/wiki/Light) { }
        [Material](https://github.com/Kopernicus/Kopernicus/wiki/ScaledVersion_Material) { }
        [Coronas](https://github.com/Kopernicus/Kopernicus/wiki/Coronas) { }
           [Corona](https://github.com/Kopernicus/Kopernicus/wiki/Coronas) { }
           [Material](https://github.com/Kopernicus/Kopernicus/wiki/Corona_Material) { }
     [Orbit](https://github.com/Kopernicus/Kopernicus/wiki/Orbit) { }
     [SolarPowerCurve](https://github.com/Kopernicus/Kopernicus/wiki/SolarPowerCurve) { }


