List of formats along with details on connection parameters.

* app/api/formats
  
  * [GET](#list) - list defined formats, will force connection to disk/service)

* app/api/formats/\<format\>
  
  * [GET](#get) - details on format including connection parameters

**Discussion**

The formats defined here used by the [Stores API](Stores API) as a reference when providing connection parameters:

```
    "format": "shapefile",
    "connection": {
        "memory mapped buffer": "true",
        "timezone": "America/Vancouver",
        "fstype": "shape",
        "create spatial index": "true",
        "charset": "ISO-8859-1",
        "filetype": "shapefile",
        "enable spatial index": "true",
        "cache and reuse memory maps": "true",
        "url": "file:workspaces/medford/data/hydro.shp",
        "namespace": "http://medford.opengeo.org"
    }
```

<a name="list"/>
### LIST

Lists the installed formats:

* app/api/formats
* [http://horizon.boundlessgeo.com/geoserver/app/api/formats](http://horizon.boundlessgeo.com/geoserver/app/api/formats)
* [http://localhost:8080/geoserver/app/api/app/api/formats](http://localhost:8080/geoserver/app/api/app/api/formats)
* 

**HTTP 200 OK**

```
[   {   "name": <name>,
        "title": <title>,
        "description": <abstract>,
        "available": <enabled>,
        "type": <type>,
        "kind": <vector>
    },
    <format description>,
    ...
    <format description>
]
```

Where:

* name: simplified name (derived from title)
* title: format display name
* description: format description
* available: if a format has not been installed correctly it may be marked with available=false. This is often an indication that an appropriate JDBC driver, or native library, is still required.
* type: data provider (one of FILE,DATABASE,WEB,GENERIC) as described for [Stores](Stores API)
* kind: kind of content (one of RASTER,VECTOR,SERVICE,UNKNOWN) as described for [Stores](Stores API)

Database: (in this case NG for next generation does not provide value)

````
    {
        "name": "oracle",
        "title": "Oracle NG",
        "description": "Oracle Database",
        "available": false
    },
````

Service:

````
    {
        "name": "web_feature_server",
        "title": "Web Feature Server (NG)",
        "description": "Provides access to the Features published a Web Feature Service, and the ability to perform transactions on the server (when supported / allowed).",
        "available": true
    }
````

Vector file format:

````
    {
        "name": "csv",
        "title": "CSV",
        "description": "Comma delimited text file",
        "available": true
    }
````

Raster file format:
````
    {
        "name": "geotiff",
        "title": "GeoTIFF",
        "description": "Tagged Image File Format with Geographic information",
        "available": true
    }
````

<a name="format"/>
### FORMAT

Details on format including connection parameters:

* app/api/formats/\<format\>
* http://horizon.boundlessgeo.com/geoserver/app/api/formats/worldimage
* http://horizon.boundlessgeo.com/geoserver/app/api/formats/shapefile
* http://horizon.boundlessgeo.com/geoserver/app/api/formats/postgis
* http://localhost:8080/geoserver/app/api/formats/worldimage
* http://localhost:8080/geoserver/app/api/formats/shapefile
* http://localhost:8080/geoserver/app/api/formats/postgis

**HTTP 200 OK**

````
{
    "name": <name>
    "title": <title>
    "description": <description>
    "available": <available>
    "type": <type>
    "kind: <kind>
    "connection": [
        {
            "name": "url",
            "title": "url",
            "description": "url to a .shp file",
            "type": "URL",
            "level": "user",
            "required": true,
            "password": false,
            "ext": "shp"
        },
        <parameter>,
    ]
}
````

Each format is described using:

* name: simplified name (derived from title)
* title: format display name
* description: format description
* available: if a format has not been installed correctly it may be marked with avaialble=false. This is often an indication that an appropriate JDBC driver, or native library, is still required.
* type: data provider (one of FILE,DATABASE,WEB,GENERIC) as described for [Stores](Stores API)
* kind: kind of content (one of RASTER,VECTOR,SERVICE,UNKNOWN) as described for [Stores](Stores API)
* connection: description of the connection parameters used when defining a store. Connection parameters are defined in three different levels: user indicates a parameter is suitable for end-users, advanced parameters often need a trip the user guide to determine what the settings do, and program parameters are used internally by geoserver and should not be user editable.
  
  Each parameter is described using:
  
  * name - key value to use in store connection
  * title - display name
  * description - quick description of parameter purpose
  * type - type of value expected
  * min / max - indicate if single parameter or list of settings can be used
  * level - expected use (user, advanced, program)
  * required - marks parameters that must be included when connecting
  
  Hints and restrictions:

  * password - true for password fields where the value should not be displayed to the user
  * ext - indicate file extension (such as "shp" or "property"). Any provided URL should end with this extension.
  * options - if input is restricted to several options they are provided as a list. This is often presented to a user as a drop down list or radio buttons.
  * isLargeText - flag indicating text field will require more area (example use is the input of SQL)
  * length - limit length of text input
  * crs - limit coordinate reference system (or srs) accepted

[Shapefile](http://localhost:8080/geoserver/app/api/formats/shapefile): use of required URL

```
{
    "name": "shapefile",
    "title": "Shapefile",
    "description": "ESRI(tm) Shapefiles (*.shp)",
    "available": true,
    "type": "FILE",
    "kind": "VECTOR",
    "connection": [
        {
            "name": "url",
            "title": "url",
            "description": "url to a .shp file",
            "type": "URL",
            "level": "user",
            "required": true,
            "ext": "shp"
        },
        {
            "name": "namespace",
            "title": "namespace",
            "description": "uri to a the namespace",
            "type": "URI",
            "level": "advanced",
            "required": false
        },
        {
            "name": "enable spatial index",
            "title": "enable spatial index",
            "description": "enable/disable the use of spatial index for local shapefiles",
            "type": "Boolean",
            "default": true,
            "level": "advanced",
            "required": false
        },
        {
            "name": "create spatial index",
            "title": "create spatial index",
            "description": "enable/disable the automatic creation of spatial index",
            "type": "Boolean",
            "default": true,
            "level": "advanced",
            "required": false
        },
        {
            "name": "charset",
            "title": "charset",
            "description": "character used to decode strings from the DBF file",
            "type": "Charset",
            "default": "ISO-8859-1",
            "level": "advanced",
            "required": false
        },
        {
            "name": "timezone",
            "title": "timezone",
            "description": "time zone used to read dates from the DBF file",
            "type": "TimeZone",
            "default": "Pacific Standard Time",
            "level": "advanced",
            "required": false
        },
        {
            "name": "memory mapped buffer",
            "title": "memory mapped buffer",
            "description": "enable/disable the use of memory-mapped io",
            "type": "Boolean",
            "default": false,
            "level": "advanced",
            "required": false
        },
        {
            "name": "cache and reuse memory maps",
            "title": "cache and reuse memory maps",
            "description": "only memory map a file one, then cache and reuse the map",
            "type": "Boolean",
            "default": true,
            "level": "advanced",
            "required": false
        },
        {
            "name": "filetype",
            "title": "filetype",
            "description": "Discriminator for directory stores",
            "type": "String",
            "default": "shapefile",
            "level": "advanced",
            "required": false
        },
        {
            "name": "fstype",
            "title": "fstype",
            "description": "Enable using a setting of 'shape'.",
            "type": "String",
            "default": "shape",
            "level": "advanced",
            "required": false,
            "options": [
                "shape-ng",
                "shape",
                "index"
            ]
        }
    ]
}
```

Notes on the description of the shapefile format provided above:

* user - there is one user parameter.
  
  * The **url** parameter is required, and expects a string that can be used as a URL type with the extension "shp". A file URL is expected there, the most common example is a relative URL accessing the data directory.

* advanced - there are several advanced parameters. These do not have to be shown to the user for the first cut (they could adjust these settings using the geoserver admin app).
  
  * namespace - optional namespace override. GeoServer fills this in automatically based on workspace namespace.
  
  * enable spatial index - optional boolean (defaults to true) allowing GeoServer to generate a spatial index the first time the shapefile is accessed. This may take a long time (or exhaust memory) which is why we have the false setting.
  
  * charset - optional override of DBF file character set (since DBF file format is so old it does not natively support many character sets such as Korean)

  * timezone - optional override used to account for data recorded in different timezones around the world. defaults to local timezone.
  
  * memory mapped buffer - optional performance setting allowing operating system to stage the file into memory. Great for small shapefiles that are used frequently.

  * fstype - optional flag to control which implementation of shapefile is used for access.
    
    This is an example of an option being expressed as a parameter (often represented as a dropdown list).

* program - there should be one program level setting

  * filetype - optional flag that must be set to "shapefile". Acts as a quick flag used by directory data store to notice appropriate file format (similar to dbtype for databases).
    
    This should be marked as level=program rather level=advanced as it is not a manual setting.

[Property](http://localhost:8080/geoserver/app/api/formats/csv): shows use of file (rather than URL)

```
{
    "name": "csv",
    "title": "CSV",
    "description": "Comma delimited text file",
    "available": true,
    "type": "FILE",
    "kind": "VECTOR",
    "connection": [
        {
            "name": "file",
            "title": "file",
            "description": "csv file",
            "type": "File",
            "level": "user",
            "required": false
        }
    ]
}
```

[GeoTiff](http://localhost:8080/geoserver/app/api/formats/geotiff): 
```
{
    "name": "geotiff",
    "title": "GeoTIFF",
    "description": "Tagged Image File Format with Geographic information",
    "available": true,
    "vendor": "Geotools",
    "version": "1.1",
    "connection": [
        {
            "name": "raster",
            "title": "URL",
            "description": "Tagged Image File Format with Geographic information",
            "type": "URL",
            "level": "user",
            "required": true
        }
    ]
}
```

[Web Map Service](http://localhost:8080/geoserver/app/api/formats/wms):

```
{
    "name": "wms",
    "title": "Web Map Service",
    "description": "Cascade layers from a remote Web Map Service",
    "available": true,
    "type": "WEB",
    "kind": "SERVICE",
    "connection": [
        {
            "name": "wms",
            "title": "URL",
            "description": "GetCapabilities URL for WMS Service",
            "type": "URL",
            "level": "user",
            "required": true
        }
    ]
}
```