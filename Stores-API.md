API for managing data storage (file, database or service).

* app/api/stores/\<workspace\> <br/> list stores in workspace
* app/api/stores/\<workspace\>/\<store\> <br/> details on data storage

### LIST

List data storage:

* app/api/stores/\<workspace\>
* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford)
* [http://localhost:8080/geoserver/app/api/stores/medford](http://localhost:8080/geoserver/app/api/stores/medford)

**HTTP 200 OK**:

```
[   {   "workspace": <workspace>,
        "name": <name>,
        "description": <abstract>,
        "source": <source>,
        "format": <format>,
        "type": <type>,
        "kind": <vector>
        "enabled": <enabled>,
    },
    <store description>,
    ...
    <store description>
]
```

Where:
 
 * *workspace* and *name* identify the store
 * *description* text abstract
 * *source* provides a summary of the connection parameters indicating file/directory/service used
 * *format* documents the GeoTools implementation used - so while we cannot change this directly it may be useful
 * *type* is an educated guess of data provider based on data storage connection parameters:
   
   * FILE: If the connection parameters include a file or directory (or if the url refers to a File). Connecting requires file selection.
   * DATABASE: If the connection parameters include dbtype. Connecting requires test of database connection.
   * WEB: For cascading WMS or WFS. Connecting requires test of GetCapabilities URL.
   * GENERIC: No special user-interface required

* *kind* is an educated guess of content based on data storage connection parameters:
  
  * RASTER: Raster "Coverage Store" information.
  * VECTOR: Vector "Data Store" information.
  * SERVICE: Used for external WMS Service.
  * UNKNOWN: Not currently used.

* *enabled* stores may be disabled due to connector error, or manually during database upgrade

Shapefile:

```
    {
        "enabled": true,
        "source": "workspaces/medford/data/hydro.shp",
        "workspace": "medford",
        "description": "Hydrology",
        "name": "hydrology",
        "format": "Shapefile",
        "type": "FILE",
        "kind": "VECTOR"
    }
```

Shapefile directory:

````
    {
        "enabled": true,
        "source": "workspaces/medford/data/",
        "workspace": "medford",
        "description": "Medford Shapefiles",
        "name": "med_shp",
        "format": "Directory of spatial files",
        "type": "FILE",
        "kind": "VECTOR"
    }
```

[PostGIS](http://localhost:8080/geoserver/app/api/stores/medford/training): (disabled due to database being down)

```
    {
        "enabled": false,
        "source": "localhost:5432/postgis/training/public",
        "workspace": "medford",
        "description": "training database",
        "name": "training",
        "format": "PostGIS",
        "type": "DATABASE",
        "kind": "VECTOR"
    }
```

GeoTIFF
```
    {
        "enabled": true,
        "source": "workspaces/medford/data/dem.tif",
        "workspace": "medford",
        "description": "Medford Digital Elevation Model",
        "name": "dem_tiff",
        "format": "GeoTIFF",
        "type": "FILE",
        "kind": "RASTER"
    }
]
```

ArcGRID:

```
    {
        "enabled": true,
        "source": "/Users/jody/Data/spearfish_elevation/elevation.asc",
        "workspace": "medford",
        "description": "Elevation from Spearfish",
        "name": "elevation",
        "format": "ArcGrid",
        "type": "FILE",
        "kind": "RASTER"
    }
```

### GET Store

Access store definition:

* app/api/stores/\<worksapce\>/\<store\>
* [http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/dem_tiff](http://horizon.boundlessgeo.com/geoserver/app/api/stores/medford/dem_tiff)
* [http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff](http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff)

HTTP OK:

```
[   "workspace": <workspace>,
    "name": <name>,
    "description": <abstract>,
    "source": <source>,
    "format": <format>,
    "type": <type>,
    "kind": <vector>
    "enabled": <enabled>,
    "connection": {
        "<key>: "<value",
    },
    "error": {
        "message": "<message>",
        "cause": [
            "<trace1>",
            ...
        ],
        "stack": "<stack>"
    },
    "resources": [
        {   "name":"<native name>",
            "schema":<native schema>,
            "layers": [
               {
                 "workspace": "<workspace>",
                 "name": "<layer>"
               }
            ]
        }
    ],
    "layers": [
        {   "name": "<layer>"
            "workspace": "<workspace>",            
            "schema": <schema>
        }
    ],
}
```

Summary:

 * *workspace* and *name* for store identification
 * *source* indicating file/directory/service used
 * *format* documents the GeoTools implementation used
 * *type* (FILE,DATABASE,WEB,GENERIC) educated guess of data provider
 * *kind* (RASTER,VECTOR,SERVICE,UNKNOWN) educated guess of content

Details:

* *connection* parameters used for data access
* *enabled* stores may be disabled due to connector error, or manually during database upgrade
* *error* describe message/stack/cause for an issue preventing store from being used
* *resources* list of data available for publication, use of native name/schema, layers used to publish
* *layers* layers published using this store

[Shapefile](http://localhost:8080/geoserver/app/api/stores/medford/hydrology):

```
{
    "name": "hydrology",
    "workspace": "medford",
    "enabled": true,
    "description": "Hydrology",
    "format": "Shapefile",
    "source": "workspaces/medford/data/hydro.shp",
    "type": "FILE",
    "kind": "VECTOR",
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
    },
    "error": {
        "message": "Unknown error"
    },
    "layers": [
        {
            "name": "hydrology",
            "workspace": "medford",
            "schema": {
                "simple": true,
                "name": "hydrology",
                "attributes": [
                    {
                        "name": "the_geom",
                        "type": "MultiLineString",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "LENGTH",
                        "type": "Long",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 16,
                        "validate": [
                            "length(LENGTH) <= 16"
                        ]
                    },
                    {
                        "name": "STREAM",
                        "type": "String",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 32,
                        "validate": [
                            "length(STREAM) <= 32"
                        ]
                    },
                    {
                        "name": "STREAM_NAM",
                        "type": "String",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 24,
                        "validate": [
                            "length(STREAM_NAM) <= 24"
                        ]
                    },
                    {
                        "name": "LINE_ID",
                        "type": "String",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 16,
                        "validate": [
                            "length(LINE_ID) <= 16"
                        ]
                    },
                    {
                        "name": "len",
                        "type": "Double",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 19,
                        "validate": [
                            "length(len) <= 19"
                        ]
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            }
        }
    ],
    "resources": [
        {
            "name": "hydro",
            "schema": {
                "simple": true,
                "name": "hydro",
                "attributes": [
                    {
                        "name": "the_geom",
                        "type": "MultiLineString",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "LENGTH",
                        "type": "Long",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 16,
                        "validate": [
                            "length(LENGTH) <= 16"
                        ]
                    },
                    {
                        "name": "STREAM",
                        "type": "String",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 32,
                        "validate": [
                            "length(STREAM) <= 32"
                        ]
                    },
                    {
                        "name": "STREAM_NAM",
                        "type": "String",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 24,
                        "validate": [
                            "length(STREAM_NAM) <= 24"
                        ]
                    },
                    {
                        "name": "LINE_ID",
                        "type": "String",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 16,
                        "validate": [
                            "length(LINE_ID) <= 16"
                        ]
                    },
                    {
                        "name": "len",
                        "type": "Double",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "length": 19,
                        "validate": [
                            "length(len) <= 19"
                        ]
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "hydrology",
                    "workspace": "medford"
                }
            ]
        }
    ]
}
```

[GeoTIFF](http://localhost:8080/geoserver/app/api/stores/medford/dem_tiff):

```
{
    "name": "dem_tiff",
    "workspace": "medford",
    "enabled": true,
    "description": "Medford Digital Elevation Model",
    "format": "GeoTIFF",
    "source": "workspaces/medford/data/dem.tif",
    "type": "FILE",
    "kind": "RASTER",
    "connection": {
        "raster": "file:workspaces/medford/data/dem.tif"
    },
    "error": {
        "message": "Unknown error"
    },
    "layers": [
        {
            "name": "elevation",
            "workspace": "medford",
            "schema": {
                "simple": true,
                "name": "GridCoverage",
                "attributes": [
                    {
                        "name": "geom",
                        "type": "Polygon",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "grid",
                        "type": "grid",
                        "binding": "GridCoverage",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true
                    }
                ]
            }
        }
    ],
    "resources": [
        {
            "name": "dem",
            "schema": {
                "simple": true,
                "name": "GridCoverage",
                "attributes": [
                    {
                        "name": "geom",
                        "type": "Polygon",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true,
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "grid",
                        "type": "grid",
                        "binding": "GridCoverage",
                        "min-occurs": 0,
                        "max-occurs": 1,
                        "nillable": true
                    }
                ]
            },
            "layers": [
                {
                    "name": "elevation",
                    "workspace": "medford"
                }
            ]
        }
    ]
}
```

PostGIS: Disabled due to error

```
{
    "name": "training",
    "workspace": "medford",
    "enabled": false,
    "description": "training database",
    "format": "PostGIS",
    "source": "localhost:5432/postgis/training/public",
    "type": "DATABASE",
    "kind": "VECTOR",
    "connection": {
        "Connection timeout": "20",
        "port": "5432",
        "passwd": "postgres",
        "dbtype": "postgis",
        "host": "localhost",
        "Evictor tests per run": "3",
        "validate connections": "true",
        "encode functions": "false",
        "max connections": "10",
        "Support on the fly geometry simplification": "true",
        "database": "training",
        "namespace": "http://medford.opengeo.org",
        "Evictor run periodicity": "300",
        "Max connection idle time": "300",
        "schema": "public",
        "Test while idle": "true",
        "Loose bbox": "true",
        "Expose primary keys": "false",
        "create database": "false",
        "fetch size": "1000",
        "Max open prepared statements": "50",
        "preparedStatements": "false",
        "Estimated extends": "true",
        "user": "postgres",
        "min connections": "1"
    },
    "error": {
        "message": "Unable to obtain connection: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
        "cause": [
            "java.io.IOException",
            "java.lang.RuntimeException: Unable to obtain connection: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
            "org.apache.commons.dbcp.SQLNestedException: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)",
            "org.postgresql.util.PSQLException: Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.",
            "java.net.ConnectException: Connection refused"
        ],
        "trace": "java.io.IOException\n\tat org.geoserver.catalog.ResourcePool.getDataStore(ResourcePool.java:623)\n\tat org.geoserver.catalog.impl.DataStoreInfoImpl.getDataStore(DataStoreInfoImpl.java:38)\n\tat org.geoserver.config.GeoServerLoader.readCatalog(GeoServerLoader.java:352)\n\tat org.geoserver.config.GeoServerLoader.readCatalog(GeoServerLoader.java:223)\n\tat org.geoserver.config.DefaultGeoServerLoader.loadCatalog(DefaultGeoServerLoader.java:47)\n\tat org.geoserver.config.GeoServerLoader.postProcessBeforeInitialization(GeoServerLoader.java:112)\n\tat org.geoserver.config.GeoServerLoaderProxy.postProcessBeforeInitialization(GeoServerLoaderProxy.java:59)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.applyBeanPostProcessorsBeforeInitialization(AbstractAutowireCapableBeanFactory.java:396)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1506)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:521)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:458)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:293)\n\tat org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:223)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:290)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:191)\n\tat org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveReference(BeanDefinitionValueResolver.java:328)\n\tat org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveValueIfNecessary(BeanDefinitionValueResolver.java:108)\n\tat org.springframework.beans.factory.support.ConstructorResolver.resolveConstructorArguments(ConstructorResolver.java:651)\n\tat org.springframework.beans.factory.support.ConstructorResolver.autowireConstructor(ConstructorResolver.java:145)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.autowireConstructor(AbstractAutowireCapableBeanFactory.java:1076)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBeanInstance(AbstractAutowireCapableBeanFactory.java:980)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:487)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:458)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:293)\n\tat org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:223)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:290)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:191)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:283)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:191)\n\tat org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveReference(BeanDefinitionValueResolver.java:328)\n\tat org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveValueIfNecessary(BeanDefinitionValueResolver.java:108)\n\tat org.springframework.beans.factory.support.ConstructorResolver.resolveConstructorArguments(ConstructorResolver.java:651)\n\tat org.springframework.beans.factory.support.ConstructorResolver.autowireConstructor(ConstructorResolver.java:145)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.autowireConstructor(AbstractAutowireCapableBeanFactory.java:1076)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBeanInstance(AbstractAutowireCapableBeanFactory.java:980)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:487)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:458)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:293)\n\tat org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:223)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:290)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:191)\n\tat org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveReference(BeanDefinitionValueResolver.java:328)\n\tat org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveValueIfNecessary(BeanDefinitionValueResolver.java:108)\n\tat org.springframework.beans.factory.support.ConstructorResolver.resolveConstructorArguments(ConstructorResolver.java:651)\n\tat org.springframework.beans.factory.support.ConstructorResolver.autowireConstructor(ConstructorResolver.java:145)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.autowireConstructor(AbstractAutowireCapableBeanFactory.java:1076)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBeanInstance(AbstractAutowireCapableBeanFactory.java:980)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:487)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:458)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:293)\n\tat org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:223)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:290)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:191)\n\tat org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveReference(BeanDefinitionValueResolver.java:328)\n\tat org.springframework.beans.factory.support.BeanDefinitionValueResolver.resolveValueIfNecessary(BeanDefinitionValueResolver.java:108)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.applyPropertyValues(AbstractAutowireCapableBeanFactory.java:1418)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.populateBean(AbstractAutowireCapableBeanFactory.java:1159)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:519)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:458)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:293)\n\tat org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:223)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:290)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:191)\n\tat org.springframework.beans.factory.support.DefaultListableBeanFactory.findAutowireCandidates(DefaultListableBeanFactory.java:917)\n\tat org.springframework.beans.factory.support.DefaultListableBeanFactory.doResolveDependency(DefaultListableBeanFactory.java:860)\n\tat org.springframework.beans.factory.support.DefaultListableBeanFactory.resolveDependency(DefaultListableBeanFactory.java:775)\n\tat org.springframework.beans.factory.support.ConstructorResolver.resolveAutowiredArgument(ConstructorResolver.java:817)\n\tat org.springframework.beans.factory.support.ConstructorResolver.createArgumentArray(ConstructorResolver.java:745)\n\tat org.springframework.beans.factory.support.ConstructorResolver.autowireConstructor(ConstructorResolver.java:193)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.autowireConstructor(AbstractAutowireCapableBeanFactory.java:1076)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBeanInstance(AbstractAutowireCapableBeanFactory.java:980)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:487)\n\tat org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:458)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:293)\n\tat org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:223)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:290)\n\tat org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:191)\n\tat org.springframework.beans.factory.support.DefaultListableBeanFactory.preInstantiateSingletons(DefaultListableBeanFactory.java:633)\n\tat org.springframework.context.support.AbstractApplicationContext.finishBeanFactoryInitialization(AbstractApplicationContext.java:932)\n\tat org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:479)\n\tat org.springframework.web.context.ContextLoader.configureAndRefreshWebApplicationContext(ContextLoader.java:410)\n\tat org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:306)\n\tat org.springframework.web.context.ContextLoaderListener.contextInitialized(ContextLoaderListener.java:112)\n\tat org.geoserver.platform.GeoServerContextLoaderListener.contextInitialized(GeoServerContextLoaderListener.java:23)\n\tat org.eclipse.jetty.server.handler.ContextHandler.startContext(ContextHandler.java:746)\n\tat org.eclipse.jetty.servlet.ServletContextHandler.startContext(ServletContextHandler.java:238)\n\tat org.eclipse.jetty.webapp.WebAppContext.startContext(WebAppContext.java:1240)\n\tat org.eclipse.jetty.server.handler.ContextHandler.doStart(ContextHandler.java:689)\n\tat org.eclipse.jetty.webapp.WebAppContext.doStart(WebAppContext.java:482)\n\tat org.eclipse.jetty.util.component.AbstractLifeCycle.start(AbstractLifeCycle.java:64)\n\tat org.eclipse.jetty.server.handler.HandlerWrapper.doStart(HandlerWrapper.java:95)\n\tat org.eclipse.jetty.server.Server.doStart(Server.java:281)\n\tat org.eclipse.jetty.util.component.AbstractLifeCycle.start(AbstractLifeCycle.java:64)\n\tat com.boundlessgeo.geoserver.Start.main(Start.java:67)\nCaused by: java.lang.RuntimeException: Unable to obtain connection: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)\n\tat org.geotools.jdbc.JDBCDataStore.createConnection(JDBCDataStore.java:1828)\n\tat org.geotools.jdbc.JDBCDataStore.createTypeNames(JDBCDataStore.java:947)\n\tat org.geotools.data.store.ContentDataStore.getTypeNames(ContentDataStore.java:304)\n\tat org.vfny.geoserver.util.DataStoreUtils.getDataAccess(DataStoreUtils.java:96)\n\tat org.geoserver.catalog.ResourcePool.getDataStore(ResourcePool.java:583)\n\t... 93 more\nCaused by: org.apache.commons.dbcp.SQLNestedException: Cannot create PoolableConnectionFactory (Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.)\n\tat org.apache.commons.dbcp.BasicDataSource.createPoolableConnectionFactory(BasicDataSource.java:1549)\n\tat org.apache.commons.dbcp.BasicDataSource.createDataSource(BasicDataSource.java:1388)\n\tat org.apache.commons.dbcp.BasicDataSource.getConnection(BasicDataSource.java:1044)\n\tat org.geotools.data.jdbc.datasource.AbstractManageableDataSource.getConnection(AbstractManageableDataSource.java:48)\n\tat org.geotools.jdbc.JDBCDataStore.createConnection(JDBCDataStore.java:1813)\n\t... 97 more\nCaused by: org.postgresql.util.PSQLException: Connection refused. Check that the hostname and port are correct and that the postmaster is accepting TCP/IP connections.\n\tat org.postgresql.core.v3.ConnectionFactoryImpl.openConnectionImpl(ConnectionFactoryImpl.java:136)\n\tat org.postgresql.core.ConnectionFactory.openConnection(ConnectionFactory.java:66)\n\tat org.postgresql.jdbc2.AbstractJdbc2Connection.<init>(AbstractJdbc2Connection.java:125)\n\tat org.postgresql.jdbc3.AbstractJdbc3Connection.<init>(AbstractJdbc3Connection.java:30)\n\tat org.postgresql.jdbc3.Jdbc3Connection.<init>(Jdbc3Connection.java:24)\n\tat org.postgresql.Driver.makeConnection(Driver.java:393)\n\tat org.postgresql.Driver.connect(Driver.java:267)\n\tat org.apache.commons.dbcp.DriverConnectionFactory.createConnection(DriverConnectionFactory.java:38)\n\tat org.apache.commons.dbcp.PoolableConnectionFactory.makeObject(PoolableConnectionFactory.java:582)\n\tat org.apache.commons.dbcp.BasicDataSource.validateConnectionFactory(BasicDataSource.java:1556)\n\tat org.apache.commons.dbcp.BasicDataSource.createPoolableConnectionFactory(BasicDataSource.java:1545)\n\t... 101 more\nCaused by: java.net.ConnectException: Connection refused\n\tat java.net.PlainSocketImpl.socketConnect(Native Method)\n\tat java.net.AbstractPlainSocketImpl.doConnect(AbstractPlainSocketImpl.java:339)\n\tat java.net.AbstractPlainSocketImpl.connectToAddress(AbstractPlainSocketImpl.java:200)\n\tat java.net.AbstractPlainSocketImpl.connect(AbstractPlainSocketImpl.java:182)\n\tat java.net.SocksSocketImpl.connect(SocksSocketImpl.java:392)\n\tat java.net.Socket.connect(Socket.java:579)\n\tat java.net.Socket.connect(Socket.java:528)\n\tat java.net.Socket.<init>(Socket.java:425)\n\tat java.net.Socket.<init>(Socket.java:208)\n\tat org.postgresql.core.PGStream.<init>(PGStream.java:62)\n\tat org.postgresql.core.v3.ConnectionFactoryImpl.openConnectionImpl(ConnectionFactoryImpl.java:76)\n\t... 111 more\n"
    },
    "layers": [
        {
            "name": "roads",
            "workspace": "medford"
        }
    ]
}
```


[Shapefile Directory](http://localhost:8080/geoserver/app/api/stores/medford/med_shp):

```
{
    "name": "med_shp",
    "workspace": "medford",
    "enabled": true,
    "description": "Medford Shapefiles",
    "format": "Directory of spatial files",
    "source": "workspaces/medford/data/",
    "type": "FILE",
    "kind": "VECTOR",
    "connection": {
        "url": "file:workspaces/medford/data",
        "namespace": "http://medford.opengeo.org"
    },
    "layers": [
        {
            "name": "bikelanes",
            "workspace": "medford"
        },
        {
            "name": "buildings",
            "workspace": "medford"
        },
        {
            "name": "citylimits",
            "workspace": "medford"
        },
        {
            "name": "firestations",
            "workspace": "medford"
        },
        {
            "name": "hospitals",
            "workspace": "medford"
        },
        {
            "name": "hydro",
            "workspace": "medford"
        },
        {
            "name": "libraries",
            "workspace": "medford"
        },
        {
            "name": "parks",
            "workspace": "medford"
        },
        {
            "name": "police",
            "workspace": "medford"
        },
        {
            "name": "schools",
            "workspace": "medford"
        },
        {
            "name": "stormdrains",
            "workspace": "medford"
        },
        {
            "name": "streets",
            "workspace": "medford"
        },
        {
            "name": "taxlots",
            "workspace": "medford"
        },
        {
            "name": "wetlands",
            "workspace": "medford"
        },
        {
            "name": "zoning",
            "workspace": "medford"
        }
    ],
    "resources": [
        {
            "name": "zoning",
            "layers": [
                {
                    "name": "zoning",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "wetlands",
            "layers": [
                {
                    "name": "wetlands",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "schools",
            "layers": [
                {
                    "name": "schools",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "bikelanes",
            "layers": [
                {
                    "name": "bikelanes",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "firestations",
            "layers": [
                {
                    "name": "firestations",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "streets",
            "layers": [
                {
                    "name": "streets",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "hospital",
            "layers": [
                {
                    "name": "hospitals",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "police",
            "layers": [
                {
                    "name": "police",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "buildings",
            "layers": [
                {
                    "name": "buildings",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "parks",
            "layers": [
                {
                    "name": "parks",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "stormdrains",
            "layers": [
                {
                    "name": "stormdrains",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "citylimits",
            "layers": [
                {
                    "name": "citylimits",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "hydro",
            "layers": [
                {
                    "name": "hydro",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "taxlots",
            "layers": [
                {
                    "name": "taxlots",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "library",
            "layers": [
                {
                    "name": "libraries",
                    "workspace": "medford"
                }
            ]
        }
    ]
}
```

[ArcGrid](http://localhost:8080/geoserver/app/api/stores/medford/elevation): (shows use of absolute path)

```
{
    "name": "elevation",
    "workspace": "medford",
    "enabled": true,
    "description": "Elevation from Spearfish",
    "format": "ArcGrid",
    "source": "/Users/jody/Data/spearfish_elevation/elevation.asc",
    "type": "FILE",
    "kind": "RASTER",
    "connection": {
        "raster": "file:///Users/jody/Data/spearfish_elevation/elevation.asc"
    },
    "layers": [
        {
            "name": "height",
            "workspace": "medford"
        }
    ],
    "resources": [
        {
            "name": "elevation",
            "layers": [
                {
                    "name": "height",
                    "workspace": "medford"
                }
            ]
        }
    ]
}
```