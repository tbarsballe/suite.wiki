API for managing maps (represented in GeoServer admin as a LayerGroup).

* [/app/api/maps/\<workspace\>](http://localhost:8080/geoserver/app/api/maps/medford)
  
  * [GET](#list) - list available maps 

* [/app/api/maps/\<workspace\>/\<map\>](http://localhost:8080/geoserver/app/api/maps/medford/medford)
  
  * [GET](#get) - complete map definition
 
  * [POST](#post) - create new map

  * [PUT](#put) - replace definition of existing map
  
  * [PATCH](#patch) - updating existing map with partial definition

  * [DELETE](#delete) - remove indicated map
 
* [/app/api/maps/\{workspace\}/\{map\}/layers](http://localhost:8080/geoserver/app/api/maps/medford/medford/layers)

  * [GET](#layers) - list of layers used by map, in order displayed

  * [PATCH](#layersPut) - upload a replacement list of layers

  * [POST](#layersPost) - append one (or more) layers to the list

* [/app/api/maps/\{workspace\}/\{map\}/layers/\{name\}](http://localhost:8080/geoserver/app/api/maps/medford/medford/layers/schools)

  * [GET](#layerGet) - access an individual layer in the map list

  * [DELETE](#layerDelete) - remove an individual layer from the map list

# Get Maps <a name="list"/>

List maps available for use.

```
  GET api/maps/workspace
```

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

<a name="get"></a>
# Get Map

Map definition including list of layers.

```
GET api/maps/<workspace>/<map>
```

## Response:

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

# POST Map <a name="post"/>

Creates a new map.

```
POST api/maps/<workspace>/<map>
```

## Request:

```
  {"name": "foo",
   "projection": "epsg:4326",
   "abstract": "Spatial data courtesy of the City of Medford \<http://medford.org\>"
  }
```

## Response:

Representation of created map.

**HTTP 200 OK**
```
  {"title": "foo",
   "projection": "epsg:4326",
   "abstract": "Spatial data courtesy of the City of Medford \<http://medford.org\>",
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
```

# DELETE Map <a name="delete"/>

Deletes an existing map.

```
DELETE api/maps/<workspace>/<map>
```

## Request:

```
  {"name": "foo"
  }
```

## Response: 

Name of deleted map.

**HTTP 200 OK**

```
  {"title": "foo"}
```

# PUT Map <a name="put"/a>

Edits an existing map.

```
   PUT api/maps/workspace/map
```

## Request:

A partial map representation. For example:

```
  {"crs": "epsg:3587"}
```

## Response: 

Representation of modified map.

**HTTP 200 OK**

```
  {"title": "foo",
   "projection": "epsg:3587",
   "abstract": "Spatial data courtesy of the City of Medford \<http://medford.org\>",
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
```

## List Layers <a name="layers"/>

List of layers used by map, in order displayed.

* [/app/api/maps/\{workspace\}/\{map\}/layers]
* [http:http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/layers]
* [http://localhost:8080/geoserver/app/api/stores/medford/layers]
 
## Modify Layers <a name="layersPut"/>

Upload modified list of layers