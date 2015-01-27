Endpoint for browsing the filesystem.

* /api/files[?file=&depth=&filter=]

  [GET](#files) - files in a directory

* /api/files/roots

  [GET](#roots) - filesystem roots, plus user home directory and geoserver data directory

<a name="files"/>
# GET Files
  
Files in a direcory:
* /api/files[?file=&depth=&filter=]

  * **file**: Path of the root directory to list
  
  * **depth**: Depth of subdirectory traversal. Defaults to 3. `depth=0` means do not traverse subdirectories. `depth<0` means no limit.
  
  * **filter**: CSV list of file extensions to filter on. Ommit to get all files.

**HTTP 200 OK**

    {
        "name":"workspaces",
        "size":249769230336,
        "modified":"7 hours ago",
        "added":"7 hours ago",
        "type":"folder",
        "children":[
            {
                "name":"default.xml",
                "size":249769230336,
                "modified":"6 days ago",
                "added":"6 days ago",
                "type":"file",
                "parent":"workspaces"
            },
            {
                "name":"test",
                "size":249769230336,
                "modified":"6 days ago",
                "added":"6 days ago",
                "type":"folder",
                "parent":"workspaces"
            },
        ],
        "parent":"data"
    }

<a name="roots"/>
# GET Roots

List the filesystem roots.

* /api/files/roots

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