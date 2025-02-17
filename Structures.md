# Config

Before getting started you have to put your MySQL database credentials into a new file called `databases.json`. This file has to be located in the plugin folder which you can reach opening menu _Settings -> User Profiles -> Open active Profile Folder_ and from there entering folder python/plugins/sugar_tools. Copy and paste this code and fill out the credentials for your database:

```json
{
    "CT": {
        "name": "Cova Tabac",
        "host": "",
        "port": ,
        "db": "",
        "user": "",
        "passwd": ""
    }
}
```

In order to add another database, copy the whole block and separate it with a coma:

```json
{
    "CT": {
        "name": "Cova Tabac",
        ...
    },
    "CG": {
        "name": "Cova Gran",
        ...
    }
}
```

# Use

In order to **create sections**, follow these steps:

1. Import layout from _Utils -> Import Structures layout_
2. Select _Database_
3. Select _Workspace_
4. Write sections _Name_
5. Optionally mark NS or EW invert checkbox
6. Click _OK_

All sections with the given name are imported from the database into a Group with the same name.

Open the layout from _Project -> Layout -> structures_.

Notes:
* The following **Map Themes** have been created to group the imported layers: _map, ns, ew_
* The following **Spatial Bookmarks** have been created to allow fast navigation: _map, ns, ew_