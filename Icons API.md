Endpoint to support icon use in style editor:

* GET app/api/\<workspace\>/icons --> list of icons (including filename, format and url)
* PUT app/api/\<workspace\>/icons --> list of icons (including new filenames)
* GET app/api/\<workspace\>/icons/\<filename.png\> --> icon summary
* DELETE app/api/\<workspace\>/icons/\<filename.png\>

Icons formats:

* gif: image/gif
* jpeg: image/jpeg
* jpg: image/jpeg
* png: image/png
* svg: image/svg+xml
   
Icon sets formats:
  
* properties: text/x-java-properties
* ttf: application/font-sfnt

Examples reference medford data directory:

```
workspaces/medford/styles/dem.xml                  # config
workspaces/medford/styles/dem.sld                  # style definition
workspaces/medford/styles/schools.xml              # config file
workspaces/medford/styles/schools.sld              # style definition
workspaces/medford/styles/elementary_school13.png  # icon
workspaces/medford/styles/elementary_school16.png  # icon  
workspaces/medford/styles/elementary_school20.png  # icon
workspaces/medford/styles/middle_school13.png      # icon
workspaces/medford/styles/middle_school16.png      # icon  
workspaces/medford/styles/middle_school20.png      # icon
workspaces/medford/styles/highschool_school13.png  # icon
workspaces/medford/styles/highschool_school16.png  # icon  
workspaces/medford/styles/highschool_school20.png  # icon
workspaces/medford/styles/streets.sld              # style definition
workspaces/medford/styles/streets.xml              # config
workspaces/medford/styles/OR_2315.png              # icon
workspaces/medford/styles/OR_2318.png              # icon
workspaces/medford/styles/OR_6215.png              # icon
workspaces/medford/styles/OR_6218.png              # icon
```

# List

List of icons available for use when editing a style.

 * GET /api/icons/\<workspace\>

HTTP 200 OK:

```
[{"name":"<filename.png>",
  "mime":"image/png",
  "format":"png",
  "url":"<base_url>/<workspace>/styles/<filename.png>"
 }
]
```

Example Request:

* GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford

Example Response:

HTTP 200 OK:
```
[{"name":"elementary_school10.png","mime":"image/png","format":"png",
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/elementary_school10.png"},
 {"name":"elementary_school13.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/elementary_school13.png"},
 {"name":"elementary_school16.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/elementary_school16.png"},
 {"name":"elementary_school20.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/elementary_school20.png"},
 {"name":"high_school10.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/high_school10.png"},
 {"name":"high_school13.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/high_school13.png"},
 {"name":"high_school16.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/high_school16.png"},
 {"name":"high_school20.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/high_school20.png"},
 {"name":"middle_school10.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/middle_school10.png"},
 {"name":"middle_school13.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/middle_school13.png"},
 {"name":"middle_school16.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/middle_school16.png"},
 {"name":"middle_school20.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/middle_school20.png"},
 {"name":"OR_23815.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/OR_23815.png"},
 {"name":"OR_23818.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/OR_23818.png"},
 {"name":"OR_6215.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/OR_6215.png"},
 {"name":"OR_6218.png","mime":"image/png","format":"png"
   url="http://horizon.boundlessgeo.com/geoserver/medford/styles/OR_6218.png"},
]
```

# PUT Icons

Upload provided file(s) to workspaces styles folder.

 * PUT /api/icons/\<workspace\>
   
Request body is a multipart form data value, allowing multiple files to be uploaded.
File names are preserved, filename extension should and mime type are checked.

Files that do not match a support filed extension (i.e. matching a mime-type) are ignored and not copied to the workspace styles folder.
   
200 OK - message body contains modified list of icons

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
 {"name":"OR_23815.png","mime":"image\/png","format":"png","used":true},
 {"name":"OR_23818.png","mime":"image\/png","format":"png","used":true},
 {"name":"OR_6215.png","mime":"image\/png","format":"png","used":true},
 {"name":"OR_6218.png","mime":"image\/png","format":"png","used":true},
]
```

# GET Icon

Get indicated icon, or warning if format cannot be used.

* GET /api/icons/\<workspace\>/\<filename.png\>
* GET /api/icons/\<workspace\>/\<filename.png\>#code <-- is this useful?

HTTP 200 OK:

```
{"name":"<filename.png>",
  "mime":"image/png",
  "format":"png",
  "url":"<base_url>/<workspace>/styles/<filename.png>",
  "styles":["medford:schools.xml"],
  "width":22,
  "height":22,
  "file-created":"",
  "file-modified":""
  "file-size":""
  ]
}
```

HTTP 200 OK:

```
{"name":"<filename.properties>",
  "mime":"text/x-java-properties",
  "format":"properties",
  "url":"<base_url>/<workspace>/styles/<filename.properties>",
  "styles":["medford:schools","medford:streets"]
  "codes":["middle_school","elementary_school","high_school","interstate"]
  ]
}
```

Was going to return a JSON bundle with:
- Longer form of the icon list information - with any additional details you need
- Public URL to the ICON (if you want to preview)
- List of "codes" for bulk icon sets (TTF and properties)
- List of styles the icon is used in

# DELETE Icon (Draft - not implemented yet)

Delete indicated icon:

* DELETE /api/layers/\<workspace\>/\<layer\>/style/icons/\<filename\> 

Was going to error this one out if the icon was in use still?