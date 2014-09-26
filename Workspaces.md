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

# POST workspace

Creates a new workspace.

    POST /backend/workspaces

## Request:

Workspace representation. 

    {
       "name": "foo",
       "uri": "http://foo.org"
    }

## Response

Representation of created workspace.

    201 Created
    {
       "name": "foo",
       "uri": "http://foo.org"
    }

# PUT workspace

Edits an existing workspace.

    PUT /backend/workspaces/<workspace>

## Request 

A partial workspace representation. For example:

    { "name": "changed" }

## Response

Representation of modified workspace. 

    {
      "default": true, 
      "name": "opengeo", 
      "uri": "http://opengeo.org"
    }

# DELETE workspace

Removes an existing workspace.

    DELETE /backend/workspaces/<workspace>
