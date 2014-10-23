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
  "url":"<url>"
 }
]
```

[api/icons/\<workspace\>](http:localhost:8080/geoserver/api/icons/medford):

* [GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford](GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford)


PNG Example:

```
{ "name":"<filename.png>",
  "mime":"image/png",
  "format":"png",
  "url":"<base_url>/<workspace>/styles/<filename.png>",
  "modified": {
     "pretty":"yesterday"
  }
  "used":true,
  ]
}
```

<a name="put"/>

# PUT Icons

Upload provided file(s) to workspaces styles folder.

 * PUT /api/icons/\<workspace\>
   
Request body is a multipart form data value, allowing multiple files to be uploaded.
File names are preserved, filename extension should and mime type are checked.

Files that do not match a supported file extension (i.e. matching a mime-type) are ignored and not copied to the workspace styles folder (check logs for warnings).

[api/icons/\<workspace\>]:

* Same output format as <a href="#get">GET</a> - response contains modified list of icons

Example Request:

* POST http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford
* BODY multi-part request, with file *schools.properties*

Example Response:

HTTP 201 CREATED
```
[{"name":"elementary_school10.png","mime":"image\/png","format":"png"},
 {"name":"elementary_school13.png","mime":"image\/png","format":"png"},
 {"name":"elementary_school16.png","mime":"image\/png","format":"png"},
 {"name":"elementary_school20.png","mime":"image\/png","format":"png"},
 {"name":"high_school10.png","mime":"image\/png","format":"png"},
 {"name":"high_school13.png","mime":"image\/png","format":"png"},
 {"name":"high_school16.png","mime":"image\/png","format":"png"},
 {"name":"high_school20.png","mime":"image\/png","format":"png"},
 {"name":"middle_school10.png","mime":"image\/png","format":"png"},
 {"name":"middle_school13.png","mime":"image\/png","format":"png"},
 {"name":"middle_school16.png","mime":"image\/png","format":"png"},
 {"name":"middle_school20.png","mime":"image\/png","format":"png"},
 {"name":"schools.properties","mime":"image\/png","format":"png"},
 {"name":"OR_23815.png","mime":"image\/png","format":"png"},
 {"name":"OR_23818.png","mime":"image\/png","format":"png"},
 {"name":"OR_6215.png","mime":"image\/png","format":"png"},
 {"name":"OR_6218.png","mime":"image\/png","format":"png"},
]
```


<a name="delete"/a>

# DELETE Icon

Delete indicated icon:

* DELETE /api/icons/\<workspace\>/\<filename.png\>