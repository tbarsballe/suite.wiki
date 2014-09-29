Endpoint to support icon use in style editor, examples reference medford data directory:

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

# GET Icons

List of icons available for use when editing a style.

 * GET api/layers/\<workspace\>/\<layer\>/style/icons

HTTP 200 OK:

```
[{"name":"<filename.png>",
  "mime":"image/png",
  "format":"png",
  "used":true
 }
]
```

Icons used by the style are marked with used=true.

GET http://horizon.boundlessgeo.com/geoserver/app/backend/layers/medford/medford:streets/style/icons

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
 {"name":"OR_23815.png","mime":"image/png","format":"png","used":true},
 {"name":"OR_23818.png","mime":"image/png","format":"png","used":true},
 {"name":"OR_6215.png","mime":"image/png","format":"png","used":true},
 {"name":"OR_6218.png","mime":"image/png","format":"png","used":true},
]
```

# PUT Icons

Upload provided file(s) to workspaces styles folder.

 * PUT app/backend/layers/\<workspace\>/\<layer\>/style/icons
   
Request body is a multipart form data value, allowing multiple files to be uploaded.
File names are preserved, both extension and mime type are checked.
   
Icons:

* gif: image/gif
* jpeg: image/jpeg
* jpg: image/jpeg
* png: image/png
* svg: image/svg+xml
   
Icon sets:
  
* properties: text/x-java-properties
* ttf: application/font-sfnt

Files that do not match a support filed extension / mime-type are ignored and not copied to the workspace styles folder.
   
200 OK - message body contains modified list of icons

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

PUT http://horizon.boundlessgeo.com/geoserver/app/backend/layers/medford/medford:streets/style/icons/schools.properties

# GET Icon (Draft - not implemented yet)

Get indicated icon, or warning if format cannot be used.

* GET app/backend/layers/<workspace>/<layer>/style/icons/\<filename\>
* GET app/backend/layers/<workspace>/<layer>/style/icons/\<filename\>#code

Was going to return a JSON bundle with:
- Longer form of the icon list information - with any additional details you need
- Public URL to the ICON (if you want to preview)
- List of "codes" for bulk icon sets (TTF and properties)
- List of styles the icon is used in

# DELETE Icon (Draft - not implemented yet)

Delete indicated icon:

* DELETE app/backend/layers/\<workspace\>/\<layer\>/style/icons/\<filename\> 

Was going to error this one out if the icon was in use still?