## Cannot import models from database since version 0.10b

A change in the ID format occured in release 0.10b.

Models created with the database plugin version 0.10 or older should be converted prior being imported using newer plugin.

The following request should be run on your database:
> update diagrammodelarchimateobject set archimateelementid = regexp_replace(archimateelementid,'(.*)-([^-]+)-([^-]+)', '\1;\2;\3')