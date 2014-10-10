API for managing data storage (file, database or service).

* app/api/stores/\<workspace\> <br/> list stores in workspace
* app/api/stores/\<workspace\>/\<store\> <br/> details on data storage

### LIST

List data storage:

* app/api/stores/\<workspace\>
* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford)
* [http://localhost:8080/geoserver/app/api/stores/medford](http://localhost:8080/geoserver/app/api/stores/medford):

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

Shapefile:

```
    {
        "enabled": true,
        "source": "workspaces/medford/data/hydro.shp",
        "workspace": "medford",
        "description": "Hydrology",
        "name": "hydrology",
        "format": "Shapefile",
        "type": "FILE",
        "kind": "VECTOR"
    }
```

Shapefile directory:

````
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
```

PostGIS: (disabled due to database being down)

```
    {
        "enabled": false,
        "source": "localhost:5432/postgis/training/public",
        "workspace": "medford",
        "description": "training database",
        "name": "training",
        "format": "PostGIS",
        "type": "DATABASE",
        "kind": "VECTOR"
    }
```

GeoTIFF
```
    {
        "enabled": true,
        "source": "workspaces/medford/data/dem.tif",
        "workspace": "medford",
        "description": "Medford Digital Elevation Model",
        "name": "dem_tiff",
        "format": "GeoTIFF",
        "type": "FILE",
        "kind": "RASTER"
    }
]
```

ArcGRID:

```
    {
        "enabled": true,
        "source": "/Users/jody/Data/spearfish_elevation/elevation.asc",
        "workspace": "medford",
        "description": "Elevation from Spearfish",
        "name": "elevation",
        "format": "ArcGrid",
        "type": "FILE",
        "kind": "RASTER"
    }
```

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
        "trace": [
            "<trace1>",
            ...
        ]
    },
    "layers": [
        {
            "workspace": "<workspace>",
            "name": "<layer>"
        }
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
* *error* documents any issues preventing store from being used
* *resources* list of data available for publication
* *layers* layers published using this store

[Shapefile](http://localhost:8080/geoserver/app/api/stores/medford/hydrology):

```
{
    "name": "hydrology",
    "workspace": "medford",
    "enabled": true,
    "description": "Hydrology",
    "format": "Shapefile",
    "source": "workspaces/medford/data/hydro.shp",
    "type": "FILE",
    "kind": "VECTOR",
    "connection": {
        "memory mapped buffer": "true",
        "timezone": "America/Vancouver",
        "fstype": "shape",
        "create spatial index": "true",
        "charset": "ISO-8859-1",
        "filetype": "shapefile",
        "enable spatial index": "true",
        "cache and reuse memory maps": "true",
        "url": "file:workspaces/medford/data/hydro.shp",
        "namespace": "http://medford.opengeo.org"
    },
    "layers": [
        {
            "name": "hydrology",
            "workspace": "medford"
        }
    ],
    "resources": [
        {
            "name": "hydro",
            "layers": [
                {
                    "name": "hydrology",
                    "workspace": "medford"
                }
            ]
        }
    ]
}
```

[GeoTIFF](http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff):

```
{
    "name": "dem_tiff",
    "workspace": "medford",
    "enabled": true,
    "description": "Medford Digital Elevation Model",
    "format": "GeoTIFF",
    "source": "workspaces/medford/data/dem.tif",
    "type": "FILE",
    "kind": "RASTER",
    "connection": {
        "raster": "file:workspaces/medford/data/dem.tif"
    },
    "layers": [
        {
            "name": "elevation",
            "workspace": "medford"
        }
    ],
    "resources": [
        {
            "name": "dem",
            "layers": [
                {
                    "name": "elevation",
                    "workspace": "medford"
                }
            ]
        }
    ]
}
```

PostGIS: Disabled due to error

```
{
    "workspace": "medford",
    "name": "training",
    "description": "training database",
    "format": "PostGIS",
    "type": "DATABASE",
    "kind": "VECTOR",
    "source": "localhost:5432/postgis/training/public",
    "connection": {
        "Connection timeout": "20",
        "port": "5432",
        "passwd": "postgres",
        "dbtype": "postgis",
        "host": "localhost",
        "Evictor tests per run": "3",
        "validate connections": "true",
        "encode functions": "false",
        "max connections": "10",
        "Support on the fly geometry simplification": "true",
        "database": "training",
        "Max connection idle time": "300",
        "Evictor run periodicity": "300",
        "namespace": "http://medford.opengeo.org",
        "schema": "public",
        "Test while idle": "true",
        "Loose bbox": "true",
        "Expose primary keys": "false",
        "create database": "false",
        "Max open prepared statements": "50",
        "fetch size": "1000",
        "preparedStatements": "false",
        "Estimated extends": "true",
        "user": "postgres",
        "min connections": "1"
    },
    "enabled": false,
    "error": {
        "message": "Unable to obtain connection: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
        "trace": [
            "java.io.IOException",
            "java.lang.RuntimeException: Unable to obtain connection: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
            "org.apache.commons.dbcp.SQLNestedException: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
            "org.postgresql.util.PSQLException: Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.",
            "java.net.ConnectException: Connection refused"
        ]
    },
    "layers": [
        {
            "workspace": "medford",
            "name": "roads"
        }
    ]
}
```


[Shapefile Directory](http://localhost:8080/geoserver/app/api/stores/medford/med_shp):

```
{
    "name": "med_shp",
    "workspace": "medford",
    "enabled": true,
    "description": "Medford Shapefiles",
    "format": "Directory of spatial files",
    "source": "workspaces/medford/data/",
    "type": "FILE",
    "kind": "VECTOR",
    "connection": {
        "url": "file:workspaces/medford/data",
        "namespace": "http://medford.opengeo.org"
    },
    "layers": [
        {
            "name": "bikelanes",
            "workspace": "medford"
        },
        {
            "name": "buildings",
            "workspace": "medford"
        },
        {
            "name": "citylimits",
            "workspace": "medford"
        },
        {
            "name": "firestations",
            "workspace": "medford"
        },
        {
            "name": "hospitals",
            "workspace": "medford"
        },
        {
            "name": "hydro",
            "workspace": "medford"
        },
        {
            "name": "libraries",
            "workspace": "medford"
        },
        {
            "name": "parks",
            "workspace": "medford"
        },
        {
            "name": "police",
            "workspace": "medford"
        },
        {
            "name": "schools",
            "workspace": "medford"
        },
        {
            "name": "stormdrains",
            "workspace": "medford"
        },
        {
            "name": "streets",
            "workspace": "medford"
        },
        {
            "name": "taxlots",
            "workspace": "medford"
        },
        {
            "name": "wetlands",
            "workspace": "medford"
        },
        {
            "name": "zoning",
            "workspace": "medford"
        }
    ],
    "resources": [
        {
            "name": "zoning",
            "layers": [
                {
                    "name": "zoning",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "wetlands",
            "layers": [
                {
                    "name": "wetlands",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "schools",
            "layers": [
                {
                    "name": "schools",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "bikelanes",
            "layers": [
                {
                    "name": "bikelanes",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "firestations",
            "layers": [
                {
                    "name": "firestations",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "streets",
            "layers": [
                {
                    "name": "streets",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "hospital",
            "layers": [
                {
                    "name": "hospitals",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "police",
            "layers": [
                {
                    "name": "police",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "buildings",
            "layers": [
                {
                    "name": "buildings",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "parks",
            "layers": [
                {
                    "name": "parks",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "stormdrains",
            "layers": [
                {
                    "name": "stormdrains",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "citylimits",
            "layers": [
                {
                    "name": "citylimits",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "hydro",
            "layers": [
                {
                    "name": "hydro",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "taxlots",
            "layers": [
                {
                    "name": "taxlots",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "library",
            "layers": [
                {
                    "name": "libraries",
                    "workspace": "medford"
                }
            ]
        }
    ]
}
```

[ArcGrid](http://localhost:8080/geoserver/app/api/stores/medford/elevation):

```
{
    "workspace": "medford",
    "name": "elevation",
    "description": "Elevation from Spearfish",
    "format": "ArcGrid",
    "source": "/Users/jody/Data/spearfish_elevation/elevation.asc",
    "type": "FILE",
    "kind": "RASTER",
    "connection": {
        "raster": "file:///Users/jody/Data/spearfish_elevation/elevation.asc"
    },
    "enabled": true,
    "resources": [
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "elevation"
                },
                {
                    "workspace": "medford",
                    "name": "height"
                }
            ],
            "name": "elevation"
        }
    ],
    "layers": [
        {
            "workspace": "medford",
            "name": "height"
        }
    ]
}
```