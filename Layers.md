Endpoint for managing GeoServer Layers.

# GET Layers

Gets all layers in a workspace.

    GET /backend/layers/<workspace>

## Response

    200 OK
    [{
      "streets",
      "title": "Medford, OR - Streets",
      ...
     }, {
      "police",
      "title": "Medford, OR - Police", 
      ...
     }]
    

# GET Layer

Gets all layers in a workspace.

    GET /backend/layers/<workspace>/<name>

## Response

    200 OK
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
    }

## Errors

* A 404 is returned when the requested layer does not exist.

# PUT Layer

Edits a property of a layer.

    PUT|PATCH /backend/layers/<workspace>/<name>

## Request

A partial layer representation. For example:

    {
      "title": "A new layer title"
    }

## Response

200 OK

## Errors

* 404 if layer does not exist
* 400 if server does not understand property sent by client

# DELETE Layer

Deletes a layer.

    DELETE /backend/layers/<workspace>/<name>

## Response

200 OK

## Errors

* 404 if layer does not exist