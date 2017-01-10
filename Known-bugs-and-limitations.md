The version 1.0.1 has got the following known bugs and limitations:
* The filter on the import window generates error messages and does not work anymore. It needs to be completely rewritten.
* Archi 4 models containing relationships to or from another relationship cannot be exported into a Neo4j database as it does not support relationships on relationships. Nevertheless, they can be exported in a relational database (MySQL, PostGreSQL, SQLite) as in those databases, relationships are stored in standard tables.
* The plugin is not able to manage relationships between distinct models, nor to include a model's element into another model.

These issues and limitations will not be dealt in version 1.x of the plugin. Instead, a brand new version 2.x is under development. Please refer to the [roadmap](https://github.com/archi-contribs/database-plugin/wiki/Roadmap) for more details.