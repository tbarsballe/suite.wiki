API for managing data storage (file, database or service).

* http://localhost:8080/geoserver/app/api/stores/medford <br/> list stores in workspace
* http://localhost:8080/geoserver/app/api/stores/medford/med_shp <br/> details on data storage

### LIST

List data storage:

**HTTP 200 OK**:

```
[ { "enabled": true,
    "workspace": "medford",
    "description": "Medford Digital Elevation Model",
    "name": "dem_tiff",
    "format": "GeoTIFF",
    "type": "GENERIC",
    "kind": "RASTER"
  },
  { "enabled": true,
    "workspace": "medford",
    "description": "Medford Shapefiles",
    "name": "med_shp",
    "format": "Directory of spatial files",
    "type": "FILE",
    "kind": "VECTOR"
  }
]
```

### GET Store

**HTTP 200 OK**:

```
{ "enabled": true,
  "connection": [
    { "url": "file:workspaces\/medford\/data" },
    { "namespace": "http:\/\/medford.opengeo.org"}
  ],
  "workspace": "medford",
  "description": "Medford Shapefiles",
  "name": "med_shp",
  "format": "Directory of spatial files",
  "type": "FILE",
  "kind": "VECTOR"
}
```