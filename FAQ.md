## 1. Database upgrade from version 0.10 to version 0.10b
A change in the ID format occurred in release 0.10b. Models created with the database plugin version 0.10 or older should be converted prior being imported using newer plugin.

The following request must be run against your database:
> update diagrammodelarchimateobject set archimateelementid = regexp_replace(archimateelementid,'(.*)-([^-]+)-([^-]+)', '\1;\2;\3')

***
## 2. Database upgrade from version 0.10b to version 0.11
Several changes have been made between these two releases, some of them being mandatory, the others being optional.
### Mandatory changes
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
>ALTER TABLE bendpoint MODIFY id VARCHAR(50) NOT NULL;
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
>ALTER TABLE connection MODIFY archimateelementid VARCHAR(50) NOT NULL;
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
>UPDATE diagrammodelarchimateobject SET archimateelementid = CONCAT(archimateelementid,';',model,';',version);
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
Columns storing user entered data have been changed from **_VARCHAR_** type to **_TEXT_** type to store them outside the tables. This is specifically useful for MySQL to bybass its limitation of 64k bytes per row (21k characters in UTF8):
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
## 3. Migrate models from Archi 3 to Archi 4
1. Open your model with Archi 3 and export it to a database configured with Archi 3 datamodel.
2. Run Archi 4 and import your model from the Archi 3 database.

Please note that the Archi 4 plugin can import models from an Archi 3 database but cannot export to it.