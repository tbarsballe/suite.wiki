List of formats along with details on connection parameters.

* app/api/formats - pending
  
  * [GET](#formats) - list defined formats, will force connection to disk/service)

* app/api/formats/\<format\> - pending
  
  * [GET](#format) - details on format including connection parameters

<a name="formats"/>
### LIST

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

```
{
    "name": "Shapefile",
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
            "description": "enable\/disable the use of spatial index for local shapefiles",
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
            "description": "enable\/disable the automatic creation of spatial index",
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
            "default": ISO-8859-1,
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
            "default": sun.util.calendar.ZoneInfo[
                id="America/Vancouver",
                offset=-28800000,
                dstSavings=3600000,
                useDaylight=true,
                transitions=189,
                lastRule=java.util.SimpleTimeZone[
                    id=America/Vancouver,
                    offset=-28800000,
                    dstSavings=3600000,
                    useDaylight=true,
                    startYear=0,
                    startMode=3,
                    startMonth=2,
                    startDay=8,
                    startDayOfWeek=1,
                    startTime=7200000,
                    startTimeMode=0,
                    endMode=3,
                    endMonth=10,
                    endDay=1,
                    endDayOfWeek=1,
                    endTime=7200000,
                    endTimeMode=0
                ]
            ],
            "min": 1,
            "max": 1,
            "level": "advanced",
            "required": false,
            "password": false
        },
        {
            "name": "memory mapped buffer",
            "title": "memory mapped buffer",
            "description": "enable\/disable the use of memory-mapped io",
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