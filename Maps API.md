API for managing maps (represented in GeoServer admin as a LayerGroup).

[/api/maps/\<workspace\>](http://localhost:8080/geoserver/api/maps/medford)

* [GET](#list) - list available maps 

[/api/maps/\<workspace\>/\<map\>](http://localhost:8080/geoserver/api/maps/medford/medford)
  
* [GET](#get) - complete map definition
 
* [POST](#post) - create new map

* [PUT](#put) - replace definition of existing map
  
* [PATCH](#patch) - updating existing map with partial definition

* [DELETE](#delete) - remove indicated map

[/api/maps/\<workspace\>/\<map\>/layers](http://localhost:8080/geoserver/api/maps/medford/medford/layers)

* [GET](#layers) - list of layer references, in order displayed by map

* [PATCH](#layersPut) - replace lost of layer references

* [POST](#layersPost) - append one (or more) layer references

[/api/maps/\<workspace\>/\<map\>/layers/\<name\>](http://localhost:8080/geoserver/api/maps/medford/medford/layers/schools)

* [GET](#layerGet) - access an individual layer by name or index

* [DELETE](#layerDelete) - remove an individual layer by name or index

Related "Reflector" GeoServer API:

[/geoserver/wms/reflect?layers=\<workspace\>:\<map\>&format=application/openlayers](http://localhost:8080/geoserver/wms/reflect?layers=medford:medford&format=application/openlayers)
* GET - URL used to for sharing map via email
* http://horizon.boundlessgeo.com/geoserver/wms/reflect?layers=medford:medford&format=application/openlayers
* http://horizon.boundlessgeo.com/geoserver/wms/reflect?layers=usa:states&format=application/openlayers

# Map List

<a name="list"/>

## Get Maps

List maps available in a workspace.

* GET /api/maps/\{workspace\}
* http://horizon.boundlessgeo.com/geoserver/api/maps/medford
* [http://localhost:8080/geoserver/api/stores/maps/medford](http://localhost:8080/geoserver/api/stores/maps/medford)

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

**HTTP 404**

* notfound

# Map

<a name="get"></a>

## Map GET

Map definition including list of layers.

* GET /api/maps/\{workspace\}/\{map\}
* http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford
* [http://localhost:8080/geoserver/api/stores/maps/medford/medford](http://localhost:8080/geoserver/api/stores/maps/medford/medford)

**HTTP 200 OK**

Map definition suitable for editing.

* contained groups describe mode and layer_count
* contained layers indicate which resource
* additional metadata can be added, such as background

**HTTP 400**

* notfound

# Map POST <a name="post"/>

Creates a new map.

* POST api/maps/<workspace>/<map>

```
  {"name": "foo",
   "projection": "epsg:4326",
   "abstract": "Spatial data courtesy of the City of Medford \<http://medford.org\>"
  }
```

**HTTP 200 OK**

Resulting map definition.

**HTTP 400**

* notfound:

# DELETE Map <a name="delete"/>

Deletes an existing map.

* DELETE /api/maps/\{workspace\}/\{map\}

**HTTP 200**

```
  {"title": "foo"}
```

# PUT Map <a name="put"/a>

Edits an existing map.

* PUT /api/maps/\{workspace\}/\{map\}

```
  {"crs": "epsg:3587"}
```

A partial map definition (as shown above).

**HTTP 200**

Representation of modified map.

**HTTP 404**

* notfound

# Map Layer List

<a name="layers"/>

## List Layer References

List of layers used by map, in order displayed.

* GET /api/maps/\{workspace\}/\{map\}/layers
* http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford/layers
* [http://localhost:8080/geoserver/api/maps/medford/medford/layers](http://localhost:8080/geoserver/api/maps/medford/medford/layers)

**HTTP 200**

* List of layer references in order displayed

**HTTP 404**

* notfound

## List Layer References PUT <a name="layersPut"/>

Replace the references in the list of layers (can be used to bulk move references, add references or remove references).

PUT:

* PUT [/api/maps/\{workspace\}/\{map\}/layers]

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

**HTTP 200**

List of layers after modification.

**HTTP 404**

- not found: layer reference does not match a published layer
- bad request: adding two references for the same published layer
- bad request: removing the last layer

<a name="layersPost"/>

## List Layer References Post 

Append one (or more) layer references.

* POST [/api/maps/\{workspace\}/\{map\}/layers]

````
{  { workspace=<workspace>,
     name=<layer>},
   <reference>
}
````

Where:

* reference: provides a workspace and name used to locate a published layer

**HTTP 200**

List of layers after modification (see [GET](#layers)).

**HTTP 404**

- not found: layer reference does not match a published layer
- bad request: adding two references for the same published layer

# Map Layer Reference

## Get Map Layer Reference <a name="layerGet"/>

Access an individual layer by name or index.

* GET /api/maps/\{workspace\}/\{map\}/layers/\{name\}
* http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford/layers/schools
* http://horizon.boundlessgeo.com/geoserver/api/maps/medford/medford/layers/2
* [http://localhost:8080/geoserver/api/maps/medford/medford/layers/schools](http://localhost:8080/geoserver/api/maps/medford/medford/layers/schools)
* [http://localhost:8080/geoserver/api/maps/medford/medford/layers/2](http://localhost:8080/geoserver/api/maps/medford/medford/layers/2)

## Delete Map Layer Reference <a name="layerDelete">

Remove an individual layer by name or index.

* DELETE [/api/maps/\{workspace\}/\{map\}/layers/\{name\}]

**HTTP 200**

````
{ name: <name>
  removed: <boolean>
}
````

**HTTP 404**

- not found: layer reference does not match a published layer
- bad request: adding two references for the same published layer