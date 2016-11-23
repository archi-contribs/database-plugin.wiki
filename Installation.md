# Archi plugin
The plugin consists or the _**org.archicontribs.database_xx.jar**_ file that must be downloaded and copied into the Archi's _**plugins**_ folder.

The Archi's plugins folder is usually _C:\Program Files\Archi\plugins_ on 32bit Windows or _C:\Program Files (x86)\Archi\plugins_ on 64bit Windows.

Once you restart Archi, you should be able to see new import and export menus:
![import_menu](https://cloud.githubusercontent.com/assets/9281982/15134539/680de110-166d-11e6-9ce5-353160397f0c.jpg)

# Archi patch
If your Archi version is 3.3.1 or older, you alo need copy the _**com.archimatetool.editor.jar**_ file into the _**plugins/com.archimatetool.editor_3.3.1.201510051010**_ folder.

This patch allows the plugin to access images. Without this patch, it can't import nor export images.

This patch is not necessary if you are using Archi version 3.3.2 or earlier as it has been included in those releases.

# Database
The plugins requires a database connection to store the models.

We provide scripts able to ease the database structure creation for all the relational database brands managed by the plugin : 
* create tables (**Microsoft SQL Server**).sql
* create tables (**MySQL**).sql
* create tables (**Oracle**).sql
* create tables (**PostGreSQL**).sql
* create tables (**SQLite**).sql

The plugin is also able to handle a graph database : 
* create node (**neo4j**).cql
