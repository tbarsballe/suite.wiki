Endpoint to support icon use in style editor.

# GET Icons

List of icons available for use when editing a style.

 * GET api/layers/<workspace>/<layer>/style/icons
 * GET http://horizon.boundlessgeo.com/geoserver/app/backend/layers/medford/medford:streets/style/icons

HTTP 200 OK:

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
 {"name":"OR_23815.png","mime":"image\/png","format":"png","used":true},
 {"name":"OR_23818.png","mime":"image\/png","format":"png","used":true},
 {"name":"OR_6215.png","mime":"image\/png","format":"png","used":true},
 {"name":"OR_6218.png","mime":"image\/png","format":"png","used":true},
]
```

Notes:

* used=true marks icons in use by style

# PUT Icons

Upload provided file:

 * PUT app/backend/layers/<workspace>/<layer>/style/icons
   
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
   
 * PUT http://horizon.boundlessgeo.com/geoserver/app/backend/layers/medford/medford:streets/style/icons/schools.properties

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

# DELETE Icons

 * DELETE app/backend/layers/<workspace>/<layer>/style/icons/<filename>
   


# Workspace Contents

Structure of the medford data directory for the above examples:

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