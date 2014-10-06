API for managing maps (represented in GeoServer admin as a LayerGroup).

## GET Maps

List of maps available for use.

* GET api/maps/\<workspace\>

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
