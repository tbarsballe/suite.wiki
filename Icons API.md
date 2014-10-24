API Endpoint to support icon use in style editor:

* [GET app/api/\<workspace\>/icons](#list)

  List of icons contained in workspace.

* [PUT app/api/\<workspace\>/icons](#put)
  
  List of icons (including new filenames)

* [GET app/api/\<workspace\>/icons/\<filename.png\>](#get)
  
  Direct access to icon in workspace.

* [DELETE app/api/\<workspace\>/icons/\<filename.png\>](#delete)

Icons formats:

* gif: image/gif
* jpeg: image/jpeg
* jpg: image/jpeg
* png: image/png
* svg: image/svg+xml
   
Icon sets formats:
  
* properties: text/x-java-properties
* ttf: application/font-sfnt

<a name="list"/>

# List

List of icons available for use when editing a style.

 * GET /api/icons/\<workspace\>

HTTP 200 OK:

```
[{"name":"<filename.png>",
  "mime":"image/png",
  "format":"png",
  "modified": <date>
  "used":true,
 }
]
```

[api/icons/\<workspace\>](http:localhost:8080/geoserver/api/icons/medford):

* [GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford](GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford)

<a name="put"/>

# PUT Icons

Upload provided file(s) to workspaces styles folder.

 * PUT /api/icons/\<workspace\>
   
Request body is a multipart form data value, allowing multiple files to be uploaded.
File names are preserved, filename extension should and mime type are checked.

Files that do not match a supported file extension (i.e. matching a mime-type) are ignored and not copied to the workspace styles folder (check logs for warnings).

Example Request:

* POST http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford
* BODY multi-part request, with file *schools.properties*

Response:

* HTTP 201 CREATED - list of modified icons (same format as  <a href="#get">GET</a> )

<a name="get"/a>

# GET Icon

Direct raw access to icon:

* api/icons/\<workspace\>\<filename.png\>

The response mime type is based on the file extension.

[api/icons/\<workspace\>\<filename.png\>](http://localhost:8080/geoserver/app/api/icons/medford/police13.png):

* [GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford/police13.png](GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford/police13.png)
<a name="delete"/a>
* [GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford/middle_school20.png](http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford/middle_school20.png)

<a name="delete"/a>

# DELETE Icon

Delete indicated icon:

* DELETE /api/icons/\<workspace\>/\<filename.png\>

Response:

* HTTP 200 - resource was successfully removed
