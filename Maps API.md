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
* GET [http://localhost:8080/geoserver/app/api/maps/medford](http://localhost:8080/geoserver/app/api/maps/medford)

HTTP OK

```
[
  {
    "name": "medford",
    "title": "Medford, OR",
    "description": "Spatial data courtesy of the City of Medford, Oregon <http:\/\/www.ci.medford.or.us\/> and the Jackson County Geographic Information System (GIS) Services <http:\/\/www.smartmap.org\/>.",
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
    }
  }
]
```
