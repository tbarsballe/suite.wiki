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
    "workspace": "medford",
    "name": "hydrology",
    "description": "Hydrology",
    "source": "workspaces/medford/data/hydro.shp",
    "format": "Shapefile",
    "type": "FILE",
    "kind": "VECTOR",
    "connection": {
        "memory mapped buffer": "true",
        "timezone": "America/Vancouver",
        "fstype": "shape",
        "create spatial index": "true",
        "charset": "ISO-8859-1",
        "filetype": "shapefile",
        "cache and reuse memory maps": "true",
        "enable spatial index": "true",
        "url": "file:workspaces/medford/data/hydro.shp",
        "namespace": "http://medford.opengeo.org"
    },
    "enabled": true,
    "resources": [
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "hydrology"
                },
                {
                    "workspace": "medford",
                    "name": "hydro"
                }
            ],
            "name": "hydro"
        }
    ],
    "layers": [
        {
            "workspace": "medford",
            "name": "hydrology"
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


Shapefile Directory:

```
{   "workspace": "medford",
    "name": "med_shp",
    "description": "Medford Shapefiles",
    "format": "Directory of spatial files",
    "type": "FILE",
    "kind": "VECTOR",
    "source": "workspaces/medford/data/",
    "connection": {
        "url": "file:workspaces/medford/data",
        "namespace": "http://medford.opengeo.org"
    },
    "enabled": true,
    "resources": [
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "zoning"
                }
            ],
            "name": "zoning"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "wetlands"
                }
            ],
            "name": "wetlands"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "schools"
                }
            ],
            "name": "schools"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "bikelanes"
                }
            ],
            "name": "bikelanes"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "firestations"
                }
            ],
            "name": "firestations"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "streets"
                },
                {
                    "workspace": "medford",
                    "name": "roads"
                }
            ],
            "name": "streets"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "hospitals"
                }
            ],
            "name": "hospital"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "police"
                }
            ],
            "name": "police"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "buildings"
                }
            ],
            "name": "buildings"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "parks"
                }
            ],
            "name": "parks"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "stormdrains"
                }
            ],
            "name": "stormdrains"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "citylimits"
                }
            ],
            "name": "citylimits"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "hydrology"
                },
                {
                    "workspace": "medford",
                    "name": "hydro"
                }
            ],
            "name": "hydro"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "taxlots"
                }
            ],
            "name": "taxlots"
        },
        {
            "layers": [
                {
                    "workspace": "medford",
                    "name": "libraries"
                }
            ],
            "name": "library"
        }
    ],
    "layers": [
        {
            "workspace": "medford",
            "name": "bikelanes"
        },
        {
            "workspace": "medford",
            "name": "buildings"
        },
        {
            "workspace": "medford",
            "name": "citylimits"
        },
        {
            "workspace": "medford",
            "name": "firestations"
        },
        {
            "workspace": "medford",
            "name": "hospitals"
        },
        {
            "workspace": "medford",
            "name": "hydro"
        },
        {
            "workspace": "medford",
            "name": "libraries"
        },
        {
            "workspace": "medford",
            "name": "parks"
        },
        {
            "workspace": "medford",
            "name": "police"
        },
        {
            "workspace": "medford",
            "name": "schools"
        },
        {
            "workspace": "medford",
            "name": "stormdrains"
        },
        {
            "workspace": "medford",
            "name": "streets"
        },
        {
            "workspace": "medford",
            "name": "taxlots"
        },
        {
            "workspace": "medford",
            "name": "wetlands"
        },
        {
            "workspace": "medford",
            "name": "zoning"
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