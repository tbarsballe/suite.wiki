Endpoint for uploading and importing file data into GeoServer.

# Import a File

Upload and import a file. 

    POST /geoserver/app/backend/imports/<workspace>

## Request:

Multipart form upload of zip file or other spatial file. 

## Response:

With the exception of an uncaught server error the response is always 200 with a payload that looks 
something like the folllowing:

    {
      "id": 0, 
      "imported": [
        {
          "task": 0, 
          "file": "stipple.shp",
          "layer": {
            "name": "stipple", 
            "workspace": "opengeo",
            ... rest of layer definition
          }
        }
      ], 
      "pending": [
        {
          "task": 1, 
          "file": "usa-merc.tif", 
          "problem": "NO_CRS"
        }
      ],
      "ignored": [], 
      "failed": []
    }

The response is an object with 5 properties:

* `id` - The identifier of this import job, needed to make modifications to it (see below)
* `completed` - Tasks that were successfully imported. Each task contains the resulting layer representation.
* `pending` - Tasks that require further input from the user before being imported. The most common case being missing projection information. Each task contains a property named "problem" that identifies the issue.
* `ignored` - Tasks that correspond to files that GeoServer doesn't recognize. Usually these are README files or other metadata files that don't correspond to data to be imported, but are present in the uploaded archive. 
* `failed` - Task that failed for some other reason. Each task contains an error trace that provides more information about the failure. 

# Update a Task

Update a task and reimport. 

    PUT /imports/<workspace>/<task>

## Request:

The request payload is the task object with additional data that needs to be specified by the user. From the example of setting the projection:

    {
      "task": 1,
      "proj": "epsg:3857"
    }

## Response:

The response payload is the updated task object reflecting the new state of the task. If the task successfully executed the result will be the "completed" representation as above. 


