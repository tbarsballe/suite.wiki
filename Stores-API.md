API for managing data storage (file, database or service).

* [http://localhost:8080/geoserver/app/api/stores/medford](http://localhost:8080/geoserver/app/api/stores/medford) <br/> list stores in workspace
* [http://localhost:8080/geoserver/app/api/stores/medford/med_shp](http://localhost:8080/geoserver/app/api/stores/medford/med_shp) <br/> details on data storage

### LIST

List data storage:

* app/api/stores/\<workspace\>/
* [http://localhost:8080/geoserver/app/api/stores/medford](http://localhost:8080/geoserver/app/api/stores/medford) 

**HTTP 200 OK**:

```
[
    {
        "enabled": true,
        "source": "workspaces/medford/data/dem.tif",
        "workspace": "medford",
        "description": "Medford Digital Elevation Model",
        "name": "dem_tiff",
        "format": "GeoTIFF",
        "type": "FILE",
        "kind": "RASTER"
    },
    {
        "enabled": true,
        "source": "workspaces/medford/data/",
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
 
 * source: is a summary of connection parameters providing a rough indication data provider
 * format: Datastore name provided by GeoTools (so while we cannot change this directly it may be useful)
 * type: is an educated guess based on data storage connection parameters. 
   
   * FILE: If the connection parameters include a file or directory (or if the url refers to a File). Connecting requires file selection.
   * DATABASE: If the connection parameters include dbtype. Connecting requires test of database connection.
   * WEB: For cascading WMS or WFS. Connecting requires test of GetCapabilities URL.
   * GENERIC: No special user-interface required

* kind: kind of content being represented.
  
  * RASTER: Raster "Coverage Store" information.
  * VECTOR: Vector "Data Store" information.
  * SERVICE: Used for external WMS Service.
  * UNKNOWN: Not currently used.

### GET Store

Access store definition:

* app/api/stores/\<worksapce\>/\<store\>
* [http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff](http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff)
* [http://localhost:8080/geoserver/app/api/stores/medford/med_shp](http://localhost:8080/geoserver/app/api/stores/medford/med_shp)

**HTTP 200 OK**: Example of raster store output

```
{ "enabled": true,
  "source": "data directory > workspaces\/medford\/data\/dem.tif",
  "workspace": "medford",
  "description": "Medford Digital Elevation Model",
  "name": "dem_tiff",
  "format": "GeoTIFF",
  "type": "FILE",
  "url": "file:workspaces\/medford\/data\/dem.tif",
  "kind": "RASTER"
}
```

**HTTP 200 OK**: Example of vector store output

```
{
  "enabled": true,
  "connection": {
    "url": "file:workspaces\/medford\/data",
    "namespace": "http:\/\/medford.opengeo.org"
  },
  "source": "data directory > workspaces\/medford\/data\/",
  "workspace": "medford",
  "description": "Medford Shapefiles",
  "name": "med_shp",
  "format": "Directory of spatial files",
  "type": "FILE",
  "kind": "VECTOR"
}
```