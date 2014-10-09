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

* connection: connection parameters used to access data
* content: quick list of data available for publication
* layers: layers published using this store

```
{
    "name": "dem_tiff",
    "workspace": "medford",
    "description": "Medford Digital Elevation Model",
    "format": "GeoTIFF",
    "type": "FILE",
    "kind": "RASTER",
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
            "name": "elevation",
            "workspace": "medford",
            "title": "Medford, OR - Digital Elevation",
            "description": "50 Meters USGS 30 Meter Digital Elevation Model Color Shaded Relief of Medford, Oregon taken as of 01/23/2001.",
            "type": "raster",
            "geometry": "raster"
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.773,
                        42.493
                    ],
                    "south": 42.231,
                    "north": 42.755,
                    "east": -122.499,
                    "west": -123.047
                },
                "native": {
                    "center": [
                        -122.773,
                        42.493
                    ],
                    "south": 42.231,
                    "north": 42.755,
                    "east": -122.499,
                    "west": -123.047
                }
            },
            "content": "elevation",
        }
    ]
}
```

**HTTP 200 OK**: Example of vector store output


```
{
    "name": "med_shp",
    "workspace": "medford",
    "format": "Directory of spatial files",
    "description": "Medford Shapefiles",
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
            "keywords": [
                "features",
                "zoning"
            ],
            "name": "zoning",
            "geometry": "MultiPolygon"
        },
        {
            "title": "wetlands",
            "keywords": [
                "wetlands",
                "features"
            ],
            "name": "wetlands",
            "geometry": "MultiPolygon"
        },
        {
            "title": "schools",
            "keywords": [
                "schools",
                "features"
            ],
            "name": "schools",
            "geometry": "Point"
        },
        {
            "title": "bikelanes",
            "keywords": [
                "features",
                "bikelanes"
            ],
            "name": "bikelanes",
            "geometry": "MultiLineString"
        },
        {
            "title": "firestations",
            "keywords": [
                "features",
                "firestations"
            ],
            "name": "firestations",
            "geometry": "Point"
        },
        {
            "title": "streets",
            "keywords": [
                "features",
                "streets"
            ],
            "name": "streets",
            "geometry": "MultiLineString"
        },
        {
            "title": "hospital",
            "keywords": [
                "features",
                "hospital"
            ],
            "name": "hospital",
            "geometry": "Point"
        },
        {
            "title": "police",
            "keywords": [
                "police",
                "features"
            ],
            "name": "police",
            "geometry": "Point"
        },
        {
            "title": "buildings",
            "keywords": [
                "buildings",
                "features"
            ],
            "name": "buildings",
            "geometry": "MultiPolygon"
        },
        {
            "title": "parks",
            "keywords": [
                "parks",
                "features"
            ],
            "name": "parks",
            "geometry": "MultiPolygon"
        },
        {
            "title": "stormdrains",
            "keywords": [
                "stormdrains",
                "features"
            ],
            "name": "stormdrains",
            "geometry": "MultiLineString"
        },
        {
            "title": "citylimits",
            "keywords": [
                "citylimits",
                "features"
            ],
            "name": "citylimits",
            "geometry": "MultiPolygon"
        },
        {
            "title": "hydro",
            "keywords": [
                "features",
                "hydro"
            ],
            "name": "hydro",
            "geometry": "MultiLineString"
        },
        {
            "title": "taxlots",
            "keywords": [
                "features",
                "taxlots"
            ],
            "name": "taxlots",
            "geometry": "MultiPolygon"
        },
        {
            "title": "library",
            "keywords": [
                "library",
                "features"
            ],
            "name": "library",
            "geometry": "Point"
        }
    ],
    "layers": [
        {
            "content": "bikelanes",
            "title": "Medford, OR - Bike Lanes",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.854,
                        42.335499999999996
                    ],
                    "south": 42.256,
                    "north": 42.415,
                    "east": -122.762,
                    "west": -122.946
                },
                "native": {
                    "center": [
                        -122.854,
                        42.335499999999996
                    ],
                    "south": 42.256,
                    "north": 42.415,
                    "east": -122.762,
                    "west": -122.946
                }
            },
            "description": "Bike lanes in Jackson County, Oregon as of December 2008.",
            "name": "bikelanes",
            "type": "vector",
            "geometry": "MultiLineString"
        },
        {
            "content": "buildings",
            "title": "Medford, OR - Buildings",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.846,
                        42.3455
                    ],
                    "south": 42.287,
                    "north": 42.404,
                    "east": -122.777,
                    "west": -122.915
                },
                "native": {
                    "center": [
                        -122.846,
                        42.3455
                    ],
                    "south": 42.287,
                    "north": 42.404,
                    "east": -122.777,
                    "west": -122.915
                }
            },
            "description": "The building outlines for Medford, Oregon as of March 2009.",
            "name": "buildings",
            "type": "vector",
            "geometry": "MultiPolygon"
        },
        {
            "content": "citylimits",
            "title": "Medford, OR - City Limits",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.844,
                        42.343500000000006
                    ],
                    "south": 42.289,
                    "north": 42.398,
                    "east": -122.777,
                    "west": -122.911
                },
                "native": {
                    "center": [
                        -122.844,
                        42.343500000000006
                    ],
                    "south": 42.289,
                    "north": 42.398,
                    "east": -122.777,
                    "west": -122.911
                }
            },
            "description": "Local Jurisdiction of Medford, Oregon as of July 2009.",
            "name": "citylimits",
            "type": "vector",
            "geometry": "MultiPolygon"
        },
        {
            "content": "firestations",
            "title": "Medford, OR - Firestations",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.90700000000001,
                        42.3445
                    ],
                    "south": 42.251,
                    "north": 42.438,
                    "east": -122.772,
                    "west": -123.042
                },
                "native": {
                    "center": [
                        -122.90700000000001,
                        42.3445
                    ],
                    "south": 42.251,
                    "north": 42.438,
                    "east": -122.772,
                    "west": -123.042
                }
            },
            "description": "Location of Fire Stations in Jackson County as April 2009.",
            "name": "firestations",
            "type": "vector",
            "geometry": "Point"
        },
        {
            "content": "hospital",
            "title": "Medford, OR - Hospitals",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.84700000000001,
                        42.328500000000005
                    ],
                    "south": 42.317,
                    "north": 42.34,
                    "east": -122.831,
                    "west": -122.863
                },
                "native": {
                    "center": [
                        -122.84700000000001,
                        42.328500000000005
                    ],
                    "south": 42.317,
                    "north": 42.34,
                    "east": -122.831,
                    "west": -122.863
                }
            },
            "description": "Location of Hospitals in Jackson County, Oregon as of October 2006.",
            "name": "hospitals",
            "type": "vector",
            "geometry": "Point"
        },
        {
            "content": "hydro",
            "title": "Medford, OR - Hydro",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.84049999999999,
                        42.3435
                    ],
                    "south": 42.29,
                    "north": 42.397,
                    "east": -122.777,
                    "west": -122.904
                },
                "native": {
                    "center": [
                        -122.84049999999999,
                        42.3435
                    ],
                    "south": 42.29,
                    "north": 42.397,
                    "east": -122.777,
                    "west": -122.904
                }
            },
            "description": "US Fish & Wildlife National Wetlands Inventory of wetland linear features as of October 2000.",
            "name": "hydro",
            "type": "vector",
            "geometry": "MultiLineString"
        },
        {
            "content": "library",
            "title": "Medford, OR - Libraries",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.87899999999999,
                        42.337999999999994
                    ],
                    "south": 42.245,
                    "north": 42.431,
                    "east": -122.789,
                    "west": -122.969
                },
                "native": {
                    "center": [
                        -122.87899999999999,
                        42.337999999999994
                    ],
                    "south": 42.245,
                    "north": 42.431,
                    "east": -122.789,
                    "west": -122.969
                }
            },
            "description": "Location of Libraries in Jackson County, Oregon as of August 2006.",
            "name": "libraries",
            "type": "vector",
            "geometry": "Point"
        },
        {
            "content": "parks",
            "title": "Medford, OR - Parks",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.834,
                        42.346500000000006
                    ],
                    "south": 42.289,
                    "north": 42.404,
                    "east": -122.758,
                    "west": -122.91
                },
                "native": {
                    "center": [
                        -122.834,
                        42.346500000000006
                    ],
                    "south": 42.289,
                    "north": 42.404,
                    "east": -122.758,
                    "west": -122.91
                }
            },
            "description": "Open parks within Medford, Oregon.",
            "name": "parks",
            "type": "vector",
            "geometry": "MultiPolygon"
        },
        {
            "content": "police",
            "title": "Medford, OR - Police",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.8725,
                        42.3345
                    ],
                    "south": 42.239,
                    "north": 42.43,
                    "east": -122.778,
                    "west": -122.967
                },
                "native": {
                    "center": [
                        -122.8725,
                        42.3345
                    ],
                    "south": 42.239,
                    "north": 42.43,
                    "east": -122.778,
                    "west": -122.967
                }
            },
            "description": "Location of Police Stations in Jackson County, OR as April 2009.",
            "name": "police",
            "type": "vector",
            "geometry": "Point"
        },
        {
            "content": "schools",
            "title": "Medford, OR - Schools",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.87700000000001,
                        42.339
                    ],
                    "south": 42.24,
                    "north": 42.438,
                    "east": -122.792,
                    "west": -122.962
                },
                "native": {
                    "center": [
                        -122.87700000000001,
                        42.339
                    ],
                    "south": 42.24,
                    "north": 42.438,
                    "east": -122.792,
                    "west": -122.962
                }
            },
            "description": "Location of Jackson County, Oregon schools as of March 2009.",
            "name": "schools",
            "type": "vector",
            "geometry": "Point"
        },
        {
            "content": "stormdrains",
            "title": "Medford, OR - Storm Drains",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.84649999999999,
                        42.346000000000004
                    ],
                    "south": 42.295,
                    "north": 42.397,
                    "east": -122.783,
                    "west": -122.91
                },
                "native": {
                    "center": [
                        -122.84649999999999,
                        42.346000000000004
                    ],
                    "south": 42.295,
                    "north": 42.397,
                    "east": -122.783,
                    "west": -122.91
                }
            },
            "description": "Storm drains within Medford, Oregon.",
            "name": "stormdrains",
            "type": "vector",
            "geometry": "MultiLineString"
        },
        {
            "content": "streets",
            "title": "Medford, OR - Streets",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.8785,
                        42.339
                    ],
                    "south": 42.253,
                    "north": 42.425,
                    "east": -122.718,
                    "west": -123.039
                },
                "native": {
                    "center": [
                        -122.8785,
                        42.339
                    ],
                    "south": 42.253,
                    "north": 42.425,
                    "east": -122.718,
                    "west": -123.039
                }
            },
            "description": "All public streets within Jackson County, Oregon as of September 2009.",
            "name": "streets",
            "type": "vector",
            "geometry": "MultiLineString"
        },
        {
            "content": "taxlots",
            "title": "Medford, OR - Taxlots",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.75699646931122,
                        42.49987156161521
                    ],
                    "south": 42.003098003218795,
                    "north": 42.99664512001162,
                    "east": -122.28267851251977,
                    "west": -123.23131442610267
                },
                "native": {
                    "center": [
                        -122.75699646931122,
                        42.49987156161521
                    ],
                    "south": 42.003098003218795,
                    "north": 42.99664512001162,
                    "east": -122.28267851251977,
                    "west": -123.23131442610267
                }
            },
            "name": "taxlots",
            "type": "vector",
            "geometry": "MultiPolygon"
        },
        {
            "content": "wetlands",
            "title": "Medford, OR - Wetlands",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.8485,
                        42.345
                    ],
                    "south": 42.294,
                    "north": 42.396,
                    "east": -122.791,
                    "west": -122.906
                },
                "native": {
                    "center": [
                        -122.8485,
                        42.345
                    ],
                    "south": 42.294,
                    "north": 42.396,
                    "east": -122.791,
                    "west": -122.906
                }
            },
            "description": "US Fish & Wildlife National Wetlands Inventory of Jackson County, Oregon wetland areas as of October 2000.",
            "name": "wetlands",
            "type": "vector",
            "geometry": "MultiPolygon"
        },
        {
            "content": "zoning",
            "title": "Medford, OR - Zoning",
            "proj": {
                "unit": "degrees",
                "srs": "EPSG:4326",
                "type": "geographic"
            },
            "workspace": "medford",
            "bbox": {
                "lonlat": {
                    "center": [
                        -122.849,
                        42.3445
                    ],
                    "south": 42.291,
                    "north": 42.398,
                    "east": -122.787,
                    "west": -122.911
                },
                "native": {
                    "center": [
                        -122.849,
                        42.3445
                    ],
                    "south": 42.291,
                    "north": 42.398,
                    "east": -122.787,
                    "west": -122.911
                }
            },
            "description": "City Zones from the Jackson County City Planning as of April 2008.",
            "name": "zoning",
            "type": "vector",
            "geometry": "MultiPolygon"
        }
    ]
}
```