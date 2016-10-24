A lot of things still need to be done on the plugin, including:
* Support more database brands
* Add ODBC support
* Show a summary tabItem on the import/export window that gives statistics on the cumulated elements imported or exported
* Add an option in the preferences to automatically focus on the active tabItem
* Add a progressbar when resolving dependencies between models as the time needed increases with the number of models
* In shared mode, allow to add models afterwards rather to import them all at the same time
* Load all properties in one single SELECT request and index them in a hashmap to save few seconds at import time
* Add an option in the preferences to continue to import despite issues
* Add an option in the preferences to not rollback in case of an issue during the export
* Replace some dynamic variables with static ones to reduce memory allocation and garbage collector in order to decrease the memory consumption
* Add an option in the preferences to export only the model componenents (not the diagrams) especially in graph (Neo4j) databases
* Implement a real database management system (datamodel creation, datamodel update when updating plugin, backup, restore, copy all versions of a model to a second database, ...)
* Move the Delete and Change ID options to the database management window
* Check if the user has got insert and update rights before exporting (to avoid technical error messages)
* Add a reservation lock (kind of check-in / check-out)
* Add Active Directory / LDAP integration
* Rewrite the Neo4j requests as they are very slow and not really adapted to a graph database
* Calculate an estimated remaining time to the export and import progress bar