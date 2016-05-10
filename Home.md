This is a plugin for [Archi](http://www.archimatetool.com/), the free Archimate Tool.

It allows to store models into a database.

# Installation
Download the latest JAR file and copy it into Archi's _plugins_ folder and restart Archi. You should see new import and export menus:
![import_menu](https://cloud.githubusercontent.com/assets/9281982/15134539/680de110-166d-11e6-9ce5-353160397f0c.jpg)

# Database connection
When importing or exporting a model, the plugin asks information about the database to connect to:
![database_information](https://cloud.githubusercontent.com/assets/9281982/15134625/23b10424-166e-11e6-89d1-ff0441adf26f.jpg)

At the moment, the following databases drivers are included:
* MySQL
* Oracle
* PostGreSQL

The _Remember_ option allows to memorize the information provided. Next time the plugin is used, the values will be automatically filled-in.

The _Do not ask me again_ option tells the plugin not to show this popup again as long as it can connect to the database.

The information is stored in a file called _org.archicontribs.database_ in the Archi folder. Please be aware that **this file is unencrypted** and that your database password will be readable by everybody.

Should you selected the _Do not ask me again_ option and want to see the popup again, you may edit the _org.archicontribs.database_ file and either remove the line _doNotAskAgain=true_ either change the value to _false_.