Endpoint for managing GeoServer Layers.

Workspace:

* /api/layers/\<workspace\>[?page=<int>&count=<int>&sort=<string>&filter=<string>]
  
  [GET](#list) - all layers in a workspace

Parameters:

  * page - Page number to return (based on value of count)
  * count - Number of layers to return
  * sort - String of the format "<property>[asc|desc]". For example to sort ascending by name would be: "sort=name". Sorting descending by description would be "sort=description:desc". 
  * filter - Search string to matched against any text attribute of the layer including name, title, abstract, etc...  

* /api/layers/\<workspace\>/\<name\>
  
  [GET](#layer) - details on a single layer
  
  [POST](#post) - create new layer (from layer or resource)

  [PATCH](#patch) - edit layer details

  [DELETE](#delete) - delete layer

# Workspace

<a name="list/>

## List Layers

Gets all layers in a workspace.

* GET /api/layers/\<workspace\>

**200 OK**

````
    [{
      "name":"streets",
      "title": "Medford, OR - Streets",
      ...
     }, {
      "name":"police",
      "title": "Medford, OR - Police", 
      ...
     }]
````

# Layer

<a name="layer">

## Layer Details

Gets all layers in a workspace.

* GET /api/layers/\<workspace\>/\<name\>

**200 OK**

```
    {
      "name": "streets",
      "title": "Medford, OR - Streets", 
      "description": "All public streets within Jackson County, Oregon as of September 2009.", 
      "workspace": "medford", 
      "type": "vector", 
      "geometry": "MultiLineString"
      "proj": {
        "unit": "degrees", 
        "srs": "EPSG:4326", 
        "type": "geographic"
      }, 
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
      }
      ..etc..
    }
```

**HTTP 404**

* NotFound: is returned when the requested layer does not exist.

<a name="post"/>

## POST Layer

Create layer from resource (or from another layer)

* POST /api/layers/\<workspace\>/

Request:

````
{ name=<name>,
  layer={
    name=<existing_layer_name>,
    workspace=<workspace>
  },
  title=<title>
  ...
}
````

Request:

````
{ name="name",
  resource: {
    workspace=<workspace>,
    store=<store>,
    name=<native name>
  }
  title: <title>
  proj: {  // optional, only required if we don't know the projection of the data
   srs: <srs>
  }
  ...
}
````

<a name="patch"/>
## PUT Layer

Edits a property of a layer.

* PATCH /api/layers/\<workspace\>/\<name\>
* PUT /api/layers/\<workspace\>/\<name\> - (should completely replace layer contents)

A partial layer representation. For example:

````
    {
      "title": "A new layer title"
    }
```

**200 OK**

**HTTP 40x**

* 404 Not Found: if layer does not exist
* 400 BadRequest: if server does not understand property sent by client

<a name="delete"/>

# DELETE Layer

Deletes a layer.

* DELETE /api/layers/<\workspace\>/\<name\>

**200 OK**

name of removed layer?

## Errors

* 404 NotFound: if layer does not exist