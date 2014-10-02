API Endpoint to support icon use in style editor:

* GET app/api/\<workspace\>/icons --> list of icons
* PUT app/api/\<workspace\>/icons --> list of icons (including new filenames)
* GET app/api/\<workspace\>/icons/\<filename.png\> --> icon summary
* DELETE app/api/\<workspace\>/icons/\<filename.png\>

GeoServer endpoint (see [#669](https://github.com/boundlessgeo/suite/issues/669)):

* GET styles/\<filename.png\> --> global styles directory
* GET \<workspace\>/styles/\<filename.png\> --> workspace styles directory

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
 }
]
```

Example Request:

* GET http://horizon.boundlessgeo.com/geoserver/app/api/icons/medford

Example Response:

HTTP 200 OK:
```
[{"name":"elementary_school10.png","mime":"image/png","format":"png"},
 {"name":"elementary_school13.png","mime":"image/png","format":"png"},
 {"name":"elementary_school16.png","mime":"image/png","format":"png"},
 {"name":"elementary_school20.png","mime":"image/png","format":"png"},
 {"name":"high_school10.png","mime":"image/png","format":"png"},
 {"name":"high_school13.png","mime":"image/png","format":"png"},
 {"name":"high_school16.png","mime":"image/png","format":"png"},
 {"name":"high_school20.png","mime":"image/png","format":"png"},
 {"name":"middle_school10.png","mime":"image/png","format":"png"},
 {"name":"middle_school13.png","mime":"image/png","format":"png"},
 {"name":"middle_school16.png","mime":"image/png","format":"png"},
 {"name":"middle_school20.png","mime":"image/png","format":"png"},
 {"name":"OR_23815.png","mime":"image/png","format":"png"},
 {"name":"OR_23818.png","mime":"image/png","format":"png"},
 {"name":"OR_6215.png","mime":"image/png","format":"png"},
 {"name":"OR_6218.png","mime":"image/png","format":"png"},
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
 {"name":"OR_23815.png","mime":"image\/png","format":"png"},
 {"name":"OR_23818.png","mime":"image\/png","format":"png"},
 {"name":"OR_6215.png","mime":"image\/png","format":"png"},
 {"name":"OR_6218.png","mime":"image\/png","format":"png"},
]
```

# GET Icon

Get indicated icon, or warning if format cannot be used.

* GET /api/icons/\<workspace\>/\<filename.png\>
* GET /api/icons/\<workspace\>/\<filename.png\>#code <-- is this useful?

HTTP 200 OK:

```
{ "name":"<filename.png>",
  "mime":"image/png",
  "format":"png",
  "url":"<base_url>/<workspace>/styles/<filename.png>",
  "styles":["medford:schools"],
  "width":22,
  "height":22
  ]
}
```

> (DRAFT For handling Bulk Icons)
> HTTP 200 OK:
>
> ```
> { "name":"<filename.properties>",
>   "mime":"text/x-java-properties",
>   "format":"properties",
>   "url":"<base_url>/<workspace>/styles/<filename.properties>",
>   "styles":["medford:schools","medford:streets"]
>   "codes":["middle_school","elementary_school","high_school","interstate"]
>   ]
> }
> ```

# DELETE Icon

Delete indicated icon:

* DELETE /api/icons/\<workspace\>/\<filename.png\>
