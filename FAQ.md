## * How can I duplicate a model ?
It is possible to duplicate a model by changing its ID on the export Window.
***
## * What is the difference between _standalone_ and _shared_ modes ?
The _standalone_ mode is the standard Archi mode where each model is imported separately. They are stored in dedicated containers. This independence has got a price: it is not possible to copy or move components from one model to another one.

The _shared_ mode is a new mode, introduced by the plugin. In this mode, the models are imported into subfolders of a common shared container. This way, it is possible to copy or move components from one model to another one.

Please note that in a near future, the plugin will increase the _shared_ mode functionalities by allowing to include components of a model in a view of another model, or to create relationships between components of distinct models. At this moment, even if you can do this kind of things, they are not (yet) well managed by the plugin.
***
## * Why can't I create relationships between models ?
This functionality is under development.

It takes some time to implement it because it will be possible to import the model in _shared_ mode (therefore including remote elements and relationships) but in _standalone_ mode as well (therefore with remote elements and relationships hidden).
***
## * How can I migrate models from Archi 3 to Archi 4
1. Open your model with Archi 3 and export it to a database configured with Archi 3 datamodel.
2. Run Archi 4 and import your model from the Archi 3 database.

Please note that the Archi 4 plugin can import models from an Archi 3 database but cannot export to it.
***
## * How can I upgrade my existing database for the plugin version version 0.10b without loosing my data ?
The simplest way is to create .archimate files from the models stored in your database prior to upgrade the plugin, use the scripts provided to create a new empty database and import back the .archimate files using the new plugin version.

Nevertheless, if you are using the plugin version 0.10, it is possible to upgrade the database for the version 0.10b without loosing your data. The version 0.10b introduced a new fully qualified ID format (the '-' separator has been replaced by a ';').

The following request must be run to upgrade your database:
> update diagrammodelarchimateobject set archimateelementid = regexp_replace(archimateelementid,'(.*)-([^-]+)-([^-]+)', '\1;\2;\3')

***
## * How can I upgrade my existing database for the plugin version 0.11 without loosing my data ?
A lot of changes occurred in the database for the plugin version 0.11.

A lot of changes have been made between these two releases, some of them being mandatory, the others being optional. It is therefore recommended to create a new empty database using the scripts provided.

Nevertheless, if you are using the plugin version 0.10b, it is possible to upgrade the database for the version 0.11 without loosing your data. 

### Mandatory changes
The following database changes between plugin version 0.10b and version 0.11 are mandatory:
* New **_archidatabaseplugin_** table
* New **_interfacetype_** column in the **_archimateelement_** table
* New **_targetconnections_** column in the **_canvasmodelblock_** table
* New **_accesstype_** column in the **_relationship_** table
* Increase the length of all columns containing an ID in all tables
* Using fully qualified IDs in all reference columns (archimateelementid, parent, source, target, ...)

The following requests must be run against your database:
>CREATE TABLE archidatabaseplugin ("version" VARCHAR(7) NOT NULL,CONSTRAINT pk_archidatabaseplugin PRIMARY KEY (version));

>INSERT INTO archidatabaseplugin values('3');
>
>ALTER TABLE archimateelement ADD interfacetype INTEGER;
>
>ALTER TABLE canvasmodelblock ADD targetconnections TEXT;
>
>ALTER TABLE relationship ADD accesstype INTEGER;
>***
>ALTER TABLE archimatediagrammodel MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE archimatediagrammodel MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE archimateelement MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE archimateelement MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE bendpoint MODIFY parent VARCHAR(50) NOT NULL;
>
>ALTER TABLE bendpoint MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE canvasmodel MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE canvasmodel MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE canvasmodelblock MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE canvasmodelblock MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE canvasmodelblock MODIFY parent VARCHAR(100) NOT NULL;
>
>ALTER TABLE canvasmodelimage MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE canvasmodelimage MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE canvasmodelimage MODIFY parent VARCHAR(100) NOT NULL;
>
>ALTER TABLE canvasmodelsticky MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE canvasmodelsticky MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE connection MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE connection MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE connection MODIFY parent VARCHAR(100) NOT NULL;
>
>ALTER TABLE connection MODIFY relationship VARCHAR(100) NOT NULL;
>
>ALTER TABLE connection MODIFY source VARCHAR(100) NOT NULL;
>
>ALTER TABLE connection MODIFY target VARCHAR(100) NOT NULL;
>
>ALTER TABLE diagrammodelarchimateobject MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE diagrammodelarchimateobject MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE diagrammodelarchimateobject MODIFY parent VARCHAR(100) NOT NULL;
>
>ALTER TABLE diagrammodelarchimateobject MODIFY archimateelementid VARCHAR(50) NOT NULL;
>
>ALTER TABLE diagrammodelreference MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE diagrammodelreference MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE diagrammodelreference MODIFY parent VARCHAR(100) NOT NULL;
>
>ALTER TABLE folder MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE folder MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE folder MODIFY parent VARCHAR(50) NOT NULL;
>
>ALTER TABLE model MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE property MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE property MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE property MODIFY parent VARCHAR(50) NOT NULL;
>
>ALTER TABLE relationship MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE relationship MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE sketchmodel MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE sketchmodel MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE sketchmodelactor MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE sketchmodelactor MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE sketchmodelactor MODIFY parent VARCHAR(100) NOT NULL;
>
>ALTER TABLE sketchmodelsticky MODIFY id VARCHAR(50) NOT NULL;
>
>ALTER TABLE sketchmodelsticky MODIFY model VARCHAR(32) NOT NULL;
>
>ALTER TABLE sketchmodelsticky MODIFY parent VARCHAR(100) NOT NULL;
>***
>UPDATE canvasmodelblock SET parent = CONCAT(parent,';',model,';',version);
>
>UPDATE canvasmodelimage SET parent = CONCAT(parent,';',model,';',version);
>
>UPDATE canvasmodelsticky SET parent = CONCAT(parent,';',model,';',version);
>
>UPDATE connection SET parent = CONCAT(parent,';',model,';',version);
>
>UPDATE connection SET relationship = CONCAT(relationship,';',model,';',version);
>
>UPDATE connection SET source = CONCAT(source,';',model,';',version);
>
>UPDATE connection SET target = CONCAT(target,';',model,';',version);
>
>UPDATE diagrammodelarchimateobject SET parent = CONCAT(parent,';',model,';',version);
>
>UPDATE diagrammodelreference SET parent = CONCAT(parent,';',model,';',version);
>
>UPDATE relationship SET source = CONCAT(source,';',model,';',version);
>
>UPDATE relationship SET target = CONCAT(target,';',model,';',version);
>
>UPDATE sketchmodelactor SET parent = CONCAT(parent,';',model,';',version);
>
>UPDATE sketchmodelsticky SET parent = CONCAT(parent,';',model,';',version);

### Optional changes
The following database changes between plugin version 0.10b and version 0.11 are optional:
Columns storing user entered data have been changed from _VARCHAR_ type to _TEXT_ type to store them outside the tables. This is specifically useful for MySQL to bypass its limitation of 64k bytes per row (21k characters in UTF8):
* archimateelementname
* content
* documentation
* hinttitle
* hintcontent
* name
* notes
* purpose
* targetconnections
* text
* value

The following requests may be run against your database:
>ALTER TABLE archimatediagrammodel MODIFY documentation TEXT;
>ALTER TABLE archimatediagrammodel MODIFY name TEXT NOT NULL;
>
>ALTER TABLE archimateelement MODIFY documentation TEXT;
>ALTER TABLE archimateelement MODIFY name TEXT;
>
>ALTER TABLE canvasmodel MODIFY documentation TEXT;
>ALTER TABLE canvasmodel MODIFY hinttitle TEXT;
>ALTER TABLE canvasmodel MODIFY hintcontent TEXT;
>ALTER TABLE canvasmodel MODIFY name TEXT;
>
>ALTER TABLE canvasmodelblock MODIFY content TEXT;
>ALTER TABLE canvasmodelblock MODIFY name TEXT;
>
>etc ...

Some other VARCHAR columns have been reduced in size like font, fontcolor, linecolor, ...
***
## * The export popup is stuck with "Please wait while exporting images ..." message. What happens ?
Archi 3.1 needs to be patched to allow the plugin to access images.

You need to download the **_com.archimatetool.editor.jar_** file to Archi's **_plugins/com.archimatetool.editor_3.3.1.201510051010_** folder.

Restart Archi and the plugin will then have access to your models images.
## * I launched an import (or an export) that takes a very long time. Is it possible to cancel it ?
Even I do not recommend it, it is possible to cancel an import (or an export) by closing the import or the export window, using the red cross at the top right corner.
* When importing, the model will not be fully loaded into Archi and the result is unpredictable.
* When exporting, all the database requests will be rolled-back, thus the database will stay in a consistent state.