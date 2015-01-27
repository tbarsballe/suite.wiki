Endpoint for browsing the filesystem.

* /api/files[?file=&depth=&filter=]

  [GET](#files) - files in a directory

* /api/files/roots

  [GET](#roots) - filesystem roots, plus user home directory and geoserver data directory

<a name="files"/>
# GET Files
  
Files in a direcory:
* /api/files[?file=&depth=&filter=]

  file - Path of the root directory to list
  depth - Depth of subdirectory traversal. Defaults to 3. O means do not traverse subdirectories. Depth < 0 means no limit.
  filter - CSV list of file extensions to filter on. Ommit to get all files.

**HTTP 200 OK**

            {
                "added":"moments ago",
                "name":"workspaces",
                "parent":"data_dir",
                "children":[
                    {
                        "added":"moments ago",
                        "name":"ws1",
                        "parent":"workspaces",
                        "children":[
                            {
                                "added":"moments ago",
                                "name":"workspace.xml",
                                "parent":"ws2",
                                "type":"file",
                                "modified":"moments ago",
                                "size":249769230336
                            }
                        ],
                        "type":"folder",
                        "modified":"moments ago",
                        "size":249769230336
                    },
                    {
                        "added":"moments ago",
                        "name":"default.xml",
                        "parent":"workspaces",
                        "type":"file",
                        "modified":"moments ago",
                        "size":249769230336
                    }
                ],
                "type":"folder",
                "modified":"moments ago",
                "size":249769230336
            }

<a name="roots"/>
# GET Roots

**HTTP 200 OK**

        [
            {
                "name":"",
                "path":"\/"
            },
            {
                "name":"Data Directory",
                "path":"\/Users\/tbarsballe\/repos\/Suite\/suite\/geoserver\/webapp\/data"
            },
            {
                "name":"Home Directory",
                "path":"\/Users\/tbarsballe"
            }
        ]