# Incident Node
The Incident Node loads data off a Vestec System and provides it via the node editor.

## Output port guessing
Based on the provided file metadata the incident node tries to guess the correct output port type.  
When registering a dataset on an incident, set the `Type` filed to one of the supported output types listed below.

Alternatively you can add your own `Type -> Output` mappings by calling `IncidentNode.addTypeMapping(from, to);`, where `from` is the conent of the `Type` field, and `to` is one of the supported output types.

## Supported Output Types
### TEXTURES
A texture renderable by the `TextureRenderNode`.  
Either a `.tif` or `.nc` file.  
Setting the `Type` field to `2D_Fire` or `DISEASES_TEXTURE` will map to this type.

### CINEMA_DB
CinemaDB json files readable by the [VTK HttpDataSetReader](https://kitware.github.io/vtk-js/examples/HttpDataSetReader.html).  
The dataset should be a zip-file containing a single top-level folder which contains the `index.json` and `data` folder.  
Setting the `Type` field to `CINEMA_DB` or `CINEMA_DB_JSON` will map to this type.

### CINEMA_DB_PATH
A path to CinemaDB vtu files readable by the `CinemaDBNode`.  
The CinemaDBNode convertes vtu files readable by the [VTK HttpDataSetReader](https://kitware.github.io/vtk-js/examples/HttpDataSetReader.html).  
The dataset should be a zip-file containing a single folder with a `data.csv` and `data`-folder.  
Setting the `Type` field to `CINEMA_DB_PATH` will map to this type.

### POINT_ARRAY
TBD