# Behaviour
## Database information
The plugin allows to set preferences using the Archi _**Edit menu / Preferences**_ pages :
![archi_preferences](https://cloud.githubusercontent.com/assets/9281982/19238717/1e4fe7d0-8f03-11e6-91d9-9209efa770be.png)

You may enter your database connection information :
* _**Name**_ : this is a label you may give to your connection
* _**Driver**_ : a dropdown list allows you to select the driver that will be used to connect to the database. So far, the following are supported : MS SQL, MySQL, Oracle, PostGreSQL, SQLite and Neo4j).
* _**Server**_ : the IP address or DNS name of the server which hosts your database.
* _**Port**_ : the TCP port your daatbase listens to
* _**Database**_ : the database name
* _**Username**_ : the username used to connect to the database
* _**Password**_ : the users's password

In case of a SQLite database, the db path must be given in the server cell. The port, database, username and password are not used for SQLite databases.

## Default import mode
You may select the default import mode :
* _**Standalone**_ : models will be imported on their own, meaning each of them will be imported as an Archi model. This mode is the standard Archi mode where each model is independant of the others.
* _**Shared**_ : models will be imported as projects, meaning each of them will be imported in a subfolder of a shared model container. This mode allows (or rather will allow when the plugin is finished) to copy or move components from a project to another or even reference components from a projet into another project.

Of course, this mode can be changed during the import process.

## Progress windows
While importing and exporting, a progress window can be shown to follow the progression, which can be useful in case of huge models.

You may choose to :
* _**Show up and wait**_ : show up the progress windows and keep it open when the import or export is finished. The user can then check the number of imported or exported components.
* _**Show up and automatically dismiss**_ : show up the progress windows while importing or exporting but automatically dismiss the progress window.
* _**Do not show up**_ : no progress windows is shown up at all.

# Debug
You shouldn't need to require debugging information but they are accessible on Archi console. It is a very simple mecanism which allow to select the level of required information :
* _**debug main methods**_ : prints a line when entering and leaving important methods
* _**debug secondary methods**_ : prints a line when entering and leaving non important methods
* _**debug variables**_ : prints a line with some variable values
* _**debug database requests**_ : prints a line with all the SQL requests run against the database

Archi console can be shown up when Archi is run with the "_**-console**_" parameter (i.e. "_**Archi.exe -console**_" on Windows).