List of formats along with details on connection parameters.

* app/api/formats
  
  * [GET](#formats) - list defined formats, will force connection to disk/service)

* app/api/formats/\<format\>
  
  * [GET](#format) - details on format including connection parameters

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

<a name="formats"/>
### LIST

Lists the installed formats:

* app/api/formats - vector formats listed, rater coming soon!

Each format is described using:

* name: simplified name (derived from title)
* title: format display name
* description: format description
* available: if a format has not been installed correctly it may be marked with avaialble=false. This is often an indication that an appropriate JDBC driver, or native library, is still required.

HTTP OK

```
[
    {
        "name": "h2",
        "title": "H2",
        "description": "H2 Embedded Database",
        "available": true
    },
    {
        "name": "sql_server_jndi",
        "title": "Microsoft SQL Server (JNDI)",
        "description": "Microsoft SQL Server (JNDI)",
        "available": true
    },
    {
        "name": "properties",
        "title": "Properties",
        "description": "Allows access to Java Property files containing Feature information",
        "available": true
    },
    {
        "name": "arcsde",
        "title": "ArcSDE",
        "description": "ESRI(tm) ArcSDE 9.2+ vector data store",
        "available": false
    },
    {
        "name": "postgis_jndi",
        "title": "PostGIS (JNDI)",
        "description": "PostGIS Database (JNDI)",
        "available": true
    },
    {
        "name": "arcsde_jndi",
        "title": "ArcSDE (JNDI)",
        "description": "ESRI(tm) ArcSDE 9.2+ vector data store (JNDI)",
        "available": false
    },
    {
        "name": "shapefile",
        "title": "Shapefile",
        "description": "ESRI(tm) Shapefiles (*.shp)",
        "available": true
    },
    {
        "name": "oracle_jndi",
        "title": "Oracle NG (JNDI)",
        "description": "Oracle Database (JNDI)",
        "available": true
    },
    {
        "name": "web_feature_server",
        "title": "Web Feature Server (NG)",
        "description": "Provides access to the Features published a Web Feature Service, and the ability to perform transactions on the server (when supported / allowed).",
        "available": true
    },
    {
        "name": "oracle_jndi",
        "title": "Oracle NG (OCI)",
        "description": "Oracle Database (OCI)",
        "available": false
    },
    {
        "name": "postgis",
        "title": "PostGIS",
        "description": "PostGIS Database",
        "available": true
    },
    {
        "name": "csv",
        "title": "CSV",
        "description": "Comma delimited text file",
        "available": true
    },
    {
        "name": "directory",
        "title": "Directory of spatial files (shapefiles)",
        "description": "Takes a directory of shapefiles and exposes it as a data store",
        "available": true
    },
    {
        "name": "h2_jndi",
        "title": "H2 (JNDI)",
        "description": "H2 Embedded Database (JNDI)",
        "available": true
    },
    {
        "name": "oracle",
        "title": "Oracle NG",
        "description": "Oracle Database",
        "available": false
    },
    {
        "name": "sql_server",
        "title": "Microsoft SQL Server",
        "description": "Microsoft SQL Server",
        "available": false
    }
]
```

<a name="format"/>
### FORMAT

Each format is described using:

* name: simplified name (derived from title)
* title: format display name
* description: format description
* available: if a format has not been installed correctly it may be marked with avaialble=false. This is often an indication that an appropriate JDBC driver, or native library, is still required.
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

Extended description of format including connection parameters.

Talking through the description of the shapefile format provided below:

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

Description of shapefile format:

```
{
    "name": "shapefile",
    "title": "Shapefile",
    "description": "ESRI(tm) Shapefiles (*.shp)",
    "available": true,
    "connection": [
        {
            "name": "url",
            "title": "url",
            "description": "url to a .shp file",
            "type": "URL",
            "min": 1,
            "max": 1,
            "level": "user",
            "required": true,
            "password": false,
            "ext": "shp"
        },
        {
            "name": "namespace",
            "title": "namespace",
            "description": "uri to a the namespace",
            "type": "URI",
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "enable spatial index",
            "title": "enable spatial index",
            "description": "enable/disable the use of spatial index for local shapefiles",
            "type": "Boolean",
            "default": true,
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "create spatial index",
            "title": "create spatial index",
            "description": "enable/disable the automatic creation of spatial index",
            "type": "Boolean",
            "default": true,
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "charset",
            "title": "charset",
            "description": "character used to decode strings from the DBF file",
            "type": "Charset",
            "default": "ISO-8859-1",
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "timezone",
            "title": "timezone",
            "description": "time zone used to read dates from the DBF file",
            "type": "TimeZone",
            "default": "Pacific Standard Time",
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "memory mapped buffer",
            "title": "memory mapped buffer",
            "description": "enable/disable the use of memory-mapped io",
            "type": "Boolean",
            "default": false,
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "cache and reuse memory maps",
            "title": "cache and reuse memory maps",
            "description": "only memory map a file one, then cache and reuse the map",
            "type": "Boolean",
            "default": true,
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "filetype",
            "title": "filetype",
            "description": "Discriminator for directory stores",
            "type": "String",
            "default": "shapefile",
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "fstype",
            "title": "fstype",
            "description": "Enable using a setting of 'shape'.",
            "type": "String",
            "default": "shape",
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false,
            "options": [
                "shape-ng",
                "shape",
                "index"
            ]
        }
    ]
}
```