This is a plugin for [Archi](http://www.archimatetool.com/), the free Archimate Tool.

It allows to _**store models into a central repository**_ and is available for Archi 3 and Archi 4.

## Key functionalities
* Export to, and import back models from a relational database (MySQL, Oracle, PostGreSQL, and SQLite are supported so far)
* Export to, and import back models from a graph database (Neo4j)
* Version the models
* Keep an history of all the model versions and (allow to retrieve a former version)
* Keeps statistics about models
* Allow to search for models containing a specific component (element, relation or property)
* Provides two modes : a standalone mode where each model sits in its own Archi container, and a shared mode where models sit in a subfolder of a common container, allowing to copy, move or even share components between models.

## Known bugs and limitations
* Referencing components from a model into another one is not yet implemented
* The filter on the import window does not work anymore and needs to be rewritten
