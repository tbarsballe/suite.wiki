API for managing maps (represented in GeoServer admin as a LayerGroup).

* GET [http://localhost:8080/geoserver/app/api/maps/medford](http://localhost:8080/geoserver/app/api/maps/medford) <br/> list maps in workspace
* GET [http://localhost:8080/geoserver/app/api/maps/medford/medford](http://localhost:8080/geoserver/app/api/maps/medford/medford) <br/> map definition
* POST http://localhost:8080/geoserver/app/api/maps/medford <br/> create with name provided by json object
* DELETE http://localhost:8080/geoserver/app/api/maps/medford/medford
* PATCH http://localhost:8080/geoserver/app/api/maps/medford/medford <br/> partial update
* PUT http://localhost:8080/geoserver/app/api/maps/medford/medford <br/> update content

# Get Maps

List of maps available for use.

* GET api/maps/\<workspace\>
* GET [http://localhost:8080/geoserver/app/api/maps/medford](http://localhost:8080/geoserver/app/api/maps/medford)

## Response:

**HTTP 200 OK**

```
[ { "abstract": "Spatial data courtesy of the City of Medford, Oregon <http:\/\/www.ci.medford.or.us\/> and the Jackson County Geographic Information System (GIS) Services <http:\/\/www.smartmap.org\/>.",
    "title": "Medford, OR",
    "proj": {
      "unit": "degrees",
      "srs": "EPSG:4326",
      "type": "geographic"
    },
    "workspace": "medford",
    "bbox": {
      "center": [
        -122.849,
        42.3445
      ],
      "south": 42.291,
      "north": 42.398,
      "east": -122.787,
      "west": -122.911
    },
    "layer_count": 13,
    "name": "medford",
    "modified": "Mon, 06 Oct 2014 16:21:53 GMT"
  }
]
```

Where:

* metadata: author, created, modified and change are optional
* modified filled in from file handle so you have something
* layer_count includes both layers and group layers

# Get Map

Map definition including list of layers.

* GET [http://localhost:8080/geoserver/app/api/maps/medford/medford](http://localhost:8080/geoserver/app/api/maps/medford/medford)

**HTTP 200 OK**

```
{ "name": "medford",
  "workspace": "medford",
  "title": "Medford, OR",
  "abstract": "Spatial data courtesy of the City of Medford, Oregon <http:\/\/www.ci.medford.or.us\/> and the Jackson County Geographic Information System (GIS) Services <http:\/\/www.smartmap.org\/>.",
  "proj": {
    "unit": "degrees",
    "srs": "EPSG:4326",
    "type": "geographic"
  },
  "bbox": {
    "center": [
      -122.849,
      42.3445
    ],
    "south": 42.291,
    "north": 42.398,
    "east": -122.787,
    "west": -122.911
  },
  "author":"admin",
  "created":"Wed, 24 Sep 2014 01:08:21 GMT",
  "modified": "Mon, 06 Oct 2014 16:21:53 GMT"
  "change":"initial creation",
  "layer_count": 13,
  "layers": [
    { "workspace": "medford", "name": "schools", resource: "schools"},
    { "workspace": "medford", "name": "education", resource: "schools"},
    { "workspace": "medford", "name": "police", resource: "police" },
    { "workspace": "medford", "name": "hospitals", resource: "hospitals"  },
    { "workspace": "medford", "name": "wetlands", resource: "wetlands"  },
    { "workspace": "medford", "name": "hydro", resource: "hydro"  },
    { "workspace": "medford", "name": "streets", resource: "streets"  },
    { "workspace": "medford", "name": "parks", resource: "parks"  },
    { "workspace": "medford", "name": "zoning", resource: "zoning"  },
    { "workspace": "medford", "name": "buildings", resource: "buildings"  },
    { "workspace": "medford", "name": "citylimits", resource: "citylimits"  },
    { "workspace": "medford", "name": "elevation", resource: "elevation"  },
    { "workspace": "basemap", "name": "cultural", "group": "single", "layer_count": 3 },
  ],
  "metadata": { "background": "#CCDCAB"}
  }
}
```

Notes:

* contained layers indicate which resource
* contained groups describe mode and layer_count
* Additional metadata can be added, such as background shown above


# POST Map

Creates a new map.


# DELETE Map

Deletes an existing map.

# PUT Map

Edits an existing map.
