Endpoint for managing GeoServer Layers.

# GET workspaces

Get list of all workspaces.

    GET /backend/workspaces

## Response:

    [
      {
        "default": true, 
        "name": "opengeo", 
        "uri": "http://opengeo.org"
      }, 
      {
        "default": false, 
        "name": "medford", 
        "uri": "http://medford.opengeo.org"
      }, 
      {
        "default": false, 
        "name": "ne", 
        "uri": "http://naturalearthdata.com"
      }, 
      {
        "default": false, 
        "name": "usa", 
        "uri": "http://census.gov"
      }
    ]

# GET workspace

Get a single workspace.

    GET /backend/workspaces/<workspace>

## Response:

    {
      "default": true, 
      "name": "opengeo", 
      "uri": "http://opengeo.org"
    }
