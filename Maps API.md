API for managing maps (represented in GeoServer admin as a LayerGroup).

Map List

[/api/maps/\<workspace\>](http://localhost:8080/geoserver/api/maps/medford)

* [GET](#list) - list available maps 

Map

[/api/maps/\<workspace\>/\<map\>](http://localhost:8080/geoserver/api/maps/medford/medford)
  
* [GET](#get) - complete map definition
 
* [POST](#post) - create new map

* [PUT](#put) - replace definition of existing map
  
* [PATCH](#patch) - updating existing map with partial definition

* [DELETE](#delete) - remove indicated map

Layers List

[/api/maps/\{workspace\}/\{map\}/layers](http://localhost:8080/geoserver/api/maps/medford/medford/layers)

* [GET](#layers) - list of layer references, in order displayed by map

* [PATCH](#layersPut) - replace lost of layer references

* [POST](#layersPost) - append one (or more) layer references

Layer Reference

[/api/maps/\{workspace\}/\{map\}/layers/\{name\}](http://localhost:8080/geoserver/api/maps/medford/medford/layers/schools)

* [GET](#layerGet) - access an individual layer by name or index

* [DELETE](#layerDelete) - remove an individual layer by name or index

# Map List

<a name="list"/>

## Get Maps

List maps available for use.

* [/api/maps/\{workspace\}
* [http:http://horizon.boundlessgeo.com/geoserver/api/maps/medford](http:http://horizon.boundlessgeo.com/geoserver/api/maps/medford)
* [http://localhost:8080/geoserver/app/api/stores/maps/medford](http://localhost:8080/geoserver/app/api/stores/maps/medford)

**HTTP 200 OK**

```
[ { "name" : <name>,
    "workspace" : <workspace>
    "title": <title>,
    "description" : <description>,
    "proj": <proj>,
    "bbox": <bbox>,
    "layer_count": 13,
    "modified": "Mon, 06 Oct 2014 16:21:53 GMT"
  }
  <map summary>
]
```

Where each map summary provides details sufficient for listing available maps:

* metadata: author, created, modified and change are optional
* modified filled in from file handle so you have something
* layer_count includes both layers and group layers

# Map

<a name="get"></a>

## Get Map

Map definition including list of layers.

* [/api/maps/\{workspace\}/\{map\}
* [http:http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford](http:http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford)
* [http://localhost:8080/geoserver/app/api/stores/maps/medford/medford](http://localhost:8080/geoserver/app/api/stores/maps/medford/medford)

**HTTP 200 OK**

Map definition suitable for editing.

* contained groups describe mode and layer_count
* contained layers indicate which resource
* additional metadata can be added, such as background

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

# Map Layer List

## List Layer References  <a name="layers"/>

List of layers used by map, in order displayed.

* GET /app/api/maps/\{workspace\}/\{map\}/layers
* GET [http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford/layers](http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford/layers)
* GET [http://localhost:8080/geoserver/api/maps/medford/medford/layers](http://localhost:8080/geoserver/api/maps/medford/medford/layers)

HTTP 200:

* List of layer references in order displayed

## List Layer References PUT <a name="layersPut"/>

Replace the references in the list of layers (can be used to bulk move references, add references or remove references).

PUT:

* PUT [/app/api/maps/\{workspace\}/\{map\}/layers]

````
{  { workspace=<workspace>,
     name=<layer>},
   <reference>
}
````

Where:

* reference: provides a workspace and name used to locate a published layer

Notes:

Removing references listed in a Map does not delete the published layer (your layer and style remain unmodified and available for use in other Maps).

HTTP 200:

List of layers after modification.

HTTP 400:

- not found: layer reference does not match a published layer
- bad request: adding two references for the same published layer
- bad request: removing the last layer

## List Layer References Post <a name="layersPost"/>

Append one (or more) layer references.

POST:

* POST [/app/api/maps/\{workspace\}/\{map\}/layers]

````
{  { workspace=<workspace>,
     name=<layer>},
   <reference>
}
````

Where:

* reference: provides a workspace and name used to locate a published layer

HTTP 200:

List of layers after modification (see [GET](#layers)).

HTTP 400:

- not found: layer reference does not match a published layer
- bad request: adding two references for the same published layer

# Map Layer Reference

## Get Map Layer Reference <a name="layerGet"/>

Access an individual layer by name or index.

* GET [/app/api/maps/\{workspace\}/\{map\}/layers/\{name\}]
* [http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford/layers/schools]
* [http://horizon.boundlessgeo.com/geoserver/api/stores/medford/medford/layers/2]
* [http://localhost:8080/geoserver/api/maps/medford/medford/layers/schools]
* [http://localhost:8080/geoserver/api/maps/medford/medford/layers/2]

## Delete Map Layer Reference <a name="layerDelete">

Remove an individual layer by name or index.

HTTP 200:

* DELETE [/app/api/maps/\{workspace\}/\{map\}/layers/\{name\}]

````
{ name: <name>
  removed: <boolean>
}
````

HTTP 400:

- not found: layer reference does not match a published layer
- bad request: adding two references for the same published layer