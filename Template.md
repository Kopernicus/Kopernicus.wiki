If you add a  `Template { }` node to the configuration, Kopernicus will import the planetary data and adapt it using the rest of your configuration file. There are various parameters to describe, if specific data should be ignored, such as oceans or atmosphere. This node is completely optional.

### Example code
***

**name** = The name of your template-body. Only the names of Stock-bodies are valid.

**removePQS** = If this is set to true, Kopernicus will remove the Surface of the Template.

**removeAtmosphere** = Removes the Atmosphere from the Template.

**removeOcean** = Removes the Ocean of the Template.

**removePQSMods** = Selection of terrain-modifications that Kopernicus should remove. (Comma-seperated)

**removeAllPQSMods** = Removes every Terrain-modification from the Template and make it a perfect sphere.