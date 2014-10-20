API for managing data storage (file, database or service).

* app/api/stores/\<workspace\>
  
  * [GET](#list) - quick list stores in workspace (does not hit disk/service)

* app/api/stores/\<workspace\>/\<store\>
  
  * [GET](#get) - details on data storage, focus on connection parameters
  
  * [POST](#post) - create a new store

  * (not implemented until needed) [PUT](#put) - replace store with new definition
  
  * [PATCH](#patch) - update store in place using a partial definition

  * [DELETE](#delete) - remove store (if all layers removed). Use recurse=true to force the removal of all layers.

* app/api/stores/\<workspace\>/\<store\>/\<resource\>

  * [GET](#resource) - grab resource details (including raw schema)

<a name="list"/>
### LIST

List data storage:

* app/api/stores/\<workspace\>
* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford)
* [http://localhost:8080/geoserver/app/api/stores/medford](http://localhost:8080/geoserver/app/api/stores/medford)

**HTTP 200 OK**:

```
[   {   "workspace": <workspace>,
        "name": <name>,
        "description": <abstract>,
        "source": <source>,
        "format": <format>,
        "type": <type>,
        "kind": <vector>
        "enabled": <enabled>,
    },
    <store description>,
    ...
    <store description>
]
```

Where:
 
 * *workspace* and *name* identify the store
 * *description* text abstract
 * *source* provides a summary of the connection parameters indicating file/directory/service used
 * *format* documents the GeoTools implementation used - so while we cannot change this directly it may be useful
 * *type* is an educated guess of data provider based on data storage connection parameters:
   
   * FILE: If the connection parameters include a file or directory (or if the url refers to a File). Connecting requires file selection.
   * DATABASE: If the connection parameters include dbtype. Connecting requires test of database connection.
   * WEB: For cascading WMS or WFS. Connecting requires test of GetCapabilities URL.
   * GENERIC: No special user-interface required

* *kind* is an educated guess of content based on data storage connection parameters:
  
  * RASTER: Raster "Coverage Store" information.
  * VECTOR: Vector "Data Store" information.
  * SERVICE: Used for external WMS Service.
  * UNKNOWN: Not currently used.

* *enabled* stores may be disabled due to connector error, or manually during database upgrade

### GET Store

Access store definition:

* app/api/stores/\<worksapce\>/\<store\>
* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/dem_tiff](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/dem_tiff)
* [http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff](http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff)

HTTP OK:

```
[   "workspace": <workspace>,
    "name": <name>,
    "description": <abstract>,
    "source": <source>,
    "format": <format>,
    "type": <type>,
    "kind": <vector>
    "enabled": <enabled>,
    "connection": {
        "<key>: "<value",
    },
    "error": {
        "message": "<message>",
        "cause": [
            "<trace1>",
            ...
        ],
        "stack": "<stack>"
    },
    "resources": [
        {   "name":"<native name>",
            "namespace":"<gml namespace>",
            "schema": <native schema>,
            "layers": [
               {
                 "workspace": "<workspace>",
                 "name": "<layer>"
               }
            ]
        }
    ],
    "layers": [
        <detailed layer definition>
    ],
}
```

Summary:

 * *workspace* and *name* for store identification
 * *source* indicating file/directory/service used
 * *format* documents the GeoTools implementation used
 * *type* (FILE,DATABASE,WEB,GENERIC) educated guess of data provider
 * *kind* (RASTER,VECTOR,SERVICE,UNKNOWN) educated guess of content

Details:

* *connection* parameters used for data access
* *enabled* stores may be disabled due to connector error, or manually during database upgrade
* *error* describe message/stack/cause for an issue preventing store from being used
* *resources* list of data available for publication, use of native name/schema, layers used to publish
* *layers* layers published using this store, see [Layers-API](Layers-API)

[Shapefile](http://localhost:8080/geoserver/app/api/stores/medford/hydrology):

* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/hydrology](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/hydrology)
  
  Good example of resource srs being unknown, and then filled in by the user for the published layer.


[GeoTIFF](http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff):

* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/dem_tiff](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/dem_tiff)
  

[PostGIS](http://localhost:8080/geoserver/app/api/stores/medford/postgis): Disabled due to error

```
    ...
    "error": {
        "message": "Unable to obtain connection: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
        "cause": [
            "java.io.IOException",
            "java.lang.RuntimeException: Unable to obtain connection: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
            "org.apache.commons.dbcp.SQLNestedException: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
            "org.postgresql.util.PSQLException: Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.",
            "java.net.ConnectException: Connection refused"
        ],
        "trace": "java.io.IOException\n\tat org.geoserver.catalog.ResourcePool.getDataStore(ResourcePool.java:623)..."
    },
    ...
```

[Shapefile Directory](http://localhost:8080/geoserver/app/api/stores/medford/med_shp):

* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/med_shp](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/med_shp)
  
  Modify example to show *zone* being published twice, and *stormdrains* being unpublished.

[ArcGrid](http://localhost:8080/geoserver/app/api/stores/medford/elevation): (shows use of absolute path)

* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/elevation](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/elevation)
  
  Example shows the use of an absolute path.

```
{   ...
    "source": "/Users/jody/Data/spearfish_elevation/elevation.asc",
    ...
    "connection": {
        "raster": "file:///Users/jody/Data/spearfish_elevation/elevation.asc"
    },
    ...
}
```