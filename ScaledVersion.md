The `ScaledVersion { }` node in a configuration file for Kopernicus is a less-detailed model of your planet that appears in the map view and from large distances.


### Subnodes
***
* [Light { }](https://github.com/BryceSchroeder/Kopernicus/wiki/Light) = 
* [Material { }](https://github.com/Kopernicus/Kopernicus/wiki/Material) = 
* [Coronas { }](https://github.com/Kopernicus/Kopernicus/wiki/Coronas) = 

## Explanation:
|Property|Format|Description|
|--------|------|-----------|
|**type**|string|Either _Vacuum_ or _Atmospheric_, depending on whether the body has an atmosphere or not
|**fadeStart**|float|?Value between 0.0 and 1.0?
|**fadeEnd**|float|?Value between 0.0 and 1.0?
|**sphericalModel**|boolean|_True_ or _False_
|**deferMesh**|boolean|_True_ or _False_

##Example: