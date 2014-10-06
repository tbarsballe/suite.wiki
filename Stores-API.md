API for managing data storage (file, database or service).

* http://localhost:8080/geoserver/app/api/stores/medford <br/> list stores in workspace
* http://localhost:8080/geoserver/app/api/stores/medford/med_shp <br/> details on data storage

### LIST

List data storage:

**HTTP 200 OK**:

```
[ { "enabled": true,
    "workspace": "medford",
    "description": "Medford Digital Elevation Model",
    "name": "dem_tiff",
    "format": "GeoTIFF",
    "type": "GENERIC",
    "kind": "RASTER"
  },
  { "enabled": true,
    "workspace": "medford",
    "description": "Medford Shapefiles",
    "name": "med_shp",
    "format": "Directory of spatial files",
    "type": "FILE",
    "kind": "VECTOR"
  }
]
```

Where:

 * format: Datastore name provided by GeoTools (so while we cannot change this directly it may be useful)
 * type: is an educated guess based on data storage connection parameters. 
   
   * FILE: If the connection parameters include a file or directory (or if the url refers to a File). Connecting requires file selection.
   * DATABASE: If the connection parameters include dbtype. Connecting requires test of database connection.
   * SERVICE: For cascading WMS or WFS. Connecting requires test of GetCapabilities URL.
   * GENERIC: No special user-interface required

* kind: kind of content being represented.
  
  * RASTER: Raster "Coverage Store" information.
  * VECTOR: Vector "Data Store" information.
  * CASCADE: Used for external WMS Service.
  * OTHER: Not currently used.

### GET Store

**HTTP 200 OK**:

```
{ "enabled": true,
  "connection": {
    "url": "file:workspaces\/medford\/data",
    "namespace": "http:\/\/medford.opengeo.org"
  },
  "workspace": "medford",
  "description": "Medford Shapefiles",
  "name": "med_shp",
  "format": "Directory of spatial files",
  "type": "FILE",
  "kind": "VECTOR"
}
```