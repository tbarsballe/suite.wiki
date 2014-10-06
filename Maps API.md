API for managing maps (represented in GeoServer admin as a LayerGroup).

* GET [http://localhost:8080/geoserver/app/api/maps/medford](http://localhost:8080/geoserver/app/api/maps/medford) - list maps in workspace
* GET [http://localhost:8080/geoserver/app/api/maps/medford/medford](http://localhost:8080/geoserver/app/api/maps/medford/medford) - map definition
* POST http://localhost:8080/geoserver/app/api/maps/medford - create with name provided by json object
* DELETE http://localhost:8080/geoserver/app/api/maps/medford/medford
* PATCH http://localhost:8080/geoserver/app/api/maps/medford/medford - partial update
* PUT http://localhost:8080/geoserver/app/api/maps/medford/medford - update content

## GET Maps

List of maps available for use.

* GET api/maps/\<workspace\>
* http://localhost:8080/geoserver/app/api/maps/medford

```
[
  {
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
    "description": "Spatial data courtesy of the City of Medford, Oregon <http:\/\/www.ci.medford.or.us\/> and the Jackson County Geographic Information System (GIS) Services <http:\/\/www.smartmap.org\/>.",
    "layers": [
      {
        "workspace": "medford",
        "name": "schools"
      },
      {
        "workspace": "medford",
        "name": "police"
      },
      {
        "workspace": "medford",
        "name": "hospitals"
      },
      {
        "workspace": "medford",
        "name": "wetlands"
      },
      {
        "workspace": "medford",
        "name": "hydro"
      },
      {
        "workspace": "medford",
        "name": "streets"
      },
      {
        "workspace": "medford",
        "name": "parks"
      },
      {
        "workspace": "medford",
        "name": "zoning"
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
        "name": "elevation"
      }
    ],
    "name": "medford"
  }
]
```
