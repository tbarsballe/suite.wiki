API for managing maps (represented in GeoServer admin as a LayerGroup).

* GET [http://localhost:8080/geoserver/app/api/maps/medford](http://localhost:8080/geoserver/app/api/maps/medford) <br/> list maps in workspace
* GET [http://localhost:8080/geoserver/app/api/maps/medford/medford](http://localhost:8080/geoserver/app/api/maps/medford/medford) <br/> map definition
* POST http://localhost:8080/geoserver/app/api/maps/medford <br/> create with name provided by json object
* DELETE http://localhost:8080/geoserver/app/api/maps/medford/medford
* PATCH http://localhost:8080/geoserver/app/api/maps/medford/medford <br/> partial update
* PUT http://localhost:8080/geoserver/app/api/maps/medford/medford <br/> update content

## List Maps

List of maps available for use.

* GET api/maps/\<workspace\>
* GET [http://localhost:8080/geoserver/app/api/maps/medford](http://localhost:8080/geoserver/app/api/maps/medford)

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
    "layer_count": 11,
    "name": "medford",
    "modified": "Mon, 06 Oct 2014 16:21:53 GMT"
  }
]
```

## Get Map

Map definition including list of layers.

* GET [http://localhost:8080/geoserver/app/api/maps/medford/medford](http://localhost:8080/geoserver/app/api/maps/medford/medford)

**HTTP 200 OK**

```
{ "name": "medford",
  "workspace": "medford",
  "title": "Medford, OR",
  "description": "Spatial data courtesy of the City of Medford, Oregon <http:\/\/www.ci.medford.or.us\/> and the Jackson County Geographic Information System (GIS) Services <http:\/\/www.smartmap.org\/>.",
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
  "created":"Wednesday, 24 September 2014 1:08 pm",
  "modified":"Monday, 6 October 2014 19:22 am",
  "change":"initial creation",
  "layer_count": 11,
  "layers": [
    { "workspace": "medford", "name": "schools" },
    { "workspace": "medford", "name": "police" },
    { "workspace": "medford", "name": "hospitals" },
    { "workspace": "medford", "name": "wetlands" },
    { "workspace": "medford", "name": "hydro" },
    { "workspace": "medford", "name": "streets" },
    { "workspace": "medford", "name": "parks" },
    { "workspace": "medford", "name": "zoning" },
    {  "workspace": "medford", "name": "buildings" },
    {  "workspace": "medford", "name": "citylimits" },
    {  "workspace": "medford", "name": "elevation" }
  ]
}
```

Where:

* metadata: author, created, modified and change are optional.
* created and modified: insert appropriate ISO date format here