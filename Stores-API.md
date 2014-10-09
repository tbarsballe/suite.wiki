API for managing data storage (file, database or service).

* [http://localhost:8080/geoserver/app/api/stores/medford](http://localhost:8080/geoserver/app/api/stores/medford) <br/> list stores in workspace
* [http://localhost:8080/geoserver/app/api/stores/medford/med_shp](http://localhost:8080/geoserver/app/api/stores/medford/med_shp) <br/> details on data storage

### LIST

List data storage:

* app/api/stores/\<workspace\>/
* [http://localhost:8080/geoserver/app/api/stores/medford](http://localhost:8080/geoserver/app/api/stores/medford) 

**HTTP 200 OK**:

```
[   {   "name": <name>,
        "workspace": <workspace>,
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
 
 * *worksapce* and *name* identify the store
 * *source* provides a summary of the connection parameters indicating file/directory/service used
 * *format* documents the GeoTools implementation used - so while we cannot change this directly it may be useful
 * *type* is an educated guess of data provider based on data storage connection parameters:
   
   * FILE: If the connection parameters include a file or directory (or if the url refers to a File). Connecting requires file selection.
   * DATABASE: If the connection parameters include dbtype. Connecting requires test of database connection.
   * WEB: For cascading WMS or WFS. Connecting requires test of GetCapabilities URL.
   * GENERIC: No special user-interface required

* *kind* is am educated guess of content based on data storage connection parameters:
  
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
* [http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff](http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff)
* [http://localhost:8080/geoserver/app/api/stores/medford/med_shp](http://localhost:8080/geoserver/app/api/stores/medford/med_shp)

**HTTP 200 OK**: Example of raster store output

Summary:

 * *workspace* and *name* for store identification
 * *source* indicating file/directory/service used
 * *format* documents the GeoTools implementation used
 * *type* (FILE,DATABASE,WEB,GENERIC) educated guess of data provider
 * *kind* (RASTER,VECTOR,SERVICE,UNKNOWN) educated guess of content

Details:

* *enabled* stores may be disabled due to connector error, or manually during database upgrade
* *error* documents any issues preventing store from being used
* *connection* parameters used for data access
* *content* simple list of data available for publication
* *layers* layers published using this store

```
{
    "name": "dem_tiff",
    "workspace": "medford",
    "description": "Medford Digital Elevation Model",
    "format": "GeoTIFF",
    "type": "FILE",
    "kind": "RASTER"
    "enabled": true,
    "connection": {
        "raster": "file:workspaces/medford/data/dem.tif"
    },
    "source": "workspaces/medford/data/dem.tif",
    "contents": [
        {
            "name": "dem",
            "geometry": "raster"
        }
    ],
    "layers": [
        {
            "content": "elevation",
            "title": "Medford, OR - Digital Elevation",
            "description": "50 Meters USGS 30 Meter Digital Elevation Model Color Shaded Relief of Medford, Oregon taken as of 01/23/2001.",
            "name": "elevation",
            "type": "raster"
        }
    ],
}
```

**HTTP 200 OK**: Example of vector store output

* content: able to pull title and geometry from data (this may be cut to avoid data access)
* layers: 

```
{
    "name": "med_shp",
    "workspace": "medford",
    "description": "Medford Shapefiles",
    "format": "Directory of spatial files",
    "type": "FILE",
    "kind": "VECTOR",
    "enabled": true,
    "connection": {
        "url": "file:workspaces/medford/data",
        "namespace": "http://medford.opengeo.org"
    },
    "source": "workspaces/medford/data/",
    "contents": [
        {
            "title": "zoning",
            "name": "zoning",
            "geometry": "MultiPolygon"
        },
        {
            "title": "wetlands",
            "name": "wetlands",
            "geometry": "MultiPolygon"
        },
        {
            "title": "schools",
            "name": "schools",
            "geometry": "Point"
        },
        {
            "title": "bikelanes",
            "name": "bikelanes",
            "geometry": "MultiLineString"
        },
        {
            "title": "firestations",
            "name": "firestations",
            "geometry": "Point"
        },
        {
            "title": "streets",
            "name": "streets",
            "geometry": "MultiLineString"
        },
        {
            "title": "hospital",
            "name": "hospital",
            "geometry": "Point"
        },
        {
            "title": "police",
            "name": "police",
            "geometry": "Point"
        },
        {
            "title": "buildings",
            "name": "buildings",
            "geometry": "MultiPolygon"
        },
        {
            "title": "parks",
            "name": "parks",
            "geometry": "MultiPolygon"
        },
        {
            "title": "stormdrains",
            "name": "stormdrains",
            "geometry": "MultiLineString"
        },
        {
            "title": "citylimits",
            "name": "citylimits",
            "geometry": "MultiPolygon"
        },
        {
            "title": "hydro",
            "name": "hydro",
            "geometry": "MultiLineString"
        },
        {
            "title": "taxlots",
            "name": "taxlots",
            "geometry": "MultiPolygon"
        },
        {
            "title": "library",
            "name": "library",
            "geometry": "Point"
        }
    ],
    "layers": [
        {
            "content": "bikelanes",
            "title": "Medford, OR - Bike Lanes",
            "description": "Bike lanes in Jackson County, Oregon as of December 2008.",
            "name": "bikelanes",
            "type": "vector"
        },
        {
            "content": "buildings",
            "title": "Medford, OR - Buildings",
            "description": "The building outlines for Medford, Oregon as of March 2009.",
            "name": "buildings",
            "type": "vector"
        },
        {
            "content": "citylimits",
            "title": "Medford, OR - City Limits",
            "description": "Local Jurisdiction of Medford, Oregon as of July 2009.",
            "name": "citylimits",
            "type": "vector"
        },
        {
            "content": "firestations",
            "title": "Medford, OR - Firestations",
            "description": "Location of Fire Stations in Jackson County as April 2009.",
            "name": "firestations",
            "type": "vector"
        },
        {
            "content": "hospital",
            "title": "Medford, OR - Hospitals",
            "description": "Location of Hospitals in Jackson County, Oregon as of October 2006.",
            "name": "hospitals",
            "type": "vector"
        },
        {
            "content": "hydro",
            "title": "Medford, OR - Hydro",
            "description": "US Fish & Wildlife National Wetlands Inventory of wetland linear features as of October 2000.",
            "name": "hydro",
            "type": "vector"
        },
        {
            "content": "library",
            "title": "Medford, OR - Libraries",
            "description": "Location of Libraries in Jackson County, Oregon as of August 2006.",
            "name": "libraries",
            "type": "vector"
        },
        {
            "content": "parks",
            "title": "Medford, OR - Parks",
            "description": "Open parks within Medford, Oregon.",
            "name": "parks",
            "type": "vector"
        },
        {
            "content": "police",
            "title": "Medford, OR - Police",
            "description": "Location of Police Stations in Jackson County, OR as April 2009.",
            "name": "police",
            "type": "vector"
        },
        {
            "content": "schools",
            "title": "Medford, OR - Schools",
            "description": "Location of Jackson County, Oregon schools as of March 2009.",
            "name": "schools",
            "type": "vector"
        },
        {
            "content": "stormdrains",
            "title": "Medford, OR - Storm Drains",
            "description": "Storm drains within Medford, Oregon.",
            "name": "stormdrains",
            "type": "vector"
        },
        {
            "content": "streets",
            "title": "Medford, OR - Streets",
            "description": "All public streets within Jackson County, Oregon as of September 2009.",
            "name": "streets",
            "type": "vector"
        },
        {
            "content": "taxlots",
            "title": "Medford, OR - Taxlots",
            "name": "taxlots",
            "type": "vector"
        },
        {
            "content": "wetlands",
            "title": "Medford, OR - Wetlands",
            "description": "US Fish & Wildlife National Wetlands Inventory of Jackson County, Oregon wetland areas as of October 2000.",
            "name": "wetlands",
            "type": "vector"
        },
        {
            "content": "zoning",
            "title": "Medford, OR - Zoning",
            "description": "City Zones from the Jackson County City Planning as of April 2008.",
            "name": "zoning",
            "type": "vector"
        }
    ]
}
```