API for managing data storage (file, database or service).

* app/api/stores/\<workspace\>
  
  * [GET](#list) - quick list stores in workspace (does not hit disk/service)

* app/api/stores/\<workspace\>/\<store\>
  
  * [GET](#get) - details on data storage, focus on connection parameters
  
  * [POST](#post) - create a new store

  * (not implemented until needed) [PUT](#put) - replace store with new definition
  
  * [PATCH](#patch) - update store in place using a partial definition

  * [DELETE](#delete) - remove store (if all layers removed). Use recurse=true to force the removal of all layers.

* app/api/stores/\<workspace\>/\<store\>/\<resource\>

  * [GET](#resource) - grab resource details (including raw schema)

* app/api/formats - pending
  
  * [GET](#formats) - list defined formats, will force connection to disk/service)

* app/api/formats/\<format\> - pending
  
  * [GET](#format) - details on format including connection parameters

<a name="list"/>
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
            "namespace":"<gml namespace>",
            "schema": <native schema>,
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
            "workspace": "medford"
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
                        "property": "geometry",
                        "type": "MultiLineString",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "LENGTH",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "STREAM",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "STREAM_NAM",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "LINE_ID",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "len",
                        "property": "attribute",
                        "type": "Double"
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
            "workspace": "medford"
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
                        "property": "geometry",
                        "type": "Polygon",
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "grid",
                        "property": "attribute",
                        "type": "grid"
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
            "workspace": "medford",
            "schema": {}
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
    "error": {
        "message": "Unknown error"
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
            "schema": {
                "simple": true,
                "name": "zoning",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiPolygon",
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "objectid",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "cityzone",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "zone",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "revdate",
                        "property": "attribute",
                        "type": "Date"
                    },
                    {
                        "name": "finord",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "filenum",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "acres",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "misc",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "shape_leng",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "perimeter",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "area",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "shape_le_1",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "shape_area",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "hectares",
                        "property": "attribute",
                        "type": "Double"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "zoning",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "wetlands",
            "schema": {
                "simple": true,
                "name": "wetlands",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiPolygon",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "wetland_id",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "square_ft",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "acres",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "field_ver",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "dsl_det_",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "vernal_p",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "mosaic",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "z5_lwi__",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "nwitype1",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "nwitype2",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "hgm",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "nwitype3",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "poly_id",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "ofwam_id",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "significan",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "delineated",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "site",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "zone",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "overlay",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "planmap",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "area",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "area_1",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "len",
                        "property": "attribute",
                        "type": "Double"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "wetlands",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "schools",
            "schema": {
                "simple": true,
                "name": "schools",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "Point",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "grade",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "office",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "dist",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "type",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "category",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "name",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "address",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "city",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "zipcode",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "phone_num",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "students",
                        "property": "attribute",
                        "type": "Long"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "schools",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "bikelanes",
            "schema": {
                "simple": true,
                "name": "bikelanes",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiLineString",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "streetname",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "lane_type",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "stage",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "bike_plan",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "len",
                        "property": "attribute",
                        "type": "Double"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "bikelanes",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "firestations",
            "schema": {
                "simple": true,
                "name": "firestations",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "Point",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "objectid_1",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "objectid",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "district",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "legend",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "station",
                        "property": "attribute",
                        "type": "String"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "firestations",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "streets",
            "schema": {
                "simple": true,
                "name": "streets",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiLineString",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "idnum",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "prefix",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "streetname",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "streettype",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "suffix",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "cfcc",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "city_l",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "city_r",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "fromleft",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "toleft",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "fromright",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "toright",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "zip_l",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "zip_r",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "police_l",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "police_r",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "fire_l",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "fire_r",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "ems_l",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "ems_r",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "p_beat_l",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "p_beat_r",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "map_page1",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "map_page2",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "map_page3",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "x1",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "y1",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "x2",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "y2",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "type",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "labeltype",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "lesn",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "resn",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "name",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "street",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "legalname",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "surf_type",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "speed",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "lcity",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "rcity",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "oneway",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "named",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "addressed",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "namelow",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "length",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "county",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "reversed",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "blm",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "usfs",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "mp_dist",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "mp_beg",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "mp_end",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "roadnumb",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "flipme",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "shape_leng",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "cross2",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "cross1",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "sld_type",
                        "property": "attribute",
                        "type": "String"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "streets",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "hospital",
            "schema": {
                "simple": true,
                "name": "hospital",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "Point",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "name",
                        "property": "attribute",
                        "type": "String"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "hospitals",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "police",
            "schema": {
                "simple": true,
                "name": "police",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "Point",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "objectid",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "place",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "name",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "type",
                        "property": "attribute",
                        "type": "String"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "police",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "buildings",
            "schema": {
                "simple": true,
                "name": "buildings",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiPolygon",
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "layer",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "elevation",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "shape_leng",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "shape_area",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "key",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "zone",
                        "property": "attribute",
                        "type": "String"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "buildings",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "parks",
            "schema": {
                "simple": true,
                "name": "parks",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiPolygon",
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "owner",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "agency",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "name",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "usage",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "parktype",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "number_fac",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "area",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "len",
                        "property": "attribute",
                        "type": "Double"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "parks",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "stormdrains",
            "schema": {
                "simple": true,
                "name": "stormdrains",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiLineString",
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "gid",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "pipe_gradi",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "pipe_dia",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "pipe_type",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "pipe_matrl",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "start_node",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "end_node",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "start_gl",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "end_gl",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "start_il",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "end_il",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "geom_lengt",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "comments",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "tag_x",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "tag_y",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "tag_value",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "tag_size",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "tag_angle",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "tag_just",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "sdsegs_id",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "facil_id",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "s_mode",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "descrip",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "block",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "x_coord",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "y_coord",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "obj_date",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "obj_time",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "id_oper",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "node_fm",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "node_to",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "lngth",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "size_1",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "size_2",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "matl",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "plan_no",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "ie_dn",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "ie_up",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "cadlng",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "datav",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "basin",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "from_to",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "dup",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "upd_commen",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "seg_no",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "pipe_id",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "data_sourc",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "jurisdicti",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "len",
                        "property": "attribute",
                        "type": "Double"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "stormdrains",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "citylimits",
            "schema": {
                "simple": true,
                "name": "citylimits",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiPolygon",
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "acres",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "perimeter",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "area",
                        "property": "attribute",
                        "type": "Double"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "citylimits",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "hydro",
            "schema": {
                "simple": true,
                "name": "hydro",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiLineString",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "LENGTH",
                        "property": "attribute",
                        "type": "Long"
                    },
                    {
                        "name": "STREAM",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "STREAM_NAM",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "LINE_ID",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "len",
                        "property": "attribute",
                        "type": "Double"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "hydro",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "taxlots",
            "schema": {
                "simple": true,
                "name": "taxlots",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "MultiPolygon",
                        "proj": {
                            "unit": "degrees",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "MAPNUMBER",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "SHAPE_AREA",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "SHAPE_LEN",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "MAPNUM",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "GIS_AREA",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "MAPLOT",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "ACCOUNT",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "LOTTYPE",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "FEEOWNER",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "CONTRACT",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "INCAREOF",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "ADDRESS1",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "ADDRESS2",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "CITY",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "STATE",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "ZIPCODE",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "COMMSQFT",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "ACREAGE",
                        "property": "attribute",
                        "type": "Double"
                    },
                    {
                        "name": "IMPVALUE",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "LANDVALUE",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "LOTDEPTH",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "LOTWIDTH",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "PROPCLASS",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "ADDRESSNUM",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "STREETNAME",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "BUILDCODE",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "YEARBLT",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "TAXCODE",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "ASSESSIMP",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "ASSESSLAND",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "MAINTENANC",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "TM_MAPLOT",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "SCHEDULECO",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "NEIGHBORHO",
                        "property": "attribute",
                        "type": "Integer"
                    },
                    {
                        "name": "OWNERSORT",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "ADDSORT",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "TRSSORT",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "SITEADD",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "TAXLOT",
                        "property": "attribute",
                        "type": "Integer"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
            "layers": [
                {
                    "name": "taxlots",
                    "workspace": "medford"
                }
            ]
        },
        {
            "name": "library",
            "schema": {
                "simple": true,
                "name": "library",
                "attributes": [
                    {
                        "name": "the_geom",
                        "property": "geometry",
                        "type": "Point",
                        "proj": {
                            "unit": "degrees",
                            "srs": "EPSG:4326",
                            "type": "geographic"
                        }
                    },
                    {
                        "name": "use",
                        "property": "attribute",
                        "type": "String"
                    },
                    {
                        "name": "branchname",
                        "property": "attribute",
                        "type": "String"
                    }
                ],
                "namespace": "http://medford.opengeo.org"
            },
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
    "error": {
        "message": "Unknown error"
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
            "schema": {
                "simple": true,
                "name": "GridCoverage",
                "attributes": [
                    {
                        "name": "geom",
                        "property": "geometry",
                        "type": "Polygon",
                        "proj": {
                            "unit": "m",
                            "srs": "EPSG:26713",
                            "type": "projected"
                        }
                    },
                    {
                        "name": "grid",
                        "property": "attribute",
                        "type": "grid"
                    }
                ]
            },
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