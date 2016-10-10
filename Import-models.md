# Import a model
Once connected to the database, a windows shows up and list the models found in the database:

![import_model](https://cloud.githubusercontent.com/assets/9281982/15307663/8d6609d4-1bd5-11e6-88f9-773bd1977a8a.jpg)

When a model is selected in the list, the model versions are updated. When a version is selected, the name, relase note, owner and purpose are updated.

It is possible to filter the models listed. The filter is case insensitive and use SQL wildcard character ('%').

the _import mode_ let you choose how your model will be imported:
* _**Shared**_: in this mode, it is possible to import several models (one after the other) inside a shared container, each of them being located into a separate folder.
* _**Standalone**_: in this mode, each model is imported into a separate Archi model