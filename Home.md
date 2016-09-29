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
* SQLite

The _Remember_ option allows to memorize the information provided. Next time the plugin is used, the values will be automatically filled-in.

The _Do not ask me again_ option tells the plugin not to show this popup again as long as it can connect to the database.

The information is stored in a file called _org.archicontribs.database_ in the Archi folder. Please be aware that **this file is unencrypted** and that your database password will be readable by everybody.

Should you selected the _Do not ask me again_ option and want to see the popup again, you may edit the _org.archicontribs.database_ file and either remove the line _doNotAskAgain=true_ either change the value to _false_.

# Import a model
Once connected to the database, a windows shows up and list the models found in the database:

![import_model](https://cloud.githubusercontent.com/assets/9281982/15307663/8d6609d4-1bd5-11e6-88f9-773bd1977a8a.jpg)

When a model is selected in the list, the model versions are updated. When a version is selected, the name, relase note, owner and purpose are updated.

It is possible to filter the models listed. The filter is case insensitive and use SQL wildcard character ('%').

the _import mode_ let you choose how your model will be imported:
* _Shared_: in this mode, it is possible to import several models (one after the other) inside a shared container, each of them being located into a separate folder.
* _Standalone_: in this mode, each model is imported into a separate Archi model.

# Export a model
Exporting a model to the database allows to store all its components (well not really all of them at the moment) in the database rather that in a XML file.

![export_model](https://cloud.githubusercontent.com/assets/9281982/15307680/b9481baa-1bd5-11e6-96dc-54f9e4891390.jpg)

The window lists the model selected when in _standalone_ mode, or all the models inside the shared container.

The fields are filled in with information retrieve from the Archi model, but it is possible to change all of them. It is even possible to rename the model (as long the ID remains the same).

Changing the ID allows to duplicate the model to a new one. The ID may be customized and must only contain alphanum characters.

It is of course possible to export a model that has not be imported first.

# Progress bar
During the import and the export process, a statistics window shows up with a progress bar, which is especially usefull in case of big models that take some time to import or export.
![import](https://cloud.githubusercontent.com/assets/9281982/16133775/e755ea0c-3419-11e6-8343-b48c0a968769.png)

# FAQ
## Cannot import models from database since version 0.10b
A change in the ID format occured in release 0.10b. An update should be done in the database to convert some ID from the old to the new format.
The following request should be run on your database:
> update diagrammodelarchimateobject set archimateelementid = regexp_replace(archimateelementid,'(.*)-([^-]+)-([^-]+)', '\1;\2;\3')